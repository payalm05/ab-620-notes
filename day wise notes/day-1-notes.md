# AB-620 Study Notes — Day 1

![Exam](https://img.shields.io/badge/Exam-AB--620-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Day](https://img.shields.io/badge/Day-1%20of%203-107C10?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Foundations%20%26%20Workflows-5C2D91?style=flat-square)

## Table of contents

- [1) Day 1 focus](#1-day-1-focus)
- [2) Core exam mindset](#2-core-exam-mindset)
- [3) Harness selection logic](#3-harness-selection-logic)
- [4) Agent design components (what goes where)](#4-agent-design-components-what-goes-where)
- [5) Cost and credits essentials](#5-cost-and-credits-essentials)
- [6) Instruction quality checklist](#6-instruction-quality-checklist)
- [7) Environments, solutions, and ALM](#7-environments-solutions-and-alm)
- [8) Workflow fundamentals introduced on Day 1](#8-workflow-fundamentals-introduced-on-day-1)
- [9) Human-in-the-loop baseline pattern](#9-human-in-the-loop-baseline-pattern)
- [10) Day 1 lab takeaway summary](#10-day-1-lab-takeaway-summary)
- [11) High-value Day 1 revision list](#11-high-value-day-1-revision-list)

## 1) Day 1 focus

Day 1 is about building a strong base in Copilot Studio: selecting the right harness, writing robust instructions, structuring components correctly, and setting up environments and solutions so the agent can evolve safely.

```mermaid
flowchart LR
    A[LP1: Design and configure agents] --> B[Lab 1: Environment + Solution + Agent]
    B --> C[Instructions + Skills + Knowledge]
    C --> D[LP2: Automate with workflows]
    D --> E[Lab 2: Data setup + workflow foundation]
```

[⬆ Back to top](#ab-620-study-notes--day-1)

## 2) Core exam mindset

- Treat an **agent** as a goal-oriented system that can reason, choose tools, and execute steps.
- Treat an **assistant/chatbot** as mainly response-driven.
- In AB-620 questions, first identify whether the scenario needs:
  - open-ended reasoning,
  - deterministic process execution,
  - enterprise grounding,
  - or specialist delegation.

[⬆ Back to top](#ab-620-study-notes--day-1)

## 3) Harness selection logic

| Need | Preferred harness |
|---|---|
| Multi-step reasoning + adaptive behavior | Microsoft Copilot harness |
| Guided, fixed conversation paths | Standard harness |
| External customer conversation workflows | Customer Conversation harness |
| Lightweight internal Q&A in M365 context | Copilot Chat |

Quick exam clue: if the requirement says "decide, adapt, route, recover," prioritize the Microsoft Copilot harness.

[⬆ Back to top](#ab-620-study-notes--day-1)

## 4) Agent design components (what goes where)

| Component | Purpose | Common mistake |
|---|---|---|
| Instructions | Always-on role, tone, scope, boundaries | Cramming procedural logic into instructions |
| Knowledge | Stable reference grounding | Using knowledge for live transactional data |
| Tools | Live retrieval and system actions | Assuming a tool will be selected without a clear description |
| Skills | Reusable on-demand procedures | Using skills for universal behavior rules |
| Workflows | Deterministic, auditable execution | Using workflows for open-ended reasoning |
| Memory | Context continuity and personalization | Storing secrets/PII |

```mermaid
flowchart TB
    U[User request] --> O((Orchestrator))
    O --> I[Instructions]
    O --> K[Knowledge]
    O --> T[Tools]
    O --> S[Skills]
    O --> W[Workflows]
    O --> M[Memory]
```

[⬆ Back to top](#ab-620-study-notes--day-1)

## 5) Cost and credits essentials

- Credits are driven by token usage, tool calls, chain depth, and evaluation activity.
- Preview iterations also consume credits.
- Practical optimization:
  - keep instructions concise,
  - move occasional procedures into skills,
  - rely on targeted knowledge sets,
  - validate with focused test prompts.

[⬆ Back to top](#ab-620-study-notes--day-1)

## 6) Instruction quality checklist

Good instructions explicitly define:

1. Agent identity and audience.
2. In-scope and out-of-scope work.
3. Escalation thresholds and refusal behavior.
4. Data handling constraints (credentials, sensitive details).
5. Response style (structured, concise, source-aware).

[⬆ Back to top](#ab-620-study-notes--day-1)

## 7) Environments, solutions, and ALM

- Build inside a **custom solution** from the beginning.
- Use environment separation (dev/test/prod style) for controlled promotion.
- Important distinction: solution export carries definitions/components, not table data rows.

[⬆ Back to top](#ab-620-study-notes--day-1)

## 8) Workflow fundamentals introduced on Day 1

Use workflows when outcomes must be repeatable and auditable:

- clear input contract,
- explicit output payload,
- optional confirmation before high-impact actions,
- run-history monitoring for failures/waits.

```mermaid
sequenceDiagram
    participant Rep as Support Rep
    participant Agent as Copilot Agent
    participant Flow as Workflow
    participant DV as Dataverse
    Rep->>Agent: Process return for order
    Agent->>Rep: Confirm details
    Rep->>Agent: Confirmed
    Agent->>Flow: Start workflow
    Flow->>DV: Validate + write record
    DV-->>Flow: Status + reference
    Flow-->>Agent: Output payload
    Agent-->>Rep: Return authorization summary
```

[⬆ Back to top](#ab-620-study-notes--day-1)

## 9) Human-in-the-loop baseline pattern

Before any sensitive write action:

1. gather required context,
2. request approval or missing information,
3. branch based on response,
4. only then execute write/update steps.

[⬆ Back to top](#ab-620-study-notes--day-1)

## 10) Day 1 lab takeaway summary

- Lab 1 validates end-to-end setup discipline: environment, solution, agent, instruction model, reusable skill.
- Lab 2 setup stage introduces data prep and workflow scaffolding so later automation has dependable records.

[⬆ Back to top](#ab-620-study-notes--day-1)

## 11) High-value Day 1 revision list

1. Harness choice by scenario language.
2. Component mapping (instruction vs knowledge vs tool vs skill vs workflow).
3. Instruction authoring patterns for safety and escalation.
4. Cost-aware build/testing behavior.
5. ALM foundations: why solutions are mandatory for serious deployments.

<details>
<summary><strong>Rapid revision drill (Day 1)</strong></summary>

- If behavior is always-on, put it in **instructions**.
- If data changes often, use a **tool**, not static knowledge.
- If output must be predictable and auditable, use a **workflow**.
- If process is reusable but not always needed, package it as a **skill**.
</details>
