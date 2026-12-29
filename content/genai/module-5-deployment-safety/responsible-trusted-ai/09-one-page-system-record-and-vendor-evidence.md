---
title: "The One-Page System Record and Vendor Evidence"
description: "A one-page record makes an AI system answerable. TRUST, MASCOT, and a procurement checklist tell you what evidence to keep and ask for."
---

A system record is not a project plan or a model card. It is the shortest document that lets a leader, auditor, or regulator answer three questions:

1. Who owns this system?
2. What may it do, and what must it never do?
3. How would we know it failed, and what would we do then?

If the record needs ten pages, the system's boundaries are probably unclear.

## What the one-page record must show

| What it must show | Questions it answers | Fields to include |
| --- | --- | --- |
| **Owner** | Who answers for it? | Named business owner; technical owner; vendor and contract reference |
| **Permitted boundaries and limitations** | What may it do, and never do? | Permitted actions tier; what it must never do or advise on; known limitations |
| **Detection and response** | How will we know, and what then? | How failures are detected and by whom; kill switch, rollback, escalation, and remedy |

:::key
Every layer needs an owner, a limit, and a record. The one-page record is where those three meet on a single sheet.
:::

## A workable one-page template

Unless your organisation already has a mandated template, use this as a starting point. It captures the session's Appendix A fields and keeps the sheet to one page.

| Field | What to write | Example |
| --- | --- | --- |
| **Purpose** | The decision or task the system supports, in one sentence | "Answers motor-insurance policy questions for customers" |
| **System owner** | Named individual on the business side | "Head of Motor Claims" |
| **Technical owner** | Named technical owner, vendor, and contract reference | "Claims platform lead; vendor contract C-2041" |
| **Users and affected people** | Who uses it and who is affected by its output | "Customers, claims handlers, dealers" |
| **Model and version** | Model family, version, and whether you are provider or deployer | "Vendor hosted model v3.2; deployer (core)" |
| **Data in and out** | What data enters, what leaves, and where it is retained | "Policy PDF, claim form; no health data; 90-day logs" |
| **Human oversight** | Where a human must review or approve | "Approves claims above Rs 50,000; reviews fraud flags" |
| **Permitted actions tier** | The highest authority tier the system holds | "Read/advise; no write, approve, or spend" |
| **Never do or advise on** | Explicit prohibitions | "Must never state coverage for a policy it has not retrieved" |
| **Known limitations** | Things the system is known to get wrong | "Weak on scanned regional-language documents" |
| **Guardrails and last test** | Controls in place and date of last red-team or evaluation | "Policy grounding, blocked actions; re-tested after v3.2" |
| **Cost controls and bill owner** | Spend cap, quotas, alerts, and who owns the bill | "Monthly cap Rs 2 lakh; alerts to platform on-call" |
| **Legal touchpoints** | DPDP, sector rules, EU AI Act if applicable | "DPDP data fiduciary duties; IRDAI claims rules" |
| **Failure detection** | How failures or drift are detected and by whom | "Sampled audits weekly by QA; drift alert on refusal rate" |
| **Kill switch and rollback** | Who can stop the system and how it is restored | "Kill switch with claims operations lead; rollback runbook" |
| **Escalation and remedy** | Who is notified and how affected people are made whole | "Escalate to CRO within 24 hours; manual claims review" |
| **Evidence location** | Where logs, tests, and assessments are kept | "Governance register, folder AI-17" |
| **Review dates** | When the owner reviews the record | "Quarterly, and after any material change" |

:::note
A material change includes a new model version, a new vendor, a new scope, or a new permission. The record is reviewed then, not just on a calendar date.
:::

### Questions to test a record

- Could you produce this record for your most important AI system by Friday?
- Does the business owner exist as a named person, not a department?
- Does the "never do" list say something specific enough to test?
- Is the kill switch tested, or only written down?
- Does the detection field name a person and a method?

## TRUST: a second lens on the controls

TRUST is a quick way to check whether the five controls add up to a trustworthy system.

