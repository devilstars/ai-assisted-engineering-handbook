---
title: "Specification-based delivery — GitHub Spec Kit"
tags:
  - ai-engineering
  - specification-driven-development
  - spec-kit
  - coding-agents
  - delivery-workflows
last_verified: "2026-12-03"
---

# GitHub Spec Kit

[Learning roadmap](../../ROADMAP.md)

GitHub Spec Kit is an open-source toolkit that turns specification-driven development (SDD) into a structured, reusable workflow for AI coding agents. Its purpose is to make important requirements and engineering decisions explicit before an agent turns them into code, when changing those decisions is still relatively cheap.

Spec Kit does not replace Claude Code, Codex or GitHub Copilot. It supplies the process through which an agent moves from human intent to a specification, technical design, implementation tasks, code and verification. For an experienced engineer, its main potential benefit is making a good individual development process repeatable across features, sessions, agents and teams.

## The mental model: separate decisions from implementation

Imagine adding article favorites to a content library with a Symfony API, a shared TypeScript SDK and a Nuxt frontend. This is an illustrative scenario, not an experiment performed against a real repository.

Without a structured specification workflow, you might ask:

```text
Add a favorites feature to the content library. Users should be able
 to save articles and view their favorites. Implement the necessary
 backend, SDK and frontend changes. Follow existing conventions and add tests.
```

A capable coding agent can work with this request. The problem is that several decisions remain implicit: whether repeated saves create duplicates, whether inaccessible articles can be saved, what happens when access is revoked or restored, whether pagination is needed, whether add/remove operations are idempotent and how different interfaces synchronize their state.

Unless the agent asks, it may decide these things during implementation. Its assumptions then become distributed across database migrations, PHP code, OpenAPI definitions, SDK methods, Vue components and tests. Discovering a wrong assumption during code review may mean changing all of them.

With Spec Kit, the engineer and agent make those decisions in stages:

```text
Feature request
    ↓
Functional specification  → review behavior
    ↓
Technical plan            → review design
    ↓
Implementation tasks      → review coverage
    ↓
Code and tests
    ↓
Verification              → repair gaps if needed
```

The benefit is not the number of Markdown files produced. It is the separation of product decisions, architecture decisions and execution, with opportunities to inspect each before proceeding. Each stage should reduce uncertainty for the next one.

A direct prompt is still appropriate for many small tasks. An experienced engineer can also apply this separation manually without installing Spec Kit.

## Methodology, artifacts and tooling are different things

| Layer | Responsibility |
|---|---|
| Specification-driven development | The engineering methodology: establish intent and use it to guide design, delivery and verification. |
| Engineering artifacts | Durable or temporary representations of requirements, decisions and tasks. |
| Spec Kit | A maintained implementation of a structured process for creating and consuming those artifacts. |
| Claude Code / Codex | The agent and execution environment that interpret instructions, inspect the repository and perform work. |

Spec Kit has no proprietary model that makes programming inherently better. It provides instructions, templates, scripts, project state conventions and reusable workflows. These components form a **process harness**: a layer that steers an agent through a defined engineering process.

An equivalent harness can be built with `AGENTS.md`, agent skills, Markdown templates and scripts. Using SDD does not require adopting Spec Kit.

