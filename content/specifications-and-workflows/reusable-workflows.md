---
title: "Specification-based delivery — Reusable workflows"
tags:
  - ai-engineering
  - specification-driven-development
  - reusable-workflows
  - agent-skills
  - verification
last_verified: 2026-12-02
---

# Reusable workflows

[Learning roadmap](../../ROADMAP.md)

A reusable workflow is a repeatable procedure for delivering a particular class of engineering changes. It defines the expected inputs, stages, outputs, dependencies, transition conditions and verification steps. In specification-based delivery, the reusable part is the process that turns a specification into verified software, not the requirements of any particular feature.

This matters because coding agents otherwise have to reconstruct the development process from each new prompt. Even a capable model may omit an SDK update, skip a compatibility check or declare a feature complete before testing all its acceptance criteria. A reusable workflow makes the expected process explicit and gives engineers a stable place to improve it.

The goal is not to make a language model deterministic. It is to make the process in which a nondeterministic model operates more predictable, observable and controllable.

## The mental model: parameterize the process, not the requirements

Imagine a monorepo containing a Symfony API, a TypeScript SDK and a Nuxt application. Three unrelated features need to be delivered:

- Allow users to add library materials to favorites.
- Filter library materials by category.
- Allow administrators to archive materials.

Each feature has different business rules, permissions and acceptance criteria. However, each may need a similar delivery process: clarify requirements, validate the specification, plan the change, implement the affected backend behavior, update the API contract and SDK where necessary, implement the frontend and verify the result.

Conceptually, this resembles calling a function with different arguments:

```typescript
deliverFeature(favoritesSpec);
deliverFeature(filteringSpec);
deliverFeature(archivingSpec);
```

This is an analogy, not executable code or a claim that software delivery is a pure function. The repository state, agent decisions and verification results also affect execution. The useful abstraction is that the procedure can remain stable while its inputs change.

### Before and after

Without a reusable workflow, an engineer might tell an agent:

> Implement the Library favorites feature according to the specification. Start with the backend, update OpenAPI, update the SDK, implement the frontend and add tests.

For the next feature:

> Implement category filtering. Make sure to update the SDK, add backend tests and check the API contract.

For a third feature, the engineer may forget to mention the SDK. The agent then has to decide whether updating it is part of the task. The problem is not necessarily model quality: the delivery procedure exists in the engineer's head and is only partially transferred into each prompt.

With a reusable workflow, the instructions can instead be:

> Execute the feature-delivery workflow using `docs/specs/library-favorites.md`.

> Execute the feature-delivery workflow using `docs/specs/library-filtering.md`.

The requirements change, but the delivery procedure does not need to be rewritten.

| Concern | Responsibility |
|---|---|
| Specification | Defines what must be implemented, including observable behavior and acceptance criteria. |
| Workflow | Defines how the delivery process is organized. |
| Project rules | Define repository-wide constraints and invariants. |
| Verification | Establishes evidence that the implementation satisfies the requirements. |
| Skill | Packages a reusable procedure so an agent can discover and invoke it. |
| Orchestrator | Optionally controls execution and transitions through program logic. |

A workflow should not silently introduce new product requirements. For example, it can require an authorization check for an affected API endpoint, but it should not invent which roles are allowed to archive library materials. That decision belongs to the specification or an authorized human decision.

## A workflow is a process contract

A useful workflow is more than a checklist. It describes what must be true before work begins, what each stage produces and what happens when something goes wrong.

| Element | Question it answers |
|---|---|
| Trigger | For which class of tasks should this workflow be used? |
| Inputs | What information or artifacts must be available? |
| Stages | What work needs to happen? |
| Outputs | What does each stage produce? |
| Dependencies | Which results are needed by subsequent stages? |
| Gates | What conditions must be met before proceeding? |
| Failure handling | What happens when verification fails or a decision is missing? |
| Completion criteria | What evidence is needed before declaring the task finished? |

Consider the SDK update stage in the example monorepo. Its inputs are the approved requirements, the relevant API contract and existing SDK conventions. The agent inspects the code, changes the appropriate client methods and types, and preserves compatibility where required. Its outputs are the updated SDK and verification evidence. Before dependent frontend implementation proceeds, the relevant type checks, SDK tests and contract consistency checks should pass.

The workflow defines the expected outcome and transition conditions. It does not need to prescribe every class, method, variable or file to be changed. Those are implementation decisions that the agent can make within the approved constraints.

A conceptual full-stack flow looks like this:

```text
Approved specification
        |
Validate requirements and plan affected layers
        |
Implement and verify backend, if affected
        |
Synchronize API contract and SDK, if affected
        |
Implement and verify frontend, if affected
        |
Verify acceptance criteria and report evidence
```

