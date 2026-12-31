---
title: "Choosing a Serving Pattern: Six Questions and a Checklist"
description: "Use six ordered questions to choose between real-time, batch, and hybrid serving, compare costs honestly, and check a model endpoint before it goes live."
---

Every serving decision answers three broad questions: how do we expose the model, when must it answer, and what can go wrong for people?

The six questions below turn those into a practical choice.

## Six questions, asked in order

| Questions 1–3 decide the pattern | Questions 4–6 decide the safeguards |
| --- | --- |
| **1.** Is a person or system blocked until the prediction arrives? | **4.** What does a late or missing prediction cost, and who pays? |
| **2.** How old can the input data be before the prediction is wrong: minutes, hours, or days? | **5.** What does a wrong prediction cost, and can the person affected reverse it? |
| **3.** How many predictions are needed, and how spiky is the traffic? | **6.** What must be logged and explainable, and to whom: customer, auditor, or regulator? |

```mermaid
flowchart TB
    Q1{Is anyone blocked<br/>until the answer arrives?} -->|yes| RT[Real-time or hybrid]
    Q1 -->|no| Q2{How fresh must<br/>inputs be?}
    Q2 -->|minutes or live events| ST[Streaming or real-time]
    Q2 -->|hours or days| BT[Batch or precompute]
    RT --> S[Questions 4-6:<br/>safeguards, fallback, logs]
    ST --> S
    BT --> S
```

Questions 1–3 select the serving pattern. Questions 4–6 decide what safeguards and documentation the pattern needs.

## Cost in one honest comparison

| Real-time | Batch |
| --- | --- |
| `cost ≈ capacity sized for peak × hours running` | `cost ≈ the work actually done` |
| You pay for the busiest minute of the day, all day, whether or not requests arrive | Machines run only while the job runs, often on cheaper interruptible capacity |

Batch wins clearly when traffic is spiky or predictions can be reused. The gap shrinks when traffic is steady and real-time servers are kept busy. Engineering time to run each system counts too.

## The six questions applied to four use cases

| Use case | Pattern chosen | Deciding question and why |
| --- | --- | --- |
| **Credit-limit increase offers** | Batch, with explanations | **Q6:** each offer, or refusal, must be explainable to the customer and to regulators |
| **Moderation for a live chat** | Real-time, with human review and appeal | **Q1 and Q5:** messages are waiting, and a wrong block silences a person |
| **Hospital bed-demand forecast** | Batch forecast, refreshed daily | **Q4:** a missed or late forecast means patients without beds |
| **Ride-hailing dynamic pricing** | Real-time, with price caps | **Q5:** surge pricing during an emergency, or by neighbourhood, raises fairness concerns |

Notice that none of these choices is decided by model accuracy alone.

## Pre-launch checklist: contract and data

- Every input field has a stated purpose; sensitive attributes and their proxies were reviewed.
- The response includes the model version, a decision, and reason codes.
- Personal data is masked before logging, and a retention period is set.

## Pre-launch checklist: behaviour under failure

- The timeout default is explicit in the contract, and the fallback model was evaluated like the main one.
- People can contest a decision, and a human can override it.
- Generated text is grounded or caveated wherever it commits the organisation.

## Pre-launch checklist: evaluation and documentation

- Error rates were measured for each relevant customer group, not only overall.
- A model card records intended use, known limits, and uses it is not suitable for.
- Batch outputs have a list of known consumers, and new uses are reviewed.

## Pre-launch checklist: monitoring and accountability

- Both service signals and model signals are monitored.
- Every alert has a named owner who can pause, roll back, or route to humans.
- Rolling back to the previous model takes minutes and has been rehearsed.

## Three takeaways

1. **The contract outlives the model.** Design the request and response carefully, version them, and decide deliberately what data the model is allowed to see.
2. **Most predictions do not need to be real-time.** Batch and hybrid patterns are cheaper and simpler, but batch is not low-stakes: its outputs still decide things about people.
3. **Failure paths and alerts are decisions about people.** Make every default explicit in the contract, and give every alert an owner with the authority to act.

:::key
Before launch, ask which checklist item would be hardest for your team to tick today. That gap is usually where the real risk sits.
:::

## What goes wrong

- Choosing real-time because an API is the default, not because anyone is blocked.
- Comparing costs using average traffic instead of peak capacity.
- Treating model accuracy as the only input to the serving decision.
- Writing safeguards and documentation after launch, when defaults and consumers are already fixed.
- Having an alert channel with no owner who can stop the model.

## One-line summary

Ask the six questions in order, compare the honest cost of peak capacity against work done, and do not launch until contract, failure behaviour, documentation, and alert ownership are in place.

## Key terms

- **Serving pattern** — The way predictions are produced and delivered: batch, real-time, or a hybrid.
- **Peak capacity** — The infrastructure size needed for the busiest minute of traffic.
- **Pre-launch checklist** — The contract, failure, evaluation, and monitoring items checked before a model endpoint goes live.
- **Named owner** — A specific person accountable for responding to an alert or reviewing a new use.
