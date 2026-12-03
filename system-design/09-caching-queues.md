# Chapter 9: Caching and Asynchronous Systems

## Caching goals

Caching improves:

- Read latency
- Database capacity
- Cost
- Tail latency

Caching may reduce consistency and add invalidation complexity.

## Cache design

For each cache entry define:

- Key format
- Value format
- Size
- TTL
- Consistency model
- Eviction policy
- Stampede protection

## Cache invalidation

Strategies:

- TTL expiration
- Write invalidation
- Event-based invalidation
- Versioned keys
- Time-bounded staleness

Avoid invalidating by complex database joins.

## Cache stampede

Many requests for an expired key can overload the database.

Mitigations:

- Request coalescing
- Lock or lease for refresh
- Randomized TTL
- Background refresh
- Negative caching

## Queues

Use queues for:

- Emails and notifications
- Image and video processing
- Imports
- Reports
- Third-party calls
- Database fan-out

## Queue semantics

At-least-once delivery is common:

- Message may be delivered multiple times.
- Consumer must be idempotent.
- Failures should retry safely.

Exactly-once behavior requires transactions or deduplication at the appropriate layer.

## Ordering

If strict ordering is needed:

- Partition by entity ID.
- Process one partition serially.
- Accept reduced parallelism for that partition.
- Define behavior for out-of-order events.

## Retries

Retry with:

- Exponential backoff
- Jitter
- Maximum attempts
- Dead-letter queue
- Retry-after metadata

Do not retry permanently invalid or unauthorized work.

## Dead-letter queues

Use a dead-letter queue for failed messages that need investigation or manual replay.

Record:

- Original payload
- Failure reason
- Attempt count
- Error timestamp
- Trace context

## Stream systems

Streams retain events for replay and multiple consumers.

Use when:

- Consumers need independent processing timelines.
- Events are used for analytics.
- Replay is required.
- Multiple consumer groups read the same log.

## Backpressure

Methods:

- Reject or delay intake.
- Scale consumers.
- Apply queue quotas.
- Reduce batch size.
- Shed nonessential work.

## Worker design

Workers should:

- Process in batches only when safe.
- Record heartbeats.
- Support graceful shutdown.
- Acknowledge after durable completion.
- Be horizontally scalable.
- Detect duplicate events.

## Exercise

Design a notification pipeline with:

- Millions of events per hour
- Email and push workers
- Duplicate events
- User preference filtering
- Retry and dead-letter handling
