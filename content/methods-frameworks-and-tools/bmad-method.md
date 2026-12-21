---
title: "BMAD-METHOD"
tags:
  - ai-engineering
  - agent-teams
  - bmad
  - orchestration
  - specification-driven-development
last_verified: 2026-12-09
---

# BMAD-METHOD

[Learning roadmap](../../ROADMAP.md)

BMAD-METHOD (BMad Method) is an open-source framework for organizing software development around AI coding agents. It supplies specialist roles, reusable workflows, engineering artifacts and coordination mechanisms that help engineers move from an idea to verified software.

The problem it addresses is not primarily that coding agents write poor code. Even a strong model can implement the wrong behavior correctly when product requirements, architectural decisions or acceptance criteria are implicit. BMAD makes these decisions explicit and carries them across the development process.

The framework is particularly relevant when several agents, sessions or engineers must cooperate on the same project. Rather than relying on one long conversation, they share durable context and work within defined responsibilities.

## A concrete mental model

Imagine adding a Content Library to an existing application with a Symfony API, Nuxt frontend, TypeScript SDK, shared UI components and an OpenAPI contract. The following is an illustrative scenario, not an experiment performed against a real repository.

Without a structured process, a coding agent receives:

> Implement a Content Library module that allows administrators to create, categorize, publish and manage content.

The agent must interpret the product request, decide on behavior, design the architecture and API, divide the work, implement it and verify its own decisions. It might silently decide that published content can be edited, that deleting categories deletes their contents, or that API changes need not preserve existing consumers.

Tests and code review might confirm that the implementation behaves exactly as the agent intended. That does not establish that the intention was correct.

With BMAD, a larger change can instead be organized as follows:

| Responsibility | Output |
| --- | --- |
| Analyst and Product Manager | Clarified problem and product requirements |
| Architect | Technical decisions and integration contracts |
| Product Owner | Ordered, independently verifiable stories |
| Developer | Implementation, tests and local commits |
| Review workflow | Findings about implementation, verification and intent |
| Human engineer or product owner | Decisions and acceptance |

The process should first resolve questions such as:

- Who may create, edit and publish content?
- What happens to published content when it is edited?
- What happens when a category containing content is deleted?
- Which API compatibility guarantees must be preserved?
- How will the backend, SDK and frontend agree on behavior?

The resulting artifacts provide a shared reference for subsequent agents. They reduce the chance that the implementation agent must invent product decisions.

This is not a mandatory waterfall sequence. Different changes need different levels of preparation, and earlier decisions can be revised as new evidence appears. The central principle is **separation of responsibilities and explicit handoffs**, not maximizing the number of agents or documents.

## Version and product scope

