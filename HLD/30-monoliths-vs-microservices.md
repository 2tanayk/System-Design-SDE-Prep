# Monoliths vs. Microservices

## 1. The Core Question

As an application grows, should all functionality remain in one deployable application, or should business capabilities be split into independently deployable services?

Consider an e-commerce application with User, Product, Order, Payment, Inventory, and Notification capabilities.

## 2. Monolithic Architecture

A **monolith** packages the application's functionality into one deployable application.

The code can still be organized into logical modules:

```text
Application
  |-- User Module
  |-- Product Module
  |-- Order Module
  |-- Payment Module
  |-- Inventory Module
  |-- Notification Module
```

These modules are packaged and deployed together. They often communicate through in-process method calls.

A monolith does not have to be poorly structured. A **modular monolith** can have clear module boundaries and well-defined internal interfaces while remaining one deployment unit.

## 3. Microservices Architecture

**Microservices** split an application into smaller services, each responsible for a business capability and independently deployable.

For example:

- User Service owns user-related functionality and data.
- Order Service owns order creation and lifecycle.
- Payment Service owns payment processing.
- Inventory Service manages stock.
- Notification Service sends notifications.

Services communicate through network APIs or asynchronous messaging. Each service can have its own codebase, deployment pipeline, runtime instances, and database.

The defining characteristic is independent deployability and ownership—not merely having multiple projects or APIs.

## 4. Key Differences

| Dimension | Monolith | Microservices |
|---|---|---|
| Deployment | Entire application | Individual services |
| Scaling | Usually scale the whole application | Scale individual services |
| Communication | Often in-process calls | Network calls or messaging |
| Data | Often shared database | Each service owns its data |
| Transactions | Easier local ACID transactions | Distributed transactions are harder |
| Failure isolation | Failures can affect the whole application | Better isolation, but failures can propagate |
| Complexity | Simpler operationally | More infrastructure and coordination |
| Team ownership | Often shared code/deployment ownership | Can support independent team ownership |

## 5. Why Choose Microservices?

### A. Independent scaling

Suppose an application receives:

- Product browsing: 10,000 requests/sec
- Order processing: 500 requests/sec
- Notification processing: 100 requests/sec

With a monolith, scaling the application generally means running more copies of the entire application, even if only product browsing needs more capacity.

With microservices, the Product Service can be scaled independently.

### B. Independent deployment

If the Notification Service needs a bug fix:

- In a monolith, the application is generally built, tested, and deployed as a whole.
- With microservices, the Notification Service can be built, tested, and deployed independently.

This reduces deployment coordination, provided service contracts remain compatible.

### C. Fault isolation

If Notification Service crashes, order creation should ideally continue.

However, microservices do not automatically guarantee fault isolation. If Order Service synchronously waits for Notification Service, a slow or unavailable notification service can still affect order creation.

Patterns such as timeouts, circuit breakers, retries with backoff, and bulkheads help prevent failure propagation.

## 6. Data Ownership: A Major Design Difference

A microservices architecture should avoid services directly accessing each other's database tables.

Problematic design:

```text
Order Service ------+
                    +---- Shared Database
Payment Service ---+
```

If Payment Service changes its schema, it may unintentionally break Order Service. The services are still tightly coupled through the database.

A better design gives each service ownership of its data:

```text
Order Service -------- Order DB
Payment Service ------ Payment DB
```

If Order Service needs payment information, it communicates through an API or consumes an event rather than querying Payment Service's tables directly.

### What happens to transactions?

In a monolith, related operations may participate in one local database transaction:

```text
BEGIN TRANSACTION
  Create Order
  Deduct Inventory
  Record Payment
COMMIT
```

In microservices, these operations may belong to different services and databases. One ordinary local database transaction cannot atomically cover all of them.

A commonly used solution is the **Saga pattern**:

- Break the business transaction into smaller local transactions.
- Each service commits its own transaction.
- If a later step fails, execute compensating actions for earlier steps.

## 7. The Hidden Cost of Microservices

