# Governance Memory

Governance memory is the durable record that lets a system answer: what happened, why was it allowed, which policy applied, what data was used, and who can change or delete the record?

## Memory layers

| Layer | Purpose | Example | Consistency |
|---|---|---|---|
| Conversation state | Continue an active interaction | Recent messages, tool results | Strong within a session |
| User memory | User-approved preferences or facts | Language preference | Read-your-writes |
| Knowledge memory | Retrieved source material | Documents, embeddings, ACLs | Versioned and eventually consistent |
| Operational memory | Durable workflow state | Agent step, retry, approval | Strong state transitions |
| Governance memory | Evidence and accountability | Policy decision, audit event | Append-only and durable |

## Required record fields

- Subject, tenant, and actor identity
- Data classification and purpose
- Source, version, timestamp, and provenance
- Model, prompt/template, policy, and tool versions
- Consent or authorization basis
- Retention and deletion deadline
- Decision, confidence, reviewer, and escalation state
- Correlation and trace IDs

## Design rules

1. Separate user-editable memory from immutable audit history.
2. Store provenance with retrieved content and model outputs.
3. Treat memory as tenant-scoped data; never use one tenant’s memory for another.
4. Support correction, export, deletion, and retention expiry.
5. Encrypt sensitive memory and restrict access by purpose.
6. Make writes idempotent and use an outbox for audit events.
7. Do not treat model-generated text as verified truth without evidence.

## Failure scenarios

- Memory service is unavailable: continue with a bounded stateless session.
- Stale memory: show the source timestamp or require confirmation.
- Poisoned retrieval document: quarantine the source and invalidate derived indexes.
- Deletion request: remove primary data, embeddings, caches, replicas, and derived exports according to policy.
- Audit sink outage: block high-risk actions or use a durable local queue; never silently lose evidence.
