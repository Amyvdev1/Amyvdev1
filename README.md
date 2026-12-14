![Amy Villa — Full-Stack & AI Systems Engineer](assets/profile-header.svg)

<p align="center">
  <a href="https://amy-villa-signal-gallery.vercel.app/"><b>PORTFOLIO</b></a> &nbsp; / &nbsp;
  <a href="https://amy-villa-signal-gallery.vercel.app/recruiter-proof"><b>ENGINEERING EVIDENCE</b></a> &nbsp; / &nbsp;
  <a href="https://medium.com/@amyv.dev"><b>WRITING</b></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/amy-v-5830aa433/"><b>LINKEDIN</b></a> &nbsp; / &nbsp;
  <a href="mailto:amyv.dev@gmail.com"><b>CONTACT</b></a>
</p>

# Amy Villa — Full-Stack & AI Systems Engineer (Python / TypeScript)



I build deterministic full-stack applications, human-in-the-loop (HITL) agentic workflows, and fault-tolerant API integrations. My engineering methodology focuses on replacing fragile AI improvisation with **strict state machines, cryptographic webhook verification, typed schema contracts (Pydantic/Zod), and reproducible test suites (800+ automated tests shipped)**.

## Selected engineering work

<table>
<tr>
<td width="50%" valign="top">

**01 / SYSTEMS & WORKFLOWS**

### [SignalOS](https://github.com/Amyvdev1/signalos-developer-experience-platform)

One investigation connects API contracts, recovery, scoped agent approvals and a persistent evidence trail.

`React` `TypeScript` `Node.js` `SQLite`

