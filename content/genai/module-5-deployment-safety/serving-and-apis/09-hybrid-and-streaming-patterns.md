---
title: "Hybrid and Streaming Patterns"
description: "Real-time and batch are a spectrum. Learn precompute-and-look-up, two-stage serving, event streaming, LLM caching risks, and safe rollouts before a new model reaches users."
---

Real-time versus batch is not a switch. Mature systems precompute whatever they can and compute live only the part that must be fresh.

## The serving spectrum

```mermaid
flowchart LR
    A[Pure batch<br/>score everyone on a schedule<br/>churn list] --> B[Precompute and look up<br/>score in batch, serve stored result<br/>homepage picks]
    B --> C[Two-stage<br/>narrow in batch, final choice live<br/>product feed]
    C --> D[Streaming<br/>score each event as it arrives<br/>sensor alerts]
    D --> E[Pure real-time<br/>compute inside the request<br/>fraud check]
```

Left is cheaper but older. Right is fresher but more expensive. The right design is usually somewhere in the middle.

## Pattern: precompute and look up

```mermaid
flowchart LR
    B[Nightly batch job<br/>full, expensive model] --> K[Key-value store<br/>Redis or DynamoDB<br/>one result per user ID]
    K --> A[FastAPI endpoint<br/>lookup in a few milliseconds]
```

We get real-time response speed at batch cost. The trade-off is freshness: scores are up to a day old.

Design for the customer who signed up this morning and has no stored score. What should the API return?

- A default value
- A live score from a lighter model
- "No score yet"

Pick one deliberately, rather than crashing with a missing-key error.

## Pattern: two-stage

Expensive narrowing happens offline; the final decision happens live.

| Recommendation feed | Fraud check |
| --- | --- |
| **Offline:** a batch job narrows millions of products to a few hundred candidates per customer | **Live:** a small, fast model decides at the till within the latency budget |
| **Live:** when the app opens, a model re-orders those candidates using what the customer is doing right now | **Afterwards:** a deeper model reviews the same payments for analysts and audit, and can catch cases the fast model wrongly declined |

Two-stage keeps the live path fast without throwing away the expensive model.

## Pattern: event streaming

With event streaming (Kafka, Kinesis, Redpanda), events such as "payment made" are written to a log. The model reads them, scores each one, and writes predictions to another log.

| | HTTP request/response | Event stream |
| --- | --- | --- |
| **Who waits?** | The caller, on every request | Nobody; the model keeps up with the log |
| **Traffic spikes** | Cause timeouts and retries | Are absorbed by the log, processed a little later |
| **Replay** | Impossible once the call is over | Re-read past events, for example to test a new model |
| **Audit trail** | Only what we remembered to log | Every input and output, in order |

Choose an event stream when no one is waiting for an immediate answer, when spikes need smoothing, or when replay is valuable.

## Hybrids for large language models

Two patterns save money and latency with LLMs:

- **Semantic cache:** store past questions and answers. If a new question means nearly the same as a stored one, return the stored answer instead of calling the LLM again.
- **Edge plus cloud:** a small model on the phone answers instantly and works offline; a larger cloud model checks or improves the answer later.

:::warn
A cached answer written for one user, with their account details, could be served to a different user who asked a similar question.
:::

Decide up front what must never be cached, such as personal data and account-specific answers. Keep caches separate per customer where answers depend on who is asking.

## Safe rollouts: let real traffic test the new model

| Step | Impact | What happens |
| --- | --- | --- |
| **1. Shadow** | No user impact | A copy of each request goes to the new model and its answer is logged, but the user receives the old model's answer |
| **2. Canary** | Small impact | The new model answers a small share of real users, say 5%, and the share widens gradually if errors and complaints stay low |
| **3. A/B test** | Measured impact | Users are split into groups to measure business outcomes, such as fraud caught or conversion |

Shadow mode is also the cheapest fairness check. Compare decline rates per customer group, old model versus new, before anyone is affected.

## Worked example: food delivery

| Decision | Pattern | Why |
| --- | --- | --- |
| **Delivery time at checkout** | Hybrid: precompute plus live | Live traffic and kitchen busyness matter now; each restaurant's typical preparation time is precomputed nightly and looked up in milliseconds |
| **Weekly "restaurants you'll like" email** | Pure batch | Score every active customer once a week and hand the list to the email system. Nobody is waiting, and a day's delay changes nothing |
| **If the live estimate times out** | Precomputed fallback | Show the precomputed estimate, rounded up. Early food disappoints nobody; late food does |

The timeout fallback is part of the product decision, not only a serving detail.

## What goes wrong

- Building a live model for a decision that can be precomputed overnight.
- Forgetting the new-customer case when serving stored scores.
- Caching an LLM answer that contains one customer's account details.
- Releasing a new model straight to all users with no shadow or canary step.
- Comparing old and new models only on overall metrics, not per customer group.

## One-line summary

Use the spectrum: precompute what can be stored, compute live only what must be fresh, and roll out changes gradually with evidence.

## Key terms

- **Precompute and look up** — Score records in batch and serve the stored result from a fast key-value store.
- **Two-stage serving** — Narrow candidates offline or with a fast model, then make the final decision live.
- **Event streaming** — Processing a continuous log of events instead of waiting on HTTP calls.
- **Semantic cache** — Reusing an earlier answer when a new request means nearly the same question.
- **Shadow deployment** — Sending live copies of requests to a new model while users still receive the old model's answer.
- **Canary release** — Giving a new model a small share of real traffic before widening.
- **A/B test** — Splitting users into groups to compare outcomes between two versions.
