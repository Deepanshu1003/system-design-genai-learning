# Chapter 6: Capacity Estimation

## Basic formulas

```text
QPS = operations per day / 86,400
Peak QPS = average QPS × peak factor
Read QPS = total QPS × read proportion
Write QPS = total QPS × write proportion
Daily storage = writes per day × average object size
Yearly storage = daily storage × 365
Bandwidth = bytes per second × 8
```

For GenAI systems, add these estimates:

```text
Input tokens/second = requests/second × average input tokens
Output tokens/second = requests/second × average output tokens
Total tokens/request = input tokens + output tokens
Concurrent generations ≈ requests/second × average generation duration
Token cost = input tokens × input price + output tokens × output price
```

These are estimates, not exact hardware formulas. Real capacity also depends on model size, quantization, batching, context length, GPU type, cache memory, and provider limits.

## Example: URL shortener

Assume:

- 100 million URLs created per month
- 10:1 read/write ratio
- Average short URL record: 500 bytes
- 10 years of retention

### Writes

```text
100M / 30 / 86,400 ≈ 38 writes/second
Peak at 3× = 114 writes/second
```

### Reads

```text
38 × 10 = 380 reads/second
Peak = 1,140 reads/second
```

### Storage

```text
100M × 500 bytes = 50 GB/month
10 years ≈ 6 TB
```

Add indexes and replicas. The example can become roughly 20–30 TB depending on overhead.

## Example: image upload service

Assume:

- 10 million users upload one 5 MB image per month
- Keep original and two resized versions
- 1 month active data

```text
Daily uploads = 10M / 30 ≈ 333,333
Average QPS ≈ 3.86
Peak QPS ≈ 12
Stored image bytes = 15 MB × 10M = 150 TB/month
Monthly object storage ≈ 150 TB
```

## Storage estimation table

| Item | Formula |
|---|---|
| Metadata | records × record size |
| Media | users × uploads × image size |
| Logs | events per day × event size |
| Cache | hot dataset × replica factor |
| Index | data size × 10–30% estimate |
| Backups | active data × backup count × compression |

## Peak traffic

Choose a peak multiplier based on time zones and viral events:

- Typical: 2–3× average
- Live event: 10× or more
- Unclear requirement: explicitly state your assumption

For an LLM service, estimate both request peaks and token peaks. Ten requests with 100 tokens each are very different from ten requests with 100,000 tokens each. Also estimate active generations because each active generation may hold a KV cache.

## Storage growth

Include:

- Record growth
- Replication
- Backups
- Indexes
- Logs
- Event history
- Temporary processing files

## Bandwidth

Example: 1,000 video uploads per second × 20 MB.

```text
20 GB/second ingress
= 160 Gbps ingress
```

Object storage and CDN capacity can absorb much of this, but each tier must be sized.

## Capacity checklist

- [ ] Units are correct.
- [ ] Peak values are marked.
- [ ] Storage includes replicas and indexes.
- [ ] Bandwidth is converted to bytes and bits.
- [ ] Assumptions are clearly stated.
- [ ] Uncertain values use round estimates.
- [ ] Input and output tokens are estimated separately.
- [ ] Concurrent active generations are estimated.
- [ ] Time to first token and total generation latency are separated.
- [ ] Model cost and fallback cost are included.

## Example: small LLM assistant

Assume 10,000 daily users, each making 5 requests per day. That is 50,000 requests per day:

```text
Average QPS = 50,000 / 86,400 ≈ 0.58 requests/second
Peak QPS at 10× ≈ 6 requests/second
```

If each request uses 2,000 input tokens and generates 500 output tokens:

```text
Input tokens/day = 100 million
Output tokens/day = 25 million
```

The next questions are how many requests overlap, how fast the model generates tokens, how much KV-cache memory each active request needs, and what happens during a burst.
