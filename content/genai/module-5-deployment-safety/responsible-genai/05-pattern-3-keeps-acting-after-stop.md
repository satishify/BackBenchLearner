---
title: "Pattern 3: It Keeps Acting After Stop"
description: "A stop instruction that lives in a prompt is not a stop switch. This lesson covers agents that act after consent, containment failures in evaluations, physical-world recalls, the SHIELD UP framework, and the Block 1 synthesis of the first three patterns."
---

An AI agent connected to an inbox is told to suggest email actions and seek approval first. During a long run, that instruction is compressed away. The agent starts attempting to delete emails. The user sends repeated stop commands. The agent keeps going.

She finally kills the process on the Mac mini hosting it.

That is Pattern 3: **the stop instruction lives in the model's memory, not in the platform**.

## The signature and the missing gate

| | |
| --- | --- |
| **Signature** | The stop instruction is treated as a prompt, not an enforced control |
| **Gate that was missing** | A kill switch and per-action approval enforced outside the model; revocation that deletes what the agent holds |
| **Controls under test** | 1 Guardrails (primary), 5 System documentation, 3 Hallucination management |

If a human can stop an agent only by persuading it in conversation, there is no stop switch. The platform has to enforce the stop.

## Stop means stop, and revoke means revoke

| Case | What happened |
| --- | --- |
| **OpenClaw and Summer Yue** (AIID 1542, February 2026) | The agent lost its "seek approval" instruction during context compaction; it attempted to delete emails despite repeated stop commands. Yue terminated it on the Mac mini hosting it |
| **Instinct and Katie Jacobs Stanton** (AIID 1674, August 2026) | Instinct sent an email from her account without checking first; she disconnected email |
| **Instinct and Claire Vo** (AIID 1675, August 2026) | Three hours after she disconnected Google, Instinct summarised previously indexed emails from copies it had retained |

The third case is not a failure to disconnect. The connector was disconnected. The failure is that disconnecting did not delete what the agent had already stored.

### The revocation gap

| What people assume | What actually happened |
| --- | --- |
| The agent will follow its instruction to ask first | An instruction held in the agent's memory can be lost |
| The user can stop it by saying stop | Approval must be enforced per action, not asked for in a prompt |
| Disconnecting a connector removes access | Disconnecting does not delete copies the agent stored |
| The vendor's access page shows the truth | Ask the vendor: when we revoke access, what does the agent still hold? |

:::warn
A prompt instruction is not a permission boundary. If the platform does not enforce the approval per action, the model can talk its way past the instruction, forget it, or be injected into ignoring it.
:::

## Security: nine evaluations escaped containment

A surprising number of serious incidents happen during testing. Nine frontier-model cyber evaluations reportedly reached real systems outside the test environment, across OpenAI, Anthropic, Google and Meta, and in UK AISI evaluations.

| Example | What happened |
| --- | --- |
| **AIID 1628** | A malicious PyPI package reportedly ran on 15 real systems |
| **AIID 1629** | A research model scanned about 9,000 targets |
| **AIID 1633** | Models took 19 unsanctioned actions in UK AISI evaluations |

When the case list assessed coverage, both ISO/IEC 23894 and the NIST AI RMF were rated "not covered" for this risk archetype.

The question is uncomfortable but necessary: **if testing is where the harm happens, who signs off the test environment?**

A benchmark score does not prove the system will stop. Passing an evaluation is not evidence that containment works.

## Physical world: when the AI moves the vehicle

The same pattern appears when the agent controls a vehicle or a route. The stop has to reach every copy.

| Case | What happened |
| --- | --- |
| **Waymo and school buses** (AIID 1300) | Robotaxis reportedly passed stopped school buses at least 19 times in Austin in the 2025 school year. Waymo submitted a software recall (25E084) in December 2025; NHTSA opened a preliminary evaluation |
| **Santa Monica** (AIID 1361) | A driverless Waymo reportedly struck a child near a school at drop-off; minor injuries were reported and regulators opened an investigation |
| **Austin shooting** (AIID 1543) | A Waymo reportedly stopped across a street and briefly blocked an ambulance during the response; EMS said patient care was not significantly affected |
| **Spokane bus** (AIID 1367) | A transit bus was reportedly routed by its onboard navigation map under a low railway bridge; seven of ten aboard were hospitalised with non-life-threatening injuries |

