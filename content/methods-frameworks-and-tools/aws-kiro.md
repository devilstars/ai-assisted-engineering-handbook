---
title: "Specification-based delivery — AWS Kiro"
tags:
  - ai-engineering
  - specification-driven-development
  - kiro
  - coding-agents
  - requirements-engineering
last_verified: 2026-12-03
---

# AWS Kiro

[Learning roadmap](../../ROADMAP.md)

Kiro is an AWS AI-assisted development environment that integrates specification-driven development into the coding agent's workflow. Instead of asking an agent to turn a feature request directly into code, you establish the expected behavior, technical approach and implementation tasks as explicit project artifacts before implementation.

This matters because an agent can write technically competent code that solves the wrong problem. Passing tests does not help much if the tests encode assumptions nobody agreed to. Kiro makes those assumptions easier to expose, review and correct before they become expensive implementation decisions.

The transferable idea is not specific to Kiro: **separate decisions about what to build, how to build it and how to verify it from the act of generating code.** Kiro packages that approach into an integrated agent workflow.

## 1. Mental model: from intent to verified implementation

A typical direct coding interaction looks like this:

```text
Feature request → Agent → Code and tests → Review
```

The agent may research the repository and create an internal plan, but important decisions can remain implicit in its conversation or reasoning. A specification-first workflow makes those decisions durable:

```text
Feature intent
    ↓
Requirements — observable behavior
    ↓ review
Design — technical decisions
    ↓ review
Tasks — implementation and verification work
    ↓
Code and tests → Review and CI
```

This is the standard Requirements-First workflow, not a mandatory sequence for every Kiro interaction. Kiro also supports other specification workflows and direct agent interaction.

Unlike an ephemeral plan in a chat, specification files can be reviewed, edited, committed to Git and used in later sessions. They give both engineers and agents a shared reference for what was agreed. They do not automatically guarantee that the implementation remains consistent with that reference.

