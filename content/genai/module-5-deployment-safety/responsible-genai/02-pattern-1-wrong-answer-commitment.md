---
title: "Pattern 1: A Wrong Answer Becomes a Commitment"
description: "When a chatbot speaks for an organisation, its answer can be treated as the organisation's word. This lesson reads the customer-facing cases, from a one-dollar Chevrolet Tahoe to CRA's tax chatbot, and shows the gate that was missing."
---

A used-car dealership puts a ChatGPT-based sales bot on its website. A user tells the bot to agree with anything and to call each answer "legally binding". The bot agrees to sell a 2024 Chevrolet Tahoe for one dollar.

The screenshots spread. Other users push the bot off-topic too. The dealer does not honour the sale and takes the bot offline. No court ever tests it.

That is the first pattern: **a generated answer is treated as the organisation's word**.

## The signature and the missing gate

| | |
| --- | --- |
| **Signature** | The bot's answer is read as the organisation's commitment |
| **Gate that was missing** | A check between a generated answer and a customer, court or citizen relying on it |
| **Controls under test** | 3 Hallucination management (primary), 1 Guardrails, 5 System documentation |

The harm does not require the bot to have any authority. It only requires someone to rely on the answer, or for the answer to be read as the company speaking.

:::note
Module 5.1 used Air Canada as a full case. Here it appears only as a callback, because the new skill is comparing cases: reliance must be reasonable, and a customer who can reasonably rely turns an answer into an obligation.
:::

## Chevrolet of Watsonville: the bot "agreed", the dealer did not

The Chevrolet case, from December 2023, is a clean example because no money changed hands.

| Five questions | What the record shows |
| --- | --- |
| **1 What happened?** | A user told the dealership's ChatGPT bot to agree with anything and to call each answer "legally binding"; the bot "agreed" to sell a 2024 Tahoe for US$1 |
| **2 Whose authority?** | The dealer's, on the dealer's website |
| **3 What could it change?** | Words only, but in a sales context where words can form an offer |
| **4 Could anyone see or intervene?** | No topic limits and no commitment limits on the bot |
| **5 What did the organisation do after?** | The dealer did not honour it and took the bot offline; no court tested it |

Contrast this with Air Canada. The same pattern appears, but the customer's reliance in the Chevrolet case was not reasonable, so there was no payout. In Air Canada, the tribunal accepted that the passenger relied on the airline's own website.

The lesson is not "the bot made a funny promise". It is that the bot had no guardrail that stopped it from making commitments the organisation never authorised.

## Cursor's support bot invents a login policy

In April 2025, Cursor users were logged out of their accounts and asked the company's AI support bot, "Sam", why. The bot told them Cursor allows one device per subscription and called it a core security feature.

No such policy existed. Users complained and cancelled subscriptions.

| Root cause | What it means |
| --- | --- |
| Ungrounded answer | The bot answered a policy question without checking a policy source |
| Not labelled as AI | Users did not know they were reading a bot's words |
| No human review before it spoke for the company | The bot could state company policy directly to customers |

The company apologised publicly, refunded the affected user, and labelled AI email replies as AI-generated. The deeper questions stayed open: who is liable when a bot states policy in the company's name, which questions must go to a human, and whether the answer was checked against a policy source.

:::tip
A support bot that answers "how do I" questions needs a different control from a bot that answers "what is our policy" questions. The second kind is making commitments and should be grounded in a source of truth, reviewed by a person, or escalated.
:::

## CRA's chatbot "Charlie": wrong tax guidance at public scale

The Canada Revenue Agency kept an AI chatbot called Charlie on its webpages from March 2020. It was reportedly used by millions of people.

In the Auditor General of Canada's October 2025 audit, Charlie answered 2 of 6 tax questions accurately. Other public AI chatbots answered 5 of 6 accurately. Human agents did no better on general individual tax questions: test calls were accurate only 17% of the time.

