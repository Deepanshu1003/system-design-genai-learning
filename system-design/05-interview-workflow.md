# Chapter 5: Repeatable Interview Workflow

Use this workflow for every system-design discussion.

## 1. Clarify requirements: 5–10 minutes

Ask about:

- Target users and regions
- Read/write operations
- Data volume and growth
- Latency requirements
- Availability expectations
- Consistency requirements
- Security and privacy
- Retention and deletion
- Scale-up timeline

Example questions:

- Is it read-heavy or write-heavy?
- Is strong consistency needed for every operation?
- Are we designing a prototype or global service?
- Which features are required for the first version?

## 2. Define a scope

List included and excluded features.

```text
Included:
- User creates posts
- Followers receive a feed
- Users upload images

Out of scope:
- Ads
- Advanced recommendations
- Machine-learning moderation
```

## 3. Estimate capacity

Estimate:

- Daily active users
- Reads per second
- Writes per second
- Peak multiplier
- Payload size
- Daily storage
- Five-year storage
- Bandwidth
- Cache size

Show formulas and round numbers.

## 4. Define APIs

Example:

```text
POST /posts
GET /users/{id}/posts
GET /users/{id}/feed
POST /messages
GET /messages/{conversation_id}
```

Include authentication and idempotency only where relevant.

## 5. Define data models

Describe:

- Primary and foreign keys
- Partition keys
- Important indexes
- TTL policies
- Data ownership
- Update frequency
- Historical retention

## 6. Draw the architecture

Include only necessary components:

- CDN
- Load balancer
- API servers
- Databases
- Cache
- Queue or stream
- Workers
- Object storage
- Monitoring

## 7. Explain request flows

Write a numbered read flow and write flow.

Example:

```text
Create post:
1. Client sends authenticated request.
2. API validates and creates an idempotency record.
3. Post metadata is stored in the database.
4. Media is uploaded to object storage.
5. A processing event is sent to a queue.
6. Workers generate thumbnails and index metadata.
```

## 8. Discuss scaling

Address:

- Service replication
- Database reads
- Database writes
- Partitioning
- Cache scaling
- Queue scaling
- Region scaling
- Cost

## 9. Discuss failures

For every important component, explain:

- Detection
- Failure behavior
- Retry policy
- Fallback
- Recovery
- Data loss risk

## 10. Close with trade-offs

Finish by comparing alternatives:

- SQL vs NoSQL
- Push vs pull fan-out
- Strong vs eventual consistency
- Synchronous vs asynchronous processing
- Local vs regional cache

## 45-minute structure

| Time | Activity |
|---|---|
| 0–5 | Clarify requirements |
| 5–12 | Estimate scale |
| 12–17 | APIs and data model |
| 17–32 | Architecture and flows |
| 32–40 | Scale and failures |
| 40–45 | Trade-offs and questions |
