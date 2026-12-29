---
title: "Where the Rules Stop"
description: "Law, guidance, standards, and incentives each cover part of AI risk, and none of them governs an AI action on its own."
---

A common leadership response to responsible AI is "the law will tell us what to do." Law is necessary, but it is not a complete operating manual for AI.

Law is built around roles and categories. It sets enforceable duties and penalties. It is also slow, often silent on specific AI actions, and different in every jurisdiction. Governance has to fill the gaps from inside the organisation.

## The gap between AI actions and existing law

Look at what an AI system does and compare it with what law explicitly addresses. The two lists overlap, but they are not the same list.

| What an AI system does | What law explicitly addresses |
| --- | --- |
| Answers customers and staff | Data protection |
| Decides who gets what | Consumer harm |
| Writes content in your name | Discrimination |
| Spends money | Contracts |
| Acts in other systems | Product safety |

None of law, guidance, standards, or incentives governs every AI action on its own. The table is not a matching puzzle. It shows that an AI system can answer, decide, write, spend, and act before any specific rule names that action.

:::key
Governance has to sit inside the organisation, because no outside rule does that job for you.
:::

## Provider vs deployer: who is responsible?

The first distinction every leader should settle is whether the organisation is a **provider** or a **deployer** of the AI system.

| Role | What it means | Typical duties |
| --- | --- | --- |
| **Provider** | Develops the system or markets it under its own name | Build to applicable requirements, document the system, support the deployer |
| **Deployer** | Uses the system under its own authority | Use as instructed, assign competent human oversight, monitor the system, keep logs |

Most organisations using an AI product are deployers. That does not make them passive. Under the EU AI Act, deployers of high-risk systems have duties to use the system as instructed, assign human oversight, monitor it, and keep logs (Article 26).

You can become a provider without meaning to. Under Article 25, putting your name or trademark on a high-risk system, substantially modifying it, or repurposing it into a high-risk use can shift provider duties to you.

:::warn
"This is a vendor product" does not remove your deployer duties. It may also not stop you becoming a provider if you rebrand or substantially modify the system.
:::

## Three regulatory signals to know

Regulation is moving in different ways in different regions. Three signals are useful to know as of late 2026.

### 1. EU AI Act

The EU AI Act sets duties by role and risk level.

| Item | What it means for a deployer |
| --- | --- |
| **High-risk duties timing** | Stand-alone high-risk obligations moved to 2 December 2027; product-embedded obligations to 2 August 2028 |
| **Prohibitions and AI literacy** | Not delayed |
| **Article 26** | Deployers must use the system as instructed, assign competent human oversight, monitor it, and keep logs |
| **Article 25** | Rebranding, substantial modification, or high-risk repurposing can make you a provider |

The deadline moved. The direction did not.

### 2. India DPDP Act and Rules

India's Digital Personal Data Protection Act 2023 and the Rules notified on 13 November 2025 create duties for organisations that process personal data. Under section 8(1), the Data Fiduciary remains responsible even when a vendor does the processing.

| Milestone | Timing |
| --- | --- |
| Consent-manager provisions | From November 2026 |
| Most substantive Data Fiduciary duties | From 13 May 2027 |

Every AI use that touches personal data inherits these duties. The vendor relationship does not transfer them away from the Data Fiduciary.

### 3. India AI Governance Guidelines

MeitY published AI Governance Guidelines on 5 November 2025. They are principle-based and voluntary, built on seven "sutras" that rely on existing law and sector regulators rather than a new AI statute. In practice, accountability falls back on organisations and their existing obligations.

:::note
The EU, India, and other jurisdictions are not converging on one rulebook. A deployer with customers or staff in more than one region should expect to meet more than one set of expectations.
:::

## Four levers, and where each one stops

Regulation is only one lever. Leaders have four available, and each has a boundary.