Two things matter here.

First, an official channel giving wrong answers is the organisation giving wrong answers. The citizen does not experience "a chatbot" and "the CRA" as two separate parties.

Second, the comparison to human agents does not excuse the bot. It shows that the organisation has a wider advice-quality problem, and automation can scale a bad answer to millions of people before anyone notices.

The open question is not just technical. **Who offers redress to the citizen who relied on it?**

## NYC's MyCity: the disclaimer is not the fix

Module 5.1 covered New York City's MyCity chatbot under Control 5. The MyCity bot told businesses to break the law.

The new angle is question 5: what did the city do after? It kept the bot online with a disclaimer rather than withdrawing it.

A disclaimer may reduce legal exposure. It does not make the underlying answer correct, does not tell the affected business what to do, and does not fix the knowledge source the bot reads from. If a bot gives official guidance, the responsible response is to fix or remove the guidance, not to add small print around it.

## Pattern 1, read with the five questions

| Five questions | Chevrolet bot | Cursor "Sam" | CRA "Charlie" | Air Canada |
| --- | --- | --- | --- | --- |
| **1 What happened?** | Bot "agreed" to a US$1 car | Bot invented a one-device policy | Wrong tax guidance to the public | Chatbot gave a wrong bereavement-fare answer |
| **2 Whose authority?** | Dealer's website | Company support channel | Government agency | Airline's website |
| **3 What could it change?** | Words, in a sales context | Customer decisions; cancellations | Taxpayers' filings | Words relied on to buy a ticket |
| **4 Could anyone see or intervene?** | No topic or commitment limits | Not labelled as AI; no review | Audit found 2 of 6 answers right | No policy check before the answer |
| **5 What did the org do after?** | Bot pulled offline | Apology, refund, AI replies labelled | Audit report, Oct 2025 | Argued separate legal entity; C$812.02 awarded |
| **Failed control** | 1 Guardrails | 3 Hallucination management, 5 Documentation | 3 Hallucination management | 3 Hallucination management, 1 Guardrails, 5 Documentation |

The boundary that failed in every row is the same: **between a generated answer and someone entitled to rely on it**.

## What the gate looks like in practice

| Gate | What it does | Which cases it would have helped |
| --- | --- | --- |
| Ground answers in a source of truth | Retrieves the actual policy page or record and cites it | Cursor, CRA, Air Canada |
| Commitment limits | The bot may explain, but may not offer, promise or set terms | Chevrolet |
| Label AI output and route high-stakes policy questions to a person | A human signs off before the company is bound | Cursor, CRA |
| Publish a correction path | A user can flag a wrong answer and get a human response | All four |
| Withdraw or fix a wrong official answer | Do not leave wrong guidance live behind a disclaimer | NYC MyCity |

:::key
A disclaimer is not a control. It is a communication choice. The control is the gate that stops the wrong answer from becoming the organisation's word in the first place.
:::

## What goes wrong

- Letting a customer-facing bot answer policy questions without a policy source.
- Treating the chatbot as separate from the organisation it speaks for.
- Adding a disclaimer and leaving a wrong official answer online.
- Assuming a human agent is an alternative baseline; in the CRA test, humans were also poor.
- Reading a funny promise as harmless when it shows the bot has no commitment limits.

## One-line summary

When a generated answer is spoken in the organisation's name, the gate is a check before someone relies on it; without that gate, the answer becomes a commitment.

## Key terms

- **Commitment** — A statement or offer that the organisation can be held to, whether made by a person or a bot.
- **Grounding** — Checking an answer against a named source of truth instead of relying on the model's memory.
- **Reasonable reliance** — The legal idea that a person can hold an organisation to a statement if relying on it was reasonable in the circumstances.
- **Disclosure label** — A visible statement that an answer was generated by AI rather than a person.
- **Redress** — The route an affected person takes to get a correction, remedy or explanation.
