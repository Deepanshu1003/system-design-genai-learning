# System Design + GenAI Learning Repository

A practice-first repository for learning system design, distributed systems, GenAI applications, LLMs, model infrastructure, governance, and new AI developments.

This is a guided learning repository, not a requirement to read every file at once. The `plan/` folder selects a small reading set for each day. Start there, complete the selected reading, answer the review questions, and only then move to the next day.

## Repository map

| Folder | Purpose |
|---|---|
| [`daily/`](./daily/) | Repeatable daily learning workflow |
| [`daily/news/`](./daily/news/) | Dated AI and LLM news notes |
| [`daily/models-llm/`](./daily/models-llm/) | Dated model and LLM deep dives |
| [`plan/`](./plan/) | Day-by-day reading plan and review process |
| [`system-design/`](./system-design/) | Core system-design curriculum and practice |
| [`genai/`](./genai/) | GenAI applications, RAG, agents, and evaluation |
| [`governance-control-plane/`](./governance-control-plane/) | Governance memory, policy, control planes, and safety |
| [`projects/`](./projects/) | Hands-on builds and capstones |
| [`resources/`](./resources/) | Templates, references, and reusable checklists |

## Daily routine

Spend 60–90 minutes, six days per week:

1. Read one important AI update for 5–10 minutes.
2. Study one model or LLM concept in depth for 10 minutes.
3. Learn the current weekly system-design or GenAI topic for 20–30 minutes.
4. Implement, measure, or design for 20–40 minutes.
5. Record the result in a dated Markdown file.

Start with [`daily/DAILY-LEARNING-TEMPLATE.md`](./daily/DAILY-LEARNING-TEMPLATE.md).

The current reading assignment is always in [`plan/daily/`](./plan/daily/). Read only that day’s listed files. Unfinished reading carries over before new material is assigned.

The current day normally combines one small piece of `system-design/` with one `daily/models-llm/` deep dive. The system-design file explains the distributed-systems principle; the model file explains how the AI mechanism works and how it changes the architecture.

The current day normally combines one small piece of `system-design/` with one `daily/models-llm/` deep dive. The system-design file explains the distributed-systems principle; the model file explains how the AI mechanism works and how it changes the architecture.

## Recommended progression

1. Complete the existing [`system-design/`](./system-design/) curriculum.
2. Follow the 24-week GenAI roadmap in [`system-design/15-genai-system-design-plan.md`](./system-design/15-genai-system-design-plan.md).
3. Review one model update every day and maintain the [`model-registry.md`](./daily/models-llm/model-registry.md).
4. Study [`governance-control-plane/`](./governance-control-plane/) alongside production architecture.
5. Build projects and record benchmarks, failures, and design decisions.

## Git workflow

See [`resources/GIT-WORKFLOW.md`](./resources/GIT-WORKFLOW.md) for creating a repository, committing changes, and pushing to GitHub.

## Learning rule

Do not collect links without producing evidence. Every important topic should result in at least one note, diagram, experiment, benchmark, or design decision.

## Today’s learning connection

Today’s system-design files explain latency, throughput, availability, scaling, and capacity estimation. Today’s model file explains how those ideas apply to LLM inference through prefill, decode, streaming, and KV cache. The news file shows how a current real-time AI announcement creates practical architecture questions.

## Folder relationships

`system-design/` teaches the distributed-systems foundation. `genai/` applies those ideas to models and AI applications. `daily/` records current news and model explanations. `governance-control-plane/` covers policy, memory, permissions, audit, and operational control. `projects/` is where implementation eventually happens. `resources/` contains reusable templates and Git instructions. `plan/` decides what to read next.
