---
title: "The Older Pattern: Same Gates, Older Technology"
description: "Generative AI is new, but the missing gates are not. This lesson compares six older failures, from Therac-25 and Post Office Horizon to Knight Capital and Boeing 737 MAX, against the six patterns in this chapter."
---

A hospital radiation machine delivers a dose hundreds of times larger than intended. The operator reports an overdose. The manufacturer cannot reproduce the fault, so it treats the report as operator error. The same race condition occurs again, and again, over two years.

The technology was not a language model. The missing gate was the same one we have seen throughout this chapter: a stop that worked, an output that could be challenged, a limit that held.

**The model is new; the missing gate is not.**

## Same gates, older technology

| Case | The automation | The gate that was missing | Today's pattern |
| --- | --- | --- | --- |
| **Therac-25, 1985–87** | Software replaced hardware interlocks in a radiation machine | A race condition; reported overdoses were not reproduced or acted on | 3 Keeps acting, 2 Modifies |
| **Post Office Horizon, 1999–2015** | Branch accounting system presumed "robust" | No route to challenge the output; disclosure failures | 1 Answer becomes a commitment |
| **Knight Capital, 2012** | Equity order router with dead code redeployed | No pre-market order check; 97 error emails were not acted on | 6 Spending, 5 Into production |
| **Robodebt and Dutch benefits, 2015–20** | Automated debt and fraud flags on citizens | The burden was reversed; no meaningful human review | 1 Commitment, 6 Money |
| **Uber Tempe, 2018** | Self-driving test with a human backup | The human backup was the only control | 3 Keeps acting |
| **Boeing 737 MAX MCAS, 2018–19** | Flight-control function on one sensor | Not described to pilots; regulator misled | 2 Modifies, 5 Documentation |

Read the table from left to right. The automation changes. The missing gate does not.

## Therac-25: a race condition and ignored reports

Therac-25, used from 1985 to 1987, replaced hardware interlocks with software. Under a particular sequence of operator input, a race condition could leave the machine in an unsafe state and deliver a large radiation overdose.

Reports of overdoses came in. They were not reproduced and were not acted on as evidence of a software fault. The lesson maps to Pattern 3, because the machine kept acting in an unsafe state, and Pattern 2, because it modified something with physical consequences.

## Post Office Horizon: when the system is presumed right

The UK Post Office Horizon accounting system, supplied by Fujitsu and used from 1999, reported shortfalls in branch accounts. Sub-postmasters were prosecuted based on those figures. The Post Office maintained that Horizon was "robust".

| What happened | What followed |
| --- | --- |
| Sub-postmasters were prosecuted for shortfalls Horizon reported | The High Court found the Post Office's confidence misplaced in 2019 |
| The Post Office defended the system as reliable | The Court of Appeal quashed 39 of 42 appeals in Hamilton in 2021 |
| People had no effective way to challenge the output | The Post Office (Horizon System) Offences Act 2024 quashed qualifying convictions on a blanket basis |
| Disclosure failures obscured the picture | By September 2026, the government counted 611 people with at least one conviction quashed under the Act; a public inquiry and compensation schemes followed |

This is Pattern 1 at its worst: **the output was treated as evidence, and the people affected had no way to challenge it**.

The connection to a chatbot answer is direct. In both cases, a system output was treated as the organisation's authoritative word. In Horizon, that word led to criminal convictions.

## Knight Capital: 45 minutes, one router, US$460 million

On 1 August 2012, Knight Capital's equity order router sent more than 4 million orders to fill 212 customer orders. The firm lost more than US$460 million in about 45 minutes.

| Five questions | What the record shows |
| --- | --- |
| **1 What happened?** | Dead code, left in since 2005, was triggered by a faulty deployment |
| **2 Whose authority?** | The firm's own market access |
| **3 What could it change?** | 397 million shares traded; about US$3.5 billion long and US$3.15 billion short positions |
| **4 Could anyone see or intervene?** | 97 automated error emails before the open; nobody acted |
| **5 What did the org do after?** | SEC's first market-access-rule case; US$12 million penalty in October 2013 |

Replace "router" with "agent" and this is Pattern 6 with Pattern 5's deployment gap. A change reached production without a check, the system acted at machine speed, and the alerts were not read.

