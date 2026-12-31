---
title: "The System: MCP, A2A and the Reference Architecture"
description: "MCP connects an agent to its tools vertically; A2A connects agents to each other horizontally. This lesson covers agent cards, task lifecycles, the reference architecture with a gateway, and a trace that spans a read-only diagnosis and an approved write."
---

The triage agent finds that ticket 4812 needs a refund decision from billing. Billing is owned by another team, runs a different framework and reasons for itself. Treating it as an MCP tool would be the wrong shape.

The right shape is an agent peer. That is the job of A2A.

## MCP is vertical, A2A is horizontal

| Protocol | Direction | What is on the other side | What it does |
| --- | --- | --- | --- |
| **MCP** | Vertical: one agent down to its tools, APIs and data | A tool | Executes; it does not reason |
| **A2A** | Horizontal: across teams, frameworks or vendors | An opaque agent | Reasons for itself and shares only results |

```mermaid
flowchart LR
    O[Orchestrator<br/>LangGraph] -->|A2A| B[Billing agent<br/>CrewAI]
    O -->|MCP| T[tickets]
    O -->|MCP| L[logs]
    B -->|MCP| S[stripe]
```

Rule of thumb: if the other side just executes, use MCP. If it thinks for itself and another team owns it, use A2A.

## A2A is built on agent cards, tasks and streamed artifacts

An agent card lives at `/.well-known/agent.json`. Other agents fetch it to learn what the agent can do, whether it streams and how to authenticate, much like an MCP tool list.

```json
{
  "name": "billing-agent",
  "skills": [{ "id": "refund" }],
  "capabilities": { "streaming": true },
  "securitySchemes": {}
}
```

A refund may take minutes, so tasks are asynchronous. The caller gets status updates and structured artifacts over SSE or webhooks.

```mermaid
flowchart LR
    S[submitted] --> W[working]
    W --> I[input-required]
    I --> W
    W --> C[completed]
```

`input-required` pauses the task until the caller supplies more detail. A2A was introduced by Google and joined MCP at the Agentic AI Foundation in August 2026.

## The reference architecture puts a gateway between agents and tools

```mermaid
flowchart LR
    I[Ingress<br/>user UI or ticket event] --> O[Orchestrator<br/>global state and approval queue]
    O -->|A2A| T[Triage agent]
    O -->|A2A| D[Diagnostics agent]
    O -->|A2A| C[Comms agent]
    T --> G[MCP gateway<br/>policy, token exchange, rate limits]
    D --> G
    C --> G
    G --> DB[support-db]
    G --> LG[logs]
    G --> CF[config]
    G --> SL[slack]
```

Four parts matter:

- **Ingress** receives the user request or a ticket event.
- **The orchestrator** holds global state and the human-approval queue.
- **Specialist agents** talk to each other over A2A and expose no direct credentials.
- **The MCP gateway** enforces policy, OAuth token exchange and rate limits before any tool server is reached.

Each specialist agent can be built in a different framework because A2A and MCP are the only contracts between the parts. That is what makes the architecture mixed-framework rather than framework-locked.

## Walkthrough: one trace ID follows the request through every hop

The support-ops run carries trace ID `trace-99a`.

| Half | Step | What happens |
| --- | --- | --- |
| **Read-only** | 1 Dispatch over A2A | The ticket arrives and the orchestrator sends an A2A task to the diagnostics agent |
| **Read-only** | 2 Read through the gateway | The agent calls support-db and logs through the MCP gateway with a read-only scope |
| **Read-only** | 3 Return an artifact | It returns a structured root-cause artifact, database connection pool exhaustion, to the orchestrator |
| **Write** | 4 Draft | The orchestrator passes the root cause to the comms agent, which drafts a customer reply and a config patch |
| **Write** | 5 Approval gate | `post_public_reply` is destructive, so the orchestrator checkpoints and notifies an engineer in Slack |
| **Write** | 6 Execute | The engineer approves, and the orchestrator makes the final MCP write call with an idempotency key |

Reads do not need approval because they cannot change anything. The write waits for a human before it runs, and the write carries an idempotency key so a retry cannot post twice.

## Check yourself

| Question | Answer |
| --- | --- |
| The triage agent must hand a refund case to a billing agent owned by another team. Which protocol fits? | A2A, treating the billing agent as a peer |
| Which component enforces policy, token exchange and rate limits between agents and tool servers? | The MCP gateway |

:::key
Use MCP when the other side executes and A2A when the other side reasons. Put a gateway between agents and tools so tokens, policy and rate limits are enforced in one place.
:::

## What goes wrong

- Wrapping another team's reasoning agent as an MCP tool and losing its ability to ask for input or stream artifacts.
- Giving specialist agents direct tool credentials instead of routing them through a gateway.
- Treating an A2A task as synchronous when refunds and approvals take minutes or hours.
- Forgetting an idempotency key on a write, then retrying after a timeout and duplicating the action.
- Letting every specialist use every framework with no contract, so integration turns into custom glue.

## One-line summary

MCP connects an agent down to tools and A2A connects it across to peer agents; the reference architecture keeps global state and approvals in the orchestrator and forces all tool access through a gateway.

## Key terms

- **A2A (Agent to Agent)** — A protocol for opaque agents to delegate tasks to each other across teams, frameworks or vendors.
- **Agent card** — A metadata document at `/.well-known/agent.json` describing an agent's skills, streaming capability and authentication.
- **Artifact** — A structured result returned by an A2A task, such as a root-cause report.
- **Task lifecycle** — The A2A states submitted, working, input-required and completed.
- **MCP gateway** — A control point that applies policy, OAuth token exchange and rate limits to tool calls.
- **Mixed-framework architecture** — A system where specialist agents may use different frameworks because MCP and A2A are the only contracts between them.
- **Idempotency key** — A value attached to a write so a retry has no extra effect.
