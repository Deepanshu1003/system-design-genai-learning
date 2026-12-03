# Chapter 7: Data and Storage

## Database selection framework

Choose a database by answering:

1. What are the read patterns?
2. What are the write patterns?
3. How much data is stored?
4. Is there a natural partition key?
5. Which operations require strong consistency?
6. What joins are required?
7. Is the data relational?
8. What is the availability requirement?

## SQL design

Use SQL when:

- Tables have relationships.
- Transactions must be atomic.
- Complex filtering or joins are required.
- Schema validation is important.

Scale SQL by:

- Read replicas
- Connection pooling
- Index optimization
- Partitioning
- Caching
- Sharding only after simpler techniques are insufficient

## Key-value databases

Use for:

- Sessions
- Counters
- Feature flags
- Cache records
- User preferences
- High-volume simple lookups

Require a known key or partition key.

## Document databases

Use for:

- Flexible schemas
- Nested application objects
- Independent documents

Be cautious of:

- Large documents
- Cross-document transactions
- Unbounded arrays
- Access patterns that require joins

## Column databases

Use for:

- High write volume
- Time-series data
- Wide rows
- Partitionable immutable events

Queries should match the partition and clustering keys.

## Search databases

Use for:

- Full-text search
- Fuzzy matching
- Ranked results
- Faceted search

Keep the search index synchronized using outbox events or change streams.

## Object storage

Use for:

- Images
- Videos
- Backups
- Logs
- Documents

Store metadata in a database and the binary object in object storage.

## Data model example: social posts

```text
User
- id
- name
- profile_image_url
- created_at

Post
- id
- user_id
- content
- media_keys
- created_at

PostLike
- post_id
- user_id
- created_at

Follow
- follower_id
- followee_id
- created_at
```

Indexes:

- Posts by user and time
- Likes by post
- Follows by follower and followee

## Partition key design

A good partition key:

- Spreads traffic evenly
- Matches common queries
- Avoids unbounded partitions
- Does not depend on a single popular tenant

Common bad keys:

- Date only for all records
- Boolean fields
- Tenant only for one dominant tenant
- Auto-increment ID for ordered range queries

## Consistency in storage

Choose based on operation:

- Strong: payments and balances
- Bounded stale: leaderboards
- Eventual: social feed or view counts
- Read-your-writes: profile updates

Document what each API guarantees.

## Schema evolution

- Add backward-compatible fields.
- Write and read new and old formats during migration.
- Avoid blocking migrations on large tables.
- Define a TTL or deletion policy.

## Data checklist

- [ ] Primary key is defined.
- [ ] Partition key is identified.
- [ ] Main queries have indexes or a partition strategy.
- [ ] Retention is clear.
- [ ] Consistency is specified.
- [ ] Large blobs use object storage.
