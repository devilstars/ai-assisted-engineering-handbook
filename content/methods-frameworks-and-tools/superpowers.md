---
title: "Specification-based delivery — Superpowers"
tags:
  - ai-engineering
  - specification-based-delivery
  - agent-skills
  - superpowers
  - harness-engineering
last_verified: 2026-12-07
---

# Superpowers

[Learning roadmap](../../ROADMAP.md)

Superpowers is an open-source framework that gives AI coding agents a reusable software development methodology. It helps an agent move from an initial request to a clarified design, an implementation plan, tested changes, review and a verified result.

The reason this matters is that a capable model can produce technically correct code for the wrong requirement. Better models and better prompts help, but neither automatically establishes a disciplined engineering process. Superpowers addresses the process itself.

The project is maintained by Jesse Vincent and Prime Radiant, distributed under the MIT license, and supports multiple coding-agent environments, including Claude Code and Codex. At the time of this research (7 December 2026), the latest published release was [v7.0.2, released 3 November 2026](https://github.com/obra/superpowers/releases/tag/v7.0.2).

## Mental model

Superpowers is neither a new model nor a replacement for your coding agent. It is a layer that shapes how the agent uses its existing capabilities.

```text
Human intent
    ↓
Reusable engineering workflows (Superpowers)
    ↓
Coding agent (Claude Code / Codex)
    ↓
Project repository, tools, tests and Git
```

Several complementary layers are involved:

| Layer | Responsibility |
|---|---|
| Agent harness | Model execution, tools, context and permissions |
| AGENTS.md / CLAUDE.md | Standing project rules and invariants |
| Specification | Desired behavior and accepted decisions for a particular change |
| Implementation plan | How to deliver that change |
| Superpowers | Reusable instructions for conducting the engineering process |
| Tests, CI and review | Evidence that the resulting changes are acceptable |

This connects specification anchoring, clarification before writing, context engineering, reusable workflows, delegation and independent verification. Superpowers packages these practices into a coordinated methodology rather than requiring the engineer to remember and prompt for each one.

## A concrete example: Library favorites

Consider an illustrative monorepo containing a Symfony backend, a shared TypeScript SDK, a UI component library and a Nuxt frontend. We want users to save Library content to favorites.

Without a structured workflow, the initial request might be:

> Implement favorites functionality in the Library module. Update the backend, SDK and Nuxt frontend, and add tests.

A coding agent may immediately start working. However, important behavior is still unspecified:

- Are favorites personal or scoped to a cohort?
- What happens when an item is added twice or removed when absent?
- Does the user need a separate favorites list?
- What happens when someone loses access to a saved content item?
- Should the existing API expose an isFavorite property?
- Should the UI update optimistically?

The agent could make plausible assumptions about all of these, implement them successfully and pass its own tests. That does not establish that it delivered the intended product behavior.

With a structured brainstorming workflow, the conversation might instead start like this:

**Engineer:** Add favorites to the Library module.

**Agent:** Should favorites follow the user across cohorts, or belong to a particular cohort? This changes both persistence and the behavior of the Library screen.

**Engineer:** Favorites are personal across cohorts, but users should only see content they currently have access to.

**Agent:** I propose storing favorites independently of cohort membership, applying existing content authorization rules when retrieving them, and preserving the underlying favorite when access is revoked.

This is an illustrative conversation, not an executed experiment or a claim about any employer's actual codebase.

Notice that we have not yet discussed the PHP entity name, SQL schema or Vue component structure. We first established **the semantics of the feature**. The agent proposed a concrete design, while the human retained authority over the product decision.

## The delivery workflow

The [official Superpowers workflow](https://github.com/obra/superpowers#the-basic-workflow) for substantial work includes the following stages.

1. **Brainstorming.** Understand what is wanted, clarify decisions, consider alternatives and agree on a design.
2. **Workspace isolation.** Where appropriate, create an isolated Git worktree or branch, establish the development environment and verify the baseline.
3. **Implementation planning.** Turn the accepted design into small, concrete tasks with verification steps.
4. **Execution.** After plan approval, choose between native execution and subagent-driven development.
5. **Test-driven development.** Apply Red–Green–Refactor during implementation where appropriate.
6. **Review and verification.** Evaluate the changes, address material issues and collect evidence before claiming completion.
7. **Finish the branch.** Verify the final state, then decide whether to merge, open a pull request, keep the branch or otherwise dispose of it.

This is a conceptual overview, not a rigid state machine. Current versions scale the process to the size and uncertainty of the work. Small changes do not necessarily need every artifact or approval ceremony. TDD and review happen during execution, not merely after the whole implementation is complete.

### Why workspace isolation matters

A Git worktree can let an agent work on a feature without interfering with the developer's current checkout. Establishing a baseline also helps distinguish new failures from pre-existing ones.

Isolation is useful when meaningful changes are being made, but it is not a security sandbox. A worktree does not automatically restrict access to secrets, other files, network services or production systems. Those concerns belong to the agent harness and its permissions.

## Specification and implementation plan

Superpowers distinguishes the agreed design from the plan used by an implementation agent.

### Design document

The design captures the expected behavior, project decisions, constraints and scope. For the favorites example, a deliberately simplified design might be:

```markdown
# Library Favorites — Design

## Goal

Allow users to save library items for later access.

## Behavior

- Favorites belong to an individual user.
- Favorites are shared across cohorts.
- Repeated addition does not create duplicates.
- Removing a missing favorite is safe.
- Only currently accessible content is displayed.

## Decisions

- Reuse existing content authorization rules.
- Preserve stored favorites when access is revoked.
- Use the existing shared SDK.
- Do not introduce a new state management library.

## Out of scope

- Sharing favorites with other users.
- Custom favorite collections.
- Manual sorting.
```

This illustrates the content of a design, not an official mandatory template. An actual design may need more detail, such as error semantics and authorization behavior for each operation.

### Implementation plan

The implementation plan translates the design into concrete engineering work.

```markdown
# Library Favorites — Implementation Plan

## Task 1: Backend persistence and access rules

- Write tests for ownership and duplicate prevention.
- Implement favorites persistence.
- Verify the tests.

## Task 2: API contract

- Implement add, remove and list operations.
- Verify authorization and idempotency.
- Update the OpenAPI contract.

## Task 3: Shared SDK

- Implement typed favorites operations.
- Verify SDK contract tests.

## Task 4: Nuxt integration

- Add the favorite action.
- Implement loading and error states.
- Verify add/remove behavior.

## Task 5: Integration verification

- Verify backend, SDK and frontend integration.
- Run the relevant regression tests.
```

Again, this is intentionally abbreviated. A real Superpowers plan will typically specify relevant files, concrete tests, dependencies and verification steps.

The current [writing-plans skill](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md) asks the planner to check requirement coverage and ensure that likely failure modes have corresponding tests. It also cautions against turning the plan into a lengthy transcription of the entire program: when appropriate, signatures, test names and assertions are sufficient.

For substantial changes, the usual document locations are:

```text
docs/
└── superpowers/
    ├── specs/
    │   └── YYYY-MM-DD-library-favorites-design.md
    └── plans/
        └── YYYY-MM-DD-library-favorites.md
```

These are workflow defaults rather than a requirement that every organization abandon its existing documentation conventions.

| Design | Implementation plan |
|---|---|
| Describes the accepted outcome | Describes how to deliver it |
| Records behavior and decisions | Records tasks and verification steps |
| Relatively stable | Can evolve as implementation knowledge improves |
| Reference for semantic correctness | Instructions for execution |

Splitting API implementation into three tasks rather than two need not alter the design. Changing personal favorites into cohort-specific favorites changes the accepted behavior and therefore needs a design decision.

The specification defines the acceptable result. The plan describes how to achieve it.

## Why a specification alone is insufficient

Even a well-written specification does not guarantee that an agent reads it, covers all requirements, writes meaningful tests, runs those tests, respects scope or critically evaluates its own output.

Superpowers attempts to shape the delivery process, in addition to supplying task context. Independent review and executable checks then reinforce the process.

A useful way to separate these mechanisms is:

- **Specification:** What result is acceptable?
- **Workflow:** What steps should the agent take?
- **Tests and CI:** Which conditions can be checked objectively?
- **Independent review:** What defects or omissions might the executor have missed?

No one layer replaces all the others. For example, passing tests cannot prove that tests cover every relevant requirement. A review cannot correct a deliberately unspecified business rule without a human decision.

## Skills, orchestration and guarantees

Superpowers consists of cooperating Agent Skills, normally represented by a SKILL.md file with optional supporting resources. The [official skills directory](https://github.com/obra/superpowers/tree/main/skills) contains, among others:

| Skill | Role |
|---|---|
| using-superpowers | Guides the selection and use of skills |
| brainstorming | Clarifies intent and prepares a design |
| writing-plans | Creates an actionable implementation plan |
| executing-plans | Executes the plan in the current session |
| subagent-driven-development | Coordinates separate implementers and reviews |
| test-driven-development | Establishes test-first discipline |
| systematic-debugging | Investigates root causes rather than guessing |
| using-git-worktrees | Organizes isolated workspaces |
| requesting-code-review | Obtains feedback on changes |
| receiving-code-review | Evaluates and acts on valid feedback |
| verification-before-completion | Requires evidence before declaring success |
| finishing-a-development-branch | Handles final verification and branch disposition |
| diagnosing-superpowers | Investigates workflow problems from session evidence |
| writing-skills | Develops and evaluates reusable skills |

The important feature is not just having individual instructions for good engineering. The skills refer to one another and guide activity at different stages. A planning skill can direct the agent toward an execution skill; execution skills can require testing and review.

This is workflow composition: the developer need not manually repeat every instruction or invoke every stage.

Plugin integration and bootstrap behavior depend on the host agent. The framework includes supporting infrastructure, not merely prose, but Markdown instructions alone do not constitute a deterministic workflow engine. A model can ignore them, select the wrong skill, forget relevant context or claim that a required action happened when it did not.

The distinction matters when designing critical controls. Use agent instructions to encourage a workflow; use CI, test runners, permission boundaries and deterministic checks where compliance must be enforced.

The session established this high-level architecture, but did not deeply examine individual host bootstrap hooks, compaction handling or every helper script.

## Native execution versus subagent-driven development

Modern Superpowers supports two execution approaches, documented in the [writing-plans](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md) and [subagent-driven-development](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md) skills.

### Native execution

The primary agent implements the tasks in the current session, followed by a separate final review.

This reduces dispatch and context duplication. It is a good candidate for smaller work and tightly coupled tasks where the executor benefits from keeping its accumulated context. An independent reviewer is still valuable, but problems may be discovered later in the process.

### Subagent-driven development

A controller prepares a focused task brief, dispatches an implementer with an isolated context, obtains a review of the work and coordinates fixes as necessary. The workflow includes checking specification compliance and code quality, followed by a broader review of the completed branch.

The conceptual sequence is:

```text
Controller
    ├── Task 1 → implementer → review → corrections
    ├── Task 2 → implementer → review → corrections
    └── Task 3 → implementer → review → corrections
         ↓
    Whole-branch review
```

**Subagent-driven development is not synonymous with parallel execution.** Tasks can proceed sequentially, each in a fresh context. Parallel execution is only appropriate when the work and its dependencies permit it.

Fresh contexts reduce inherited assumptions and context pollution, but do not guarantee unbiased or correct results. The controller must supply the necessary contracts, requirements and relevant repository context. A reviewer may still miss errors or share the same model's biases.

| Consideration | Native | Subagent-driven |
|---|---|---|
| Context | One continuing execution context | Focused contexts per delegated task |
| Review | Independent review at the end | Per-task reviews and final review |
| Token overhead | Generally lower | Generally higher |
| Coordination complexity | Lower | Higher |
| Useful for | Small or tightly coupled changes | Decomposable substantial work with costly mistakes |

For a local Symfony service change, native execution is often the economical choice. For a cross-stack feature, per-task verification may be worth the overhead, particularly when stable API contracts provide clear boundaries. That is an engineering recommendation, not a universal benchmark result.

## Quality assurance during execution

Superpowers emphasizes disciplined feedback loops rather than accepting an agent's claim of completion.

### Test-driven development

Red–Green–Refactor means introducing a test that fails for the intended reason, implementing the smallest change needed to pass it and then improving the code without changing behavior. The failing test provides evidence that the test can detect the missing behavior.

In the favorites example, a useful test would distinguish an unauthorized item from a legitimately accessible saved item. A simple happy-path persistence test would not detect that authorization failure.

TDD is not a substitute for sound test design. A test-first agent can still write shallow tests, test implementation details or encode a misunderstood specification. Exploratory spikes may also warrant a lighter process.

### Debugging, review and verification

Systematic debugging encourages investigation of the root cause before making speculative patches. Review adds another perspective on correctness, scope and quality. Verification requires evidence from actual checks, rather than an unsubstantiated statement that the work is finished.

A practical review could ask:

- Does the diff satisfy the design's authorization and idempotency rules?
- Are the generated SDK and API contract compatible?
- Does the frontend correctly convey loading, failure and success?
- Were the relevant test suites actually run?
- Are there unrelated edits or unnecessary abstractions?

Human review remains especially important for architectural decisions, data exposure, security boundaries and irreversible operations.

## Scaling the workflow to the task

Older descriptions can make Superpowers look like a mandatory full design-and-planning process for every request. Its behavior has evolved.

According to the [release notes](https://github.com/obra/superpowers/releases):

- **v6.3.0 (12 August 2026):** introduced more proportional ceremony, including shorter routes for bounded changes.
- **v7.0.0 (10 October 2026):** redesigned brainstorming to elicit intent and adjust the amount of design work. It also introduced a builder-oriented design check, intended to identify unanswered implementation questions.
- **v7.0.2 (3 November 2026):** refined clarification so questions should be asked when unresolved answers would materially change the result, rather than asking unnecessary process questions.

The [brainstorming skill](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) also recognizes exploratory spikes and situations where the user chooses to skip discussion.

An engineering recommendation for selecting the amount of process:

| Task | Proportionate process |
|---|---|
| Fix a typo | Direct edit |
| Fix a reproducible defect | Root-cause investigation, regression test and verification |
| Add a small optional Vue prop | Brief design agreement and implementation |
| Add an API endpoint | Clarify contract, compact plan and tests |
| Add a cross-stack module | Full design, plan, execution and review |
| Change authorization architecture | Alternatives, explicit invariants, independent review and strong tests |
| Investigate an uncertain technical approach | Time-boxed throwaway spike; incorporate learning before production implementation |

The right amount of process depends on uncertainty, dependencies, reversibility and the cost of an error. Generating two documents and dispatching four agents for a trivial change can be more expensive than the change itself.

## Relationship to other specification-based frameworks

The following is a high-level engineering classification from the learning session, not an exhaustive feature comparison or official taxonomy.

| Framework | Main emphasis |
|---|---|
| GitHub Spec Kit | Structured progression from specification to delivery |
| OpenSpec | Managing specification changes in existing systems |
| AWS Kiro | An integrated spec-driven development environment |
| specs.md | Organizing agentic delivery through flows and artifacts |
| Superpowers | Reusable engineering practices and agent behavior throughout development |

The frameworks overlap. Superpowers also produces design and plan artifacts, but it covers broader activities such as systematic debugging, review feedback, Git isolation and developing reusable skills.

It can complement an existing spec-anchored methodology rather than replace it. For example, a team could retain a canonical OpenAPI contract and its own specification approval process while adopting particular Superpowers practices for implementation and review.

Combining tools requires clear ownership of the workflow and artifacts. Otherwise, two plugins may attempt to run separate brainstorming procedures, create competing decisions or duplicate reviews. Choose one authoritative process for a particular change and reuse complementary skills where they add value.

## Evidence and limitations

The project tests its own infrastructure and agent behavior. Its [testing documentation](https://github.com/obra/superpowers/blob/main/docs/testing.md) distinguishes conventional tests for plugin code from scenario-based evaluations of real coding agents. The latter combine model-based assessment with programmatic post-checks. The project's [AGENTS.md](https://github.com/obra/superpowers/blob/main/AGENTS.md) also requires evidence when modifying behavior-shaping skills.

This is an interesting example of harness engineering applied to a methodology itself. However, testing whether an agent follows a skill is not the same as demonstrating improved real-world maintainability, reliability or delivery economics.

The session also inspected a third-party experiment, [bartek-890/superpowers-evals](https://github.com/bartek-890/superpowers-evals). It reports comparisons with and without Superpowers v6.4.2 on twelve scenarios, using Claude Sonnet 5.5 as both the agent model and judge.

The reported findings were:

- Improved adherence to test-first development and clarification before writing.
- No measurable improvement in some debugging, verification and review-feedback scenarios where the baseline already performed well.
- An average execution cost of approximately 1.33 times the baseline.

These are the experiment author's reported results, not a benchmark we reproduced. The small task set, model-as-judge methodology and older plugin version limit generalization. The cost figure is not a prediction for v7.0.2, Codex or a production monorepo.

The official v7.0.2 release notes also describe improvements in internal brainstorming evaluations. These are useful evidence about the changes in that release but are maintainer-reported and should not be confused with independent measurements.

No sufficiently broad independent production-scale study was established in this session. A sensible interpretation is that Superpowers can reduce particular classes of agent process errors; whether that translates into lower total delivery costs needs local validation.

## Installation and adoption

The following installation methods were verified against the [official installation documentation](https://github.com/obra/superpowers#installation) on 7 December 2026. They are documented commands, not commands executed during the learning session.

### Claude Code

Install through the official Claude plugin marketplace:

```text
/plugin install superpowers@claude-plugins-official
```

### Codex CLI

Open the plugin interface:

```text
/plugins
```

Search for Superpowers and select the installation action.

In the Codex App, the documented route is through Plugins, in the Coding category. Each agent environment needs its own installation.

The framework is evolving, so consult the current documentation before relying on old commands, paths or assumptions about mandatory stages.

### A small optional first experiment

Choose a bounded real task and examine the design workflow before letting the agent write any application code.

```text
Use Superpowers to brainstorm the following feature.

Explore the existing repository and identify relevant
contracts and integration points.

Clarify only decisions that materially affect behavior,
architecture or compatibility.

Do not implement anything yet.

Present the proposed design and its trade-offs for review.
```

Evaluate the design against the existing architecture and the actual user requirements. Did the agent identify important uncertainties? Did it distinguish facts from proposed decisions? Did it avoid irrelevant questions and premature implementation?

When proceeding to implementation, review whether the plan covers each requirement, choose an execution mode proportional to the task, and inspect the actual evidence at the end.

For evaluating adoption over time, compare similar tasks with and without the framework. Track missed requirements, review findings, rework, token usage, elapsed time and human effort. Do not measure success solely by the number of generated artifacts, agents or tests.

## Common failure modes and when not to use the full process

- **Ceremony without value:** documentation and agent dispatch increase cost without resolving uncertainty. Scale the workflow down.
- **False determinism:** treating skill instructions as enforceable policy. Use executable gates for critical invariants.
- **Incorrect specification:** excellent implementation faithfully delivers the wrong behavior. Resolve important semantics first.
- **Overly prescriptive plans:** excessive file-level detail or full code listings make planning expensive and brittle. Include the details that genuinely reduce ambiguity.
- **Insufficient delegation context:** a fresh agent lacks essential interfaces or constraints. Prepare a focused but complete task brief.
- **Review theater:** a reviewer approves a patch based on the executor's summary instead of checking the changes and specification.
- **Test theater:** tests pass but do not exercise critical failure modes. Tie verification to requirements.
- **Competing workflows:** multiple installed frameworks duplicate steps or create inconsistent artifacts. Establish a single source of authority.
- **Unsafe autonomy:** Git worktrees and cooperative instructions are mistaken for permission boundaries. Retain appropriate access controls and human decisions.

For a quick spike, a well-defined tiny change or a simple explanation, the full delivery workflow is generally excessive. For a substantial feature with ambiguous semantics and expensive integration failures, it becomes more attractive.

## Core takeaway

Superpowers adds an engineering methodology to a coding agent. It combines specifications, plans, test-first implementation, independent feedback and reusable skills into a coordinated process.

The most transferable idea is not the particular plugin. It is the separation of **intent, design, execution and verification**, with enough structure to catch errors early and enough flexibility to avoid unnecessary process.

An engineer remains responsible for product behavior, architecture, authorization, project invariants and the final result. Superpowers gives the agent additional engineering discipline; it does not transfer engineering responsibility.

## Sources / Further reading

Sources inspected during the session; verified 7 December 2026 unless a release date is specified.

- [obra/superpowers — official repository, workflow, skills and installation](https://github.com/obra/superpowers).
- [Superpowers releases](https://github.com/obra/superpowers/releases) — particularly v6.3.0 (12 August 2026), v7.0.0 (10 October 2026) and v7.0.2 (3 November 2026).
- [Brainstorming skill](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) — intent elicitation, alternative approaches and proportionate design.
- [Writing plans skill](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md) — decomposition, coverage, plan review and execution handoff.
- [Subagent-driven development skill](https://github.com/obra/superpowers/blob/main/skills/subagent-driven-development/SKILL.md) — task delegation, context isolation and reviews.
- [Testing Superpowers](https://github.com/obra/superpowers/blob/main/docs/testing.md) — conventional tests and agent-behavior evaluations.
- [Superpowers AGENTS.md](https://github.com/obra/superpowers/blob/main/AGENTS.md) — maintainer guidance on skill changes and evaluation.
- [Third-party Superpowers evaluations](https://github.com/bartek-890/superpowers-evals) — limited comparison of v6.4.2 with the no-plugin baseline.

The session focused on the framework's mental model and delivery workflow, not a complete implementation-level audit of every skill or integration. No installation, code implementation or benchmark execution was performed.
