# Chapter 8: Scalability and Reliability

## Scaling APIs

An API service is generally easy to scale horizontally if it is stateless.

Requirements:

- External session storage
- Shared configuration
- Fast health checks
- Graceful shutdown
- Bounded timeouts
- Backpressure

## Scaling databases

Start with:

1. Indexes
2. Query optimization
3. Connection pooling
4. Cache
5. Read replicas
6. Partitioning
7. Sharding

Do not introduce sharding before identifying a real bottleneck.

## Replication

Replication improves availability and read scaling but introduces:

- Replica lag
- Failover delay
- Conflict handling
- Split-brain risk

## Failover

A failover process should:

1. Detect failure.
2. Stop routing to the failed primary.
3. Promote a replica.
4. Reconfigure clients or routing.
5. Verify data and resume writes.

Prefer managed database failover when the team does not operate a consensus system.

## Load balancing

The load balancer should:

- Remove unhealthy hosts.
- Enforce timeouts.
- Limit connections.
- Route by region or capability.
- Preserve or terminate sticky sessions deliberately.

## Timeouts

Every external call needs a timeout.

Timeout values should consider:

- Network latency
- Dependency latency
- Tail latency
- Retry count
- Overall request deadline

## Retries

Only retry safe operations or use idempotency keys.

Use exponential backoff and jitter to avoid a retry storm.

## Circuit breakers

Use circuit breakers when dependency failures could consume all worker capacity.

## Graceful degradation

When one feature fails, preserve core functionality.

Examples:

- Show cached feed instead of recalculating.
- Disable recommendations.
- Display an unavailable badge for personalized results.
- Return a partial response.

## Disaster recovery

Plan for:

- Availability-zone failure
- Region failure
- Corrupt data
- Accidental deletion
- Ransomware or unauthorized writes
- DNS and dependency failure

## Backup strategy

- Automated snapshots
- Point-in-time recovery
- Cross-region copies
- Restore drills
- Encryption and access control

## Resilience checklist

- [ ] Stateless application nodes
- [ ] Health checks
- [ ] Bounded retries
- [ ] Timeouts
- [ ] Circuit breakers
- [ ] Replication and failover
- [ ] Backups and restore test
- [ ] Graceful degradation
- [ ] Regional or zone failure analysis
