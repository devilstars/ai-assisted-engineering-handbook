---
title: "Spec-anchored development"
tags:
  - ai-engineering
  - specifications
  - requirements-engineering
  - coding-agents
  - verification
last_verified: 2026-12-01
---

# Spec-anchored development

[Learning roadmap](../../ROADMAP.md)

Spec-anchored development is an approach in which a maintained specification serves as a persistent reference for implementing, verifying and evolving software. It matters because a coding agent may implement a feature correctly today and violate the same business rule next month, when the original task and conversation are no longer in its context.

The central idea is to preserve engineering intent independently of any particular AI session. A task is temporary; the specification remains relevant throughout the life of the feature. Implementation should conform to the agreed specification, and intentional changes to behavior should be reflected in that specification.

## The mental model

Writing requirements before coding is not new. What distinguishes spec-anchored development is what happens **after** the initial implementation: the specification remains useful and is maintained alongside the code.

Birgitta Böckeler's [Understanding Spec-Driven Development](https://birgitta.tips/posts/spec-driven.html) distinguishes three approaches. The terminology is useful, but it is not a universally standardized taxonomy or a proven maturity ladder.

| Approach | Role of the specification | What happens after implementation? |
|---|---|---|
| Spec-first | Guides initial implementation | May be discarded or become outdated; future development can proceed directly against code. |
| Spec-anchored | Persistent reference for intended behavior | Specification and implementation evolve together; both are used in future tasks. |
| Spec-as-source | Primary input from which code is generated | In the strict interpretation, changes are made to the specification rather than manually to generated code. |

Conceptually:

```text
Spec-first:       Spec v1 --> Code v1 --> Code v2

Spec-anchored:    Spec v1 --> Spec v2 --> Spec v3
                     |           |           |
                  Code v1 --> Code v2 --> Code v3

Spec-as-source:   Spec v1 --> Spec v2 --> Spec v3
                     |           |           |
                  Generate    Generate    Generate
                     |           |           |
                  Code v1     Code v2     Code v3
```

In the middle model, the vertical relationships represent maintained conformance, not necessarily automatic generation. Engineers can still write code, review architectural decisions, refactor and fix bugs directly. Not every code change requires a specification change.

Spec-driven development (SDD) is often used as an umbrella term for these approaches. Different tools and authors use it differently, so ask what happens to the specification after a feature ships rather than relying on the label.

## A concrete example: archiving and searching a content library

Consider an illustrative Symfony API, Nuxt frontend and TypeScript SDK for a content library. This is a hypothetical engineering scenario, not an experiment executed against a real repository.

### Without a persistent specification

The initial task given to Claude Code or Codex is:

> Implement content archiving. Archived content should not appear in the user's library, but administrators should still be able to access it.

The agent adds an `archivedAt` field, updates the relevant queries, implements an endpoint and writes tests. The pull request is reviewed and merged.

A month later, another agent receives a new task:

> Add content search to the library.

It may implement search correctly from a technical perspective but return archived content to end users. The original task is closed, the earlier conversation is unavailable, and the existing list endpoint does not necessarily reveal whether filtering archived content is a local implementation choice or a system-wide business rule.

A competent agent might infer the rule from code and tests, but inference is not a reliable substitute for explicit intent.

### With a persistent specification

During the original work, create a maintained document such as `docs/specs/content-library.md`:

```markdown
# Content Library

## Archiving

- CL-01: Administrators can archive content.
- CL-02: Archived content remains in persistent storage.
- CL-03: Archived content must not be accessible through
  end-user library interfaces.
- CL-04: Administrators retain access to archived content.
- CL-05: Archiving does not remove existing user completion records.
```

The specification, implementation and tests are reviewed together. When search is introduced, the agent receives a reference to the same document:

> Read `docs/specs/content-library.md` before implementing content search. Preserve all existing library requirements.

Now CL-03 is an explicit behavioral constraint that applies to search as well as existing browsing interfaces. The agent need not reconstruct the original decision from an old controller or task description.

The specification does not prescribe a `ContentArchiveService`, a Doctrine filter or a particular repository method. Those are implementation decisions. The specification captures what must remain true even when the implementation changes.

This distinction is especially valuable in a monorepo, where one business rule may affect the Symfony backend, the OpenAPI contract, the SDK and the Nuxt application. Hiding an item in the frontend alone, for example, is not sufficient if the requirement also prohibits accessing it through the API.

