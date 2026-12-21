# Single Points of Failure (SPOF)

## 1. What Is a Single Point of Failure?

A **Single Point of Failure (SPOF)** is a component whose failure can make the entire system, or a critical part of it, unavailable.

Example:

```text
Users
  |
  v
Single Application Server
  |
  v
Database
```

If the only application server crashes, users cannot access the application—even if the database is healthy.

## 2. Common SPOFs

| Component | Impact if it fails |
|---|---|
| Single application server | Application becomes unavailable |
| Single database instance | Data operations may become unavailable |
| Single load balancer | Traffic cannot reach healthy application instances |
| Single Redis instance | Cache-dependent operations may fail |
| Single message broker | Message publishing or consumption may stop |
| Single availability zone | Components hosted there may become unavailable |

Having multiple application servers does not automatically make the architecture highly available. Every critical dependency needs to be examined.

## 3. Eliminating SPOFs Through Redundancy

The general approach is **redundancy**: deploy multiple instances or provide alternative resources so another can continue operating when one fails.

### A. Application server redundancy

Run multiple application instances behind a load balancer.

```text
Users
  |
Load Balancer
  |
  +---- App 1
  +---- App 2
  +---- App 3
```

If App 1 crashes, the load balancer stops routing traffic to it, while App 2 and App 3 continue serving requests. Capacity is reduced, but the system can remain available.

This is application-level redundancy.

However, a single load balancer is still a SPOF.

### B. Database redundancy

A common approach is primary-replica replication.

```text
Application
    |
Primary Database (writes)
    |
 Replication
   /     \
Replica 1  Replica 2
```

If the primary fails:

1. A replica can be promoted to become the new primary.
2. The application redirects writes to the new primary.
3. The system resumes normal operation.

This process is called **failover**.

Important considerations:

- With asynchronous replication, recent writes might not have reached a replica.
- Failure detection and promotion take time.
- The application must reconnect to the new primary.
- Split-brain must be prevented: two nodes should not both believe they are primary.

Replication improves availability, but does not automatically guarantee zero data loss or zero downtime.

### C. Load balancer redundancy

If there is only one load balancer, it remains a SPOF.

One solution is an active-standby arrangement:

```text
Users
  |
  +---- LB 1 (Active)
  |
  +---- LB 2 (Standby)
             |
       Takes over on failure
```

The surviving load balancer must be reachable after failover. Mechanisms can include a virtual IP, DNS failover, or a managed load-balancing service with built-in redundancy.

Simply deploying two load balancers is not enough if clients can only reach the failed one.

## 4. Redundancy vs. High Availability

These concepts are related but different:

- **Redundancy:** Having duplicate components or alternative resources.
- **High Availability (HA):** Designing the system to remain operational despite component failures, with minimal downtime.

For example, two database replicas provide redundancy. But if failover requires an administrator to intervene for 30 minutes, availability may still be poor.

HA requires:

- Failure detection
- Automatic or controlled failover
- Health checks
- Recovery mechanisms
- Monitoring and testing

## 5. Failure Domains

Having multiple instances is not enough if they share the same failure domain.

Problematic arrangement:

```text
One Physical Machine
  |-- App 1
  |-- App 2
  |-- App 3
```

If that machine fails, all three application instances go down.

A stronger arrangement distributes instances across separate machines, racks, or availability zones:

```text
Availability Zone 1     Availability Zone 2     Availability Zone 3
      App 1                   App 2                   App 3
```

An availability-zone failure should not take down every instance.

This is called **failure-domain isolation**. The same principle applies to databases, caches, message brokers, and other critical infrastructure.

## 6. How to Think About SPOFs in an Interview

For every critical component, ask:

1. What happens if this component crashes?
2. Is there another instance that can take over?
3. How will traffic be redirected?
4. How quickly will the failure be detected?
5. Can data be lost during failover?
6. Are the redundant components in separate failure domains?

Do not simply say, "I'll deploy two instances." Explain how the surviving instance takes over and what limitations remain.

## 7. Example: Identify Remaining SPOFs

Consider this architecture:

- One load balancer
- Three application servers
- One primary PostgreSQL database
- Two read replicas

Potential SPOFs:

- **Load balancer:** Only one instance routes incoming traffic.
- **Primary database:** If it fails, writes may become unavailable until a replica is promoted.

The application servers have redundancy, but the load balancer and primary database still need a failover strategy.

## 8. SDE-2 Interview Takeaways

- A SPOF is a component whose failure can make a critical part of the system unavailable.
- Redundancy is the common way to remove individual component dependencies.
- Failover moves work to a healthy component when another fails.
- Health checks and failure detection are necessary for effective failover.
- Replication can improve availability but asynchronous replication may lose recent writes.
- Redundant instances should be distributed across failure domains.
- Redundancy alone does not guarantee high availability; recovery time and failover behavior matter.

**Core intuition:** Do not design a system that depends on one instance of a critical component. Also ensure the backups do not share the same failure domain.