## Before chatbots: algorithms that decided about people

The same failure appears in public-sector algorithms that predate generative AI.

| Case | What happened |
| --- | --- |
| **Robodebt, Australia** | Averaged tax data was used to raise welfare debts. About 470,000 debts were wrongly issued and repaid; the government reached a A$1.8 billion settlement in 2021; a Royal Commission reported in 2023 |
| **Dutch childcare benefits** | About 26,000 parents were wrongly accused of fraud; nationality was used as a risk factor. The cabinet resigned in January 2021 |
| **UK A-levels, August 2020** | Ofqual's standardisation algorithm lowered grades; about 39% of teacher-predicted grades were downgraded. The algorithm was withdrawn on 17 August 2020 and teacher grades were used |

The common thread: **nobody could explain one decision to the person it hit, so errors scaled**. An individual could not see the inputs, could not get a reason, and could not effectively challenge the result.

That is a Pattern 1 problem with a Pattern 6 consequence: the output became a commitment, and the cost fell on the person.

## Boeing 737 MAX MCAS: hidden automation and misled overseers

Boeing's 737 MAX crashes, Lion Air 610 in October 2018 and Ethiopian 302 in March 2019, killed 346 people.

MCAS, an automated flight-control function, could push the nose down based on one faulty sensor. The pilots' manuals did not describe it. The regulator was misled about the system.

| What happened | What followed |
| --- | --- |
| MCAS could act on a single sensor without pilots knowing the function | A January 2021 deferred prosecution agreement over conspiracy to defraud the FAA, with more than US$2.5 billion |
| Pilots' manuals did not describe the function | A May 2025 non-prosecution agreement |
| Overseers did not see the automation | A November 2025 judge dismissed the criminal case; families appealed |

This is Pattern 2 with a documentation failure. A hidden automated function changed the aircraft's behaviour, and the people expected to oversee it did not know it existed.

## Exercise: match the old case to the new pattern

Pick one older case and answer the questions.

| Prompt | What to answer |
| --- | --- |
| **Therac-25 or OpenClaw** | What was the stop, and where did it live? |
| **Horizon or Air Canada** | Who could challenge the output? |
| **Knight Capital or AIXBT** | What cap would have held? |
| **Your own organisation** | Which of your systems is "presumed robust" today? |

The purpose of the exercise is not to compare severity. It is to notice that the same gates were missing long before anyone used the word "AI".

## What the older cases add

| Lesson from the older cases | Where you see it again |
| --- | --- |
| A report from an affected person is incident data, not noise | The nurse's objection to the sepsis alert; the Therac-25 overdose reports |
| An output treated as evidence must be challengeable | Post Office Horizon; AI-generated citations |
| Machine-speed action needs a machine-enforced cap | Knight Capital; agent wallets; Zillow Offers |
| Automation the overseers cannot see is not governed | Boeing MCAS; hidden agent permissions |
| Errors scale when no one can explain one decision | Robodebt; Dutch benefits; A-levels |

:::key
The older cases remove the excuse that this is all new. The gates that were missing in 1985, 1999 and 2012 are the same gates missing in the generative AI incidents of 2025 and 2026.
:::

## What goes wrong

- Treating an older failure as irrelevant because it did not involve a language model.
- Assuming a human backup is a control when the human is not told what to watch for.
- Letting a system's output be treated as evidence without a challenge route.
- Deploying code or model changes without a pre-release check.
- Believing errors cannot scale because each individual decision looks reasonable.

## One-line summary

The same missing gates, from Therac-25 and Horizon to Knight Capital and MCAS, show that responsible AI is not a new problem: it is the old problem of authority, limits, oversight and challenge.

## Key terms

- **Race condition** — A software fault where the result depends on the timing of two operations.
- **Presumed robust** — Treating a system's output as reliable without testing or a challenge route.
- **Market-access rule** — A US SEC rule governing firms' access to securities markets.
- **Standardisation algorithm** — An algorithm that adjusts or computes grades or scores at scale.
- **MCAS** — The Maneuvering Characteristics Augmentation System on the Boeing 737 MAX.
- **Royal Commission** — A formal public inquiry in Australia or the UK with powers to compel evidence.