This is one possible ordering, not a universal rule. A contract-first team might update and approve OpenAPI before backend implementation; teams with mocks may implement frontend and backend in parallel. The important property is that dependencies and contract verification are explicit, not that every team adopts the same order.

A gate is meaningful only if its condition is clear. “Check the SDK” is weaker than “run the relevant type checks and SDK tests and establish consistency with the approved API contract.” It is also important to distinguish a gate expressed as an instruction from one enforced by software.

## Start with a repository document

A reusable workflow does not require an orchestration framework. A plain Markdown file is a reasonable starting point when an engineer supervises agent execution.

An illustrative repository layout:

```text
repository/
├── AGENTS.md
├── docs/
│   ├── workflows/
│   │   └── feature-delivery.md
│   └── specs/
│       ├── library-favorites.md
│       └── library-filtering.md
├── backend/
├── sdk/
└── frontend/
```

Example `docs/workflows/feature-delivery.md`:

```markdown
# Feature Delivery Workflow

## Purpose

Deliver approved feature specifications across affected
backend, SDK and frontend layers.

## Input

An approved feature specification.

## Workflow

1. Read the specification and relevant project rules.
2. Identify ambiguities and affected application layers.
3. Produce an implementation plan.
4. Implement backend behavior and tests, if required.
5. Update OpenAPI and SDK, if affected.
6. Implement frontend behavior and tests, if required.
7. Verify implementation against acceptance criteria.

## Transition rules

- Resolve material ambiguities before implementation.
- Establish and verify the API contract before dependent
  frontend integration.
- Do not silently change approved requirements.
- Skip irrelevant stages and explain why.

## Failure handling

Fix verification failures within the approved scope.
If resolution requires a product or architecture decision,
stop and request clarification.

## Completion

Report implemented requirements, verification results,
remaining gaps and unresolved issues.
```

A short routing instruction in `AGENTS.md` can make this procedure discoverable:

```markdown
## Development workflows

For approved feature specifications, follow
`docs/workflows/feature-delivery.md`.

Read the workflow before planning implementation.
```

Keep general project invariants in the relevant project instructions, and task-specific procedures in their own documents. A complete feature-delivery process is unnecessary context for a typo fix or an exploratory question. Loading the detailed procedure only when relevant applies the principle of progressive disclosure.

For Claude Code, make the routing instruction discoverable through its supported project instructions (such as `CLAUDE.md`) or an explicitly invoked skill. Do not assume that every agent automatically discovers the same instruction files.

## Package the workflow as an Agent Skill

An Agent Skill is a way to package reusable instructions along with optional supporting resources and scripts. It can provide a recognizable entry point for a workflow rather than requiring users to remember the location of a Markdown document.

