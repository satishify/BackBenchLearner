---
title: "From Case to Control: Evidence, Records and the Next 90 Days"
description: "Reading cases is useful only if it changes what you can prove. This lesson turns a case into a control, an evidence statement and a one-page system record, maps the work to NIST AI RMF and ISO/IEC 42001, and gives you three moves for the next 90 days."
---

A board asks how the organisation knows its AI systems are under control. The team presents a policy, a training deck and a vendor certificate.

None of those is evidence. The board's next question is the one that matters: **who owns our riskiest AI system, and where is the evidence?**

This lesson turns the cases in the chapter into a one-page answer.

## The pair exercise: one case, one control, one evidence page

Pick any case from the six patterns or the older pattern. Work in pairs for ten minutes. One person reads and writes; the other challenges.

| Field | Your answer |
| --- | --- |
| **Case and pattern** | Which case, and which pattern (1–6 or older)? |
| **The question that failed first** | Which of the five questions failed first? |
| **The gate that was missing** | What control would have stopped it? |
| **Session 5.1 control** | 1 Guardrails, 2 Privacy, 3 Hallucination management, 4 Cost control, 5 Documentation |
| **Evidence statement** | "We can show that ___, because ___ is recorded in ___ and reviewed by ___ every ___." |
| **Owner who signs it** | A name, not a team |

The evidence statement is the hardest field. It has to name a record, a reviewer and a frequency. A sentence that says "we have a process" fails the test.

## Worked example: DataTalks.Club, from case to control

| Field | Answer |
| --- | --- |
| **Case and pattern** | DataTalks.Club, February 2026, Pattern 2: deletes or modifies something of consequence |
| **Question that failed first** | 4: Could anyone see or intervene? The approval showed a command, not what it would destroy |
| **The gate that was missing** | Destructive infrastructure commands in production need a plan review against the live state and a second approver |
| **Session 5.1 control** | 1 Guardrails (blocked actions), with 5 System documentation (backups and boundaries) |
| **Evidence statement** | "We can show that no agent can destroy production, because agent credentials are dev-only in the IAM policy and every production destroy is logged with two approvals, reviewed by the platform lead weekly; restore is tested nightly." |
| **Owner who signs it** | The named platform owner, here the founder |

The statement is illustrative, built from the safeguards the founder reported adding. A good statement names three things: the record, the reviewer and the frequency.

## The evidence statement pattern

Use this template:

> We can show that ___ [control outcome], because ___ [record] is recorded in ___ [system], and reviewed by ___ [named role] every ___ [frequency].

Four tests for a good evidence statement:

| Test | Bad example | Better example |
| --- | --- | --- |
| Names a record | "We review AI risks" | "Every production destroy has two approvals" |
| Names where it is recorded | "It is documented" | "Logged in the cloud audit trail" |
| Names a reviewer | "The team checks" | "Reviewed by the platform lead" |
| Names a frequency | "Regularly" | "Weekly, and every night for restore" |

:::key
The gap in most organisations is not the policy. It is the evidence. A policy says what should happen; an evidence statement says what did happen, where it is recorded, and who checked.
:::

## The one-page system record

The output of the exercise is a one-page system record for one significant AI system. The full record has 18 fields. Three groups matter most.

| Group | The question it answers | Key fields |
| --- | --- | --- |
| **Owner** | Who answers for it? | System owner (a named individual on the business side); technical owner and vendor or contract reference |
| **Permitted boundaries and limitations** | What may it do, and never do? | Permitted actions tier (read/advise through to spend); what it must never do or advise on; known limitations |
| **Detection and response** | How will we know, and what then? | How failures and deviations are detected, and by whom; kill switch, rollback, escalation and remedy |

An owner reviews the record quarterly and after any material change: a new model, a new vendor, a new scope, or new permissions.

The MyCity case is a reminder of what happens without a record: nobody had written down what the bot must never advise on, or how errors would be caught.

:::note
A system record is not a policy document. It is a living entry for one system, with a name against it. If a system has no record, it has no owner.
:::

## Framework: NIST AI RMF 1.0

The NIST AI Risk Management Framework 1.0, published in January 2023, has four functions.

| Function | What it does |
| --- | --- |
| **GOVERN** | Build a risk culture, policies and accountability. It runs across the other three |
| **MAP** | Set the context and frame the risks of each AI system |
| **MEASURE** | Analyse, assess, benchmark and monitor the risks you mapped |
| **MANAGE** | Put resources on the risks; respond, recover and communicate |

