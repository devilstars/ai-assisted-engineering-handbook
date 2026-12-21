---
title: "Scaling to agent teams — AI-DLC"
tags:
  - ai-engineering
  - agent-teams
  - ai-dlc
  - spec-driven-development
  - orchestration
last_verified: 2026-12-09
---

# AI-DLC

[Learning roadmap](../../ROADMAP.md)

AI-Driven Development Life Cycle (AI-DLC) is a software development methodology in which AI actively coordinates and performs work throughout the development lifecycle, while humans retain authority over important decisions. It matters because making individual coding tasks faster does not necessarily make the entire engineering process faster: requirements, coordination, integration, verification and release can become the new bottlenecks.

Raja SP introduced the methodology at AWS on July 31, 2025, in [AI-Driven Development Life Cycle: Reimagining Software Engineering](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/). Its central proposal is to redesign the development process around AI capabilities instead of simply adding a coding assistant to an existing human-driven process.

## The mental model: from coding assistance to software delivery

Consider three approaches:

| Approach | Who coordinates the work? | Who makes decisions? |
| --- | --- | --- |
| AI-assisted development | The engineer directs individual tasks | The engineer |
| Highly autonomous development | AI independently pursues a broad goal | AI makes many decisions within its delegated authority |
| AI-DLC | AI actively drives a structured lifecycle | Humans retain critical decisions; AI handles delegated execution |

These are useful conceptual models, not a standardized autonomy scale. AI-DLC is not synonymous with unrestricted autonomy. Its aim is to move more planning, execution and coordination work to AI while making important decisions and verification explicit.

You can already use Codex, Claude Code, AGENTS.md, specifications, worktrees, CI and automated reviews without using AI-DLC. The distinctive idea is to connect these mechanisms into a coherent process from intent to operational software.

## Example: a Content Library feature

Imagine a Symfony API, TypeScript SDK, Nuxt frontend and shared component library. The product goal is to let users browse educational content, filter by category and bookmark items.

Without AI-DLC, the lead developer typically clarifies the request, proposes the architecture, creates tasks, delegates them, tracks dependencies and organizes integration and review. Agents might write nearly all the code, but the human remains the coordinator of every step.

With an AI-DLC approach, the initial instruction might simply be:

> Implement a Content Library that allows users to browse, filter and bookmark educational content.

Instead of immediately modifying code, the agent analyzes the system, identifies ambiguities, proposes requirements, prepares a plan and asks for decisions. It then uses the agreed artifacts to coordinate implementation and verification.

For example, the agent might ask whether bookmarks are personal or organization-wide. This is a product decision, not an implementation detail it should silently invent. Once the answer is known, the agent can investigate whether existing organization-level permissions support the chosen ownership model, explain the architectural implications and propose alternatives.

After the relevant constraints are agreed, routine implementation decisions can be delegated. The human does not need to approve every method name or file path.

This is an illustrative scenario, not an experiment performed on an actual application.

## The original lifecycle

The [2025 AWS introduction](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/) describes three major phases.

| Phase | Purpose | Typical outputs |
| --- | --- | --- |
| Inception | Establish what to build and why | Requirements, stories, constraints, Units of Work |
| Construction | Design, implement and validate the solution | Architecture, domain models, code, tests, verification evidence |
| Operations | Prepare and operate the delivered solution | Deployment plans, infrastructure changes and operational checks |

### Inception

AI helps translate a broad business intention into actionable requirements. It investigates the existing system, identifies inconsistencies and missing decisions, and proposes a decomposition.

For Content Library, this could include visibility rules, pagination, bookmark ownership, API compatibility and acceptance criteria. Product and engineering stakeholders resolve meaningful uncertainties before the affected implementation begins.

AWS calls the collaborative elaboration of requirements **Mob Elaboration**: relevant people participate in refining the AI's questions and proposals together. It is not necessarily a group of AI agents.

### Construction

AI uses the agreed context to propose technical designs, implement changes and verify results. AWS describes collaborative technical decision-making during this phase as **Mob Construction**.

For our example, agents might implement the Symfony API, generate SDK types, prepare UI components and integrate the frontend. The exact allocation depends on contracts and dependencies, not merely the number of available agents.

A useful checkpoint includes evidence that the implementation satisfies acceptance criteria, not just a summary saying work is complete.

### Operations