Kiro became generally available in November 2025. Its capabilities have expanded since its original launch; early reviews should not be treated as complete descriptions of the product. See the [current Specs documentation](https://kiro.dev/docs/specs/) and [Feature Specs](https://kiro.dev/docs/specs/feature-specs/).

## 2. A realistic example: library favorites

Imagine a monorepo with a Symfony API, Nuxt frontend and shared TypeScript SDK. We want users to save library articles to their favorites and retrieve them later.

This is an illustrative scenario, not an experiment executed against a real repository or an actual Kiro session. All artifact excerpts below are abbreviated examples written to explain the mechanism.

### Direct coding

A reasonable initial prompt might be:

> Add a favorites feature to the content library. Users should be able to save and remove articles and see their saved articles. Follow existing project conventions and add tests.

An agent can inspect the repository and implement this immediately. However, the prompt leaves several behavioral decisions unresolved:

- Is saving the same article twice idempotent?
- Can a user save an unpublished or inaccessible article?
- What happens when a saved article later becomes inaccessible?
- What happens when requests arrive concurrently?
- Does the list need pagination?
- How is access to another user's favorites prevented?

Some questions have answers in existing project conventions; others require a product or engineering decision. An agent should not silently invent important new business rules just because it can produce plausible code.

### Specification-based coding

Starting with the same intent, Kiro can create a feature specification under a directory such as:

```text
.kiro/specs/library-favorites/
├── requirements.md
├── design.md
└── tasks.md
```

These three artifacts divide responsibilities. The examples below focus on selected acceptance criteria; a production-ready specification would also explicitly cover removal, listing, error behavior, and any relevant pagination or compatibility requirements.

## 3. Requirements: what should the system do?

`requirements.md` describes expected behavior, constraints, user stories and acceptance criteria. The objective is to agree on outcomes without prematurely prescribing implementation details.

```markdown
# Requirements

## Requirement 1: Save and access favorites

User story:
As an authenticated user, I want to save articles
so that I can access them later.

### Acceptance criteria

1. WHEN a user saves an accessible article,
   THE SYSTEM SHALL add it to their favorites.

2. WHEN a user saves an already saved article,
   THE SYSTEM SHALL NOT create a duplicate.

3. WHEN a user attempts to access another user's favorites,
   THE SYSTEM SHALL deny access.

4. WHEN a saved article becomes inaccessible,
   THE SYSTEM SHALL exclude it from the favorites list.
```

At this point we do not need to decide the PHP class names, database table name, Nuxt composable or endpoint structure. Those are design decisions unless an existing contract already constrains them.

The useful review question is: **If the system behaved exactly as described here, would it meet our actual needs?**

The engineer or product owner remains responsible for ambiguous policy decisions. For instance, excluding inaccessible articles does not necessarily mean deleting their saved relationships. Whether access restoration should restore the favorite is a separate decision if it matters to the product.

See [Requirements-First](https://kiro.dev/docs/specs/feature-specs/requirements-first/) for the documented workflow.

## 4. EARS: writing requirements that can be checked

Kiro uses EARS (Easy Approach to Requirements Syntax) in its requirements workflow. EARS is a structured natural-language technique introduced by Mavin and colleagues in 2009, originally in the context of aviation engine control requirements. It is not an AWS invention or an AI-specific methodology.

A common event-driven pattern is:

```text
WHEN <event>, THE SYSTEM SHALL <response>.
```

An unconditional requirement can simply use `THE SYSTEM SHALL ...`.

| Vague requirement | More checkable requirement |
| --- | --- |
| Handle authorization errors | WHEN an unauthenticated user requests favorites, THE SYSTEM SHALL return HTTP 401. |
| Avoid duplicates | WHEN an already saved article is saved again, THE SYSTEM SHALL retain exactly one favorite for that user and article. |
| Protect data | THE SYSTEM SHALL restrict access to favorites to their owning user. |

The first example includes an HTTP-level contract because that is assumed to be relevant to the API's consumers. Requirements need not avoid every technical term; they should avoid unnecessary implementation commitments.

Syntax alone is not enough. `WHEN a user loads the library, THE SYSTEM SHALL respond quickly` still leaves “quickly” undefined. Likewise, a precisely worded requirement can be incorrect, incomplete or contradictory.

EARS helps reduce ambiguity and makes it easier for agents to derive acceptance tests. It does not replace domain knowledge or requirements review. It can be adopted in Claude Code, Codex or a manually maintained specification without using Kiro.

Original source: [Mavin et al., Easy Approach to Requirements Syntax (2009)](https://doi.org/10.1109/RE.2009.9).

## 5. Design: how should it work?

`design.md` translates approved requirements into technical decisions. The agent should inspect existing architecture, contracts, conventions and constraints rather than invent a parallel architecture for each feature.

```markdown
# Design

## Data model

A favorite is a relationship between a user and an article.
Enforce uniqueness for (user_id, article_id) in the database.

## API

PUT    /api/me/favorites/{articleId}
DELETE /api/me/favorites/{articleId}
GET    /api/me/favorites

## Authorization

Derive user identity from the authenticated session,
not from a client-supplied user ID.
Apply article visibility rules on the server.

## Frontend

Extend the existing TypeScript SDK.
Reuse existing library components.

## Testing

Verify idempotency, access isolation and article visibility.
```

These routes are illustrative, not prescribed by Kiro. A real design should follow the project's API conventions.

Notice how the requirement about duplicates leads to a database uniqueness constraint. A PHP check that reads before inserting may still race under concurrent requests. The constraint protects the invariant at the persistence layer, although the operation must also handle conflicts correctly to deliver the intended idempotent API behavior.

This is where architectural choices become reviewable before implementation. The review question changes to: **Does this approach satisfy the requirements while respecting the existing architecture and operational constraints?**

## 6. Tasks: turn the design into executable work

`tasks.md` decomposes the design into implementation and verification tasks. Each task should have a meaningful outcome and, where useful, a reference to the requirements it supports.

```markdown
# Implementation tasks

- [ ] 1. Implement favorites persistence
  - Add the database relationship and enforce uniqueness.
  - Requirements: 1.1, 1.2

- [ ] 2. Implement authorized API operations
  - Add save, remove and list operations.
  - Enforce article visibility and access isolation.
  - Requirements: 1.1–1.4

- [ ] 3. Extend the TypeScript SDK
  - Expose favorites operations.

- [ ] 4. Integrate the Nuxt interface
  - Add save/remove interactions and display saved articles.

- [ ] 5. Verify acceptance criteria
  - Run integration and frontend tests.
  - Check authorization and idempotency.
```

The numbering here refers to the abbreviated criteria above. A complete plan should link the removal, listing and frontend behavior to their own explicit requirements rather than leave them implicit.

Kiro integrates task execution and progress tracking with its spec workflow. Its documentation also describes parallel task execution. Parallelism is useful only when dependencies and shared changes permit it: an SDK consumer should not independently guess an API contract that another task is still designing.

Task completion is not equivalent to acceptance. A checked box indicates workflow progress; test results, diffs and review evidence establish whether the outcome is actually satisfactory.

### Traceability

Traceability means being able to follow a decision from the original requirement through the design, implementation and verification.

```text
Requirement: repeated saving must not create duplicates
    ↓
Design: uniqueness constraint + idempotent operation
    ↓
Task: implement and verify favorites persistence/API
    ↓
Evidence: repeated requests leave exactly one relationship
```

This is especially helpful with agents because it lets a reviewer identify missing requirements, unnecessary changes and unsupported claims of completion. It is also valuable when work crosses backend, SDK and frontend boundaries.

## 7. Choosing a specification workflow

Kiro is not limited to its original Requirements-First sequence. The session examined four documented variants.

| Workflow | Sequence | Useful when |
| --- | --- | --- |
| Requirements-First | Requirements → Design → Tasks | Product behavior is the central uncertainty. |
| Design-First | Design → Requirements → Tasks | Architecture or technical constraints are the starting point, such as a migration. |
| Quick Spec | Initial clarification → generation of requirements, design and tasks | The change is familiar enough that separate intermediate approvals offer little benefit. |
| Bugfix Spec | Bug analysis → fix design → tasks | A defect requires investigation and protection against regressions. |

Requirements-First and Design-First differ in where the investigation begins, not in whether the finished work needs both behavior and technical decisions. Quick Spec reduces the intermediate approval overhead while retaining the artifacts. Bugfix Spec focuses the workflow on understanding incorrect behavior and preserving existing correct behavior.

Direct coding remains an alternative for straightforward changes. Do not select a full specification workflow merely because the tool offers one.

Sources: [Feature Specs](https://kiro.dev/docs/specs/feature-specs/), [Quick Spec](https://kiro.dev/docs/specs/quick-plan/), [Bugfix Specs](https://kiro.dev/docs/specs/bugfix-specs/). These are evolving product capabilities, as described in the documentation consulted during the session.

## 8. Evaluating the specification before implementation

Kiro's Analyze Requirements capability is intended to identify problems in the requirements themselves: conflicts, missing scenarios, ambiguity and implicit assumptions. It can suggest resolutions, incorporate the user's decisions and be run again after revisions.

Consider two seemingly reasonable requirements:

```text
R1. Inaccessible articles shall never appear in the favorites list.
R2. The favorites list shall always display every article saved by the user.
```

They conflict when an article becomes inaccessible after being saved. The agent can identify that case, but the product owner must decide which behavior takes precedence. One possible resolution is to retain the relationship while excluding inaccessible articles from the returned list. This is a product choice, not a universal rule.

This is specification self-evaluation: reviewing the input to implementation rather than waiting until code review to discover an inconsistency. It is useful to distinguish such an analysis from independent verification. An agent that wrote the requirements may share the same assumptions when reviewing them. For high-risk work, a separate review context or human reviewer can help.

See [Analyze Requirements](https://kiro.dev/docs/specs/analyze-requirements/).

## 9. Correctness and property-based testing

Kiro also offers a Correctness workflow that uses property-based testing (PBT). Rather than checking only a few hand-picked examples, PBT expresses a property that should hold across a range of generated inputs.

For favorites, a conventional integration test might save the same article twice and assert that exactly one relationship exists. A more general property is:

> For any accessible article and any positive number of repeated successful save operations by the same user, exactly one corresponding favorite exists afterward.

Illustrative TypeScript-like pseudocode:

```typescript
forAll(validArticleIds, positiveIntegers, (articleId, n) => {
  // Start with an isolated state for this generated case.
  saveArticleNTimes(articleId, n)

  expect(countFavoritesFor(articleId)).toBe(1)
})
```

This is not a real Kiro API or runnable testing-library example. A real test would supply the authenticated user, await operations, isolate state and use a suitable generator. Sequential repetitions also do not establish concurrency correctness; concurrent requests require separate verification.

Kiro's integration helps derive properties from requirements, record them in design artifacts and generate corresponding implementation/test tasks. The session's documentation review found that PBT tasks are optional by default and that the integrated Correctness feature is available in the IDE, not in CLI, Web or Mobile. This is a product capability distinction, not a restriction on running ordinary PBT libraries through another agent interface. See [Correctness](https://kiro.dev/docs/specs/correctness/) and [the product documentation](https://kiro.dev/docs/).

Property-based testing is not a formal proof. Generated cases cover a finite sample, and the property itself may be wrong or too weak. An agent can generate tests that agree with its mistaken interpretation of a requirement. Tests must therefore be reviewed against the agreed behavior.

### Different checks answer different questions

| Check | Question |
| --- | --- |
| Requirements analysis | Have we described the right behavior consistently? |
| Design review | Can the proposed approach satisfy it within our constraints? |
| Acceptance and property-based tests | Does observed implementation behavior satisfy the specified examples and properties? |
| Code review and CI | Is the implementation sufficiently maintainable, secure and verified for merge? |

No single check replaces the others. A requirements analysis is not a security review, a green test suite is not proof of correct product intent, and a completed task list is not release evidence.

## 10. Applying the same approach with Codex or Claude Code

The three-artifact structure, EARS, review gates, traceability and property-based tests are transferable engineering techniques. You do not need to change coding agents to adopt them.

A reusable instruction for a skill or an agent workflow might be:

```markdown
Use a specification-first workflow.

Create three artifacts:

1. requirements.md
   Describe observable behavior, acceptance criteria,
   constraints and edge cases.

2. design.md
   Describe the technical approach, considering existing
   architecture, contracts and project conventions.

3. tasks.md
   Break the implementation into independently verifiable
   tasks linked to requirements.

Inspect the repository before proposing design decisions.
Ask clarifying questions when important behavior is unclear.
Do not silently invent business rules.

Do not proceed to the next artifact until I approve the
current one. Do not modify application code until the
specification and implementation plan are approved.
```

For implementation, a useful follow-up is to ask the agent to execute an agreed task, run the relevant checks and report the changed files, requirement references, test results and unresolved issues. Review the actual diff and evidence rather than accepting a narrative summary alone.

The distinction is integration. Kiro provides the workflow as part of its agent harness — the surrounding mechanisms that organize and control agent execution. With a custom approach, you decide how instructions, project files, review gates, skills and automation work together. A prompt asking an agent to stop is not a hard enforcement boundary; if a gate must be guaranteed, use an appropriate external control or human approval process.

| Aspect | Kiro | Custom Codex / Claude Code workflow |
| --- | --- | --- |
| Specification artifacts | Built-in structure | Define and maintain your own |
| Stage approvals | Integrated in standard spec workflows | Agent instructions, skills or external controls |
| Task tracking | Integrated | Markdown, issue tracker or custom workflow |
| Requirements analysis | Integrated capability | Review prompt or separate reviewer |
| Property-based tests | IDE integration | Testing libraries and agent instructions |
| Process customization | Within Kiro's supported mechanisms | More freedom, with maintenance cost |

Kiro is one way of packaging these techniques, rather than a fundamentally different theory of requirements engineering. A team that already has reliable workflows may gain more by adopting selected techniques than by replacing its agent environment.

## 11. When specifications are excessive

Specifications have a cost: writing, reading, correcting and synchronizing documents. Agent-generated Markdown is cheap to produce but not necessarily cheap to review. Excessive specification can hide the few important decisions among pages of routine detail.

Birgitta Böckeler's independent practitioner analysis reports a small bug for which Kiro produced four user stories and sixteen acceptance criteria. This illustrates the risk of a process whose overhead is disproportionate to the change. It is an experience report, not a controlled benchmark or proof that current Kiro behaves this way for every bug. The product has since expanded its workflow options. See [Understanding Spec-Driven Development](https://birgitta.tips/posts/spec-driven.html).

A practical selection guide (engineering recommendations, not vendor rules):

| Change | Suggested approach |
| --- | --- |
| CSS spacing adjustment | Direct coding |
| Obvious local bug | Direct coding plus regression test |
| Complex defect with regression risk | Bugfix Spec |
| Familiar CRUD feature | Quick Spec or a short custom spec |
| New behavior across API, SDK and frontend | Requirements-First |
| Architectural migration | Design-First |
| Sensitive authorization or persistence changes | Explicit requirements, design and rigorous independent verification |

The appropriate amount of specification depends on uncertainty, impact, coordination cost and reversibility — not merely the number of files changed. A one-line access-control change may deserve more scrutiny than a large mechanical refactor.

Common failure modes include approving vague requirements, allowing an agent to make policy decisions silently, prescribing unnecessary implementation details, confusing task completion with acceptance, and generating tests from the same unchallenged assumptions that produced the code.

## 12. Specification lifecycle and scope of this note

Kiro's durable files make a specification reviewable and reusable. That alone does not establish a permanently synchronized source of truth. If behavior changes after delivery, someone must decide which artifacts to update and how to check the code against the revised intent.

The session established the initial specification workflow and introduced the distinction between spec-first delivery and longer-lived spec-anchored development. It did not investigate Kiro's detailed post-delivery synchronization, how completed tasks are revised, or how its lifecycle compares with OpenSpec and GitHub Spec Kit. Those questions remain separate topics, rather than conclusions to infer from the existence of Markdown files.

Similarly, steering (persistent project guidance), hooks, skills and powers were identified as related agent-harness topics but were not explored in depth. This note does not claim that they enforce specification consistency or document their current configurations.

## 13. Takeaways for everyday engineering

Use the specification to make important decisions explicit before delegating implementation. Keep the requirements focused on observable behavior, the design focused on meaningful technical choices, and tasks focused on verifiable outcomes. Apply more review where wrong assumptions would be expensive or unsafe.

A small optional experiment is to take an upcoming cross-layer feature and create the three artifacts before allowing an existing coding agent to edit application code. Compare the questions exposed during specification review with those that would otherwise have surfaced during implementation. This evaluates the workflow without requiring a new application or a migration to Kiro.

The main lesson is that the value comes from better decisions and stronger feedback loops, not from producing a particular number of documents. Kiro integrates those loops into an agent workflow; their effectiveness still depends on the quality of requirements, design and verification.

## Sources / Further reading

The product documentation below was consulted in the learning session on 3 December 2026. Product capabilities are time-sensitive. No Kiro installation or live execution was performed; the examples are illustrative, and no comparative productivity benchmark was established.

- [Kiro — Specs](https://kiro.dev/docs/specs/) — overview of the specification workflow; consulted 2026-12-03.
- [Kiro — Requirements-First](https://kiro.dev/docs/specs/feature-specs/requirements-first/) — requirements, design and tasks; reported documentation update 2026-11-15, consulted 2026-12-03.
- [Kiro — Feature Specs](https://kiro.dev/docs/specs/feature-specs/) — workflow variants; consulted 2026-12-03.
- [Kiro — Quick Spec](https://kiro.dev/docs/specs/quick-plan/) — streamlined spec generation; consulted 2026-12-03.
- [Kiro — Bugfix Specs](https://kiro.dev/docs/specs/bugfix-specs/) — defect-oriented workflow; consulted 2026-12-03.
- [Kiro — Analyze Requirements](https://kiro.dev/docs/specs/analyze-requirements/) — requirements self-evaluation; consulted 2026-12-03.
- [Kiro — Correctness](https://kiro.dev/docs/specs/correctness/) — property-based testing integration; consulted 2026-12-03.
- [Kiro — How Kiro works](https://kiro.dev/docs/how-kiro-works/) — agent architecture and related harness concepts; consulted 2026-12-03.
- [Mavin et al. — Easy Approach to Requirements Syntax](https://doi.org/10.1109/RE.2009.9) — original EARS paper, 2009.
- [Birgitta Böckeler — Understanding Spec-Driven Development](https://birgitta.tips/posts/spec-driven.html) — independent practitioner analysis of specification workflows and overhead; consulted 2026-12-03.
