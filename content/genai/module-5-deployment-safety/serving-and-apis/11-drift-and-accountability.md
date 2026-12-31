---
title: "Responsible AI: Drift, Alerts, and Accountability"
description: "Zillow Offers shows what happens when models act at scale in a market that moves faster than the feedback loop. Learn the four things every alert needs."
---

Zillow used its home-price models to make cash offers and buy houses directly, planning to resell them. In November 2021 it shut the business down.

The models were not failing to return answers. They were making large, automatic decisions in a market that moved faster than the feedback loop could correct.

## Case: Zillow Offers (2021)

| What happened | Detail |
| --- | --- |
| **Write-down** | More than $500 million in losses on homes bought |
| **Jobs cut** | About 25% of staff, roughly 2,000 people |
| **CEO Rich Barton** | "The unpredictability in forecasting home prices far exceeds what we anticipated." |
| **Shutdown** | The business closed in November 2021 |

Source: GeekWire, November 2, 2021.

The engineering lesson: a home's sale price is only known months later. The model drove large automatic purchases while the signal needed to correct it arrived too slowly.

```mermaid
flowchart LR
    M[Price model] -->|automatic buy offer| B[Buy house]
    B --> S[Sell house months later]
    S -->|true outcome arrives late| F[Feedback and retraining]
    F --> M
```

Ask what early signals, and whose authority to pause buying, would have been needed before the losses accumulated.

## An alert without an owner is just a chart

Every alert needs four things.

| Element | What it means | Example |
| --- | --- | --- |
| **1. A threshold** | What counts as "wrong" | Decline rate for any customer group is up 20% |
| **2. An owner** | A named person who is paged, not a shared inbox | The fraud model owner on rotation |
| **3. Authority** | The owner may pause the model, roll back, or route to humans without asking | Can switch traffic to the fallback or review queue |
| **4. A record** | What was decided, by whom, and why, for later review | Incident log linked to the alert |

Step 3 is the one most often missing. In the Dutch childcare benefits case, reviewers saw a score with no reason, and nobody owned the question "is this treating groups differently?"

:::key
Monitoring does not create accountability by itself. Accountability needs a threshold, a named person, real authority to act, and a record.
:::

## Who can switch the model off?

A useful test for any team:

- Is there a named owner who is alerted and has authority to act?
- Would on-call see the problem but be unable to act alone?
- Is it unclear who would notice or decide?
- Does nobody monitor predictions per group?

Only the first answer is ready for a system that makes decisions about people.

## Early signals for slow feedback loops

When true outcomes arrive late, watch leading signals:

- Shifts in inputs, such as a sudden change in a key feature distribution.
- Falling output rates or unusual decision mixes.
- Rising complaint or manual-override volumes.
- Differences between groups, reviewed weekly.
- Business outcomes that move against expectations.

None of these proves the model is wrong. They are reasons to look before the delayed truth arrives.

## What goes wrong

- Monitoring only technical health when the feedback loop is measured in months.
- Routing alerts to a shared inbox with no named owner.
- Giving an owner a dashboard but no authority to pause or roll back.
- Keeping no record of who paused a model and why.
- Waiting for delayed labels before investigating obvious distribution shifts.

## One-line summary

Slow feedback loops need early signals, and every alert needs a threshold, a named owner, authority to act, and a recorded decision.

## Key terms

- **Feedback loop** — The path from a prediction to the true outcome and back into retraining.
- **Threshold** — A metric level that triggers an alert or action.
- **Alert owner** — A named person responsible for responding to an alert.
- **Authority to pause** — Permission to stop, roll back, or reroute a model without waiting for approval.
- **Leading signal** — An early indicator, such as drift or override rate, that appears before true outcomes arrive.
