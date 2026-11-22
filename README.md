# nats-plus

A small TypeScript adapter around `@nats-io/transport-node` for publishing JSON messages, consuming JSON messages, forwarding message headers, and checking NATS connection health.

`nats-plus` keeps the NATS-specific work close to the transport boundary. Application code supplies a NATS connection, subject names, optional header builders, and message-processing callbacks. The library does not define an application domain model or a message-processing policy.

## What it provides

| Component | Responsibility |
|---|---|
| `Publisher<T>` | Serializes a value as JSON, encodes it as UTF-8, attaches headers, and publishes it to a NATS subject. |
| `Subscriber<T, R>` | Subscribes to a subject, decodes and parses each JSON message, converts NATS headers to a string map, and invokes an application callback. |
| `NATSChecker` | Implements `HealthChecker` by calling `connection.flush()` with a configurable timeout. |
| `StringMap`, `BuildHeaders`, `Log`, `Process`, `AnyMap`, `HealthChecker` | Shared callback and data types used by the components. |

The implementation imports `headers`, `Msg`, `MsgHdrs`, `NatsConnection`, and `Subscription` from `@nats-io/transport-node`.

## Design and message flow

### Publishing

```mermaid
flowchart TD
    A[Application calls publish] --> B[Create NATS headers]
    B --> C[Await optional buildHeaders]
    C --> D[Merge per-message headers]
    D --> E[JSON.stringify]
    E --> F[TextEncoder: UTF-8]
    F --> G[connection.publish subject, payload, headers]
    G --> H[Optional info log]
```

### Consuming

```mermaid
flowchart TD
    A[Subscribe to subject] --> B[Iterate subscription messages]
    B --> C[TextDecoder: UTF-8]
    C --> D[JSON.parse]
    D --> E[Convert NATS headers to StringMap]
    E --> F[Await application process callback]
    F --> G[Optional info log]
    D -. error .-> H[Optional error log]
    E -. error .-> H
    F -. error .-> H
    G --> B
    H --> B
```

The subscriber catches errors for an individual message inside the iteration loop. A parse or callback failure is logged and the loop proceeds to the next message, provided the subscription remains active and the logger itself does not throw.

## Publisher

`Publisher<T>` publishes a `T` value to one configured subject.

### Constructor

```ts
new Publisher<T>(
  connection: NatsConnection,
  subject: string,
  buildHeaders?: BuildHeaders,
  logError?: Log,
  logInfo?: Log,
)
```

| Argument | Description |
|---|---|
| `connection` | Existing NATS connection used for publishing. |
| `subject` | Subject to which every message from this publisher instance is published. |
| `buildHeaders` | Optional asynchronous function that supplies headers for each publish operation. |
| `logError` | Optional callback invoked when publishing throws. |
| `logInfo` | Optional callback invoked after `connection.publish()` is called successfully. |

### Publishing a message

```ts
async publish(data: T, headers?: StringMap): Promise<void>
```

Example:

```ts
interface UserCreated {
  id: string
  username: string
}

const publisher = new Publisher<UserCreated>(
  natsConnection,
  "users.created",
  async () => ({
    "x-service": "user-service",
  }),
  (error) => logger.error(error),
  (message) => logger.info(message),
)

await publisher.publish(
  { id: "u-100", username: "alice" },
  { "x-correlation-id": "request-123" },
)
```

`natsConnection` and `logger` in this example are supplied by the application; connection creation and logger implementation are outside this library's source.

### Serialization and headers

The publisher:

1. Creates a new NATS header collection for the publish operation.
2. Awaits `buildHeaders()`, when configured, and adds those values.
3. Adds the optional `headers` argument supplied to `publish()`.
4. Serializes `data` with `JSON.stringify()`.
5. Encodes the serialized string with `TextEncoder` and passes the bytes to `connection.publish()`.

Both header sources use `MsgHdrs.set()`. The per-message header map is applied after the headers returned by `buildHeaders()`. When the same key is present in both maps, the resulting value follows the behavior of `MsgHdrs.set()` for that key.

`StringMap` is a simple `{ [key: string]: string }` map. In `mergeHeaders()`, inherited properties are ignored, and values that are `undefined` or `null` are skipped at runtime even though the declared value type is `string`.

### Publishing and delivery semantics

`publish()` returns `Promise<void>` because header construction can be asynchronous. The implementation calls `connection.publish()` but does not wait for a per-message acknowledgement or delivery confirmation. The promise resolving therefore means the method completed its local work and invoked the publish call; it is not an application-level confirmation that a subscriber processed the message.