```mermaid
flowchart TB
    O[Governed AI action] --> L[Law and regulation<br/>slow and silent on some actions]
    O --> G[Guidance<br/>voluntary, not enforceable alone]
    O --> S[Standards<br/>process is not outcome]
    O --> I[Incentives<br/>moves what is visible]
```

| Lever | Examples | What it does well | Where it stops |
| --- | --- | --- | --- |
| **Law and regulation** | EU AI Act; India DPDP Act and Rules 2025; consumer, contract, IT, and sector laws | Enforceable duties and penalties | Slow; built around roles and categories; often silent on specific AI actions |
| **Guidance** | MeitY AI Governance Guidelines; regulator circulars | Sets direction and expectations; flexible | Usually voluntary; not enforceable on its own |
| **Standards** | ISO/IEC 42001:2023; NIST AI RMF 1.0 and GenAI Profile | Repeatable process and evidence; ISO/IEC 42001 is certifiable | Voluntary; good process does not guarantee every outcome |
| **Incentives** | Contracts, procurement, insurance, customer trust, board scrutiny | Moves behaviour quickly | Uneven; driven by what is visible, not by what is risky |

:::tip
A key customer's contract can make a standard mandatory for you. That is the incentives lever at work: the contract does what the voluntary standard alone could not.
:::

## Regulations, standards, and best practice in practice

Regulation, standards, and best practice reach the system from the side. They shape how the organisation governs each part of the system.

```mermaid
flowchart LR
    R[Regulation<br/>regional and global] --> C[AI system]
    S[Standards<br/>ISO, IEEE, national] --> C
    B[Best practice<br/>including AI ethics guidance] --> C
    C --> D[Data]
    C --> M[Model]
    C --> P[Pipeline and infrastructure]
    C --> O[Outcome]
    C --> H[Human in the loop]
    C --> DP[Deployment]
    C --> UI[Interface and integration]
```

Best practice and standards are often voluntary, but they are also triggered through contractual expectations. That matters when a buyer asks a vendor for evidence, or when a customer asks you.

## The law is still unsettled: ANI v OpenAI

Even a foundational question has no settled answer in Indian law yet: can AI be trained on copyrighted content?

In *ANI Media v. OpenAI* (Delhi High Court, CS(COMM) 1028/2024), the news agency sued OpenAI over use of its content to train and run ChatGPT.

| Date | Development |
| --- | --- |
| 24 July 2026 | A single judge refused an interim injunction, finding no prima facie infringement at that stage |
| September 2026 | ANI appealed; a Division Bench issued notice |
| 5 December 2026 | Next hearing listed |

The point for leaders is not who will win. The point is that the legal answer can remain open while your organisation is already deploying AI. Governance cannot wait for complete legal certainty.

## Questions for your next review

1. For your main AI use case, are you the provider, the deployer, or both? Who in the room is sure?
2. Which of your AI uses touch personal data and will fall under DPDP duties by May 2027?
3. Which lever moves your organisation fastest today: law, standards, a key customer's contract, or the board?
4. If a regulator asked for logs of what your system did, could you produce them?

## What goes wrong

- Waiting for a specific AI law before setting internal controls.
- Assuming a vendor contract moves deployer duties away.
- Rebranding or substantially modifying a vendor's high-risk system without checking Article 25 exposure.
- Treating a voluntary standard or guideline as optional when a major customer has made it contractual.
- Reading a framework as a checklist instead of asking what evidence it produces.

## One-line summary

Law, guidance, standards, and incentives each cover part of the problem, so deployers must govern the gaps inside the organisation.

## Key terms

- **Provider** — An organisation that develops an AI system or places it on the market under its own name.
- **Deployer** — An organisation that uses an AI system under its own authority.
- **Data Fiduciary** — Under India's DPDP Act, the organisation that determines the purpose and means of processing personal data.
- **AI management system** — A structured set of processes for governing AI, such as ISO/IEC 42001.
- **AI RMF** — The NIST AI Risk Management Framework, with a GenAI Profile (NIST AI 600-1).
