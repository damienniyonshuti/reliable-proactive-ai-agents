# Reliable Event-Driven Proactive AI Agents

**Georgia Tech CS6675 — Advanced Internet Computing (Fall 2026)**

**Project:** Reliable Event-Driven Proactive AI Agents: Adaptive Trigger Evaluation and Controlled Tool Execution

This individual academic project evaluates a read-only, event-driven execution controller for AI-agent investigations. It compares an event-per-delivery baseline (**B0**) against an incident-aware trigger policy (**R1**) on reproducible synthetic workloads.

> **Repository upload status:** The repository has been initialized. The implementation, datasets, tests, and archived experimental results are being prepared for upload. Do not treat the repository as a complete reproduction package until those files appear here.

## Results from archived local experiments

Thirty synthetic workloads (10 random seeds across easy, average, and hard scenarios) were evaluated with both policies, producing 60 runs.

| Measure | B0 baseline | R1 refinement |
| --- | ---: | ---: |
| Investigations | 4,844 | 1,224 |
| Modeled tool calls/cost units | 9,688 | 2,448 |
| Opportunity-level trigger recall | 100% | 100% |
| Invocation precision | 25.3% | 100% |
| Mapped opportunity completion | 98.3% | 89.2% |

R1 reduces invocations and modeled cost by **74.7%** without missing required trigger opportunities in the specified ground truth. Its measured matched-source latency is **higher**, and its mapped completion rate is **lower**: these are important limitations, not hidden improvements. Mapped completion is a label-based proxy, **not proof of incident resolution**.

## Project layout (pending source upload)

- `src/proactive_agents/` — replay, event models, B0/R1 policies, scheduler, deterministic read-only retrieval worker, metrics, experiments, and analysis
- `tests/` — automated tests (95 passed in the archived Milestone 6D validation transcript)
- `datasets/generated/` — representative seeded synthetic datasets and ground-truth manifests
- `results/checkin3/`, `results/milestone6a/`–`results/milestone6d/` — archived runs, comparisons, plots, and validation records
- `docs/milestone6d/` — architecture diagrams and a CLI demonstration

## Reproducibility (after source upload)

Use Python 3.11+ from the repository root:

```bash
python -m pip install -e . pytest scipy matplotlib
python -m pytest -q
python -m proactive_agents.metrics
python -m proactive_agents.experiments \
  --seeds 42 43 44 45 46 47 48 49 50 51 \
  --output results/reproduction
bash docs/milestone6d/demo.sh
```

Use a separate working copy when generating outputs so that archived logs are preserved. Deterministic execution counts can be reproduced; asynchronous wall-clock timings may vary.

**Scope:** Synthetic enterprise events and simulated retrieval APIs only. No production Ford services, live LLM, external enterprise API, or autonomous write actions are used.

**Academic note:** Review applicable course rules before publicly sharing assignment source code. This repository does not grant a license for reuse.
