---
title: "Designing MCP Servers: Better Tools, Descriptions and Tests"
description: "A server is a product surface for the model. This lesson covers SDK choices, outcome-oriented tool design, descriptions written for the model, rewriting raw SQL into a bounded search tool, and three levels of testing."
---

A team wraps its support database with one tool: `query_db(sql)`. It works in the demo. In production, the model guesses table names, writes expensive queries and exposes a path to injection.

The fix is not a longer prompt. It is a better tool boundary.

## Choose the SDK for the system you wrap

| SDK | Languages | Strength |
| --- | --- | --- |
| **SDK v2** | TypeScript | Implements the latest stateless spec, Streamable HTTP and CIMD auth |
| **MCP FastMCP** | Python | Decorators generate schemas from Pydantic types; common for data, ML and internal tools |
| **Small footprint SDKs** | Go and Rust | Lightweight sidecars and servers that ship as a single binary |
| **Enterprise SDKs** | Java and C# | Fit existing JVM and .NET microservices without a rewrite |

The rule is simple: use the language of the system you are wrapping. Any SDK's server works with any compliant host.

## Principle 1: a few outcome-oriented tools work better than many thin ones

Tool descriptions sit in the model's context on every turn. The cost adds up before the user has typed anything.

| Problem | Why it matters |
| --- | --- |
| **Context token cost** | 15,000 or more input tokens can go to 50 tool schemas on every turn |
| **Selection gets worse** | Tool-choice accuracy drops noticeably past about 15 to 20 active tools, and some clients cap how many tools they load |
| **Design for outcomes** | One `get_ticket_full_context` tool can replace many one-to-one wrappers around separate CRUD endpoints |

Think in tasks, not tables. A model investigating a ticket needs the ticket, its recent events and the customer tier together. A single outcome tool returns that package; five CRUD wrappers make the model assemble it, with five chances to choose the wrong one.

## Principle 2: write descriptions for the model, not for developers

A description should say when to use a tool, when not to, and what format or side effect to expect.

```json
"ticket_id": {
  "type": "string",
  "pattern": "^TKT-[0-9]{4}$",
  "description": "Ticket ref, format TKT-XXXX. No raw integers. If the user gives only an email, call search_tickets first."
}
```

Three habits make descriptions useful:

- **When, and when not:** say when to use the tool, and name the tool to use instead.
- **Formats and side effects:** name exact formats such as ISO-8601 or TKT-XXXX, and say whether the tool is read-only or changes data.
- **High-signal results:** return short, paged summaries, not 50 KB of raw JSON.

## Rewrite a poor definition into a good one

**Before: poor**

```python
def query_db(sql: str) -> str:
    """Runs SQL on support DB."""
```

**After: good**

```python
from typing import Literal

def search_tickets(
    status: Literal["open", "pending"],
    customer_email: str,
    limit: int = 10,
) -> list[dict]:
    """Search support tickets by status or verified email. Read-only. Returns up to 10 summaries."""
```

| Change | Why it is safer and easier for the model |
| --- | --- |
| **No raw SQL** | Removes injection risk and stops the model guessing table names |
| **Typed inputs** | The enum and email field limit what the model can send; schema validation rejects the rest |
| **Bounded output** | Ten summaries instead of every raw row keeps context small and useful |

## Test servers at three levels

| Level | What it checks | How |
| --- | --- | --- |
| **1 Protocol conformance** | JSON-RPC shapes, stateless behaviour and correct use of `isError` | Automated CI suites |
| **2 Interactive debugging** | Calling `server/discover`, trying tool inputs and checking `_meta` fields by hand | MCP Inspector |
| **3 Model-based evals** | Whether the target model chooses the right tool and passes valid arguments on realistic prompts | Prompt suites scored by tool selection and schema validity |

```mermaid
flowchart BT
    P[1 Protocol conformance<br/>automated CI] --> I[2 Interactive debugging<br/>MCP Inspector]
    I --> M[3 Model-based evals<br/>realistic prompts]
```

You need all three. A server can pass protocol tests and still have a description that makes a model pick it for the wrong task.

## MCP Inspector shows the raw exchange

| Step | What you do |
| --- | --- |
| **Discover** | Run `server/discover` and see every tool with its schema |
| **Call** | Fill in arguments from the `inputSchema` form and send `tools/call` |
| **Inspect** | Read the raw JSON-RPC, the `_meta` fields and `isError` |

This is how you catch a good-looking demo that returns an unhelpful error message or hides state in a session the stateless spec does not allow.

## The MCP Registry replaces copy-pasted server configuration

| Step | What happens |
| --- | --- |
| **1 Host queries** | A developer tool or enterprise host searches the registry API for a server it needs |
| **2 Registry answers** | A federated, signed catalog returns the transport endpoint, CIMD auth metadata and publisher verification |
| **3 Host configures** | The host adds a verified entry automatically, with no hand-edited JSON |

The same catalog model works for public servers and for an organisation's internal servers. Verification in the registry is not the same as trusting the server at runtime: the production lessons still sandbox untrusted servers and pin tool definitions.

## Checklist before publishing a server

| Check | Why |
| --- | --- |
| **Tools are outcome-oriented** | Fewer tools mean less context cost and better selection |
| **Inputs and outputs are bounded** | A search returns a page, not the whole database |
| **Descriptions name when not to use a tool** | The model needs alternatives, not just permission |
| **Read-only tools say so honestly** | Annotations are hints, not substitutes for scoped credentials |
| **Errors use `isError` with a useful message** | The model can recover or ask the user |
| **Tests cover protocol, interactive and model behaviour** | A server is both code and prompt surface |

## What goes wrong

- Wrapping each database table as a separate thin tool and hoping the model composes them.
- Writing descriptions for developers, then wondering why the model selects the wrong tool.
- Returning full raw rows in a single response and blowing the context budget.
- Testing only the HTTP status and never the model's tool choice.
- Letting a registry entry or a publisher badge replace sandboxing and definition pinning.

## One-line summary

Design MCP servers as a small set of outcome tools with bounded inputs and outputs, descriptions written for the model, and tests at the protocol, interactive and model-behaviour levels.

## Key terms

- **MCP FastMCP** — The Python SDK that generates schemas from Pydantic types using decorators.
- **Outcome-oriented tool** — A tool that returns what the task needs in one call instead of exposing thin CRUD wrappers.
- **MCP Inspector** — A debugging tool for running `server/discover`, calling tools and reading raw JSON-RPC exchanges.
- **Model-based eval** — A test that checks whether a target model chooses the right tool and valid arguments on realistic prompts.
- **MCP Registry** — A federated, signed catalog that returns transport endpoints, auth metadata and publisher verification.
