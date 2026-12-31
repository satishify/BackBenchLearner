---
title: "Operating the System: Defence in Depth, Tracing and Evaluation"
description: "Security rests on four independent layers of defence, one trace spans from the orchestrator to the SQL query, and evaluation covers components, trajectories and outcomes. This lesson also covers budgets, caching, parallel reads and safe retries."
---

A support ticket times out in production. The model answered in 400 ms. The MCP call took 1.8 seconds. Inside it, the SQL query took 1.5 seconds.

Without a trace that spans all four, the team would blame the model. The operations layer is how you see what actually happened and limit what can go wrong.

## Defence in depth: four independent layers

```mermaid
flowchart LR
    H[1 Host<br/>agent and approval] --> G[2 Gateway<br/>scoped tokens]
    G --> S[3 Sandbox<br/>MCP server]
    S --> C[4 CI<br/>pinned definitions]
```

| Layer | Control | What it does |
| --- | --- | --- |
| **1 Host** | Mandatory approval | Hard-code confirmation for external writes, financial changes and data deletion |
| **2 Gateway** | Least privilege | Exchange the user's token for narrow, tool-specific scopes; allow only approved servers |
| **3 Server** | Sandboxing | MicroVMs or locked-down containers with read-only files and an egress allowlist |
| **4 CI** | Definition pinning | Hash and pin tool definitions so an update cannot silently add instructions |

The layers are independent. A compromised gateway does not remove the host approval gate. A rewritten tool description does not defeat the egress allowlist. A malicious server process still runs inside a sandbox.

## One OpenTelemetry trace should span from the orchestrator to the SQL query

Each bar is one span, and indentation in the trace shows which step called which.

```mermaid
flowchart LR
    O[orchestrator.run] --> L[llm.generate]
    O --> A[a2a.delegate]
    A --> M[mcp.tools/call]
    M --> Q[sql.query<br/>largest span]
```

Here the SQL query fills most of the tool call, so the database, not the model, is the bottleneck. That is the kind of answer only a connected trace gives you.

How to build it:

- Propagate the W3C `traceparent` in MCP and A2A `_meta`.
- Log input and output hashes, latency and `isError` rates.
- Redact PII before spans are exported.

## Evaluate components, trajectories and end-to-end outcomes

| Level | What it measures | Examples |
| --- | --- | --- |
| **Component evals** | Tool choice and single-step correctness | Tool-selection accuracy, argument schema validity, red-team suites for injection resistance |
| **Trajectory evals** | Whether the agent followed the expected path | Did it make the expected sequence of MCP calls, without redundant loops? |
| **End-to-end outcomes** | Whether the task actually succeeded | LLM-as-judge and human-graded regression sets measuring whether the ticket was resolved |

Run them on every change to a prompt, a model or an MCP server version. A model upgrade can change tool selection even when your code did not change.

## Budgets, caching, parallelism and idempotency control cost and failure

| Control | How it works | What it prevents |
| --- | --- | --- |
| **Hard budgets** | Enforce `max_steps` and `max_tokens` on every run | A loop that runs away |
| **Tool-list caching** | Cache the static `tools/list` definitions with prompt caching | Paying for the same tool descriptions on every turn |
| **Parallel reads** | Run independent MCP reads together with `asyncio.gather` or `Promise.all`, and stream partial answers | Waiting for slow reads one after another |
| **Safe retries** | Bounded exponential backoff on HTTP 429 and 503, plus idempotency keys on every tool that changes state | Duplicate writes and retry storms |

There is a dependency between the last two ideas: retries are safe only when a state-changing tool is idempotent or receives an idempotency key. A retry without one can duplicate a reply or a refund.

:::warn
Redacting PII after export is too late. Filter or hash sensitive fields before a span leaves the service.
:::

## Check yourself

| Question | Answer |
| --- | --- |
| Which layer exchanges the user's token for narrow, tool-specific scopes? | The gateway |
| Which evaluation level checks for redundant MCP loops? | Trajectory evals |
| Which control stops a run from looping forever? | Hard budgets such as `max_steps` and `max_tokens` |

## What goes wrong

- Relying on one control and calling it defence in depth.
- Exporting traces that contain raw customer data.
- Testing only the final answer and ignoring which tools were called along the way.
- Adding retries without idempotency keys on writes.
- Re-sending every tool schema on every turn when the list is static.
- Running evals once at launch instead of on every prompt, model or MCP server change.

## One-line summary

Operate the system with four independent defence layers, a trace that connects the orchestrator to the SQL query, evaluation at component, trajectory and outcome level, and hard budgets plus idempotency around every loop and retry.

## Key terms

- **Defence in depth** — Independent layers of control so one failure does not remove the others.
- **Least privilege** — Exchanging a broad token for narrow, tool-specific scopes at the gateway.
- **Sandboxing** — Running an MCP server in a MicroVM or locked-down container with limited files and egress.
- **Definition pinning** — Hashing and pinning tool definitions in CI so they cannot change silently.
- **OpenTelemetry trace** — A connected set of spans following one request across services.
- **`traceparent`** — The W3C trace context header propagated in MCP and A2A `_meta`.
- **Component eval** — A test of one step, such as tool-selection accuracy or schema validity.
- **Trajectory eval** — A test of the sequence of calls an agent made.
- **Idempotency key** — A key on a state-changing call that makes a retry safe.
