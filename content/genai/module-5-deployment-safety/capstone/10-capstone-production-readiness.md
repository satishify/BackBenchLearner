---
title: "Capstone: Ship the Support-Ops Assistant Safely"
description: "One complete support-ops use case brings MCP, A2A, orchestration and the production checks together. This lesson walks through the ten launch checks, a full trace from dispatch to approved write, and the three takeaways for the whole stack."
---

It is the launch review for the support-ops assistant. It triages tickets, queries the product database, drafts a fix and waits for a human to approve before posting. The demo works.

The remaining question is what must be true before it goes live.

## The capstone brief

| Part | In the support-ops assistant |
| --- | --- |
| **Ingress** | A support engineer's user interface or a ticket event |
| **Orchestrator** | Holds global state, the trace and the human-approval queue |
| **Specialist agents** | Triage, diagnostics and comms, talking over A2A |
| **Tools** | support-db, logs, config and Slack, reached through an MCP gateway |
| **What the model decides** | Which tool to read, how to diagnose, what to draft |
| **What code decides** | Transitions, schema validation, authentication, budgets and destructive gates |
| **What the human decides** | Whether to post a public reply or change config |

## The full stack

```mermaid
flowchart LR
    I[Ingress<br/>user UI or ticket event] --> O[Orchestrator<br/>state and approval queue]
    O -->|A2A| T[Triage agent<br/>read-only]
    O -->|A2A| D[Diagnostics agent<br/>read-only]
    O -->|A2A| C[Comms agent<br/>drafts only]
    T --> G[MCP gateway<br/>policy, OAuth exchange, rate limits]
    D --> G
    C --> G
    G --> DB[support-db]
    G --> LG[logs]
    G --> CF[config]
    G --> SL[slack]
```

The model sits inside a bounded node. The graph and the gateway hold the controls around it.

## Ten checks to complete before launch

| Check | Control | Layer | Taught in |
| --- | --- | --- | --- |
| **1 Scoped OAuth tokens at the gateway** | Least privilege | Gateway | Lessons 4 and 9 |
| **2 Allowlist of approved MCP servers** | Least privilege | Gateway | Lesson 4 |
| **3 Untrusted servers sandboxed, egress limited** | Sandboxing | Server | Lessons 4 and 9 |
| **4 Human approval on destructive tools** | Mandatory approval | Host | Lessons 2, 6 and 8 |
| **5 Tool definitions hashed and pinned in CI** | Definition pinning | CI | Lessons 4 and 9 |
| **6 `traceparent` propagated in `_meta`** | Tracing | Observability | Lesson 9 |
| **7 PII redacted before spans are exported** | Privacy | Observability | Lesson 9 |
| **8 Tool-selection and trajectory evals in CI** | Evaluation | CI | Lessons 5 and 9 |
| **9 Step and token budgets on every run** | Budgets | Orchestrator | Lessons 6 and 9 |
| **10 Idempotency keys on all writes** | Safe retries | Tools | Lessons 8 and 9 |

A launch is not ready while any check has no evidence. "We plan to add it" is not evidence.

## Worked run: ticket 4812, trace-99a

| Step | What happens | Contract | Control | State and evidence |
| --- | --- | --- | --- | --- |
| **1 Dispatch** | Ticket arrives; orchestrator sends an A2A task to the diagnostics agent | A2A | Scoped task | Orchestrator checkpoint carries `trace-99a` |
| **2 Read** | Diagnostics calls support-db and logs through the gateway with a read-only scope | MCP | Scoped token and gateway allowlist | Span for `mcp.tools/call` and `sql.query` |
| **3 Return artifact** | Diagnostics returns a structured root-cause artifact: database connection pool exhaustion | A2A | Artifact schema | Structured artifact stored with trace |
| **4 Draft** | Orchestrator passes the root cause to the comms agent, which drafts a customer reply and a config patch | A2A | No write tool | Drafts recorded, not sent |
| **5 Approval gate** | `post_public_reply` is destructive, so the orchestrator checkpoints and notifies an engineer in Slack | Host and Slack | Mandatory approval | Durable checkpoint waits; approval request logged |
| **6 Execute** | Engineer approves; orchestrator makes the final MCP write call with an idempotency key | MCP | Human approval plus idempotency | Write logged with approver, trace and key |

The read half is safe to automate because it cannot change anything. The write half waits for a person, survives a wait of hours in the database, and still cannot duplicate the post if the call is retried.

## Capstone worksheet

