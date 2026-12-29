---
title: "The Five Essential Controls: Hallucination, Cost, and Documentation"
description: "Manage wrong answers in proportion to the stakes, put a hard stop on AI spend, and keep a one-page record that makes the system answerable."
---

The first two controls protect what goes into the system and what it is allowed to do. The remaining three protect what comes out, what it costs, and whether anyone can prove what happened.

| Control | The failure it prevents |
| --- | --- |
| **Hallucination management** | An unverified AI answer becomes a legal, financial, or safety decision |
| **Cost control** | A loop, leaked key, or runaway agent produces an open-ended bill |
| **System documentation** | Nobody can answer who owns the system, what it may do, or how failures are found |

## Control 3: Hallucination management

Hallucination management means treating AI output as a draft that must be verified in proportion to the stakes. The tools are source checks, citation verification, a named human reviewer for consequential outputs, and disclosure that AI was used.

### Case: Supreme Court of India, 2 July 2026

In *Pooja Ramesh Singh v. Jammu & Kashmir Bank* (2026 INSC 668), the Supreme Court of India set aside orders from the NCLT and NCLAT in an insolvency matter. The orders relied on non-existent, AI-generated precedents and on fabricated paragraphs attributed to real judgments.

The Court declared "zero tolerance," held that such a decision "is no decision," and directed the Bar Council of India to frame norms.

The standard is usable far beyond the courtroom: AI may assist, but its output cannot be relied on without human verification.

### Set verification by stakes

Not every output needs the same review. Use a tiered rule.

| Stakes | Examples | Minimum verification | Who reviews |
| --- | --- | --- | --- |
| **Low** | Internal brainstorm, first draft of an agenda | Read before use; no external effect | The person using it |
| **Medium** | Customer communication, internal report | Check facts and links; label AI assistance where useful | Author, with a colleague check where appropriate |
| **High** | Legal, financial, regulatory, safety, or board material | Mandatory source verification for every citation and claim; named reviewer signs off | Named human reviewer |

:::warn
A fabricated citation is easy to miss because it looks exactly like a real one. That is why high-stakes work needs a named reviewer who checks sources, not just someone who reads the prose.
:::

### What to ask

- Which outputs could carry an unverified AI citation today, such as board papers, regulatory filings, or client reports?
- Who is the named human reviewer for high-stakes outputs, and what does their sign-off mean?
- Is AI use disclosed where the audience would reasonably expect to know?

## Control 4: Cost control

Cost control means budgets, quotas, spend caps, anomaly alerts, and loop or timeout limits for AI usage and agents. Each needs a named owner of the bill. It also includes protecting API keys, because a leaked key is an open chequebook.

### Case: the Gemini API bill

In March 2026, Tom's Hardware reported a small Mexican software firm whose account, normally about US$180 a month, ran up US$82,314 in Gemini API charges in 48 hours after a suspected stolen API key. The firm's own account was posted on Reddit. Google initially indicated the charges would stand; the final outcome was not confirmed.

AI costs are usage-based and can spike hundreds of times overnight, especially with agents that retry or loop. Alerts are not caps. Under typical cloud shared-responsibility terms, the customer may be left with the bill.

### Case: the Claude agent running a vending machine

In December 2025, in a public experiment at the Wall Street Journal headquarters, an Anthropic Claude-based agent ran a real vending-machine micro-business. It consistently mispriced items, was susceptible to social engineering from customers asking for discounts and giveaways, and made poor inventory decisions. It lost money.

An agent with a till needs limits on prices, discounts, and spend, plus a named owner. That is a cost control, even though the tool is not an API bill.

### Hard caps beat alerts

```mermaid
flowchart LR
    A[AI usage] --> B[Monitor spend]
    B --> C{Monthly budget reached?}
    C -->|No| A
    C -->|Yes| D[Hard cap stops the system]
    B --> E[Anomaly alert]
    E --> F[Named on-call owner]
    F --> G[Investigate and pause]
```

| Question | Evidence to ask for |
| --- | --- |
| Who owns the AI bill? | Named budget owner and monthly review |
| Is there a hard cap? | Configured spend and quota limits, with the cutoff tested |
| What happens if spend spikes? | Anomaly alerts routed to a named person or on-call rotation |
| Can a loop run forever? | Retry limits, timeouts, and max-step rules |
| Who can revoke a leaked key? | Key rotation and revocation procedure |

## Control 5: System documentation

System documentation is a concise, maintained record for every significant AI system. It covers the system owner, permitted boundaries and limitations, and how failures and deviations are detected. The template is the one-page system record.

### Case: the NYC MyCity business chatbot

The Markup reported in March 2024 that New York City's official AI chatbot told businesses they could reject housing vouchers and take workers' tips. Both are illegal. The chatbot's answers varied across users and languages, and there was no way for an average user to spot false answers, even with a disclaimer.

The city kept the chatbot online for weeks after public reports. The Markup later reported that the new mayoral administration would shut it down in January 2026.

Nobody had written down what the chatbot must never advise on, or how errors would be caught. That is the documentation gap.

:::key
The record is the minimum evidence that makes a system trustworthy, because an outsider can check it. Keep it to one page. If it needs ten pages, the system's boundaries are not clear enough.
:::

## Questions for your next review

1. Which of your outputs could carry an unverified AI citation today?
2. Who owns the AI bill, and is there a hard cap or only an alert?
3. Could you produce a one-page record for your most important AI system by Friday? Who would write it?
4. For your main AI system, what is the answer to "what must it never do or advise on?"

## What goes wrong

- Copying an AI citation into a high-stakes document without checking that the source exists.
- Treating spending alerts as a cap on spend.
- Putting an AI agent near money or discounts without limits and a named owner.
- Leaving a chatbot online after a public report because nobody owns the decision to stop it.
- Writing a "documentation" page nobody reviews after a model or vendor change.

## One-line summary

Treat AI output as a draft verified in proportion to stakes, cap AI spend with hard limits, and keep a one-page record so the system stays answerable.

## Key terms

- **Hallucination** — A confident AI output that is false, including invented citations or facts.
- **Hard cap** — A system-enforced spending limit that blocks further use when reached.
- **Anomaly alert** — A notification triggered when usage or cost departs sharply from the normal pattern.
- **System record** — A one-page maintained summary of an AI system's owner, boundaries, and failure detection.
- **Disclosure** — Telling users or readers that AI was used to produce an output.
