

> **How to use this guide:** Each topic has subtopics (what to search/study) and interview questions (what interviewers actually ask). Don't memorize — understand the _why_.

---

## GAPS & MISSING TOPICS (Study These First)

These are important HLD topics **not in your current list** that frequently appear in SDE2 interviews:

---

### 1. Content Delivery Network (CDN)

**Subtopics to cover:**

- Push CDN vs Pull CDN
- Edge servers and PoPs (Points of Presence)
- Cache invalidation strategies in CDN
- CDN for static vs dynamic content
- CDN failover and origin fallback

**Interview Questions:**

- How would you reduce latency for a globally distributed app?
- When would you NOT use a CDN?
- How does a CDN handle cache invalidation at scale?

---

### 2. DNS (Domain Name System)

**Subtopics to cover:**

- Recursive vs Iterative DNS resolution
- DNS record types: A, CNAME, MX, TTL
- DNS-based load balancing
- GeoDNS for latency routing
- DNS caching and TTL tradeoffs

**Interview Questions:**

- Walk me through what happens when you type google.com
- How can DNS be used for failover?
- What are the tradeoffs of low TTL in DNS?

---

### 3. Database Sharding & Partitioning

**Subtopics to cover:**

- Horizontal vs Vertical partitioning
- Sharding strategies: Range, Hash, Directory-based
- Consistent hashing for sharding
- Hotspot problem and shard rebalancing
- Cross-shard queries and joins
- Resharding challenges

**Interview Questions:**

- How would you shard a users table?
- How do you handle a hot shard?
- What happens when you need to add a new shard?

---

### 4. Database Replication

**Subtopics to cover:**

- Master-Slave (Primary-Replica) replication
- Master-Master replication
- Synchronous vs Asynchronous replication
- Replication lag and read-your-writes consistency
- Failover and promotion strategies
- Leader election (Raft, Paxos basics)

**Interview Questions:**

- How do you handle replication lag in read replicas?
- What consistency guarantees does async replication break?
- How do you ensure no data loss during failover?

---

### 5. Consistent Hashing (Deep Dive)

**Subtopics to cover:**

- Virtual nodes (vnodes) and why they matter
- Adding/removing nodes without full rehashing
- Consistent hashing in Cassandra, DynamoDB, Redis Cluster
- Hotspot prevention with vnodes
- Consistent hashing vs Rendezvous hashing

**Interview Questions:**

- How does consistent hashing minimize data movement?
- What problem do virtual nodes solve?
- Design a distributed cache using consistent hashing

---

### 6. WebSockets & Real-Time Communication

**Subtopics to cover:**

- HTTP polling vs Long Polling vs SSE vs WebSockets
- WebSocket handshake (HTTP upgrade)
- Stateful nature of WebSocket connections
- Scaling WebSockets (sticky sessions, pub/sub relay)
- Heartbeats and connection management

**Interview Questions:**

- How would you design a live sports score update system?
- How do you scale WebSocket servers horizontally?
- When would you use SSE over WebSockets?

---

### 7. Blob/Object Storage

**Subtopics to cover:**

- Object storage vs Block storage vs File storage
- S3 architecture: buckets, keys, multipart upload
- Pre-signed URLs for secure access
- Storage classes (hot, warm, cold/archival)
- Chunking large files
- Deduplication and compression strategies

**Interview Questions:**

- Design a file upload system like Dropbox
- How do you handle large file uploads reliably?
- How would you generate thumbnails for uploaded images?

---

### 8. Search Systems (Elasticsearch / Inverted Index)

**Subtopics to cover:**

- Inverted index data structure
- TF-IDF and relevance scoring
- Tokenization, stemming, stop words
- Elasticsearch: shards, replicas, segments
- Full-text search vs DB LIKE queries
- Typeahead/autocomplete design

**Interview Questions:**

- Design a search feature for an e-commerce platform
- How would you implement typeahead suggestions?
- How does Elasticsearch handle near-real-time search?

---

### 9. Notification System Design

**Subtopics to cover:**

- Push notifications (APNs, FCM)
- Email delivery (SMTP, SES, retry/bounces)
- SMS delivery via third-party (Twilio)
- Fan-out strategies (at read vs at write)
- Notification deduplication and idempotency
- User preferences and opt-out handling

**Interview Questions:**

- Design a notification system for 100M users
- How do you handle notification storms (e.g. breaking news)?
- How do you guarantee exactly-once delivery?

---

### 10. Distributed Locking

**Subtopics to cover:**

- Why distributed locks are needed
- Redis-based locking (SET NX EX pattern)
- Redlock algorithm and its controversies
- Zookeeper-based locking (ephemeral nodes)
- Lock expiry and fencing tokens
- Lease-based locks

**Interview Questions:**

- How would you prevent double-booking in a ticketing system?
- What's wrong with using a single Redis node for distributed locking?
- What is a fencing token and when do you need one?

---

### 11. API Gateway

**Subtopics to cover:**

- API Gateway vs Load Balancer
- Request routing, auth, SSL termination
- Rate limiting at the gateway layer
- Request/Response transformation
- Circuit breaker at gateway level
- BFF (Backend for Frontend) pattern