## Task specifications versus feature specifications

A task specification describes the work to perform now. A feature specification describes the behavior that should remain true afterward.

| Task specification | Feature specification |
|---|---|
| Add an archiving endpoint. | Administrators can archive content. |
| Add filtering to the repository. | Archived content is not visible to end users. |
| Implement a Restore button. | Administrators can restore archived content. |
| Add search tests. | Search respects the visibility rules for content. |

A task can move from created to in progress to done. A feature specification moves from draft to agreed to implemented, and then continues to evolve. The latter is not finished simply because the first implementation shipped.

Detailed Linear or ClickUp tickets can be useful inputs, but hundreds of historical tickets do not automatically constitute a maintained specification. Agents would still need to determine which decisions remain valid and which have been superseded.

Markdown in Git is a convenient implementation of this idea because changes can be reviewed alongside code. It is not a requirement of the methodology. Another documentation system can work if the reference is current, discoverable and reliably accessible to the people and agents performing the work.

## Specification evolution

Suppose the product later allows users to access archived content through their completion history. That is an intentional change to the original behavior, not a bug fix or refactor.

The old CL-03 is now too broad. Update it and introduce a new requirement:

```diff
- CL-03: Archived content must not be accessible through
- end-user library interfaces.
+ CL-03: Archived content must not appear in library
+ browsing or search results.
+
+ CL-06: Users retain access to archived content through
+ their completion history.
```

This preserves the original browsing and search restriction while defining an explicit exception. Before implementation, the team may need to clarify whether history access applies only to the user's own completion records and how direct API access is authorized. The agent should not silently invent that policy.

A single pull request might now contain changes to:

```text
docs/specs/content-library.md
docs/openapi.yaml
src/...
tests/...
packages/sdk/...
apps/frontend/...
```

These are illustrative paths, not a required repository structure. Update only the artifacts actually affected. If the API contract does not change, for instance, it need not be edited merely to make the pull request appear comprehensive.

| Type of change | Specification | Implementation | Tests |
|---|---|---|---|
| New or changed product requirement | Update | Update | Update or extend |
| Bug fix | Usually unchanged | Correct | Add or strengthen regression coverage |
| Behavior-preserving refactoring | Unchanged | Refactor | Behavioral expectations remain unchanged; test implementation may need adjustment |

The key rule is that the specification describes agreed intent, not whatever behavior the code happens to exhibit. Rewriting a requirement to match a bug is not synchronization; it silently changes the product contract.

Conversely, specifications can themselves be wrong or stale. A discrepancy should be investigated rather than automatically treating either artifact as infallible.

## A lightweight agent workflow

No specialized CLI, MCP server or multi-agent orchestration is necessary. A practical workflow is:

1. **Understand:** read the relevant specification and inspect the existing implementation and tests.
2. **Clarify:** identify affected requirements, ambiguities and discrepancies between documented and observed behavior.
3. **Agree:** obtain a decision on material changes to intended behavior. Do not require human approval of every routine technical choice.
4. **Implement:** make the agreed change within existing architecture and project conventions.
5. **Verify:** check new behavior and relevant existing requirements, including regression cases.
6. **Synchronize:** ensure the maintained specification, implementation and verification evidence are consistent before merging.

These are conceptual steps, not mandatory checkpoints or separate agent sessions. A single agent can carry out most of them for a straightforward task.

The human retains responsibility for product semantics, important trade-offs and approval of changes to agreed requirements. The agent can handle repository investigation, propose an implementation, write code and tests, and produce evidence for review.

### Repository-level instructions

A root `AGENTS.md` can define how agents use specifications:

```markdown
## Feature specifications

Behavioral specifications are stored in docs/specs/.

Before modifying a feature:
- Read the relevant specification.
- Identify requirements affected by the change.
- Preserve unrelated existing behavior.
- Report conflicts between the specification and code.

Do not silently change agreed requirements.

When an approved change affects behavior,
update the relevant specification and tests.
```

This is ordinary Markdown project policy, not special CLI syntax. Codex and Claude Code can both be instructed to follow this policy; use the repository instruction mechanism appropriate to the agent rather than assuming every agent automatically discovers `AGENTS.md` in the same way. For Claude Code, the policy can be placed in or referenced from its configured `CLAUDE.md` instructions.

