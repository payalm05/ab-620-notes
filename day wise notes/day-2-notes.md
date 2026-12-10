# AB-620 Study Notes — Day 2

![Exam](https://img.shields.io/badge/Exam-AB--620-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Day](https://img.shields.io/badge/Day-2%20of%203-107C10?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Integrations%20%26%20Tools-5C2D91?style=flat-square)

## Table of contents

- [1) Day 2 focus](#1-day-2-focus)
- [2) Memory and personalization](#2-memory-and-personalization)
- [3) Workflow execution for business actions](#3-workflow-execution-for-business-actions)
- [4) Approval models to know](#4-approval-models-to-know)
- [5) Integration decision framework](#5-integration-decision-framework)
- [6) Tooling strategy and selection behavior](#6-tooling-strategy-and-selection-behavior)
- [7) MCP essentials](#7-mcp-essentials)
- [8) Dataverse operational basics](#8-dataverse-operational-basics)
- [9) Connected agent architecture](#9-connected-agent-architecture)
- [10) Day 2 lab takeaway summary](#10-day-2-lab-takeaway-summary)
- [11) High-value Day 2 revision list](#11-high-value-day-2-revision-list)

## 1) Day 2 focus

Day 2 shifts from foundations to integration depth: workflows with approvals, enterprise grounding, connector/tool strategy, MCP onboarding, Dataverse operations, and multi-agent routing design.

```mermaid
flowchart LR
    A[Complete Lab 2 workflows] --> B[Add approvals + monitor runs]
    B --> C[Lab 3: Dataverse + Tools + MCP]
    C --> D[Connected agent patterns]
    D --> E[Ready for Day 3 evaluation/publish]
```

[⬆ Back to top](#ab-620-study-notes--day-2)

## 2) Memory and personalization

- Memory can shape responses per user/session context.
- Distinguish:
  - short-term conversational continuity,
  - cross-session remembered preferences (if enabled by design).
- Never use memory for credentials or sensitive personal data.

[⬆ Back to top](#ab-620-study-notes--day-2)

## 3) Workflow execution for business actions

Typical AB-620 pattern for return/refund scenarios:

1. retrieve live order data,
2. validate policy conditions,
3. invoke approval (if threshold rules apply),
4. write authorized result into Dataverse,
5. return reference/status to the rep.

Key exam point: **no update tool/workflow step = no update**, even if instructions ask for it.

```mermaid
flowchart TD
    A[Return request received] --> B[Lookup order data]
    B --> C{Eligible?}
    C -- No --> D[Respond with policy outcome]
    C -- Yes --> E[Request approval]
    E --> F{Approved?}
    F -- No --> G[Notify rejection]
    F -- Yes --> H[Write Dataverse authorization]
    H --> I[Return status + reference]
```

[⬆ Back to top](#ab-620-study-notes--day-2)

## 4) Approval models to know

| Model | Best use case |
|---|---|
| Single approver | Standard low-risk authorization |
| Sequential approvals | Tiered authority (manager -> director -> finance) |
| Parallel approvals | Cross-functional decision needed |
| Request for information | Required data missing before continuation |

Approval placement rule: approvals must occur **before** irreversible writes.

[⬆ Back to top](#ab-620-study-notes--day-2)

## 5) Integration decision framework

| Requirement shape | Best fit |
|---|---|
| Trusted static reference answer | Knowledge |
| Live lookup / operational action | Tool |
| Repeatable, policy-bound multi-step process | Workflow |
| Access to broad standardized internal toolset | MCP server |
| Delegation to domain specialist | Connected agent |
| M365 personal work context grounding | Work IQ |

[⬆ Back to top](#ab-620-study-notes--day-2)

## 6) Tooling strategy and selection behavior

- Tool descriptions control orchestration quality.
- Overlapping descriptions increase wrong-tool calls.
- Descriptions should explicitly state:
  - what the tool does,
  - when to use it,
  - required inputs,
  - expected output.

[⬆ Back to top](#ab-620-study-notes--day-2)

## 7) MCP essentials

- MCP is a standard way to expose tool capabilities to model-driven agents.
- In AB-620 design discussions, MCP is strongest when:
  - many internal services are already exposed through an MCP layer,
  - a unified integration entry point is preferred over many separate connectors.
- Secure and scope access carefully; allow only necessary tools.

```mermaid
flowchart LR
    Agent[Copilot Studio Agent] --> MCP[MCP Server]
    MCP --> T1[Inventory tool]
    MCP --> T2[Ticketing tool]
    MCP --> T3[Knowledge lookup tool]
```

[⬆ Back to top](#ab-620-study-notes--day-2)

## 8) Dataverse operational basics

- Dataverse acts as structured system of record for many lab tasks.
- Read and write are separate capabilities.
- Frequent troubleshooting cause: table exists but sample rows were never imported.

[⬆ Back to top](#ab-620-study-notes--day-2)

## 9) Connected agent architecture

Use specialist agents when one agent becomes overloaded by domain breadth or tool ambiguity.

Routing quality depends on:

1. clear delegation descriptions on connected agents,
2. non-overlapping orchestration guidance in parent instructions,
3. scenario-based testing in Preview/trace views.

[⬆ Back to top](#ab-620-study-notes--day-2)

## 10) Day 2 lab takeaway summary

- Lab 2 completion emphasizes deterministic automation with approvals and monitoring.
- Lab 3 emphasizes grounding and action surfaces: Dataverse tools, connector actions, MCP tools, workflow tools, and routing clarity.

[⬆ Back to top](#ab-620-study-notes--day-2)

## 11) High-value Day 2 revision list

1. Integration pattern selection by business intent.
2. Tool description design for reliable orchestration.
3. Approval sequencing and branch logic.
4. MCP vs connector vs API-tool choice.
5. User auth vs maker auth implications.
6. Connected-agent routing design and testing.

<details>
<summary><strong>Rapid revision drill (Day 2)</strong></summary>

- Live data lookups and actions should be handled by **tools**.
- Policy-bound repeatable tasks should be handled by **workflows**.
- High-impact updates should include **approval before write**.
- Multi-domain complexity should be handled with **connected agents**.
</details>
