# Strangler Fig Migration Pattern

## 1. The problem

A legacy monolith may contain years of business logic and serve critical users. Replacing it all at once (a big-bang rewrite) is risky: the new system may take a long time to become production-ready, and a failed cutover can disrupt the entire application.

The **Strangler Fig Pattern** provides an incremental migration approach. The legacy system and the replacement system coexist while functionality is gradually moved.

## 2. Core idea

1. Introduce a routing layer in front of the legacy application.
2. Build one capability in the new system.
3. Validate it, then route the relevant requests to the new implementation.
4. Keep requests for unmigrated capabilities going to the legacy application.
5. Repeat until the legacy system is no longer needed.

The name comes from the strangler fig tree, which grows around an existing tree and gradually replaces it.

## 3. Example: migrating a banking monolith

Suppose the monolith contains three modules:
- Customer management
- Payments
- Transaction history

Initially, all requests go to the monolith.

### Stage 1 — Extract customer management

Build a Customer Service and route customer requests to it:
- `/customers/**` → Customer Service
- `/payments/**` → Legacy Monolith
- `/transactions/**` → Legacy Monolith

### Stage 2 — Extract payments

- `/customers/**` → Customer Service
- `/payments/**` → Payment Service
- `/transactions/**` → Legacy Monolith

### Stage 3 — Extract transaction history

Move the final capability. Once all functionality and dependencies have moved, the legacy monolith can be retired.

An API Gateway or reverse proxy can act as the routing layer and direct requests to the appropriate implementation.

## 4. Why use it?

- Avoids a risky all-at-once rewrite.
- Migration happens in smaller, testable increments.
- The existing application can continue serving unmigrated functionality.
- Problems can be isolated to the capability being migrated.
- The organization can gradually reduce its dependency on the legacy system.

## 5. Important challenges

### Data ownership and consistency

If both the new service and the monolith can modify the same customer records, ownership becomes unclear. This can cause conflicting updates, inconsistent data, and tightly coupled deployments.

A better migration direction is to establish a clear owner for each data set. Initially, the new service may access legacy-owned data through a controlled interface. Over time, ownership can move to the new service, and other services should use APIs or events rather than directly modifying its tables.

### Cross-service communication

A service that previously called an in-process method may now need an API call or event to communicate with another service. This introduces network latency and failure scenarios.

### Routing

The routing layer must reliably send each request to the implementation that currently owns that capability.

### Rollback

Traffic may be routed back to the legacy implementation if the new service fails, but this is safe only if the legacy implementation can handle the data and state changes made by the new service. Rollback needs to be designed, not assumed.

## 6. Strangler Fig vs. big-bang rewrite

| Big-bang rewrite | Strangler Fig |
|---|---|
| Replace everything at once | Replace capabilities incrementally |
| Large cutover | Gradual traffic migration |
| Higher concentrated migration risk | Risk is handled in smaller steps |
| Legacy remains until cutover | Both systems coexist temporarily |
| Rollback can be difficult | Individual changes may be easier to reverse |

## Interview-ready summary

To migrate a legacy monolith without disrupting the business, introduce a routing layer and incrementally extract capabilities into independently deployable services. Once each capability is implemented and validated, route its traffic to the new service while the remaining functionality continues running in the monolith. Pay particular attention to data ownership, consistency, service communication, observability, and rollback. Retire the legacy application only after its functionality and dependencies have been migrated.

**Key takeaway:** Strangler Fig is not simply splitting a monolith into services. It is a controlled, incremental migration strategy that reduces the risk of replacing a legacy system.
