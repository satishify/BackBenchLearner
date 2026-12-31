---
title: "Module 5 - Deployment, APIs and AI safety short study"
slug: module-5-deployment-safety
module: "Module 5"
minutes: 20
description: "Short revision for Module 5.1–5.4: responsible AI governance, FastAPI real-time and batch serving, six incident patterns, and MCP, orchestration and A2A."
---

Chapters **5.1–5.4**. A 20-minute pass over the rules, tables and control names that connect them: policies only count when backed by enforced limits and evidence.

## 5.1 Responsible & Trusted AI Essentials

- **Responsible vs trustworthy AI**: responsible = what an organisation promises; trustworthy = what it can prove to an outside reviewer.
- **Air Canada (Moffatt)**: the organisation deploying a chatbot is liable for what it says; "the chatbot is responsible" fails.

| Five leader questions | Evidence that answers them |
| --- | --- |
| 1 Does it work as intended? | Written purpose, tests against it, production monitoring |
| 2 Who could it harm? | Affected groups identified, impact assessment, per-group error rates |
| 3 Whose data does it use? | Data sources, consent/lawful basis, data-flow map of what leaves |
| 4 Can a non-engineer understand why? | Plain-language inputs, logic, limits and decision reasons |
| 5 Who is accountable when wrong? | Named owner, escalation path, remedy for affected people |

- **Amazon recruiting case**: bias entered via historical mostly-male résumés and proxy features, not an explicit rule in code.
- **EU AI Act roles**: **deployer** (Art. 26) = use as instructed, competent human oversight, monitor, keep logs. **Provider** = builds or markets under its own name. Rebranding, substantially modifying or repurposing into high-risk (**Art. 25**) shifts provider duties onto you.
- **Four levers and limits**: law (slow, category-based), guidance (voluntary), standards (process ≠ outcome; ISO/IEC 42001 certifiable), incentives (fast, driven by what is visible — e.g. customer contracts).
- **Five governance layers**: Data → Models → Tools & permissions → Human oversight → Evidence. One weak layer breaks the chain.
- **CONTROL** = good agent governance (ownership, scalable oversight, non-discrimination, transparency, responsibility, alignment, learning). **HATCH** = how oversight fails: **H**uman overreliance, **A**utomation bias, **T**ransparency gaps, **C**ontrol lapses, **H**aphazard oversight.

| Five essential controls | Core check |
| --- | --- |
| 1 Guardrails | What may it say/do, and who tests limits still work? |
| 2 Privacy | What data enters, where it goes, retention (Samsung 2023 lesson) |
| 3 Hallucination management | Treat output as draft; verify in proportion to stakes |
| 4 Cost control | Who owns the bill, and at what spend does it stop itself? |
| 5 System documentation | Maintained owner, boundaries, failure detection record |

