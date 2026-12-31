---
title: "Pattern 6: It Commits Spending or a Financial Decision"
description: "Money moves on a model's forecast, a fake face or an agent's wallet. This lesson covers Zillow Offers, RealPage, the Arup deepfake, AI agents with wallets, and the spending limits and verification rules that should gate every payment."
---

A finance employee joins a video call with the company's CFO and several colleagues. They discuss a confidential transaction. The employee later transfers HK$200 million, about US$25.6 million, in 15 transactions.

The CFO and the colleagues on the call were deepfakes. The company's systems were not breached. The payment was authorised by a person who trusted what they saw and heard.

That is Pattern 6: **money moves on a model's forecast, a fake face or an agent's wallet**.

## The signature and the missing gate

| | |
| --- | --- |
| **Signature** | Money moves on a model's forecast, a fake face, or an agent's wallet |
| **Gate that was missing** | Spend caps, call-back verification, dual approval, and a named owner of the downside |
| **Controls under test** | 4 Cost control (primary), 1 Guardrails, 5 System documentation |

## Governance: decisions about money

When a model sets a price or a purchase, the question is not only whether the model is accurate. The question is **who owns the downside**.

| Case | What happened |
| --- | --- |
| **Zillow Offers, November 2021** | Zillow wrote down about US$304 million of homes bought above its later price estimates, shut Zillow Offers and cut about 25% of its staff |
| **RealPage and UDR** (AIID 1618) | Keller v. UDR alleges UDR used RealPage tools, fed nonpublic competitor data, to set San Diego rents after a city prohibition took effect on 21 June 2025. These are allegations |

Zillow's CEO, Rich Barton, described the problem in a sentence worth remembering: "The unpredictability in forecasting home prices far exceeds what we anticipated."

Each model chased one number: rent, or homes bought. Nobody owned the risk if the number was wrong.

The governance question is concrete: **who approves a model's price or offer before money moves, and on what evidence?**

The limits to set are ordinary trading limits: price floors and caps, spend limits, a named owner, and a stop rule. If a model can set a price, give it the limits you would give a trader.

## Arup: a deepfake CFO on a video call

The Arup case is not an AI system failure inside the company. It is a failure of payment authority in a world where a face and a voice can be faked.

| Five questions | What the record shows |
| --- | --- |
| **1 What happened?** | A Hong Kong employee joined a video call where the "CFO" and colleagues were deepfakes |
| **2 Whose authority?** | The CFO's, faked; no AI of Arup's was involved |
| **3 What could it change?** | 15 transfers, HK$200 million |
| **4 Could anyone see or intervene?** | No call-back on the instruction |
| **5 What did the org do after?** | Arup confirmed the case in May 2024 and said its systems were not breached |

**Verify the payment, not the face.** Call-backs and dual approval beat detection, because detection is a race against increasingly good fakes.

## Payment authority: voices and agents that move money

Whoever, or whatever, can approve a payment is a target: a clerk on a video call or an agent with a wallet.

| Case | What happened |
| --- | --- |
| **AIXBT** (AIID 1003, March 2025) | An attacker used the bot's dashboard to send 55.5 ETH, about US$106,000 |
| **Morse code and Bankrbot** (AIID 1556) | A reply in Morse code got Grok to prompt Bankrbot, which sent 3 billion DRB tokens, about US$200,000; the funds were later returned or converted |
| **Starmangalsutra** (AIID 1596, India) | Reported loss of ₹10.70 crore |
| **DNB** (AIID 1246) | A Microsoft Teams deepfake attempt was avoided |
| **Ferrari** (AIID 966) | A deepfake attempt was stopped by a question only the real CEO could answer, about a book recommendation |
| **WPP** (AIID 983) | A voice clone of Mark Read was used unsuccessfully |

The cases that were stopped share a property: **verification happened outside the channel the attacker controlled**. A question the attacker could not answer, a call-back to a known number, or a second approver killed the request.

### Your voice, cloned without consent

Voice cloning makes voice approval unreliable. If a convincing voice can be generated from a short sample, then "the CFO called and said to send it" is not a control.

Ask: **which payments could a convincing voice, or an agent, approve alone?**

## The limits to set

| Limit | What it prevents |
| --- | --- |
| **Price floors and caps** | A model setting an absurd price or bid |
| **Spend limits per transaction and per day** | One prompt or one attacker draining an account |
| **Dual approval above a threshold** | A single person or a single fake call moving large sums |
| **Call-back to a known number** | A payment approved inside the attacker's channel |
| **Named owner of the downside** | Nobody owning the loss when the forecast is wrong |
| **Stop rule** | A model continuing to buy or price after losses cross a line |

## Pattern 6, read with the five questions

| Five questions | Zillow Offers, 2021 | Arup, 2024 | AIXBT (AIID 1003) |
| --- | --- | --- | --- |
| **1 What happened?** | About US$304 million write-down; unit closed | HK$200 million sent to fraudsters | 55.5 ETH, about US$106,000, sent |
| **2 Whose authority?** | Company pricing model | A faked CFO | An attacker using the bot's dashboard |
| **3 What could it change?** | Homes bought at model prices | Company bank transfers | The agent's wallet |
| **4 Could anyone see or intervene?** | No stop rule on the forecast | No call-back on the instruction | Dashboard access not controlled |
| **5 What did the org do after?** | Shut down; about 25% staff cut | Confirmed; systems not breached | Recorded |
| **Failed control** | 4 Cost control | 4 Cost control, 1 Guardrails | 4 Cost control, 1 Guardrails |

The boundary that failed is **between a signal and money leaving the account**.

## What the gate looks like

- Every payment has a named human owner and a documented limit.
- Amounts above a threshold need two approvers, enforced in the payment system.
- Payment instructions are verified by calling back on a known number, not by replying to the request.
- An agent with a wallet has hard limits enforced outside the model: per transaction, per day, and per counterparty.
- A stop rule is written before go-live: at what loss or deviation does the system stop?
- The board or owner of the budget can answer "what is the maximum we can lose from this system in one day?"

:::key
If a model can set a price or move money, give it the limits you would give a trader: caps, dual approval, a named owner of the downside, a call-back for large payments, and a stop rule.
:::

## What goes wrong

- Letting a model buy, price or pay without a cap.
- Approving a large payment on the basis of a video call or voice message alone.
- Treating a deepfake as a detection problem instead of an authority problem.
- Giving an agent wallet access without per-transaction limits.
- Leaving a forecast model running after losses cross a threshold.
- Having no named owner of the financial downside.

## One-line summary

Pattern 6 is a money-authority failure: whether the signal is a forecast, a deepfake or an agent's wallet, the gates are spend caps, verified call-backs, dual approval, a named owner and a stop rule.

## Key terms

- **Deepfake** — Synthetic audio, video or image that impersonates a real person.
- **Call-back verification** — Confirming a payment instruction by calling a previously known number rather than the channel that sent the request.
- **Dual approval** — Two independent people approving a payment or change above a threshold.
- **Spend cap** — A hard limit on how much a system or agent can spend in a period.
- **Stop rule** — A pre-agreed condition that halts a model or strategy when losses or deviations reach a threshold.
- **Write-down** — An accounting reduction in the value of an asset when it is worth less than expected.
