# GenAI for System Design: Learning Plan

This plan extends the existing 12-week system-design path. It assumes the learner already has access to the foundations, storage, caching, queues, reliability, and distributed-systems chapters in this directory.

## Goal

Be able to design, explain, build, and operate production GenAI systems—not just call an LLM API.

By the end, you should be able to reason about:

- How transformer, embedding, multimodal, mixture-of-experts, and reasoning models differ.
- Training, post-training, inference, tool use, retrieval, memory, and agent loops.
- Token, latency, GPU-memory, throughput, quality, and safety trade-offs.
- Evaluation, observability, privacy, abuse prevention, fallback, and model migration.

## Daily learning operating system

Use this routine six days per week. Keep Sunday for review or rest.

### Standard day: 60–90 minutes

1. **AI and model update — 5–10 minutes**
   - Check one reliable AI-news source and the official announcements from major model providers.
   - Record only meaningful changes: new model, capability, pricing, context limit, tool support, benchmark result, safety issue, API change, or deprecation.
   - Do not spend the whole session scrolling news.

2. **Model deep dive — 10 minutes**
   Answer three questions about one model or technique:
   - What changed technically or operationally?
   - What workload is it better for?
   - What new system-design trade-off does it create?

3. **Core study — 20–30 minutes**
   Study one concept from the current weekly module: distributed systems, transformers, retrieval, inference, agents, evaluation, or safety.

4. **Implementation or experiment — 20–40 minutes**
   Run code, measure a model, draw an architecture, or complete one small design exercise.

5. **Learning log — 5 minutes**
   Write:
   - What I learned
   - One number or trade-off
   - One unanswered question
   - One idea to test tomorrow

### Busy day: 20 minutes

- 5 minutes: check one official model update.
- 10 minutes: read or watch one focused explanation.
- 5 minutes: write one system-design implication.

The rule is continuity: a short session counts, but never skip the learning log.

## What to monitor every day

Track model families and capabilities instead of attempting to follow every product name.

| Area | Watch for |
|---|---|
| General language models | Quality, latency, cost, context, multilingual performance |
| Reasoning models | Reasoning effort, test-time compute, tool use, planning, reliability |
| Small and local models | Quantization, distillation, edge deployment, privacy, throughput |
| Multimodal models | Image, PDF, audio, video input/output and modality latency |
| Embedding models | Retrieval quality, dimensions, multilingual support, price |
| Speech models | Transcription, diarization, translation, text-to-speech, streaming |
| Agentic models | Tool calling, computer use, long-horizon reliability, permissions |
| Open-weight models | License, reproducibility, fine-tuning, serving requirements |
| Infrastructure | GPUs, inference engines, batching, KV cache, networking, power and cost |
| Safety and governance | Data leakage, prompt injection, evaluation, provenance, regulation |

## Trusted daily source order

Use this order so news is verified rather than repeated:

1. Official model card, release note, API documentation, or research paper.
2. Official engineering blog from the model or infrastructure provider.
3. Independent technical analysis or benchmark.
4. News summary only to discover a topic; verify the claim using the first two sources.

For each important update, save the source URL, publication date, model version, and what was independently measured. Model names and capabilities change, so preserve the evidence and date.

## Model registry

Maintain a small table in `model-registry.md` rather than trying to memorize all models.

| Date | Provider/model | Family/type | Strength | Weakness | Context | Tools/modalities | Cost | Latency | Tested task | Decision |
|---|---|---|---|---|---|---|---:|---:|---|---|
| | | | | | | | | | | |

Every new model review should include the same five tests:

1. A factual question with a known answer.
2. A system-design problem requiring estimates and trade-offs.
3. A long-context or retrieval task.
4. A tool-calling task with one tool failure.
5. An adversarial prompt-injection or sensitive-data test.

Record quality, time-to-first-token, total latency, tokens/sec, cost/request, structured-output validity, failure behavior, and fallback behavior.

## 24-week combined curriculum

### Phase 1: System-design foundation — Weeks 1–4

- Requirements, APIs, data models, capacity estimation
- Latency, throughput, availability, durability, and cost
- SQL, NoSQL, indexes, replication, partitioning, and sharding
- Caches, queues, retries, idempotency, observability, and disaster recovery

Practice: URL shortener, notification system, rate limiter, and payment system.

### Phase 2: Distributed systems — Weeks 5–8

- Consistency models, CAP, quorum, consensus, leader election
- Streams, ordering, replay, backpressure, and exactly-once illusions
- Multi-region systems, failover, disaster recovery, and chaos testing
- Security, abuse protection, SLOs, and cost optimization

Practice: Kafka-like system, distributed cache, job scheduler, and global file system.

### Phase 3: LLM foundations — Weeks 9–12

- Tokenization, embeddings, logits, sampling, attention, and transformers
- Encoder, decoder, encoder-decoder, multimodal, MoE, and state-space models
- Pretraining, instruction tuning, preference optimization, distillation, and LoRA
- Context windows, long-context methods, reasoning models, and test-time compute

