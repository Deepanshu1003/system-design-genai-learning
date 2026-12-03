# Chapter 12: Advanced Topics

## Stream processing

Streams process events continuously.

Common operations:

- Filtering
- Aggregation
- Windowing
- Joining
- Pattern detection
- Deduplication

Be explicit about event time versus processing time.

## Windowing

- Tumbling window
- Sliding window
- Session window
- Time bounded processing
- Late-arriving event handling

## Data platforms

- Data lake: raw large-scale data
- Data warehouse: structured analytics
- Lakehouse: managed lake and warehouse concepts
- OLTP: transactional operations
- OLAP: analytical queries

## Time-series databases

Use for:

- Metrics
- Events
- IoT measurements
- Financial ticks

Optimize for:

- Time-based partitioning
- Compression
- Downsampling
- Retention policies
- High-cardinality labels

## Security

- Authentication
- Authorization
- Least privilege
- Encryption in transit and at rest
- Secrets management
- Key rotation
- Audit logs
- Input validation
- DDoS protection
- Data residency

## DDoS and abuse protection

Use:

- CDN or edge filtering
- Rate limiting
- Bot detection
- Regional failover
- Request quotas
- Backpressure
- Circuit breakers

## Zero-downtime deployment

- Rolling deployment
- Blue-green deployment
- Canary deployment
- Backward-compatible schemas
- Automated rollback
- Health checks
- Feature flags

## Service discovery

- DNS or registry
- Health-based routing
- Fencing stale instances
- Region-aware routing

## Configuration management

Separate:

- Static environment configuration
- Feature flags
- Secrets
- Dynamic runtime configuration

## Chaos engineering

Test controlled failures:

- Stop instances
- Add network delay
- Break database connections
- Exhaust disk or memory
- Stop one region
- Corrupt cache entries

Always have a rollback and blast-radius limit.

## SLOs and error budgets

An SLO is a target service level.

Example:

```text
99.9% of requests complete in under 300 ms over 30 days.
```

An error budget is the remaining acceptable failure.

Use budgets for deployment and reliability decisions.

## Cost optimization

- Right-size compute
- Use spot capacity for safe workloads
- Cache frequently read data
- Compress payloads
- Lifecycle cold storage
- Reduce cross-region transfer
- Remove unused indexes and replicas

## Advanced practice prompts

- Kafka-like event platform
- DynamoDB-like database
- Global file system
- Real-time analytics
- Multi-region ecommerce
- Online auction
- Fraud detection pipeline
- Distributed tracing platform