| Challenge | Why it happens |
|---|---|
| Network latency | Services communicate over networks instead of in-process calls. |
| Partial failures | One service can fail while others remain healthy. |
| Data consistency | Data is distributed across independent databases. |
| Observability | One request may travel across multiple services. |
| Deployment complexity | Multiple services need CI/CD, configuration, and monitoring. |
| Testing | Integration and end-to-end testing become harder. |
| Service discovery | Services need to locate one another dynamically. |

For distributed request flows, correlation IDs, centralized logs, metrics, and distributed tracing help identify where a request failed.

## 8. Modular Monolith

A **modular monolith** is one deployable application with clearly separated internal modules.

Each module should have:

- A clearly defined responsibility.
- Ownership of its internal business logic.
- Well-defined interfaces.
- No direct access to another module's internal implementation.

It provides architectural boundaries without introducing network communication and distributed infrastructure.

For many new applications, a modular monolith is a sensible starting point. Extract modules into independent services when concrete scaling, ownership, deployment, or isolation requirements justify the added complexity.

## 9. When to Choose Which?

| Situation | Suitable starting point |
|---|---|
| Small team, early-stage product | Modular monolith |
| Unclear or rapidly changing requirements | Modular monolith |
| Small application with limited traffic | Modular monolith |
| Components have very different scaling needs | Microservices may help |
| Multiple teams need independent ownership and deployment | Microservices may help |
| Strong isolation requirements between business capabilities | Microservices may help |
| High traffic alone | Not sufficient reason to choose microservices |

A monolith can scale horizontally. High traffic by itself does not mean an application must become microservices.

## 10. Migrating from a Monolith

A common migration approach is the **Strangler Fig Pattern**:

1. Keep the existing monolith running.
2. Identify a capability that can be extracted.
3. Build it as an independent service.
4. Route relevant requests to the new service.
5. Gradually move functionality away from the monolith.
6. Retire the old implementation once migration is complete.

This avoids a risky all-at-once rewrite.

## 11. SDE-2 Interview Cheat Sheet

When asked why you would choose microservices over a monolith, discuss:

1. Independent deployment.
2. Independent scaling.
3. Fault isolation.
4. Independent technology and team ownership where justified.
5. Data ownership and service boundaries.

Also explain the trade-offs:

- Network communication and latency.
- Distributed transactions and eventual consistency.
- Observability and debugging.
- Infrastructure and operational complexity.

A strong answer does not blindly advocate microservices. It explains why the architecture is justified by the requirements.

## 12. Related Concept: Sharding vs. Database-per-Service

These concepts both involve multiple databases, but solve different problems.

### Sharding

Sharding splits one logical dataset across multiple database instances to distribute storage and query load.

Example: a users dataset is split across three shards using a shard key such as `user_id`.

```text
Users Dataset
  |-- Shard 1: users 1–33M
  |-- Shard 2: users 34–66M
  |-- Shard 3: users 67–100M
```

All shards collectively represent the same logical dataset. The application uses a shard key or routing mechanism to determine where a record belongs.

### Database-per-service

Each microservice owns data for its own business capability.

```text
User Service -------- User DB
Account Service ----- Account DB
Transaction Service - Transaction DB
Notification Service - Notification DB
```

These databases contain different business datasets.

### Comparison

| | Sharding | Database-per-service |
|---|---|---|
| Purpose | Scale a dataset | Separate business data ownership |
| Data | Same logical dataset | Different business datasets |
| Example | Users split across 3 DBs | Users, Accounts, Transactions in separate DBs |
| Main concern | Shard key, routing, rebalancing | Service boundaries, consistency, communication |

**They can coexist:** a microservice can own its database and shard that database as its data volume or workload grows.

## 13. Final Takeaway

- **Monolith:** One deployable application containing multiple capabilities.
- **Microservices:** Multiple independently deployable services, each owning a business capability.
- **Modular monolith:** One deployment with strong internal module boundaries.
- **Sharding:** Splitting one logical dataset across multiple databases.
- **Database-per-service:** Giving each service ownership of its own business data.

The architectural decision is about balancing independent scaling, deployment, and ownership against distributed-system complexity.
