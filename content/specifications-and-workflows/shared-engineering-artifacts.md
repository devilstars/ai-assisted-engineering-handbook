---
title: "Specification-based delivery — Shared engineering artifacts"
tags:
  - ai-engineering
  - specification-driven-development
  - engineering-artifacts
  - agent-collaboration
  - context-engineering
last_verified: 2026-12-02
---

# Shared engineering artifacts

[Learning roadmap](../../ROADMAP.md)

Shared engineering artifacts are durable, accessible representations of engineering intent, requirements, decisions, contracts, implementation plans and verification evidence that multiple participants use to coordinate their work. They matter because a developer, a backend agent, a frontend agent and a reviewer can each work independently without inventing their own interpretation of the same feature.

The central idea is to move important engineering context out of individual conversations and into the working environment. Instead of repeatedly explaining a feature to different agents, establish shared references that survive session boundaries, model changes and handoffs.

**A shared artifact acts as a coordination interface between participants in software delivery.** Its value comes from how it is used, not simply from its existence as a file.

## Why this matters with coding agents

Traditional software teams already use requirements, API contracts, design records and tests to coordinate people with different responsibilities. AI-assisted development makes this particularly important: independent agent sessions do not inherently share the same working context, and even a continuing session may lose detail through context management.

A developer might use Claude Code for backend implementation, Codex for SDK changes and a fresh agent session for independent review. Without durable shared references, each executor has to reconstruct the intended behavior. Better models may reduce some mistakes, but cannot reliably recover a decision that was never communicated to them.

