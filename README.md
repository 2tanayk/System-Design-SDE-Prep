# System-Design-SDE-Prep

System design notes for SDE preparation, organized in the order of the study roadmap. The track covers **High-Level Design (HLD)** first, then **Low-Level Design (LLD)**. Notes focus on intuition, dry runs, practical examples, tradeoffs, and interview-ready summaries.

## Contents

### Part 1 — High-Level Design (HLD)

#### Week 1 — Fundamentals + Databases
- [Serverless vs. Serverful](HLD/01-serverless-vs-serverful.md)
- [Horizontal vs. Vertical Scaling](HLD/02-horizontal-vs-vertical-scaling.md)
- [Application & Database Optimizations Before Scaling](HLD/03-application-database-optimizations.md) *(supplementary topic)*
- [Threads — OS-Level Fundamentals](HLD/04-threads.md)
- [Pages, Virtual Memory & JVM Memory Basics](HLD/05-pages-and-memory-paging.md)
- [How the Internet Works — DNS, TCP, TLS, HTTP](HLD/06-how-the-internet-works.md)
- [SQL vs. NoSQL Databases](HLD/07-sql-vs-nosql.md)
- [In-Memory vs. Disk-Based Databases](HLD/08-in-memory-vs-disk-based-databases.md)
- [Database Replication](HLD/09-data-replication-and-migration.md)
- [Data Migration & Schema Version Control](HLD/10-database-migrations-and-schema-version-control.md)
- [Data Partitioning — range and hash; indexes vs. other strategies](HLD/11-data-partitioning-and-choosing-indexes.md)
- [Sharding — key selection and hot-shard problem](HLD/12-sharding-key-selection-and-hot-shards.md)

#### Week 2 — Consistency, Availability + Cache
- [Data Consistency Levels — strong, eventual, causal](HLD/13-data-consistency-levels.md)
- [PostgreSQL Transaction Isolation — MVCC, locks, anomalies, and experiments](HLD/14-postgresql-transaction-isolation-levels.md)
- [CAP Theorem — Consistency, Availability, and Partition Tolerance](HLD/15-cap-theorem.md)
- [Caching Fundamentals — Redis, Memcached, and Use Cases](HLD/16-caching-fundamentals-redis-memcached.md)
- [Cache Write Policies — Write-Through, Write-Back, and Write-Around](HLD/17-cache-write-policies.md)
- [Cache Replacement & Eviction Policies — LRU, LFU, SLRU, FIFO, and TTL](HLD/18-cache-replacement-and-eviction-policies.md)
- [Content Delivery Networks (CDNs) — Edge Caching, DNS Routing, Cache Keys, and Origin](HLD/19-content-delivery-networks-cdns.md)

#### Week 3 — Networking + Load Balancers
- [TCP vs. UDP — Transport Protocols, Ports, and Sockets](HLD/20-tcp-vs-udp.md)
- [HTTP/1.1 vs. HTTP/2 vs. HTTP/3 and HTTPS — Multiplexing, QUIC, TLS, and ALPN](HLD/21-http-versions-and-https.md)
- [WebSockets — Persistent, Bidirectional Communication](HLD/22-websockets.md)
- [WebRTC and Video Streaming — Real-Time Media vs. Scalable Video Delivery](HLD/23-webrtc-and-video-streaming.md)
- [Load Balancers and Load-Balancing Algorithms — Round Robin, Least Connections, Weighted Round Robin, IP Hash](HLD/24-load-balancers-and-load-balancing-algorithms.md)
- [Consistent Hashing — Hash Rings, Minimal Remapping, and Virtual Nodes](HLD/25-consistent-hashing.md)
- [Proxies vs. Reverse Proxies — Forward Proxy, Reverse Proxy, and Load Balancing](HLD/26-proxies-vs-reverse-proxies.md)
- [Rate Limiting — Fixed Window, Token Bucket, Sliding Window, and Redis](HLD/27-rate-limiting-token-bucket-and-sliding-window.md)

#### Week 4 — Message Queues + Monoliths vs. Microservices
- [Message Queues — Asynchronous Processing, Delivery Guarantees, Kafka, RabbitMQ and SQS](HLD/28-message-queues-kafka-rabbitmq.md)
- [Publisher–Subscriber (Pub/Sub) Architecture](HLD/29-publisher-subscriber-pub-sub.md)
- [Monoliths vs. Microservices](HLD/30-monoliths-vs-microservices.md)
- [Single Points of Failure (SPOF)](HLD/31-single-points-of-failure.md)
- [Avoiding Cascading Failures — Timeouts, Retries, Circuit Breakers & Bulkheads](HLD/32-avoiding-cascading-failures.md)
- [Docker Images, Containers & Kubernetes](HLD/33-docker-images-containers-and-kubernetes.md)
- [Strangler Fig Migration Pattern](HLD/34-strangler-fig-migration-pattern.md)

#### Week 5 — Monitoring, Security + Tradeoffs
- Structured Logging and Monitoring Metrics
- Anomaly Detection
- JWT — access tokens vs. refresh tokens; JWT vs. sessions
- SSO and OAuth
- Encryption — at rest vs. in transit; symmetric vs. asymmetric
- Push vs. Pull Architecture
- Consistency vs. Availability
- SQL vs. NoSQL — revisit
- Memory vs. Latency
- Throughput vs. Latency
- Accuracy vs. Latency

### Part 2 — Low-Level Design (LLD)

#### Week 6 — OOP Fundamentals + Design Patterns
- OOP Principles — encapsulation, abstraction, inheritance, polymorphism
- SOLID Principles
- Creational Patterns — Singleton, Factory
- Structural Patterns — Proxy, Bridge
- Behavioral Patterns — Strategy, Command, Observer

#### Week 7 — Concurrency + UML + API Design
- Thread Safety and Spring Singleton Beans
- Pessimistic vs. Optimistic Locking
- Producer–Consumer Pattern
- Race Conditions and Synchronization — synchronized, volatile
- UML Class Diagrams
- UML Sequence Diagrams
- API Design, DTOs vs. Entities, Versioning
- Clean Code — DRY, SRP, avoiding God classes

#### Weeks 8–9 — Practice Problems
1. Tic-tac-toe or Chess
2. Splitwise App
3. Parking Lot
4. Elevator System
5. Notification System
6. Food Delivery App
7. Movie Ticket Booking System
8. URL Shortener
9. Logging Framework
10. Rate Limiter

---

## How to study each topic

For each topic, understand the problem it solves, build the core idea from first principles, dry-run a concrete example, compare alternatives and tradeoffs, connect it to real systems, and finish with an interview-ready summary. Notes are added after the topic has been discussed and understood.
