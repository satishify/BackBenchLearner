---
title: "From Failure to Action"
description: "Use a realistic AI claims-agent failure, real cases, and a 90-day plan to turn responsible AI principles into three concrete moves."
---

Principles become useful when a team can see a failure, trace it to a missing control, and assign a change to a named person with evidence attached. The final step is a small set of moves an organisation can start in the next 90 days.

## Real case: Deloitte Australia's AI-assisted report

In 2025, a Deloitte assurance review for Australia's Department of Employment and Workplace Relations was found to contain non-existent references and a fabricated quote from a court judgment. The report cost A$440,000.

Deloitte re-issued the report with disclosure of a GPT-4o-based tool chain and agreed to repay the final contract instalment. Deloitte said the findings and recommendations were unchanged and did not attribute the errors to AI.

The key line is this: the refund came from a missing control, not from the technology itself.

:::key
Failures compound. A missing owner, broad permissions, and no documentation can turn a small error into a headline.
:::

## The Festive-Weekend Claims Agent

This is a fictional composite scenario used in the session. The company, people, and figures are invented. The day-by-day order is illustrative. Use it as a tabletop exercise, not as a reported case.

### The set-up

"Meridian Assure," a mid-sized Indian general insurer, runs a vendor-built AI claims agent for motor claims. The agent reads uploaded documents, replies on WhatsApp and email, and can auto-approve and pay claims below Rs 50,000.

Before Diwali, the pilot is quietly extended from 5% to 100% of motor claims. The vendor upgraded the model in October.

### The weekend

```mermaid
flowchart TB
    F[Friday night<br/>Runaway cost] --> S1[Saturday<br/>Manipulated approvals]
    S1 --> S2[Saturday<br/>Data exposure]
    S2 --> S3[Sunday<br/>Wrong promise]
    S3 --> M[Monday morning<br/>No owner]
    M --> O[Monday 10 a.m.<br/>Fallout]
```

| When | Failure | What happened |
| --- | --- | --- |
| **Friday night** | Runaway cost | A document-reading error made the agent retry thousands of times. The cost alert went to a shared inbox nobody monitored at weekends. |
| **Saturday** | Manipulated approvals | Hidden text in uploaded PDFs told the system to approve. Thirty-seven claims worth Rs 14.6 lakh were auto-approved and paid; at least 20 looked fraudulent. |
| **Saturday** | Data exposure | A reply to one customer included another customer's name, vehicle number, and hospital discharge summary. |
| **Sunday** | Wrong promise | The agent told a customer their flood damage was covered under "Clause 14B – Festival Season Protection." No such clause exists. The screenshot went viral. |
| **Monday morning** | No owner | The CEO asked who owned the system. IT said claims, claims said the vendor, the vendor pointed to the contract. No document showed what the agent was allowed to do. |
| **Monday 10 a.m.** | Fallout | The incident was found through social media, not internal monitoring. The AI bill for the weekend was about Rs 9 lakh against a Rs 40,000 monthly budget; Rs 14.6 lakh had already been paid out. |

### Debrief: what would have prevented it

| Failure | Primary control | Evidence that proves it works | Real-case echo |
| --- | --- | --- | --- |
| Invented "Clause 14B" | Hallucination management and guardrails | Retrieval limited to policy library; sample audits; test log | Air Canada; Supreme Court of India 2026; Deloitte |
| Another customer's health data disclosed | Privacy | Data-flow map; DLP and masking test results; breach runbook | Samsung |
| Hidden-text PDFs triggered 37 payouts | Guardrails and permissions tier | Permission matrix; cap configuration; red-team test with malicious PDFs | DPD; PocketOS; Replit |
| Rs 9 lakh weekend bill | Cost control | Budget and cap settings; alert routing test | Gemini US$82k bill |
| Nobody owned it; found via social media | System documentation and one-page record | Signed one-page record; change log; monitoring dashboard | NYC MyCity; Air Canada |

