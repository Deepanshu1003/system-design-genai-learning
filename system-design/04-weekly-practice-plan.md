# Chapter 4: 12-Week Practice Plan

## Week 1: Fundamentals

### Learn

- Latency and throughput
- Scaling
- Load balancing
- Stateless services
- HTTP and DNS

### Build

Create a two-instance API behind a local load balancer.

### Design

- URL shortener
- Blog platform

### Deliverable

Draw both architectures and explain one bottleneck for each.

## Week 2: Databases and caching

### Learn

- SQL and NoSQL
- Replication
- Partitioning
- Indexes
- Cache patterns

### Build

Create a Redis-backed API with cache-aside behavior.

### Design

- File metadata service
- Pastebin

## Week 3: Queues and asynchronous work

### Learn

- Message queues
- Pub/sub
- Retries
- Dead-letter queues
- Idempotency

### Build

Implement a producer/worker system that retries failed jobs.

### Design

- Email notification system
- Video-processing pipeline

## Week 4: Consistency and partitioning

### Learn

- CAP trade-offs
- Consistency models
- Leader/follower databases
- Consistent hashing
- Hot partitions

### Design

- Distributed key-value store
- Global configuration service

## Week 5: API and feed systems

### Learn

- Pagination
- Fan-out
- Feed ranking
- Storage layout

### Design

- Social news feed
- Activity stream

## Week 6: Search and discovery

### Learn

- Search indexes
- Prefix indexes
- Tokenization
- Ranking
- Write propagation

### Design

- Search autocomplete
- Product search

## Week 7: Social and streaming systems

### Design

- Instagram
- YouTube
- Live video platform

### Add

- CDN
- Object storage
- Thumbnail generation
- View counting

## Week 8: Messaging systems

### Design

- WhatsApp
- Slack
- Group chat

### Add

- Presence
- Delivery receipts
- Offline messages
- Message ordering

## Week 9: Location-based systems

### Design

- Ride sharing
- Food delivery
- Nearby-place search

### Add

- Geospatial partitioning
- Location updates
- Matching queues
- ETA calculation

## Week 10: Distributed infrastructure

### Design

- Distributed cache
- Distributed job scheduler
- Kafka-like queue

### Add

- Partitioning
- Replication
- Failure detection
- Rebalancing

## Week 11: Storage and payments

### Design

- Google Drive
- Payment system
- Fraud detection pipeline

### Add

- Idempotency
- Reconciliation
- Audit logs
- Double-entry accounting

## Week 12: Mock interview and revision

Complete three 45-minute designs:

1. Easy: URL shortener or rate limiter.
2. Medium: Instagram or notification system.
3. Hard: distributed cache or payment platform.

After each design:

- Record weak areas.
- Redraw the architecture.
- Recalculate capacity.
- Add failure handling.
- Explain trade-offs in a 5-minute summary.
