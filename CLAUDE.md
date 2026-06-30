# CLAUDE.md — LakeMind

> Read this first. It is the contract for how we build LakeMind. Follow it exactly unless the human overrides.

## What we're building
LakeMind: an agentic supply-chain / CPG intelligence copilot on the **Databricks Lakehouse**. A natural-language question is routed by an agent to the right capability — **text-to-SQL analytics, demand forecasting, or document RAG** — and answered with grounded citations, governed by Unity Catalog and gated by evaluation. Full intent: `docs/00-master-spec.md`.

## How we work — spec-driven, eval-first
1. **Spec is the source of truth.** Read the relevant spec section before building. If ambiguous, STOP and ask — don't invent behavior.
2. **One milestone at a time** (`docs/BUILD_PLAN.md`), in order. Each has acceptance criteria; done only when they pass.
3. **Eval-first for AI behavior.** Add the golden cases / metrics before or with the feature; non-deterministic behavior is validated by the eval harness, not vibes.
4. **Small, reviewable changes.** Many small commits; Conventional Commits.
5. **Record decisions.** Non-obvious choices → a short ADR in `docs/decisions/`.

## Definition of Done (every milestone)
- [ ] Acceptance criteria met.
- [ ] Code formatted + linted (ruff), typed where it's Python; notebooks clean and rerunnable.
- [ ] New behavior covered by tests and/or eval cases.
- [ ] No secrets/keys/PII in code, notebooks, or logs. Use Databricks secrets + Unity Catalog grants.
- [ ] MLflow run logged for any model/agent change; commit message explains the *why*.

## Architecture guardrails (do not violate)
- **Governance through Unity Catalog.** All tables, the vector index, and registered models live in Unity Catalog with explicit grants and lineage. The agent only accesses authorized data.
- **Grounding is enforced.** RAG answers cite sources; "insufficient context → say so / escalate." SQL answers return the generated SQL for transparency. Never fabricate facts or citations.
- **Tool boundary is explicit.** The agent has exactly three tools — `query_lakehouse` (text-to-SQL), `search_docs` (Vector Search RAG), `demand_forecast` (MLflow model). Routing logic lives in the agent, not buried in a prompt.
- **Read-only analytics.** Generated SQL is read-only, validated/parameterized — never mutating.
- **Models are registered + served.** The forecasting model is tracked and registered in MLflow (Unity Catalog models) and callable as a tool; nothing ad-hoc.
- **Evaluation is a gate.** The agent eval suite (correctness, groundedness, SQL correctness, routing, forecast accuracy) must pass before promotion to a Model Serving endpoint.
- **Observability built in.** MLflow Tracing on every agent run — route taken, tool calls, SQL/chunks/forecast inputs, tokens, latency, cost.

## Conventions
- Python + Databricks notebooks/jobs; LangGraph optional for orchestration; Databricks Agent SDK for tools.
- Synthetic data only (no real PII). Config via Databricks secrets/widgets, not hardcoded.
- Money/quantities typed and validated at tool boundaries; deterministic SQL where possible.

## Tech stack
Databricks Lakehouse · Delta Lake · Unity Catalog · Mosaic AI Agent Framework / Agent Bricks · Mosaic AI Vector Search · Genie (text-to-SQL) · MLflow (tracking · registry · tracing · Agent Evaluation) · Model Serving · Databricks foundation models (or external model) · Streamlit/Databricks Apps.

## When in doubt
Ask, and cite the spec section you're working from. A wrong assumption in a governed data system is expensive — a clarifying question is cheap.