As of 9 December 2026, the latest release listed in the [official release history](https://github.com/bmad-code-org/BMAD-METHOD/releases) was v7.2.1, published on 7 December. This note focuses on v7. Older v4–v6 tutorials may describe different agent menus, installation commands and workflows. The project's [README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md) identifies v6.12 as a legacy branch maintained for bug fixes.

BMAD is MIT-licensed and free to use. It does not provide free model inference: usage still depends on the subscription or API billing of the coding tool.

BMAD does not replace Claude Code, Codex or the underlying LLM. It adds a process layer on top of them. The broader BMad ecosystem also offers optional modules beyond software delivery; they are not necessary for understanding the core method.

## What a BMAD agent actually is

A specialist agent is a role with instructions, responsibilities and access to relevant skills. It need not be a separate model or an independent running process.

The [v7 documentation](https://docs.bmad-method.org/start/how-bmad-works/) describes six principal specialist roles:

| Name | Role | Typical responsibility |
| --- | --- | --- |
| Mary | Business Analyst | Explore problems and investigate whether an idea is worthwhile |
| John | Product Manager | Define scope and product requirements |
| Sofia | Product Owner | Refine requirements, order stories and manage dependencies |
| Sally | UX Designer | Define user experience and interaction requirements |
| Winston | Architect | Resolve system design, migrations, security and technical trade-offs |
| Amelia | Developer | Implement changes, review code and support verification |

The main BMad Agent, invoked through the `bmad` skill, helps users choose relevant workflows and manage the installed framework. The informal names are not the mechanism; the instructions and responsibilities are.

### Roles versus actual multi-agent execution

There are three distinct ways an agent-oriented process can run:

1. **Role switching:** a single AI session takes on different roles over time. The context is shared, so changing a persona does not create independent reasoning.
2. **Sequential sessions:** each role works in a fresh session and reads the relevant artifacts. The handoff happens through files rather than relying on conversation history.
3. **Parallel agents:** separate workers operate concurrently, potentially in separate Git worktrees, or investigate the same change independently.

These are useful conceptual categories, not three official BMAD product modes. BMAD supports fresh sessions and real subagent execution in relevant workflows, but selecting a specialist role does not automatically launch an autonomous team.

For example, the thorough review workflow uses four separate review perspectives, while the unattended build workflow requires a coding tool capable of spawning subagents. See [Review a Change](https://docs.bmad-method.org/build/review-a-change/) and [Autonomous Development Loops](https://docs.bmad-method.org/build/autonomous-development-loops/).

## How the framework fits into a repository

BMAD installs reusable skills, agent instructions, configuration, templates and helper scripts into the engineering environment. These are consumed by the coding tool; actual edits, testing and Git operations still occur in the project.

The layers are:

- Human: objectives, constraints, unresolved decisions and acceptance.
- BMAD: roles, workflows, artifacts and coordination rules.
- Coding tool: model execution, tool access and subagents.
- Repository and CI: source code, specifications, tests and enforceable checks.

The [installation guide](https://docs.bmad-method.org/start/install-bmad/) documented the following interactive installer for v7:

```bash
npx bmad-method
```

Then, inside the coding tool, invoke the setup skill:

```text
bmad setup
```

The standard installer requires Node.js 22+, npm, Git and uv. The documentation also describes native plugin installation for Claude Code and Codex. These commands were checked against documentation, not executed in this session. For real adoption, review the installer and installed skills and pin a reviewed version rather than blindly executing a floating dependency.

Customization is possible without maintaining a fork. The README describes project- or user-specific overrides in `_bmad/custom/` managed through `bmad-customize`.

## Shared artifacts and task decomposition

The value of persistent artifacts is that a new agent can reconstruct the relevant intention without reading the full planning conversation.

A PRD (Product Requirements Document) captures what the product must do, whom it serves and what is out of scope. Architecture documents capture technical decisions and constraints. A ticket tree organizes planned work into related units.

The [ticket tree reference](https://docs.bmad-method.org/reference/ticket-tree/) and [method overview](https://docs.bmad-method.org/start/how-bmad-works/) describe a hierarchy:

| Unit | Meaning |
| --- | --- |
| Initiative | Several epics contributing to an outcome |
| Epic | A cohesive capability that can be demonstrated independently |
| Story | A complete, verifiable slice of capability |
| Build plan | Implementation details and progress for a particular change |

An optional program groups initiatives when broader coordination is needed.

For Content Library, a useful story could be: an authorized administrator creates a draft item and can retrieve it through the API and see it in the frontend. The exact backend, SDK and frontend implementation tasks belong inside the plan or coordinated subtasks. A database migration alone is not normally a user-visible capability, although separate technical tasks can still be appropriate in an existing team's workflow.

BMAD v7 uses repository-backed tickets, including `tickets.toml` and associated Markdown plans. Dependencies and status help identify work that is ready to start. The framework can also work with supported tracker stores; autonomous builds described in the current documentation require the repository store.

Version 7.2 introduced structured requirement identifiers, specification linting and tracing with `spec_lint.py` and `tickets.py trace`. These mechanisms can detect missing or inconsistent references. They cannot establish that a requirement is correct or that a test genuinely proves it. See the [v7.2.0 release notes](https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.0).

## Build, review and acceptance

The [Build and Verify guide](https://docs.bmad-method.org/build/build-and-verify/) describes a build loop that plans a focused change, implements it, verifies it and produces a local commit. Fresh sessions and clean working trees help isolate the scope of each build.

Relevant skills include:

| Skill | Purpose |
| --- | --- |
| `bmad-project-context` | Establish or maintain project context, including AGENTS.md |
| `bmad-build` | Interactive planning, implementation and verification |
| `bmad-build-auto` | Unattended implementation of one ready story |
| `bmad-code-review` | Independent review |
| `bmad-walkthrough` | Help a human understand a change |
| `bmad-qa-generate-e2e-tests` | Generate API and end-to-end coverage |
| `bmad-retrospective` | Evaluate completed epic work |

See the [skills and agents reference](https://docs.bmad-method.org/reference/skills-and-agents/).

A useful distinction is between `built` and `done`:

- `built`: the implementation workflow completed its prescribed checks and produced its result.
- `done`: the work has been accepted through the closure process.

An autonomous builder stops at `built`, rather than treating its own completion as human acceptance. The ticket reference also permits an orchestrator to mark tickets done, so this is a workflow boundary, not a universal technical guarantee that a human necessarily approved every transition. Preserve explicit acceptance rules in your own process.

Likewise, a local commit does not imply a merged PR or successful deployment. Existing CI checks, branch protection and release authorization remain separate controls.

## Autonomous and parallel execution

The unattended worker `bmad-build-auto` processes one story per invocation. It does not independently select a new story and loop over the entire backlog. A coordinating agent or external orchestrator can run a series of ready stories. The official ecosystem also offers the optional BMad Loop orchestrator.

The [autonomous workflow documentation](https://docs.bmad-method.org/build/autonomous-development-loops/) describes several safeguards: clean Git state, local commits without automatic remote pushes, support for subagents, explicit pauses and a `blocked` outcome when execution cannot proceed safely.

A documented example is:

```text
/bmad-build-auto ticket 2.3
```

For a batch, the Developer agent can be asked to process ready stories in order. Exact invocation syntax may differ between coding tools and plugin installations.

Autonomy is most useful after foundational architecture and implementation patterns have been established. The first story of an epic, authorization changes, risky migrations or unresolved product and UX decisions are usually better handled interactively.

Parallel execution is appropriate when independent epics can proceed without conflicting decisions or edits. Separate Git worktrees isolate branches and working directories. They do not eliminate semantic conflicts: two agents can still make incompatible API or shared-component decisions.

In the Content Library example, independent capabilities might be developed in parallel once common authorization rules, data structures and interfaces have been settled. Do not assign multiple agents to redefine the same OpenAPI contract independently.

## Independent review and verification

BMAD v7 provides two review depths, described in [Review a Change](https://docs.bmad-method.org/build/review-a-change/):

- **Quick:** one reviewer evaluates the change using its plan, project rules and diff.
- **Thorough:** four parallel review perspectives examine defects, edge cases, verification gaps and alignment with intent.

The thorough perspectives are named Blind Hunter, Edge Case Hunter, Verification Gap Reviewer and Intent Alignment Auditor.

This is a form of independent agent review: separating contexts and asking different questions can expose assumptions that the implementing agent overlooks. It is not proof of statistical independence. Reviewers using similar models and incomplete specifications can share the same blind spots.

For a Symfony/Nuxt project, a review should still be supported by API contract tests, authorization tests, TypeScript checks, relevant integration tests and CI. An agent's positive assessment should not override failing deterministic gates.

A practical review instruction, independent of any specific BMAD installation, would be:

```text
Review the implementation against the approved story, OpenAPI
contract and repository invariants. Focus on authorization,
backward compatibility and missing behavioral tests.

Report concrete findings with evidence. Separate defects from
optional improvements. Do not change requirements or approve
the PR on my behalf.
```

This example illustrates how to define a review boundary rather than a new official BMAD command.

At epic completion, the [retrospective workflow](https://docs.bmad-method.org/learn/finish-an-epic/) uses the delivered changes and verification evidence to surface remaining issues and assess whether the epic achieved its intended result. Its report is an input to engineering decisions, not a substitute for them.

## Right-size the process

A central design choice in current BMAD is that the amount of planning should match the uncertainty and risk of the change.

| Change | Suggested route |
| --- | --- |
| Typo or formatting fix | Ordinary coding agent |
| Small, well-understood bug | Interactive build |
| Endpoint with an agreed contract | Focused plan and implementation |
| New module crossing API, SDK and frontend boundaries | Requirements, architecture and stories |
| Large migration | Shared contracts, dependencies and staged delivery |
| Multiple independent epics | Coordinated workers and isolated worktrees |

The examples are engineering recommendations consistent with the [method overview](https://docs.bmad-method.org/start/how-bmad-works/), rather than compulsory rules.

A user-interface label fix does not need a product requirements document. Conversely, an authorization model or cross-service contract should not be invented by an unattended coding agent simply because the implementation is small.

Use uncertainty, blast radius, dependencies and verification difficulty to decide how much process is needed.

## Common failure modes and limits

- **Role theater:** assigning names to agents without changing their instructions, context or responsibility boundaries.
- **Document theater:** generating lengthy specifications nobody validates or maintains.
- **Specification drift:** implementing against an outdated requirement or silently changing the contract to match the code.
- **False independence:** treating multiple AI reviewers as proof that no defect exists.
- **Premature parallelism:** splitting work before shared decisions and dependencies are resolved.
- **Automatic acceptance:** confusing a completed build or favorable review with permission to merge or deploy.
- **Excessive process:** spending more time and tokens on coordination than a small change warrants.
- **Tool mismatch:** expecting unattended execution when the coding tool lacks required subagent capabilities.
- **Version confusion:** copying legacy v6 commands into a v7 installation.

BMAD can structure investigation and provide opportunities to catch these problems. It cannot remove the need for accurate requirements, sound architecture, trustworthy verification and human accountability.

## Relationship to other engineering approaches

BMAD brings together many practices that are useful independently:

| Existing practice | Relationship to BMAD |
| --- | --- |
| Spec-anchored development | Implementation grounded in agreed requirements |
| Context engineering | Role-specific and task-specific context |
| Reusable workflows | Skills for planning, building and reviewing |
| Shared engineering artifacts | Durable specifications and ticket state |
| Hierarchical agent teams | Coordination and delegation between specialist roles |
| Progressive disclosure | Load skills and context when needed |
| Git worktrees | Isolation for parallel development |
| Quality gates and blast-radius control | Verification, review and staged acceptance |
| Human-in-the-loop | Explicit decision and acceptance boundaries |
| Version Everything | Repository-backed decisions and delivery artifacts |

Compared with GitHub Spec Kit, BMAD places more emphasis on organizing the broader product-to-delivery process, including specialist roles and retrospectives. Spec Kit is more directly centered on converting specifications into planned implementation. OpenSpec, Superpowers and custom repository workflows are other approaches worth considering when only part of this broader process is needed. A detailed feature-by-feature comparison of these tools was not conducted in this session.

An independent June 2026 preprint, [From Prompt to Process](https://arxiv.org/abs/2606.04967), characterizes BMAD in terms of agent-driven agile planning and compares it with other operational frameworks. It examined an earlier version, so it is useful for understanding the conceptual landscape, not for verifying current v7 commands or proving its superiority.

## Should an established team adopt BMAD?

An experienced team may already have many of the components: issue tracking, specifications, OpenAPI contracts, repository rules, CI, independent AI review and PR risk scoring.

Replacing these with a complete external process is not automatically beneficial. A selective adoption can preserve the existing source of truth and introduce only missing capabilities:

- Better handoffs between planning and coding agents.
- Dependency-aware story selection.
- Bounded autonomous implementation.
- Independent review perspectives.
- An explicit distinction between implementation completion and acceptance.
- Evidence-backed retrospectives.

An optional small evaluation is to compare the existing workflow with BMAD on similar, bounded changes using the same model and verification environment. Measure human intervention, elapsed time, token usage, rework, defects and missing requirements rather than simply counting generated commits. This is a proposed evaluation, not an executed benchmark.

The research reviewed during this session did not establish reliable independent comparative measurements for BMAD v7.2.1. Its documented capabilities are real features; improvements in delivery speed, defect rates or costs remain hypotheses to evaluate in a particular codebase.

The central lesson is that BMAD scales the engineering process surrounding agents, not the intelligence of an individual model. Its value depends on whether the structure reduces uncertainty and coordination errors enough to justify its overhead.

## Sources and further reading

Official product documentation and repository passages were checked on 9 December 2026.

- [BMAD-METHOD — official repository and README](https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md) — scope, licensing, modularity and customization.
- [GitHub release history](https://github.com/bmad-code-org/BMAD-METHOD/releases) — v7.2.1 (7 December 2026) and v7.2.0 (4 December 2026).
- [How BMad Works](https://docs.bmad-method.org/start/how-bmad-works/) — roles, sizing and routes.
- [How to Install BMad](https://docs.bmad-method.org/start/install-bmad/) — installation and tool prerequisites.
- [The Ticket Tree](https://docs.bmad-method.org/reference/ticket-tree/) — dependency and status model.
- [Skills and Agents](https://docs.bmad-method.org/reference/skills-and-agents/) — available workflow skills.
- [Build and Verify](https://docs.bmad-method.org/build/build-and-verify/) — build and Git workflow.
- [Autonomous Development Loops](https://docs.bmad-method.org/build/autonomous-development-loops/) — unattended workers and safety boundaries.
- [Review a Change](https://docs.bmad-method.org/build/review-a-change/) — review depths and lenses.
- [Finish an Epic](https://docs.bmad-method.org/learn/finish-an-epic/) — retrospective and acceptance.
- Sanderson Oliveira de Macedo, [From Prompt to Process: a Process Taxonomy and Comparative Assessment of Frameworks Supporting AI Software Development Agents](https://arxiv.org/abs/2606.04967), 3 June 2026 — comparative preprint; not a current-version effectiveness benchmark.

No installation, code execution or controlled BMAD evaluation was performed during the learning session. The Content Library scenario and sample review instruction are illustrative.
