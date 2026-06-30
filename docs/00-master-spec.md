# LakeMind — Agentic Supply-Chain / CPG Intelligence Copilot on Databricks
### Master Specification

**Author:** Alok Ranjan · **Status:** Engineering Spec v1.0 · **Stack:** Databricks (Mosaic AI Agent Framework · Vector Search · Genie · MLflow · Model Serving · Unity Catalog · Delta Lake)

> A governed, evaluated AI copilot on the Databricks Lakehouse that answers operational supply-chain / CPG questions over **both structured data (Delta tables) and unstructured documents** — combining **text-to-SQL analytics, RAG, and a demand-forecasting model** behind a single multi-agent system. Built to demonstrate the full Databricks enterprise-AI stack plus production discipline (evaluation gate, governance, observability).

> Naming note: Databricks renames fast (Mosaic AI ↔ Agent Bricks). Verify exact product/API names against current docs.databricks.com when building.

---

## 1. Problem & why it matters
Supply-chain and CPG teams live across two data worlds: **structured operational data** (sales, inventory, shipments in the Lakehouse) and **unstructured knowledge** (supplier contracts, SOPs, policies). Answering a real question — *"Which SKUs are at stockout risk next month, and what does our supplier contract allow us to do about it?"* — needs **analytics + forecasting + document retrieval** together. Today that's three teams and three tools. LakeMind is one copilot that does all three, grounded and governed.

**Business outcomes:** faster operational decisions, fewer stockouts/overstock, self-service analytics for non-SQL users, and a defensible, auditable answer trail.

## 2. Goals & non-goals
**Goals**
- A multi-agent copilot that routes a natural-language question to the right capability: **SQL analytics, demand forecast, or document RAG** — and composes them.
- Grounded, **cited** answers; governed by Unity Catalog; gated by an evaluation harness.
- Showcase the **end-to-end Databricks AI stack** with production discipline.

**Non-goals**
- Not a real ERP/WMS integration — uses synthetic CPG/supply-chain data.
- Not training a foundation model — orchestrating Databricks-hosted + foundation models.
- Not a BI replacement — a conversational layer over the Lakehouse.

## 3. Architecture (high level)
```
        User (NL question)
              │
        ┌─────▼─────────────────────────────────────────┐
        │  Agent (Mosaic AI Agent Framework / LangGraph)  │  ← router + supervisor
        │   ├─ Tool 1: text-to-SQL (Genie / SQL)          │→ Delta tables (sales, inventory, suppliers)
        │   ├─ Tool 2: RAG (Vector Search)                │→ docs corpus (contracts, SOPs)
        │   └─ Tool 3: demand_forecast (MLflow model)     │→ registered forecasting model
        └─────┬───────────────────────────────────────────┘
              │ grounded, cited answer
   Unity Catalog governs ALL data + models + lineage
   MLflow: tracing + Agent Evaluation (quality gate)
   Model Serving: deploys the agent as an endpoint  →  thin UI (Streamlit / Databricks App)
```

## 4. The agent & its tools
A **supervisor agent** parses intent and routes to one or more tools, then composes a grounded answer with citations/sources.

| Tool | Backend | Answers questions like |
|---|---|---|
| **`query_lakehouse` (text-to-SQL)** | Genie / SQL over Delta | "Total sales of SKU-123 by region last quarter" |
| **`search_docs` (RAG)** | Mosaic AI Vector Search | "What do our supplier contracts say about late delivery penalties?" |
| **`demand_forecast`** | MLflow-registered model | "Projected demand & stockout risk for SKU-123 next month" |

**Routing rule:** analytics/aggregation → SQL; policy/contract/how-to → RAG; future/prediction → forecast tool; complex questions compose multiple tools (forecast + SQL + contract lookup → a single answer). Business logic lives in the agent's routing, not buried in a prompt.

## 5. Data model (Delta / Unity Catalog)
Synthetic CPG/supply-chain dataset, catalog `lakemind`:
- **`sales`** — date, sku, region, units, revenue
- **`inventory`** — sku, location, on_hand, reorder_point, lead_time_days
- **`suppliers`** — supplier_id, sku, contract_id, unit_cost, sla_days
- **`shipments`** — shipment_id, sku, status, eta, qty
- **Docs corpus** — supplier contracts, SOPs, returns/quality policies (for RAG)