```mermaid
flowchart LR
    G[GOVERN<br/>cross-cutting] --> M[MAP<br/>frame the risks]
    M --> E[MEASURE<br/>analyse and monitor]
    E --> A[MANAGE<br/>respond and recover]
    A --> M
```

Where does the evidence page sit? Under GOVERN, because it names an owner and a record, and under MEASURE, because it is how you show the risk is being watched.

## Framework: ISO/IEC 42001:2023

ISO/IEC 42001:2023 is a certifiable AI management system standard. It wraps the same disciplines in a Plan-Do-Check-Act cycle.

| Phase | What it asks |
| --- | --- |
| **Plan** | Set the AI policy, objectives, roles and risk process |
| **Do** | Operate the controls and keep the records |
| **Check** | Monitor, audit and review performance |
| **Act** | Correct and improve |

It was published in December 2023. It is a management-system standard, not a guarantee that a particular model is safe. The same is true of NIST AI RMF: the frameworks give you a way to organise the work; they do not do the work for you.

## Next 90 days: three moves from the cases

| By day | Move | Why it matters |
| --- | --- | --- |
| **30** | List every AI tool that holds company data, and who approved each one | Pattern 4 starts with an unlogged boundary |
| **60** | Test one agent's permissions, logs and stop switch | Patterns 2 and 3 are about reach and stop |
| **90** | Run one of today's cases as a tabletop and record the evidence gaps | The evidence gap is the finding |

Bring evidence, not policy, to your next board or audit committee.

## What you can now do

| Skill | What it means |
| --- | --- |
| **Read** | Read any AI incident with five questions, from the record, not the press release |
| **Recognise** | Spot six recurring patterns in chatbots, agents, data, supply chains and money |
| **Locate** | Name the gate that was missing and the control that should hold it |
| **Connect** | See the older pattern, from Knight and Horizon to Therac-25, inside new technology |
| **Prove** | Write an evidence statement an auditor or board can check |

## Case index: today's cases by failure pattern

| Pattern | Cases in this chapter | Session 5.1 callbacks | Control |
| --- | --- | --- | --- |
| **1 Wrong answer to commitment** | Chevrolet $1 Tahoe; Cursor "Sam"; CRA Charlie; Mata v. Avianca; Delhi HC and Bombay HC; signed reports; AI-summary defamation; clinical alerts | Air Canada; NYC MyCity; Deloitte; Supreme Court of India | 3 |
| **2 Deletes or modifies** | DataTalks.Club; GPT-5.6 Sol and Claude Opus 5 agents; Antigravity; Claude Cowork; Kiro; invented post-mortems | Replit; PocketOS | 1 |
| **3 Keeps acting after stop** | OpenClaw; Instinct; nine contained evaluations; Waymo school buses | OpenClaw; HATCH | 1 |
| **4 Sensitive data** | CISA and NSW uploads; share links; EchoLeak; Copilot entitlements; vendor exposure | Samsung | 2 |
| **5 Lab or supply chain** | Amazon Q 1.84.0; Nx s1ngularity; ClawHub; Cline; knowledge supply chain | System record | 1, 5 |
| **6 Spending or finance** | Zillow Offers; RealPage; Arup; AIXBT; Morse-code bot | Morse code; vending machine; Gemini bill | 4 |
| **Older pattern** | Therac-25; Post Office Horizon; Knight Capital; Robodebt; Dutch benefits; Uber Tempe; Boeing MCAS | — | all |

## What goes wrong

- Writing an evidence statement that names no record, reviewer or frequency.
- Treating a system record as a one-time document instead of a living entry.
- Claiming a framework certificate as proof that a specific system is safe.
- Running a tabletop exercise and not recording the gaps it reveals.
- Saying the evidence exists but not being able to produce it when asked.

## One-line summary

Turn each case into a gate, an evidence statement and a one-page system record with a named owner, because the question that matters is not whether the policy exists but who owns the riskiest system and where the evidence is.

## Key terms

- **Evidence statement** — A checkable claim naming the record, the reviewer and the frequency.
- **System record** — A one-page living entry for one significant AI system, covering owner, boundaries, limitations, detection and response.
- **NIST AI RMF** — The US National Institute of Standards and Technology AI Risk Management Framework, with GOVERN, MAP, MEASURE and MANAGE functions.
- **ISO/IEC 42001** — A certifiable international standard for an AI management system.
- **Tabletop exercise** — A discussion-based rehearsal of a scenario to find gaps before a real incident.
- **Material change** — A change to the model, vendor, scope or permissions that requires the owner to review the record.