The `try` block includes header construction, serialization, `connection.publish()`, and the success logger. A thrown error is passed to `logError` when configured and then rethrown.

## Subscriber

`Subscriber<T, R>` subscribes to one subject and dispatches each decoded message to an application callback.

### Constructor

```ts
new Subscriber<T, R>(
  connection: NatsConnection,
  subject: string,
  queue?: string,
  logError?: Log,
  logInfo?: Log,
)
```

| Argument | Description |
|---|---|
| `connection` | Existing NATS connection used to create the subscription. |
| `subject` | Subject to subscribe to. |
| `queue` | Optional queue group. When a non-empty value is supplied, it is passed as the subscription's `queue` option. |
| `logError` | Optional callback for message-processing errors. |
| `logInfo` | Optional callback invoked after the application callback completes. |

### Callback type

```ts
type Process<T, R> = (
  data: T,
  attributes?: StringMap,
  msg?: Msg,
) => Promise<R>
```

The callback receives:

- `data`: the parsed JSON payload, cast to `T` by TypeScript. The library does not validate the runtime shape.
- `attributes`: message headers converted to a plain string map.
- `msg`: the original NATS `Msg`, which allows application code to access the underlying message when needed.

The callback's `Promise<R>` is awaited, but its resolved `R` value is not used by `Subscriber`.

### Subscribing

```ts
async subscribe(process: Process<T, R>): Promise<void>
```

Example:

```ts
const subscriber = new Subscriber<UserCreated, void>(
  natsConnection,
  "users.created",
  "user-service-workers",
  (error) => logger.error(error),
  (message) => logger.info(message),
)

// This remains active while the subscription's async iterator is running.
void subscriber.subscribe(async (user, headers, msg) => {
  await userCreatedHandler(user, headers)
})

// Later, when the application wants to stop this subscription:
subscriber.unsubscribe()
```

The queue group is optional. Without a truthy `queue` value, `connection.subscribe()` is called without subscription options. This implementation does not configure durable consumers, explicit acknowledgements, delivery policies, or JetStream-specific options.

### Per-message behavior

For each message, `Subscriber`:

1. Decodes `msg.data` with `TextDecoder`.
2. Parses the decoded string with `JSON.parse()`.
3. Copies available NATS headers into a `StringMap`.
4. Awaits `process(data, attributes, msg)`.
5. Calls `logInfo`, if configured, after the callback resolves.

Parsing, header conversion, callback execution, and the success log are inside the per-message `try` block. An error is passed to `logError` and is not rethrown from that iteration. No explicit `ack()`, `nak()`, `term()`, or retry action is performed by this wrapper.

### Unsubscribing

```ts
unsubscribe(): void
```

This calls `unsubscribe()` on the subscription currently stored by the instance. It is a no-op if no subscription has been stored yet.

The class stores one `Subscription` reference. Avoid calling `subscribe()` repeatedly on the same instance: a later call replaces the stored reference, so `unsubscribe()` only targets the most recently stored subscription.

## Header handling

The same `StringMap` shape is used in both directions:

```ts
export interface StringMap {
  [key: string]: string
}

export type BuildHeaders = () => Promise<StringMap>
```

- On publish, `buildHeaders()` can create common or contextual headers asynchronously, and `publish(data, headers)` can add message-specific headers.
- On consume, `buildHeaders(msg)` iterates `msg.headers.keys()`, reads each value with `msg.headers.get(key)`, and copies non-null values into a plain object.
- The subscriber passes the plain map and original `Msg` to the processing callback.

The wrapper represents headers as one string per key. It does not expose a multi-value header structure through `StringMap`.

## Health checking

`NATSChecker` implements the following interface:

```ts
export interface HealthChecker {
  name(): string
  build(data: AnyMap, error: any): AnyMap
  check(): Promise<AnyMap>
}
```

### Constructor

```ts
new NATSChecker(
  connection: NatsConnection,
  service?: string,
  timeout = 4500,
)
```

- `connection`: the NATS connection to check.
- `service`: name returned by `name()`. Defaults to `"nats"`.
- `timeout`: maximum time to wait for `connection.flush()`, in milliseconds. Defaults to `4500`.

### Example

```ts
const natsHealth = new NATSChecker(natsConnection, "nats", 4500)

const healthName = natsHealth.name() // "nats"
const health = await natsHealth.check()
// On success: { status: "UP" }
// On failure: { status: "DOWN", error: "..." }
```

`check()` awaits `connection.flush()` through a timeout wrapper. It returns a health object rather than throwing when the flush rejects or the timeout is reached.

