---
title: "Why Responsible AI Is a Management Issue"
description: "Air Canada's chatbot case shows who answers when AI gets it wrong, and why responsible AI belongs on the management agenda."
---

A customer asks an airline's website chatbot about bereavement fares. The chatbot answers confidently: you can claim the fare retroactively. The customer relies on it, files a claim, and the airline refuses. The case goes to a tribunal.

The chatbot was wrong. The question is who pays for that wrong answer.

## What happened: Moffatt v. Air Canada

In February 2024, a British Columbia Civil Resolution Tribunal decided *Moffatt v. Air Canada* (2024 BCCRT 149).

| What the tribunal saw | What it decided |
| --- | --- |
| Air Canada's website chatbot told Jake Moffatt he could claim a bereavement fare retroactively | That was not the airline's policy |
| Air Canada argued the chatbot was responsible for its own actions | The tribunal rejected this argument |
| The answer was fluent, confident, and wrong | Air Canada was liable for negligent misrepresentation |
| The customer relied on the answer | Air Canada was ordered to pay about C$812 |

The tribunal framed the principle simply:

> It makes no difference whether the information comes from a static page or a chatbot.

:::key
A company cannot put an AI tool in front of customers and then treat its answers as someone else's responsibility.
:::

## Four lessons for leaders

### 1. Fluent is not accurate

The chatbot did not stumble or say "I am not sure." It produced a clear, helpful-sounding answer. Customers cannot easily see the difference between a grounded answer and a confident guess.

### 2. AI carries no liability

An AI system is not a legal person. It cannot be sued, fined, or asked to make the customer whole. Organisations carry those duties.

### 3. The deployer answers

Accountability follows whoever puts the AI in front of customers, not whoever built the model. The model provider, vendor, or integrator may have a contract with you. The customer still deals with you.

### 4. It was a management failure

Nobody owned the answer. Nobody checked it against policy. Nobody was ready to make the customer whole. Those are management gaps, not model bugs.

## Where responsibility rests

Responsibility is a chain, but accountability usually lands at the end where the AI meets the customer.

```mermaid
flowchart LR
    P[Model provider] --> V[Vendor / integrator]
    V --> D[Deploying organisation]
    D --> B[Business owner]
    B --> F[Frontline user]
```

Each link has a job:

| Link | Typical responsibility |
| --- | --- |
| **Model provider** | Builds the base model and publishes its limits |
| **Vendor / integrator** | Packages the model into a product or workflow |
| **Deploying organisation** | Chooses where and how the system is used |
| **Business owner** | Owns the use case, the policy, and the outcome |
| **Frontline user** | Uses the output as instructed and escalates doubts |

Contracts can move work between vendors and deployers. They do not move the customer's expectation away from the organisation that served them.

:::warn
"The vendor owns the model" is not an answer to "who owns the customer's problem?"
:::

## Why governance is needed

Governance is not only about avoiding embarrassment. It serves three outcomes:

```mermaid
flowchart TB
    G[AI Governance] --> R[Limit business risk and liability]
    G --> T[Enhance value and trust for stakeholders]
    G --> P[Protect people and planet]
```

There are four practical reasons AI needs governance:

1. **AI decisions are not always perfect.** Models guess, retrieve the wrong context, or follow the wrong instruction.
2. **AI does not know your priorities.** It needs explicit instructions, limits, and escalation rules.
3. **Embedding morality in machines is complex.** There is no universal reference point for fairness, harm, or local norms.
4. **AI ethics is a socio-technical challenge.** It touches diversity and culture, process and governance, and tooling at the same time.

### Many functions, one outcome

Responsible AI, trustworthy AI, and AI ethics sit inside a wider governance frame. The frame also depends on risk management, quality management, testing and evaluation, explainability, and cybersecurity.

You will see this frame built in the next lesson. The point to hold now is that governance is broader than a policy document. It is how an organisation makes AI safe, useful, and answerable.

## A question to take to your team

Ask your team:

> Where does an AI system already speak for our company to customers, employees, or regulators?

Then ask the harder follow-up:

> If that system made the Air Canada error tomorrow, who would decide whether to honour the answer, and how fast?

If the room goes quiet, the problem is ownership, not technology.

## What goes wrong

- Treating a confident AI answer as a verified answer.
- Assuming the vendor is responsible because the vendor supplied the model.
- Allowing an AI tool to answer policy questions without grounding it in the policy.
- Having no named person who can decide to honour, correct, or escalate an AI answer.
- Treating responsible AI as a compliance slide rather than a management control.

## One-line summary

The organisation that puts AI in front of people owns the outcome, so responsible AI starts with a named owner and a real policy, not a better disclaimer.

## Key terms

- **Deployer** — The organisation that uses an AI system under its own authority.
- **Provider** — The organisation that develops an AI system or markets it under its own name.
- **Negligent misrepresentation** — A false statement made carelessly that someone relies on and suffers loss from.
- **AI governance** — The policies, roles, controls, and evidence used to keep AI use safe, lawful, and accountable.
- **Accountability** — The duty to answer for an outcome and to remedy it when things go wrong.
