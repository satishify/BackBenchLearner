---
title: "Responsible AI: The Contract as a Guardrail"
description: "The Dutch childcare benefits scandal shows how an input field, an unexplained score, and missing logs can cause harm. See what the API contract can prevent."
---

In the Dutch childcare benefits scandal, a risk model helped flag benefit claims for investigation. One input was nationality. The score came with no reason. Reviewers could not question it.

Tens of thousands of mostly low-income families were wrongly accused of fraud. The Dutch government resigned in January 2021.

The case is usually told as a policy failure. It is also an API design failure.

## What went in, what came out, what happened

The Dutch tax authority began using a risk model to flag childcare benefit claims in 2013. According to Amnesty International's October 2021 report *Xenophobic machines*:

- **What went in:** not holding Dutch nationality raised a claim's risk score.
- **What came out:** officials reviewing flagged claims were not told why a claim scored high.
- **What happened:** tens of thousands of mostly low-income families were wrongly accused of fraud, and the government resigned in January 2021.

Each failure maps to a choice in our API contract.

| Failure in the case | Choice in our API |
| --- | --- |
| Nationality was an input that raised the risk score | **Minimise what the request collects.** Every field needs a stated reason; sensitive fields and proxies get a review |
| Reviewers saw a high score with no reason | **Explain the response.** Return reason codes such as "new device" so a reviewer can check the score |
| Harm built up for years before anyone was held accountable | **Log so decisions can be traced.** Record the model version and request ID on every decision, with personal data masked |

## Minimise what the request collects

Every input field should answer: why does the model need this, and what happens if we leave it out?

Some fields are obviously sensitive: nationality, ethnicity, religion, health, gender. Others are **proxies** that carry the same signal indirectly:

- Postcode
- First name
- Language
- Shopping patterns

A proxy can reproduce a sensitive pattern even when the sensitive field is absent.

:::tip
For every field in the request schema, write down its purpose. If the purpose is weak or the field is a sensitive proxy, remove it or send it for review.
:::

## Simply deleting a sensitive field is not enough

Removing nationality from the input does not remove its effect. The model can learn the signal from postcode, first name, language, or shopping patterns. The bias can survive the deletion.

But there is a tension. To check whether one group is declined more often than another, you must know who belongs to which group. Without the attribute, you cannot audit.

Good practice separates the two uses:

```mermaid
flowchart LR
    S[Sensitive attribute] -->|not used as model input| M[Model]
    S -->|stored separately<br/>under access control| A[Fairness audit]
    M -->|predictions joined with<br/>attribute only for audit| A
```

Keep sensitive attributes out of the model's input, store them separately under access control, and join them only when running fairness audits.

## Explain the response

A score alone is hard to challenge. A score with reason codes is checkable.

For example, instead of returning only `0.82`, return the decision and the factors that drove it:

```json
{
  "score": 0.82,
  "decision": "review",
  "reason_codes": ["new_device", "unusual_location"],
  "model_version": "1.4.0"
}
```

Reason codes do not make the model fully explainable. They give a reviewer something concrete to verify, and they let a customer challenge a specific claim rather than an opaque number.

## Log so decisions can be traced

Log enough to reconstruct a decision months later, without storing more personal data than necessary:

- Request ID
- Model version
- Decision and reason codes
- Whether a fallback was used
- Masked or tokenised identifiers where possible

Personal data should be masked before logging, and a retention period should be set.

:::warn
Logs that contain raw account numbers, names, or free-text notes create a second privacy problem. Design masking and retention at the same time as logging.
:::

## Should age be a fraud model input?

Suppose the fraud schema has age as a required field. Three answers sound plausible:

- **Yes**, if it makes the model more accurate.
- **No, never**, because age is a protected characteristic.
- **Only with evidence**, after measuring the accuracy gain and the effect on each age group, and getting legal sign-off.

The third answer is the defensible one. It treats the field as a decision that needs evidence, not a default.

## Questions to ask before freezing the schema

1. Does every field have a stated purpose?
2. Which fields are sensitive, or act as proxies for sensitive attributes?
3. What reason codes will a reviewer or customer see?
4. What is logged, how is personal data masked, and how long is it kept?
5. Who owns the decision to add or keep a sensitive field?

## What goes wrong

- Collecting fields "because they might help accuracy" with no stated purpose.
- Assuming a model is fair because a sensitive column was deleted.
- Returning an unexplained score to a reviewer or customer.
- Keeping sensitive attributes in the model input because they are needed for audits.
- Logging raw personal data to make debugging easier.

## One-line summary

The request schema, response explanation, and audit log are guardrails: minimise what goes in, explain what comes out, and keep enough records to trace a decision later.

## Key terms

- **Proxy variable** — A field that indirectly carries a sensitive attribute, such as postcode or first name.
- **Reason code** — A short label explaining a factor behind a decision.
- **Minimisation** — Collecting only the data needed for a stated purpose.
- **Fairness audit** — A check comparing outcomes or error rates across groups.
- **Masking** — Replacing sensitive values with tokens or redacted values before storage or logging.
- **Retention period** — How long data is kept before deletion.
