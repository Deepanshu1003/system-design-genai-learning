# Chapter 1: System Design Foundations

## Learning objectives

By the end of this chapter, you should be able to:

- Explain latency, throughput and availability.
- Choose between vertical and horizontal scaling.
- Distinguish stateless and stateful services.
- Describe a basic request flow.
- Explain synchronous and asynchronous communication.

## Core concepts

These concepts are the vocabulary used to reason about every later architecture. For an LLM service, the application service may be a model gateway or inference worker, but the same distributed-system questions still apply.

### Latency

Latency is the time required to complete one operation.

Common latency targets are measured in milliseconds. Different parts of a request—network, cache, database and external APIs—can contribute to it.

For an AI request, total latency may include network time, authentication, request queuing, prompt processing, model generation, tool calls, retrieval, and response streaming. Always ask whether the requirement is time to first output or time to complete output.

### Throughput

Throughput is the amount of work completed in a time period, commonly measured in requests per second or bytes per second.

A system can have low latency for a request but low throughput if it cannot process many requests concurrently.

For LLMs, throughput is often expressed as input tokens per second and output tokens per second. Increasing batch size can improve hardware utilization, but may also increase waiting time and tail latency.

### Availability

Availability is the proportion of time a system is operational:

```text
Availability = uptime / (uptime + downtime)
```

Examples:

| Availability | Approximate annual downtime |
|---|---:|
| 99% | 3.65 days |
| 99.9% | 8.77 hours |
| 99.99% | 52.6 minutes |
| 99.999% | 5.26 minutes |

### Vertical scaling

A server is made more powerful by adding CPU, memory or faster storage.

**Advantages:** simple operations and fewer distributed-system problems.

**Limitations:** hardware ceiling, upgrade downtime and cost growth.

### Horizontal scaling

Work is distributed across many servers.

**Advantages:** can scale beyond a single machine and tolerate node failure.

**Costs:** load balancing, coordination, replication and distributed failures.

### Stateless and stateful services

A stateless service can process a request without relying on locally stored session state. State is usually kept in a database or cache.

A stateful service keeps session or connection state locally. It is more efficient for real-time connections but harder to scale and fail over.

Real-time AI gateways are often partly stateful because they maintain an active audio connection, conversation turn, or generation stream. Durable conversation memory should normally live outside one gateway instance so another instance can recover the session.

## Essential components

- **Client:** browser, mobile app or external system
- **DNS:** resolves a domain name to an IP address
- **Load balancer:** distributes requests across servers
- **Application service:** executes business logic
- **Database:** stores durable application data
- **Cache:** stores frequently used data for fast access
- **Queue:** decouples producers and consumers
- **Object storage:** stores files and large blobs
- **Monitoring:** collects logs, metrics and traces

## Basic request flow

```text
Client
  → DNS
  → Load Balancer
  → API Server
  → Cache or Database
  → Response
```

For an asynchronous workflow:

```text
Client → API → Queue → Worker → Database or External Service
                     → Notification
```

## Communication patterns

### Synchronous

The caller waits for a response. HTTP APIs are a common example.

Use when the caller needs an immediate result.

### Asynchronous

The caller submits work and continues. A worker processes it later.

Use for emails, videos, imports, notifications and other expensive or delayed work.

## Monolith vs microservices

### Monolith

A monolith is deployed as one application unit.

**Good for:** small teams, simple operations and a short development cycle.

**Risk:** grows complex as features and teams scale.

### Microservices

A system is divided into independently deployed services.

**Good for:** independent scaling and team ownership.

**Cost:** network calls, distributed tracing, deployment and failure complexity.

## Practice exercises

Design and explain:

1. A URL shortener.
2. A simple blog website.
3. A file-upload service.
4. A basic chat application.

For each design, provide:

- One architecture diagram.
- Read and write request flows.
- One scaling approach.
- One database choice.
- One cache or queue use, if useful.
- One complete failure scenario.

## Key questions

- Is latency or throughput the dominant requirement?
- Is the service stateless?
- What is the first bottleneck?
- What data must be durable?
- Is synchronous processing necessary?
- Which component can be replaced independently?

For an LLM-backed service, also ask:

- Is the bottleneck prompt processing, token generation, retrieval, or a tool?
- Is the user waiting for the first token, first audio, or complete answer?
- How much memory does each active context require?
- Can a smaller model or cached result handle the request?
- What happens if the model provider is slow or unavailable?

## Chapter checklist

- [ ] I can calculate availability.
- [ ] I can explain vertical versus horizontal scaling.
- [ ] I can draw a request flow.
- [ ] I know when queues are useful.
- [ ] I can explain stateless services.
