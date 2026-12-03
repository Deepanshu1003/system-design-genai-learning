# Chapter 3: Common System Patterns

## Cache-aside

```text
Application
  1. Read cache
  2. On miss, read database
  3. Store result in cache
```

Use for mostly read-heavy data.

Risks:

- Cache stampede
- Stale data
- Cache and database inconsistency

Mitigations:

- TTL
- Request coalescing
- Background refresh
- Negative caching

## Write-through cache

Every write updates the cache and the database.

Use when reads must immediately see newly written values.

## Write-behind cache

A write updates the cache first, and is asynchronously written to the database.

Benefits:

- Low write latency
- Write batching

Risks:

- Potential data loss
- Complex recovery
- Event ordering

## Event-driven architecture

```text
Producer → Queue/Stream → Consumers
```

Benefits:

- Decoupling
- Backpressure
- Independent scaling

Requirements:

- Event schemas
- Retry policy
- Dead-letter queue
- Idempotent consumers
- Ordering decisions

## CQRS

CQRS separates read and write models.

Use when reads and writes have substantially different scaling or modeling requirements.

Avoid for simple applications: it adds synchronization and consistency complexity.

## Saga pattern

A saga coordinates multiple local transactions and compensating actions.

Example: order payment flow

1. Reserve inventory.
2. Charge payment.
3. Arrange shipment.

If step 3 fails, release inventory and refund payment.

Use compensation instead of assuming distributed rollback.

## Outbox pattern

When updating a database and publishing an event, write both as part of one database transaction:

1. Update business data.
2. Insert an event into an outbox table.
3. Relay the outbox record to the queue.

This reduces lost-event problems caused by publishing after a database commit.

## Fan-out

### Push fan-out

Precompute and deliver updates for followers.

Benefits: fast reads.

Costs: expensive writes and many stale entries.

### Pull fan-out

Fetch data when a user opens the feed.

Benefits: lower write cost.

Costs: potentially expensive reads.

## Hot-key handling

A popular cache key can overload one server.

Solutions:

- Local caches
- Request coalescing
- Replicated cache keys
- Key sharding
- Popularity-aware routing

## Leader election

A leader coordinates work, but leader changes must handle split-brain scenarios.

Use a consensus system or managed coordination service when strong leader semantics are needed.

## Circuit breaker

Stop calling a failing dependency temporarily.

States:

- Closed: requests continue.
- Open: requests fail fast.
- Half-open: limited trial requests resume traffic.

## Bulkhead

Separate pools or resources so a failure in one area does not consume all capacity.

## Backpressure

When consumers cannot keep up, slow or reject producers rather than growing an unbounded queue.

## Practice problems

- News feed
- Notification system
- Pastebin
- Search autocomplete
- Ticket booking
- Ride-sharing location updates
- Distributed job scheduler
- Rate limiter

## Pattern checklist

For each problem ask:

- Which operation is read-heavy?
- Which operation can be asynchronous?
- Is the consumer idempotent?
- Which cache pattern fits?
- Is a distributed transaction avoidable?
- What is the hot-key risk?
