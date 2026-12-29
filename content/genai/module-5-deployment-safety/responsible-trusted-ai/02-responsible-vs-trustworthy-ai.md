---
title: "Responsible vs Trustworthy AI"
description: "Responsible AI is what an organisation promises. Trustworthy AI is what it can prove with evidence an outsider can check."
---

An organisation can be sincere about responsible AI and still fail a regulator's question. It can have a values statement on its website and no answer when an auditor asks, "Show me how you test this for bias."

That gap is the difference between responsible AI and trustworthy AI.

## What we promise vs what we prove

| | Responsible AI | Trustworthy AI |
| --- | --- | --- |
| **Core idea** | The obligations we accept | What others can independently check |
| **Question it answers** | What do we commit to, and how will we meet it? | Can we show the evidence? |
| **Typical output** | Fairness, privacy, safety, and accountability commitments | Behaviour and controls that a reviewer can test |
| **Who checks it** | The organisation itself | Auditor, regulator, customer, or court |
| **Failure mode** | Good intent with no proof | Evidence only exists in one person's head |

Responsible AI covers the commitments: fairness, privacy, safety, accountability, and the practices used to meet them. Trustworthy AI is the extent to which the system's behaviour and controls can be independently examined and substantiated.

:::key
A responsibility claim sounds like "we believe so." A trust claim sounds like "here is the evidence."
:::

### The management test

Pause after any AI governance update and listen for the answer you receive:

- "We believe it is fair." — A responsibility claim.
- "Here is the impact assessment and the error rate by group." — A trust claim.

The second answer is not longer because the team likes paperwork. It is checkable by someone who does not work for you.

## Where the terms fit: understanding AI Governance

Responsible AI and trustworthy AI are not opposite teams. They are two halves of the same governance frame. AI ethics sits where the two overlap, and several enabling functions make the frame real.

```mermaid
flowchart TB
    AG[AI Governance]
    AG --> RAI[Responsible AI<br/>what we promise]
    AG --> TAI[Trustworthy AI<br/>what we prove]
    RAI <--> ETH[AI Ethics]
    TAI <--> ETH
    AG --> ENA[Enabling functions]
    ENA --> RM[Risk management]
    ENA --> QM[Quality management]
    ENA --> TE[Testing and evaluation]
    ENA --> EX[Explainability]
    ENA --> CS[Cybersecurity]
```

The enabling functions explain how a promise becomes proof:

- **Risk management** finds and tracks the ways the system can go wrong.
- **Quality management** keeps the process repeatable and documented.
- **Testing and evaluation** produces the evidence that the system works as intended.
- **Explainability** lets a non-engineer see why the system acted.
- **Cybersecurity** protects the model, data, tools, and surrounding systems.

## The GPP lens

Another way to organise the same work is GPP: Governance, Performance, and Principles. Think of it as three columns that every AI use case should fill.

| Column | What it covers | Examples |
| --- | --- | --- |
| **Governance** | How the organisation directs, manages, and assures the system | Policy, process, code of ethics, board oversight, risk management, quality management, incident management, assurance |
| **Performance** | Whether the system does what it is supposed to do, reliably | Quality, validity, reliability, robustness, resilience, causality |
| **Principles** | What the system must respect for people and society | Privacy, safety, security, ethics, fairness, governance, accountability, accessibility, explainability, diversity and inclusion, transparency, human agency and freedom, sustainability |

:::note Why three columns matter
A system can score well on Performance and still fail on Principles. A company can write strong Principles and have no Governance to enforce them. The lens is a check that all three are asked about in the same review.
:::

## Five questions every leader should answer with evidence

The five questions are a compact way to test whether a system is trustworthy. Each question asks for a specific kind of evidence, not a yes or no answer.

| # | Leader question | Evidence that answers it |
| --- | --- | --- |
| 1 | Does it work as intended? | Defined purpose, tests against that purpose, and monitoring in production |
| 2 | Who could it harm? | Affected groups identified, impact assessed, and error rates checked per group |
| 3 | Whose data does it use? | Data sources, consent or lawful basis, and what leaves the organisation |
| 4 | Can a non-engineer understand why it acted? | Plain-language inputs, logic, and limits |
| 5 | Who is accountable when it is wrong? | A named owner, escalation path, and remedy for affected people |

Run the questions as a quick hand-vote in a leadership meeting: **Yes / No / Don't know** for each. The "Don't know" column is usually the most useful output.

### What good evidence looks like

- **Question 1:** a written purpose, test results against that purpose, and production monitoring.
- **Question 2:** affected groups listed, an impact assessment, and bias and error rates checked for each group.
- **Question 3:** data sources, consent or lawful basis, and a data-flow map showing what leaves the organisation.
- **Question 4:** a plain-language explanation of inputs, logic, and limits, with reasons available for individual decisions.
- **Question 5:** a named owner, an escalation route, and a remedy process for affected people.

## Questions for your next review

1. For one AI system you use, which of the five questions could you answer with evidence today, not belief?
2. Who could independently check that answer: internal audit, risk, or an external party?
3. Which of your AI uses sit in high-harm zones such as hiring, lending, or pricing?

## What goes wrong

- Writing principles for the website and never testing the system against them.
- Presenting a fairness statement as evidence instead of a measurement.
- Letting the technical team own every answer, so nobody tests whether a non-engineer can understand the decision.
- Treating "we believe so" as a completed review.
- Skipping the affected-groups question because the system is "only internal."

## One-line summary

Responsible AI is the commitment you make; trustworthy AI is the evidence a stranger can examine, and strong governance produces both.

## Key terms

- **Responsible AI** — The obligations an organisation accepts and how it intends to meet them.
- **Trustworthy AI** — The extent to which behaviour and controls can be independently examined and substantiated.
- **AI ethics** — The study and practice of fairness, harm, transparency, and human values in AI systems.
- **GPP** — A lens covering Governance, Performance, and Principles.
- **Evidence** — Data, records, tests, logs, or assessments that someone outside the team can review.
