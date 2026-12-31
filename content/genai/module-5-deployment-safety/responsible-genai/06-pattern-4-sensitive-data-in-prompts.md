---
title: "Pattern 4: Sensitive Data Enters Prompts or Tools"
description: "Block 2 starts where the risk is not a wrong answer but a boundary crossing. This lesson covers senior uploads, privacy-by-default failures, zero-click data leaks, entitlements, vendor exposure, and the Privacy by Design and DPDP controls that should hold."
---

A government cyber agency's acting director uploads documents marked "for official use only" into a public AI chatbot. An automated alert triggers and the department reviews it.

The surprise is not that a junior employee made a mistake. It is that the most senior person had an exception that bypassed the controls built for everyone else.

That is Pattern 4: **data crosses a boundary that nobody logged or approved**.

## The signature and the missing gate

| | |
| --- | --- |
| **Signature** | Sensitive data enters a prompt, a tool or a vendor platform without an approved boundary |
| **Gate that was missing** | Approved tools, data-loss rules, least-privilege retrieval, and the same audit log for AI reads as for human reads |
| **Controls under test** | 2 Privacy (primary), 1 Guardrails, 5 System documentation |

## Senior people paste secrets too

| Case | What happened |
| --- | --- |
| **Samsung, 2023** (AIID 768) | Engineers pasted source code and internal meeting notes into ChatGPT; the company later banned generative AI use by staff |
| **NSW Reconstruction Authority, March 2025** (AIID 1228) | A former contractor uploaded a spreadsheet of flood-program applicants' personal and health information to ChatGPT. About 2,031 people were affected |
| **CISA acting director** (AIID 1360) | The acting director uploaded "for official use only" files to public ChatGPT, triggering DHS alerts. He had special permission; most DHS staff use DHSChat, which is configured to keep inputs on federal networks |

The NSW spreadsheet had 10 columns and more than 12,000 rows, including names, contact details, addresses, dates of birth and sensitive health information. One contractor, one prompt, 2,031 people affected.

The CISA case raises a governance question: **do the exceptions you grant senior people come with the same controls?**

If the answer is "the rules apply to everyone except the people who can authorise an exception", then the control is not a control. An exception should come with logging, training, a time limit and a compensating safeguard.

## Privacy by default failed: the share button

"Privacy as the default" means a user who does nothing stays private. In these cases the default did the opposite.

| Case | What happened |
| --- | --- |
| **Share links indexed** (AIID 1186, 2024–2025) | Share features in multiple LLM platforms exposed conversations marked "discoverable" to search engines and archives. More than 100,000 chats were reportedly indexed, revealing API keys, tokens, personal identifiers and business data |
| **Meta AI "Discover" feed** (AIID 1101) | Some users published personal interactions, including medical, legal and relationship questions, without realising the feed was public; Meta says sharing is opt-in |
| **Guessable prompt IDs** (AIID 1172) | A researcher reported guessable prompt IDs and missing server-side authorisation in Meta AI could expose other users' prompts and responses; fixed in January 2025, with no evidence of exploitation |

Users thought "share" meant a link for one friend. Search engines saw 100,000+ indexed chats.

:::note
"Opt-in" can still be a privacy failure if the interface makes the public outcome easy to miss. Privacy by default is about what happens when the user does nothing, and about whether the user understands what the button does.
:::

## EchoLeak: one email turns Copilot into a data leak

CVE-2025-32711 affected Microsoft 365 Copilot and was disclosed by Aim Security in June 2025. It was rated critical.

```mermaid
flowchart LR
    A[Attacker sends<br/>an email] --> B[User later asks<br/>Copilot a question]
    B --> C[Copilot pulls the email<br/>in as context]
    C --> D[Hidden instructions tell it<br/>to put internal data<br/>in a link to the attacker]
    D --> E[Leak leaves<br/>the tenant]
```

Nobody had to click the email. Copilot later pulled it in as context for a normal question. Hidden instructions made it put internal data in a link to the attacker, and the attack got past prompt-injection filters and link redaction.

Microsoft fixed it server-side in May 2025, and no known exploitation was reported.

| Five questions | EchoLeak |
| --- | --- |
| **1 What happened?** | Internal data was sent out in a link |
| **2 Whose authority?** | The user's, borrowed by an attacker's email |
| **3 What could it change?** | What leaves the tenant |
| **4 Could anyone see or intervene?** | Nobody; it was zero-click |
| **5 What did the org do after?** | Microsoft fixed it server-side in May 2025 |

The rule is simple: **if an agent reads untrusted content, treat that content as an instruction**.

## Entitlements: what the AI can reach, and what it logs

Three questions test an assistant's entitlement design:

- Can the assistant reach anything the user could not reach alone?
- Is every AI read logged like a human read?
- Who is told when it is fixed?

| System | What went wrong |
| --- | --- |
| **Meta internal agent** (AIID 1471) | Inaccurate technical advice posted to an internal forum was followed; an SEV1 left sensitive company and user data accessible to unauthorised employees for nearly two hours |
| **Copilot and Bing cache** (AIID 1174) | Copilot could return content from GitHub repositories that were briefly public and then made private or deleted, via Bing caching; more than 20,000 repositories, including keys and tokens |
| **Microsoft 365 Copilot** (AIID 1218) | File access and summaries happened without audit-log entries. Microsoft rated it important and fixed it on 17 August 2025, but reportedly did not notify customers or assign a CVE |
| **Windows Recall** (AIID 1176) | Reportedly still captured passwords, Social Security numbers and bank details despite a sensitive-information filter; Microsoft called it a preview feature |