- Score each control **0** missing / **1** informal / **2** documented, tested, owned.
- **One-page system record** = Owner (named) + Permitted boundaries & limitations + Detection & response (signals, kill switch, rollback, escalation, remedy).
- **TRUST** reviews controls; **MASCOT** improves failure detection (don't rely on one metric, check group performance, watch spurious proxies, monitor drift, treat confidence scores carefully, test diverse data).
- **Vendor evidence**: demand validation with confidence thresholds, scorecards, known limits/adverse events, bias & robustness results, audit/liability clauses and incident notification. **Red flag**: broad liability waiver + refusal to share test evidence.

## 5.2 REST APIs with FastAPI: Real-Time vs Batch

| Status code | Meaning for an ML endpoint | Client behaviour |
| --- | --- | --- |
| **200** | Prediction in body | Use result |
| **202** | Batch job queued | Poll `status_url` or await webhook |
| **422** | Schema/input validation failed | Fix request; retrying unchanged fails again |
| **429** | Rate limit hit | Back off and retry |
| **503** | Loading or overloaded | Retry later or use fallback |

- Never return 500 for bad input, or 200 with an error body. Return safe structured errors without stack traces or credentials.
- **FastAPI rule**: waiting on I/O (DB, cache, external API) → `async def` with `await`. Model maths (CPU/GPU) → plain `def` or `run_in_threadpool` (running it directly inside `async def` blocks the event loop). **Load model once at startup.**
- **Three guards**: structured error handling, authentication (API key/OAuth2 scoped), rate limits (also slows model-copying probes).
- **Latency budget**: feature lookup (~15 ms) and preprocessing (~20 ms) often exceed forward pass (~12 ms); leave headroom (e.g. ~41 ms of 100 ms) for tail latency.
- **Weight memory** = parameters × bytes/param: 7B → FP32 28 GB, FP16 14 GB, INT8 7 GB. **KV cache** also grows with context length and batch size. Re-evaluate per-group metrics after quantisation.
- **Dynamic micro-batching**: knobs are max batch size and max wait (e.g. 16 requests or 5 ms); boosts GPU throughput at small added latency.
- **Failure path**: fallback model is often the least-tested model you own. Put degraded defaults in the response contract; test fallbacks; every timeout default has someone who pays.
- **Batch contract**: `POST` → `202 Accepted` with `job_id` + `status_url` → queue → workers score chunks to storage → `GET /jobs/{id}` (`queued/running/completed/failed`) or webhook. Survive crashes via **chunk + checkpoint + idempotency**.
- **Serving spectrum** (cheap/stale → fresh/costly): pure batch → precompute & look up → two-stage → streaming → pure real-time.
- **Six questions**: 1–3 (blocked caller? input freshness? volume & spikes?) pick the pattern; 4–6 (cost of late/missing, cost & reversibility of wrong, logging/explainability) set safeguards.
- **Monitoring**: label predictions with model/feature versions; rollback on behaviour drift, not only HTTP 500s; an alert without a named owner is just a chart.

## 5.3 Case Patterns in Responsible AI

- **Five incident questions** (different from 5.1 leader questions): 1 What happened? 2 Whose authority? 3 What could it change? 4 Could anyone see/intervene? 5 What did the org do after?
- Label every case with **Pattern + Control + Evidence**. Evidence is a record an auditor can check, not a policy statement.

| Pattern | Signature | Primary control / gate |
| --- | --- | --- |
| 1 Wrong answer → commitment | Output treated as the org's word (Air Canada, Chevrolet, MyCity, court fake citations) | Hallucination mgmt: grounded source + named verifier; CLEAR |
| 2 Deletes/modifies consequence | Write/delete rights wider than task (DataTalks `terraform destroy`, Kiro outage) | Guardrails: permission ladder, scoped tokens, rollback |
| 3 Keeps acting after stop | Stop lives in prompt, not platform; copies survive disconnect | Guardrails: platform stop, per-action approval, revocation of stored data |
| 4 Sensitive data in prompts/tools | Data crosses unlogged boundary (EchoLeak, share links) | Privacy: data-loss rules, entitlements, egress limits |
| 5 Supply chain → production | Untrusted package/code/agent reaches prod (Amazon Q/Nx, poisoned deps) | Guardrails + docs: CERTIFY, pinning, isolation |
| 6 Spending / financial decision | Money moves on model or deepfake say-so (Arup CFO) | Cost control: spend caps, dual approval, call-back |

- **Permission ladder**: Read/advise → Write/modify → Approve → Spend/irreversible. Higher tiers need value limits, human approval, hard system limits, two-person rule and kill switch.
- **Frameworks quick map**: **CLEAR** (claims, limitations, ethics, authenticity, reality — public claims); **SHIELD UP** (risk scenarios → escalation pathways → stop; escalation = stop); **CERTIFY** (conformance, external audit, repeatability, technical, interoperability, framework coverage, benchmark yield — pre-launch assurance); **NIST AI RMF 1.0** (GOVERN cross-cutting + MAP, MEASURE, MANAGE); **ISO/IEC 42001:2023** (certifiable PDCA management system, not a guarantee of model safety).
- **Evidence statement**: *"We can show that [outcome], because [record] is recorded in [system], and reviewed by [named role] every [frequency]."*

## 5.4 Wiring the Agentic Stack: MCP, Orchestration & A2A

- **Why MCP**: replaces N×M private connectors with N+M (5 hosts × 20 tools: 100 → 25). USB-C analogy holds for the wire, not meaning: tool descriptions are natural language and can steer the model. MCP is a JSON-RPC 2.0 protocol, not an agent framework or REST replacement.

| MCP piece | Rule / detail |
| --- | --- |
| Roles | Host (app + security policy) owns 1:1 MCP client per server; LLM never calls a server directly |
| Primitives | **Tools** = model-controlled; **Resources** = app-controlled (URI); **Prompts** = user-controlled (slash commands) |
| Annotations | `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint` — hints only, never auto-approve on them |
| Errors | **Protocol error** (bad JSON/method/schema) → plumbing/model doesn't see it. **Tool error** (`isError: true` result) → model context so it can recover |
| Transports | **stdio** = local child process with your OS privileges. **Streamable HTTP** = remote, OAuth 2.1 resource server (Client ID Metadata Documents) |
| Stateless spec | No handshake/session ID; context in `_meta`; `server/discover`; explicit handles (`h_7f3a`), `input_required`, `subscriptions/listen` |
| Gateway routing | `Mcp-Method` and `Mcp-Name` headers → route/rate-limit without parsing JSON; round-robin replicas, no sticky sessions |
| Server design | Few outcome-oriented tools beat 50 thin ones (token bloat + accuracy drop); descriptions need arg patterns/examples; test unit + protocol + end-to-end with MCP Inspector |

- **MCP security attacks**: indirect prompt injection / poisoned results, tool-description poisoning and rug pulls, over-broad stdio credentials. Defence: narrow scopes, egress allowlists, pin tool definitions, verify descriptions, human approval for writes.
- **Spectrum**: deterministic workflow → **hybrid (fixed skeleton + bounded agent loops = production sweet spot)** → autonomous agent.
- **8 patterns**: ReAct (flexible, needs budget), prompt chaining (known checkable steps), router (categories), parallel fan-out (independent subtasks; latency = slowest branch); supervisor/workers, handoff (original stops acting), graph/state machine (auditable branches + approvals), swarm (hardest to bound).
- **Framework fit**: LangGraph (state graph, complex branching), Microsoft Agent Framework (Azure/enterprise), OpenAI Agents SDK (handoffs), Claude Agent SDK (code/files), Google ADK (hierarchy, GCP), CrewAI (role crews), Pydantic AI (typed agents), Temporal (durable crash-proof execution), n8n (visual automation).
- **MCP vs A2A**: MCP = vertical (agent → tools, executes). A2A = horizontal (agent → opaque peer agent, reasons itself). Agent card at `/.well-known/agent.json`; tasks `submitted → working → input-required/completed` over SSE/webhooks; MCP gateway sits between agents and MCP servers.
- **Four defence layers**: host approval → gateway token exchange/scopes → sandbox (container/microVM) → CI tool-definition hash pinning.
- **Observability & evals**: one OpenTelemetry trace (`traceparent` propagated in `_meta`) from `orchestrator.run` to `sql.query`; redact PII before export. Evaluate **component**, **trajectory** and **outcome** levels.
- **Reliability/cost**: token and step budgets, cache tool lists, parallel read-only calls, backoff + **idempotency keys** on writes.
