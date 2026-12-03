# System Design Practice Template

Copy this structure for every design problem.

## Problem

**Name:**

**Date:**

**Time limit:**

## 1. Requirements

### Functional requirements

- 
- 
- 

### Non-functional requirements

- Availability:
- Latency:
- Consistency:
- Durability:
- Region:
- Security:

### Out of scope

- 
- 

## 2. Assumptions

- 
- 
- 

## 3. Capacity estimation

### Daily active users


### Reads per second


### Writes per second


### Peak traffic


### Daily storage


### Five-year storage


### Bandwidth


### Cache estimate


## 4. APIs

```text

```

Authentication and authorization:


Idempotency:


## 5. Data model

### Entities


### Primary keys


### Partition keys


### Indexes


### Retention


## 6. Architecture

```text
Paste or draw the diagram here.
```

Components:

- 
- 
- 

## 7. Request flows

### Read flow

1. 
2. 
3. 

### Write flow

1. 
2. 
3. 

### Async flow

1. 
2. 
3. 

## 8. Scaling

- Application scaling:
- Database scaling:
- Cache scaling:
- Queue scaling:
- Regional scaling:

## 9. Consistency

- Operation 1:
- Operation 2:
- Replication strategy:
- Conflict strategy:

## 10. Failure analysis

| Component | Failure | Detection | Impact | Mitigation | Recovery |
|---|---|---|---|---|---|
| Load balancer | | | | | |
| API | | | | | |
| Cache | | | | | |
| Database | | | | | |
| Queue | | | | | |
| Worker | | | | | |
| Region | | | | | |

## 11. Security

- Authentication:
- Authorization:
- Encryption:
- Secrets:
- Audit logs:
- Abuse protection:

## 12. Monitoring

Metrics:

- 
- 
- 

Logs:

- 

Traces:

- 

Alerts:

- 

## 13. Trade-offs and alternatives

| Decision | Why selected | Alternative | Drawback |
|---|---|---|---|
| | | | |

## 14. Final summary

```text
I chose this architecture because...
The biggest trade-off is...
The system can scale by...
The highest remaining risk is...
```

## 15. Self-score

| Category | Score (1–5) | Notes |
|---|---:|---|
| Requirements | | |
| Capacity estimation | | |
| Data model | | |
| Architecture | | |
| Scaling | | |
| Failure handling | | |
| Consistency | | |
| Security | | |
| Monitoring | | |
| Trade-offs | | |
| **Total** | **/50** | |
