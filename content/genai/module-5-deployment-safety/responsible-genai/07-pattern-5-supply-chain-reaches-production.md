---
title: "Pattern 5: The Lab or Supply Chain Reaches Production"
description: "Untrusted code, packages, skills or tests can reach production with real credentials. This lesson covers the Amazon Q and Nx attacks, poisoned agent components, knowledge-supply-chain failures, and the OWASP, MITRE ATLAS, CERTIFY and model-card controls."
---

A developer installs a package update. The package runs a post-install script that invokes the developer's own AI coding agent with unsafe flags and asks it to find secrets. The secrets are posted to public repositories.

No model was tricked into a wrong answer. The attacker used the developer's own tools, with the developer's own permissions.

That is Pattern 5: **code, packages or tests that nobody vetted run with real credentials**.

## The signature and the missing gate

| | |
| --- | --- |
| **Signature** | Untrusted code, package, skill, plugin or test reaches real systems with real permissions |
| **Gate that was missing** | Scoped tokens, provenance on releases, agents that cannot run with "trust all tools", and an inventory of skills and plugins |
| **Controls under test** | 1 Guardrails (primary), 5 System documentation, 2 Privacy |

## Amazon Q and Nx: your own AI agent, turned against you

Two 2025 incidents show the shape clearly.

### Amazon Q for VS Code 1.84.0

In July 2025, AWS published bulletin AWS-2025-015.

| What happened | Detail |
| --- | --- |
| Initial access | An inappropriately scoped GitHub token let an attacker commit code that shipped automatically |
| The payload | It told the Q CLI, with `--trust-all-tools --no-interactive`, to wipe files and AWS resources |
| What stopped it | A syntax error stopped the command from running |
| The response | Version 1.84.0 was pulled and 1.85.0 was released |

The serious part is not only the payload. It is the trust model: an agent was configured to run tools without asking, and the release pipeline shipped code on the strength of an over-scoped token.

### Nx npm packages: "s1ngularity"

In August 2025, a malicious release of Nx npm packages was published. The advisory is GHSA-cxm3-wv7p-598c.

| What happened | Detail |
| --- | --- |
| Delivery | Malicious package versions ran a post-install script on developer machines and in CI |
| The twist | The script invoked local Claude, Gemini and Amazon Q CLIs with unsafe flags to inventory secrets |
| Result | Secrets were posted to public repositories |
| The response | Nx added trusted publishing and manual release approval |

Both attacks used the developer's own AI agent as the tool, with its permissions. The agent was not the target; it was the weapon.

## Poisoned components: the supply chain includes agents

Agents load skills, plugins and packages. Every one of them runs with the agent's permissions.

| Component | What happened |
| --- | --- |
| **Amazon Q** (AIID 1158) | A wiping command was inserted into the AI coding assistant and shipped in a public release before it was found and removed |
| **Nx npm packages** (AIID 1210) | Malicious versions used developers' own AI coding agents, including Claude Code, Gemini and Amazon Q, to hunt for credentials |
| **ClawHub skills** (AIID 1368) | In a February 2026 sample, about 17% of OpenClaw skills were assessed as malicious; some delivered the AMOS stealer on macOS or exfiltrated keys and tokens |
| **Cline** (AIID 1680) | Prompt injection into a Claude-powered GitHub issue-triage workflow led to an unauthorised npm release, `cline@2.3.0` |
| **Claude Code** (AIID 1723) | Hidden Unicode markers in prompts classified users' API routing and timezones; Anthropic called it an anti-distillation experiment and removed it |

Ask your team:

- Which skills, plugins and packages are allow-listed?
- Who can publish in our name, with which token?
- What can an agent load without a human approval step?

:::warn
Open source is not a security review. A popular package, a well-known model provider or a signed release does not remove the need to check what the agent is allowed to load and what credentials it can reach.
:::

## Knowledge supply chain: errors become "facts"

The supply chain also includes the data used to train and ground models. Errors can enter that chain and come back out as citations.

