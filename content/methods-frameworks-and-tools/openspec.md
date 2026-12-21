---
title: "Specification-based delivery — OpenSpec"
tags:
  - ai-engineering
  - specification-driven-development
  - openspec
  - coding-agents
last_verified: 2026-12-03
---

# OpenSpec

[Learning roadmap](../../ROADMAP.md)

OpenSpec is a specification-driven development toolkit that organizes software delivery around changes to the agreed behavior of a system. Its distinguishing feature is a persistent set of specifications and a structured mechanism for proposing, implementing, and incorporating changes to those specifications.

This matters when coding agents work on a long-lived application. An agent can implement a feature successfully today, but another agent working three months later needs to know which aspects of that behavior are intentional, which constraints must survive a refactor, and what the next change is supposed to alter. OpenSpec gives this knowledge a durable home in the repository instead of leaving it scattered across conversations, tickets, pull requests, and implementation details.

## The mental model: current behavior plus proposed changes

OpenSpec separates three things:

- **Specs:** the currently agreed behavioral requirements of the system, organized by capability.
- **Changes:** active proposals to add, modify, remove, or rename requirements, together with the artifacts needed to deliver them.
- **Archive:** historical records of completed changes.

A capability is a coherent area of behavior, such as content access, authentication, or personal bookmarks. It need not correspond to a service, package, or framework module.

The basic lifecycle is:

```text
Current specifications
        |
        v
Proposed change (delta specifications)
        |
        v
Implementation and verification
        |
        v
Integrate requirements and archive change
        |
        v
Updated current specifications
```

The analogy with Git is useful: instead of rewriting the entire description of the system, a change expresses a difference relative to a baseline. The difference is about requirements rather than source lines. Unlike Git, however, this mechanism does not automatically establish that the specifications accurately describe the running system.

The permanent specifications represent agreed behavior, not an independently measured snapshot of production. Their accuracy depends on engineering discipline.