Use these rows for your own system.

| Decision | Answer for the support-ops assistant | Rule |
| --- | --- | --- |
| **Where does the model's decision end?** | The model proposes tools, diagnosis and drafts | JSON Schema and host policy enforce the limits |
| **Who holds state?** | The orchestrator checkpointer; MCP stays stateless | Explicit handles for pagination, not server sessions |
| **Which connector for which peer?** | MCP for tools; A2A for other teams' agents | If the other side executes, MCP; if it reasons, A2A |
| **How are tools scoped?** | Triage and diagnostics read-only; comms drafts only; writes pass approval | Never give every agent every server |
| **What is the blast radius?** | No export tool, egress allowlist, sandboxed servers, pinned definitions | Assume the connector is untrusted |
| **How is cost bounded?** | `max_steps`, `max_tokens`, cached tool lists, parallel reads, backoff | A retry needs an idempotency key |
| **Where is the evidence?** | `traceparent` from orchestrator to SQL, PII redacted, hashes and `isError` rates | If it is not recorded, it is not a control |

## What's next for the standards

| Horizon | Direction | What it covers |
| --- | --- | --- |
| **Near term** | Extensions framework | Standard capability negotiation for multimodal streaming, binary artifacts and fine-grained permissions |
| **Mid term** | Federated registries | Automated supply-chain checks and policy as code for internal MCP and A2A catalogs |
| **Emerging** | Agent payments | Early protocols such as x402 and AP2 that let agents pay for metered MCP tools and A2A services |

These are directions to watch. They do not replace the controls in the ten checks.

## Three takeaways for the whole stack

| Guiding question | Takeaway |
| --- | --- |
| **Where does the model's decision end and code begin?** | **Draw the boundary.** Let models reason over flexible inputs, but keep state transitions, authentication and destructive gates in deterministic code |
| **Who holds state?** | **Stateless wires, stateful graphs.** Keep MCP servers stateless and scalable; hold durable workflow state in the orchestrator |
| **What is the blast radius of a malicious tool?** | **Defend and observe.** Treat every tool description and result as untrusted, and trace from prompt to database through `_meta` |

The stack you have now assembled is:

```text
Ingress -> Orchestrator -> A2A -> Specialist agents -> MCP -> Gateway -> Tool servers
```

## Capstone exercise

Write a one-page design for one agent you own. Answer six questions:

| Prompt | What a good answer names |
| --- | --- |
| **What does the model decide, and what does code decide?** | A boundary with schema validation and approval gates on the code side |
| **Who holds workflow state, and what happens during a four-hour wait?** | Checkpointer or durable workflow, not server memory |
| **Which tools does each agent get?** | Per-agent scopes, with the write path separated |
| **What could a poisoned result make the agent try next?** | The next tool call, context, and the egress rule that limits it |
| **Which ten launch checks have evidence today?** | Each check mapped to a record, an owner and a review frequency |
| **What is the one trace you would show an auditor?** | `traceparent` across orchestrator, A2A, MCP and SQL, with PII redacted |

:::key
MCP standardises how agents reach tools, A2A standardises how agents reach each other, and orchestration holds the state and gates. The system is safe only when the model is bounded by code, the wires stay stateless and the graph stays stateful.
:::

## What goes wrong

- Passing the demo and treating the ten checks as documentation to write later.
- Letting the comms agent hold a direct write credential instead of going through the gateway and approval queue.
- Keeping the approval wait in process memory, then losing it on a deploy.
- Tracing only the model call, so a slow SQL query looks like a slow model.
- Calling a retry "safe" when the write has no idempotency key.

## One-line summary

The support-ops assistant ships safely when its model is bounded by deterministic code, its MCP servers are stateless and scoped, its durable state and approvals live in the orchestrator, and every one of the ten launch checks has evidence.

## Key terms

- **Support-ops assistant** — The running example: an orchestrator plus triage, diagnostics and comms agents that reads tickets and writes only through an approval gate.
- **Launch check** — One of ten pre-launch controls covering tokens, servers, sandboxing, approvals, pinning, tracing, redaction, evals, budgets and idempotency.
- **Blast radius** — Everything a malicious tool description, result or server process can affect.
- **Trace context** — The propagated identifier and `_meta` fields that connect the orchestrator, A2A, MCP and SQL spans.
- **Federated registry** — A catalog model for discovering verified MCP and A2A services across organisations.
- **Agent payments** — Emerging protocols such as x402 and AP2 for agents paying for metered tools and services.