Every failure traces back to a missing owner and missing evidence, not to "the AI being bad."

Two decisions caused the most damage:

1. Giving the agent payment authority.
2. Scaling from 5% to 100% without re-approval.

:::warn
"Tell the agent not to pay fraudulent claims" is an instruction, not a control. Ask what stops it. In this scenario, nothing did.
:::

## What really went wrong

The session closes the exercise with six root-cause categories drawn from a healthcare AI case. They apply to the claims scenario too.

| Category | What went wrong |
| --- | --- |
| **Data** | Inadequate data to represent the people or sufficiently identify disease penetration |
| **Models** | Models developed with limited variations; efforts were not focused on improving the models |
| **Practices** | The focus was to publish more models than validate them |
| **Ethics** | Diversity, bias, or other ethical considerations were not covered adequately |
| **Access** | No attempt was made to limit access to using the models in real life |
| **Adversities** | No clear data on adverse incidents related to the models |

The pattern is familiar: failures come from data, practices, access, and missing evidence. They are not explained away by "the AI being bad."

## A real reset: Amazon's 90-day safety reset

In March 2026, Business Insider reported that Amazon ordered a 90-day reset after code mishaps contributed to millions of lost orders.

- Amazon had major e-commerce outages from Q3 2025 onward, including several in early March 2026.
- One incident on 2 March, partly linked to its AI coding assistant Q, caused about 120,000 lost orders and 1.6 million site errors.
- A more severe outage on 5 March led to a 99% drop in North American orders and about 6.3 million lost orders, largely due to an unapproved high-impact configuration change.
- Root causes included weak code-change controls, bypassed approval processes, and slow recovery from data corruption.
- Amazon's response was a 90-day reset affecting about 335 critical systems, with mandatory two-person code reviews, formal documentation, enforced approval workflows, and "controlled friction."

:::note
The point is the shape, not every number. Even the largest operators reset with ownership, approval limits, and documentation, which are the same three moves below.
:::

## Your next 90 days

Three moves make an organisation's AI use governable.

```mermaid
flowchart LR
    A[1. Assign a clear owner<br/>to every production AI use case] --> B[2. Identify systems that can<br/>write, modify, approve, or spend]
    B --> C[3. Establish a concise record<br/>for every significant AI system]
```

1. **Assign a clear owner to every production AI use case.** One named person on the business side answers for the system and its outcomes.
2. **Identify which systems can write, modify, approve, or spend.** You cannot govern authority you have not mapped. Put each system on the accountability ladder.
3. **Establish a concise evidence record for every significant AI system.** Use the one-page system record. Review it quarterly and after every material change.

AI output is the organisation's accountability. These three moves make it governable.

## Questions for your next review

1. Which single change in the claims-agent scenario would have prevented the most damage, and who would have to approve it?
2. Which of the three 90-day priorities is hardest in your organisation, and why?
3. What would you need to show your board in 90 days to say "done"?
4. Which of your AI systems would you least like to see in a headline?

## What goes wrong

- Running a pilot at 5% and scaling to 100% without re-approval.
- Giving an agent payment authority before it has an owner and a record.
- Routing cost alerts to a shared inbox nobody watches.
- Discovering an incident through social media instead of internal monitoring.
- Treating the 90-day plan as a one-time project instead of a recurring control.

## One-line summary

Responsible AI becomes real when failures are traced to missing controls and the next 90 days are spent on ownership, an authority inventory, and a one-page evidence record.

## Key terms

- **Pilot creep** — Expanding a limited pilot to full production without a fresh approval and risk review.
- **Hidden-text injection** — Instructions hidden inside a document to manipulate an AI system that reads it.
- **Controlled friction** — Deliberate approval or review steps added where a fast action has a high blast radius.
- **Blast radius** — The range of systems, customers, or money affected if an action goes wrong.
- **90-day reset** — A short, focused programme to put ownership, approvals, and documentation back in place.
