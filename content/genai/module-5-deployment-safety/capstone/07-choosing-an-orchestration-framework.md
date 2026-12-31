---
title: "Choosing an Orchestration Framework"
description: "The frameworks differ most in their core abstraction and how they hold state. This lesson compares LangGraph, Microsoft Agent Framework, provider SDKs, CrewAI, Pydantic AI, Mastra, Temporal and n8n, and shows how to attach an MCP server."
---

The support-ops team has the pipeline and the MCP servers. Now it needs a place to hold the graph, the checkpoints and the approval interrupts. The question is not which framework has the longest feature list. It is which primary constraint comes first.

## Start from the primary constraint

| If the primary constraint is... | Start with |
| --- | --- |
| **Complex cyclic workflows with strict human approval** | LangGraph or Temporal |
| **An enterprise .NET or Python stack on Azure** | Microsoft Agent Framework 1.0 |
| **One model vendor and minimal boilerplate** | The OpenAI, Claude or Google SDK |
| **A full-stack TypeScript product** | Mastra |
| **Strict Python typing and validated outputs** | Pydantic AI |

```mermaid
flowchart TD
    Q{What is the primary constraint?}
    Q -->|Cyclic workflow and human approval| LG[LangGraph or Temporal]
    Q -->|Azure with .NET or Python| MS[Microsoft Agent Framework]
    Q -->|One model vendor| PS[Provider agent SDK]
    Q -->|TypeScript or strict Python typing| MT[Mastra or Pydantic AI]
```

## Graph-first and enterprise frameworks

| Framework | Core idea | Best for |
| --- | --- | --- |
| **LangGraph 1.x** | A `StateGraph` of nodes and edges, with explicit state-machine graphs, checkpointing with time travel and fine-grained human-in-the-loop interrupts | Complex, custom branching workflows |
| **Microsoft Agent Framework 1.0** | AutoGen's multi-agent conversation patterns combined with Semantic Kernel's dependency injection and middleware, in C# and Python | Enterprise teams on Azure |

LangGraph makes the graph itself the program. If the support-ops approval flow has cycles and retries, that control is visible in code and in checkpoints rather than hidden in a prompt.

## Model providers ship their own agent SDKs

| SDK | Building blocks | Choose it when |
| --- | --- | --- |
| **OpenAI Agents SDK** | Agents, handoffs and guardrails; minimal primitives with built-in tracing | You are standardised on OpenAI models and the Responses API |
| **Claude Agent SDK** | Harness, subagents and MCP; built on the Claude Code harness with file system and shell tools | The agent works with code, files or a shell |
| **Google Agent Development Kit** | Hierarchical agents, two-way streaming and native A2A and MCP support, in Python and Java | You are building agent hierarchies on Google Cloud |

These SDKs reduce boilerplate when you have already chosen the model provider. The trade-off is portability.

## Three frameworks start from different design philosophies

| Framework | Philosophy | Choose it when |
| --- | --- | --- |
| **CrewAI** | High-level role, goal and backstory abstractions in Crews, plus deterministic Flows | You need a working research or content prototype quickly |
| **Pydantic AI** | FastAPI-style dependency injection, strict generic types and validated structured output | Correct inputs and outputs matter most |
| **Mastra** | TypeScript-native framework with built-in workflows, memory and evals | Your product is already in TypeScript |

## Durable workflow engines can host the agent loop

| Engine | How it works | Best for |
| --- | --- | --- |
| **Temporal plus an agent SDK** | Each LLM call and MCP invocation runs as a Temporal Activity, giving retries, timers lasting days or weeks and crash-proof replay | Long-running, crash-proof workflows |
| **n8n** | A low-code visual workflow engine with native AI agent nodes and MCP client support | Internal operations automation |

After a crash, Temporal replays completed steps from history rather than re-running them. That is the same durable-execution idea as a checkpoint, implemented by the workflow engine instead of the graph.

## The comparison table

| Framework | Core abstraction | Languages | Protocols | Best fit |
| --- | --- | --- | --- | --- |
| **LangGraph** | State graph | Python, TypeScript | MCP, A2A | Complex branching and human-in-the-loop |
| **Microsoft Agent Framework** | Agents plus workflows | C#, Python | MCP, A2A | Enterprise, Azure |
| **OpenAI Agents SDK** | Handoffs | Python, TypeScript | MCP | Fast single-vendor builds |
| **Claude Agent SDK** | Harness plus subagents | Python, TypeScript | MCP | Code and file-heavy agents |
| **Google ADK** | Agent hierarchy | Python, Java | MCP, A2A | Multi-agent systems on Google Cloud |
| **CrewAI** | Roles plus flows | Python | MCP | Research and content pipelines |
| **Pydantic AI** | Typed agents | Python | MCP, A2A | Type-safe Python services |
| **Temporal** | Durable workflow | Go, Java, Python, TypeScript, .NET | Via activities | Long-running, crash-proof work |

No row wins everywhere. The differentiator is the core abstraction: a state graph, a typed agent, a role-playing crew or a durable workflow.

## Attaching one MCP server takes about ten lines

The deck shows the same three steps in two frameworks: point at the server URL, attach it to the agent, run.

**Pydantic AI**

```python
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPServerStreamableHTTP

support = MCPServerStreamableHTTP("https://mcp.internal/support")
agent = Agent("provider:model", toolsets=[support])
r = await agent.run("Triage 4812")
```

**OpenAI Agents SDK**

```python
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp

support = MCPServerStreamableHttp(params={"url": "https://mcp.internal/support"})
agent = Agent(name="triage", mcp_servers=[support])

async with support:
    r = await Runner.run(agent, "4812")
```

These are illustrative shapes from the deck; the URL is a placeholder. Under the hood the framework calls `tools/list`, wraps each MCP tool as its own tool object and routes the model's calls back as `tools/call`. You still own tool scope, approval gates and budgets.

:::note
A framework controls orchestration flow. It does not replace the threat model: the same untrusted tool descriptions, prompt-injection results and destructive-tool approvals still apply.
:::

## What goes wrong

- Choosing a framework from a feature grid instead of naming the primary constraint first.
- Adopting a provider SDK for portability it was never designed to give.
- Letting the framework own state in memory when the workflow must survive a four-hour approval.
- Assuming that attaching an MCP server automatically scopes its tools or adds an approval gate.
- Building a custom state machine when a durable workflow engine already provides retries and replay.

## One-line summary

Choose the orchestration framework from the primary constraint, because frameworks differ most in whether they model a graph, a typed agent, a role-playing crew or a durable workflow, and none of them makes an MCP server safe by itself.

## Key terms

- **LangGraph** — A graph-first framework built around a `StateGraph` of nodes and edges, checkpoints and human-in-the-loop interrupts.
- **Microsoft Agent Framework** — An enterprise SDK combining AutoGen multi-agent patterns with Semantic Kernel dependency injection and middleware.
- **Agent SDK** — A model provider's toolkit for building agents, often tuned to that provider's API.
- **Pydantic AI** — A Python framework with typed agents, dependency injection and validated structured output.
- **Temporal Activity** — A unit of work in a Temporal workflow, giving retries, timers and crash-proof replay.
- **MCP client support** — A framework's ability to connect to an MCP server and expose its tools to an agent.