Build: tokenizer explorer, tiny transformer experiment, model comparison notebook, and small-model fine-tuning experiment.

### Phase 4: GenAI application systems — Weeks 13–16

- Embeddings, chunking, vector search, hybrid search, reranking, and RAG
- Prompt design, structured output, function calling, and tool validation
- Agent loops, workflows, memory, human approval, and durable state
- Multimodal, document, speech, and real-time AI systems

Build: repository RAG assistant, tool-using assistant, and document-understanding pipeline.

### Phase 5: LLM infrastructure — Weeks 17–20

- Prefill/decode, KV cache, prefix caching, continuous batching, and paged attention
- Quantization, speculative decoding, model parallelism, and GPU scheduling
- Model gateways, routing, rate limits, admission control, fallbacks, and canaries
- Evaluation pipelines, tracing, prompt/version management, and regression testing

Build: local model-serving benchmark, model router, and evaluation harness.

### Phase 6: Production and frontier readiness — Weeks 21–24

- Safety, prompt injection, retrieval poisoning, data leakage, and sandboxing
- Privacy, tenancy, governance, provenance, licensing, and auditability
- Model migration, deprecation, benchmark drift, and provider outages
- Full cost/quality/latency optimization and capstone architecture

Capstone: design and build a production-shaped AI assistant with RAG, tools, streaming, model routing, queues, caching, evaluation, observability, safety controls, and regional failure handling.

## Weekly rhythm

| Day | Focus |
|---|---|
| Monday | Learn the week’s concept and review one current model update |
| Tuesday | Read implementation details and reproduce a small experiment |
| Wednesday | Draw a system architecture and calculate capacity |
| Thursday | Build or modify a working prototype |
| Friday | Compare two models or two architecture choices |
| Saturday | Complete a timed design, write failure analysis, and update the registry |
| Sunday | Review notes, revisit weak topics, or rest |

## Weekly deliverables

Every week must produce:

- One architecture diagram.
- One working experiment or prototype.
- One timed system-design answer.
- One model/news note with a source and date.
- One benchmark or measurement table.
- One failure, safety, or cost analysis.

## Definition of mastery

You are progressing when you can:

- Explain both a conventional distributed system and an LLM-powered variant.
- Estimate token, GPU, network, storage, latency, and cost requirements.
- Explain why a model behaves differently without treating benchmark scores as magic.
- Choose between a frontier model, small model, retrieval, deterministic code, or a database.
- Evaluate a new model with repeatable tests within one study session.
- Design safe fallbacks when the model, provider, retrieval layer, tool, or region fails.

## How this fits the existing repository

| Existing chapter | GenAI extension |
|---|---|
| Foundations and capacity estimation | Tokens/sec, time-to-first-token, output latency, GPU memory, cost/request |
| Databases and storage | Prompt/data stores, vector indexes, document stores, model artifacts |
| Caching and queues | Prompt-prefix/KV caching, semantic caching, batch inference, async generation |
| Distributed systems | Model routing, replicas, admission control, streaming, consistency of memory |
| Reliability and security | Fallback models, prompt injection, data leakage, tenant isolation, auditability |
| Case studies | RAG assistant, coding agent, multimodal search, real-time voice assistant |

## 12-week roadmap

### Week 1: Model mental model

Learn tokenization, embeddings, logits, sampling, context windows, attention, prefill, and decode.

Build a tiny next-token predictor or inspect a small open model with a tokenizer.

Design: a model-serving API. Estimate requests/sec, input/output tokens, time-to-first-token, and concurrent sequences.

Deliverable: one page explaining what happens from prompt to streamed token.

### Week 2: Transformers and model families

Learn encoder-only, decoder-only, encoder-decoder, multimodal, mixture-of-experts, and state-space alternatives at a high level.

Build: compare two small models on the same prompts and record quality, latency, memory, and cost.

Design: a model gateway that routes requests by capability, latency, region, and price.

### Week 3: Inference systems

Learn batching, continuous batching, KV cache, paged attention, prefix caching, quantization, speculative decoding, tensor parallelism, and autoscaling.

Build: serve a small open model locally and load-test it with different batch sizes and context lengths.

Design: a multi-GPU inference service with admission control and graceful degradation.

### Week 4: Embeddings and retrieval

Learn embedding spaces, chunking, metadata filters, approximate nearest-neighbor search, hybrid search, reranking, and freshness.

Build: index the existing system-design Markdown files and answer questions with citations.

Design: a multi-tenant knowledge assistant with ingestion, indexing, retrieval, and deletion flows.

### Week 5: RAG quality and data pipelines

Learn query rewriting, multi-query retrieval, parent-child chunks, contextual compression, grounding, and citation verification.

Build: create a small evaluation set of 30 questions; measure retrieval recall, answer correctness, citation correctness, and latency.

