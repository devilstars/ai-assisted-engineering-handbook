---
title: "Specification-based delivery — Deterministic stages of specification artifacts"
tags:
  - ai-engineering
  - specification-driven-development
  - specification-based-delivery
  - agent-workflows
  - context-engineering
last_verified: 2026-12-01
---

# Deterministic stages of specification artifacts

[Learning roadmap](../../ROADMAP.md)

Deterministic stages of specification artifacts organize software delivery into predictable stages, each with defined inputs, outputs, dependencies, responsibilities and conditions for completion. Instead of asking an AI coding agent to solve an entire feature in one conversation, we progressively establish the decisions that constrain its subsequent work.

This matters because implementing a feature often requires product, architectural and implementation decisions at the same time. An agent can silently make decisions that should belong to the product owner or engineer, leaving them to be discovered during code review. Separating decisions into stages makes these assumptions visible earlier, preserves them outside the agent's context window and makes delegation easier to control.

The central distinction is that **we are not making the language model deterministic; we are making the process in which it operates predictable.**

Specification-Driven Development (SDD) establishes the role of specifications in software development. Specification-based delivery through deterministic stages focuses on how related artifacts are produced, consumed, checked and revised throughout that process. There is no single industry-standard sequence of mandatory artifacts. The explanation here is based on publicly documented engineering practices and tools.

## A concrete example: archiving library content

Consider an illustrative monorepo containing a Symfony API, a TypeScript SDK and a Nuxt frontend. We want administrators to be able to archive library content. This is a hypothetical engineering scenario, not an experiment performed against a real repository.

Without explicit stages, we might give Codex or Claude Code this instruction:

> Implement content archiving in the Library module. Add backend support, update the SDK and implement the frontend UI. Follow existing project conventions and add tests.

The agent must now answer several questions while implementing the feature:

- Who is allowed to archive or restore content?
- Can users still access archived content through a direct link?
- What happens to existing user assignments?
- Should archiving be represented by a timestamp or a status?
- How should the API, SDK and frontend expose the operation?

These questions belong to different decision-making layers. Some are product requirements, some are architecture decisions, and others are details that can safely be delegated. A capable agent may produce a reasonable implementation, but it may also make a reasonable-looking assumption that is wrong for the product.

A staged process separates these concerns:

```text
Functional specification
        ↓
Technical design
        ↓
Implementation tasks
        ↓
Code and tests
        ↓
Verification evidence
```

When the agent implements the frontend, it no longer has to decide whether administrators can restore content or whether existing assignments remain valid. Those decisions were established earlier. Every stage reduces a particular kind of uncertainty, although investigation can still reveal new questions that require revisiting earlier decisions.

## What can actually be deterministic?

A useful mental model is a CI pipeline. The dependencies between jobs and the rules for permitting deployment can be defined programmatically. This does not mean every build succeeds, or that every change produces identical results.

The same distinction applies to specification-based delivery.

| Aspect | What can be guaranteed? |
| --- | --- |
| Stage ordering and dependencies | A workflow engine can enforce declared prerequisites and select eligible stages predictably. |
| Artifact structure | A parser or validator can enforce a schema, required fields and structural rules. |
| Generated artifact content | An LLM can produce different designs or wording from the same inputs. Semantic correctness is not guaranteed. |
| Implementation correctness | Tests, review and other verification provide evidence; a completed workflow alone does not establish correctness. |

A deterministic dependency graph can permit several valid next stages. Determinism does not require that all work follow one linear sequence. If a single execution order is required, the orchestrator must also define how to choose between simultaneously eligible stages.

### Three levels of process control

The following is a practical explanatory classification, not a standardized SDD maturity model.

| Level | Mechanism | Limitation |
| --- | --- | --- |
| Prompt-based sequence | Tell the agent to write a specification, design and implementation in order. | Compliance depends on the agent following the instruction. |
| Artifact-based workflow | Persist each stage's result and use it as input to later stages. | Files preserve state, but their existence does not guarantee quality or prevent premature implementation. |
| Programmatically enforced workflow | An external mechanism tracks dependencies, validates artifacts and controls permitted transitions or operations. | Enforcement adds complexity and cannot automatically resolve every semantic or product question. |

