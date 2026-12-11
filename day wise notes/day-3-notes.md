# AB-620 Study Notes — Day 3

![Exam](https://img.shields.io/badge/Exam-AB--620-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Day](https://img.shields.io/badge/Day-3%20of%203-107C10?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Evaluate%20Publish%20Monitor-5C2D91?style=flat-square)

## Table of contents

- [1) Day 3 focus](#1-day-3-focus)
- [2) Warm-up discussion highlights](#2-warm-up-discussion-highlights)
- [3) Requirement-to-component recap exercise](#3-requirement-to-component-recap-exercise)
- [4) MCP and external system integration discussion](#4-mcp-and-external-system-integration-discussion)
- [5) Memory, Dataverse, and retention discussion](#5-memory-dataverse-and-retention-discussion)
- [6) Connected agents and specialist delegation](#6-connected-agents-and-specialist-delegation)
- [7) Agent evaluation in Copilot Studio](#7-agent-evaluation-in-copilot-studio)
- [8) Publishing and channel rollout](#8-publishing-and-channel-rollout)
- [9) Governance, security, and admin controls](#9-governance-security-and-admin-controls)
- [10) Certification and skilling discussion](#10-certification-and-skilling-discussion)
- [11) Day 3 lab + action checklist](#11-day-3-lab--action-checklist)

## 1) Day 3 focus

Day 3 focused on finalizing the end-to-end agent lifecycle: recap, advanced Q&A, evaluation strategy, publishing channels, governance controls, and post-course certification/skilling plans.

```mermaid
flowchart LR
    A[Recap + scenario quiz] --> B[MCP/memory architecture Q&A]
    B --> C[Connected agents]
    C --> D[Evaluate agent quality]
    D --> E[Publish to channels]
    E --> F[Monitor + governance]
    F --> G[Certification path + next steps]
```

[⬆ Back to top](#ab-620-study-notes--day-3)

## 2) Warm-up discussion highlights

- Learners called out the initial Copilot Studio learning curve as the biggest challenge.
- Trainer reinforced that **core design concepts** matter more than memorizing UI clicks.
- Lab logistics clarified:
  - lab access window: multi-month validity from key redemption,
  - limited launch count per learner,
  - pause/resume behavior and instance continuity.
- Key takeaway: continue practicing in labs after training to build confidence in flow + tooling.

[⬆ Back to top](#ab-620-study-notes--day-3)

## 3) Requirement-to-component recap exercise

The session ran practical requirement prompts and mapped each to the right Copilot Studio component.

| Requirement style | Primary fit |
|---|---|
| Professional tone, behavioral guardrails, scope boundaries | Instructions |
| Reusable analysis/troubleshooting pattern | Skills |
| Deterministic action chain with explicit branching | Workflow (as a tool) |
| External operational action (ticket/email/update) | Tool + connector/workflow |
| Cross-system standardized tool discovery | MCP server |

Quick rule reinforced during discussion: **“No tool/workflow capability = no action.”**

[⬆ Back to top](#ab-620-study-notes--day-3)

## 4) MCP and external system integration discussion

- MCP was positioned as a standardized interface for exposing many capabilities through a single server contract.
- Strong fit where teams want to avoid many one-off custom integrations.
- For SaaS systems (example discussed in session), the agent can use exposed MCP capabilities while respecting identity and permissions.

```mermaid
flowchart LR
    Agent[Primary Agent] --> MCP[MCP Server]
    MCP --> Cap1[Get ticket status]
    MCP --> Cap2[Update incident]
    MCP --> Cap3[Fetch customer details]
    Cap1 --> Ext[External ITSM/SaaS]
    Cap2 --> Ext
    Cap3 --> Ext
```

[⬆ Back to top](#ab-620-study-notes--day-3)

## 5) Memory, Dataverse, and retention discussion

Discussion emphasized separation of concerns:

1. **Agent memory** is for personalization/context shaping.
2. **Business records** (orders, invoices, lifecycle states) should live in Dataverse or another system of record.
3. Use explicit status/flags and process logic for retention/purge of business records.

Design principle used in discussion: do not overload memory with operational state that needs durable business governance.

[⬆ Back to top](#ab-620-study-notes--day-3)

## 6) Connected agents and specialist delegation

- Primary agent handles broad orchestration.
- Specialist agents handle domain-specific tasks (for example: fulfillment, warehouse, invoice flow, policy deep support).
- Routing quality depends on clear delegation descriptions and non-overlapping responsibilities.

```mermaid
flowchart TB
    U[User] --> P[Primary Support Agent]
    P -->|Operational logistics request| F[Fulfillment Specialist]
    P -->|Policy-heavy HR request| H[HR Specialist]
    P -->|IT ops request| I[IT Specialist]
    F --> W[Workflow + Dataverse updates]
```

[⬆ Back to top](#ab-620-study-notes--day-3)

## 7) Agent evaluation in Copilot Studio

Evaluation was highlighted as a required quality gate before broad rollout.

Core points discussed:

- You can run single-turn or multi-turn conversation evaluations.
- You can import prompts/datasets or generate test conversations.
- Evaluation dimensions include:
  - general quality,
  - content safety,
  - task completion,
  - tool accuracy/selection behavior.
- Failures are useful signals:
  - missing knowledge source,
  - wrong tool selection,
  - out-of-scope handling.

Also reinforced: evaluation runs consume credits and should be planned.

[⬆ Back to top](#ab-620-study-notes--day-3)

## 8) Publishing and channel rollout

Publishing was explained as the step that makes an agent usable outside maker-only preview workflows.

Common rollout pattern:

1. Build and validate in Copilot Studio.
2. Evaluate quality/safety.
3. Publish.
4. Expose through channels (such as Teams/Microsoft 365 surfaces).
5. Share to specific users/groups or broader org scope as needed.

```mermaid
flowchart LR
    A[Build in Studio] --> B[Preview testing]
    B --> C[Evaluation]
    C --> D[Publish]
    D --> E[Teams / M365 channels]
    E --> F[User adoption + monitoring]
```

[⬆ Back to top](#ab-620-study-notes--day-3)

## 9) Governance, security, and admin controls

Session discussion covered governance at multiple levels:

- environment-level controls,
- role-based access,
- connector/plugin allow-lists,
- authentication policy,
- monitoring dashboards (maker + admin views).

Practical governance stack:

| Layer | Control examples |
|---|---|
| Environment | managed environment, security groups, audit settings |
| Identity | Entra-backed auth and role scoping |
| Runtime | allowed tools/connectors/plugins |
| Quality | evaluation + safety checks |
| Operations | usage monitoring, sessions, success rates, cost signals |

[⬆ Back to top](#ab-620-study-notes--day-3)

## 10) Certification and skilling discussion

### Main certification path discussed

1. **AB-900** (foundational AI/business orientation)  
2. **AB-620** (agent builder associate level)  
3. **AB-100** (broader architect-level direction)

Related recommendation mentioned: **AI-102/AI-103 style deeper development track** for broader platform capability.

### Applied Skills vs Certification (important distinction)

| Type | Format | Cost pattern |
|---|---|---|
| Applied Skills | Hands-on task execution in sandbox | Often no-cost |
| Certification exam | Proctored exam format | Paid (org discounts may apply) |

### Additional skilling guidance discussed

- Use Microsoft Learn paths tied to AB-620 modules.
- Use practice tests before scheduling certification.
- Explore role-based skilling playlists (fundamentals -> intermediate -> advanced).
- Keep lab practice active post-training for retention.

[⬆ Back to top](#ab-620-study-notes--day-3)

## 11) Day 3 lab + action checklist

- [ ] Re-run at least one evaluation set with multi-turn scenarios.
- [ ] Validate one out-of-scope case and one missing-knowledge case.
- [ ] Publish and test in at least one user channel.
- [ ] Review monitoring metrics for tool usage and failures.
- [ ] Document connector/auth prerequisites for customer rollout.
- [ ] Create your personal certification timeline (30/60/90-day plan).

<details>
<summary><strong>Rapid revision drill (Day 3)</strong></summary>

- Evaluate before publish.
- Publish before broad user rollout.
- Govern connectors and identity from day one.
- Keep operational state in system-of-record data stores, not memory-only context.
- Use MCP when standardizing multi-tool external integrations.
</details>

[⬆ Back to top](#ab-620-study-notes--day-3)

## AB-620 | Learning resources and useful links

### Course and hands-on learning

- https://learn.microsoft.com/en-us/training/courses/ab-620t00  
  Official course page covering the learning objectives and skills explored during the training.

- https://learn.microsoft.com/en-us/training/paths/create-extend-custom-copilots-microsoft-copilot-studio/  
  Self-paced learning to practice building agents, working with topics, entities, variables, and extending agent capabilities.

- https://aka.ms/esilabs  
  Access the lab environment to complete the practical exercises using the lab credentials and key provided during training.

- https://github.com/payalm05/ab-620-notes  
  Shared GitHub repository for revisiting course notes and supporting materials.

### Technical documentation

- https://learn.microsoft.com/en-us/microsoft-copilot-studio/advanced-connectors  
  Learn how to connect agents to Microsoft and external services using prebuilt and custom connectors.

- https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/  
  Best practices for designing, implementing, securing, and managing agent solutions, including workflows, skills, and MCP.

- https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/add-custom-copilot  
  Reference for integrating Copilot Studio agents with Power Apps. Note that this is a preview-era feature being discontinued for new canvas apps.

### Additional learning and career resources

- https://partner.microsoft.com/en-us/training  
  Partner-focused training, skilling, and certification resources.

- https://learn.microsoft.com/en-us/credentials/  
  Explore Microsoft certifications and credentials to validate your technical knowledge.

- https://learn.microsoft.com/en-us/credentials/applied-skills/  
  Scenario-based credentials that validate practical skills through assessments.

- https://aiskillsnavigator.microsoft.com/  
  Discover AI learning resources and pathways to continue building your skills.

- https://customers.microsoft.com/  
  Explore real-world examples of how organizations use Microsoft solutions to address business challenges.

[⬆ Back to top](#ab-620-study-notes--day-3)

## AB-620 course spotlight and module extracts

### AB-620T00 course snapshot

Source: https://learn.microsoft.com/en-us/training/courses/ab-620t00

- **Course:** Design and build integrated AI agent solutions in Copilot Studio (AB-620T00-A)
- **Level:** Intermediate
- **Duration:** 3 days
- **Primary roles:** Developer, App Maker
- **Focus areas:** production-ready agents, multi-agent solution design, workflow automation, enterprise integration, testing/deployment/monitoring, and ALM
- **Related certification:** Microsoft Certified: AI Agent Builder Associate

### Module extract: Implement ALM for agents in Power Platform

Source: https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/

Key points extracted:

1. Move agents from development to production through a **repeatable, governed ALM path**.
2. Plan and separate **dev/test/prod environments** for controlled lifecycle management.
3. Package agents and dependencies in **custom solutions**.
4. Externalize environment-specific settings with **environment variables** and **connection references**.
5. Use **Power Platform pipelines** and **service principals** for reliable deployment automation.

### Module extract (800 XP): Design a responsible AI strategy for agents in Copilot Studio

Source: https://learn.microsoft.com/en-us/training/modules/design-responsible-ai-strategy-copilot-studio/

Key points extracted:

1. Apply Microsoft responsible AI principles to concrete agent design decisions.
2. Configure **content moderation** for both standard and Microsoft Copilot harnesses.
3. Evaluate model choices for **safety and production readiness** before broad rollout.
4. Design and enforce **guardrails** that keep the agent inside intended scope.
5. Build **transparency practices** so users understand the agent’s behavior and limits.