Codex and Claude Code support skills with a `SKILL.md` file. See [OpenAI's skills documentation](https://learn.chatgpt.com/docs/build-skills) and [Claude Code's skills documentation](https://code.claude.com/docs/en/skills).

The repository-level locations discussed in the session are:

```text
# Codex
.agents/skills/feature-delivery/SKILL.md

# Claude Code
.claude/skills/feature-delivery/SKILL.md
```

An illustrative skill can be deliberately small:

```markdown
---
name: feature-delivery
description: >
  Deliver an approved feature specification across affected
  application layers. Do not use for exploratory work or
  trivial bug fixes.
---

# Feature Delivery

Read the feature specification supplied by the user.

Follow the procedure defined in
`docs/workflows/feature-delivery.md`.

Do not modify approved requirements without permission.

Before reporting completion, provide verification evidence
for the acceptance criteria.
```

Example explicit invocation in Codex:

```text
$feature-delivery docs/specs/library-favorites.md
```

Example in Claude Code:

```text
/feature-delivery docs/specs/library-favorites.md
```

These are agent-session inputs, not shell commands. Skill invocation and discovery depend on the installed client and its supported configuration.

Claude Code also documents the following optional frontmatter field for restricting model-initiated activation of a skill:

```yaml
disable-model-invocation: true
```

This is useful when the engineer wants to control when a substantial delivery procedure starts. Do not assume that tool-specific frontmatter extensions are portable between agents.

For a team using both Codex and Claude Code, a practical approach is to keep the canonical procedure in a neutral repository document and maintain small tool-specific skill wrappers. This avoids maintaining two independent copies of the development methodology.

A skill improves discovery, invocation and context loading. It does not automatically make its procedural instructions enforceable. A workflow remains a workflow whether it is invoked through a skill or an ordinary prompt.

## Three levels of process control

The following classification is a practical teaching model, not an official industry standard.

| Level | Implementation | Main trade-off |
|---|---|---|
| Instruction-driven | Markdown procedure interpreted by the coding agent | Minimal setup; compliance depends on the agent. |
| Tool-assisted | Skills, templates, validation scripts and automated checks | Better support and partial enforcement; integration must be maintained. |
| Orchestrated | An external runner controls state, stages, transitions and recovery | Stronger control of execution; greater implementation and maintenance cost. |

### Instructions versus enforced gates

An instruction such as the following is interpreted by a model:

```markdown
Do not proceed until all relevant tests pass.
```

The agent may comply, misunderstand the relevant test scope, misinterpret a failure or incorrectly report success. A script that actually observes the exit status and blocks the next stage is a different mechanism.

```typescript
// Illustrative orchestration pseudocode.
const result = await runTests();

if (result.exitCode !== 0) {
  return { status: 'blocked' };
}

await executeNextStage();
```

This guarantees only that this particular transition will not occur through this code path when the observed exit status is nonzero. It does not prove that the tests are adequate, that the specification is correct or that alternative execution paths cannot bypass the gate.

Anthropic's [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (19 December 2024) distinguishes workflows, where models and tools follow predefined code paths, from agents that dynamically direct their own work. The article also recommends starting with simple approaches and adding complexity when it demonstrably helps. Our broader use of “workflow” includes instruction-driven procedures, so not every workflow in this note satisfies Anthropic's narrower architectural definition.

A hybrid architecture can combine both approaches: an orchestrator selects a stage, a coding agent solves the engineering problem within that stage, a verification script checks observable results, and the orchestrator decides whether to proceed, repair or stop. This overlaps with harness engineering: the environment around the model provides constraints and feedback instead of relying exclusively on prompt compliance.

The workflow can therefore be stable without the implementation being identical on every run. The deterministic part is the control logic where it is actually implemented; the agent's reasoning and code changes remain variable.

## Existing specification-driven delivery tools

Two examples illustrate different ways of formalizing reusable workflows. These are capabilities discussed in the session, not a complete product comparison. The commands below are documentation examples, not locally executed experiments. Check the installed version and current documentation before using them in a project.

### GitHub Spec Kit: executable workflow orchestration

The session examined [Spec Kit's workflow documentation](https://github.github.com/spec-kit/workflows/overview.html) and [customization documentation](https://github.com/github/spec-kit/blob/main/docs/how-to/customization.md).

Its customization model distinguishes extensions (additional capabilities), presets (customized templates and instructions), workflows (multi-stage execution), workflow steps (reusable operations) and bundles (packaged components for distribution).

The documented workflow mechanism discussed in the session uses YAML definitions to combine agent operations, shell commands, sequencing and human review gates. The example for adding and running the built-in workflow was:

```bash
specify workflow add speckit
specify workflow run speckit --input spec="Build a kanban board"
```

The session also discussed review of specifications and plans, persisted execution state, resumption and preserving the workflow definition associated with a run. Those capabilities matter when the goal is to control the execution process itself, not just generate a consistent set of documents.

### OpenSpec: reusable artifact schemas

[OpenSpec's custom schema documentation](https://openspec.dev/docs/customize-schemas) describes another abstraction: define the required artifacts, their dependencies, templates and generation instructions.

The built-in spec-driven schema discussed in the session has a structure resembling:

```text
spec-driven/
├── schema.yaml
└── templates/
    ├── proposal.md
    ├── spec.md
    ├── design.md
    └── tasks.md
```

The documented examples for deriving and validating a custom schema were:

```bash
openspec schema fork spec-driven team-flow
openspec schema validate team-flow
```

The project can select a schema in `openspec/config.yaml`:

```yaml
schema: team-flow
```

This provides a reusable artifact structure for the team's specification process. Artifact dependencies and execution control are related but different concepts: knowing that a design depends on a specification does not, by itself, guarantee that a coding agent cannot bypass verification.

The distinction emphasized in the session is that OpenSpec schemas formalize artifact structure and dependencies, while the Spec Kit workflow engine discussed above additionally formalizes multi-stage execution. This is a comparison of the particular mechanisms, not a claim that either product lacks other capabilities.

## Choose workflows by task class

A single universal workflow is rarely appropriate. The amount of process should reflect the complexity, risk and dependencies of the change.

| Task | Possible workflow |
|---|---|
| New full-stack feature | Clarify → specify → plan → implement affected layers → verify |
| Bug fix | Reproduce → fix → verify |
| Refactoring | Establish behavioral baseline → refactor → regression checks |
| API change | Define contract → assess compatibility → implement → verify |
| Technical investigation | Research → experiment where useful → report findings |
| Code review | Inspect changes → assess risks → report findings |
| Trivial typo | Make the direct change and perform proportionate checks |

A backend-only change should not require an artificial frontend stage. A CSS adjustment should not normally require a specification, architecture document and task breakdown. Conversely, a breaking API migration may need stronger compatibility and deployment checks than an ordinary feature workflow.

A good workflow defines when a stage applies and what must be reported when it is skipped. This prevents a process from becoming bureaucracy while retaining accountability for genuinely relevant checks.

## Composition: reuse stages as well as complete workflows

As the number of workflows grows, repeated procedures may become apparent. Specification review, contract verification, SDK updates, backend delivery and independent review are candidates for smaller reusable stages.

Conceptually, a full-stack feature workflow can compose specification review, backend delivery, contract verification, SDK update, frontend delivery and final verification. An API-only workflow can reuse specification review, backend delivery and contract verification without including frontend delivery.

The principle resembles function composition: keep a reusable stage's inputs and outputs clear so that it can be placed into different compatible processes. Avoid creating many nearly identical workflows with subtly divergent verification rules.

Composition was identified as a natural next area of study during the session; detailed implementation, state management and recovery semantics were not explored. It is not necessary to introduce a workflow engine merely to achieve this kind of reuse.

## What the engineer retains and what the agent can decide

The engineer or team owns the specification, architectural constraints, acceptable risk, workflow policy and decisions that change the approved scope. They also decide which gates deserve programmatic enforcement and which changes require human approval.

Within those boundaries, an agent can inspect the repository, identify affected layers, choose implementation details, write code and tests, run checks, repair ordinary failures and report evidence. A well-designed workflow gives the agent room to solve problems rather than forcing it to follow a brittle sequence of file-level edits.

For example, an instruction to preserve API compatibility is a legitimate constraint; prescribing every variable name in a yet-unimplemented SDK change is usually unnecessary unless existing conventions specifically require it.

The agent should stop or escalate when resolving an ambiguity would alter product behavior, permissions, a public contract or an important architectural decision. Passing tests is not authorization to change the specification to make the implementation easier.

## Adoption, evaluation and common failure modes

Start with a procedure that already works when an engineer supervises coding agents. Write it down, apply it to several real tasks and observe where it breaks. Introduce automation in response to demonstrated problems rather than building a general-purpose execution platform in advance.

Evaluate results against a baseline using measures that matter: missed requirements, manual interventions, repair cycles, review findings, token or monetary cost, time to an accepted PR and completeness of verification evidence. Task difficulty varies, so interpret comparisons cautiously rather than treating a small sample as proof of improvement.

Common failure modes include:

| Failure mode | Better approach |
|---|---|
| A long workflow is applied to every task | Define applicability and proportional stages. |
| Product requirements leak into reusable procedure | Keep feature-specific decisions in the specification. |
| An agent's success report is treated as proof | Require observable checks and evidence; enforce critical transitions externally where warranted. |
| All stages run even when irrelevant | Make conditional stages explicit and record why they were skipped. |
| A workflow dictates low-level implementation details | Specify outputs, invariants and verification instead. |
| Separate agent configurations drift apart | Keep a canonical procedure with small tool-specific wrappers. |
| A failed check leads to unauthorized scope changes | Define repair boundaries and escalation conditions. |
| Workflow changes silently alter the team's delivery process | Review workflow changes in Git, and consider recording the workflow revision for important runs. |

Versioning a workflow in Git allows engineers to review changes just as they review other repository policies. For long-running or automated execution, recording the workflow revision, specification revision and verification evidence can help explain results and support recovery. This is a practical recommendation; it does not imply that recording those revisions is enough to reproduce a model's exact output.

There is no established guarantee that installing Spec Kit, OpenSpec or a skill improves code quality. Their documentation establishes available mechanisms, not effectiveness in a particular codebase. The value comes from a sound specification, appropriate process design, useful feedback loops and reliable verification.

The simplest useful starting point is often a Markdown workflow, a short routing instruction and the project's existing test commands. Add skills for convenient invocation, scripts for repeated checks and orchestration only when the benefits justify the additional complexity.

## Sources and further reading

The original learning session reported checking the following public sources on 2 December 2026. The tool examples were not executed locally, and exact installed versions were not established. The note preserves the documented examples discussed in that session rather than claiming a new runtime verification.

- Anthropic, [Building effective agents](https://www.anthropic.com/research/building-effective-agents), published 19 December 2024. Architectural distinction between predefined workflows and autonomous agents; guidance on simplicity.
- GitHub Spec Kit, [Workflows overview](https://github.github.com/spec-kit/workflows/overview.html), session check: 2 December 2026. Workflow execution and orchestration.
- GitHub Spec Kit, [Customization](https://github.com/github/spec-kit/blob/main/docs/how-to/customization.md), session check: 2 December 2026. Customization mechanisms and reusable components.
- OpenSpec, [Customize schemas](https://openspec.dev/docs/customize-schemas), session check: 2 December 2026. Custom artifact schemas, dependencies and templates.
- OpenAI, [Build skills](https://learn.chatgpt.com/docs/build-skills), session check: 2 December 2026. Reusable skill packaging.
- Anthropic, [Extend Claude with skills](https://code.claude.com/docs/en/skills), session check: 2 December 2026. Skill discovery, invocation and configuration.