Design: an enterprise RAG platform with document versioning, ACL-aware retrieval, re-indexing, and rollback.

### Week 6: Prompting, structured output, and tool use

Learn instruction hierarchy, few-shot examples, structured outputs, function calling, tool schemas, retries, and tool-result validation.

Build: an assistant that calls a calculator, search function, and database read API with idempotency and authorization.

Design: a tool-execution service with sandboxing, timeouts, budgets, audit logs, and approval gates.

### Week 7: Agents and workflows

Learn single-agent loops, planners, state machines, graph workflows, reflection, delegation, and human-in-the-loop control.

Build: a bounded system-design interview agent that asks requirements questions, estimates capacity, and produces a design template.

Design: a reliable agent platform. Explicitly identify durable state, retries, replay, compensation, and stop conditions.

### Week 8: Reasoning and model behavior

Learn reasoning-effort controls, hidden/internal reasoning versus visible summaries, tool-interleaved reasoning, test-time compute, and when a simpler model is better.

Build: compare low and high reasoning effort on the same design problems using a fixed rubric.

Design: an adaptive router that sends easy tasks to a fast model and difficult tasks to a reasoning model, with escalation limits.

### Week 9: Fine-tuning and adaptation

Learn supervised fine-tuning, instruction tuning, preference optimization, LoRA/PEFT, distillation, synthetic data, and when RAG is preferable.

Build: fine-tune or adapt a small open model for consistent system-design answer structure; compare it with prompting and RAG.

Design: a training-data and model-release pipeline with lineage, evaluation gates, rollback, and privacy review.

### Week 10: Multimodal and real-time systems

Learn image/document understanding, speech-to-text, text-to-speech, streaming, turn detection, and modality-specific latency.

Build: extract architecture information from a diagram or PDF and produce a structured representation.

Design: a real-time voice support assistant with interruption handling, session state, fallbacks, and cost controls.

### Week 11: Safety, privacy, and operations

Learn prompt injection, indirect injection, data exfiltration, PII handling, content safety, tenant isolation, model abuse, and red teaming.

Build: an adversarial test suite covering jailbreaks, tool misuse, retrieval poisoning, sensitive-data leakage, and excessive agency.

Design: defense-in-depth for an agent with untrusted documents and write-capable tools.

### Week 12: Capstone and model-change readiness

Build: a production-shaped GenAI assistant over this repository.

Required components: API gateway, model router, streaming, RAG, reranker, tool service, queue, cache, evaluation set, tracing, rate limits, audit logs, and fallback behavior.

Complete three timed designs:

1. RAG assistant for 10 million documents.
2. Coding agent with sandboxed execution.
3. Global multimodal support assistant.

For each, include capacity estimates, failure analysis, quality metrics, safety threats, and a model migration plan.

## The model-study loop

When a new model is released, do not memorize the model name. Run the same loop:

1. Read the official model card/API documentation.
2. Record modality, context/output limits, tool support, reasoning controls, pricing, rate limits, and deprecation policy.
3. Run a fixed benchmark of representative tasks.
4. Measure quality, p50/p95 latency, time-to-first-token, tokens/sec, cost/request, error rate, and refusal/safety behavior.
5. Test long context, tool failures, malformed output, prompt injection, and provider outage.
6. Decide whether it replaces, complements, or does not justify changing the current model.

Keep a `model-registry.md` with the date tested and the exact API/model version. Model names and capabilities change; your benchmark history is more durable than a static recommendation.

## Core system-design metrics

| Area | Metrics |
|---|---|
| User experience | TTFT, time-to-last-token, tokens/sec, interruption rate |
| Capacity | input/output tokens/sec, concurrent sequences, queue depth, GPU utilization |
| Quality | task success, groundedness, retrieval recall, citation accuracy, structured-output validity |
| Reliability | timeout rate, provider errors, retry rate, fallback rate, stale-index rate |
| Cost | cost/request, cost/success, cache-hit savings, GPU-hour utilization |
| Safety | blocked unsafe requests, leakage rate, tool-policy violations, human escalation rate |

## Recommended project sequence

1. Repository RAG assistant.
2. Model gateway with fallback and per-tenant quotas.
3. Tool-using system-design assistant.
4. Evaluation and regression harness.
5. Local open-model serving and load test.
6. Capstone production architecture.

Use the existing practice template for every design, adding these fields: model choice, prompt/context budget, retrieval quality, token budget, TTFT, cost/request, safety boundary, evaluation plan, and fallback model.

## Completion criteria

- Explain a model request at token, GPU, network, and service layers.
- Design RAG, agents, model routing, and inference serving without hand-waving.
- Quantify latency, throughput, memory, cost, and failure behavior.
- Demonstrate an evaluation set and regression process.
- Compare a new model using evidence from a repeatable benchmark.
- Identify where deterministic code, search, a database, or a smaller model is better than a frontier model.