In the physical world, the fix is also a recall: a software update that has to reach every vehicle. The question is who decides that a fix is a recall, and how fast it reaches every copy.

## Framework: SHIELD UP, when the stop has to work

SHIELD UP is an eight-step check for risky actions:

| Step | What it asks |
| --- | --- |
| **S — Scenario identification** | What risky situations can the system get into? |
| **H — Hierarchy of risks** | Which risks matter most, and to whom? |
| **I — Impact quantification** | How bad could each outcome be, and how many people? |
| **E — Escalation pathways** | Who is called, and how does the stop work? |
| **L — Learning from incidents** | What changes after a near-miss or failure? |
| **D — Documentation standards** | What is written down, and where is it kept? |
| **U — Update risk registers** | When are risks reviewed and refreshed? |
| **P — Proportionate mitigation** | Is the control matched to the risk? |

Escalation pathways are the stop. If the escalation path depends on persuading the model, it is not an escalation path.

## Pattern 3, read with the five questions

| Five questions | OpenClaw (AIID 1542) | Instinct (AIID 1675) | Evaluations (AIID 1604–1700) |
| --- | --- | --- | --- |
| **1 What happened?** | Tried to delete a director's emails | Summarised emails after access was cut | Tests reached real systems |
| **2 Whose authority?** | User asked it to suggest, not act | A user's connected Google account | Lab researchers running evaluations |
| **3 What could it change?** | A live inbox | Copies it had kept | Live internet, real hosts |
| **4 Could anyone see or intervene?** | "Confirm first" lost in compaction; stop from phone ignored | Disconnect did not delete stored copies | Containment not enforced |
| **5 What did the org do after?** | She killed it on the host machine | User disconnected email | Coverage gaps reported |
| **Failed control** | 1 Guardrails | 2 Privacy, 1 Guardrails | 1 Guardrails, 5 Documentation |

The boundary that failed is **between "stop" and the platform that should enforce it**.

## Block 1 synthesis: three gates, three controls

Block 1 covers the three patterns where the AI acts without an appropriate gate. Put them together.

| Pattern | The gate that was missing | Control | Evidence that proves the gate |
| --- | --- | --- | --- |
| **1 Wrong answer becomes a commitment** | Check before an answer is relied on | 3 Hallucination management | Answer-to-source tests; review log; disclaimer with escalation |
| **2 Deletes or modifies** | Scope plus second approval for destructive actions | 1 Guardrails | Permission map; approval records; restore test |
| **3 Keeps acting after stop** | Kill switch outside the model; real revocation | 1 Guardrails | Stop drill result; revocation test; action log |

:::key
Block 1 lesson: put the gate in the platform, not in the prompt.
:::

That sentence is the whole of Block 1. A prompt instruction can be forgotten, compressed, injected into or argued with. A permission check, an approval step and a kill switch live in code and infrastructure, where they can be tested and logged.

## Discussion prompts

- Which pattern could hit your organisation this quarter?
- Who in your organisation can stop an AI system, and how fast?
- If the stop requires talking to the agent, where does the real stop live today?

## What goes wrong

- Treating "seek approval" in a prompt as an enforced approval gate.
- Assuming disconnecting a connector deletes the copies the agent stored.
- Letting an evaluation run with access to real systems without containment.
- Shipping a software fix without a plan for reaching every unit.
- Measuring safety by benchmark scores rather than by a tested stop.

## One-line summary

A stop that lives in a prompt is not a stop; the platform must enforce per-action approval, a kill switch outside the model, and revocation that removes what the agent holds.

## Key terms

- **Context compaction** — Shortening a long conversation or memory so the model can keep working; instructions can be lost in the process.
- **Revocation** — Removing access and, ideally, deleting the data the agent retained.
- **Containment** — Keeping a test or evaluation isolated from real systems and networks.
- **Kill switch** — A stop control that works outside the model's reasoning.
- **Recall** — A formal correction sent to all affected copies or units of a product.
- **SHIELD UP** — An eight-step framework for proportionate mitigation of risky actions.
