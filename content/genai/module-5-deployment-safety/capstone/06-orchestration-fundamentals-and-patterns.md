---
title: "Orchestration: Control Flow, State and Eight Patterns"
description: "A bare agent loop has no limits, checkpoints, approval gates or traces. This lesson covers the workflow-to-agent spectrum, eight orchestration patterns, durable checkpoints and scoping MCP tools per agent."
---

Here is the loop in most demos.

```python
while not done:
    action = llm(messages)  # no step limit
    result = tool(action)   # no checkpoint
    messages.append(result) # no approval gate, no trace
```

It works for a quick task. In production, it breaks in four predictable ways.

| Gap | What happens |
| --- | --- |
| **Unbounded loops** | Nothing stops runaway steps or cost spikes |
| **Lost state** | A restart or a multi-hour approval wipes the run |
| **No guardrails** | Compliance-critical steps depend on the model alone |
| **No trace** | You cannot see which path the agent took or why |

Orchestration adds explicit control flow, durable state, memory, human-in-the-loop steps and tracing.

## Workflows and agents sit at two ends of one spectrum

| Position | Who decides | In the support-ops assistant |
| --- | --- | --- |
| **Deterministic workflow** | Code defines the exact path; LLMs act as isolated text or classification functions inside fixed steps | Tag every new ticket by product area |
| **Hybrid: production sweet spot** | A deterministic skeleton holds the business rules, with bounded agentic loops inside specific nodes | A fixed triage, diagnose, approve and post pipeline, with a free loop only inside "diagnose" |
| **Autonomous agent** | The LLM chooses the steps, tools and when to stop at runtime | "Look through the logs for anything unusual this week" |

```mermaid
flowchart LR
    W[Deterministic workflow<br/>more predictable] --> H[Hybrid<br/>fixed skeleton plus bounded loops]
    H --> A[Autonomous agent<br/>more flexible]
```

Rule of thumb: start on the left, and move right only where a step genuinely needs judgement at runtime.

## Four patterns cover most single-agent designs

| Pattern | Flow | Use when | Example |
| --- | --- | --- | --- |
| **ReAct loop** | plan, call, observe, repeat | The steps cannot be known in advance | Investigating an unfamiliar error |
| **Prompt chaining** | extract, classify, draft, with checks between steps | The steps are known and each output can be checked | Summarise, classify, then draft a reply |
| **Router** | classify, then send to handler A, B or C | Requests fall into clear categories | Billing, bug or how-to tickets |
| **Parallel fan-out** | run independent subtasks at once, then gather | Subtasks do not depend on each other | Read billing, logs and docs together |

Parallel fan-out cuts latency to that of the slowest branch. ReAct is the flexible one, and it is also the pattern that most needs a step limit and a budget.

## Four more patterns cover most multi-agent designs

| Pattern | Flow | Use when | Watch out for |
| --- | --- | --- | --- |
| **Supervisor and workers** | A central agent delegates subtasks and combines outputs | One request needs several experts and a single combined answer | The supervisor becomes a hidden bottleneck or loses track of workers |
| **Handoff** | The active agent passes full control of the conversation to a specialist | The conversation should move for good | The original agent should not keep acting after handoff |
| **Graph or state machine** | Explicit nodes and conditional edges govern loops and branches | You need auditable branches, retries and approval gates | The graph must stay readable as it grows |
| **Swarm** | Peers collaborate through a shared blackboard with no central coordinator | Rarely: open-ended research | Hardest pattern to bound and debug |

## Try the two scenarios

| Scenario | Pattern | Why |
| --- | --- | --- |
| **Invoice:** ingest a PDF invoice, extract line items, check totals in Python and flag anomalies | **Prompt chaining** | The steps are fixed and each output can be checked before the next step |
| **Support chat:** billing questions move permanently to a refund specialist with its own tools | **Handoff** | Control of the conversation moves for good to a specialist agent |

## Checkpoints let a run pause for hours and resume

| State | What it holds | Where it lives |
| --- | --- | --- |
| **Short-term state** | Thread messages and scratch variables, saved as a checkpoint at every node transition | The orchestrator's checkpointer |
| **Long-term memory** | Facts that outlive one session, such as user preferences and embeddings of solved tickets | A durable store |
| **Durable execution** | The run sleeps in a database while a human decides, then continues exactly where it stopped | Database plus orchestrator |

```mermaid
flowchart LR
    S1[Step 1] --> S2[Step 2]
    S2 --> CP[Checkpoint to Postgres]
    CP --> W[Waiting for approval<br/>up to 4 hours]
    W --> S3[Step 3 resumes]
```

This is the answer to "who holds state?": the framework's checkpointer holds workflow state, while MCP stays stateless underneath.

## MCP plugs in at the leaves, with tools scoped per agent

```mermaid
flowchart LR
    O[Orchestrator] --> T[Triage agent<br/>read-only tickets and docs]
    O --> B[Billing agent<br/>read-only billing and customers]
    O --> F[Fixer agent<br/>write config and tickets]
    F --> G[Approval gate<br/>every write]
```

| Agent | MCP scope | What it can do |
| --- | --- | --- |
| **Triage agent** | Read-only tickets and docs | Read and classify tickets; it cannot change anything |
| **Billing agent** | Read-only billing and customers | Look up invoices and plans; it cannot issue a refund |
| **Fixer agent** | Write-capable config and tickets | The only agent that can write, and every write passes the approval gate |

We never give every agent every server. Scoped tool binding is an orchestration decision as much as a security one: a narrow tool list is also easier for the model to choose from.

:::tip
Ask which pattern your current system uses. If the answer is "a while loop that calls the model", you have ReAct without the guardrails. Start by adding a step limit, a checkpoint and an approval gate for writes.
:::

## What goes wrong

- Treating every step as autonomous when a fixed workflow would be cheaper and easier to audit.
- Running ReAct without a step limit, token budget or trace.
- Using a swarm for a task that needs bounded, auditable steps.
- Losing a four-hour human approval because workflow state lived only in memory.
- Giving every agent every MCP server because scoping takes extra work.

## One-line summary

Orchestration turns a bare loop into explicit control flow, durable checkpoints and scoped tools, so use the least autonomous pattern that can do the job and keep the graph in charge of approvals.

## Key terms

- **Orchestration** — The layer that decides who acts next, what state persists and when a human steps in.
- **Hybrid pattern** — A deterministic skeleton with bounded agentic loops inside specific nodes.
- **ReAct loop** — A plan, call, observe loop that repeats until the model judges the task done.
- **Prompt chaining** — A fixed sequence of steps with deterministic checks between them.
- **Parallel fan-out** — Independent subtasks run at once and their results are combined.
- **Handoff** — Passing full control of the conversation from one agent to a specialist.
- **Checkpoint** — A saved snapshot of a run at a node transition so it can pause and resume.
- **Durable execution** — Persisting a run in a database while it waits, then resuming exactly where it stopped.