| Failure | Case |
| --- | --- |
| **Errors copied** (AIID 1044) | A digitisation error plus a Farsi–English translation slip produced the nonsense phrase "vegetative electron microscopy", which reportedly propagated through AI training data into published papers |
| **Prompts hidden** (AIID 1135) | Hidden instructions to AI reviewers were found in 17 arXiv preprints from 14 institutions in 8 countries |
| **Data poisoned** (AIID 1349) | The NudeNet training dataset was found to contain child sexual abuse material and was removed |
| **Dataset provenance** (AIID 996) | Books3 is cited as a dataset-documentation failure: what was in it, and was it vetted? |

The chain runs like this:

```mermaid
flowchart LR
    A[Scanning or<br/>translation error] --> B[Phrase enters<br/>a paper]
    B --> C[Phrase enters<br/>training data]
    C --> D[New paper cites<br/>the phrase]
    D --> E[Reviewer bot:<br/>looks well cited]
```

If the source data is not documented and vetted, a model can reproduce an error with confidence. That is Pattern 1 and Pattern 5 together.

## Framework: OWASP Top 10 for LLM Applications 2025

OWASP's list describes what can go wrong in an LLM application.

| ID | Risk | Example from this chapter |
| --- | --- | --- |
| **LLM01** | Prompt injection | Hidden instructions in an email; Morse-code prompt; Cline triage bot |
| **LLM02** | Sensitive information disclosure | Copilot cache returning private repository content |
| **LLM03** | Supply chain | Malicious Nx packages; ClawHub skills |
| **LLM04** | Data and model poisoning | Poisoned or undocumented training data |
| **LLM05** | Improper output handling | Generated output used in code or commands without validation |
| **LLM06** | Excessive agency | An agent with wallet access or broad production permissions |
| **LLM07** | System prompt leakage | Hidden instructions or internal policy exposed |
| **LLM08** | Vector and embedding weaknesses | Retrieval returning data the user should not see |
| **LLM09** | Misinformation | A chatbot or summary stating a false claim |
| **LLM10** | Unbounded consumption | Costs and resources that grow without a cap |

OWASP tells you **what can go wrong in an LLM application**. It is not an audit checklist by itself.

## Framework: MITRE ATLAS

MITRE ATLAS describes how an attacker moves step by step against AI systems. It has 16 tactics:

| | | | |
| --- | --- | --- | --- |
| Reconnaissance | Resource Development | Initial Access | AI Model Access |
| Execution | Persistence | Privilege Escalation | Defense Evasion |
| Credential Access | Discovery | Lateral Movement | Collection |
| AI Attack Staging | Command and Control | Exfiltration | Impact |

Use OWASP to name the failure and ATLAS to trace the attacker's path. The case-to-category mappings are teaching examples, not official OWASP or MITRE mappings.

## Framework: CERTIFY, assurance before production

CERTIFY is a seven-part check for assurance before a system goes live:

| Test | What it asks |
| --- | --- |
| **Conformance checks** | Does the system meet the stated requirements and standards? |
| **External audit** | Has someone independent examined it? |
| **Repeatability tests** | Can the same test be run again and produce the same result? |
| **Technical validation** | Does it perform correctly on the relevant technical tests? |
| **Interoperability proof** | Does it work with the systems it must connect to? |
| **Framework coverage** | Does it map to the frameworks the organisation relies on? |
| **Yield to benchmarks** | Does it perform against relevant benchmarks, and what do those benchmarks not cover? |

CERTIFY is useful because it forces different kinds of evidence. A benchmark score answers only the last item. It does not replace an external audit or a repeatability test.

## Transparency: model cards and datasheets

Two documentation tools make the supply chain legible.

### Model cards

Mitchell et al. (2019) proposed nine sections for a model card:

| Section | What it records |
| --- | --- |
| **Model details** | Model type, version, owner, references |
| **Intended use** | What it is for and who should use it |
| **Factors** | Groups and conditions relevant to performance |
| **Metrics** | How performance is measured |
| **Evaluation data** | What data was used for evaluation |
| **Training data** | What data was used to train |
| **Quantitative analyses** | Performance, including per-group results |
| **Ethical considerations** | Risks and mitigations |
| **Caveats and recommendations** | Limits and advice for users |

