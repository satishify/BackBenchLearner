---
title: "Responsible AI: Designing the Failure Path"
description: "A fallback model runs at exactly the moments nobody is watching. See what Air Canada's chatbot case teaches about defaults, grounding, and making failure behaviour explicit."
---

A real-time model's output is treated as the organisation's statement. When it is wrong under pressure, "the model said it" is not a defence.

## Case: Moffatt v. Air Canada

In November 2022, a passenger whose grandmother had died asked Air Canada's website chatbot about bereavement fares. The chatbot told him to buy a full-price ticket and claim the discount within 90 days.

The policy page the chatbot itself linked to said the discount could not be claimed after travel. The passenger relied on the chatbot, and the airline later refused the claim.

| What happened | What the tribunal decided |
| --- | --- |
| Air Canada argued the chatbot was "a separate legal entity that is responsible for its own actions" | The tribunal called this "a remarkable submission" and held the airline responsible for what its chatbot said |
| The chatbot gave fluent, confident advice that contradicted the linked policy | The answer was the organisation's statement, not an independent act |
| The case was decided in February 2024 (2024 BCCRT 149) | Accountability followed the organisation that put the chatbot in front of the customer |

Chapter 5.1 examined the liability lesson in detail. Here is the serving lesson: the API that serves real-time output is where we add grounding in official policy, caveats, and a hand-off to a human.

## A fallback model is the least-tested model we own

The fallback serves real customers at exactly the moments when nobody is watching closely: traffic peaks and incidents. Ask three questions of it:

| Question | What evidence looks like |
| --- | --- |
| **Accurate?** | It was evaluated on the same test data as the main model, and its error rate is acceptable |
| **Fair?** | It does not decline some groups of customers more often than the main model does |
| **Traceable?** | It is versioned and logged, so afterwards we can tell which customers it scored |

A fallback that was never evaluated is an untested policy running in production.

## Every timeout default has someone who pays

When the model times out, the system still has to decide something.

| Default on timeout | Who pays, and how |
| --- | --- |
| **Approve** | The bank absorbs any fraud that slips through unscored |
| **Decline** | The customer is refused at the till, possibly abroad with no other card |
| **Send to review** | The bank must staff an analyst queue; the customer waits for a decision |

There is no neutral option. Make the choice explicit and deliberate.

## Put the default in the response contract

Do not hide the timeout policy in an error handler. Return it in the contract so it can be counted, monitored, and audited:

```json
{
  "decision": "review",
  "reason": "timeout_fallback",
  "model_version": "1.4.0"
}
```

Now dashboards can show how often the fallback answered, and an auditor can see why a particular payment went to review.

```mermaid
flowchart LR
    T[Model times out] --> B{Fallback model<br/>available?}
    B -->|yes| F[Score with fallback<br/>log fallback reason]
    B -->|no| D[Default rule from contract]
    F --> R[Response with decision,<br/>reason, model version]
    D --> R
    R --> M[Counted and monitored]
```

## Worked example: fraud failure path

Three questions to answer before launch:

| Question | Good answer |
| --- | --- |
| **What does the customer see when the model times out?** | "Pending: confirming with your bank" and a push notification, rather than a hard decline at the till |
| **Who can override the decision, and how fast?** | An analyst from the review queue within minutes; the customer can also confirm the payment in the banking app |
| **What is logged for a complaint months later?** | Request ID, model version, whether the fallback was used, the decision, and its reason codes, with personal data masked |

The same three questions apply to a customer-service chatbot or a real-time loan pre-approval.

## Grounding and hand-off

For a generative endpoint, the failure path is not only a timeout. The answer itself can be wrong.

- Ground policy answers in the official policy, not only in model confidence.
- Add caveats where the answer commits the organisation.
- Offer a hand-off to a human when the request is unusual or high stakes.
- Keep the official source visible to the user, and make the answer point to it.

A confident answer that contradicts the linked policy is worse than a clear "I cannot confirm that; here is the policy and a human contact."

:::key
Design the failure path as carefully as the happy path. The fallback and the timeout default are product decisions that affect real people.
:::

## What goes wrong

- Treating the fallback model as "good enough for emergencies" without evaluation.
- Leaving timeout behaviour to a bare `except` block that returns a 500.
- Approving or declining silently with no reason code in the response.
- Choosing a default without asking who bears its cost.
- Letting a real-time assistant answer policy questions without grounding or escalation.

## One-line summary

A real-time API's output belongs to the organisation, so its fallback model, timeout default, and human hand-off must be explicit, evaluated, and logged.

## Key terms

- **Fallback model** — A smaller, faster model used when the main model misses its deadline or fails.
- **Timeout default** — The fixed decision taken when no model answer arrives in time.
- **Reason code** — A short label explaining why a decision was made, such as `timeout_fallback`.
- **Grounding** — Tying an answer to an authoritative source such as an official policy.
- **Human hand-off** — Passing a case to a person instead of letting the system decide alone.
- **Circuit breaker** — A guard that routes traffic to a fallback after repeated failures.
