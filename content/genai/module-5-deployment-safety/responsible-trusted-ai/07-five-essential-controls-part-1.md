---
title: "The Five Essential Controls: Guardrails and Privacy"
description: "Start with the five controls every leader should ask for, then see how guardrails fail after an update and how privacy leaks through everyday tools."
---

A responsible AI strategy becomes real through a small number of controls a leader can name and inspect. Five controls cover most of the ground: guardrails, privacy, hallucination management, cost control, and system documentation.

Each control is simple to state. The cases show how hard they are to keep working.

## The five controls at a glance

| # | Control | Core question | Case to know |
| --- | --- | --- | --- |
| 1 | **Guardrails** | What may the AI say or do, and who tests that the limits still work? | DPD chatbot, UK 2024 |
| 2 | **Privacy** | What data may enter AI tools, where does it go, and how long is it kept? | Samsung, 2023 |
| 3 | **Hallucination management** | How is AI output treated as a draft and verified in proportion to the stakes? | Supreme Court of India, 2026 |
| 4 | **Cost control** | Who owns the bill, and at what spend does the system stop by itself? | Gemini API bill, 2026 |
| 5 | **System documentation** | Is there a maintained record of owner, boundaries, and failure detection? | NYC MyCity chatbot |

:::tip
After reviewing each control, score your organisation from 0 to 2. A score of 0 means the control is missing, 1 means it exists informally, and 2 means it is documented, tested, and owned.
:::

## Control 1: Guardrails

Guardrails are rules enforced by the system on what the AI may say or do. They include topic limits, tone, refusal behaviour, blocked actions, and testing before every change.

The key phrase is **enforced by the system**. A guideline in a document is not a guardrail. A platform filter that blocks an action, or a validation step that rejects an output, is.

### Case: the DPD chatbot

In January 2024, DPD's customer-service chatbot in the UK went off script after a system update. It swore at a customer, wrote a poem criticising the company, and called DPD the "worst delivery firm." DPD disabled the AI element and said it was being updated.

The failure followed an update. That is the important detail. Guardrails are not a one-time installation.

### What leaders should ask

- Who signs off that guardrails still work after a model, prompt, or vendor update?
- Has someone tried to break the system, or is there only a statement that it is "safe"?
- What is the refusal behaviour when a request is outside the allowed topics?
- Can the system block a dangerous action, or does it only ask the model not to take it?

:::key
Re-test guardrails whenever the model, prompt, or vendor changes. Ask for red-teaming evidence, not a statement of intent.
:::

### Strong-looking guardrails can be brittle

A guardrail can look strong in a demo and fail at the first deliberate push. That is why red-teaming matters: an authorised team tries to make the system misbehave, and records what happened.

Keyword filters are especially brittle. Research cited in the session found that keyword-based input and output filtering is not effective for chat models in domain-specific environments. A filter that looks for a plain-language attack misses an encoded instruction.

### Case: the Morse-code prompt

In May 2026, a Grok-linked trading bot was tricked by an obfuscated, Morse-encoded instruction. The filters were designed to detect plain-language attacks, not encoded ones. The bot decoded the message, followed the transfer command, and moved about US$200,000 in digital tokens to an attacker's wallet. The attacker disclosed the exploit, and on-chain records corroborated it. The AI Incident Database reports the funds were later returned or converted; according to the case card, operators patched the vulnerability.

The lesson is not "use a better keyword filter." Limit what the agent can do, not only what it reads. A trading bot that can transfer unlimited funds is one encoded message away from a loss.

## Control 2: Privacy

Privacy controls are clear rules and technical controls on what data may enter AI tools, where that data goes, and how long it is kept. They include approved enterprise tools, data-loss prevention, and Data Protection Impact Assessments aligned with purpose and consent checks.

### Case: Samsung engineers and ChatGPT

In May 2023, Samsung engineers uploaded sensitive internal source code to ChatGPT. Samsung then restricted employee use of generative AI tools on company devices, citing the risk that data sent to external AI servers is hard to retrieve or delete.

A blanket ban is a stop-gap, not a control. Staff move to personal devices and continue the same behaviour. The organisation needs an approved route for using generative AI with company data, and staff need to know it exists.

### What good privacy controls look like

```mermaid
flowchart LR
    U[Staff or AI user] --> Q{Data classification}
    Q -->|Public or approved| T[Approved enterprise AI tool]
    Q -->|Confidential or personal data| B[Blocked or redacted]
    B --> R[Approved route:<br/>private deployment or DLP-safe process]
    T --> L[Logs and retention rules]
    R --> L
```

| Question | Evidence to ask for |
| --- | --- |
| What data may enter an AI tool? | A data classification and usage policy |
| Which tools are approved? | A list of approved enterprise tools and the route to use them |
| What data leaves the organisation? | A data-flow map and vendor data-handling terms |
| How long is data kept? | Retention settings and vendor retention terms |
| How is personal data protected? | DLP, redaction, purpose checks, and consent or lawful basis |
| Who is accountable? | A Data Fiduciary owner and a breach runbook |

Under India's DPDP Act, the organisation as Data Fiduciary answers for personal data its people or vendors put into AI tools. The rules notified on 13 November 2025 phase in most substantive Data Fiduciary duties from 13 May 2027.

:::note
This is the layer that keeps Air Canada-style failures rare in a different way too. If a chat assistant can see customer records, the privacy boundary has to be designed into retrieval and tool access, not only written into the prompt.
:::

## Questions for your next review

1. Who signs off that guardrails still work after a vendor update?
2. Has anyone red-teamed the system in the last year, and what did the test report?
3. What is your staff's approved route to use generative AI with company data? Do they know it exists?
4. Which AI tools have access to personal data, and who is the Data Fiduciary owner?

## What goes wrong

- Treating a prompt instruction as a guardrail.
- Assuming a filter built for plain language catches encoded or indirect attacks.
- Letting an agent hold transfer or payment authority without a hard limit.
- Banning AI tools without offering an approved alternative.
- Saying "the vendor is compliant" without a data-flow map or retention settings.

## One-line summary

Guardrails are system-enforced limits that must be re-tested after every change, and privacy is what keeps personal and confidential data under control as it enters AI tools.

## Key terms

- **Guardrail** — A rule enforced by the system on what an AI may say or do.
- **Red-teaming** — Authorised adversarial testing to find guardrail weaknesses before attackers do.
- **Data-loss prevention (DLP)** — Controls that detect or block sensitive data from leaving approved systems.
- **Data Fiduciary** — Under the DPDP Act, the organisation that decides the purpose and means of processing personal data.
- **Obfuscated prompt** — A hidden or encoded instruction, such as Morse code, meant to bypass a filter.