For an engineer supervising a single coding agent, the second level is often a sensible starting point. Stronger enforcement becomes more attractive when autonomous agents, multiple contributors, sensitive changes or expensive downstream work increase the cost of mistakes. This is an engineering recommendation, not an empirically established threshold.

## Artifact contracts

An artifact is a durable output of an engineering stage: a specification, design, task list, API contract, code change or verification report. It is not necessarily a Markdown file.

An **artifact contract** defines what a stage consumes, what it produces, which decisions it owns, which constraints it must preserve and what qualifies its output for the next stage. This is a process contract rather than a runtime application interface.

Simply creating several documents does not establish meaningful stage boundaries. Each document should have a distinct purpose and an identifiable consumer.

### Stage 1: functional specification

The question is **what should the system do?**

An illustrative `spec.md`:

```markdown
# Content archiving

## Requirements

R1. Administrators can archive content.
R2. Archived content is excluded from the default content listing.
R3. Existing user assignments remain valid.
R4. Administrators can restore archived content.
R5. Regular users cannot archive or restore content.

## Out of scope

- Permanent deletion
- Automatic archiving
```

The functional specification establishes behavior, scope and constraints. It should not unnecessarily prescribe Symfony services, Vue composables or internal class names.

Requirement IDs are useful because later artifacts can refer to stable decisions rather than repeating their wording. They are optional for a tiny change but valuable when several components or agents must remain aligned.

The example is intentionally incomplete: it still needs clarification about direct-link access and whether preserving assignments also guarantees continued access to the assigned content. A real specification should resolve those questions before approval if they affect the design.

**Exit condition:** consequential product decisions are resolved, scope is clear, and requirements are sufficiently precise to implement and verify. Remaining uncertainty is explicitly recorded and classified as blocking or non-blocking.

### Stage 2: technical design

The question is **how should the existing system provide the specified behavior?**

An illustrative `design.md`, assuming the relevant product questions have been resolved:

```markdown
# Technical design

## Persistence

Add nullable archived_at to content records.

## API

POST /contents/{id}/archive
POST /contents/{id}/restore

## Authorization

Reuse the existing content management policy.

## Listing

Exclude archived records by default.

## SDK

Expose archive and restore operations.

## Compatibility

Preserve existing assignments and content IDs.
```

The design consumes the functional specification, repository architecture and engineering rules. It establishes persistence, API behavior, compatibility and other important technical choices. The agent should investigate the actual repository before proposing a design; the examples above assume an appropriate existing authorization policy and are not prescriptions for every Symfony project.

The agent may propose an `archived_at` column rather than a status enum. It may not silently decide to delete existing assignments, because that would violate R3. If repository constraints make R3 difficult to implement, the agent should surface the conflict rather than redefine the requirement.

A detailed OpenAPI contract can be a separate authoritative artifact when the API is shared by the backend, SDK and frontend. Avoid duplicating its entire content in the design document; reference it instead.

**Exit condition:** the design covers the requirements, respects relevant architectural boundaries, addresses dependencies and compatibility, and exposes unresolved risks.

### Stage 3: implementation planning

The question is **in what sequence should the agreed solution be implemented and verified?**

An illustrative `tasks.md`:

```markdown
# Implementation tasks

- [ ] T1. Implement persistence changes for archive and restore.
      Covers: R1, R4

- [ ] T2. Implement archive and restore operations with authorization
      and integration tests.
      Covers: R1, R4, R5

- [ ] T3. Update listing behavior and verify that existing assignments
      remain valid.
      Covers: R2, R3

- [ ] T4. Update the API contract and TypeScript SDK.
      Covers: R1, R4

- [ ] T5. Implement frontend interactions and verify UI behavior.
      Covers: R1, R2, R4, R5
```

This is a coarse task breakdown, not a complete executable plan. For example, the API contract may need to be established before backend implementation so that SDK and backend work share a stable interface. The correct order depends on the repository and delivery strategy. Dependencies should be explicit when they affect execution, rather than inferred from the order of checklist items alone.

The task list decomposes the design into reviewable units. It should not redesign the product or dictate every class, variable and internal method. Leave ordinary implementation details to the coding agent unless a particular choice is an important architectural constraint.

**Exit condition:** requirements are covered, task dependencies are understood, and the planned work has meaningful verification steps.

### Stage 4: implementation

The agent consumes the approved requirements, relevant design decisions and tasks, together with the existing code and repository instructions. It implements the change and its tests.

