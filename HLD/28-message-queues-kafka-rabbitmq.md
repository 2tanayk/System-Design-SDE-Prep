# Message Queues in System Design — Asynchronous Processing, Kafka and RabbitMQ

## 1. Why synchronous processing can fail

Consider a ride-sharing platform. When a ride is accepted, several downstream tasks may need to happen:

- Update the database.
- Charge the customer's payment method.
- Send push notifications or SMS.
- Update analytics and fraud-detection systems.

A synchronous implementation might call each downstream service as part of the ride-acceptance API request.

### Problems with synchronous processing

1. **High latency:** The user waits for the slowest downstream service to respond.
2. **Tight coupling:** If the notification service is unavailable, the entire ride-acceptance API may fail.
3. **Poor handling of traffic spikes:** A sudden surge in requests can overwhelm downstream services, databases or third-party APIs.

The user-facing operation becomes dependent on several systems that do not all need to finish before the API can respond.

## 2. What is a message queue?

A **message queue** is an asynchronous communication component placed between services. It decouples the sender from the receiver.

The main components are:

- **Producer (publisher):** The service that creates and sends messages to the queue.
- **Consumer (subscriber / worker):** A service that receives messages from the queue and processes them.
- **Broker:** The message-queue system itself. It stores messages in memory and/or on disk until they are consumed, according to the broker's configuration and guarantees.

### Basic flow

1. A producer writes a message such as `RideAccepted` to the queue.
2. The broker acknowledges that it has accepted the message.
3. The producer can return a quick response to the client, often `200 OK` or `202 Accepted`.
4. Consumers independently receive messages and process them at their own pace.

```text
Client
  |
  v
Ride Service (Producer)
  |
  | publishes RideAccepted
  v
Message Broker / Queue
  |
  +--------------------+
  |                    |
  v                    v
Notification Worker    Analytics Worker
  |
  v
Push notification / SMS
```

The key idea is that the producer does not have to wait for every downstream task to finish.

## 3. When should we use a message queue?

Introduce a message queue when the system needs one or more of the following:

### A. Asynchronous processing

Move slow tasks out of the critical user-facing request path.

Examples:
- Video transcoding.
- Sending emails.
- Generating PDFs.

The API can acknowledge the request while workers perform the longer-running task asynchronously.

### B. Decoupling services

The producer and consumer can evolve, deploy and fail independently.

For example, a temporary outage in the notification service does not have to make the ride-acceptance API fail, provided the message has been safely accepted by the broker.

### C. Traffic buffering / load leveling

A queue can absorb sudden traffic bursts so downstream services are not overwhelmed.

Example: during a ticket-sale rush, requests can be accepted and queued while workers process the resulting work at a sustainable rate.

### D. Reliability and retries

If a downstream service is temporarily unavailable, messages can remain available for later processing and consumers can retry failed work.

## 4. Delivery guarantees

A message broker and consumer workflow may provide different delivery guarantees.

### A. At-most-once

A message is delivered zero or one time.

- No duplicate delivery.
- A message can be lost if a consumer fails during processing.

### B. At-least-once

A message is retried until the consumer acknowledges it (`ACK`).

- Messages can be delivered more than once.
- Consumers must be prepared for duplicates.
- This is a common delivery model.

### C. Exactly-once

The goal is for each message's effect to be applied exactly once.

This is difficult to guarantee across distributed systems. A common practical approach is at-least-once delivery combined with **idempotent consumers**, so duplicate deliveries do not cause duplicate effects.

## 5. Handling duplicate messages: idempotency

With at-least-once delivery, a consumer may receive the same message more than once.

A consumer should therefore be **idempotent**: processing the same message multiple times should produce the same final result as processing it once.

### Example

Suppose a consumer processes a payment-related message. If it receives the same message twice, it must not charge the customer twice.

One approach:

1. Attach a unique `message_id` or `idempotency_key` to each message.
2. Before performing the side effect, check whether that ID has already been processed.
3. If it has, skip the duplicate.
4. Otherwise, perform the operation and record the ID as processed.

The processed-ID record and the side effect need to be coordinated carefully so a failure between them does not reintroduce duplicate effects.

## 6. Failed messages and Dead Letter Queues (DLQs)

What happens if a consumer repeatedly fails to process a malformed or corrupted message?

Such a message is sometimes called a **poison pill**. Repeatedly retrying it can waste resources and prevent healthy work from progressing.

### Retries with exponential backoff

Instead of retrying immediately, increase the delay between attempts.

Example:

```text
Attempt 1: wait 1 second
Attempt 2: wait 2 seconds
Attempt 3: wait 4 seconds
Attempt 4: wait 8 seconds
```

This avoids continuously overwhelming a service that may be recovering.

### Dead Letter Queue

After a configured number of failed attempts, move the message to a separate **Dead Letter Queue (DLQ)**.

The DLQ allows engineers to:

- Inspect failed messages.
- Investigate the cause.
- Alert on repeated failures.
- Correct the underlying issue and replay messages later where appropriate.

A DLQ prevents a repeatedly failing message from endlessly cycling through the normal processing path.

## 7. Visibility timeout

Some queue systems, such as Amazon SQS, use a **visibility timeout** to reduce the chance that multiple consumers process the same message simultaneously.