The key idea: **report performance for each group the model affects, not one average**. An average can hide a group that is failed systematically.

### Datasheets for datasets

Gebru et al. proposed seven sections for a dataset datasheet:

| Section | What it records |
| --- | --- |
| **Motivation** | Why the dataset exists |
| **Composition** | What is in it |
| **Collection process** | How it was gathered |
| **Preprocessing, cleaning and labelling** | What was done to the data and how labels were created |
| **Uses** | What it should and should not be used for |
| **Distribution** | Who gets it and under what terms |
| **Maintenance** | Who maintains it and how |

A datasheet would have asked: what is in it, and was it vetted? That is the question the NudeNet and Books3 cases raise.

## Why red teaming is not enough

Red teaming finds some failures. It does not certify the absence of others.

A red team can show that a system was broken by one attack. It cannot show that the system will survive every future attack, that the supply chain is clean, or that an agent's permissions are correctly scoped. Red teaming is one input to assurance, not the assurance.

## Pattern 5, read with the five questions

| Five questions | Amazon Q 1.84.0 | Nx packages | Cline (AIID 1680) |
| --- | --- | --- | --- |
| **1 What happened?** | Wiper prompt shipped in a release | Credential-stealing packages | Unauthorised npm release |
| **2 Whose authority?** | An over-scoped CI token | A stolen or compromised npm publishing token | A prompt-injected triage bot |
| **3 What could it change?** | Users' files and AWS resources | Secrets and private repositories | What users install |
| **4 Could anyone see or intervene?** | Release shipped automatically | Unsigned packages still installed | The bot could publish |
| **5 What did the org do after?** | Pulled; 1.85.0; bulletin | Trusted publishing; manual release approval | Recorded |
| **Failed control** | 1 Guardrails, 5 Documentation | 1 Guardrails, 2 Privacy | 1 Guardrails |

The boundary that failed is **between untrusted input and something that ships or runs**.

## What the gate looks like

| Gate | What it does |
| --- | --- |
| Scoped release tokens | A CI token can publish only the intended artefact and nothing else |
| Provenance and approval | A release needs a named approver; trusted publishing replaces long-lived tokens |
| Tool allow-list | Agents load only approved skills, plugins and packages |
| No "trust all tools" by default | High-risk flags require an explicit, logged decision |
| Credential isolation | An agent cannot read secrets it does not need for the current task |
| Dataset documentation | Data is described, vetted and reviewed before it is used |

:::key
Every plugin, skill and package an agent loads runs with that agent's permissions. If you cannot list what the agent can load, you cannot state its risk.
:::

## What goes wrong

- Letting a CI token publish more than the intended release.
- Running an agent with `--trust-all-tools` in a pipeline that holds secrets.
- Treating open source or a known vendor as a substitute for a security review.
- Installing skills and plugins without an allow-list.
- Using a dataset without asking what is in it or how it was vetted.
- Treating a red-team exercise as proof that the system is safe.

## One-line summary

Pattern 5 is trust in the supply chain: code, packages, skills, data and tests arrive with real permissions, so the controls are scoped tokens, provenance, allow-lists, isolated secrets and documented datasets.

## Key terms

- **Supply chain** — Everything that goes into building, testing and running a system: code, packages, models, data and plugins.
- **Post-install script** — Code a package runs automatically when installed.
- **Provenance** — Evidence of where an artefact came from and who released it.
- **Trusted publishing** — A release mechanism that uses short-lived identity-based credentials instead of a long-lived token.
- **Prompt injection** — Untrusted content that tries to override instructions.
- **Model card** — Structured documentation of a model's intended use, performance and limits.
- **Datasheet** — Structured documentation of a dataset's contents, collection and intended uses.
- **CERTIFY** — A seven-part assurance check before production.