The general rule belongs in repository instructions; detailed domain behavior belongs in the relevant feature specification. This is an example of progressive disclosure: agents discover the policy at the start of work and load detailed context only when relevant.

### A task-level prompt

```text
Implement content search in the Library module.

Use docs/specs/content-library.md as the behavioral reference.

Before implementation, identify affected requirements and
any conflicts or ambiguities.

Preserve existing behavior unless a change has been
explicitly agreed.

Verify the implementation against the relevant requirements
and report any remaining gaps.
```

This prompt gives the agent a reference, a scope and a verification expectation. It does not micromanage classes, files or variable names. The agent still needs to examine the code to discover how the feature fits the architecture.

## Specification drift and verification

Specification drift is the divergence between documented requirements and actual system behavior as the system changes.

It is particularly dangerous with coding agents because stale documentation can look authoritative. An agent may even undo a legitimate earlier change while trying to restore compliance with an obsolete requirement. Keeping documents in Git helps review changes but does not automatically prevent drift.

One useful countermeasure is requirements traceability: maintaining a discoverable relationship between a requirement and evidence that the implementation satisfies it.

For the evolved content library specification, a lightweight mapping might look like this:

| Requirement | Relevant verification |
|---|---|
| CL-01 | API tests for authorized archiving and rejection of unauthorized requests, according to the agreed authorization policy |
| CL-02 | Persistence integration test confirming that archived content remains stored |
| CL-03 | Library browsing and search tests excluding archived content |
| CL-04 | Administrator API access test |
| CL-05 | Completion-record preservation test |
| CL-06 | Archived content access through completion history, with relevant authorization cases |

Stable requirement IDs are useful for references in review, tests and agent reports, but a formal traceability matrix is optional. Use the amount of structure justified by the risk and complexity of the feature.

An illustrative PHPUnit test outline:

```php
public function testSearchExcludesArchivedContent(): void
{
    // Arrange archived content matching the search query.
    // Execute search as an end user.
    // Assert that archived content is absent.
}
```

This is a test design sketch, not an implemented or executed test. A real test should include meaningful fixtures, a matching non-archived item to establish that search actually works, and concrete assertions. Negative cases are particularly important for access and visibility rules.

Passing tests are evidence, not proof of complete conformance. An agent can misunderstand a requirement and write tests that reproduce the same misunderstanding. Independent review, representative behavioral scenarios, contract tests and targeted manual checks can complement the test suite where warranted.

The broader idea predates generative AI. Martin Fowler's [Specification by Example](https://martinfowler.com/bliki/SpecificationByExample.html) (2004) discusses how concrete examples clarify expected behavior. Examples and executable tests are useful but need not replace general requirements. The 2026 paper [The impact of GenAI on the future of requirements engineering](https://link.springer.com/article/10.1007/s00766-026-00477-6) discusses specification-oriented AI development and the difficulty of maintaining and evaluating conformance.

### What to inspect during code review

Review both the implementation and the intended behavior. Ask whether a changed requirement was actually approved, whether unaffected requirements still hold, whether tests exercise the relevant behavior, and whether API or SDK contracts need to change. If an agent reports that a specification and the code disagree, investigate which reflects the agreed product intent before choosing a repair.

Do not demand a document diff in every pull request. A behavior-preserving refactor should not require rewriting a functional specification.

## Organizing specifications without duplicating sources of truth

The session established the distinction between permanent behavioral requirements and temporary tasks, but did not fully explore a repository-wide specification architecture. The following is a lightweight recommendation derived from that distinction.

Use feature or module specifications for coherent business behavior, OpenAPI for the machine-readable HTTP interface, and technical design documents or architectural decisions for important implementation constraints and rationale. Keep transient plans and implementation tasks separate from the maintained behavioral baseline.

For example, the library specification explains who may access archived content; OpenAPI describes the endpoint, response shape and documented errors; tests provide evidence that the behavior is implemented. These artifacts are complementary. Avoid maintaining the same detailed schema or rule in several independent documents when a reference to the authoritative artifact is sufficient.

Prefer a specification boundary that matches a coherent feature or domain. A single enormous product specification increases context and maintenance costs, whereas a permanent document for every small ticket fragments intent. Cross-cutting rules such as authorization may deserve a shared reference rather than copies in every module.

