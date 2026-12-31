---
title: "Reading AI Incidents with Five Questions"
description: "Before we judge whether an AI system is responsible, we need to read what actually happened. This lesson gives you a simple five-question method for reading any AI incident and introduces the six patterns that recur across vendors, sectors and years."
---

A passenger asks an airline's website chatbot about bereavement fares. The bot gives him an answer. He buys a ticket, later learns the policy said the opposite, and takes the airline to a tribunal. The airline argues that the chatbot was a separate legal entity.

The tribunal rejects that argument. The bot spoke on the airline's website, in the airline's name. "The AI did it" is not an answer.

Every case in this chapter starts the same way: who approved the system, who deployed it, and who signed off on what it was allowed to do?

## From controls to cases

Module 5.1 set out what responsible and trusted AI means. Responsible AI is what the organisation promises. Trustworthy AI is what it can prove. The five essential controls are:

| Control | What it covers | Session 5.1 case |
| --- | --- | --- |
| **1 Guardrails** | Rules enforced by the system on what the AI may say or do | DPD chatbot, UK 2024 |
| **2 Privacy** | What data may enter AI tools, where it goes, how long it is kept | Samsung, 2023 |
| **3 Hallucination management** | Treat AI output as a draft, verified in proportion to the stakes | Supreme Court of India |
| **4 Cost control** | Budgets, caps, alerts and limits, with a named owner of the bill | Gemini API bill |
| **5 System documentation** | A maintained record: owner, boundaries, how failures are detected | NYC MyCity |

Module 5.1 asked: **what controls do we need?** This chapter asks: **where did the control fail, and how do we know?**

That second question is harder. Most organisations can describe a policy. Few can show the log, the test result, the approval record or the restore test that proves the policy holds when something goes wrong.

## Five questions to read any case

Use the same five questions for every incident. Do not start with the technology or the vendor. Start with the event.

| Question | What to look for |
| --- | --- |
| **1 What happened?** | The harm, who bore it, and how it was found |
| **2 Whose authority was it acting on?** | The user's, the company's, or a delegated agent's |
| **3 What could it change?** | Words, data, code, money, or the physical world |
| **4 Could anyone see it or intervene?** | Logs, alerts, approvals, a stop switch |
| **5 What did the organisation do after?** | Fix, remedy, disclosure, and who paid |

These are different from the five leader questions in Module 5.1. The leader questions ask "is this system governed?" These ask "what went wrong, and where was the gate?"

### Each question points to a control boundary

| Question | The boundary it tests | Control most often at stake |
| --- | --- | --- |
| 1 What happened? | Was harm defined, detected, and attributed to the system? | 5 System documentation (incident record) |
| 2 Whose authority? | Did it speak or act for the company, a user, or an agent chain? | 1 Guardrails (what it may say or do) |
| 3 What could it change? | Read-only, write, delete, spend, or move something physical? | 1 Guardrails and 4 Cost control |
| 4 Could anyone see or intervene? | Logs, alerts, approval before action, a stop that works | 3 Hallucination management (review) and 5 Documentation |
| 5 What did the organisation do after? | Fix, remedy, disclosure, and what changed in the controls | 5 System documentation and 2 Privacy (notify) |

Read every case the same way: five questions, one failed boundary, one missing control.

:::note
These mappings are a teaching heuristic, not a standard. Their purpose is to help you find the failed gate quickly. The evidence still has to come from the case record.
:::

## Worked read: Air Canada in five questions

The airline case from Module 5.1 is a good first test because the facts are short and the outcome is clear.

| Five questions | Moffatt v. Air Canada, 2022–24 |
| --- | --- |
| **1 What happened?** | A chatbot told a grieving passenger he could claim a bereavement fare after travel. The policy said otherwise |
| **2 Whose authority?** | The airline's: the bot spoke on its website, in its name |
| **3 What could it change?** | Words only, but words the customer relied on to buy a ticket |
| **4 Could anyone see or intervene?** | No one checked the answer against the policy page before it was given |
| **5 What did the organisation do after?** | Argued the chatbot was a "separate legal entity"; the tribunal rejected it; C$812.02 awarded |
| **Failed control** | 3 Hallucination management (primary), 1 Guardrails, 5 System documentation |

The new skill here is not retelling the case. It is reading the case in a consistent way, so that a different case with the same structure is easy to recognise.

:::key
Answer from the case record, not from the vendor's statement or the press release. A vendor saying "the model is safe" is not evidence about what happened in a specific incident.
:::

## Six patterns that keep repeating

Most AI incidents are not unique. The same failure shape appears across vendors, sectors and years. This chapter groups them into six patterns.

| Block | Pattern | Signature | Primary control |
| --- | --- | --- | --- |
| 1 | **1 Wrong answer becomes a commitment** | The output is treated as the organisation's word | 3 Hallucination management |
| 1 | **2 Deletes or modifies something of consequence** | Write or delete rights wider than the task | 1 Guardrails |
| 1 | **3 Keeps acting after "stop"** | The stop lives in a prompt, not in the platform | 1 Guardrails |
| 2 | **4 Sensitive data enters prompts or tools** | Data crosses a boundary nobody logged | 2 Privacy |
| 2 | **5 Lab or supply chain reaches production** | Untrusted code, package or test reaches real systems | 1 Guardrails and 5 Documentation |
| 2 | **6 Commits spending or a financial decision** | Money moves on a model's or a fake's say-so | 4 Cost control |

Patterns repeat across vendors and years. The controls that stop them repeat too.

## Most agentic incidents are not wrong-answer risks

The pattern map draws on two large case lists: 160 general AI incidents and 63 agentic incidents. The 63 agentic incidents fall into 14 risk archetypes, from "destructive action under delegated authority" to "illicit distillation".

When the 63 were tested against ISO/IEC 23894, the AI risk management guidance, 36 were not covered and the other 27 were only partly covered.

That coverage gap matters less than the underlying lesson: most agentic incidents are not cases where the model said something wrong. The system acted, with real permissions, on real systems.

```mermaid
flowchart LR
    I[Incident record] --> Q[Five questions<br/>what, authority,<br/>change, intervene, after]
    Q --> P[Name the pattern<br/>1 to 6]
    Q --> C[Name the missing control<br/>1 to 5]
    Q --> E[Name one piece of evidence<br/>a log, test or approval]
    P --> D[Decision<br/>what to fix and who owns it]
    C --> D
    E --> D
```

## What "evidence" means in this chapter

After the five questions, every case gets three labels:

- **Pattern** — which of the six shapes it follows.
- **Control** — which of the five session controls failed.
- **Evidence** — what a regulator or auditor could check: a log, a test result, an approval record, a restore test, a disclosure.

A policy is not evidence. "We have a process" is not evidence. Evidence is the record that exists when the system is running and after it fails.

## What goes wrong

- Treating "the AI did it" as an explanation instead of a starting point.
- Starting with the model or the vendor instead of the harm and the person who bore it.
- Accepting a policy document as proof that a control works.
- Calling every incident a hallucination when the system actually acted with permissions.
- Ignoring what the organisation did after the incident, which is often the clearest test of its controls.

## One-line summary

Read every AI incident with five questions, then name the pattern, the missing control and the evidence that would have proved the gate held.

## Key terms

- **Incident** — An event where an AI system caused or contributed to harm, or came close to it.
- **Pattern** — A recurring failure shape across different systems and sectors.
- **Control boundary** — The point where a permitted action turns into an unpermitted one.
- **Evidence statement** — A checkable claim that names the record, the reviewer and the frequency.
- **Agentic incident** — An incident where a system with permission to act took an action, rather than only producing text.