The accumulated context informs deployment preparation and operational verification. In the example, this could include migration compatibility, CI checks, release ordering, smoke tests and rollback considerations.

AI may prepare these artifacts and perform authorized checks. Approval of a high-risk production deployment or an irreversible migration remains an explicit responsibility, not an automatic consequence of finishing the coding phase.

The phases are connected by persistent context. A requirement established during Inception should remain available when writing tests or reviewing deployment risks.

## The recurring AI-driven loop

The same basic interaction recurs throughout the lifecycle:

1. AI examines the available context.
2. AI proposes a plan and identifies unresolved questions.
3. Humans clarify constraints and approve significant decisions.
4. AI performs the approved work.
5. The result is checked against relevant requirements and constraints.
6. Findings are resolved, accepted as explicit risks by an authorized person, or returned for revision.
7. The workflow proceeds when its conditions are satisfied.

This is a feedback loop, not a single prompt followed by a large code dump. It is also not a waterfall requirement: discoveries can invalidate earlier decisions and require revisiting them.

The challenge is choosing meaningful control points. If an agent blocks on every low-risk implementation preference, human approval becomes a bottleneck. If it never blocks, it can silently change product behavior or cross architectural boundaries.

## Units of Work and Bolts

A **Unit of Work** is a coherent, scoped part of the solution that can be designed, implemented and verified with defined inputs, outputs and dependencies.