See the [official concepts documentation](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) and [repository](https://github.com/Fission-AI/OpenSpec).

## A realistic example: adding bookmarks to a content library

Consider an existing Symfony API, TypeScript SDK, and Nuxt frontend. Users can browse published content they are authorized to access. A new task asks for personal bookmarks and a bookmarked-only filter.

Without OpenSpec, a reasonable instruction might be:

```text
Add bookmarks to the Content Library.
Implement the backend API, update the SDK,
and add bookmark controls and a bookmarked-only filter.
```

A competent agent may inspect the code, clarify requirements, write tests, and deliver an excellent implementation. The problem is not that this workflow cannot work. The problem is what remains after the task is completed.

Suppose a later task introduces sharing of bookmarked content. A new agent must discover whether bookmarks are private, whether inaccessible content can be bookmarked, whether bookmarks synchronize across devices, and what happens when access is revoked. Code and tests provide evidence, but they do not always distinguish intended behavior from accidental implementation choices.

With OpenSpec, bookmarking becomes a proposed change to the agreed Content Library behavior. The requirements are reviewed, implementation follows, and the accepted requirements become part of the persistent specification. Future agents can start with those requirements and then inspect the relevant code and tests.

This is the useful distinction between task-oriented delivery and change-oriented delivery: the task ends, but the behavioral contract remains.

All examples in this note are illustrative. No application was built, CLI commands executed, or implementation tested during the learning session.

## Repository structure

A simplified monorepo might contain:

```text
monorepo/
├── backend/
├── frontend/
├── sdk/
├── packages/
└── openspec/
    ├── config.yaml
    ├── specs/
    │   ├── authentication/spec.md
    │   ├── content-library/spec.md
    │   └── user-profile/spec.md
    └── changes/
        ├── add-content-bookmarks/
        │   ├── proposal.md
        │   ├── design.md
        │   ├── tasks.md
        │   └── specs/
        │       └── content-library/spec.md
        └── archive/
```

The two `content-library/spec.md` files have different responsibilities. The one under `openspec/specs/` contains the accepted requirements. The one inside the active change contains only proposed changes to those requirements. The active change can be reviewed and revised without immediately modifying the baseline.

This layout is an example, not a prescription for every monorepo. Capability boundaries should reflect meaningful behavior rather than mechanically reproduce the directory tree.

## Delta specifications

A delta spec is a structured description of the changes required to an existing specification. It is not a generic Markdown diff.

For example, the current `openspec/specs/content-library/spec.md` could contain:

```markdown
## Purpose

Provide authorized users with access to published library content.

## Requirements

### Requirement: Browse published content

The system SHALL allow users to browse published content
they are authorized to access.

#### Scenario: Browse available content

- **WHEN** an authorized user opens the library
- **THEN** the system returns accessible published content
```

The proposed change, in `openspec/changes/add-content-bookmarks/specs/content-library/spec.md`, might contain:

```markdown
## ADDED Requirements

### Requirement: Bookmark content

The system SHALL allow users to bookmark content
they are authorized to access.

#### Scenario: Bookmark accessible content

- **WHEN** a user bookmarks an accessible item
- **THEN** the item is added to their bookmarks

#### Scenario: Bookmark inaccessible content

- **WHEN** a user attempts to bookmark inaccessible content
- **THEN** the request is rejected

### Requirement: Bookmark privacy

The system SHALL restrict access to bookmarks to their owner.

#### Scenario: Access another user's bookmarks

- **WHEN** a user requests another user's bookmarks
- **THEN** access is denied
```

`SHALL` expresses a mandatory requirement. The scenarios describe observable behavior that can guide implementation and verification. They are not automatically executable tests.

The example intentionally leaves out several requirements, including removal and filtering, and does not resolve all edge cases. A complete production specification would need to cover the agreed scope, not just these examples.

### Delta operations

| Operation | Meaning |
|---|---|
| `ADDED Requirements` | Introduce new requirements. |
| `MODIFIED Requirements` | Replace existing requirements with updated versions. |
| `REMOVED Requirements` | Remove existing requirements. |
| `RENAMED Requirements` | Rename existing requirements. |

An important detail: a modified requirement should contain the complete updated requirement and all scenarios that must survive, rather than only the changed sentence. For example, introducing a maximum of 1,000 bookmarks must not accidentally remove an existing authorization scenario. Requirement names matter because the tooling uses them to identify the requirements being changed.

When the change is integrated, the permanent specification retains the browsing requirement and gains the bookmarking and privacy requirements. The completed change is archived, preserving its original intent and implementation context. Synchronization and archiving are lifecycle operations, not evidence that the implementation is correct or deployed.

See the [default spec-driven schema documentation](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/schemas/spec-driven/index.md).

## The four delivery artifacts

The default `spec-driven` schema organizes a change around four artifact types. The dependency model is not necessarily a rigid sequence: after the proposal, specifications and design can be developed in parallel; the task list follows the applicable upstream artifacts. The current schema also permits omissions under certain conditions, so not every change needs every document.

```text
                 proposal.md
                  /        \
             specs/      design.md
                  \        /
                   tasks.md
                       |
                     Apply
```

### Proposal: why and what changes

The proposal communicates intent, scope, affected capabilities, and impact. It should be readable by a product manager or another engineer without requiring them to understand all implementation details.

```markdown
## Why

Users need a way to quickly return to previously discovered content.

## What Changes

- Add personal bookmarks.
- Allow users to remove bookmarks.
- Add a bookmarked-only library filter.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `content-library`: Personal bookmarking and filtering behavior.

## Impact

- Symfony API and database
- TypeScript SDK
- Nuxt library interface
```

Whether bookmarking should be its own capability is a modeling decision. Here it is deliberately treated as part of the existing library capability. A larger bookmarking subsystem might warrant a separate specification.

### Specs: what behavior is required

The delta specifications describe the business rules and observable behavior: authorized access, privacy, error cases, compatibility constraints, and other agreed outcomes.

The guiding question is: **What must be true for us to conclude that the correct feature was delivered?**

Avoid embedding implementation choices in behavioral requirements unnecessarily. A requirement that bookmarks are private should survive replacing a Doctrine entity, changing a controller, or refactoring a Vue composable.

### Design: how and why we will implement it

The design records important technical decisions and alternatives. It is especially valuable for cross-module changes, data migrations, security boundaries, compatibility, and performance trade-offs.

```markdown
## Decisions

### Store bookmarks on the backend

Bookmarks must be available across devices.
Alternative: browser-local storage.
Rejected because it cannot provide cross-device synchronization.

### Keep bookmark operations idempotent

Repeated requests must not create duplicates.

### Enforce access on the backend

Bookmarking must use existing content authorization rules.

## Risks / Trade-offs

- Additional database queries.
- Access may be revoked after bookmarking.
- Existing API consumers must remain compatible.
```

If cross-device availability or idempotency is a required externally observable behavior, it should also be captured in the specification, not left exclusively in the design. The design explains how the requirement will be satisfied and why a particular approach was chosen.

A design document is less useful when the implementation is obvious and low risk. Do not invent architectural decisions merely to fill a template.

### Tasks: how to organize implementation

```markdown
## 1. Backend

- [ ] 1.1 Implement persistent bookmark storage.
- [ ] 1.2 Implement authorized bookmark operations.
- [ ] 1.3 Add API integration tests.

## 2. SDK

- [ ] 2.1 Update the API contract and SDK.
- [ ] 2.2 Verify backward compatibility.

## 3. Frontend

- [ ] 3.1 Implement bookmark controls and filtering.
- [ ] 3.2 Handle loading and error states.

## 4. Verification

- [ ] 4.1 Verify all requirement scenarios.
- [ ] 4.2 Run affected regression tests.
```

The tasks are intentionally outcome-oriented. They do not prescribe variable names, classes, or files unless a concrete constraint requires it. This leaves the agent room to inspect the repository and make appropriate implementation decisions.

Checkboxes provide persistent task state, useful when switching sessions or agents. They do not prove that the tasks were completed correctly. Evidence comes from implementation diffs, test results, and review.

## What OpenSpec actually provides

OpenSpec is not another coding agent and does not replace Claude Code or Codex. It adds a workflow layer around them.

| Component | Responsibility |
|---|---|
| CLI | Initialization, artifact management, structural validation, and change lifecycle operations. |
| Agent skills | Instructions that guide coding agents through the workflow. |
| Schemas | Artifact types and their dependencies. |
| Templates | Structure of the generated documents. |
| Project configuration | Project-specific context and workflow settings. |
| Markdown artifacts | Durable requirements, decisions, and task state. |

The engineer owns intent, significant decisions, and acceptance. OpenSpec supplies the organizational structure. The coding agent researches, reasons, generates artifacts, and implements changes using normal engineering tools such as Git, tests, and the terminal.

In harness engineering terms, OpenSpec is a component of the engineering harness responsible for specification-based delivery. Some operations, such as parsing and applying structured requirement deltas, are deterministic. Agent interpretation, planning, and implementation remain probabilistic. A structured workflow does not make the entire delivery process deterministic.

## Version context and installation

The source check during the session was on December 3, 2026. The latest release reported at that time was **OpenSpec v2.3.0**, released December 2, 2026. OpenSpec evolves quickly, so older articles may describe different invocation conventions.

| Version | Relevant development identified in the session |
|---|---|
| 1.x | Workflow commands in the `/opsx:*` family. |
| 2.0 | Transition toward agent skills. |
| 2.1 | Global skill installation. |
| 2.1.1 | Offline skill installation and archive improvements. |
| 2.2 | Unified `/openspec` skill router. |
| 2.3 | Lifecycle actions for extending workflows. |

These are selected milestones rather than complete release notes. Check the [official releases](https://github.com/Fission-AI/OpenSpec/releases) and [setup documentation](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/start/setup.md) for your installed version.

The documented installation and initialization examples discussed were:

```bash
npm install -g @fission-ai/openspec@2.3.0
openspec init
```

Run initialization in the repository root and select the supported coding agents you use. The v2 setup discussed installs skills globally by default. To install skills in the project instead:

```bash
openspec init --scope project
```

The scope choice affects skill installation; it should not be confused with the location of project specifications. These commands were checked against documentation during the session, not locally executed.

## Working with Claude Code and Codex

In the v2 workflow discussed, Claude Code can invoke the unified router, for example:

```text
/openspec Explore how personal bookmarks should work
in our Content Library.
```

Codex uses the corresponding `$openspec` skill invocation. Exact invocation depends on the installed integration and version. Natural-language instructions are also useful when the appropriate skill is available.

The conceptual lifecycle is:

| Activity | Purpose |
|---|---|
| Explore | Inspect existing behavior, code, requirements, questions, and alternatives. |
| Propose | Prepare the artifacts describing the change. |
| Review | Have the engineer resolve important questions and approve the intended behavior. |
| Apply | Implement the change using its artifacts and repository context. |
| Verify | Check the implementation against requirements, design, and regression expectations. |
| Archive | Integrate accepted requirements and retain the completed change history. |

This is an engineering workflow, not a promise that every activity is a separate built-in command. In particular, the separate verify skill was not included in the standard Core profile discussed in the session; it could be enabled through workflow profile configuration. Verification remains necessary whether or not a dedicated skill is installed. Human review is a recommended decision gate, not automatically enforced by the toolkit.

### A useful initial agent instruction

```text
Propose a change to add personal bookmarks.

First inspect the existing library specifications and
authorization rules. Ask me about unresolved product decisions.
Do not invent new behavior.

Prepare the OpenSpec artifacts.
Do not implement the change yet.
```

This separates discovery and approval from implementation. It also makes the limits of delegation explicit. The agent can investigate existing behavior, propose alternatives, and draft the artifacts. The engineer should decide matters such as privacy policy, access revocation semantics, and externally visible compatibility when those decisions are not already established.

A new agent or session can read the active change, the relevant current specifications, and the task state rather than relying on a long prior conversation. However, persisted artifacts do not restore every piece of tacit context. The agent still needs to inspect current code and tests, particularly if the repository has changed in the meantime.

## Verification and the limits of structural validation

The fundamental risk is drift among three things:

1. Human intent: what the stakeholders actually want.
2. Specification: what has been written and agreed.
3. Implementation: what the system actually does.

For instance, an agent could implement the bookmark endpoint without checking content access, mark all tasks complete, produce valid Markdown, and archive the change successfully. The specification would then claim that authorization is enforced even though the code does not enforce it.

The following checks address different failure modes:

| Check | What it establishes |
|---|---|
| Spec review | Whether written requirements reflect agreed intent. |
| CLI validation | Whether artifacts satisfy the supported structural rules. |
| Automated tests | Whether the exercised implementation satisfies specific assertions. |
| Independent agent or human review | Whether additional omissions or inconsistencies can be identified. |
| CI quality gates | Whether mandatory automated checks actually ran and passed. |

A documented structural validation example is:

```bash
openspec validate add-content-bookmarks --strict
```

A successful result does not mean that integration tests passed or that a feature is safe. Similarly, a checkbox marked `[x]` is task state, not independent evidence.

For the bookmarking example, verification should specifically cover unauthorized content, cross-user access, duplicate requests, the filter, and any agreed behavior when access is revoked. Existing regression tests should also run. The requirements and design need to agree on which of these behaviors are actually in scope.

A useful independent review instruction is to ask the reviewer to compare the accepted requirements against the implementation and test evidence, report concrete mismatches and untested scenarios, and avoid treating the implementing agent's completion claims as evidence. This is a recommended engineering practice, not a built-in guarantee of OpenSpec.

## Adoption in an existing project

The model is especially attractive for a long-lived Symfony/Nuxt monorepo where changes cross API, SDK, and frontend boundaries. A shared behavioral specification can help agents reason across those boundaries without duplicating the same requirement in every package.

Do not assume that installing OpenSpec reconstructs a trustworthy specification of an existing system. A practical adoption strategy is to start with a bounded capability, inspect code and tests, distinguish documented intent from observed behavior, resolve important ambiguities, and review the initial baseline before using it as an authority for subsequent changes. This is an adoption recommendation, not an automatic import capability demonstrated in the session.

Keep complementary artifacts in their appropriate roles:

- OpenAPI describes the interface contract in a machine-readable format; behavioral specifications explain requirements that may span multiple endpoints and interfaces.
- Tests provide executable evidence for selected cases.
- Project instructions such as `AGENTS.md` define cross-cutting engineering rules rather than duplicating every capability's requirements.
- Tickets and pull requests coordinate work and review; persistent specs capture the accepted behavior that future work needs.

Parallel changes deserve special attention. Two agents can propose different deltas against the same requirement. Treat this as a potential semantic conflict even if Git reports no textual conflict. Review the current baseline before integrating the second change, reconcile its intended behavior with the first, and verify the combined result. This is general engineering guidance; the session did not establish exact v2.3 conflict-resolution semantics or concurrency guarantees.

## OpenSpec compared with GitHub Spec Kit

Both toolkits organize AI-assisted delivery around specification artifacts. The most useful distinction is not greenfield versus brownfield, since modern Spec Kit also supports existing systems and longer-lived specification strategies.

| Dimension | OpenSpec | GitHub Spec Kit |
|---|---|---|
| Main emphasis | Evolution of agreed system behavior. | Structured specification-based delivery process. |
| Typical work unit | Change. | Feature or other configured workflow. |
| Persistent specifications | Built into the standard model. | Persistence strategy depends on the chosen workflow. |
| Delta specifications | Central mechanism. | Not the central mechanism. |
| Integration of requirements | Sync/archive model. | Depends on the team's chosen specification strategy. |
| Extension mechanisms discussed | Schemas, skills, profiles, lifecycle actions. | Presets, extensions, workflows, bundles. |

OpenSpec offers a ready-made model for maintaining and evolving current requirements. Spec Kit provides a broader delivery workflow while leaving more of the specification persistence strategy to the team. This is a comparison of emphasis and defaults, not a claim that either toolkit is incapable of the other's approach. See [GitHub Spec Kit](https://github.github.com/spec-kit/).

In the maturity terminology used in this handbook, the standard OpenSpec workflow can reasonably be classified as **spec-anchored development**: specifications remain useful after delivery and anchor future changes, while source code remains an independently maintained engineering artifact. This is an interpretive classification, not an official OpenSpec maturity label. OpenSpec does not automatically generate a complete correct application from formal specifications.

A custom lightweight workflow can also implement the same underlying principles using repository Markdown, agent instructions, and review gates. OpenSpec's value is the standardized lifecycle and structured delta handling, not exclusive ownership of the concept of persistent specifications.

## When to use it — and when not to

| Change | Likely value of OpenSpec |
|---|---|
| A new content-library module | High: persistent behavior and multiple interfaces. |
| A shared metrics model and API | High: semantics, units, provenance, compatibility. |
| Authorization rule changes | High: important invariants and edge cases. |
| Backward-compatible API evolution | High: explicit contracts and regression expectations. |
| Shared UI component behavior | Depends on complexity and number of consumers. |
| Routine dependency update | Usually low unless behavior or risk changes materially. |
| Typo or trivial cosmetic fix | Low. |
| Internal refactoring | Depends on risk and whether observable behavior changes. |

For a pure refactor, do not manufacture a behavioral delta just to satisfy the process. The version discussed supports `skip_specs: true` in change metadata for appropriate changes; consult the installed schema documentation for its precise configuration. A design and verification plan can still be worthwhile for a risky internal change.

The cost is additional artifacts to create, review, maintain, and reconcile. Excessively broad specifications, redundant documents, and blindly generated task lists can make agent work slower and increase drift rather than reduce it. A small bug fix may be better served by a clear instruction and a regression test.

No sufficient independent comparative evidence was established in the session that OpenSpec reliably reduces cost or defects relative to Spec Kit or a custom workflow. The documented capabilities are distinct from claims about productivity. Evaluate the tool against actual team outcomes: clarity of changes, repeated discovery work, review burden, specification drift, and defect rates. A small pilot on one evolving capability is more informative than adopting it everywhere based on marketing claims.

## Key takeaways

OpenSpec is most useful when requirements need to outlive the task that introduced them. Its central mechanism is a persistent behavioral baseline plus structured requirement deltas, supported by delivery artifacts and agent skills. The workflow makes intent, decisions, and task state more durable across agents and sessions, but it does not replace engineering judgment, executable tests, or independent verification.

Use the smallest process that preserves important behavior and decisions. The specification should help future engineers and agents understand the system, not merely document that a workflow was followed.

## Sources / Further reading

The following official sources were used or linked during the learning session; the session's source check was December 3, 2026. The version-sensitive examples above reflect that check, not a local execution or a fresh compatibility test.

- [Fission-AI/OpenSpec — official repository](https://github.com/Fission-AI/OpenSpec): project overview and implementation.
- [OpenSpec releases](https://github.com/Fission-AI/OpenSpec/releases): release history, including v2.3.0 (December 2, 2026).
- [OpenSpec — Core Concepts](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md): specifications, changes, and mental model.
- [OpenSpec — Setup](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/start/setup.md): installation and integration setup.
- [OpenSpec — Quickstart](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/start/quickstart.md): basic change lifecycle.
- [OpenSpec — Default spec-driven schema](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/reference/schemas/spec-driven/index.md): artifact structure and dependencies.
- [GitHub Spec Kit](https://github.github.com/spec-kit/): comparison with another specification-based delivery toolkit.

Coverage limits: the session focused on the mental model, delta specifications, delivery artifacts, basic workflow, and comparison with Spec Kit. Detailed lifecycle action configuration, custom schemas and profiles, exact parallel-change conflict behavior, and CI integration were identified as further study rather than fully investigated. The note does not present those topics as verified implementation recipes.