The session's source check on December 3, 2026 identified [v1.4.7](https://github.com/github/spec-kit/releases/tag/v1.4.7), released December 2, as the current release. The project's [history](https://github.com/github/spec-kit/blob/main/docs/history.md) records v1.0.0 on August 21, 2026. Older articles often describe the much smaller 2025 workflow; do not assume that their commands or limitations describe the current release. The contemporary documentation presents an extensible process harness rather than only the original feature-generation pipeline.

## The core feature workflow

The following is the logical sequence described in the session, based on the [official quickstart](https://github.github.com/spec-kit/quickstart.html) and [Agentic SDD reference](https://github.github.com/spec-kit/reference/agentic-sdd.html). It is not a requirement to execute every stage for every change. Constitution is project-level; clarification, checklists and analysis are additional quality gates. Verification and iteration should be proportionate to risk.

| Stage | Purpose | Main output |
|---|---|---|
| `constitution` | Establish project-wide principles | `.specify/memory/constitution.md` |
| `specify` | Define what the feature must do and why | `spec.md` |
| `clarify` | Resolve material ambiguities | Updated `spec.md` |
| `plan` | Design how to implement the feature | `plan.md` and design artifacts |
| `checklist` | Evaluate the quality of requirements | `checklists/*.md` |
| `tasks` | Break the design into executable work | `tasks.md` |
| `analyze` | Check consistency across artifacts | Analysis report |
| `implement` | Execute the tasks | Code, tests and task progress |
| `converge` | Identify remaining implementation gaps | Gap report and additional tasks where needed |

These are logical command names; invocation syntax depends on the agent integration. The following artifact fragments are intentionally shortened illustrations, not exact generated templates or observed command output.

### Constitution: stable project invariants

The constitution captures fundamental engineering rules that apply across features. It should not be a restatement of the requirements of one feature.

For example:

```markdown
# Project Constitution

## Authorization
All access to user-owned resources must be authorized on the backend.
Frontend visibility is not an authorization mechanism.

## API Compatibility
Public API changes must preserve compatibility with supported clients.

## Shared Contracts
API changes must be reflected in OpenAPI and the shared TypeScript SDK.

## Verification
Behavior changes must have appropriate automated regression tests.
```

These principles are similar to project invariants. They prevent an agent from reconsidering fundamental decisions on every task. A constitution is still a textual steering mechanism, not an enforcement mechanism. Back it with tests, static checks and other executable controls when possible.

Avoid duplicating or contradicting existing repository instructions. Establish which document owns each rule; a constitution can complement `AGENTS.md`, rather than replacing all repository guidance.

### Specify: define observable behavior

The specification describes what users and the system should experience, without prematurely deciding implementation details.

```markdown
# Article Favorites

## User Story
As a library user, I want to save articles to my favorites
so that I can find them later.

## Functional Requirements
- FR-001: Users can add accessible articles to their favorites.
- FR-002: Users can remove saved articles.
- FR-003: Repeated saving must not create duplicate favorites.
- FR-004: Users cannot access another user's favorites.
- FR-005: Articles that are no longer accessible must not appear
  in the favorites list.

## Acceptance Scenario
Given a user has already saved an article,
when the user saves it again,
then exactly one favorite exists.
```

Notice the absence of Doctrine entities, controller names, HTTP methods, Pinia stores or Vue component names. Those are design decisions. The specification makes desired behavior reviewable without reading implementation code.

### Clarify: resolve ambiguities before they become code

The agent examines the specification for decisions that have not been made. For example:

> If access to a saved article is revoked and later restored, should the article automatically return to the user's favorites?

Possible policies are to retain the relationship but hide the inaccessible article, delete the relationship when access is revoked, or keep the article visible with an unavailable status. Each has different product and access-control implications. They are not interchangeable simply because all are technically feasible.

Suppose the engineer chooses the first option. Record that in `spec.md`: retain the relationship, do not expose inaccessible articles, and restore their visibility when authorized access returns. The decision must not exist only in the chat history.

The agent can identify ambiguities and explain options. The human should retain ownership of consequential product, security and compatibility decisions. It is reasonable to delegate low-risk choices within established conventions.

### Plan: translate behavior into engineering design

Once the requirements are sufficiently clear, inspect the repository and choose an implementation approach.

```markdown
# Implementation Plan

## Backend
- Reuse the existing article access policy.
- Persist the relationship between users and saved articles.
- Enforce uniqueness at the database level.
- Filter inaccessible articles when reading favorites.

## API
- Define idempotent add/remove operations.
- Extend the OpenAPI contract.
- Preserve existing article endpoints.

## SDK
- Expose typed favorites operations.

## Frontend
- Reuse the existing article card component.
- Add a favorites view.
- Synchronize favorite state after mutations.
```

The plan should express the technical decisions that matter, not prescribe every file, class or variable unnecessarily. In an established monorepo, it should favor discovering and reusing existing components, policies and contracts over generating parallel abstractions.

The real workflow may produce additional design artifacts, depending on the project and template. Review them according to their value, not their quantity.

### Checklist: evaluate the requirements themselves

A particularly useful distinction in Spec Kit is that a requirements checklist is not simply a post-implementation test checklist. It asks whether the requirements are sufficiently complete, clear and usable.

```markdown
- [ ] Is repeated saving behavior explicitly defined?
- [ ] Is access revocation and restoration behavior specified?
- [ ] Is ownership isolation unambiguous?
- [ ] Is the expected empty state defined?
```

| Requirements quality check | Implementation test |
|---|---|
| Is repeated saving behavior defined? | Does repeated saving avoid duplicates? |
| Are access rules unambiguous? | Does the API reject unauthorized access? |
| Is the empty state specified? | Does the UI render the correct empty state? |

The first evaluates the description of intent. The second evaluates the delivered behavior. Passing one does not imply passing the other. The reviewer is responsible for evaluating the checklist; checking a box is not evidence that the feature works. See the [official agentic SDD reference](https://github.github.com/spec-kit/reference/agentic-sdd.html).

### Tasks: turn the design into executable work

A task list derives from the specification and plan, not from a fresh interpretation of the original request.

```markdown
- [ ] T001 Define API contracts.
- [ ] T002 Implement favorites persistence.
- [ ] T003 Implement authorized API operations.
- [ ] T004 Add backend regression tests.
- [ ] T005 Extend the shared TypeScript SDK.
- [ ] T006 Implement favorites UI.
- [ ] T007 Verify end-to-end behavior.
```

This abbreviated example does not prescribe a mandatory testing order. In a real project, tests can precede implementation, be developed alongside it, or be organized around a vertical slice. Tasks should have meaningful dependencies and completion criteria. Avoid unnecessary microtasks that merely tell the agent how to write each line of code.

### Analyze: cross-artifact consistency before execution

Suppose the specification requires hiding inaccessible articles, but the technical plan only says to retrieve all favorites, and the task list contains no work to enforce access at read time.

The analysis should identify FR-005 as missing coverage. The engineer can then correct the plan and tasks before implementation begins. If the specification itself is wrong, correct the specification first and propagate that decision downstream.

`analyze` is a read-only review of the artifacts, not a formal proof that the requirements and design are consistent. An LLM can miss contradictions or produce false positives. Use independent review for high-risk features and executable checks where feasible.

### Implement: execute in manageable increments

The agent now works from explicit requirements, a design and ordered tasks. A full workflow does not imply that the entire feature must be implemented in one enormous session.

For example, you can implement a backend slice and verify authorization, persistence and API behavior before extending the SDK and frontend. Alternatively, a narrow end-to-end tracer bullet can expose integration problems earlier. Both approaches can coexist with test-driven development and red–green–refactor.

A natural agent instruction would be:

```text
Implement only the backend phase of the approved favorites plan.
Read the constitution, spec, plan and tasks first. Reuse existing
access policies and API conventions. Run relevant regression tests.
Report any requirement that cannot be satisfied without changing
an approved decision. Do not start the SDK or frontend phase.
```

This instruction is an illustrative way of constraining a session, not a special Spec Kit command.

### Converge: compare implementation with intent and repair gaps

The contemporary workflow includes a convergence stage beyond the original four-stage feature pipeline. It compares the implementation against the agreed artifacts and can identify additional work needed to close gaps.

```text
Implement → Converge → gaps found? → additional tasks → Implement
                           |
                           no
                           ↓
                      Review / PR
```

This is an agent feedback loop: implementation, evaluation and repair. For example, convergence might identify that inaccessible favorites are correctly filtered by the API but that no regression test covers access restoration.

A converged status is not a guarantee of correctness, security or production readiness. An agent's assessment is separate from independent code review, CI checks and actual test results. A human or an independently constrained reviewer should evaluate important evidence.

## How Spec Kit connects to coding agents

Spec Kit distinguishes its own installation/initialization CLI from the instructions invoked inside a coding agent.

The following installation command was cited from the [v1.4.7 release](https://github.com/github/spec-kit/releases/tag/v1.4.7) during the session:

```bash
uv tool install specify-cli \
  --from git+https://github.com/github/spec-kit.git@v1.4.7
```

A new project can be initialized with:

```bash
specify init my-project
```

The initialization process allows selection of an agent integration. Existing repositories have an adoption path; the session did not inspect that procedure in detail or run these commands. Consult the current [integration CLI reference](https://github.github.com/spec-kit/integrations/cli.html) before modifying an established repository.

Inside Codex, the session identified skill-style invocation such as:

```text
$speckit-specify
Add article favorites to the content library.
Users must be able to save, remove and view favorite articles.
```

Dotted slash-command notation appears in the documentation for supported command integrations:

```text
/speckit.specify Add article favorites to the content library.
```

These are not Bash commands. They invoke installed agent instructions; the exact spelling and availability depend on the integration and its configuration. Do not assume one notation works identically in every Claude Code or Codex setup.

Conceptually, a stage loads its instructions, identifies the relevant project rules and artifacts, runs helper scripts where required, performs reasoning, and writes or reports its output. The session covered this architecture at a conceptual level, not the exact internal scripts or installation layout.

### A structured process is not deterministic reasoning

| Relatively deterministic operations | Model-dependent operations |
|---|---|
| Create a directory | Interpret human requirements |
| Locate an active feature using configured conventions | Identify ambiguities |
| Load a template | Choose a technical design |
| Write a file or execute a script | Generate and evaluate tasks |

Scripts can reliably perform mechanical operations when inputs and environments are valid. The model may still make different decisions across runs with identical prompts. It may also fail to follow instructions or invoke a required script. Spec Kit standardizes the shape of the workflow; it does not make the entire workflow deterministic.

This is why explicit review boundaries and executable validation remain necessary. Do not equate the presence of a skill or a quality gate with successful enforcement.

## Specification lifecycle: what should survive delivery?

Spec Kit does not require every generated artifact to become a permanent source of truth. The [persisting specifications guide](https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md) describes several approaches.

| Model | What happens after implementation |
|---|---|
| Flow-back | Specifications, plans, tasks and code can be updated and reconciled as changes occur. |
| Flow-forward | Completed artifacts remain historical records; subsequent changes get new specifications. |
| Living spec | The functional specification remains current; plans and tasks are derived working artifacts. |
| Constitution-only | Temporary feature artifacts may be archived or removed; durable knowledge lives elsewhere. |

The session noted that Spec Kit's own repository follows a constitution-only approach, excluding `specs/` from version control while retaining durable documentation, tests and contributor instructions. This is an example of a repository policy, not a requirement for users of the toolkit.

Spec Kit therefore should not automatically be equated with spec-as-source, where specifications are the authoritative input for continuously deriving implementation.

For an established Symfony/Nuxt monorepo, a reasonable starting recommendation is to retain functional specifications that contain durable business rules, transfer significant technical decisions into ADRs or existing architecture documentation, treat task lists primarily as working artifacts, maintain stable project principles, and preserve OpenAPI and regression tests as verifiable contracts.

The key is to decide what owns each kind of knowledge. If a spec, API contract and implementation disagree, the team needs a reconciliation policy. Keeping all documents without maintaining them creates stale context that can mislead future agents. Deleting all documents without preserving decisions can lose important intent.

## Engineering trade-offs and evidence

The mental model is compelling, but it does not establish that the tool improves productivity or reliability in every project.

Birgitta Böckeler's 2025 practitioner study, [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), reported issues including excessive documentation for a small change, duplication of context already present in the code, ignored instructions, recreation of existing classes, and difficulty calibrating the amount of detail. It questions whether one process should be used for every scale of change.

Colin Eberhardt's November 26, 2025 experiment, [Putting Spec Kit Through Its Paces: Radical Idea or Reinvented Waterfall?](https://blog.scottlogic.com/2025/11/26/putting-spec-kit-through-its-paces-radical-idea-or-reinvented-waterfall.html), reported that his usual incremental approach was roughly ten times faster in his comparison, while Spec Kit did not eliminate implementation errors.

These are useful independent practitioner observations, not controlled population-level evidence. They concern 2025 versions and specific tasks. Later workflow flexibility may address some criticisms, but does not itself demonstrate better results. No comparative experiment with v1.4.7 was performed in this learning session.

### Common failure modes

| Failure mode | Practical response |
|---|---|
| Excessive documentation | Use fewer stages or shorter artifacts for low-risk work. |
| Existing code is ignored or duplicated | Require repository inspection and reuse before approving the plan. |
| Agent makes a consequential assumption | Clarify explicitly and record the decision in the owning artifact. |
| Spec, plan and tasks disagree | Analyze coverage and repair the source of the inconsistency. |
| Tasks become overly prescriptive | Specify outcomes, dependencies and constraints rather than incidental implementation details. |
| Checklist completion is mistaken for testing | Require actual implementation evidence separately. |
| Agent reports convergence prematurely | Run executable checks and independent review. |
| Artifacts become stale | Choose a lifecycle and maintain or archive them accordingly. |
| Full workflow costs more than the change | Use a direct prompt, plan mode or a lighter custom workflow. |

### When to use it

| Change | Suggested starting approach |
|---|---|
| Local CSS fix | Direct prompt and visual verification. |
| Small reproducible bug | Prompt plus a regression test. |
| Simple API endpoint | Short specification or plan mode. |
| Feature spanning API, SDK and frontend | Spec Kit is a good candidate. |
| Authorization model change | Structured workflow plus independent security review. |
| Monorepo architecture migration | Structured design and incremental implementation. |
| Exploratory prototype | Lightweight workflow; avoid fixing uncertain requirements too early. |
| Repeated team delivery process | Consider adapting Spec Kit to team conventions. |

These are recommendations, not official adoption rules. The important variables are the cost of a wrong decision, the number of coupled components, ambiguity, reversibility and the difficulty of verification—not just the expected lines of code.

Spec Kit is also not a replacement for existing engineering practices. CI/CD remains the executable feedback mechanism; code review remains a way to challenge design and implementation; Git provides history and recovery; tests verify behavior. A specification helps these practices share a clearer target.

## Alternatives and adoption decisions

A team already using effective `AGENTS.md` instructions, skills and small planning documents may benefit more from refining that harness than adopting another complete process. A short spec followed by plan mode and regression tests is often enough for moderately complex work.

Spec Kit is worth evaluating when a maintained common workflow, reusable artifacts and consistent handoffs are more valuable than the overhead of adopting its conventions. Kiro, OpenSpec and other structured workflows are alternative candidates, but their current capabilities were not compared in depth during this session. Choose based on artifact ownership, workflow flexibility, integration with the existing repository, reviewability and actual delivery cost rather than the label SDD.

An optional small evaluation is to use the workflow for one real, bounded cross-layer change and compare it with your normal agent-assisted process. Observe the time spent clarifying and reviewing artifacts, implementation rework, token consumption, missed requirements and quality of evidence. A successful demonstration should not be inferred simply from a complete set of generated files.

## Main takeaways

- Spec Kit is a process harness for SDD, not a new coding model or a requirement for practicing SDD.
- Its core value is separating decisions from implementation and making handoffs inspectable.
- Constitution, functional specification, technical plan and task list serve different purposes.
- Requirements checklists, cross-artifact analysis and implementation verification evaluate different things.
- Standardized stages do not make LLM reasoning deterministic or eliminate the need for human decisions.
- Artifact retention is a deliberate engineering policy; not everything must be a living specification.
- Use the amount of process justified by the risk and complexity of the change.

## Sources / Further reading

Primary sources used in the session, checked December 3, 2026:

- [GitHub Spec Kit — official repository](https://github.com/github/spec-kit)
- [Spec Kit v1.4.7 release](https://github.com/github/spec-kit/releases/tag/v1.4.7) — December 2, 2026, as reported in the session.
- [Official Quickstart](https://github.github.com/spec-kit/quickstart.html) — feature workflow and setup.
- [Agentic SDD Reference](https://github.github.com/spec-kit/reference/agentic-sdd.html) — stage semantics and quality gates.
- [Integration CLI Reference](https://github.github.com/spec-kit/integrations/cli.html) — agent integration and invocation.
- [Persisting Specifications](https://github.com/github/spec-kit/blob/main/docs/how-to/persisting-specs.md) — artifact lifecycle models.
- [Spec Kit History](https://github.com/github/spec-kit/blob/main/docs/history.md) — project evolution.

Independent practitioner accounts:

- Birgitta Böckeler, [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), 2025.
- Colin Eberhardt, [Putting Spec Kit Through Its Paces: Radical Idea or Reinvented Waterfall?](https://blog.scottlogic.com/2025/11/26/putting-spec-kit-through-its-paces-radical-idea-or-reinvented-waterfall.html), November 26, 2025.

Coverage boundary: this note preserves the completed conceptual discussion, workflow examples, lifecycle choices and evaluation. Exact internal script behavior, active-feature resolution, existing-repository adoption, extensions, presets, bundles and detailed comparisons with alternative tools were identified as future study topics, not demonstrated capabilities examined in depth. Version and command claims reflect the source check reported in the learning session; no new execution or independent benchmark was performed while preparing this note.
