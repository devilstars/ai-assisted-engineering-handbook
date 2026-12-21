---
title: "Specification-based delivery — specs.md"
tags:
  - ai-engineering
  - spec-driven-development
  - specification-based-delivery
  - coding-agents
  - specs-md
last_verified: "2026-12-03"
---

# specs.md

[Learning roadmap](../../ROADMAP.md)

[specs.md](https://specs.md/) is an open-source framework for AI-assisted software development that provides alternative specification-based workflows, reusable agent instructions, and project artifacts. Its most interesting idea is that the amount of planning and human supervision should vary with the work being performed.

Consider two changes in an existing Symfony and Nuxt application: correcting an empty-state icon and changing the rules that determine which organization can access a resource. Both can be implemented by a coding agent, but requiring the same design documents and approval stages for both wastes attention on the first or creates unacceptable risk on the second.

The FIRE workflow in specs.md addresses this through **adaptive rigor**: different units of work can receive different levels of planning and human approval. A second important idea is to preserve execution state outside the agent's conversation, so work can be coordinated and resumed through durable artifacts.

Despite its name, specs.md is a specific framework, not simply a convention for a Markdown file called `specs.md`. Its implementation is available in the [official repository](https://github.com/fabriqaai/specs.md).

## A framework with alternative workflows

A workflow (called a *flow* in specs.md) defines how agents organize work, produce artifacts, and interact with the engineer. Rather than imposing one methodology, specs.md provides multiple flows.

| Flow | Main purpose | Typical result |
| --- | --- | --- |
| Ideation | Explore an idea before committing to development | Concept brief |
| Simple | Prepare structured specifications | Requirements, design and tasks |
| FIRE | Deliver changes with adaptive supervision | Implementation, work items, execution state and walkthroughs |
| AI-DLC | Organize a more comprehensive development lifecycle | Detailed lifecycle artifacts and traceability |

These are alternatives, not successive maturity levels. A team does not need to complete Simple before adopting FIRE, or graduate from FIRE to AI-DLC.

### Simple: prepare the specification

The [Simple Flow](https://specs.md/simple-flow/overview) resembles the requirements–design–tasks pattern used in Kiro. A representative feature directory is:

```text
specs/
└── content-search/
    ├── requirements.md
    ├── design.md
    └── tasks.md
```

The agent helps prepare these documents with human review between stages. The central output is a specification suitable for implementation, rather than a comprehensive execution-state management system.

An interesting methodological choice is the documented **Generate First, Ask Later** approach. The agent produces a draft that the engineer can correct. This makes sense when the problem is already reasonably clear and a draft is cheaper to discuss than a long questionnaire.

It is not always preferable to clarification before writing. If a feature has unresolved product decisions, security implications or conflicting requirements, asking targeted questions before producing a detailed design avoids anchoring everyone to premature assumptions. A draft can reveal ambiguity, but it does not resolve it automatically.

### AI-DLC: a more comprehensive lifecycle

[AI-DLC](https://specs.md/aidlc/overview) stands for AI-Driven Development Lifecycle. The flow is more formalized, with specialized agent roles, lifecycle phases and support for domain-oriented design. Its vocabulary includes intents, units, stories and bolts.

A simplified conceptual hierarchy is:

```text
Intent
└── Unit
    └── Story

Stories → Bolts → Execution stages
```

A bolt is a planned implementation cycle covering selected stories. The value of this approach is more explicit organization and traceability across a larger delivery process. The cost is additional artifacts, coordination and maintenance. It is not necessarily a better choice for a small feature in an established codebase.

### FIRE: adapt the development process to the work

FIRE stands for Fast Intent-Run Engineering. It is the focus of this note because its combination of adaptive execution, persistent state and local planning is particularly relevant to existing applications and monorepos.

## FIRE's central mechanism: adaptive rigor

In a fixed workflow, each feature might require requirements, a design, a task plan and human approvals before implementation. FIRE instead distinguishes three [execution modes](https://specs.md/fire-flow/execution-modes).

| Mode | Conceptual sequence | Intermediate human approval |
| --- | --- | --- |
| Autopilot | Plan → Execute → Walkthrough | None |
| Confirm | Plan → Approve → Execute → Walkthrough | Plan |
| Validate | Design → Review → Plan → Approve → Execute → Walkthrough | Design and plan |

The distinction is not merely the length of the documents. It is **when the agent must stop and return a decision to a human**.

### Autopilot

Suppose a Nuxt component displays the wrong empty-state icon. The desired behavior is unambiguous and existing conventions are sufficient. An agent can investigate, make the correction, run appropriate checks and report what changed without stopping for plan approval.

Autopilot does not mean that tests, review or release controls are unnecessary. It means there is no mandatory intermediate human approval within that execution mode. Existing repository policies still apply.

### Confirm

Suppose we want category filtering in an existing content library. The feature is understandable, but crosses application boundaries. Before modifying code, the agent proposes a plan:

```markdown
## Implementation plan

1. Inspect and extend the existing API query filters.
2. Update the OpenAPI contract if necessary.
3. Update the shared TypeScript SDK.
4. Add the category selector in Nuxt.
5. Cover filtering with integration tests.
```

The engineer can correct the sequence, narrow the scope or point out an existing implementation before work begins. This makes planning an explicit opportunity to avoid unnecessary changes.

### Validate

Suppose the work changes access to content across organizations. Before planning implementation, the agent needs an approved design that addresses questions such as:

- Where is the authorization boundary?
- How are queries restricted to authorized organizations?
- Which existing endpoints must obey the restriction?
- What compatibility guarantees must be preserved?
- Which security invariants must never be violated?

Once the design is agreed, the implementation plan can be reviewed separately.

Design approval answers **whether we chose the right solution**. Plan approval answers **whether we intend to implement that solution correctly**. Conflating these two decisions can lead to a convincing implementation plan for an unacceptable architecture.

## Intents, Work Items and Runs

The FIRE model separates the goal, the individual work to be performed, and the execution of that work. See the [FIRE overview](https://specs.md/fire-flow/overview) and [Work Items & Runs](https://specs.md/fire-flow/work-items).

| Concept | Meaning |
| --- | --- |
| Intent | The goal or desired value that motivates the work |
| Work Item | A bounded unit of work contributing to the Intent, with its own requirements, dependencies and execution state |
| Run | A concrete execution of work, distinct from its definition |
| Walkthrough | A record explaining what changed and how the result can be examined |

An Intent may contain several Work Items. A Work Item can have dependencies and an execution mode, rather than being just a checkbox in a flat task list.

Separating the definition of work from its execution means that a failed attempt need not require rewriting the original specification. The specification remains the reference for what should happen; the execution record describes what actually happened.

### Before and after: a content library feature

Without a structured workflow, a reasonable instruction to Claude Code or Codex might be:

```text
Add search and category filtering to the content library.
Follow existing project conventions.
Update the backend, SDK and frontend.
Add tests.
```

This can work well for a small feature. However, the agent must infer the decomposition, decide which technical choices require consultation, and manage its own progress. If the session is interrupted, the next agent may need to reconstruct work from the Git diff, files and conversation history.

With FIRE, we can represent the same goal as an Intent and divide it into Work Items with different supervision requirements.

| Work Item | Illustrative mode | Reason |
| --- | --- | --- |
| Define the search API contract | Confirm | Agree on the integration boundary before changing consumers |
| Implement Symfony filtering | Confirm | Review changes to existing query behavior |
| Update the shared TypeScript SDK | Autopilot | Mechanical work if the approved contract is sufficient |
| Implement Nuxt search interface | Confirm | Coordinate UI behavior with the API |
| Verify tenant isolation | Validate | Explicitly review the security verification strategy |

These are illustrative engineering choices, not actual output from specs.md. In particular, if the proposed implementation itself changes authorization or tenant isolation, that implementation must also receive the required security review; reviewing a separate verification task afterward is not a substitute.

A key insight is that we do not need to assign one execution mode to the entire feature. Different parts of a single Intent can have different risk profiles and autonomy levels.

### What a Work Item communicates

The following YAML is a conceptual representation, **not an official specs.md configuration schema**:

```yaml
work_item:
  id: implement-content-search
  intent_id: content-library-search
  complexity: medium
  mode: confirm
  depends_on:
    - define-search-contract
  status: pending
```

The corresponding specification might include:

```markdown
## Definition of Done

- Search respects existing tenant restrictions.
- Results can be filtered by category.
- Existing pagination remains compatible.
- Integration tests cover authorized and unauthorized access.

## Dependencies

- Approved search API contract.
```

Notice that this defines observable behavior and constraints without unnecessarily prescribing class names, file names or every implementation detail. The agent still has room to inspect the code and select appropriate mechanisms.

## Dynamic execution and just-in-time planning

FIRE's execution model makes the selection and planning of work responsive to the current project state. Rather than trying to prescribe the entire implementation upfront, the Builder considers remaining Work Items and their dependencies as work progresses.

```text
Intent and Work Items
        ↓
Inspect current state and dependencies
        ↓
Select eligible work
        ↓
Plan and obtain approval if required
        ↓
Execute and verify
        ↓
Record results and update state
        └──→ Select further work
```

Suppose the agent discovers that the existing API already supports category filtering. A rigid task list might encourage it to add duplicate functionality simply because a task says to implement it. A state-aware process can verify that the existing implementation satisfies the requirements, record the discovery, update the affected artifacts with appropriate approval, and continue with the remaining work.

This is **just-in-time planning**: defer detailed planning until enough information is available to make it useful. It does not mean abandoning the Intent, requirements, dependencies or agreed constraints. Changes to agreed behavior still require the appropriate human decision.

This is especially valuable in brownfield development, where existing behavior, hidden dependencies and compatibility requirements often cannot be fully understood before repository exploration.

## Agent roles and orchestration

The FIRE workflow exposes three central roles:

| Role | Main responsibility |
| --- | --- |
| Planner | Clarify and organize the Intent, decompose it into Work Items and establish relevant dependencies |
| Builder | Execute eligible work using the appropriate execution mode and record results |
| Orchestrator | Provide an entry point to coordinate the workflow and route work between roles |

Think of these roles as reusable behavioral instructions for coding agents. The framework supplies a shared vocabulary, artifacts and a process for handing work from planning to implementation.

This is not evidence that there are necessarily three independently running model processes, or that all transitions are enforced by a deterministic scheduler. Role separation, process isolation and deterministic enforcement are different things. The session established the high-level roles but did not investigate their implementation deeply enough to make stronger claims about orchestration guarantees, parallel execution or independent review.

A useful engineering question is whether a transition is prevented by software or merely discouraged by an agent instruction. For example, an instruction to wait for approval is not automatically equivalent to a CI gate that rejects an unapproved change.

## Persistent artifacts and project state

FIRE separates framework machinery from project-specific engineering artifacts. The following tree summarizes the structure discussed in the session; it is not an exhaustive installer-generated listing.

```text
project/
├── .specsmd/
│   ├── manifest.yaml
│   └── fire/
│       ├── agents/
│       └── skills/
└── .specs-fire/
    ├── state.yaml
    ├── standards/
    │   ├── constitution.md
    │   ├── tech-stack.md
    │   ├── coding-standards.md
    │   └── folder-structure.md
    ├── intents/
    │   └── content-library-search/
    │       ├── brief.md
    │       └── work-items/
    ├── runs/
    └── walkthroughs/
```

The framework directory contains reusable agent and workflow definitions. The project artifact directory preserves standards, intentions, work definitions, progress and execution records. Exact paths and generated files can vary with the installed version and selected integration; inspect the actual repository after installation.

This combines several broader AI engineering principles:

- **Reusable workflows:** process instructions can be reused across tasks.
- **Persistent context:** essential information survives conversation resets and compaction.
- **Shared artifacts:** planning and implementation agents can communicate through durable files.
- **Project invariants:** general rules can be kept separate from feature-specific requirements.
- **Progressive disclosure:** agents can load the relevant standards and work definitions when needed rather than relying on a single enormous prompt.

A new agent can inspect the Intent, dependencies, current state and previous execution records rather than treating the old conversation as its only source of truth.

However, persistent state is a coordination mechanism, not proof of correctness. A `state.yaml` entry saying that work is complete does not demonstrate that tests are sufficient, implementation matches the specification, or changes were properly reviewed.

### Maintaining consistency

When work resumes, a useful instruction is:

```text
Read the current Intent, Work Items and project standards.
Compare the recorded state with the actual Git diff and test results.
Identify any discrepancy before continuing.
Do not mark incomplete or unverified work as complete.
```

This is a recommended supplemental instruction, not a built-in specs.md command. It addresses a general failure mode of agent-managed state: the record can drift away from reality.

In a monorepo, it is also important to establish ownership of specifications and contracts. A search feature may touch Symfony, an OpenAPI definition, a shared SDK and Nuxt, but that does not mean each package should maintain an independent, potentially contradictory definition of search behavior. Review the [monorepo documentation](https://specs.md/fire-flow/monorepo-support) before deciding how to organize shared and package-specific artifacts.

## Installation and working with Claude Code

The [installation documentation](https://specs.md/getting-started/installation) consulted during the session specified Node.js 18 or newer and the following installer command:

```bash
npx specsmd@latest install
```

The installation process allows the engineer to select a flow. For Claude Code, the FIRE commands documented during the session were:

| Command | Purpose |
| --- | --- |
| `/specsmd-fire` | Orchestrator entry point |
| `/specsmd-fire-planner` | Prepare and decompose work |
| `/specsmd-fire-builder` | Execute Work Items |

The Claude Code integration was described as installing command definitions under `.claude/commands/`.

After invoking the Planner, a natural instruction might be:

```text
Add search and category filtering to the existing content library.

Inspect the existing API, SDK and frontend before proposing changes.
Preserve API compatibility and tenant isolation.
Identify open product decisions before finalizing the work items.
```

The last three instructions deliberately supplement the framework with repository discovery, compatibility constraints and clarification. The framework is not a substitute for communicating the actual business and engineering requirements.

The session did not execute the installer, inspect generated files in a real project or establish the latest npm release number. The `@latest` command is convenient for evaluation, but a team adopting the tool should consider reviewing and pinning a specific verified release for reproducibility.

Native Codex integration was not confirmed in the sources examined during the session. Claude Code was explicitly documented, along with other supported editors and agents. The underlying engineering ideas are portable to Codex, but this does not prove that the same installation layout or slash commands work there. Consult the current integration documentation before relying on them.

## The main risk: complexity is not the same as risk

Adaptive execution raises a crucial question: who determines that a change is safe enough for Autopilot?

Consider this hypothetical authorization change:

```diff
- if (!$user->canAccess($resource)) {
+ if ($user->canAccess($resource)) {
      throw new AccessDeniedException();
  }
```

The diff is tiny and implementation effort is minimal. The behavioral effect is potentially severe: it reverses the access decision.

A useful risk assessment considers consequences, not just the number of files or expected effort. A team can establish explicit review rules such as:

```markdown
## Mandatory review rules

- Changes to authorization require design review.
- Changes to tenant isolation require explicit human approval.
- Destructive migrations cannot use Autopilot.
- Passing tests alone does not authorize deployment.
- When risk is uncertain, escalate the review mode.
```

These rules are an illustrative project policy, not a verified configuration format for specs.md. They should be enforced where possible through permissions, branch protection, required reviews, CI and release controls. An agent instruction is a soft constraint unless the surrounding system actually prevents violations.

Other failure modes follow from the same distinction between workflow guidance and engineering evidence:

| Failure mode | Appropriate response |
| --- | --- |
| Agent underestimates risk | Define mandatory escalation for sensitive changes; let humans override autonomy choices |
| Specification becomes stale | Reconcile discoveries with agreed requirements before changing scope |
| State says complete but checks fail | Reconcile state with Git, test evidence and acceptance criteria |
| Walkthrough sounds convincing but omits defects | Review actual diffs and verification evidence; use independent review when appropriate |
| Too many approvals interrupt routine work | Reserve intermediate approvals for consequential or uncertain decisions |
| Work Items duplicate issue tracker records | Establish ownership and a minimal artifact strategy before adopting the framework |

The agent can safely handle repository exploration, proposed decomposition, routine implementation and evidence gathering within agreed boundaries. Product trade-offs, sensitive architecture choices, risk acceptance and release authorization remain human or organizational decisions unless explicitly delegated through an appropriate policy.

## Comparison with other specification-based approaches

The following comparison describes architectural emphases, not measured superiority or mutually exclusive categories.

| Approach | Main emphasis |
| --- | --- |
| Spec-anchored development | Keep agent work aligned with an agreed specification |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | A structured progression of specification artifacts |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Manage proposed changes to existing specified behavior |
| [Kiro](https://kiro.dev/) | Integrated requirements, design and tasks workflow |
| specs.md Simple | Prepare structured specifications |
| specs.md FIRE | Adaptive supervision, durable state and dynamic execution |
| specs.md AI-DLC | Comprehensive lifecycle organization and traceability |

There is considerable overlap. A team can adopt adaptive review in Spec Kit, use persistent state alongside OpenSpec, or implement risk-sensitive approvals through its own agent skills. The distinguishing question is which mechanisms the tool provides directly and which the team must build or maintain itself.

The session did not establish independent comparative evidence showing that FIRE is faster, cheaper or more reliable than Kiro, OpenSpec or Spec Kit. Such advantages remain hypotheses until evaluated against comparable tasks and meaningful quality criteria.

## When to adopt specs.md — and when not to

FIRE is a reasonable candidate when work varies substantially in complexity and risk, multiple sessions or agents need to share state, and a fixed workflow creates too much overhead. Brownfield features crossing API, SDK and frontend boundaries are a useful scenario for evaluating it.

A simpler approach may be preferable when the work is short, the repository already has strong conventions, or an existing combination of Linear, Markdown specifications, AGENTS.md, agent skills, Git and CI handles coordination reliably.

Introducing another state system creates questions about the source of truth. If Linear tracks task status, Git records implementation, and specs.md introduces its own state file, decide what each artifact owns. Do not require engineers and agents to maintain duplicate representations without a clear benefit.

A small optional evaluation is to choose one representative, non-sensitive feature and compare the existing workflow with FIRE. Observe how many clarification and approval cycles are needed, whether scope stays stable, how easily work resumes, and whether acceptance criteria are independently verified. Consider maintenance effort alongside implementation speed. There is no need to build a separate training application or adopt the framework across an entire monorepo to learn whether its mechanisms are useful.

## Transferable lessons

The most important ideas do not require installing specs.md:

1. Scale process rigor with risk and uncertainty, not merely task size.
2. Separate design approval from implementation-plan approval when both matter.
3. Separate the definition of work from records of its execution.
4. Preserve essential state outside the conversation, but verify that state against evidence.
5. Plan details close to execution when repository discoveries may change the approach.
6. Treat agent instructions and hard enforcement mechanisms as different engineering tools.

The framework is valuable insofar as it makes these practices easier to apply consistently. More Markdown files, agent roles or formal stages are not valuable by themselves.

## Sources / Further reading

Primary sources reported as inspected during the learning session on **2026-12-03**:

- [specs.md — Introduction](https://specs.md/) — framework and available flows.
- [specs.md — Official GitHub repository](https://github.com/fabriqaai/specs.md) — implementation and project documentation.
- [FIRE Flow Overview](https://specs.md/fire-flow/overview) — core workflow and terminology.
- [Execution Modes](https://specs.md/fire-flow/execution-modes) — Autopilot, Confirm and Validate.
- [Work Items & Runs](https://specs.md/fire-flow/work-items) — work and execution artifacts.
- [Installation](https://specs.md/getting-started/installation) — prerequisites and integration setup.
- [Monorepo Support](https://specs.md/fire-flow/monorepo-support) — organization of multi-package projects.
- [Simple Flow Overview](https://specs.md/simple-flow/overview) — specification preparation.
- [AI-DLC Flow Overview](https://specs.md/aidlc/overview) — comprehensive lifecycle approach.

The verification date records the source check reported in the original session, not a new installation or runtime test. The precise current release, native Codex integration, generated artifact schemas and deterministic orchestration guarantees were not independently established. The examples in this note are illustrative engineering scenarios, not executed experiments or measured results.