A **Bolt** is a short delivery iteration. The original methodology positions Bolts as shorter cycles than traditional sprints, often measured in hours or days. The current [Construction stage reference](https://awslabs.github.io/aidlc-workflows/reference/04-stages/construction/) distinguishes the planned delivery grouping of Units from the dependency graph used to determine runtime execution order.

A Unit is a piece of work; a Bolt is a delivery grouping or cycle. Neither term by itself guarantees independent parallel execution.

For example:

| Unit | Input | Output | Dependency |
| --- | --- | --- | --- |
| Symfony API | Approved behavior and API contract | Working endpoint and API tests | Contract |
| TypeScript SDK | Approved API contract | Compatible client and types | Contract |
| Shared UI | Approved UX and component interfaces | Components and component tests | UI requirements |
| Nuxt integration | SDK and UI interfaces | Integrated feature | SDK and UI |
| End-to-end verification | Integrated implementation | Evidence of actual behavior | API and frontend |

The API, SDK and UI work may overlap once shared interfaces are stable. Integration may begin against mocks, but final verification needs the real components. If a contract changes, affected Units must be notified and revalidated.

A useful engineering rule is to decompose ownership and dependencies before introducing concurrency. Separate Git worktrees prevent file collisions but cannot prevent incompatible semantics.

## Scaling to agent teams

AI-DLC is usable with one agent. Multiple agents are an execution option, not a defining requirement.

It connects concepts from the broader AI engineering curriculum:

| Concept | Contribution to AI-DLC |
| --- | --- |
| Specification-driven development | Defines intended behavior and constraints |
| Harness engineering | Controls agent execution and workflow transitions |
| Shared memory and versioned artifacts | Preserves decisions across sessions |
| Git worktrees | Isolates concurrent source changes |
| Swarm orchestration | Dispatches dependency-ready work |
| Architectural tests | Checks architectural invariants |
| Quality gates | Constrains advancement based on evidence |
| Audit trails | Connects decisions, changes and checks |

For each delegated Unit, provide its scope, approved inputs, ownership boundaries, acceptance criteria and dependencies. A shared specification gives separate agents a common starting point without requiring them to share every conversation.

The lead still owns cross-cutting decisions and incompatible changes. Parallel agents are not substitutes for stable contracts, integration testing or accountable ownership.

## Methodology versus the AWS implementation

The methodology is implementation-independent. You can apply its principles through Git, Markdown, existing coding agents and CI without adopting an AWS-hosted service.

[AI-DLC Workflows](https://github.com/awslabs/aidlc-workflows) is an open-source implementation with a workflow engine and integrations for coding-agent harnesses.

As verified on December 9, 2026, the [latest stable release](https://github.com/awslabs/aidlc-workflows/releases/tag/v2.11.5) was v2.11.5, published November 25, 2026. The current main-branch documentation described five phases, 33 stages, 14 agent personas and 11 profiles. Main may be ahead of the stable release; these counts and capabilities should not automatically be attributed to every installed version.

The expanded lifecycle includes Initialization and Ideation before Inception, Construction and Operation. The repository documents integrations for Claude Code, Codex CLI, Cursor, Kiro, OpenCode and GitHub Copilot. The agent roles do not imply that all personas run as separate concurrent processes.

### Deterministic engine and conductor

The most interesting implementation mechanism is the separation of workflow routing from probabilistic execution. The [Onboarding Guide](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/onboarding.md) describes two responsibilities:

- **Engine:** conventional software that uses recorded state and workflow configuration to decide which step is permitted next.
- **Conductor:** the AI session that executes the assigned work, asks questions, reports outcomes and requests the next step from the engine.

If the workflow requires an approved specification before implementation, a prompt alone is a weak enforcement mechanism. An engine can instead refuse to advance until the appropriate state and inputs exist.

The routing is deterministic; the generated requirements, designs and code are not. A valid state transition does not establish semantic correctness. An approval record may show a decision was made without proving it was a good decision.

This is a concrete example of harness engineering: move enforceable process rules out of probabilistic instructions and into executable controls where practical.

### Persistent artifacts and audit evidence

Current documentation places workflow records under an intent-specific directory:

```text
aidlc/spaces/<space>/intents/<YYMMDD>-<label>/
```

Requirements, decisions, design outputs and audit information survive individual agent sessions. These artifacts can be inspected to understand what was intended and why the implementation took its current form.

Persistent files do not automatically guarantee correct context injection or complete traceability. Keep them current, explicitly relate them to code and verification evidence, and resolve conflicts between old specifications and new decisions.

### Workflow profiles

The implementation adapts the number of stages to the work. The current [Onboarding Guide](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/onboarding.md) gives these examples, excluding the initial setup stages:

| Profile | Stages | Intended use |
| --- | ---: | --- |
| Feature | 30 | Full production feature |
| Express | 7 | Lightweight end-to-end workflow |
| Bugfix | 6 | Known defect |
| PoC | 5 | Feasibility investigation |

These figures describe the documented stage selection, not execution time, token cost or guaranteed quality. Most stages have approval gates; the documentation also describes exceptions and configurable automatic Construction checkpoints.

Select a smaller workflow rather than bypassing controls in the middle of a larger one.

### Parallel execution and multiple human teams

The [Phases and Stages guide](https://awslabs.github.io/aidlc-workflows/guide/04-phases-and-stages/) describes serial Unit-major execution and eligible parallel, stage-major swarm execution. Dependency-ready Units can be grouped into a batch, with isolated worktrees and verification of the resulting batch. The documented workflow requires a committed, reproducible starting point for the protected parallel preparation.

The [Multi-Team Construction guide](https://awslabs.github.io/aidlc-workflows/guide/workshop-mode/) describes a separate model in which multiple people or teams take ownership of Units from an approved plan and integrate through their repositories' normal merge processes. The integration lead verifies the combined solution.

These are different modes: multiple subagents within a coordinated run are not the same as multiple human teams each operating their own agent sessions.

The separate [Collaborative AI-DLC sample](https://github.com/aws-samples/sample-collaborative-ai-dlc/blob/main/docs/getting-started/methodology.md) explores database-backed shared artifacts, structured relationships, collaboration and multi-agent execution. It is a reference implementation, not a mandatory component of AI-DLC Workflows. Its authors identify limitations of simple local Markdown-only workflows; those observations should not be read as proof that all file-backed systems lack parallel execution or enforcement.

## A lightweight way to apply the method

You do not need to install a new engine to experiment with the ideas. For a cross-layer feature, an instruction to Codex or Claude Code could be:

```text
Start with the product intent and inspect the existing repository.

Identify unresolved product and architectural decisions. Ask only
questions that materially affect the solution.

Propose requirements, acceptance criteria and Units of Work with
their dependencies and verification strategy. Do not implement yet.

After approval, execute dependency-ready Units within their agreed
boundaries. Escalate contract changes or unresolved risks.

Keep decisions and verification evidence in the repository.
Report integration results against the approved requirements.
```

This is an illustrative instruction, not a command belonging to the AWS tool. It encourages the AI-DLC interaction pattern but does not enforce it. For stronger guarantees, use workflow state, restricted permissions, independent checks and CI gates.

An optional experiment is to compare this lightweight approach with the official Express profile on a small, reversible feature. Measure elapsed time, human coordination time, token consumption, rework and defects discovered after integration. Avoid treating the number of generated documents or lines of code as a productivity metric.

## Alternatives and adoption decisions

AI-DLC overlaps with Spec Kit, OpenSpec, BMAD, and custom specification-based workflows. The distinction is primarily one of scope and composition rather than exclusive engineering principles. Spec-driven methods can also cover the broader lifecycle, and AI-DLC itself depends on specification-based work.

| Existing situation | Reasonable approach |
| --- | --- |
| Small, well-understood change | Direct agent delegation with existing checks |
| Feature with uncertain requirements | Clarification and specification-driven workflow |
| Complex cross-layer delivery | Consider AI-DLC principles and shared dependency planning |
| Several teams and many dependencies | Consider stronger orchestration, ownership and traceability controls |
| Mature custom workflow already covering these needs | Compare incremental improvements rather than replacing it automatically |

The value of AI-DLC is not in renaming familiar Agile concepts. It is in how they are combined with agent execution, explicit decisions, persistent artifacts and enforceable transitions.

### Failure modes and trade-offs

- **Excessive ceremony:** generating extensive requirements for trivial tasks consumes time and context. Choose a proportionate workflow.
- **Approval fatigue:** frequent low-value questions make the engineer rubber-stamp decisions. Escalate consequential uncertainties and delegate reversible details.
- **False confidence in gates:** tests may be weak and reviewers may share the same mistaken assumption. Use independently meaningful checks against acceptance criteria.
- **Stale or inconsistent artifacts:** agents can implement different versions of the same contract. Maintain authoritative inputs and revalidate dependent work.
- **Parallelization without boundaries:** agents can independently produce correct-looking but incompatible implementations.
- **Verification debt:** rapid generation can overwhelm the team's ability to inspect and integrate results. Limit concurrency to available verification capacity.
- **Tooling churn and cost:** more agent passes, reviews and artifacts increase token consumption and maintenance. Pin a suitable version, examine release notes and evaluate the actual workflow before adopting it broadly.

There is no established universal productivity gain from AI-DLC. AWS describes expected benefits, but the reviewed material does not establish independent comparative superiority over BMAD, Spec Kit or a mature custom process. The official release history also includes preview builds with failed checks; preview capabilities need separate evaluation before production use.

## Key takeaway

AI-DLC changes the unit of optimization from individual coding tasks to the entire software delivery lifecycle. The agent can increasingly coordinate and execute the work, while humans remain responsible for intent, consequential decisions, risk acceptance and the adequacy of verification.

Adopt the mechanisms that solve your actual bottleneck. More agents, more documents and more gates are not inherently better.

## Sources / Further reading

Sources checked December 9, 2026:

- Raja SP, AWS, [AI-Driven Development Life Cycle: Reimagining Software Engineering](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/), July 31, 2025 — original methodology.
- AWS Labs, [AI-DLC Workflows repository](https://github.com/awslabs/aidlc-workflows) and [documentation](https://awslabs.github.io/aidlc-workflows/) — implementation and harness integrations.
- AWS Labs, [v2.11.5 release](https://github.com/awslabs/aidlc-workflows/releases/tag/v2.11.5), November 25, 2026, and [roadmap](https://github.com/awslabs/aidlc-workflows/blob/main/docs/roadmap.md) — stable release context.
- AWS Labs, [Onboarding Guide](https://github.com/awslabs/aidlc-workflows/blob/main/docs/guide/onboarding.md) — engine/conductor separation, profiles, gates and records.
- AWS Labs, [Construction stage reference](https://awslabs.github.io/aidlc-workflows/reference/04-stages/construction/) and [Phases and Stages](https://awslabs.github.io/aidlc-workflows/guide/04-phases-and-stages/) — Units, Bolts and parallel execution.
- AWS Labs, [Multi-Team Construction and Workshop Mode](https://awslabs.github.io/aidlc-workflows/guide/workshop-mode/) — human-team ownership and integration.
- AWS Samples, [Collaborative AI-DLC methodology](https://github.com/aws-samples/sample-collaborative-ai-dlc/blob/main/docs/getting-started/methodology.md) — alternative implementation architecture.

The original white-paper landing page did not expose readable text during research, so the original AWS article and inspected implementation documentation are the primary basis. No workflow was installed or executed during the session.
