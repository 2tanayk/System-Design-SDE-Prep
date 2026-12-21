# Publisher–Subscriber (Pub/Sub) Architecture

## 1. The Problem: Services Become Tightly Coupled

Imagine an Order Service needs to trigger several actions after an order is created:

- Send a notification
- Update inventory
- Record analytics
- Update loyalty points

A direct approach is for the Order Service to call each service synchronously. This creates tight coupling: the Order Service knows about every downstream service, and failures or slow responses can affect the original request.

## 2. What Is Pub/Sub?

**Publisher–Subscriber (Pub/Sub)** is a messaging pattern in which a publisher emits an event to a broker or topic, and multiple independent subscribers receive the event.

The publisher does not need to know who the subscribers are or how they process the event.

Key components:

- **Publisher:** Produces and publishes events.
- **Broker:** Receives and distributes messages.
- **Topic:** A named channel/category to which events are published.
- **Subscriber:** Consumes events from a topic.

Example event:

```json
{
  "eventId": "evt-101",
  "eventType": "OrderCreated",
  "orderId": "ORD-123",
  "userId": "USER-456",
  "amount": 2500
}
```

## 3. End-to-End Flow

1. The Order Service creates the order.
2. It publishes an `OrderCreated` event to the broker.
3. The broker makes the event available to subscribers.
4. Notification, Inventory, Analytics, and other subscribers process it independently.

The Order Service can complete its request without waiting for every downstream subscriber to finish.

## 4. Queue vs. Pub/Sub

These are different messaging patterns:

| Point-to-point queue | Pub/Sub |
|---|---|
| A job is typically processed by one competing consumer in a consumer group. | Multiple independent subscribers receive the event. |
| Useful for distributing work. | Useful for broadcasting events to interested services. |
| Example: one worker generates a PDF. | Example: several services react to `OrderCreated`. |

These are logical patterns; a broker may support both. The exact behavior depends on the broker and its configuration.

## 5. Pub/Sub with Kafka

Kafka implements this pattern using topics and consumer groups.

Suppose the Order Service publishes events to a topic named `order-events`. Three independent consumer groups subscribe:

- `notification-group`
- `inventory-group`
- `analytics-group`

Each group maintains its own progress, so each can consume the same events independently.

**Important:** Within a single Kafka consumer group, partitions are distributed among the group's consumers. Consumers in the same group do not each receive every message. Separate consumer groups independently consume the topic.

## 6. Adding a New Subscriber

Suppose the business later introduces Fraud Detection.

It can subscribe to `order-events` without requiring the Order Service to know about it or change its publishing logic.

This is a major benefit of Pub/Sub: publishers and subscribers can evolve independently, provided the event contract remains compatible.

## 7. Production Considerations

### Duplicate events and idempotency

A subscriber may receive the same event more than once, depending on delivery and retry behavior.

Consumers should be idempotent: processing the same event repeatedly should not cause the business operation to happen repeatedly. A common approach is to use a unique `eventId` and track processed events.

### Subscriber failure and recovery

If one subscriber is temporarily unavailable, other independent subscribers should continue processing.

The unavailable subscriber should be able to resume later, subject to the broker's retention, acknowledgement, retry, and delivery configuration. Failed messages may be routed to a Dead Letter Queue (DLQ), depending on the system.

### Ordering

Ordering guarantees depend on the broker and configuration. If order matters for a particular entity, events can be partitioned or keyed by an identifier such as `orderId`, so related events are handled in the intended order within that partition.

### Schema evolution

Events are contracts between producers and consumers. Add or change fields carefully, maintaining backward compatibility where possible, so an update by the publisher does not unexpectedly break existing subscribers.

### Eventual consistency

Subscribers process events asynchronously. Therefore, different services may reflect an event at different times. The system is often eventually consistent rather than immediately consistent across all services.

## 8. When to Use Pub/Sub

Use Pub/Sub when:

- One event needs to trigger multiple independent actions.
- Services should be decoupled from one another.
- A new consumer should be added without changing the publisher.
- Independent services need to process events asynchronously.
- You are building event-driven integrations or real-time systems.

It is not the right fit when the original request must synchronously return the result of all downstream work.

## 9. SDE-2 Interview Cheat Sheet

Be ready to explain:

1. Pub/Sub and the roles of publisher, broker, topic, and subscriber.
2. How Pub/Sub reduces coupling between services.
3. Pub/Sub vs. point-to-point queue semantics.
4. How Kafka consumer groups allow multiple independent subscribers.
5. Why a subscriber should be idempotent.
6. How a failed subscriber can recover without stopping other subscribers.
7. How ordering and schema evolution affect consumers.
8. Why asynchronous event propagation introduces eventual consistency.

**Core intuition:** A publisher announces that something happened; independent subscribers decide what to do about it. The publisher does not orchestrate every downstream action.