| Letter | Element | Question to ask |
| --- | --- | --- |
| **T** | Technical standards and documentation | Is there current documentation and a standard the system is held to? |
| **R** | Risk managed | Are risks identified, assessed, and under active ownership? |
| **U** | User centric | Does the system work for the people who use it or are affected by it? |
| **S** | Safe and secure | Is it protected against misuse, attack, and accidental harm? |
| **T** | Transparent | Can an outsider see what it does, how it was tested, and where its limits are? |

A loose reading across to the five controls is:

- Documentation maps to system documentation.
- Risk managed maps to cost control and guardrails.
- User centric maps to privacy.
- Safe and secure maps to guardrails.
- Transparent maps to hallucination management and disclosure of AI use.

Ask of every AI system: can we show each of these with evidence? The run sheet asks leaders for evidence, not statements.

## MASCOT: how failures get caught

Detection is a design decision. Write it into the record's detection field. MASCOT is a prompt for what to put there.

| Letter | Check | What it means in practice |
| --- | --- | --- |
| **M** | Metric "only" non-reliance | Do not rely on a single metric; combine several checks |
| **A** | Analyze group performance | Check results across groups and data diversity, not only overall |
| **S** | Spurious correlation watch | Look for patterns that work by coincidence or hidden proxy |
| **C** | Continuous drift monitoring | Track changes in inputs, outputs, and performance over time |
| **O** | Output probabilities only with confidence intervals | Treat confidence scores carefully; report uncertainty where relevant |
| **T** | Testing and monitoring diverse spread of data | Test across the range of real inputs, including edge cases |

:::key
Detection is a design decision. If you cannot name who looks at what signal and how often, failures will be found by customers or social media first.
:::

## What to demand from an AI vendor

The vendor's model does not move accountability off the deployer. The contract is how a deployer gets evidence and remedy. Procurement is one of the strongest controls a leader has.

### Part 1: disclosure

Ask for these before signing:

- Ground-truth validation results with confidence thresholds.
- Model scorecards, including the source dataset, intended usage, performance measures and metrics, thresholds, benchmark or validation data, safety and security considerations, and trade-off parameters.
- Known vulnerabilities and limitations, with a cautionary statement about use cases where the system should not be used.
- Information about known adverse events and what was done about them.
- An ethical risk assessment and the mitigation measures considered.
- Results of any bias assessment or disparate impact study, and the statistical properties of the test and training data.
- The tests done to determine resilience and robustness.

### Part 2: other considerations

Add these to the commercial and legal terms:

- Minimum levels of accuracy and reliability defined and analysed.
- A detailed guide for the human in the loop and human on the loop, including how to interpret model outcomes.
- A user guide covering basic features, limitations, and how to interpret results.
- Liability and audit-right clauses, including liability for defects, failures, and adverse events.
- A notification mechanism for breaches, adverse events, exploits, or bugs.

:::warn
A vendor asking for a broad disclaimer of liability while refusing to share test evidence is a governance risk, not just a procurement issue. Escalate it.
:::

## Questions for your next review

1. Could you produce a one-page record for your most important AI system today?
2. Does your main vendor give you model scorecards, known limitations, and incident notification?
3. Does your contract include audit rights and liability for defects and adverse events?
4. For each of the five controls, what evidence would prove it works?

## What goes wrong

- Writing a record once at go-live and never updating it after a model or vendor change.
- Naming a department as the owner so nobody is actually accountable.
- Using a vague limitation such as "may hallucinate" instead of a testable boundary.
- Accepting a vendor's "safe and compliant" statement without test data.
- Having a kill switch in the runbook but never testing it.

## One-line summary

The one-page system record makes the system answerable, and procurement is how a deployer gets the evidence that the record depends on.

## Key terms

- **System record** — A one-page maintained summary of an AI system's owner, boundaries, and detection.
- **TRUST** — A checklist covering technical standards, risk, user focus, safety and security, and transparency.
- **MASCOT** — A checklist for how failures get detected.
- **Model scorecard** — A vendor document describing intended use, performance, data, and known limits.
- **Audit rights** — Contractual permission for a deployer to inspect the vendor's controls and evidence.