The underlying idea is older than AI. Research on [boundary artifacts in software engineering](https://link.springer.com/article/10.1007/s10664-026-10847-x) describes how artifacts support collaboration across organizational and professional boundaries. A shared artifact can serve different roles while preserving a common meaning. The extension to agent sessions is an engineering application of that concept, not a proven universal AI-specific methodology.

## Example: delivering a Library feature across application layers

Consider an illustrative educational content library with a Symfony API, TypeScript SDK, Nuxt frontend and shared component library. Users should see published materials available to their organization, filter by category and open individual materials.

This is a hypothetical engineering example, not a report about an actual implementation or an executed experiment.

### Without shared artifacts

The developer gives the backend agent this instruction:

```text
Implement the Library API. Return published content available
to the current user. Support category filtering.
```

A second agent receives:

```text
Inspect the backend and implement SDK methods for the Library module.
```

A third receives:

```text
Implement the Library page using the SDK and existing UI components.
```

Each instruction is reasonable in isolation, but none settles the distinction between an empty collection and denied access. The backend might return an empty array when the user has no permission. The SDK might expect HTTP 403. The frontend might display a normal empty state instead of an access-denied state.

All three agents could report success and have passing local tests because each layer was tested against its own assumptions.

The failure is not necessarily a failure of reasoning or code generation. It is a failure of coordination: the participants never agreed on observable behavior.

### With shared artifacts

Establish the intended behavior before delegating the implementation. One possible repository structure is:

```text
repository/
├── AGENTS.md
├── docs/
│   ├── features/
│   │   └── library/
│   │       ├── spec.md
│   │       ├── plan.md
│   │       └── tasks.md
│   └── openapi.yaml
├── backend/
├── sdk/
├── frontend/
└── ui-components/
```

These paths are illustrative, not required conventions for either agent.

The functional specification contains the agreed business behavior:

```markdown
## Access rules

- Users can only see published content available to their organization.
- Users without Library access receive HTTP 403.
- Users with access but no available content receive an empty collection.
- Draft content must never appear in the response.
```

The OpenAPI contract defines the HTTP operations, response schemas and error responses. The implementation plan allocates responsibilities across application layers. Tasks describe the work remaining.

The same intent now reaches all participants through shared references:

```text
                 Developer / approved decisions
                              |
                Specification and API contract
                   /          |          \
             Backend         SDK       Frontend
                   \          |          /
                    Independent verification
```

The backend implements authorization behavior, the SDK represents the responses correctly, and the frontend distinguishes denied access from an empty collection. A reviewer can evaluate each implementation against the same intended behavior.

The developer can replace the model or start a fresh session without having to reconstruct every previous conversation. This does not guarantee compliance; the agent must actually read the correct revision, and its work must still be verified.

[OpenAPI 3.2.1](https://spec.openapis.org/oas/v3.2.1.html) explicitly supports using API descriptions as inputs for documentation, client/server generation and testing tools. This is a concrete example of one shared contract serving several engineering activities. It does not imply that every project should upgrade its OpenAPI version or that all tools support that version.

## Types of shared engineering artifacts

The following is a practical classification rather than a formal SDD standard.

| Role | Question answered | Examples |
| --- | --- | --- |
| Intent | Why are we doing this? | Product brief, feature goal, non-goals |
| Requirements | What must the system do? | Functional specification, acceptance criteria |
| Constraints | Which rules must remain true? | Repository instructions, invariants |
| Contracts | How do components interact? | OpenAPI, JSON Schema, public interfaces |
| Design | How will we implement it, and why? | Technical plan, architecture decision records (ADRs) |
| Execution | What work remains? | Task list, issue tracker |
| Verification | How do we establish correctness? | Acceptance tests, CI results, review findings |
| Implementation | What has actually been built? | Source code, migrations |

A shared artifact does not have to be prose. A Storybook story can communicate a component's expected states; a TypeScript interface can communicate a public type contract; a PHPUnit test can encode an expected behavior. A Figma design or an issue tracker can also be useful if the relevant participants can access it.

Conversely, an unused Markdown file is not an effective coordination mechanism. Participants must be able to locate the artifact, understand its purpose and apply it to their decisions.

Architecture decisions deserve particular attention. Michael Nygard's [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011) advocates small decision records that retain context and consequences. Knowing why a decision was made allows future developers and agents to evaluate whether it still holds instead of blindly preserving or reversing it.

## How this differs from related practices

| Practice | Primary concern |
| --- | --- |
| Prompt engineering | Expressing instructions to an agent |
| Context engineering | Supplying relevant information at the right time |
| Shared engineering artifacts | Coordinating participants through common references |
| Specification-driven development | Organizing delivery around explicit specifications |
| Harness engineering | Providing execution, verification and feedback mechanisms |

The boundaries are conceptual, not mutually exclusive. An OpenAPI file is context for an agent, a contract between layers, a delivery input and a possible source for automated verification. The distinction lies in the function it performs.

Shared artifacts complement rather than replace prompts. A prompt tells an agent what to do now; the artifacts establish the information and constraints that should remain valid beyond the current session.

## Authority, ownership and source of truth

**Shared does not mean freely editable by every participant.**

Suppose a backend agent decides that returning HTTP 404 is easier or more appropriate than the approved HTTP 403. It changes the controller, OpenAPI definition, tests and functional specification. Everything is now internally consistent and all tests pass, but the original behavior was changed without approval.

That is not successful delivery against a specification. It is an unauthorized change to the specification itself.

### Normative and descriptive artifacts

A normative artifact defines what ought to be true: approved requirements, contracts, invariants and accepted decisions. A descriptive artifact records what currently exists or what happened: execution logs, implementation reports, test results and review findings.

The distinction depends on the artifact's role. An acceptance test can express normative expectations, whereas its execution result is descriptive evidence. A plan may contain approved constraints as well as a proposed implementation strategy that the agent is permitted to revise.

Source code is strong evidence of the current implementation but does not automatically settle what the product should do. Similarly, an existing test might express an outdated requirement.

### Authority is specific to the question

A project does not need one universal source of truth containing everything. It needs an explicit authoritative reference for each kind of information.

| Question | Example authority |
| --- | --- |
| Who may access Library content? | Approved functional specification |
| What does the HTTP response look like? | Approved OpenAPI contract |
| Which architectural constraints apply? | Accepted ADRs and repository rules |
| Which work remains? | Maintained plan or task tracker |
| What is implemented now? | Code at the relevant revision |
| What verification actually ran? | Test results and CI evidence for that revision |

Define who owns each artifact, who can propose changes and who can approve them. A single developer may occupy every owner role, but the authority boundaries still matter when delegating work.

If the specification, OpenAPI and existing implementation disagree, the agent should first identify the conflict and its consequences. It can correct implementation defects where the approved expectation is clear. If resolving the conflict would change a product requirement, public contract or accepted architectural decision, it should propose the change rather than silently choose a new requirement. Once approved, related artifacts and checks should be reconciled.

This is an engineering recommendation, not an automatic conflict-resolution feature of Codex or Claude Code. The session introduced this principle; a comprehensive policy for resolving every possible conflict was not studied separately.

## Artifact-based delegation and handoff

A useful implementation prompt can be much shorter when the project already contains the relevant information:

```text
Implement the backend portion of the Library module.

Use the following authoritative artifacts:
- docs/features/library/spec.md
- docs/openapi.yaml
- docs/features/library/plan.md

Follow the applicable repository instructions.

Do not modify approved requirements or API contracts
to accommodate implementation decisions.

If you discover a conflict or missing requirement,
report it and propose a resolution.

Verify the implementation against the acceptance criteria
and provide test evidence.
```

The prompt identifies the task, where the information lives, the authority of the requirements and the boundaries of delegation. It does not duplicate the feature description.

The developer remains responsible for product intent and consequential decisions. The agent can inspect the repository, implement approved behavior, write appropriate tests, run checks, report conflicts and propose amendments.

For a subsequent SDK or frontend session, use the same specification and contract plus the relevant implementation state. For a handoff, preserve the current revision, completed work, unresolved issues and verification status where needed. A summary is useful for resuming work, but it does not replace the normative artifacts or actual evidence.

Anthropic's [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) (2025) describes experiments in which progress files and Git history helped new agent sessions recover task state. This demonstrates a particular harness approach to continuity, not a requirement to adopt its full setup for ordinary development.

OpenAI's [Iterating development workflows with Codex](https://github.com/openai/openai-cookbook/blob/main/examples/codex/iterating-development-workflows-with-codex.md) illustrates separate files for goals, plans, prompts and context. It recommends keeping responsibilities distinct rather than reproducing the same information. These are optional workflow conventions, not mandatory Codex filenames or automatic discovery guarantees.

## Independent verification and traceability

A separate review session can work from the same authoritative artifacts without inheriting the implementation agent's entire conversation:

```text
Review the Library backend implementation against
the approved specification and OpenAPI contract.

Identify:
- missing requirements;
- incorrect behavior;
- contract violations;
- insufficient test coverage.

Do not modify the implementation or requirements.
Report findings with supporting evidence.
```

An independent reviewer should inspect actual code and test evidence instead of treating the previous agent's completion report as proof. Separate context can reduce anchoring on the implementer's assumptions, but it does not guarantee an unbiased or correct review.

Traceability is the ability to connect intended behavior to its implementation and verification. It does not require an elaborate requirements management system. For the Library example, a small set of explicit relationships can be enough:

| Requirement | Implementation / contract | Verification |
| --- | --- | --- |
| No Library permission | HTTP 403 response | Unauthorized-access test |
| Permission but no content | Successful empty collection | Authorized empty-result test |
| Exclude drafts | Published-content filtering | Test containing draft and published records |

These are proposed checks, not tests that were executed during the session. Passing tests only establish what those tests actually cover. Preserve the distinction between an intended check, an agent's report that it ran a check, and inspectable execution evidence.

## Consistency, maintenance and artifact drift

Artifact drift occurs when related representations of the system gradually disagree. AI makes creating documents inexpensive, but it does not eliminate the cost of maintaining them.

For example, maintaining all of these independently is likely to create unnecessary overlap:

```text
requirements.md
functional-spec.md
business-rules.md
feature-description.md
implementation-notes.md
acceptance-criteria.md
feature-summary.md
```

If several describe the same authorization rules, a future agent might update only some of them. The next agent has no clear basis for deciding which version is correct.

Prefer separate artifacts for separate engineering responsibilities. Refer to an authoritative requirement rather than rewriting it in every plan, prompt and handoff. Some deliberate duplication is useful, especially when an acceptance test expresses an expected behavior or a generated client reflects an API schema. The key is knowing which representation owns the information and how the others are checked or updated.

The 2026 [boundary-artifact study](https://link.springer.com/article/10.1007/s10664-026-10847-x) discusses how overloaded or inconsistently maintained artifacts can lose effectiveness and proposes guidance concerning scope, structure and governance. Its evaluation was limited to a particular industrial setting with a small participant group. It provides useful support for artifact design, not proof that a particular documentation workflow improves coding-agent performance universally.

## Artifact lifecycle: what should survive delivery?

A feature specification, execution plan and task list need not all have the same lifespan. A stable API contract may remain important for years. A plan describing the order of implementation may become irrelevant after the feature ships. An important design decision should survive even if the plan containing it is retired.

GitHub Spec Kit's [specification persistence guidance](https://github.github.com/spec-kit/how-to/persisting-specs.html), checked on 2026-12-02, describes four possible approaches:

| Model | Maintenance approach | Main trade-off |
| --- | --- | --- |
| Flow-back spec | Update and reconcile existing artifacts as accepted discoveries emerge | Flexible, but susceptible to drift |
| Flow-forward spec | Use new feature directories for subsequent requirements | Clear history, but potentially fragmented context |
| Living spec | Maintain the specification and revise or regenerate derivative plans and tasks | Clear requirements authority, but rationale may be lost |
| Constitution-only | Retire feature delivery artifacts after preserving enduring knowledge elsewhere | Less repository clutter, but requires deliberate retention |

These are choices provided by a particular toolkit, not mandatory SDD maturity levels. Constitution-only does not mean deleting all product requirements or keeping only one document in the entire repository. It refers to the long-term retention of Spec Kit's delivery artifact set.

Choose a policy deliberately. During delivery, keep artifacts available to all participants. After delivery, retain current requirements, public contracts, important rationale and relevant evidence in their agreed homes. Archive or discard transient plans, task lists and progress notes when they cease to be useful and retention requirements allow it.

Git is helpful for reviewing changes and recovering history, but it is not itself a policy for deciding which historical document remains authoritative.

## Choosing the smallest useful artifact set

For a small bug fix, an issue describing the expected behavior, existing contracts and a regression test may be enough. Creating a separate specification, plan, task list and handoff document would add unnecessary maintenance.

For a feature spanning Symfony, SDK, Nuxt and UI components, a concise functional specification and shared API contract are usually more valuable. Add a technical plan when implementation responsibilities or architectural trade-offs need coordination. Add tasks when execution needs to be divided or tracked. Preserve important decisions separately if their rationale will remain relevant.

For a shared component library, existing stories, component APIs and interaction tests might already express much of the contract. Improve or reuse those artifacts rather than introducing a second parallel documentation system.

The decision should depend on coordination complexity, consequences of misunderstanding, expected lifetime and maintenance cost, not on how many Markdown files an agent can generate.

## Practical quality checklist

Before introducing or retaining an artifact, ask:

- [ ] Is it clear who uses this artifact and for what purpose?
- [ ] Can an agent locate the relevant revision in a new session?
- [ ] Is it clear which information is authoritative?
- [ ] Are ownership and change approval understood?
- [ ] Is overlapping information controlled rather than independently maintained?
- [ ] Can its contents guide implementation or verification?
- [ ] Is there a clear reason and trigger to update, archive or retire it?

This checklist is a practical heuristic, not a scientifically validated metric.

An optional small exercise is to examine an upcoming cross-layer feature and identify which existing files already answer the questions of intent, behavior, interface, design and verification. Add only the missing references. Give an independent agent the resulting references and ask it to identify ambiguities or contradictions without changing any files.

## The shift in engineering workflow

Session-centric development depends on the developer repeatedly explaining the work, monitoring individual agent sessions and transferring context from one executor to the next.

Artifact-centric development moves coordination into the project itself. The developer manages the intended behavior, approved contracts and decisions; agents perform bounded work and produce evidence relative to those references. This is useful even for a solo developer who alternates between architecture, backend, frontend and review roles.

The goal is not more documentation or a fully autonomous pipeline. It is a delivery process in which intent remains stable across participants, changes to that intent are deliberate, and completion can be evaluated independently of the conversation that produced the implementation.

## Sources and further reading

All links below were rechecked on 2026-12-02. Living documentation may change afterward.

- [Crafting effective boundary artefacts in software engineering: A guideline-based approach](https://link.springer.com/article/10.1007/s10664-026-10847-x). *Empirical Software Engineering*, 2026, volume 31, article 100. Research on cross-boundary coordination and artifact design; limited empirical scope.
- [GitHub Spec Kit](https://github.com/github/spec-kit) and [How to persist specifications after delivery](https://github.github.com/spec-kit/how-to/persisting-specs.html). Official repository and living guidance on delivery artifacts and retention strategies.
- [OpenAPI Specification v3.2.1](https://spec.openapis.org/oas/v3.2.1.html). Official API description specification, September 2026 patch release.
- [Michael Nygard — Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions). November 15, 2011. Original practitioner account of lightweight architecture decision records.
- [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents). 2025. Engineering report on persistent progress and continuity across agent sessions.
- [OpenAI Cookbook — Iterating development workflows with Codex](https://github.com/openai/openai-cookbook/blob/main/examples/codex/iterating-development-workflows-with-codex.md). Living example of distinct goal, plan, prompt and context artifacts.