**Interview Questions:**

- What's the difference between an API Gateway and a reverse proxy?
- How does an API Gateway help with microservices?
- What happens if the API Gateway becomes a single point of failure?

---

### 12. Circuit Breaker Pattern

**Subtopics to cover:**

- States: Closed, Open, Half-Open
- Fallback strategies (cache, default, degraded mode)
- Hystrix and Resilience4j (concepts)
- Timeouts and retry budgets
- Cascading failure prevention

**Interview Questions:**

- How would you prevent cascading failures in a microservices system?
- What's the difference between retry and circuit breaker?
- How does a circuit breaker know when to close again?

---

### 13. Service Discovery

**Subtopics to cover:**

- Client-side vs Server-side service discovery
- Service registry: Consul, Eureka, etcd
- Health checks and deregistration
- DNS-based vs API-based discovery
- Service mesh basics (Istio, Linkerd)

**Interview Questions:**

- How do microservices find each other?
- What happens when a service crashes — how is traffic rerouted?
- What is a service mesh and when would you use one?

---

### 14. Event-Driven Architecture

**Subtopics to cover:**

- Event sourcing vs traditional state storage
- CQRS (Command Query Responsibility Segregation)
- Event-driven vs request-response
- Event schema evolution and versioning
- Outbox pattern for reliable event publishing
- Dead letter queues (DLQ)

**Interview Questions:**

- What is the difference between event sourcing and CQRS?
- How do you ensure an event is published if the DB write succeeds but the queue publish fails?
- When would you choose event-driven over synchronous APIs?

---

### 15. Data Pipelines & Stream Processing

**Subtopics to cover:**

- Batch vs Stream processing
- Apache Flink / Spark Streaming (concepts)
- Lambda architecture vs Kappa architecture
- Watermarks and late event handling
- Exactly-once semantics in stream processing
- Change Data Capture (CDC)

**Interview Questions:**

- Design a real-time analytics dashboard
- What is the difference between lambda and kappa architecture?
- How do you handle out-of-order events in a stream?

---

### 16. Geo-Distributed Systems

**Subtopics to cover:**

- Multi-region active-active vs active-passive
- Cross-region replication tradeoffs
- Data residency and compliance requirements
- Conflict resolution in multi-region writes
- Latency-based routing
- Global load balancing

**Interview Questions:**

- How would you design a system that serves users in 5 continents?
- How do you handle writes in a multi-region setup?
- What is active-active and what are its consistency challenges?

---

### 17. Monitoring, Observability & Alerting

**Subtopics to cover:**

- The 3 pillars: Metrics, Logs, Traces
- Distributed tracing (OpenTelemetry, Jaeger, Zipkin)
- SLIs, SLOs, SLAs — definitions and differences
- Error budgets and burn rate
- Alerting strategies: threshold vs anomaly detection
- Structured logging

**Interview Questions:**

- How do you debug a latency spike in a microservices system?
- What is the difference between SLO and SLA?
- How would you design a monitoring system for 1000 services?

---

### 18. Data Warehousing & OLAP

**Subtopics to cover:**

- OLTP vs OLAP differences
- Star schema vs Snowflake schema
- Column-oriented storage (Redshift, BigQuery)
- ETL vs ELT pipelines
- Materialized views and pre-aggregation
- Data lakehouse concept

**Interview Questions:**

- How would you design the analytics backend for a ride-sharing app?
- Why is column storage better for analytical queries?
- What is the difference between a data lake and a data warehouse?

---

### 19. Coordination Services (ZooKeeper / etcd)

**Subtopics to cover:**

- Leader election using ZooKeeper
- Distributed configuration management
- Ephemeral vs persistent znodes
- Watchers and event notification
- etcd and Raft consensus
- Use cases: Kafka coordinator, HBase master

**Interview Questions:**

- How does Kafka use ZooKeeper?
- How would you implement leader election?
- What's the difference between ZooKeeper and etcd?

---

### 20. Networking Fundamentals (Deep Dive for HLD)

**Subtopics to cover:**

- TCP vs UDP tradeoffs in system design context
- Connection pooling
- Keep-Alive connections
- gRPC vs REST vs GraphQL
- HTTP/2 multiplexing and HTTP/3 (QUIC)
- Long polling, SSE, chunked transfer encoding
- Anycast routing

**Interview Questions:**

- When would you use UDP over TCP in a system design?
- What are the benefits of gRPC over REST?
- How does HTTP/2 improve on HTTP/1.1?

---

## YOUR EXISTING TOPICS — Key Subtopics to Know

---

### Network Protocols

- OSI vs TCP/IP layers (what lives where)
- TCP handshake, flow control, congestion control
- HTTP 1.1 vs 2 vs 3
- TLS handshake and certificate chain
- UDP use cases (DNS, video streaming, gaming)

---

### CAP Theorem

- Partition Tolerance is non-negotiable — why
- CP systems: HBase, ZooKeeper, etcd
- AP systems: Cassandra, DynamoDB, CouchDB
- PACELC theorem (extension of CAP)
- Tradeoffs during network partitions

