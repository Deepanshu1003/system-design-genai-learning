# Master Learning Plan

## Objective

Learn system design, distributed systems, GenAI, LLMs, model infrastructure, governance, and control planes through small daily reading sessions and gradual practice.

## Daily process

1. Open the dated file in [`daily/`](./daily/).
2. Read only the files listed there.
3. Write a short summary after every reading.
4. Mark each item `complete`, `carry-over`, or `blocked`.
5. If anything is `carry-over`, move it to the next day before adding new material.
6. Once all reading is complete, answer the review questions.
7. Use the review answers to create the next dated plan.
8. Only after the reading and review should we add code or larger projects.

## What a model deep dive means

A model deep dive is not only a news summary or a list of benchmark scores. It should explain:

- What inputs the model accepts and how they become tokens, embeddings, or other representations.
- The architecture: attention, decoder layers, mixture-of-experts routing, multimodal encoders, or another mechanism.
- How training or post-training changes behavior.
- How inference works: prefill, decode, KV cache, sampling, reasoning effort, streaming, and tool calls.
- What consumes memory, compute, and network bandwidth.
- Which workloads it is good or bad at.
- How it fails and how a production system should detect, limit, or recover from failures.
- The system-design consequences for latency, throughput, cost, reliability, security, and governance.

We will build this depth progressively. One daily file will explain one mechanism clearly; it will not attempt to cover every model or all mathematics in one day.

## Daily reading limit

- Normal day: 2–4 Markdown files or 30–60 minutes of reading.
- Busy day: 1 file or 15–20 minutes.
- Never compensate for a missed day by assigning an unrealistic amount of reading.

## News rule

Each day’s news file contains the important news found for that day. If a day is missed, the next news file should include a short section called `Missed days` with the most important updates from the missed dates. Do not create empty news files for dates with no review.

## Learning phases

1. System-design foundations
2. Distributed systems and reliability
3. LLM foundations and model families
4. RAG, agents, tools, and multimodal systems
5. Inference infrastructure and evaluation
6. Governance memory, control planes, safety, and production operations

## Folder reading order

The folders are learning stages, not separate assignments for the same day:

1. `plan/` decides the current reading assignment.
2. `daily/` contains current AI news and model deep dives.
3. `system-design/` contains distributed-systems foundations and design practice.
4. `genai/` contains RAG, agents, tools, and multimodal application topics.
5. `governance-control-plane/` contains memory, permissions, policy, audit, rollout, and safety.
6. `projects/` contains implementation work after reading and review are complete.
7. `resources/` contains templates and references used when needed; it is not a daily reading folder.

## Completion definition

A topic is complete when you can explain it in your own words, draw its architecture, identify its main failure mode, and answer a few review questions without copying the source.
