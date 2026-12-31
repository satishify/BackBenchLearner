---
title: "Why Standardise? From Tool Calls to MCP"
description: "LLM applications grew from single replies into tool-using loops. This lesson explains why custom connectors grow as N times M, what the Model Context Protocol standardises, and what it deliberately leaves out."
---

The support-ops assistant receives a normal request: investigate ticket 4812. To answer, it needs the ticket from the support database, related entries from the logs service and relevant pages from the docs site. Each service already has an API.

The question is not whether the assistant can reach those systems. It is how it reaches them without every host application building a private connector to every tool.

## The running example

| Piece | In the support-ops assistant |
| --- | --- |
| **User** | A support engineer asking about ticket 4812 |
| **Host** | The support-ops application the engineer uses |
| **Tools** | Ticket database, logs, product docs, and later a write tool to post a reply |
| **Model's job** | Decide what to read, draft a diagnosis and propose an action |
| **Human's job** | Approve any write that reaches a customer |

We return to this system throughout the chapter. The chapter has three parts: the connector, the conductor and the system.

## From chat to function calling to agents

| Stage | What the model does | What the surrounding code does |
| --- | --- | --- |
| **Chat** | Returns text | Sends a prompt and displays the reply |
| **Function calling** | Emits structured JSON naming a function and its arguments | Runs the function and returns the result to the model |
| **Agents** | Repeats the call-and-observe cycle over many steps, choosing tools each turn | Owns the loop, memory, limits and side effects |

Function calling made tools possible. It did not make them portable. Each host application still writes its own integration logic for each tool. The Model Context Protocol was introduced to remove that repeated work through a shared interface.

## The connector problem: N times M

Without a standard, every host builds a connector to every tool. The cost multiplies.

| Setup | Without a standard | With MCP |
| --- | --- | --- |
| **5 hosts, 20 tools** | 5 x 20 = **100** connectors | 5 + 20 = **25** implementations |
| **Each host** | Builds every tool connector | Implements one MCP client |
| **Each tool** | Ships one integration per host | Ships one MCP server |

```mermaid
flowchart LR
    H1[Host A] --> M1[MCP client]
    H2[Host B] --> M2[MCP client]
    M1 --> S[MCP server for Tool 1]
    M2 --> S
    S --> T[Tool 1]
```

The same reversal applies to records, prompts and live data: a tool implements its server once, and every compliant host can use it.

## The USB-C analogy holds for the wire, not the meaning

MCP is often described as USB-C for AI. That is a useful shorthand, but only for part of the story.

| Where it holds | Where it breaks |
| --- | --- |
| **One contract, any compliant pair** | **Tools speak to the model in words** |
| A compliant server plugs into a compliant host without a custom adapter | A tool carries natural-language descriptions that the model reads and acts on, so a description can steer the model's reasoning |

A USB-C device is deterministic hardware. An MCP tool is not. Plugging in an MCP server also plugs new text into the model's context. That text is a security surface, which we return to in the security lesson.

## MCP is a protocol, not a framework

| MCP is | MCP is not |
| --- | --- |
| An open application-layer protocol built on JSON-RPC 2.0 | An orchestration framework: it has no planning loop, state graph or approval flow |
| A standard way for hosts to discover and use tools, data and prompts | A replacement for REST or GraphQL back ends |
| A thin layer that usually wraps APIs you already have | A guarantee that any given tool is safe to call |

That distinction matters. MCP answers "how does a host reach this tool?" It does not answer "which tool should run next?", "where does the workflow state live?" or "who approves the destructive action?". Those belong to the orchestration layer.

## Who governs MCP

| When | What changed |
| --- | --- |
| **November 2024** | Anthropic introduces MCP as an open specification with open-source SDKs |
| **December 2025** | Governance moves to the Agentic AI Foundation under the Linux Foundation, for vendor neutrality |
| **2026** | The stateless spec, version 2026-07-28, ships, and A2A joins MCP at the same foundation |

Hosts with native MCP support now include Claude, ChatGPT, VS Code, Cursor, JetBrains IDEs and enterprise agent platforms.

## The three questions we keep asking

| Question | Why it matters |
| --- | --- |
| **Where does the model's decision end and code begin?** | The model can propose an action, but validation, permissions and approval belong to code |
| **Who holds state?** | A protocol with no session and a workflow that must pause for an approval need different homes for state |
| **What is the blast radius of a malicious tool?** | A poisoned result or a rewritten description can reach tools, context or the whole machine |

Each part of the chapter answers these questions for a different layer: the wire, the workflow and the full system.

:::key
MCP standardises the wire between a host and a tool. It does not decide when a tool should run, hold durable workflow state or certify that a server is safe.
:::

## What goes wrong

- Building a separate connector for every host and tool pair, then paying to maintain each one.
- Treating MCP as an agent framework and expecting it to plan or approve actions.
- Assuming that a tool connected through MCP is trustworthy because the protocol is standard.
- Confusing a shared transport with shared meaning when a model reads natural-language tool descriptions.

## One-line summary

MCP replaces N times M private connectors with one shared wire contract, but it is only a connector: planning, state and safety still belong to the host and orchestration layer.

## Key terms

- **MCP (Model Context Protocol)** — An open application-layer protocol built on JSON-RPC 2.0 for connecting hosts to tools, data and prompts.
- **Host** — The user-facing application that runs inference and enforces security policy.
- **Function calling** — A model emitting structured JSON that names a function and its arguments, which the host then runs.
- **Agent** — A model repeating a call-and-observe cycle over several steps, choosing tools at each turn.
- **JSON-RPC 2.0** — The message format MCP uses for requests, results and notifications.
- **Agentic AI Foundation** — The Linux Foundation body that took over MCP governance in December 2025.
