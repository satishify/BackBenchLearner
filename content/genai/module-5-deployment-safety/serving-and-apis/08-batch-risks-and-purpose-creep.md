---
title: "Batch Risks: Bias and Purpose Creep"
description: "Nobody waits on a batch score, but its outputs still decide things about people. See how a population-health algorithm encoded unequal spending, and how to guard against purpose creep."
---

Batch inference is cheaper and simpler than real-time serving. It is not low-stakes.

A batch score can select who gets a loan, who gets extra care, or who gets a benefit review. The absence of a waiting caller does not make the decision less consequential.

## Case: the population-health algorithm

A widely used US population-health algorithm scored patients in bulk to choose who would be offered extra care.

| What it did | What went wrong |
| --- | --- |
| Scored patients in bulk to select who would be offered extra care | It was trained to predict future healthcare cost, using cost as a stand-in for health need |
| Less money had historically been spent on Black patients with the same needs | The model judged them healthier than they were |
| Changing what the model predicted removed the bias | A need-based target produced different results than a cost-based target |

The reported effect of the bias was stark: **more than half reduction in the number of Black patients identified for extra care**, compared with what a need-based target would have identified.

Source: Obermeyer et al., *Science*, October 2019.

## Why the label is a design decision

The algorithm was not trained to be racist. It was trained to predict cost. Cost looked like a reasonable proxy for need, but historical spending was unequal.

```mermaid
flowchart LR
    L[Label: future healthcare cost] --> M[Model]
    H[Unequal historical spending] --> L
    M --> P[Patients judged less sick<br/>at the same level of need]
    P --> O[Missed from extra care]
```

This is a common trap in batch models:

- The label is easy to measure.
- The label is related to the outcome we care about.
- The label carries an old inequality with it.

Two questions to ask before training a batch score:

1. Are we predicting the outcome we care about, or a convenient proxy?
2. Who was treated differently in the history that produced the labels?

:::key
A batch score is a judgement about people. The choice of label, the data it was trained on, and the decision it feeds all need review.
:::

## Purpose creep: reused for a job it was never built for

A quieter risk is a score being reused for a decision nobody designed it for.

Imagine your team built a nightly churn model for the retention team. The scores are written to a shared data-warehouse table. Six months later, another team discovers the table and starts using churn scores as an input when deciding credit limits.

The churn model may be accurate for retention. It was never evaluated for credit decisions, was never documented for that use, and may encode patterns that are unfair in a lending context.

How would we find out? What would have to exist to notice, or to prevent it?

## Four safeguards against purpose creep

| Safeguard | What it does |
| --- | --- |
| **Access control** | The output table is not open to everyone; access is granted per team, so new readers are visible |
| **A model card** | A short document stating what the score is for, and naming uses it is not suitable for, such as credit |
| **Lineage** | The data catalogue shows which downstream tables and models read our score |
| **A review step** | Any new consumer must be approved by the model's owner before using the score |

Access control and lineage make reuse visible. The model card and review step make it a decision rather than an accident.

## What a model card should say

A model card for a batch output does not need to be long. It should cover:

- **Intended use:** what decision this score was built for.
- **Unintended use:** uses it is not suitable for.
- **Inputs and label:** what data and target define the score.
- **Evaluation:** overall and per-group error rates.
- **Owner:** who reviews new consumers and changes.
- **Refresh schedule:** how fresh the score is and what happens on a missed run.

If a new team wants to use the score, they can read the card before building on it. If the answer is "not suitable for credit", the conversation starts early.

## A review before sharing a batch output

1. Who is allowed to read this table, and can new readers be seen?
2. Does the model card state intended and unsuitable uses?
3. Can we trace which downstream models and reports consume this score?
4. Who approves a new use, and how long does approval take?
5. Does the evaluation include per-group results, not only an overall score?

## What goes wrong

- Treating batch as "internal" and therefore low-risk.
- Using a convenient proxy label without asking who it disadvantages.
- Writing scores to an open table with no model card or ownership.
- Assuming that a model's accuracy for one purpose transfers to another.
- Finding out about a new consumer only after an audit or a complaint.

## One-line summary

Batch scores are still decisions about people: check the label for encoded bias, and make reuse a controlled decision through access control, model cards, lineage, and review.

## Key terms

- **Proxy label** — A stand-in target that is easier to measure than the outcome we actually care about.
- **Purpose creep** — Reusing a model or output for a decision it was not designed or evaluated for.
- **Model card** — A short document describing intended use, limits, evaluation, and ownership.
- **Lineage** — A record of where data came from and which downstream tables or models consume it.
- **Batch output table** — A stored table of predictions read by other teams or systems.