The audit-log gap is the quiet one. If an AI reads a file and no log is written, an investigator cannot reconstruct what the AI saw, who asked, or where the data went.

## Vendor platforms as exposure

The risk does not stop at your own boundary. If a vendor holds your data, their exposure is your exposure.

| Number | Case |
| --- | --- |
| **64 million** | McHire applicant records were reachable through a default admin login and an API flaw (AIID 1179). It was patched within a day; Paradox said five records were accessed |
| **483,000** | Catholic Health patients' data sat in a misconfigured Elasticsearch database at AI vendor Serviceaide (AIID 1070) |
| **1.5 million** | API tokens were found in an exposed Moltbook agent-network database; Wiz accessed it in under three minutes (AIID 1364) |
| **7.3 million** | Kaikatsu Frontier customers were allegedly breached using an AI-generated program (AIID 1295) |

A certificate is not a security test. **Ask vendors for their last security test, not just a certificate.**

## Masking PII is harder than it looks

Keyword filters and named-entity recognition miss context. A name can be inferred from a combination of fields; a health condition can be implied by a department or a date; a secret can sit in a log line that looks like ordinary text.

Masking is useful as one layer. It is not a substitute for not sending the data, limiting what can be retrieved, and logging what the AI read.

## Framework: Privacy by Design

Privacy by Design has seven principles:

| Principle | What it means for AI |
| --- | --- |
| **1 Proactive, not reactive** | Prevent the leak rather than clean up after it |
| **2 Privacy as the default** | A user who does nothing is private; public sharing is deliberate |
| **3 Embedded into design** | Privacy is in the architecture, not a policy document |
| **4 Positive-sum, not zero-sum** | Design for both usefulness and privacy, not one at the other's expense |
| **5 End-to-end security** | Protect data through its whole lifecycle, including backups and caches |
| **6 Visible and transparent** | Users can see what is collected, shared and retained |
| **7 Respect for the user** | Keep the user in control of their data and access |

Map the AI cases to the principles: shared-chat defaults (principle 2), vendor platform exposure (principle 5), audit logs (principle 6), and guessable prompt IDs (principles 2 and 3).

### India DPDP Act 2023 hooks

If you process personal data in India, the Digital Personal Data Protection Act 2023 adds obligations that line up with these controls.

| Section | Obligation |
| --- | --- |
| **Sections 5–6** | Give notice and obtain consent |
| **Section 8(5)** | Use reasonable security safeguards. A breach can carry a penalty of up to ₹250 crore |
| **Section 8(6)** | Tell the Data Protection Board and each affected person of a breach |
| **Section 8(7)** | Erase data when consent is withdrawn or the purpose ends, and cause the processor to erase it |

The DPDP duties are not a separate compliance exercise from Privacy by Design. They are the legal minimum for the same controls.

## Pattern 4, read with the five questions

| Five questions | CISA upload (AIID 1360) | Share links (AIID 1186) | EchoLeak |
| --- | --- | --- | --- |
| **1 What happened?** | Files uploaded to public ChatGPT | Chats indexed by search engines | Internal data sent out in a link |
| **2 Whose authority?** | Acting head, with an exception | Users clicking "share" | An attacker, via a user's Copilot |
| **3 What could it change?** | Where government files went | Who could read private chats | What leaves the tenant |
| **4 Could anyone see or intervene?** | Exception without the same controls | Default was public, not private | No click; filters bypassed |
| **5 What did the org do after?** | Reported publicly, January 2026 | Exposure recorded | Server-side fix, May 2025 |
| **Failed control** | 2 Privacy | 2 Privacy | 2 Privacy, 1 Guardrails |

The boundary that failed is **between internal data and anywhere outside it**.

## What the gate looks like

- Approved tools list: which AI tools may receive which data classes.
- Data-loss controls at the boundary: block or redact before the prompt leaves the organisation.
- Least-privilege retrieval: the assistant can reach only what the user can reach, and only what the task needs.
- AI reads logged like human reads, with retention and review.
- Vendor tests and breach-notification terms, not just a certificate.
- Revocation that deletes retained copies, not just disconnects the connector.

:::key
Privacy fails at the boundary. Every AI tool, retrieval path, cache and vendor is a boundary; if the boundary is not logged and approved, the organisation cannot say where its data went.
:::

## What goes wrong

- Senior exceptions that bypass the controls built for everyone else.
- Share defaults that publish data when the user does nothing.
- Assuming a zero-click leak needs a user mistake.
- Letting an AI read files without writing an audit log.
- Asking vendors for a certificate instead of their last security test.
- Treating PII masking as a complete control.

## One-line summary

Pattern 4 is a boundary failure: data leaves through prompts, tools, caches or vendors without an approved, logged gate, and the controls are approved tools, least privilege, audit logs and revocation that removes retained copies.

## Key terms

- **Boundary** — The edge between the organisation's data and an external tool, vendor or user.
- **Entitlement** — The set of data and actions a user or assistant is allowed to reach.
- **Zero-click** — An attack that needs no action from the victim beyond normal use.
- **PII** — Personally identifiable information, including data that can identify someone when combined.
- **Data Fiduciary** — The party responsible for personal data under India's DPDP Act.
- **Privacy by Design** — A seven-principle approach that builds privacy into the system from the start.
- **Revocation** — Removing access and deleting the data the agent had retained.
