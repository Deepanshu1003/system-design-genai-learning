# Governance, Memory, and Control Plane

This area covers how production AI and distributed systems manage policy, identity, memory, configuration, approvals, auditability, and operational control.

Study this area after learning basic storage, distributed systems, security, and GenAI workflows. Governance answers who may act, what data may be used, which policy applies, and how actions can be audited or reversed.

## Core documents

- [`governance-memory.md`](./governance-memory.md): durable memory, provenance, retention, and user control.
- [`control-plane.md`](./control-plane.md): desired state, policies, model routing, rollout, and reconciliation.

## Practice questions

- Who is allowed to invoke this model or tool?
- Which policy version governed this decision?
- What data entered the prompt, where was it stored, and when is it deleted?
- Can the system replay, explain, revoke, or roll back the action?
- What happens when the control plane is unavailable?
