# BUILD_PLAN.md — LakeMind milestones

Work top to bottom, one milestone per focused session. Don't start a milestone until the previous one's acceptance criteria pass. Build on a Databricks workspace (free Community/Express edition or a trial covers everything except large-scale serving). The **Prompt** line is a ready-to-paste kickoff.

> Rule of thumb: implement against the named spec section, eval-first, one concern at a time. Verify product/API names against current Databricks docs.

---

## M0 — Workspace, Unity Catalog & data foundation
**Spec:** §5, §10. **Build:** a Databricks workspace; a Unity Catalog catalog `lakemind` with schemas; create and populate **Delta tables** (sales, inventory, suppliers, shipments) from a synthetic CPG/supply-chain generator; upload the docs corpus (contracts, SOPs) to a volume; set table/column descriptions and access grants.
**Acceptance:** tables queryable in Unity Catalog with lineage; grants set; docs in a governed volume.
**Prompt:** *"Implement M0: set up the `lakemind` Unity Catalog catalog, generate synthetic Delta tables (sales, inventory, suppliers, shipments) and a docs corpus, with schemas, descriptions, and access grants."*

## M1 — Demand-forecasting model (MLflow)
**Spec:** §6. **Build:** train a demand-forecasting model on the `sales` table (AutoML or a gradient-boosted/Prophet-style model); **track in MLflow**, log MAPE/RMSE, and **register in the MLflow Model Registry (Unity Catalog)**.
**Acceptance:** a registered, versioned forecasting model; metrics logged; can predict next-period demand for a SKU.
**Prompt:** *"Implement M1: train and MLflow-register a demand-forecasting model on the sales Delta table, logging accuracy metrics; expose a predict function."*

## M2 — RAG over the docs corpus (Vector Search)
**Spec:** §7. **Build:** structure-aware chunking (~400 tok, ~15% overlap), embeddings, a **Mosaic AI Vector Search** Delta-synced index over the contracts/SOPs; a `search_docs` retrieval function returning chunks **with citations**; "insufficient context" path.
**Acceptance:** retrieval returns cited chunks; no-match returns insufficient-context (no fabricated citations).
**Prompt:** *"Implement M2: build a Vector Search index over the docs corpus with structure-aware chunking, and a search_docs tool that returns cited chunks and handles no-match."*

## M3 — Text-to-SQL over the Lakehouse (Genie / Agent SDK)
**Spec:** §8. **Build:** expose the Delta tables to **Genie** (or a text-to-SQL tool via the Agent SDK) with schema/column grounding; a `query_lakehouse` tool that generates **read-only** SQL, executes it, and returns the result **plus the SQL** for transparency.
**Acceptance:** NL analytics questions return correct results; SQL is read-only and surfaced; bad/ambiguous queries handled gracefully.
**Prompt:** *"Implement M3: a query_lakehouse text-to-SQL tool (Genie or Agent SDK) over the Delta tables, read-only, returning results and the generated SQL."*

## M4 — The agent: routing + composition
**Spec:** §4. **Build:** a supervisor agent (Mosaic AI Agent Framework / LangGraph) wiring the three tools — `query_lakehouse`, `search_docs`, `demand_forecast`; intent routing; multi-tool **composition** for complex questions; grounded answer assembly with citations/sources.
**Acceptance:** analytics, policy, forecast, and composed questions each route correctly and return grounded answers; routing logic is explicit, not prompt-buried.
**Prompt:** *"Implement M4: the supervisor agent that routes to and composes the three tools, assembling a grounded, cited answer. Add unit tests for routing."*

## M5 — Evaluation harness + gate
**Spec:** §9. **Build:** a **golden set** (~50 questions across the three tool types) with expected answers/SQL/sources; **Mosaic AI Agent Evaluation + MLflow** scoring correctness, groundedness/faithfulness, SQL correctness, routing correctness, forecast accuracy; a gate that fails on regression.
**Acceptance:** eval run emits a scorecard; the gate blocks promotion on a seeded regression.
**Prompt:** *"Implement M5: the agent evaluation harness with a golden set and Agent Evaluation/MLflow metrics, plus a gate that fails on regression."*

## M6 — Serving + UI
**Spec:** §11. **Build:** deploy the agent to a **Model Serving** endpoint; a thin **Databricks App / Streamlit** chat UI that shows the answer, the generated SQL, the forecast chart, and document citations.
**Acceptance:** the endpoint serves a question end-to-end; the UI shows answer + SQL + chart + citations.
**Prompt:** *"Implement M6: deploy the agent to a Model Serving endpoint and build a Streamlit/Databricks App chat UI showing answer, SQL, forecast, and citations."*

## M7 — Governance & observability polish
**Spec:** §10, §12. **Build:** finalize Unity Catalog grants + lineage; **MLflow Tracing** on every agent run (route, tool calls, SQL/chunks/forecast inputs, tokens, latency, cost); a quality/cost dashboard; README, architecture diagram, demo script, ADRs.
**Acceptance:** lineage visible end-to-end; traces + cost/latency dashboard live; repo is demoable and documented.
**Prompt:** *"Implement M7: finalize Unity Catalog governance/lineage, MLflow tracing and a cost/quality dashboard, and write the README, diagram, and demo script."*

---

### Demo cut line
After **M5** you have a defensible, eval-gated copilot to demo. M6–M7 make it production-grade and presentable. Pair with ClaimPilot for a two-cloud (Azure + Databricks), two-flagship portfolio.