## Tools and alternatives

The technique is independent of tooling. The session examined several tools with related workflows:

| Tool | Relevant idea |
|---|---|
| [GitHub Spec Kit](https://github.github.com/spec-kit/) | Structured workflow connecting specifications, planning, tasks, implementation and consistency checks. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Separates current specifications from proposed changes; completed changes can be incorporated into the maintained baseline. This is especially relevant to spec-anchored work. |
| [Kiro Specs](https://kiro.dev/docs/specs/) | Connects requirements, design and tasks and supports their evolution as a feature changes. |
| Markdown + Git + coding agents | Minimal custom approach with repository-specific conventions and no additional workflow framework. |

These descriptions are conceptual, based on the session's source review on 2026-12-01. Exact commands, versions and integration details are intentionally omitted because they were not needed to understand the methodology.

A tool that generates specifications before coding is not automatically spec-anchored. The decisive question is whether those specifications remain maintained, discoverable and actively used in later changes.

## When to use it — and when not to

Spec-anchored development has particularly high potential value for long-lived features with complex business rules, authorization policies, API and SDK contracts, shared UI component behavior, and systems maintained by multiple developers or agents. These are situations where knowledge must survive across sessions and where inconsistent interpretation can have meaningful consequences.

The maintenance cost may outweigh the benefit for one-off scripts, disposable prototypes, trivial visual fixes, typos and dependency updates that do not alter behavior. An obvious local bug may need only a regression test and a concise task description, provided no agreed requirement is being changed.

For a Symfony/Nuxt/SDK monorepo, start with a small number of important feature specifications and shared contracts rather than attempting to document every existing behavior. A short document that is actually consulted and maintained is more useful than an exhaustive document that becomes stale. This is a practical recommendation, not an empirically established size threshold.

Common failure modes include:

- Treating closed tickets or generated implementation plans as the current behavioral baseline.
- Over-specifying class names and algorithms when only externally observable behavior needs to be constrained.
- Letting the agent silently resolve material product ambiguities or rewrite requirements to match defective code.
- Keeping several competing versions of the same requirement across documentation, tickets and plans.
- Assuming that generating a specification, using a particular tool or passing tests guarantees conformance.
- Adding heavy approval ceremonies to every small change.

For a small existing project, an optional experiment is to choose one important rule, write a short maintained feature specification, and reference it during the next related agent task. Inspect whether the agent discovers the rule, preserves it and provides relevant verification evidence. This is a suggested experiment, not one performed in the session.

## Relationship to prompt and context engineering

Prompt engineering improves how a specific request is communicated. Context engineering determines what information is available to the agent and when. Spec-anchored development adds a lifecycle discipline: important behavioral intent persists across requests and is maintained as the product evolves.

A well-written prompt may disappear with a conversation. A maintained specification can inform the next prompt, agent, reviewer and implementation. It is therefore both a reusable context artifact and an engineering agreement, not merely a longer prompt.

The central principle is:

**The task is temporary. The specification is persistent. The implementation must conform to the agreed specification.**

## Sources / Further reading

The following sources were referenced in the learning session, with source checks reported on 2026-12-01. No new tool-version claims are made in this note. The examples, workflow recommendations and diagrams are explanatory rather than demonstrated experimental results; the sources do not establish that spec-anchored development universally improves productivity.

- Birgitta Böckeler, [Understanding Spec-Driven Development](https://birgitta.tips/posts/spec-driven.html) — October 2025; update reported September 2026. Source of the spec-first / spec-anchored / spec-as-source distinction.
- [The impact of GenAI on the future of requirements engineering](https://link.springer.com/article/10.1007/s00766-026-00477-6) — 2026; research discussion of AI-assisted requirements engineering and specification conformance.
- Martin Fowler, [Specification by Example](https://martinfowler.com/bliki/SpecificationByExample.html) — 2004; historical foundation for clarifying requirements through examples.
- GitHub, [Spec Kit](https://github.github.com/spec-kit/) — official project documentation, consulted December 2026.
- Fission AI, [OpenSpec](https://github.com/Fission-AI/OpenSpec) — official repository, consulted December 2026.
- Kiro, [Specs documentation](https://kiro.dev/docs/specs/) — official documentation, consulted December 2026.