All registered in **Unity Catalog** with schemas, lineage, and access grants.

## 6. Demand-forecasting model (the classical-ML pillar)
- Train a forecasting model (e.g., gradient-boosted regression / Prophet-style / a Databricks AutoML run) on the `sales` Delta table.
- **Track experiments + log metrics in MLflow**; **register the model in the MLflow Model Registry** (Unity Catalog models).
- Expose it as the `demand_forecast` tool the agent calls — and as its own Model Serving endpoint.
- Metric: forecast accuracy (MAPE/RMSE) tracked over time.

## 7. RAG pipeline (Vector Search)
- Chunk the docs **structure-aware** (~400 tokens, ~15% overlap); embed (Databricks foundation embedding model / `databricks-bge` or similar).
- Index in **Mosaic AI Vector Search** (Delta-synced index).
- Grounding discipline: answer only from retrieved context **with citations** (doc + clause); no match → say so / escalate. Never fabricate.

## 8. Text-to-SQL (Genie / Agent SDK)
- Expose the Delta tables to **Genie** (schema + column descriptions for grounding), or implement a text-to-SQL tool via the Agent SDK that generates + executes SQL against the warehouse.
- Guardrail: read-only SQL; validate/parameterize; return the SQL alongside the answer for transparency.

## 9. Evaluation (the differentiator)
- **Golden set** of ~50 questions across the three tool types, with expected answers / SQL / cited sources.
- **Mosaic AI Agent Evaluation + MLflow**: score answer correctness, **groundedness/faithfulness**, SQL correctness, tool-routing correctness, forecast accuracy; pointwise + LLM-as-judge.
- **Gate:** evaluation runs in CI / before promotion — a regression blocks the deploy. (Evals are the test suite for a non-deterministic system.)

## 10. Governance (Unity Catalog — the enterprise must-have)
- **Unity Catalog** governs tables, the vector index, and the registered model — one permission model, full **lineage** (which table/doc/model fed an answer).
- Row/column-level security and access grants per role; PII handling; audit of who asked what and which data was touched.
- The agent only accesses data the caller is authorized for.

## 11. Serving & UI
- Deploy the agent to a **Model Serving** endpoint (serverless).
- Thin **Databricks App / Streamlit** chat UI: question in → routed answer with the SQL, the forecast chart, and document citations shown.

## 12. Observability
- **MLflow Tracing** on every agent run: the route taken, each tool call (SQL text, retrieved chunks, forecast inputs), tokens, latency, cost.
- Dashboards on answer quality, latency, cost-per-query, tool-usage mix, eval scores over time.

## 13. Tech stack
Databricks Lakehouse · **Mosaic AI Agent Framework / Agent Bricks** · **Mosaic AI Vector Search** · **Genie** (text-to-SQL) · **MLflow** (tracking, registry, tracing, Agent Evaluation) · **Model Serving** · **Unity Catalog** · **Delta Lake** · Databricks foundation models (or Azure OpenAI via external model) · LangGraph (optional orchestration) · Streamlit/Databricks Apps · Python.

## 14. Build plan
See `docs/BUILD_PLAN.md` — milestones M0–M7 with ready-to-paste kickoff prompts. Build spec-driven, test/eval-first, one milestone at a time.

## 15. Demo & interview assets
- **3-min demo:** ask an analytics question (watch it generate SQL), a policy question (watch RAG cite the contract), then a composed one ("stockout risk + what the contract allows") that fans out across all three tools.
- **Have ready:** the architecture diagram, the MLflow eval scorecard, a Unity Catalog lineage screenshot, and the Model Serving endpoint.
- **Narrative:** *"LakeMind is the structured-plus-unstructured frontier — one governed agent that does analytics, forecasting, and document RAG over the Lakehouse, gated by evaluation. It's ClaimPilot's production discipline applied to the Databricks enterprise-AI stack."*