---

### Microservices Design Patterns

- Strangler Fig pattern (migration strategy)
- Sidecar pattern
- Ambassador pattern
- Bulkhead pattern
- Saga vs 2PC for distributed transactions
- Service mesh vs API Gateway

---

### Scale from 0 to Million

- Single server → DNS → CDN → LB → DB replica
- Stateless web tier (horizontal scaling)
- Session storage externalization (Redis)
- Database read replicas and then sharding
- Message queues to decouple services

---

### Design URL Shortening Service

- Base62 encoding vs hash
- Collision handling strategy
- Bloom filter to check existing keys
- Redirect: 301 vs 302 (caching implications)
- Analytics: click tracking, geo, device

---

### Back of the Envelope Estimation

- Powers of 2 cheat sheet
- Latency numbers every engineer should know
- QPS estimation formula
- Storage estimation: bytes per entity × DAU × retention
- Bandwidth estimation

---

### Design Key-Value Store

- Hash table on single node
- Consistent hashing for distribution
- Replication factor and quorum (R + W > N)
- Conflict resolution: vector clocks, last-write-wins
- Compaction (LSM trees, SSTables)
- Gossip protocol for membership

---

### SQL vs NoSQL

- Normalization vs denormalization
- ACID vs BASE tradeoffs
- When to use document, columnar, graph, time-series DBs
- N+1 query problem
- Indexing strategies for each type

---

### Design WhatsApp / Chat System

- Message ID generation (Snowflake)
- Online presence and typing indicators
- Group chat fan-out strategies
- Message ordering guarantees
- End-to-end encryption overview
- Push notification for offline users

---

### Design Rate Limiter

- Token bucket vs leaky bucket vs sliding window
- Fixed window vs sliding window counter
- Distributed rate limiting with Redis
- Rate limit by IP, user, API key
- Headers: X-RateLimit-Remaining, Retry-After

---

### Design Idempotent POST API

- Idempotency key pattern
- Client-generated vs server-generated keys
- TTL for idempotency keys
- Storage backend for idempotency records
- Handling partial failures

---

### Design High Availability System

- SLA and nines of availability (99.9% = 8.7 hrs/year downtime)
- Active-active vs active-passive
- Health checks and self-healing
- Graceful degradation
- Chaos engineering concepts

---

### Kafka (Distributed Messaging Queue)

- Topics, partitions, consumer groups
- Offset management and at-least-once delivery
- Compacted topics
- Producer acks: 0, 1, all
- ISR (In-Sync Replicas)
- Consumer lag monitoring
- Kafka Streams vs Kafka Connect

---

### Proxy vs Reverse Proxy

- Forward proxy use cases (privacy, caching, filtering)
- Reverse proxy use cases (LB, SSL termination, WAF)
- Nginx vs HAProxy
- mTLS with reverse proxy

---

### Load Balancer & Algorithms

- L4 vs L7 load balancing
- Round robin, weighted round robin, least connections
- IP hash (sticky sessions)
- Health check types (active, passive)
- Global Server Load Balancing (GSLB)

---

### Distributed Caching System

- Cache-aside vs write-through vs write-back vs write-around
- Cache eviction: LRU, LFU, FIFO
- Cache stampede / thundering herd problem
- Cache penetration and hot key problem
- Redis vs Memcached tradeoffs
- Redis data structures for system design

---

### Distributed Transactions (2PC, 3PC, SAGA)

- 2PC coordinator failure scenarios
- 3PC and its network partition problem
- SAGA: choreography vs orchestration
- Compensating transactions
- Eventual consistency model

---

### Database Indexing

- B-tree vs LSM-tree internals
- Clustered vs non-clustered index
- Composite indexes and prefix rule
- Index on write vs read tradeoffs
- Partial indexes, covering indexes
- Index bloat

---

### Distributed Concurrency Control

- Optimistic vs Pessimistic locking
- MVCC (Multi-Version Concurrency Control)
- Serializable vs Snapshot isolation
- Write skew and phantom reads
- CAS (Compare-and-Swap) operations

---

### Two-Phase Locking (2PL)

- Growing phase vs Shrinking phase
- Strict 2PL vs Rigorous 2PL
- Deadlock detection vs prevention
- Wound-Wait vs Wait-Die schemes

---

### OAuth 2.0

- Grant types: Authorization code, Implicit, Client credentials, Device flow
- Access token vs Refresh token
- JWT structure (header, payload, signature)
- PKCE for public clients
- OpenID Connect (OIDC) on top of OAuth 2.0
- Token storage best practices (no localStorage)

---

## Interview Strategy Tips

- **Always clarify requirements first** — functional vs non-functional (scale, latency, consistency)
- **State assumptions out loud** — DAU, QPS, read/write ratio
- **Start high level, then drill down** — don't jump to DB schema in minute 1
- **Justify your choices** — "I chose Cassandra because we need AP over CP here"
- **Acknowledge tradeoffs** — no design is perfect; show you know the downsides
- **Bottleneck-first thinking** — where does your design break at 10x scale?

---

_Last updated: 2026 | Target: SDE2 System Design Interviews_