A staged workflow does not prohibit learning during implementation. If the agent discovers that an earlier decision is infeasible, it should identify the affected artifact and request or propose a revision rather than silently diverge from the specification.

### Stage 5: verification

Verification asks whether the delivered behavior matches the accepted requirements and constraints. Its output is evidence: relevant test results, contract validation, review findings, manual observations where necessary, and explicit gaps or failures.

A checked task box, an agent's statement that a feature is complete, or a passing test suite that never exercises R3 is not sufficient evidence that all requirements are satisfied.

### Decision ownership at a glance

| Decision | Primary owner or artifact |
| --- | --- |
| Whether archived content can be restored | Functional specification |
| What happens to existing assignments | Functional specification |
| Timestamp versus status enum | Technical design |
| API endpoints and payloads | Technical design / authoritative API contract |
| Dependencies between backend and SDK work | Implementation plan |
| Local variable or private helper names | Implementation |
| Whether R3 is satisfied | Verification evidence evaluated against the specification |

The artifacts organize decisions, not merely documents. Humans retain responsibility for product semantics, risk acceptance and consequential architectural trade-offs. Agents can investigate, draft, identify inconsistencies and implement within those boundaries.

## Artifact dependency graphs: deterministic does not mean linear

Some artifacts can be produced independently after a shared prerequisite. Others need several upstream decisions before they can be meaningfully completed.

A dependency graph models these relationships. A directed acyclic graph (DAG) is a graph in which dependencies point in a direction and cannot form a cycle. It allows eligible work to be identified without requiring every artifact to be created in a single fixed order.

