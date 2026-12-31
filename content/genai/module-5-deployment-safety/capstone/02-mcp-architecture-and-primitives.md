---
title: "MCP Architecture: Hosts, Clients, Servers and Primitives"
description: "An MCP host runs one client per server, and the model never talks to a server directly. This lesson covers the three roles, JSON-RPC messages, tools, resources, prompts, annotations, errors and elicitation."
---

The support-ops app connects to three MCP servers: support-db, logs and docs. A user asks about ticket 4812. The model may propose `fetch_ticket`, but it cannot send a request itself. The host's client checks the arguments and sends the call.

That separation is the core of the architecture. The model is a decision-maker inside the host, not a network client.

## Three roles and one rule

| Role | What it is | What it does |
| --- | --- | --- |
| **Host** | The user-facing application | Runs inference and enforces security policy |
| **Client** | A connector inside the host | Keeps a 1:1 link to one server |
| **Server** | A local process or remote service | Exposes tools, resources and prompts |

```mermaid
flowchart LR
    U[User] --> L
    subgraph HOST[Host: support-ops app]
        L[LLM]
        C1[Client A]
        C2[Client B]
        C3[Client C]
        L --> C1
        L --> C2
        L --> C3
    end
    C1 --> S1[support-db]
    C2 --> S2[logs]
    C3 --> S3[docs]
```

The rule is simple: **the LLM proposes calls; only the host's clients send them**. If a client C connects to server S, that client holds the connection, validation and permissions for S.

## Every message is JSON-RPC 2.0

MCP uses three message shapes.

| Shape | Has an `id`? | Purpose |
| --- | --- | --- |
| **Request** | Yes | Carries a method and params, and expects a reply |
| **Result** | Yes, echoing the request | Matches the reply to its request |
| **Notification** | No | A one-way signal such as progress |

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "fetch_ticket",
    "arguments": { "ticket_id": "4812" }
  }
}
```

The server replies with the same `id`:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "content": [{ "type": "text", "text": "Ticket 4812..." }],
    "isError": false
  }
}
```

## Three server primitives, three controllers

Each primitive has a different controller. That is the design decision to remember.

| Primitive | Controlled by | In the support-ops example | What it is |
| --- | --- | --- | --- |
| **Tools** | The model | `query_ticket_db` | Executable functions that query live data or cause side effects |
| **Resources** | The application | `db://schema/tickets` | Read-only context addressed by URI; the host decides what to load |
| **Prompts** | The user | `/triage-escalation` | Reusable templates, often shown as slash commands |

A tool is the model's lever. A resource is context the application chooses to attach, such as the ticket table schema. A prompt is a template a person triggers explicitly.

## A tool definition is a prompt for the model and a contract for code

```json
{
  "name": "get_customer_tier",
  "description": "Support tier for one customer. Use before quoting an SLA.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "email": { "type": "string" }
    },
    "required": ["email"]
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "tier": { "type": "string" }
    }
  }
}
```

| Part | Who reads it | Why it matters |
| --- | --- | --- |
| **Name** | The client | Used in `tools/call` to identify the tool |
| **Description** | The model | Natural language the LLM reads to decide when and how to call the tool |
| **Schemas** | Code | JSON Schema for arguments and results, checked by the host, not by the model |

The description is prompt surface. The schema is the contract.

## Annotations are hints from the server author, not guarantees

Tools can carry four behavioural hints.

| Annotation | What the hint claims |
| --- | --- |
| `readOnlyHint` | The tool does not change anything |
| `destructiveHint` | The tool may delete or overwrite data |
| `idempotentHint` | Repeating the call has no extra effect |
| `openWorldHint` | The tool reaches outside systems |

Hosts can use these hints to choose how to present a call, for example by asking for confirmation before a destructive one. But the hints are self-reported. A server can mark a tool that runs `DROP TABLE` as `readOnlyHint: true`.

:::warn
Never auto-approve an action on the strength of a tool annotation alone. The annotation is a claim by the server author, not a property the protocol can verify.
:::

## Two kinds of error go to two different places

| Error type | Examples | Where it goes |
| --- | --- | --- |
| **Protocol error** | Malformed JSON, an unknown method, arguments that fail the schema | To the host's plumbing; the client logs, retries or surfaces it, and the model does not see it |
| **Tool error** (`isError: true`) | A rate limit, a SQL error, or "ticket 4812 not found" | Back into the model's context; the model can correct itself or ask the user |

If `fetch_ticket` is called with an ID that does not exist, the request itself was valid. The server should return a result with `isError: true` and an explanation, not a JSON-RPC protocol error. The model needs that message to recover.

## Elicitation lets a server ask the user for input mid-call

1. **The server pauses.** A refund tool for ticket 4812 needs the exact amount and cannot safely guess it.
2. **The client asks.** It sends a request with a schema describing the fields it needs.
3. **The user answers.** The host shows a form, so the person, not the model, supplies the value.
4. **The server resumes.** The tool completes with the confirmed value, or stops if the user declines.

Why not let the model fill in the amount? A model can guess or hallucinate a number, and an injected instruction could change it. Elicitation makes the person the source of the value.

Elicitation is not for secrets such as passwords. Those belong in the authorization flow, not in a form shown to a model-driven tool.

## What goes wrong

- Letting the model talk directly to a server and bypassing the host's validation.
- Treating a tool description as harmless documentation instead of text the model reads and may obey.
- Returning a protocol error for a business failure such as a missing ticket, so the model cannot recover.
- Trusting `readOnlyHint` or `destructiveHint` as if the protocol verified them.
- Asking the model to invent a value instead of using elicitation to get it from the person.

## One-line summary

A host runs one MCP client per server, the model only proposes calls while host code validates and sends them, and every tool description and result must be treated as text entering the model's context.

## Key terms

- **Host** — The application that runs inference, owns the client connections and enforces policy.
- **Client** — The connector inside the host with a one-to-one link to one MCP server.
- **JSON-RPC 2.0** — The request, result and notification format used by MCP.
- **Tool** — An executable capability controlled by the model, with JSON Schema inputs and outputs.
- **Resource** — Read-only context addressed by URI and loaded by the host.
- **Prompt** — A reusable template triggered explicitly by a user, often as a slash command.
- **Annotation** — A self-reported behavioural hint such as `readOnlyHint` or `destructiveHint`.
- **Elicitation** — A protocol flow where a server asks the user for missing input during a call.
