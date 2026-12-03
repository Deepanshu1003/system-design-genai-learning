# Chapter 2: Core Building Blocks

## Reverse proxy and load balancer

A reverse proxy forwards requests to backend servers. It may also perform TLS termination, compression and caching.

A load balancer distributes traffic using strategies such as:

- Round robin
- Least connections
- Weighted routing
- Geographic routing
- Hash-based routing

### Practice

Design a load-balancing setup with two application servers and a health check that removes unhealthy instances.

## CDN

A CDN stores content near users.

Use it for:

- Images and videos
- Static JavaScript and CSS
- Downloadable files
- Public content with long cache times

Keep frequently changing or personalized content closer to application servers.

## Databases

### SQL

Good for:

- Structured data
- Relationships
- Transactions
- Complex queries
- Strong consistency

### NoSQL

Choose based on the access pattern:

- Key-value: Redis, DynamoDB
- Document: MongoDB
- Column: Cassandra
- Graph: Neo4j
- Search: Elasticsearch

Do not choose a database only because it is popular. Choose it for read, write, consistency and query requirements.

## Replication

Replication creates copies of data for availability or read capacity.

- **Primary/replica:** one primary accepts writes.
- **Multi-primary:** multiple nodes accept writes but need conflict handling.
- **Synchronous:** slower writes, stronger durability.
- **Asynchronous:** faster writes, possible replica lag.

## Partitioning and sharding

Partitioning divides data for scale or isolation.

A partition key determines where a record is stored. A poor key creates hot partitions.

Examples:

- Hash user ID
- Range by date
- Partition by region
- Partition by tenant

Avoid putting all recent records on one partition.

## Indexing

An index speeds read queries but increases write cost and storage.

Always consider:

- Query shape
- Cardinality
- Composite index order
- Write amplification
- Index maintenance

## Transactions

A transaction groups operations that must succeed or fail together.

Properties: ACID

- Atomicity
- Consistency
- Isolation
- Durability

Distributed transactions are more complex and often use sagas or the outbox pattern instead of one global transaction.

## Idempotency

An idempotent operation produces the same final result if repeated.

Example: a payment request includes an idempotency key. Repeating the request returns the original result instead of charging twice.

## Rate limiting

Use rate limits to protect services from overload.

Common algorithms:

- Fixed window
- Sliding window
- Token bucket
- Leaky bucket

Distributed limits usually require an atomic store such as Redis.

## Backups and disaster recovery

Define:

- **RPO:** maximum accepted data loss
- **RTO:** maximum accepted recovery time
- **Backup frequency:** how often snapshots are taken
- **Restore testing:** verification that backup recovery works

## Observability

- Logs: discrete event records
- Metrics: measurable numeric values
- Traces: end-to-end request paths

Alert on symptoms and set error-budget-based thresholds where possible.

## Practice projects

1. Build a caching API with Redis.
2. Build a token-bucket rate limiter.
3. Create a producer/consumer queue.
4. Build a URL shortener with PostgreSQL.
5. Create a leaderboard with Redis sorted sets.

## Chapter checklist

- [ ] I can explain replication strategies.
- [ ] I can select a database from an access pattern.
- [ ] I can identify a hot partition.
- [ ] I can implement idempotency.
- [ ] I understand RPO and RTO.