`build(data, error)` returns:

- Without an error: `{ status: "UP", ...data }`
- With an error: `{ status: "DOWN", error: errorMessage, ...data }`

Because `data` is spread after the default fields, callers can override `status` or `error` by supplying keys with those names. The built-in `check()` passes an empty object, so its own result uses the default values.

The timeout wrapper rejects when the timer fires; it does not cancel the underlying `connection.flush()` operation.

## API reference

### Types

| Type | Definition / purpose |
|---|---|
| `StringMap` | String-keyed map of string values, used for message headers. |
| `BuildHeaders` | `() => Promise<StringMap>`; asynchronously builds publisher headers. |
| `Log` | `(msg: any) => void`; logging callback. |
| `Process<T, R>` | Asynchronous subscriber callback receiving data, optional headers, and optional `Msg`. |
| `AnyMap` | String-keyed map with `any` values, used by health-check results. |
| `HealthChecker` | Interface with `name()`, `build()`, and `check()` methods. |

### Classes

| Class | Public methods |
|---|---|
| `Publisher<T>` | `publish(data, headers?)` |
| `Subscriber<T, R>` | `subscribe(process)`, `unsubscribe()` |
| `NATSChecker` | `name()`, `build(data, error)`, `check()` |

## Integration with message-processing

`Subscriber` is designed to call an application-provided asynchronous processor. A processor can be adapted as the callback; the `Subscriber` also supplies headers and the underlying NATS message if the application needs them.

For example, when a processor exposes a compatible `process(data, headers)` method:

```ts
const subscriber = new Subscriber<UserCreated, number>(
  natsConnection,
  "users.created",
)

void subscriber.subscribe((data, headers) => processor.process(data, headers))
```

The transport adapter and processing policy remain separate:

- `nats-plus` handles NATS subscription, JSON decoding, and header extraction.
- `message-processing` can handle validation, write operations, and retry strategies.
- The application connects them by supplying the processor callback.

## Scope and responsibilities

Based on this implementation, `nats-plus` provides a deliberately small NATS integration surface. It does not itself provide:

- NATS connection creation or connection configuration.
- Domain-level validation or schema validation.
- A retry policy, retry counter, or dead-letter queue.
- Explicit acknowledgement or negative-acknowledgement handling.
- Durable-consumer or JetStream configuration.
- A custom serializer or deserializer; JSON is used directly.
- Automatic shutdown orchestration for the connection or all subscriptions.

Applications that need these behaviors must implement them outside these classes or use the underlying `Msg` and NATS connection APIs directly.

## Implementation notes for maintainers

When extending this library, preserve the separation between transport concerns and application processing:

1. Keep the publisher and subscriber generic (`T`, `R`) rather than embedding application-specific models.
2. Keep broker headers represented by `StringMap` at the adapter boundary.
3. Keep processing behavior injectable through `Process<T, R>` rather than coupling the subscriber to a concrete processor.
4. Keep health reporting behind the `HealthChecker` interface.
5. Be explicit about message lifecycle behavior. The current subscriber does not issue explicit acknowledgements or retries.
6. Preserve the current JSON wire format unless a deliberate compatibility change is intended.

### Source-level details worth knowing

- `Publisher.publish()` creates a fresh header collection for each call.
- `buildHeaders()` is awaited for every publish; its result is not cached.
- Per-message headers are applied after builder headers.
- `Subscriber.subscribe()` awaits the async message-consumption loop; it is not a short-lived method that only registers a subscription.
- The subscriber logs successful receipt only after the processing callback resolves.
- The subscriber's info message currently contains the literal text `Received message from xxx '<subject>'`; `xxx` appears to be a placeholder in the implementation.
- `Process<T, R>`'s return value is awaited but otherwise ignored.
- The error handler in the subscriber logs and continues; this wrapper does not rethrow individual processing errors.
- `NATSChecker` defaults to a 4,500 ms timeout.

## Related Projects

The project is part of the **core-ts** ecosystem.

