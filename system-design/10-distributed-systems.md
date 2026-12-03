# Chapter 10: Distributed Systems

## Consistency models

### Strong consistency

After a successful write, subsequent reads observe it.

Costs:

- Higher latency
- Lower availability during partitions

### Eventual consistency

Reads may be temporarily stale.

Suitable for:

- Feeds
- View counters
- Search indexes
- DNS-like propagation

### Read-your-writes

A user sees their own writes even if other users may not yet.

### Causal consistency

Operations that causally depend on one another are observed in order.

## CAP theorem

Under a network partition, choose between:

- Consistency
- Availability

Partition tolerance is required for distributed systems. The practical trade-off is **CP vs AP** for each operation.

## Consensus

Consensus is used when nodes must agree on one value or leader.

Algorithms:

- Paxos
- Raft

Use managed consensus-backed coordination where possible. The difficult parts include leader changes, state transfer and split-brain prevention.

## Leader election

Only one leader should coordinate writes or jobs at a time.

High-quality leader systems use:

- A lease or term
- Fencing
- Quorum
- Health detection
- Deterministic failover

## Exactly once

True exactly-once delivery is difficult across an entire distributed system.

Common design:

- At-least-once transport
- Idempotency keys
- Database deduplication
- Transactional outbox
- Atomic state transitions

## Clock and ordering problems

Wall clocks are not perfectly synchronized.

Prefer:

- Database timestamps
- Sequence numbers
- Vector or logical clocks
- Event IDs
- Monotonic progress markers

## Split-brain

Split-brain occurs when multiple components believe they are leaders.

Prevent it with:

- Quorum
- Fencing tokens
- Consensus
- Lease expiration
- Shared state validation

## Multi-region systems

Decide:

- One active region or multiple active regions
- Data replication method
- Conflict resolution
- Regional failover
- Cross-region latency
- Data residency constraints

## Distributed transaction options

- Distributed lock
- Two-phase commit
- Saga with compensations
- Outbox pattern
- Idempotent state machine

Prefer avoiding a distributed transaction unless it is necessary.

## Design exercise

Design a distributed job scheduler that:

- Has 100,000 jobs
- Processes jobs once by default
- Prevents split-brain
- Handles worker crashes
- Supports retries
- Allows scheduled execution