The flow is:

1. A consumer receives a message.
2. The queue temporarily hides that message from other consumers for the visibility-timeout duration.
3. If processing succeeds, the consumer sends an acknowledgement / deletes the message.
4. If the consumer crashes or does not acknowledge before the timeout expires, the message becomes visible again and another worker can receive it.

The timeout must be long enough for normal processing, or extended when supported. Visibility timeout does not remove the need for idempotent consumers: a message can still be delivered again.

## 8. Scaling consumers and preserving ordering

### Horizontal scaling

If messages arrive faster than one worker can process them, add more consumer instances to increase processing throughput.

```text
                 Message Queue
                 /     |     \
                v      v      v
             Worker  Worker  Worker
                A      B      C
```

### Ordering challenges

With multiple consumers processing messages concurrently, global FIFO ordering is not automatically preserved.

For example, two messages for the same order could be processed by different workers and complete in the wrong order.

### Partitioning by key

A common approach is to partition a queue or topic using a key such as `user_id` or `order_id`.

- Messages with the same key go to the same partition.
- A partition is consumed in order by its consumer.
- Different partitions can be processed concurrently.

This supports **per-key ordering** while allowing horizontal scaling across partitions. It does not imply a single global order across all partitions.

## 9. Backpressure

Backpressure becomes a problem when producers generate messages faster than consumers can process them.

The queue grows, potentially without bound, increasing processing delay and consuming storage.

Possible mitigations:

- **Auto-scale consumers** based on queue depth or consumer lag.
- **Rate-limit producers** so they do not overwhelm downstream processing.
- **Shed low-priority load** when the system is under pressure.

Queue depth and consumer lag are useful signals for determining whether consumers are keeping up.

## 10. SQS vs. RabbitMQ vs. Kafka

Be prepared to justify the technology choice based on the workload.

| Feature | Amazon SQS | RabbitMQ | Apache Kafka |
|---|---|---|---|
| Type | Managed cloud queue (AWS) | Traditional message broker | Distributed event-streaming log |
| Routing / model | Simple point-to-point queue; pair with SNS for fan-out | Complex routing with exchanges, bindings, fan-out and topics | Pub/sub through an append-only log and consumer groups |
| Message retention | Messages are deleted once acknowledged | Messages are deleted once acknowledged | Retained for a configured period (e.g. days or weeks); replayable |
| Throughput | High; managed service scales automatically | Moderate to high | Extremely high; designed for high-throughput streaming |
| Best used for | Simple asynchronous job queues with low operational overhead | Complex routing workflows, task queues and low-latency messaging | High-throughput event streaming, multiple independent consumers and event replay |

### Choosing between them

- **Need a simple managed task queue?** Consider Amazon SQS.
- **Need complex routing patterns?** Consider RabbitMQ.
- **Need high-throughput event streams, multiple independent consumers or replayability?** Consider Apache Kafka.

The choice should follow the requirements rather than defaulting to the most complex technology.

## 11. Interview checklist

When introducing a queue in a system-design interview:

1. **Justify the queue:** Explain whether it addresses asynchronous latency, service decoupling or traffic spikes.
2. **State the delivery guarantee:** Be explicit about at-most-once, at-least-once or the desired exactly-once effect.
3. **Mention idempotency:** Assume at-least-once delivery unless the design establishes otherwise, and explain how consumers handle duplicates.
4. **Handle failures:** Include retries with exponential backoff and a DLQ.
5. **Explain scaling and ordering:** Discuss consumer instances, partitions and per-key ordering where relevant.
6. **Address backpressure:** Monitor queue depth / consumer lag and control producer or consumer throughput.
7. **Choose the right technology:** SQS for simple managed queues, RabbitMQ for complex routing, Kafka for event streaming and replay.

## 12. Interview-ready summary

- **Message queue:** An asynchronous component that decouples producers from consumers.
- **Producer:** Publishes a message.
- **Consumer:** Processes a message independently.
- **Broker:** Accepts and holds messages until they are consumed.
- **Main benefits:** Asynchronous processing, decoupling, traffic buffering and retry-based reliability.
- **At-most-once:** Zero or one delivery; messages can be lost.
- **At-least-once:** Retries until acknowledgement; duplicates are possible.
- **Exactly-once:** Difficult across distributed systems; idempotent processing is commonly used to make duplicate deliveries have one effective result.
- **Idempotency:** Reprocessing the same message does not repeat its side effect.
- **DLQ:** Holds messages that fail after configured retries.
- **Visibility timeout:** Temporarily hides a received message; it becomes available again if not acknowledged in time.
- **Partitioning:** Enables parallel consumption while preserving ordering for messages with the same key.
- **Backpressure:** Occurs when producers outpace consumers.
- **SQS:** Simple managed queue.
- **RabbitMQ:** Flexible routing and task-queue workflows.
- **Kafka:** High-throughput event streaming, multiple consumers and replay.

**Remember:** A queue is not just a way to make an API return faster. It introduces asynchronous work, so the design must also account for delivery guarantees, duplicate processing, retries, ordering, scaling and backpressure.

## Source

- [Message Queues in System Design Interviews — Hello Interview](https://www.youtube.com/watch?v=1ISRd0bS714)
