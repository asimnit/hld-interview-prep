# High Level Design (HLD) Interview Prep

Study material for High Level Design / System Design interviews for Software Engineer roles.

Content targets both mid-level (SDE II) and senior (SDE III / Staff) bars — senior-only material is marked with **[Senior]**. Companion repo for class-level design: [lld-interview-prep](https://github.com/asimnit/lld-interview-prep).

## What is an HLD round?

A 45–60 minute interview where you design a large-scale system ("design a URL shortener", "design WhatsApp") out of services, databases, caches and queues, usually on a whiteboard, with little or no code. You are evaluated on:

| Signal | What the interviewer looks for |
| --- | --- |
| Requirement clarification | Functional vs. non-functional requirements, scope, what's out |
| Estimation | Rough traffic, storage and bandwidth numbers that drive the design |
| API & data model | Clear interfaces and a schema that fits the access patterns |
| High-level architecture | Sensible components and data flow, end to end |
| Deep dives | Going deep on the hard part: scaling, consistency, hot spots |
| Trade-offs | Naming alternatives and justifying choices (SQL vs. NoSQL, push vs. pull) |
| Reliability & operations | **[Senior]** failure modes, multi-region, monitoring, cost |

## How HLD differs from LLD

| | LLD | HLD |
| --- | --- | --- |
| Unit of design | Classes, interfaces, patterns | Services, databases, caches, queues |
| Output | Class diagram + working code | Architecture diagram + data flow |
| Key concerns | Extensibility, SOLID, patterns | Scale, availability, consistency, latency |
| Typical prompt | "Design a parking lot" | "Design Uber" |

## How to use this repo

1. Skim the topic catalog below and pick a track from [Study Schedules](#study-schedules).
2. Work through phases in order — fundamentals before building blocks, building blocks before case studies.
3. For every case study: attempt it on paper first (45 min timer), *then* read the write-up.
4. Tick the checkboxes below as you go.

---

## Topic Catalog

Tick boxes as topics are completed. Each topic gets its own write-up with: concept notes, diagrams, trade-offs, common pitfalls, and interview questions.

### Phase 1 — Fundamentals

| # | Topic | Key points | Done |
| --- | --- | --- | --- |
| 1.1 | [Life of a request](phase-1-fundamentals/1.1-life-of-a-request.md) | DNS → load balancer → app server → cache → database | [x] |
| 1.2 | [Networking basics](phase-1-fundamentals/1.2-networking-basics.md) | TCP vs. UDP, HTTP/1.1 vs. 2 vs. 3, TLS | [x] |
| 1.3 | [DNS](phase-1-fundamentals/1.3-dns.md) | resolution, TTLs, DNS-based load balancing | [x] |
| 1.4 | [Back-of-the-envelope estimation](phase-1-fundamentals/1.4-back-of-the-envelope-estimation.md) | latency numbers, QPS, storage, bandwidth | [x] |
| 1.5 | [Availability & reliability](phase-1-fundamentals/1.5-availability-and-reliability.md) | nines, SLA/SLO/SLI, single points of failure | [x] |
| 1.6 | [Scalability](phase-1-fundamentals/1.6-scalability.md) | vertical vs. horizontal, stateless services | [x] |

**Interview questions:** What happens when you type a URL into a browser? How many servers do you need for 10k QPS? What does 99.99% availability allow per month?

### Phase 2 — Building Blocks

| # | Topic | Key points | Done |
| --- | --- | --- | --- |
| 2.1 | [Load balancers](phase-2-building-blocks/2.1-load-balancers.md) | L4 vs. L7, round robin, least connections, health checks | [x] |
| 2.2 | [Caching](phase-2-building-blocks/2.2-caching.md) | cache-aside, write-through, write-back, eviction, invalidation | [x] |
| 2.3 | [CDN](phase-2-building-blocks/2.3-cdn.md) | push vs. pull, edge caching, static vs. dynamic content | [x] |
| 2.4 | [Reverse proxy & API gateway](phase-2-building-blocks/2.4-reverse-proxy-and-api-gateway.md) | routing, auth, rate limiting at the edge | [x] |
| 2.5 | [Message queues & pub/sub](phase-2-building-blocks/2.5-message-queues-and-pubsub.md) | Kafka vs. RabbitMQ vs. SQS, delivery guarantees | [x] |
| 2.6 | [Object/blob storage](phase-2-building-blocks/2.6-object-storage.md) | S3-style storage, metadata vs. content | [x] |
| 2.7 | [Search](phase-2-building-blocks/2.7-search.md) | inverted index, Elasticsearch basics | [x] |
| 2.8 | [Rate limiting](phase-2-building-blocks/2.8-rate-limiting.md) | token bucket, sliding window, distributed counters | [x] |
| 2.9 | [Unique ID generation](phase-2-building-blocks/2.9-unique-id-generation.md) | UUID, Snowflake, ticket servers | [x] |
| 2.10 | [Consistent hashing](phase-2-building-blocks/2.10-consistent-hashing.md) | virtual nodes, rebalancing | [x] |

**Interview questions:** Cache-aside vs. write-through — when would you pick each? How do you invalidate a cache? At-least-once vs. exactly-once delivery?

### Phase 3 — Data & Storage

| # | Topic | Key points | Done |
| --- | --- | --- | --- |
| 3.1 | [SQL vs. NoSQL](phase-3-data-and-storage/3.1-sql-vs-nosql.md) | relational, key-value, document, wide-column, graph | [x] |
| 3.2 | [Data modeling for scale](phase-3-data-and-storage/3.2-data-modeling-for-scale.md) | access patterns, denormalization | [x] |
| 3.3 | [Indexes](phase-3-data-and-storage/3.3-indexes.md) | B-tree vs. LSM tree, secondary indexes | [x] |
| 3.4 | [Replication](phase-3-data-and-storage/3.4-replication.md) | leader-follower, multi-leader, leaderless, replication lag | [x] |
| 3.5 | [Partitioning / sharding](phase-3-data-and-storage/3.5-partitioning-sharding.md) | range vs. hash, hot keys, resharding | [x] |
| 3.6 | [Transactions & isolation](phase-3-data-and-storage/3.6-transactions-and-isolation.md) | ACID, isolation levels, anomalies | [x] |
| 3.7 | [Consistency models](phase-3-data-and-storage/3.7-consistency-models.md) | strong, eventual, read-your-writes | [x] |
| 3.8 | [CAP & PACELC](phase-3-data-and-storage/3.8-cap-and-pacelc.md) | what the trade-off really means in practice | [x] |
| 3.9 | **[Senior]** [Consensus](phase-3-data-and-storage/3.9-consensus.md) | Raft/Paxos, leader election, quorums | [x] |
| 3.10 | **[Senior]** [Distributed transactions](phase-3-data-and-storage/3.10-distributed-transactions.md) | 2PC, Saga, transactional outbox | [x] |

**Interview questions:** How would you shard a users table? What happens to reads during replication lag? Why is CAP often misunderstood?

### Phase 4 — Communication & APIs

| # | Topic | Key points | Done |
| --- | --- | --- | --- |
| 4.1 | [REST vs. gRPC vs. GraphQL](phase-4-communication-and-apis/4.1-rest-vs-grpc-vs-graphql.md) | when each fits | [x] |
| 4.2 | [API design](phase-4-communication-and-apis/4.2-api-design.md) | pagination, idempotency keys, versioning | [x] |
| 4.3 | [Real-time communication](phase-4-communication-and-apis/4.3-real-time-communication.md) | polling, long polling, WebSockets, SSE | [x] |
| 4.4 | [Sync vs. async & event-driven design](phase-4-communication-and-apis/4.4-sync-vs-async-and-event-driven-design.md) | events, choreography vs. orchestration | [x] |
| 4.5 | [Monolith vs. microservices](phase-4-communication-and-apis/4.5-monolith-vs-microservices.md) | service boundaries, service discovery | [x] |
| 4.6 | **[Senior]** [Resilience patterns](phase-4-communication-and-apis/4.6-resilience-patterns.md) | timeouts, retries with backoff, circuit breakers, back-pressure | [x] |

**Interview questions:** How do you make a payment API safe to retry? WebSockets vs. SSE for a live scoreboard? When would you *not* split into microservices?

### Phase 5 — Reliability, Operations & Security

| # | Topic | Key points | Done |
| --- | --- | --- | --- |
| 5.1 | [Fault tolerance](phase-5-reliability-operations-security/5.1-fault-tolerance.md) | redundancy, failover, graceful degradation | [x] |
| 5.2 | [Observability](phase-5-reliability-operations-security/5.2-observability.md) | metrics, logs, traces, alerting | [x] |
| 5.3 | [Authentication & authorization](phase-5-reliability-operations-security/5.3-authentication-and-authorization.md) | sessions, JWT, OAuth2 | [x] |
| 5.4 | [Security basics](phase-5-reliability-operations-security/5.4-security-basics.md) | encryption in transit/at rest, secrets, abuse prevention | [x] |
| 5.5 | **[Senior]** [Multi-region & disaster recovery](phase-5-reliability-operations-security/5.5-multi-region-and-disaster-recovery.md) | active-active vs. active-passive, RPO/RTO | [x] |
| 5.6 | **[Senior]** [Batch vs. stream processing](phase-5-reliability-operations-security/5.6-batch-vs-stream-processing.md) | MapReduce, Spark, Flink, lambda/kappa | [x] |
| 5.7 | **[Senior]** [Cost & trade-off discussions](phase-5-reliability-operations-security/5.7-cost-and-trade-off-discussions.md) | build vs. buy, cost of scale | [x] |

### Phase 6 — Case Studies

Start with the guide: [How to approach a case study](phase-6-case-studies/6.0-how-to-approach-case-studies.md) (requirements → estimation → API → data model → architecture → deep dive → bottlenecks, plus time management, tools and a self-review checklist).

Attempt each in 45 min before reading the solution.

**Tier 1 — Warm-up**

| # | Problem | Core concepts | Done |
| --- | --- | --- | --- |
| 6.1 | [URL Shortener](phase-6-case-studies/6.1-url-shortener.md) | ID generation, read-heavy caching, redirects | [x] |
| 6.2 | [Pastebin](phase-6-case-studies/6.2-pastebin.md) | object storage, expiry, metadata DB | [x] |
| 6.3 | [Distributed Rate Limiter](phase-6-case-studies/6.3-distributed-rate-limiter.md) | token bucket, shared counters, Redis | [x] |
| 6.4 | [Notification System](phase-6-case-studies/6.4-notification-system.md) | queues, fan-out, retries, user preferences | [x] |
| 6.5 | [Web Crawler](phase-6-case-studies/6.5-web-crawler.md) | URL frontier, politeness, deduplication | [x] |

**Tier 2 — Standard**

| # | Problem | Core concepts | Done |
| --- | --- | --- | --- |
| 6.6 | [News Feed (Twitter/Facebook)](phase-6-case-studies/6.6-news-feed.md) | fan-out on write vs. read, celebrity problem | [x] |
| 6.7 | [Chat (WhatsApp)](phase-6-case-studies/6.7-chat-whatsapp.md) | WebSockets, message ordering, delivery receipts, presence | [x] |
| 6.8 | [Photo Sharing (Instagram)](phase-6-case-studies/6.8-photo-sharing.md) | blob storage, CDN, feed generation | [x] |
| 6.9 | [Video Streaming (YouTube/Netflix)](phase-6-case-studies/6.9-video-streaming.md) | transcoding pipeline, adaptive bitrate, CDN | [x] |
| 6.10 | [File Sync (Dropbox/Google Drive)](phase-6-case-studies/6.10-file-sync.md) | chunking, deduplication, sync conflicts | [x] |
| 6.11 | [Search Autocomplete](phase-6-case-studies/6.11-search-autocomplete.md) | trie, top-K, offline aggregation | [x] |
| 6.12 | Ride Hailing (Uber) | geospatial indexing, matching, location updates | [ ] |
| 6.13 | Ticket Booking (BookMyShow) | seat holds, consistency, high contention | [ ] |
| 6.14 | E-commerce Flash Sale | inventory contention, queues, oversell prevention | [ ] |

**Tier 3 — [Senior] Advanced**

| # | Problem | Core concepts | Done |
| --- | --- | --- | --- |
| 6.15 | Distributed Message Queue (Kafka) | partitions, replication, consumer groups, offsets | [ ] |
| 6.16 | Distributed Key-Value Store / Cache | consistent hashing, quorums, gossip | [ ] |
| 6.17 | Collaborative Editing (Google Docs) | OT vs. CRDT, real-time sync | [ ] |
| 6.18 | Payment System | idempotency, ledger, reconciliation, exactly-once effects | [ ] |
| 6.19 | Ad Click Aggregator / Top-K | stream processing, windowing, approximate counting | [ ] |
| 6.20 | Proximity Service (Yelp) | geohash, quadtree, read scaling | [ ] |
| 6.21 | Distributed Job Scheduler | leader election, at-least-once execution | [ ] |
| 6.22 | Real-time Leaderboard | sorted sets, sharded ranking | [ ] |

---

## Study Schedules

### 4-Week Standard Track (~1.5 hrs/day)

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Phase 1 + Phase 2 | Estimation cheat sheet; one-page notes per building block |
| 2 | Phase 3 + Phase 4 | Trade-off table: databases, replication, sharding, API styles |
| 3 | Phase 5 + case-study approach guide + Tier 1 | 5 warm-up designs on paper |
| 4 | Phase 6 Tier 2 | 6–8 standard designs, timed |

### 2-Week Crash Track (~2.5 hrs/day)

| Days | Focus |
| --- | --- |
| 1–2 | Phase 1 (estimation, scalability) + case-study approach guide |
| 3–5 | High-yield blocks: load balancers, caching, CDN, queues, sharding, replication, consistent hashing |
| 6–9 | Case studies 6.1, 6.4, 6.6, 6.7, 6.12, 6.13 |
| 10–12 | Case studies 6.9, 6.10, 6.11 + Phase 3.7–3.8 (consistency, CAP) |
| 13–14 | Mock interviews, review weak spots |

### 6-Week Senior Track

Weeks 1–4 as Standard, plus:

| Week | Focus |
| --- | --- |
| 5 | Senior topics (3.9, 3.10, 4.6, 5.5–5.7) + Tier 3 case studies 6.15–6.18 |
| 6 | Tier 3 case studies 6.19–6.22 + trade-off drills, failure-scenario deep dives |

---

## Master Question Bank

Cross-cutting questions asked after most HLD problems:

1. What are the read/write ratios and how did they shape your design?
2. Where is the single point of failure, and how do you remove it?
3. What happens when traffic grows 10x? 100x?
4. Which data needs strong consistency, and where is eventual consistency fine?
5. How do you handle a hot key or a celebrity user?
6. What happens if this component goes down mid-request?
7. How would you monitor this system and know it's healthy? **[Senior]**
8. How would you run this across multiple regions? **[Senior]**

---

## Progress Summary

| Phase | Topics | Done |
| --- | --- | --- |
| 1. Fundamentals | 6 | 6 |
| 2. Building Blocks | 10 | 10 |
| 3. Data & Storage | 10 | 10 |
| 4. Communication & APIs | 6 | 6 |
| 5. Reliability, Operations & Security | 7 | 7 |
| 6. Case Studies | 22 | 11 |
| **Total** | **61** | **50** |
