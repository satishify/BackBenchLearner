---
title: "The Five Questions and the Amazon Recruiting Case"
description: "Apply the five leader questions to Amazon's scrapped recruiting tool and see how bias hides inside ordinary data."
---

In October 2018, Reuters reported that Amazon had scrapped an experimental résumé-scoring tool. The tool downgraded résumés that contained the word "women's" and résumés from graduates of two all-women's colleges. It had learned from a decade of mostly male applicants' résumés.

Amazon said recruiters never relied on the tool alone. The more important question for a leader is how the problem was found and what would have happened without internal testing.

## The case in one table

| Fact | Why it matters |
| --- | --- |
| Amazon built an experimental tool to score résumés | The system was making a consequential decision about people |
| It downgraded résumés containing "women's" and graduates of all-women's colleges | The error fell on a specific group |
| It learned from a decade of mostly male applicants' résumés | The training data carried history, not a neutral rule |
| Amazon found it in internal testing | Someone tested before deployment |
| Amazon scrapped it and said recruiters never relied on it alone | The response was to stop use, not to defend the model |

:::note An important distinction
The tool did not have a rule that said "reject women." It learned patterns from historical data and applied them to new résumés. That is how bias usually enters an AI system in practice: through data and proxies, not through an explicit line of code.
:::

## Applying the five questions

The five leader questions from the previous lesson give structure to the case.

### 1. Does it work as intended?

The intended purpose was to rank candidates for recruiting. The evidence showed that it downgraded women's résumés, so it did not work as intended for half the candidate pool.

### 2. Who could it harm?

Women applicants, and any candidate whose background resembled the patterns the model had learned to penalise. The assessment must identify these groups before deployment and check error rates for each one.

### 3. Whose data does it use?

A decade of mostly male applicants' résumés. The data was historical and imbalanced. A model trained on the past will reproduce the past unless someone corrects for that.

### 4. Can a non-engineer understand why it acted?

The tool could not give a plain-language reason. It ranked candidates from patterns learned in history, not from rules a recruiter had written. A recruiter could not explain to a rejected candidate why their résumé scored lower.

### 5. Who is accountable when it is wrong?

Amazon was accountable. It found the problem in internal testing and scrapped the tool. That is a better outcome than discovering it after an applicant filed a complaint, but it still left a question: who approved the tool to be built and tested on real résumé patterns?

:::key
The warning signs surfaced in internal testing. Organisations that never test do not avoid the bias; they simply discover it after harm.
:::

## How bias enters a real system

Bias rarely appears because someone intends it. It appears when the data reflects an unequal past and the system treats that past as the correct answer.

```mermaid
flowchart LR
    D[Historical data<br/>mostly male applicants] --> T[Train model]
    T --> P[Learn patterns<br/>from history]
    P --> S[Score new résumés]
    S --> H[Harm to women applicants]
    H --> M[Monitoring or testing catches it]
    M --> F[Stop use and investigate]
```

There are usual warning signs to check:

- **Historical labels:** the outcome you train on came from biased human decisions.
- **Proxy features:** a field like a college, a name, or a postcode stands in for a protected trait.
- **Imbalanced groups:** one group appears far more often in the training data than another.
- **No per-group evaluation:** the team reports only one overall accuracy number.
- **No explanation path:** nobody can say why an individual case was scored the way it was.

## What a leader should ask for

When a team proposes a hiring, lending, pricing, or screening model, ask for:

| Ask | Evidence expected |
| --- | --- |
| What is the purpose? | A written statement of the decision and the boundaries |
| Who could be affected? | A list of affected groups and an impact assessment |
| How is training data sourced? | Data provenance, time range, and group distribution |
| How are errors measured? | Accuracy and error rates broken down by group |
| How can a person challenge a decision? | An appeal or review route that a non-engineer can use |
| Who owns the system? | A named business owner and a review schedule |

:::tip
You do not need to read the model code to notice that a fairness claim has no numbers behind it. Ask for the per-group results and the test that produced them.
:::

## Questions for your next review

1. Which of your AI uses make decisions about people, such as hiring, lending, or pricing?
2. Could your team show error rates for each affected group today?
3. If a candidate challenged a decision, could someone explain the main inputs and the limits in plain language?
4. Who is allowed to stop the system, and would they know they have that authority?

## What goes wrong

- Training on historical outcomes without asking what those outcomes represent.
- Reporting one overall accuracy number and never breaking it down by group.
- Treating a college name, postcode, or career gap as a neutral feature.
- Waiting for a complaint before testing for disparate impact.
- Building a feedback loop where the system's own decisions become the next training set.

## One-line summary

Bias enters through historical data and proxies, so the five leader questions must be answered with per-group evidence before a system makes decisions about people.

## Key terms

- **Bias** — A systematic error that disadvantages a group or reproduces historical inequality.
- **Proxy feature** — An input that indirectly carries a protected trait, such as a name, college, or location.
- **Disparate impact** — A measured difference in outcomes for one group compared with another.
- **Training data** — The examples used to teach a model patterns.
- **Per-group evaluation** — Measuring error or outcome rates separately for each affected group.
