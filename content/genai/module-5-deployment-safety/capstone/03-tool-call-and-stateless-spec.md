---
title: "A Tool Call End to End and the Stateless Spec"
description: "Follow one ticket lookup through the host, LLM, MCP client and server, then see how stdio, Streamable HTTP and the stateless spec change what scales."
---

The user types "Investigate ticket 4812." The model has not seen the ticket. By the end of the run, the ticket text and structured status are in the model's context, and the model has produced a root-cause summary.

Here is the full trip.

## Five participants in a fixed order

```mermaid
sequenceDiagram
    participant U as User
    participant H as Host
    participant L as LLM
    participant C as MCP client
    participant S as MCP server
    U->>H: Investigate ticket 4812
    H->>C: tools/list
    C->>S: JSON-RPC tools/list
    S-->>C: tool schemas
    C-->>H: tools
    H->>L: prompt plus tool schemas
    L-->>H: propose fetch_ticket
    H->>C: validated tools/call
    C->>S: tools/call fetch_ticket
    S-->>C: text and structured content
    C-->>H: result
    H->>L: append result
    L-->>H: root-cause summary
```

There are two zones in that sequence. The LLM and the MCP client sit inside the host. Only messages on the client-to-server link travel as MCP JSON-RPC. The LLM never talks to the server directly.

## Walkthrough 1: discover with tools/list

When the support-ops assistant starts and connects to `support-db`, the client asks what the server offers.

```json
// client to support-db
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

```json
// support-db to client
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      { "name": "fetch_ticket" },
      { "name": "draft_reply" }
    ]
  }
}
```

The server answers with schemas for `fetch_ticket` and `draft_reply`. The host adds those descriptions to the model's context. Every listed description costs tokens on every turn, which is why server designers keep tool lists small and focused.

## Walkthrough 2: validate and send tools/call

The user asks, "Investigate ticket #4812." The model emits a tool call naming `fetch_ticket`. The client checks the arguments against `inputSchema`, then sends the request.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "fetch_ticket",
    "arguments": { "ticket_id": "4812" }
  }
}
```

The model proposes. Deterministic code validates and sends.

## Walkthrough 3: return readable text and machine-checkable data

The server queries PostgreSQL and returns both forms of the answer.

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [
      { "type": "text", "text": "Pool exhausted at 09:14" }
    ],
    "structuredContent": {
      "ticket_id": "4812",
      "status": "open",
      "error_rate": 0.31
    },
    "isError": false
  }
}
```

| Part of the result | Who uses it |
| --- | --- |
| **`content` text** | The model reads it and explains the likely root cause |
| **`structuredContent`** | Code reads it for checks, UI or later steps |
| **`isError`** | Tells the host whether the tool failed |

The host appends the result to the conversation state. The model reads the text and produces its explanation.

## Two transports: stdio locally, Streamable HTTP remotely

| Transport | Where it runs | How it works | Best for |
| --- | --- | --- | --- |
| **stdio** | Local machine | The host starts the server as a child process and exchanges newline-delimited messages over stdin and stdout | Local developer tools with no network hop |
| **Streamable HTTP** | Remote network | One HTTP endpoint handles ordinary POST responses and can open an SSE stream for progress on long-running calls | Remote services behind a network boundary |

The transport changes the path, not the primitives. A tool, resource or prompt looks the same to the host.

## The stateless spec: context travels with each request

In the latest standard there is no handshake and no session ID. The protocol version and client capabilities travel in each request's `_meta`, and an optional `server/discover` call lists what the server offers in one call.

| What it buys | Why it matters |
| --- | --- |
| **No session bookkeeping** | The server keeps nothing in memory between requests |
| **Any replica can answer any request** | Load balancers can use plain round-robin |
| **Serverless platforms work out of the box** | AWS Lambda or Cloud Run can serve a call without sticky sessions |

### When state is needed, hand it back explicitly

State does not disappear from the design. It moves out of server memory and into explicit handles.

| Mechanism | What it does | In the support-ops example |
| --- | --- | --- |
| **Explicit handles** | The server returns an opaque token instead of keeping a session | `_meta.handle: "h_7f3a"` lets replica 2 continue paging through 400 matching tickets |
| **`input_required`** | The server returns this status with a continuation token; the client retries with the answer | Confirming a refund amount before the tool completes |
| **`subscriptions/listen`** | Clients listen for resource changes without a long-lived session | Watching ticket 4812 for new replies |

```mermaid
flowchart LR
    R1[Replica 1] -->|returns _meta.handle h_7f3a| C[Client]
    C -->|sends the same handle| R2[Replica 2 continues]
```

## Headers let a gateway route without parsing JSON

A stateless server scales behind an ordinary load balancer or gateway because the routing information can travel in headers.

```text
POST /mcp
Mcp-Method: tools/call
Mcp-Name: fetch_ticket

{ ... JSON-RPC body ... }
```

The gateway reads `Mcp-Method` and `Mcp-Name` to route, rate-limit or block a call without parsing the body.

```mermaid
flowchart LR
    C[MCP client] --> G[Gateway or load balancer<br/>reads Mcp-Method and Mcp-Name]
    G --> R1[Replica 1]
    G --> R2[Replica 2]
    G --> F[Serverless function]
```

Without sticky sessions, any container replica or serverless function can serve any `tools/call`.

## Check yourself

| Question | Answer |
| --- | --- |
| `fetch_ticket` is called with an ID that does not exist. What should the server return? | A result with `isError: true` and an explanation, so the model can recover |
| A remote server sits behind a load balancer with no sticky sessions. What lets the gateway block calls to `delete_customer` without parsing JSON? | The `Mcp-Name` header |

:::key
The model picks the tool and arguments; JSON Schema and host policy enforce the limits. In the latest spec the protocol holds no session state, so state lives in explicit handles or in the host.
:::

## What goes wrong

- Adding every tool in the catalog to `tools/list`, then paying for all descriptions on every turn.
- Letting the model's raw output become an MCP call without schema validation in the host.
- Building stateful servers that depend on a sticky session, then trying to scale them behind a plain load balancer.
- Mistaking SSE progress on a long call for a reason to keep session state on the server.
- Hiding business failures inside protocol errors so the model cannot see what went wrong.

## One-line summary

A tool call walks from the user through the host, LLM, client and server, and the latest stateless spec keeps the server replaceable by putting context in `_meta`, state in explicit handles and routing hints in headers.

## Key terms

- **tools/list** — The MCP method a client uses to discover a server's tools and schemas.
- **tools/call** — The MCP method that invokes a named tool with validated arguments.
- **stdio** — A local transport where the host runs the MCP server as a subprocess over stdin and stdout.
- **Streamable HTTP** — A remote transport using one HTTP endpoint, ordinary POST responses and optional SSE progress streams.
- **Stateless spec** — The latest MCP standard with no handshake or session ID; context travels in `_meta`.
- **Explicit handle** — An opaque token returned by a server so another replica can continue work without server-side session memory.
- **`input_required`** — A status a server returns when it needs more input; the client retries with a continuation token.
- **`subscriptions/listen`** — A way to watch resource changes without relying on a long-lived session.
