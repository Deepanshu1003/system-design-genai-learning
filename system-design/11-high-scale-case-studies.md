# Chapter 11: High-Scale Case Studies

Use these prompts as 60-minute designs. Start with requirements and estimates before selecting components.

## URL shortener

Key concerns:

- ID generation
- Hash collisions
- Redirect latency
- Custom URLs
- Expiration
- Analytics

Data choices:

- Key: short code
- Value: destination URL and metadata
- Cache popular mappings
- Database replicas for global reads

## News feed

Key choices:

- Pull, push or hybrid fan-out
- Ranking
- Pagination
- Feed cache
- Real-time updates
- Post deletion and privacy

For celebrities, use pull or hybrid fan-out to avoid millions of cache updates.

## Notification system

Flow:

```text
Event → Event Processor → Preference Filter → Queue
  → Email Worker
  → Push Worker
  → SMS Worker
```

Handle:

- Rate limits
- User preferences
- Duplicates
- Provider outages
- Delivery receipts
- Regional compliance

## Search autocomplete

- Prefix trie or search index
- Personalized and global suggestions
- Prefix caching
- Ranking
- Update propagation
- Low latency

## Ticket booking

- Inventory state
- Seat locking
- Reservation TTL
- Payment timeout
- Idempotency
- Reconciliation
- Queue for sale spikes

## Ride sharing

- Mobile location updates
- Geospatial indexes
- Partition by region
- Matching service
- ETA service
- Driver status
- Rider state

## Instagram

Main data:

- Users and follows
- Posts and media
- Feed and interactions
- CDN delivery

Scaling concerns:

- Media storage
- Image processing
- Feed fan-out
- Hot accounts
- Object storage and CDN

## WhatsApp

- WebSocket connections
- Stateful gateway servers
- Message queues
- Durable message storage
- Push notifications
- End-to-end encryption
- Offline delivery

## YouTube

- Object storage
- Upload processing
- Encoding pipeline
- CDN
- Metadata database
- Search and recommendation
- View and watch-time events

## Google Drive

- File chunking
- Metadata database
- Object storage
- Sync protocol
- Conflict resolution
- Sharing permissions
- Deduplication

## Payment system

- Idempotency
- Payment provider
- Ledger
- Two-party consistency
- Retry policy
- Webhook verification
- Reconciliation
- Auditability

## Evaluation criteria

For every case study, score:

- Requirements
- Capacity estimation
- Data model
- Architecture
- Scalability
- Failure handling
- Consistency
- Security
- Monitoring
- Trade-offs
