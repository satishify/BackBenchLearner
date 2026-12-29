---
title: "Governance as One System"
description: "Data, models, permissions, human oversight, and evidence must be governed together, or a strong policy still fails at the first broad credential."
---

Imagine an organisation with an excellent AI policy. It has a code of ethics, a board committee, and a glossy responsible AI statement. Then a developer pastes a customer list into a public chatbot, or an agent with shared production credentials deletes a table.

The policy existed. The system failed.

Governance is not a layer you add on top of an AI system. It is a property of the whole system, and it only works when every layer is covered.

## The five layers of AI governance

A practical way to inspect governance is to walk five layers and ask one leader question at each.

| Layer | Leader question | Typical gap |
| --- | --- | --- |
| **Data** | What goes in, and what goes out? | Staff paste confidential data; no data-loss rules |
| **Models** | Which model, which version, from whom? | Silent vendor model changes |
| **Tools and permissions** | What can it touch, write, approve, or spend? | Broad, shared credentials |
| **Human oversight** | Where must a human approve? | "Human in the loop" on paper, rubber stamp in practice |
| **Evidence** | Can we prove what it did and why? | No logs, no system record, no named owner |

```mermaid
flowchart TB
    D[Data<br/>what goes in and out]
    M[Models<br/>which version and from whom]
    T[Tools and permissions<br/>what it can touch, write, approve, spend]
    H[Human oversight<br/>where a person must approve]
    E[Evidence<br/>can we prove what it did and why]
    D --> M --> T --> H --> E
    T -.one weak layer breaks the chain.-> D
```

Govern one layer alone and it fails. A strong policy with broad credentials still fails. A perfectly documented model with no human approval still fails. Good permission controls with no logs still fail when you need to investigate.

## Same system, two views

Frameworks use different words for the same underlying control needs. A useful way to reconcile them is to map the system layers to the governance layers.

| System layer | Governance component |
| --- | --- |
| Data | Data |
| Model | Models |
| Pipeline and infrastructure, deployment, interface and integration | Tools and permissions |
| Human-in-the-loop | Human oversight |
| Outcome and governance face | Evidence |

:::note
The labels change between frameworks. The test does not: every layer needs an owner, a limit, and a record.
:::

### The framework cube

Another view places the system layers on one face, and governance, performance, and principles on another. Regulation, standards, and best practice shape the cube from the side.

```mermaid
flowchart TB
    subgraph Cube[AI governance cube]
        direction LR
        subgraph Layers[System layers]
            L1[Data]
            L2[Model]
            L3[Pipeline and infrastructure]
            L4[Outcome]
            L5[Human in the loop]
            L6[Deployment]
            L7[Interface and integration]
        end
        subgraph Faces[Governance faces]
            F1[Governance]
            F2[Performance]
            F3[Principles]
        end
    end
    R[Regulation] --> Cube
    S[Standards] --> Cube
    B[Best practice] --> Cube
```

Whichever picture you use, the conclusion is the same: governance works only when the layers are governed together.

## What accountability for an agent requires

Agentic systems add a harder question: when an AI system takes an action, who is accountable, and what must be true for the organisation to answer?

Five things must be true:

1. **A named business owner** for each agent.
2. **A written statement** of what the agent may do, at which authority tier.
3. **System-enforced permissions and limits** around the agent.
4. **Logs** that tie each action to the agent, its trigger, and any approver.
5. **A tested stop and rollback** that works when needed.

:::key
Instructions are not controls. A sentence in a prompt or a warning in a runbook does not limit what the system can do. Permissions and system-enforced limits do.
:::

## The solution is not a separate policy

Two moves make governance real:

1. **Embed ethics into people, process, and technology.** If responsible AI lives only in a policy document, it disappears when a deadline arrives. It has to show up in approval steps, tool permissions, data rules, and logs.
2. **Keep questioning the existing system and design it to be sustainable.** Ask what could go wrong in the current workflow, and change the design before an incident exposes it.

## Questions for your next review

1. Which of the five layers is weakest in your most important AI system?
2. Can you list every model, prompt, and vendor change made to your production system this year?
3. Which people or roles hold permissions that can write, approve, or spend through an AI system?
4. If an incident happened at 2 a.m., who is paged, and who can stop the system?

## What goes wrong

- Treating a policy document as a control.
- Having broad shared credentials because they make development faster.
- Letting "human in the loop" mean a person clicking approve without enough context or time to object.
- Discovering the model version or vendor change only when something breaks.
- Keeping logs in one team's tool with no named owner and no review cadence.

## One-line summary

AI governance works as a system, not a layer: data, models, permissions, human oversight, and evidence must each have an owner, a limit, and a record.

## Key terms

- **Tools and permissions** — The systems and credentials an AI can use and the actions it is allowed to perform.
- **Human oversight** — A specific approval or review step assigned to a competent person.
- **Evidence layer** — Logs, records, tests, and system documentation that let an organisation prove what happened.
- **Governance cube** — A framework view combining system layers with governance, performance, and principles.
- **System-enforced limit** — A technical restriction that blocks an action regardless of what the instructions say.