[OpenSpec's documentation](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) describes a schema-based approach to artifacts and their dependencies. The standard spec-driven schema discussed in the session can be represented as follows:

```text
              Proposal
              /      \
             v        v
        Specification  Design
             \        /
              v      v
                Tasks
```

Here, both specifications and design require the proposal. Tasks require both specifications and design. This does not imply that design is semantically independent of requirements; it describes the prerequisites declared by this particular workflow schema. A team may choose a stricter dependency if its process requires approved requirements before design.

A shortened example of the OpenSpec schema structure inspected during the session:

```yaml
name: spec-driven
artifacts:
  - id: proposal
    generates: proposal.md
    requires: []

  - id: specs
    generates: specs/**/*.md
    requires: [proposal]

  - id: design
    generates: design.md
    requires: [proposal]

  - id: tasks
    generates: tasks.md
    requires: [specs, design]
```

This is an explanatory excerpt, not a complete configuration to install or run.

The [OpenSpec artifact graph implementation](https://github.com/Fission-AI/OpenSpec/blob/main/src/core/artifact-graph/graph.ts) inspected during the session used Kahn's algorithm for topological sorting, with declaration order used to resolve ties predictably. Topological sorting produces an ordering in which prerequisites precede their dependents. It is ordinary software logic, not an LLM instruction.

A simple readiness example:

| Existing artifacts | Next eligible artifacts under the example graph |
| --- | --- |
| None | Proposal |
| Proposal | Specs, Design |
| Proposal, Specs | Design |
| Proposal, Design | Specs |
| Proposal, Specs, Design | Tasks |
| All four | No remaining artifact-generation stage in this graph |

This table reproduces the teaching example from the session; it is not an executed OpenSpec integration test. In particular, existence is not equivalent to approval.

Alternative sequencing is also legitimate. [Kiro's feature specification documentation](https://kiro.dev/docs/specs/feature-specs/) describes Requirements-First and Design-First workflows. The right dependency structure depends on what must be learned or decided before subsequent work becomes safe.

## Created does not mean validated or approved

A particularly important failure mode is interpreting the existence of a specification artifact as evidence that the underlying decisions are correct.

```text
Created → Validated → Approved
```

- **Created:** the expected artifact exists.
- **Validated:** it satisfies the checks defined for it.
- **Approved:** the responsible decision-maker has accepted the relevant decisions, whether through human review or an explicitly authorized approval policy.

These states can be separate even if a particular tool represents only some of them. The [OpenSpec artifact graph specification](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/artifact-graph/spec.md) inspected in the session describes completion in terms of matching files in the filesystem. That mechanism alone does not establish that the artifacts are semantically correct or approved. It should not be confused with every validation capability offered by the tool.

For example:

```markdown
R1. Administrators can archive content.
R2. Archived content is inaccessible to users.
R3. Users retain access to their assigned content after it is archived.
```

All three requirements may satisfy a structural schema, yet R2 and R3 appear to conflict unless an exception or a more precise meaning of access is defined. The workflow engine cannot resolve this product decision simply by recognizing that `spec.md` exists.

### Quality gates

A quality gate is a condition that must be satisfied before the workflow permits a consequential transition. The term is useful only if we can say what is checked and what happens on failure.

Structural checks can be programmatic: unique requirement IDs, valid references, required sections, expected files and a valid OpenAPI document. Semantic checks are harder: whether requirements contradict each other, whether a design really preserves compatibility, and whether a test verifies the intended behavior rather than an accidental implementation detail.

An agent can help with semantic review, but its conclusions remain fallible. Independent review can expose errors that the authoring agent missed. Human judgment remains necessary for unresolved product questions and risk acceptance.

[GitHub Spec Kit](https://github.github.com/spec-kit/quickstart) distinguishes artifact generation from clarification, requirements-quality checks and cross-artifact consistency analysis. Such checks are useful review mechanisms, not mathematical proofs of correctness.

## Traceability and changing upstream decisions

Traceability means being able to connect a requirement to the decisions, tasks and evidence that implement it. The R1–R5 references in the example task list are a lightweight starting point. References alone do not prove coverage; the referenced tasks and tests must actually address the requirement.

For instance, R3 can be linked to the design's compatibility decision, T3 and a test that demonstrates existing assignments remain valid after archival. The benefit is that a reviewer can investigate an individual requirement without rereading every document or relying on chat history.

The session introduced **artifact invalidation** as a related next subject, but did not explore it in depth or verify particular tools' automatic invalidation capabilities. The practical implication follows from the dependency model: when an upstream decision changes, downstream artifacts may need review even if their files still exist.

For example, changing R3 from preserving assignments to revoking them would require reconsidering the technical design, relevant tasks, code and tests. A graph can identify potentially affected artifacts; it cannot determine by itself which semantic changes are necessary. Marking affected work for review is safer than treating previously approved artifacts as automatically current. Equally, a spelling correction need not force a full redesign.

Do not assume that a filesystem-based completion mechanism automatically implements semantic invalidation. The interactive dependency demonstration in the session removed downstream completion when a prerequisite was unchecked; it was a teaching model, not evidence that OpenSpec behaves exactly that way.

## Applying the technique with Codex or Claude Code

A lightweight implementation can use ordinary repository files and separate agent requests. A specialized SDD framework or custom orchestration engine is not required.

```text
specs/
└── content-archiving/
    ├── spec.md
    ├── design.md
    └── tasks.md
```

The exact file layout is a convention, not a requirement. Keep artifacts near the work they govern, and reference existing project rules and canonical contracts instead of copying them.

For example, the following instruction delegates the technical design stage:

```text
Work on the technical design stage of the content archiving feature.

Inputs:
- specs/content-archiving/spec.md
- Existing repository architecture
- Repository engineering guidelines

Output:
- specs/content-archiving/design.md

Investigate the existing implementation before proposing changes.

Cover all functional requirements, relevant architectural boundaries,
API compatibility, persistence and authorization.
Reference requirement IDs where appropriate.

Do not introduce new product behavior or silently modify existing
requirements. If a requirement is ambiguous or conflicts with the
current architecture, surface the issue for discussion.

Do not modify application code or generate implementation tasks
at this stage.

Finish by identifying unresolved decisions and risks.
```

This establishes inputs, output, authority boundaries and a completion expectation. The human can review the design before commissioning the task plan. A fresh agent session can subsequently use the approved artifacts without needing the full original conversation.

This is **soft enforcement**: the instruction constrains intended behavior but does not technically prevent an agent from editing application code. Separate sessions can improve context isolation, but are not an access-control mechanism. Stronger enforcement requires actual controls such as restricted write permissions, an external orchestrator, programmatic validation or a CI gate. Skills and repository instructions can standardize a workflow without necessarily enforcing it.

For a shared Symfony API, SDK and Nuxt application, the practical advantage is that each layer works from compatible decisions. For a shared component library, a component contract and Storybook examples may serve as more relevant artifacts than a large architecture document. The point is to select useful boundaries, not impose the same file structure everywhere.

An optional small exercise is to use the next substantial feature to separate specification and design into two agent requests, then compare the review experience against a normal implementation-first task. Check whether important assumptions become visible earlier, whether the next session can continue from the artifacts alone, and whether the documents create unnecessary review work. No special infrastructure is needed.

## Choosing the right amount of process

| Change | Proportionate workflow |
| --- | --- |
| Small CSS correction | Direct implementation and visual or regression verification. |
| Narrow bug fix | Problem statement, regression test where practical, correction. |
| New API field | Short behavior specification and authoritative contract change. |
| Shared UI component | Component contract, implementation, Storybook and relevant tests. |
| Cross-layer Symfony / SDK / Nuxt feature | Separate requirements, technical design and tasks where decisions warrant them. |
| Authorization or persistence model change | Explicit constraints, reviewed design and stronger verification. |
| Autonomous multi-agent delivery | Explicit dependencies, authority boundaries, stage contracts and enforced transitions where justified. |

This is a heuristic, not a proven optimal workflow. A complex bug may require more design work than a straightforward new feature. Consider ambiguity, reversibility, cross-component dependencies, risk and the cost of downstream rework rather than the label of the task alone.

Common mistakes include creating documents that repeat one another, specifying trivial implementation details too early, treating generated files as approved decisions, using an agent's completion claim as verification, and enforcing a rigid linear process that prevents discovery. Another mistake is allowing specifications to become stale while implementation evolves independently.

[Birgitta Böckeler's 2025 practitioner review of SDD tools](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) discusses the ambiguity of the term SDD, non-deterministic agent behavior and the overhead of extensive specification workflows. It is useful independent qualitative evidence, not a controlled study establishing universal productivity gains.

A good rule is to create an artifact only when it preserves a consequential decision, enables a later stage, or provides useful verification. Merge stages or use a shorter document when separating them would only increase ceremony.

## How current tools illustrate the approach

The following comparison reflects the public documentation inspected on December 1, 2026, rather than a benchmark or verification against specific installed releases. Product workflows may change.

| Tool | Representative workflow | Relevant mechanism |
| --- | --- | --- |
| [GitHub Spec Kit](https://github.github.com/spec-kit/quickstart) | Specify → Plan → Tasks → Implement → Converge | Named stages, clarification and consistency checks. |
| [AWS Kiro](https://kiro.dev/docs/specs/feature-specs/) | Requirements → Design → Tasks → Execution, with alternative starting order | Structured feature specifications and task planning. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) | Proposal → Specs / Design → Tasks → Implementation | Configurable artifact schemas and dependency graphs. |

These tools demonstrate that staged artifact workflows exist in practice. They do not establish that one sequence is universally correct, that an agent's outputs are deterministic, or that adopting a particular framework necessarily improves productivity. No live tool execution or comparative experiment was performed in this learning session.

## Key takeaway

Deterministic stages are a way of controlling **which decisions an agent may make, on what evidence, and at which point in delivery**. Persist the important decisions, define the dependencies and exit conditions, distinguish artifact existence from substantive approval, and verify delivered behavior against the specification. Increase the strength of enforcement only when the cost of mistakes warrants it.

## Sources / Further reading

The public sources below were inspected or discussed in the learning session on December 1, 2026. Documentation and repository links refer to moving public versions, not pinned releases or commits. The date in the frontmatter records that session's source check, not a new verification during note conversion.

- [GitHub Spec Kit — Quickstart](https://github.github.com/spec-kit/quickstart). Stage sequence, clarification, checks and convergence.
- [Kiro — Feature Specs](https://kiro.dev/docs/specs/feature-specs/). Requirements-First and Design-First workflows.
- [OpenSpec — Concepts](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md). Artifact schemas and dependencies.
- [OpenSpec — Artifact graph implementation](https://github.com/Fission-AI/OpenSpec/blob/main/src/core/artifact-graph/graph.ts). Graph ordering and deterministic tie-breaking in the inspected source.
- [OpenSpec — Artifact graph specification](https://github.com/Fission-AI/OpenSpec/blob/main/openspec/specs/artifact-graph/spec.md). Dependency and completion-state semantics.
- [Birgitta Böckeler — Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), 2025. Independent practitioner analysis of definitions, workflows and limitations.