[Explore the case study →](https://amy-villa-signal-gallery.vercel.app/projects/signalos-developer-experience-platform)

</td>
<td width="50%" valign="top">

**02 / SECURITY & RELIABILITY**

### [Webhook Trust Lab](https://github.com/Amyvdev1/webhook-trust-lab)

From signed request to safe processing: HMAC verification, replay protection, event identity and atomic rollback.

`Python` `SQLite` `39 deterministic tests`

[Inspect the implementation →](https://github.com/Amyvdev1/webhook-trust-lab)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**03 / SDK & DEVELOPER EXPERIENCE**

### [HookForge SDK](https://github.com/Amyvdev1/hookforge-sdk)

A generated TypeScript SDK with runnable examples, HTTP verification and a developer-experience report.

`TypeScript` `OpenAPI` `SDK documentation`

[Read the DX report →](https://github.com/Amyvdev1/hookforge-sdk/blob/main/report.md)

</td>
<td width="50%" valign="top">

**04 / ASYNCHRONOUS RECOVERY**

### [Olostep Reliability Lab](https://github.com/Amyvdev1/olostep-integration-reliability-lab)

Make polling, pagination, partial results and deliberate recovery inspectable across nine failure scenarios.

`Python` `REST APIs` `Recovery workflows`

[Explore the case study →](https://amy-villa-signal-gallery.vercel.app/projects/olostep-integration-reliability-lab)

</td>
</tr>
</table>

## Recognized AI Product Delivery — Agentplace

**Mia · AMMA Aesthetics | Agent Games: Main Street Edition | December 4–7, 2026**

Built and publicly deployed an AI concierge in the Medspa track during a 72-hour hackathon. Mia compares AMMA Aesthetics' published menu with other Florida clinics, using real public business information and clearly identified test data.

Agentplace CEO and judge **Uladzislau Yanchanka** confirmed that the project met every submission requirement and recommended me for roles involving **AI agents, automation, and product building**.

> “Shipping a complete, public product in 72 hours takes focus, sound judgment about scope, and the ability to turn a real customer problem into something people can actually use. Amy demonstrated all three.”

- [Certificate of completion](credentials/agentplace/Agent_Games_Certificate_AG-MS-084_Amy_Villa.pdf)
- [CEO recommendation letter](credentials/agentplace/Agent_Games_Recommendation_AG-MS-084_Amy_Villa.pdf)
- **Issued:** December 10, 2026 · **Credential/reference:** AG-MS-084 · **Issuer:** Agentplace


---

## Production SaaS Architectures (Private / Commercial)

* **Human-in-the-Loop (HITL) Multi-Agent Operations Platform:** Full-stack orchestration engine (TypeScript, React, Node 24) featuring task runtime recovery, multi-party transaction rooms, pipeline attribution, and strict approval gates. **Verified across 600+ automated web tests and 15 analytics suites.**
* **B2B Commercial Procurement & Document Discrepancy Engine:** Automated multi-document diffing engine comparing supplier quotes, purchase orders, and confirmations across pricing, freight, incoterms, and specifications with confidence scoring. **100% detection of 20 critical discrepancy cases across a 60-pair synthetic benchmark.**
* **Encrypted Bilingual Professional Matching Platform:** Bilingual (EN/ES) matching engine with automated credit-reservation lifecycles, encrypted messaging, RBAC admin queues, and Stripe webhook billing. **Verified via 166 automated unit/integration tests and 26 Playwright E2E browser journeys.**



<details>
<summary><b>Explore the system flow, architecture references and evidence</b></summary>

### Commercial Stealth Architectures — System Flow Overview

```mermaid
flowchart LR
    A[User or webhook input] --> B[Authentication and schema validation]
    B --> C[Deterministic state machine]
    C --> D{Sensitive action?}
    D -->|Yes| E[Human approval queue]
    D -->|No| F[Execution and audit ledger]
    E -->|Approved and scope unchanged| F
    E -->|Blocked or expired| G[Structured fallback and recovery]
```

The diagram summarizes a shared design approach. Provider-specific webhook signatures, human identity, tenant scope and approval consumption are enforced at their respective boundaries.

| Architecture | Engineering focus | Evidence |
|---|---|---|
| HITL Multi-Agent Operations | Scoped approvals, argument binding, recovery and auditability | Public reference tests; private-suite receipt reconciliation pending |
| B2B Document Discrepancy Engine | Provenance-aware comparisons and explicit uncertainty | Historical synthetic benchmark: 60/60 pairs, 20/20 critical findings, zero unsupported critical findings |
| Encrypted Bilingual Matching | Credit lifecycle, role boundaries and encrypted messaging | Historical release gate: 166 tests and 26 browser journeys |

Public architecture showcases expose synthetic contracts and independently authored utilities while retaining commercial implementations privately. 
- [b2b-procurement-discrepancy-benchmark](https://github.com/Amyvdev1/b2b-procurement-discrepancy-benchmark)
- [encrypted-bilingual-matching-architecture](https://github.com/Amyvdev1/encrypted-bilingual-matching-architecture)
- [hitl-agent-operations-architecture](https://github.com/Amyvdev1/hitl-agent-operations-architecture)




</details>

## Featured Engineering Publications & Architectural Deep-Dives (`medium.com/@amyv.dev`)

- **[The Most Important AI Product Feature May Be the Next Action](https://medium.com/@amyv.dev/the-most-important-ai-product-feature-may-be-the-next-action-9705fed201f0)**
  - *Core Thesis:* Why production AI systems and tool-calling agents must emit structured next-action recovery contracts and deterministic state transitions rather than raw text when operations fail.
  - *Linked Proof:* ForgeFlow AI Automation & HITL Multi-Agent Platform
  - [Companion repository: forgeflow-ai-automation](https://github.com/Amyvdev1/forgeflow-ai-automation)
- **[AI Agents Are Becoming Economic Systems](https://medium.com/@amyv.dev/ai-agents-are-becoming-economic-systems-not-just-software-features-1a7f64257dc1)**
  - *Core Thesis:* Designing bounded agency, conversation/credit reservation lifecycles, and mandatory human-in-the-loop (HITL) financial authorization gates in B2B workflows.
  - *Linked Proof:* Encrypted Bilingual Matching Platform (credit reservation lifecycle) & B2B Document Discrepancy Engine
- **[When Completed Is Not Complete](https://medium.com/@amyv.dev/when-completed-is-not-complete-a98fd03f2a27)**
  - *Core Thesis:* Preventing silent downstream data corruption in asynchronous batch APIs when transport-level HTTP 200/"completed" flags mask partial item failures or truncated pagination.
  - *Linked Proof:* olostep-integration-reliability-lab (9 deterministic async failure scenarios)
  - [Companion repository: olostep-integration-reliability-lab](https://github.com/Amyvdev1/olostep-integration-reliability-lab)
- **[A Valid Signature Is Not Replay Protection](https://medium.com/@amyv.dev/a-valid-signature-is-not-replay-protection-5b0bc4b615d2)**
  - *Core Thesis:* Why cryptographic HMAC-SHA256 verification alone is insufficient without signed timestamp tolerance windows, persistent event identity ledgers, and atomic database rollbacks.
  - *Linked Proof:* webhook-trust-lab (39 deterministic security tests)
  - [Companion repository: webhook-trust-lab](https://github.com/Amyvdev1/webhook-trust-lab)
- **[Turning Security Evidence into Developer Action](https://medium.com/@amyv.dev/turning-security-evidence-into-developer-action-bc1733d2bf99)**
  - *Core Thesis:* Bridging the gap between static OpenAPI/security claims and runtime verification using reproducible claim ledgers and explainable contract diagnostics.
  - *Linked Proof:* dx-orbit & hookforge-sdk
  - [Companion repository: dx-orbit](https://github.com/Amyvdev1/dx-orbit)
  - [Companion repository: hookforge-sdk](https://github.com/Amyvdev1/hookforge-sdk)


---

<details>
<summary><b>Explore the complete engineering catalog, writing and implementation notes</b></summary>

### Technical writing · API reliability · Developer education

I build software and write the documentation that makes it usable. My work connects API contracts, SDK behavior, failure recovery, application security, and the decisions developers need to make along the way.

My approach starts with a working example: reproduce the behavior, test the difficult paths, explain the tradeoffs, and give the reader a clear next step. The result is a body of independent projects with source code, tests, technical reports, and walkthroughs you can inspect together.

**[Portfolio](https://amy-villa-signal-gallery.vercel.app/) · [Engineering evidence](https://amy-villa-signal-gallery.vercel.app/recruiter-proof) · [LinkedIn](https://www.linkedin.com/in/amy-v-5830aa433/) · [Medium](https://medium.com/@amyv.dev) · [Contact](mailto:amyv.dev@gmail.com)**

## Start with the evidence

| Explore | The question it answers | Review the work |
| --- | --- | --- |
| **API documentation — HookForge SDK** | Can a developer install, run, and evaluate an SDK from the documentation? | [Quickstart and examples](https://github.com/Amyvdev1/hookforge-sdk#readme) · [Developer-experience report](https://github.com/Amyvdev1/hookforge-sdk/blob/main/report.md) |
| **Security explanation — Webhook Trust Lab** | Why does a valid signature still need freshness, event identity, and a transaction boundary? | [Implementation and tests](https://github.com/Amyvdev1/webhook-trust-lab) · [Case study and video](https://amy-villa-signal-gallery.vercel.app/projects/webhook-trust-lab) |
| **Integration education — Olostep Reliability Lab** | What should an integration do when a batch is partial, interrupted, or uncertain? | [Recovery model](https://github.com/Amyvdev1/olostep-integration-reliability-lab/blob/main/docs/reliability-model.md) · [Case study and video](https://amy-villa-signal-gallery.vercel.app/projects/olostep-integration-reliability-lab) |

For a five-minute review, choose one question, open its walkthrough, then compare the explanation with the implementation and tests. For the broader product architecture, explore SignalOS below.

## Selected writing

- **[Technical Work Is a Form of Translation](https://medium.com/@amyv.dev/technical-work-is-a-form-of-translation-8a54c98bf673)** — moving between code, product, operations, and human judgment.
- **[The Hidden Economics of AI Automation](https://medium.com/@amyv.dev/the-hidden-economics-of-ai-automation-d6b04f46d816)** — examining why faster is not necessarily better.
- **[The Most Important AI Product Feature May Be the Next Action](https://medium.com/@amyv.dev/the-most-important-ai-product-feature-may-be-the-next-action-9705fed201f0)** — making explanations useful at the moment a reader needs to act.

[Read more on Medium →](https://medium.com/@amyv.dev)

## Security and API reliability — six companion articles

Two independent case studies connect code, tests, recorded walkthroughs, and technical writing. Each article is available online and as a designed PDF.

- **[A Valid Signature Is Not Replay Protection](https://amy-villa-signal-gallery.vercel.app/writing/a-valid-signature-is-not-replay-protection/)** — Technical article.
- **[From Signed Request to Safe Processing](https://amy-villa-signal-gallery.vercel.app/writing/from-signed-request-to-safe-processing/)** — Research brief.
- **[Turning Security Evidence into Developer Action](https://amy-villa-signal-gallery.vercel.app/writing/turning-security-evidence-into-developer-action/)** — Editorial practice.
- **[When Completed Is Not Complete](https://amy-villa-signal-gallery.vercel.app/writing/when-completed-is-not-complete/)** — Case study.
- **[Recovery Without Duplicate Work](https://amy-villa-signal-gallery.vercel.app/writing/recovery-without-duplicate-work/)** — Engineering deep dive.
- **[Document the Decision](https://amy-villa-signal-gallery.vercel.app/writing/document-the-decision/)** — Developer education.

## Flagship — SignalOS

**[SignalOS — The Developer Experience Reliability Platform](https://github.com/Amyvdev1/signalos-developer-experience-platform)**

One payment-launch investigation connects contract findings, an outdated quickstart, timeout recovery, duplicate protection, agent approval, policy replay, and an exportable evidence trail.

- Analyze OpenAPI contract gaps and supported breaking changes.
- Reproduce local HTTP failures; retry a committed operation without duplicating it.
- Inspect HMAC verification, replay windows, and synthetic event ordering.
- Require an expiring, argument-and-policy-bound approval before a simulated financial action.
- Preserve investigation history in SQLite and export Markdown, JSON, HTML, or CSV.
- Inspect estimated economics with explicit inputs; unknown costs remain unknown.

**Working local MVP:** React, TypeScript, Node 24, SQLite, 44 behavioral tests, desktop/mobile browser checks, and GitHub Actions. The broader platform is a documented roadmap; the current SDK, documentation, and economics features support the payment scenario.

[Case study and console preview](https://amy-villa-signal-gallery.vercel.app/projects/signalos-developer-experience-platform) · [Architecture](https://github.com/Amyvdev1/signalos-developer-experience-platform/blob/main/docs/architecture.md) · [Engineering article](https://github.com/Amyvdev1/signalos-developer-experience-platform/blob/main/docs/engineering-note.md) · [Verification](https://github.com/Amyvdev1/signalos-developer-experience-platform/actions/workflows/verify.yml)

## Security and integration reliability

**[Webhook Trust Lab](https://github.com/Amyvdev1/webhook-trust-lab)** follows an event from HMAC verification and signed timestamps to persistent event identity and an atomic SQLite-local effect. Inspect 39 deterministic tests, concurrent delivery, rollback, a threat model, and nine recorded scenarios. [Case study and walkthrough](https://amy-villa-signal-gallery.vercel.app/projects/webhook-trust-lab).

**[Olostep Integration Reliability Lab](https://github.com/Amyvdev1/olostep-integration-reliability-lab)** makes asynchronous batches, polling, pagination, partial results, and recovery explainable. Nine offline scenarios accompany a sanitized two-URL live compatibility check. [Case study and walkthrough](https://amy-villa-signal-gallery.vercel.app/projects/olostep-integration-reliability-lab).

Both are independent reference projects. Local security behavior and a bounded live compatibility check do not establish production adoption or exactly-once remote effects.

## AI economics, controls & decision systems

<details>
<summary>Explore five projects on cost, permissions, evidence, and onboarding</summary>

| Project | Purpose | Implementation to inspect |
| --- | --- | --- |
| [AgentLedger](https://github.com/Amyvdev1/agentledger-economics) | AI Agent Economics and Decision Ledger | Model/tool/retry/review cost estimates, persistent events, unknown-cost propagation, human baseline and risk-adjusted value |
| [TrustBoundary](https://github.com/Amyvdev1/trustboundary-agent-controls) | AI Agent Permissions, Policy and Human Approval | Strict tool schemas, role/scope gates, expiring approvals, idempotent execution and policy-aware replay |
| [EvidenceGraph](https://github.com/Amyvdev1/evidencegraph-decision-workspace) | Research Provenance and Decision Support | Source-to-claim links, contradictory evidence, freshness, human decisions and preserved evidence snapshots |
| [WorkflowROI](https://github.com/Amyvdev1/workflowroi-automation-economics) | Automation Economics and Human-in-the-Loop Simulation | Manual/partial/AI-assisted comparison, review and error costs, adoption, break-even and sensitivity analysis |
| [DeveloperJourney Observatory](https://github.com/Amyvdev1/developerjourney-observatory) | Developer Onboarding, Friction and Recovery Analytics | Synthetic journeys, first-success and recovery metrics, privacy validation and documentation comparisons |

These five applications use React, Node 24 and SQLite, with local setup, tests, browser verification, reports, architecture notes and engineering articles. [Explore the collection](https://amy-villa-signal-gallery.vercel.app/recruiter-proof#decision-systems).

</details>

## API & developer tools

<details>
<summary>Explore six API, SDK, and developer-experience projects</summary>

| Project | Purpose | Implementation to inspect |
| --- | --- | --- |
| [DX Orbit](https://github.com/Amyvdev1/dx-orbit) | Developer Experience Intelligence for OpenAPI | Explainable contract findings, integration friction, revision comparison and report export |
| [DevStart](https://github.com/Amyvdev1/devstart) | API Developer Onboarding & Recovery Environment | Authentication, validation, rate limits, failure states and actionable recovery scenarios |
| [HookForge](https://github.com/Amyvdev1/hookforge) | Webhook Reliability & Debugging Workbench | Signatures, retries, duplicate delivery, event ordering, malformed payloads and recovery |
| [ToolTrust](https://github.com/Amyvdev1/tooltrust) | AI Agent Tool Reliability Infrastructure | Tool schemas, permissions, side effects, confirmation, idempotency and replayable simulated execution |
| [SignalDesk](https://github.com/Amyvdev1/signaldesk) | Developer Feedback Intelligence | Structured friction and documentation feedback, prioritization, resolution and issue-draft export |
| [HookForge SDK](https://github.com/Amyvdev1/hookforge-sdk) | TypeScript SDK & Generator Evaluation | MIT SDK generated with Voxgig, setup/examples, generated checks, local HTTP verification and a developer-experience report |

</details>

## Full-stack systems & interface engineering

<details>
<summary>Explore workflow engineering, webhook debugging, and accessible interfaces</summary>

| Project | Focus |
| --- | --- |
| [ForgeFlow AI Automation](https://github.com/Amyvdev1/forgeflow-ai-automation) | React/TypeScript and FastAPI workflows, validated inputs, SQLite run history, visible fallback behavior and human review |
| [MailTrace DX Lab](https://github.com/Amyvdev1/Amyvdev1-mailtrace-dx-lab) | Signed webhooks, retries, idempotency, event ordering and developer-facing failure investigation |
| [ClearRoute API](https://github.com/Amyvdev1/clearrout-api) | Typed validation, legal workflow transitions, predictable errors, audit events, tests and CI |
| [AccessPath Console](https://github.com/Amyvdev1/accessible-workflow-console) | Keyboard-first workflows, semantic interfaces, visible focus, accessible recovery and accessibility checks |

</details>

## Portfolio & supporting assets

- **[Technical Portfolio / Signal Engine](https://github.com/Amyvdev1/amy-technical-portfolio):** a React/TypeScript review experience connecting project narratives, actual application previews, public source, tests and implementation boundaries. [Visit the website](https://amy-villa-signal-gallery.vercel.app/).
- **[Portfolio Assets](https://github.com/Amyvdev1/amy-villa-portfolio-assets):** the supporting visual asset repository for the portfolio.

## Engineering principles

- Make inputs, state transitions and failure paths explicit.
- Validate before acting; keep permission and approval decisions inspectable.
- Test recovery, malformed requests and duplicates alongside the happy path.
- Keep measured behavior, estimates, assumptions and synthetic fixtures distinguishable.
- Document what runs today and what production operation would still require.

**Working stack:** TypeScript · React · Node.js · Python · FastAPI · Pydantic · Zod · REST/OpenAPI · JSON Schema · SQLite · pytest · Vitest · Playwright · Docker · GitHub Actions

**Evidence boundary:** These are independent engineering projects. Simulated payments, agent execution, feedback and onboarding sessions are labelled. Forecasts are not measured savings; tests and local verification do not imply production adoption, scale, authenticated security or customer outcomes. Each repository documents its own implemented scope and limitations.

</details>

## Working stack

`Python` `TypeScript` `React` `Next.js` `Node.js` `FastAPI` `Pydantic` `Zod` `PostgreSQL` `SQLite` `Playwright` `Vitest` `Pytest` `Docker` `GitHub Actions`

**Have a workflow, API or AI product to build?** [Explore my work](https://amy-villa-signal-gallery.vercel.app/) · [Start a conversation](mailto:amyv.dev@gmail.com)