| Library | Responsibility                           |
|----------|------------------------------------------|
| [`health-service`](https://www.npmjs.com/package/health-service) | Health checks | 
| [`config-plus`](https://www.npmjs.com/package/config-plus) | Configuration |
| [`logger-core`](https://www.npmjs.com/package/logger-core) | Structured logging |
| [`validation-core`](https://www.npmjs.com/package/validation-core) | Data validation |
| [`rabbitmq-transport`](https://www.npmjs.com/package/rabbitmq-transport) | RabbitMQ transport and Health Check |
| [`activemq`](https://www.npmjs.com/package/activemq) | ActiveMQ transport and Health Check |
| [`kafka-plus`](https://www.npmjs.com/package/kafka-plus) | Kafka transport and Health Check |
| [`google-pubsub`](https://www.npmjs.com/package/google-pubsub) | Google Pubsub transport and Health Check |
| [`nats-plus`](https://www.npmjs.com/package/nats-plus) | NATS transport and Health Check |
| [`ibmmq-plus`](https://www.npmjs.com/package/ibmmq-plus) | IBM MQ transport and Health Check |
| [`redis-messaging`](https://github.com/core-ts/redis-messaging) | Redis Pubsub transport and Health Check |
| [`mysql2-core`](https://www.npmjs.com/package/mysql2-core) | MySQL access and Health Check |
| [`mongodb-kit`](https://www.npmjs.com/package/mongodb-kit) | MongoDB access and Health Check |

Each messaging library follows a similar API, making it easier to switch between brokers while keeping application code consistent.

## License

MIT

# nats-plus

A lightweight, type-safe, opinionated wrapper for NATS in TypeScript.

[`nats-plus`](https://www.npmjs.com/package/nats-plus) simplifies publishing and consuming JSON messages while providing a consistent API for enterprise applications. It hides low-level NATS details such as encoding, decoding, and header handling so application code can focus on business logic.

It intentionally does **not** provide:

- Retry policies
- Retry queues
- Validation
- Dead Letter Queue
- Business workflow

These responsibilities belong to the [`message-processing`](https://www.npmjs.com/package/message-processing) library.


## Features

* Lightweight wrapper over the official NATS client
* Type-safe publishers and subscribers
* Automatic JSON serialization and deserialization
* Header propagation
* Queue group support
* Simple health check for Kubernetes
* Minimal API with almost zero runtime overhead
* Suitable for microservices and event-driven architectures

## Installation

```bash
npm install nats-plus
```

## Requirements

* Node.js 18+
* A running NATS server

## Quick Start

### Create a Connection

```ts
import { connect } from "@nats-io/transport-node"

const connection = await connect({
  servers: "nats://localhost:4222",
})
```

---

## Publishing Messages

```ts
import { Publisher } from "nats-plus"

interface UserCreated {
  id: string
  name: string
}

const publisher = new Publisher<UserCreated>(
  connection,
  "users.created"
)

await publisher.publish({
  id: "1001",
  name: "John Doe",
})
```

---

## Consuming Messages

```ts
import { Subscriber } from "nats-plus"

interface UserCreated {
  id: string
  name: string
}

const subscriber = new Subscriber<UserCreated, void>(
  connection,
  "users.created"
)

subscriber.subscribe(async (user, headers) => {
  console.log(user)
  console.log(headers)
})
```

---

## Queue Groups

Multiple subscribers can share the same queue group.

```ts
const subscriber = new Subscriber<UserCreated, void>(
  connection,
  "users.created",
  "user-service"
)
```

Only one subscriber in the queue group receives each message.

---

## Custom Headers

Headers can be supplied for every published message.

```ts
await publisher.publish(
  user,
  {
    correlationId: "abc123",
    tenant: "tenant-a",
  }
)
```

The subscriber receives the same headers.

```ts
subscriber.subscribe(async (user, headers) => {
  console.log(headers?.correlationId)
  console.log(headers?.tenant)
})
```

---

## Global Headers

Applications often need headers such as:

* Correlation ID
* Trace ID
* Tenant
* Locale
* Authorization

Instead of passing them manually every time, provide a header builder.

```ts
const publisher = new Publisher<UserCreated>(
  connection,
  "users.created",
  async () => ({
    correlationId: currentCorrelationId(),
    tenant: currentTenant(),
  })
)
```

The generated headers are automatically merged with any headers supplied during publishing.

---

## Logging

Logging callbacks are optional.

```ts
const publisher = new Publisher<UserCreated>(
  connection,
  "users.created",
  undefined,
  console.error,
  console.log
)
```

The same applies to `Subscriber`.

---

## Health Check

`NATSChecker` provides a simple health check suitable for Kubernetes.

```ts
import { NATSChecker } from "nats-plus"

const checker = new NATSChecker(connection)

const result = await checker.check()

console.log(result)
```

Healthy response:

```json
{
  "status": "UP"
}
```

Unavailable response:

```json
{
  "status": "DOWN",
  "error": "NATS health check timeout after 4500 ms"
}
```

The checker uses `connection.flush()` with a configurable timeout to verify communication with the server.

---

## API

### Publisher

```ts
new Publisher<T>(
    connection,
    subject,
    buildHeaders?,
    logError?,
    logInfo?
)
```

#### publish

```ts
await publisher.publish(data)

await publisher.publish(data, headers)
```

---

### Subscriber

```ts
new Subscriber<T, R>(
    connection,
    subject,
    queue?,
    logError?,
    logInfo?
)
```

#### subscribe

```ts
subscriber.subscribe(async (data, headers) => {

})
```

#### unsubscribe

```ts
subscriber.unsubscribe()
```

---

### NATSChecker

```ts
const checker = new NATSChecker(connection)
```

```ts
await checker.check()
```

---

## Design Philosophy

`nats-plus` intentionally exposes a very small API.

Instead of requiring application code to work directly with:

* `Uint8Array`
* `TextEncoder`
* `TextDecoder`
* `Msg`
* `MsgHdrs`

the library provides strongly typed publishers and subscribers that automatically handle JSON serialization, deserialization, and headers.

The goal is to keep business code clean while remaining very close to the performance of the official NATS client.

---

# Transport Responsibilities

This library intentionally focuses on NATS transport.

It provides:

- Connection
- Publisher
- Subscriber
- Serialization
- Header conversion
- Health checking

It intentionally does **not** provide:

- Retry policies
- Retry queues
- Validation
- Dead Letter Queue
- Business workflow

These responsibilities belong to the Message Processing library.

---

# Architecture

```
 Business Application

         ↓

  Message Processing

--------------------------

     Validation
        Retry
  Dead Letter Queue
     Retry Count
       Logging

          ↓

         NATS

--------------------------

      Publisher
      Subscriber
       Headers
     Health Check

          ↓

@nats-io/transport-node

          ↓

    RabbitMQ Server
```

This separation keeps the RabbitMQ library small, reusable, and focused on transport concerns.

---

# Why Separate Transport from Processing?

Retry logic is not specific to NATS.

For example, the same business workflow can be implemented using:

- RabbitMQ
- Kafka
- Amazon SQS
- Azure Service Bus
- Google Pub/Sub

By keeping transport and processing separate, business logic remains independent of the messaging technology.

---

# Ecosystem

This library works naturally with the **Message Processing** library.

```
   NATS Server

        ↓

@nats-io/transport-node

        ↓

     nats-plus

        ↓

 message-processing

        ↓

 Business Services
```

The [`nats-plus`](https://www.npmjs.com/package/nats-plus) library handles transport.

The [`message-processing`](https://www.npmjs.com/package/message-processing) library handles:

- Validation
- Retry
- Retry queues
- Dead Letter Queue
- Error handling
- Logging

Together they provide a complete messaging solution while maintaining clear separation of responsibilities.

---

## Use Cases

* Microservices
* Event-driven architecture
* Domain events
* Integration services
* Background workers
* Message processing
* Kubernetes deployments

---

## Related Projects

The project is part of the **core-ts** ecosystem.

| Library | Responsibility                           |
|----------|------------------------------------------|
| [`health-service`](https://www.npmjs.com/package/health-service) | Health checks | 
| [`config-plus`](https://www.npmjs.com/package/config-plus) | Configuration |
| [`logger-core`](https://www.npmjs.com/package/logger-core) | Structured logging |
| [`validation-core`](https://www.npmjs.com/package/validation-core) | Data validation |
| [`rabbitmq-transport`](https://www.npmjs.com/package/rabbitmq-transport) | RabbitMQ transport and Health Check |
| [`activemq`](https://www.npmjs.com/package/activemq) | ActiveMQ transport and Health Check |
| [`kafka-plus`](https://www.npmjs.com/package/kafka-plus) | Kafka transport and Health Check |
| [`google-pubsub`](https://www.npmjs.com/package/google-pubsub) | Google Pubsub transport and Health Check |
| [`nats-plus`](https://www.npmjs.com/package/nats-plus) | NATS transport and Health Check |
| [`ibmmq-plus`](https://www.npmjs.com/package/ibmmq-plus) | IBM MQ transport and Health Check |
| [`redis-messaging`](https://github.com/core-ts/redis-messaging) | Redis Pubsub transport and Health Check |
| [`mysql2-core`](https://www.npmjs.com/package/mysql2-core) | MySQL access and Health Check |
| [`mongodb-kit`](https://www.npmjs.com/package/mongodb-kit) | MongoDB access and Health Check |

Each messaging library follows a similar API, making it easier to switch between brokers while keeping application code consistent.

---

## License

MIT
