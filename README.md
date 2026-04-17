# Agentic AI Systems Lab

Mini AI platform focused on reliability, evaluation, and enterprise constraints for agentic systems.

## Problem Statement

How do we build reliable, testable, and production-ready agentic AI systems for engineering workflows?

This repository demonstrates a flagship use case:

- Agentic QA / Release Engineering Copilot

The copilot ingests engineering artifacts (test plans, logs, reports), retrieves supporting context, executes tools, and produces auditable recommendations with failure awareness.

## Why This Exists

Most AI demos optimize for wow-factor. This lab optimizes for:

- reliability and controlled failure handling
- evaluation and regression discipline
- cost and latency trade-offs
- enterprise-ready security controls
- observability as a first-class capability

## System Capabilities

- LLM client layer with retries, timeout, and model routing
- RAG pipeline (ingest, chunk, embed, retrieve)
- Multi-agent orchestration (planner, executor, critic)
- Tool use (SQL, API, file search, security filtering)
- Evaluation harness with regression checks
- Structured telemetry and cost tracking hooks
- Redaction and audit-oriented logging primitives

## Quick Start

```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
python -m src.main --query "Why did test suite A fail after release 2026.04?"
```

Run tests:

```bash
pytest -q
```

## Repository Guide

- `src/`: platform components (LLM, RAG, agents, orchestration, tools)
- `tests/`: unit, integration, agent, RAG, and reliability suites
- `docs/`: design notes and architecture artifacts
- `security/`: threat model and redaction controls
- `observability/`: logging, metrics, and prompt tracing strategy

## Canonical Example Workflow: Release Failure Investigation

**Scenario:** *"Why did the regression suite fail in release 2026.04?"*

This is a realistic, high-impact QA engineering question requiring multi-step reasoning,
evidence from multiple sources, strict validation, and an auditable decision trail.

**Run it now:**

```bash
python examples/release_failure_investigation.py
```

Or via the CLI:

```bash
python -m src.main --query "Why did the regression suite fail in release 2026.04?"
```

### Step-by-step execution

```
User Query
    ↓
Planner Agent       — decomposes query into ordered tool-assigned steps
    ↓
Executor Agent      — runs file retrieval, log analysis, and SQL tools
    ↓
Critic Agent        — validates evidence quality; rejects if insufficient
    ↓
Memory Agent        — writes approved or rejected run to audit trail
    ↓
Structured JSON Output
```

### Example output (approved run)

```json
{
  "status": "APPROVED",
  "steps_executed": 2,
  "critic_verdict": { "approved": true, "reasons": [] },
  "decision_log": [
    { "phase": "planning",   "message": "Plan generated",        "metadata": { "steps": 3 } },
    { "phase": "execution",  "message": "Executed step-1",       "metadata": { "status": "ok" } },
    { "phase": "execution",  "message": "Executed step-2",       "metadata": { "status": "ok" } },
    { "phase": "critique",   "message": "Critic completed",      "metadata": { "approved": true } }
  ]
}
```

### Failure path (critic rejection)

If evidence is missing or a tool fails, the critic **explicitly rejects** the run:

```json
{
  "status": "REJECTED",
  "critic_verdict": {
    "approved": false,
    "reasons": ["Step step-2 failed: Tool not found: log_analysis"],
    "suggested_rework": ["Re-run step-2 after fixing tool error"]
  }
}
```

This rejection is expected and healthy. The system **refuses to guess** under uncertainty.

See `examples/` for runnable scripts covering both paths.

---

## How to Extend

Without changing core architecture:

- Replace SQL stub with a real DB adapter in `src/tools/sql_tool.py`
- Set `AASL_LLM_API_BASE_URL` and `AASL_LLM_API_KEY` to use a real LLM provider
- Add documents to `data/documents/` and rebuild the RAG index
- Add evaluation cases in `src/evaluation/datasets/`

The planner → executor → critic → memory lifecycle stays unchanged.

---

## Success Criteria

An interviewer should see this repository and conclude:

"This engineer understands how agentic systems fail and knows how to design and ship them responsibly."
