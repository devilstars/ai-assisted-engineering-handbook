---
title: "Specification-driven development and three maturity levels"
tags:
  - ai-engineering
  - spec-driven-development
  - context-engineering
  - verification
last_verified: 2026-12-01
---

# Specification-driven development and three maturity levels

[Learning roadmap](../../ROADMAP.md)

Specification-driven development (SDD) is an approach in which an explicit specification of intended software behavior guides implementation and verification. Depending on the approach, that specification may also guide subsequent maintenance or become the source from which implementation is generated.

For AI-assisted engineering, the practical benefit is control over delegated decisions. A coding agent can produce technically sound code that implements the wrong product behavior. A reviewed specification makes important decisions explicit before the agent writes code and gives engineers a stable reference against which to evaluate the result.

## The mental model: from instructions to intended behavior

Imagine a content library backed by a Symfony API, a TypeScript SDK and a Nuxt frontend. Administrators need to archive published content. This is an illustrative scenario, not an experiment performed on a real repository.

Without a separate specification, the task might be:

```text
Implement content archiving. Archived content should no longer
be visible to users. Add the necessary API endpoint, UI changes
and tests.
```

This sounds reasonable, but the agent still has to decide whether archived content is accessible through a direct URL, whether administrators can restore it, whether existing references survive, and what repeated archive requests should do. The repository may answer some of these questions, but it cannot reliably reveal a product decision that has never been made.

With SDD, the engineer and agent first establish the intended behavior. For example, `content-archiving.md` could contain:

```markdown
# Content archiving

## Requirements

R1. Administrators can archive published content.
R2. Archived content is excluded from user-facing lists.
R3. Direct user access to archived content returns 404.
R4. Administrators can restore archived content.
R5. Archiving preserves content and existing references.
R6. Archiving an already archived item succeeds without
    changing its state.

## Out of scope

- Permanent deletion
- Scheduled archiving
- Bulk archiving
```

The agent can now propose an implementation without silently deciding those product rules. It still needs to inspect authorization, persistence, API conventions and frontend integration. The specification is not a substitute for repository context, nor is this small example a complete production contract: restore behavior, authorization boundaries and response details may require further clarification.

The important distinction is between **what must be true** and **how to make it true**. Class names, SQL queries and component structure can usually be delegated within existing architectural constraints. Observable behavior, compatibility promises, security boundaries and consequential product trade-offs require human ownership or explicit delegation.

A sufficiently clear issue or acceptance-criteria document can already serve as a spec. SDD does not require a particular template, a separate file for every task, or a waterfall process. Requirements can be refined as new information emerges, provided changes to intent are visible and approved appropriately.

## The three levels

In her article [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) (15 October 2025), Birgitta Böckeler distinguishes three ways to use specifications in AI-assisted development: **spec-first**, **spec-anchored** and **spec-as-source**.

These are useful categories of specification ownership and lifecycle, not an industry standard or a validated maturity ranking. The decisive difference becomes visible when a feature changes after its initial delivery.

### Level 1 — Spec-first

A specification is prepared before implementation and guides the current task. After delivery, it can remain as a historical record without being maintained as a description of current behavior.

```text
Initial task:       feature spec -> implementation v1
Subsequent task:    change spec  -> implementation v2
```

Suppose the archive feature is delivered and two months later bulk archiving is requested. The team writes a new `bulk-archiving.md` describing that change. The original task document can still list bulk archiving as out of scope: it describes the original delivery, not necessarily today's system.

The specification is a task input. This makes spec-first a good fit for bounded features, migrations, complex tickets and work delegated to an autonomous coding agent. It gives the team a reviewable target without imposing a permanent documentation obligation.

The weakness is knowledge fragmentation. After many changes, a new agent may need to reconstruct current requirements from historical issues, code, tests and conversations. Old specifications should therefore be clearly identified as historical rather than presented as current contracts.

### Level 2 — Spec-anchored

A maintained specification remains relevant after the feature is delivered. Future changes use it as a reference and update it when intended behavior changes.

```text
Initial delivery:   living spec v1 <-> implementation v1
Later change:       living spec v2 <-> implementation v2
```

For bulk archiving, the team might approve an atomic operation and update the existing archive specification:

```diff
+ R7. Administrators can archive multiple items in one operation.
+ R8. Bulk archiving is atomic: either all requested items are
+     archived or none are.

  ## Out of scope
  - Permanent deletion
  - Scheduled archiving
- - Bulk archiving
```

Atomicity is an illustrative product decision, not an automatic consequence of SDD. It should be agreed before implementation.

Now an engineer or a fresh agent can read a maintained description of current intended behavior instead of reconstructing it from closed tickets. The specification acts as a durable behavioral contract and a useful source of repository context.

Humans and agents can still edit code directly. A refactoring that preserves the documented behavior does not require a functional spec update. A change to observable behavior or a documented architectural constraint does.

The main failure mode is **spec drift**: the specification and implementation gradually diverge. Preventing drift requires ownership, review and verification rather than simply storing Markdown in Git. For example, a pull request changing the archive API should identify affected requirements and update the relevant spec when the intended contract changes.

### Level 3 — Spec-as-source

Within a defined generation boundary, the maintained specification is the primary artifact edited by humans. The implementation is derived from it rather than maintained through direct edits to generated code.

```text
Maintained specification + generation mechanism
                     |
                     v
              generated implementation
```

If generated code has a defect, the lasting repair belongs in the source specification, generation mechanism or separately maintained extension point. Patching generated output alone makes the fix vulnerable to being overwritten.

There are familiar non-AI analogues: OpenAPI-driven TypeScript client generation, GraphQL schema-based type generation and Protocol Buffers code generation. These examples apply to a bounded artifact; generating an SDK does not make the entire application spec-as-source. OpenAPI may describe HTTP contracts without fully expressing business rules, authorization or persistence semantics.

Traditional generators operate on structured inputs with defined transformation rules. An LLM interpreting a natural-language specification does not automatically offer equivalent reproducibility. Böckeler's 2025 article discusses early Tessl experiments in this context; those observations are historical, not a current benchmark of Tessl or other agents.

Generating an entire Symfony/Nuxt application from natural-language specs is therefore substantially more demanding than generating a typed client. Regeneration needs strong checks for behavioral regressions, compatibility, security, and unwanted changes. The specification must contain enough information to preserve the properties that matter, and the team must retain a workable recovery path.

### Comparison

| Dimension | Spec-first | Spec-anchored | Spec-as-source |
| --- | --- | --- | --- |
| Role of the spec | Task input | Maintained behavioral reference | Primary source within a generation boundary |
| Maintained after delivery | Optional | Yes | Yes |
| Describes current intent | Not necessarily | Yes | Yes, by design |
| Direct code edits | Allowed | Allowed | Not part of normal maintenance for generated artifacts |
| Main benefit | Clarifies a delegated task | Preserves intent across changes and agent sessions | Reduces manual maintenance of derived artifacts |
| Main risk | Lost or fragmented context | Spec drift | Generation defects and unstable regeneration |
| Typical maintenance burden | Lower | Ongoing | Potentially substantial |

These costs are engineering judgments, not measured universal properties. A small schema with a reliable generator can be cheaper to maintain than a large living natural-language spec.

## Combining levels in a monorepo

A project does not need to choose one level globally. A practical hybrid might look like this:

```text
monorepo/
  docs/
    features/
      content-library.md       # maintained behavioral spec
      authorization.md         # maintained rules
    changes/
      bulk-archiving.md         # task-specific proposal
      search-performance.md     # task-specific proposal
  api/
    openapi.yaml                # maintained API contract
  packages/
    sdk/
      generated/
        types.ts                # derived from OpenAPI
        client.ts               # derived from OpenAPI
  backend/
  frontend/
```

The living feature specs describe durable intent. Change proposals describe what is different for a particular delivery. Once a change is approved and implemented, relevant decisions are incorporated into the living spec. The proposal can then become historical. The SDK is generated from the authoritative API contract, while backend and frontend implementation remain editable.

This directory layout is illustrative, not a required SDD structure. The important part is clear ownership: avoid maintaining the same rule independently in several documents. A behavioral spec can reference the OpenAPI contract instead of duplicating every request and response schema.

For a shared component library, the same principle applies: preserve durable interaction and accessibility contracts where useful, use temporary specs for individual changes, and generate types or other derived artifacts only where the generation boundary is reliable.

## Specification, implementation and verification

A specification states what should happen. Implementation determines what the system actually does. Verification provides evidence about whether the implementation meets expectations.

These are three different roles. Writing a more detailed specification does not itself enforce the requirements.

Consider R3 from the archive example. The agent filters archived items out of user-facing lists, but overlooks the endpoint that fetches an individual item. The feature appears to work in the UI while direct API access remains possible.

A verification strategy should exercise the relevant boundaries, not merely the successful UI path:

| Requirement | Example evidence |
| --- | --- |
| R1 | Authorized administrator can archive a published item |
| R2 | User-facing collection excludes archived items |
| R3 | Direct user request for archived item returns 404 |
| R4 | Authorized restoration works |
| R5 | Content and existing references remain persisted |
| R6 | Repeated archive request succeeds without additional state change |
| Bulk atomicity, if approved | A failed bulk operation leaves all targeted items unchanged |

These are proposed checks, not executed tests or reported results. Security-sensitive behavior also needs negative authorization and tenant-isolation cases where applicable.

Requirement IDs can help trace tests and review findings to intent. They are optional; the value comes from being able to explain what each check establishes. Contract validation, functional tests, CI and independent review complement SDD. Passing tests are evidence for the cases they exercise, not proof that the specification is complete or that every behavior is correct.

When the same agent writes both implementation and tests, it can reproduce its own misunderstanding in both. Independent review against the approved spec is especially useful for consequential changes. Test-driven development is complementary: TDD guides implementation through test feedback, while SDD establishes the intended behavior that tests should express.

## Working with Codex or Claude Code

A minimal workflow needs no specialized tool: a reviewed spec, repository instructions, Git and appropriate tests are sufficient to start. For a meaningful change, separate clarification, implementation and verification, but scale the process to risk.

An illustrative agent instruction:

```text
Read docs/features/content-library.md and the existing implementation.
Treat the approved specification as the intended behavior.

Identify ambiguities and conflicts before implementation. Do not
silently invent product requirements. Ask about consequential decisions
that cannot be resolved from existing contracts or project conventions.

Implement the approved archiving requirements using existing project
conventions. Add functional tests covering each affected requirement.

Do not change the specification merely to make the implementation appear
compliant. Propose necessary requirement changes for approval.

Report the verification results, affected requirements and remaining gaps.
```

The same instructions work conceptually for either agent; this is a prompt, not a tool-specific command. Project-wide expectations about spec ownership can live in repository instructions such as `AGENTS.md` or the corresponding agent configuration. Keep feature-specific behavior in its own authoritative artifact.

For independent review, a useful instruction is:

```text
Review the approved specification and the implementation diff.
Check behavior, authorization, compatibility and test coverage against
all affected requirements. Report concrete discrepancies and missing
evidence. Do not modify the implementation or specification during review.
```

The human still owns the intended outcome and consequential exceptions. The agent can help draft requirements, identify gaps, design the implementation, write tests and collect evidence. An approved spec should not become an obstacle to discovering a better design: the agent can propose changes, but should not quietly rewrite the acceptance target.

## What if the spec, code and tests disagree?

Suppose six months later the living archive spec says that direct user access is forbidden, the API permits it, and functional tests explicitly expect successful access. Nobody remembers why the behavior changed.

Which artifact is the source of truth? The answer depends on what each is authoritative for. The code describes implemented behavior; the tests encode checked expectations; the approved specification represents intended behavior within its scope. None alone proves that the current product decision is correct.

In spec-first, the old document may simply be historical. Investigate later approved changes before deciding that the code is defective. In spec-anchored development, there is a conflict between the maintained contract and implementation. Establish whether the behavior change was authorized, then repair the implementation and tests or approve a spec revision. In spec-as-source, also investigate the generation process, source changes and possible manual modifications to generated output.

Review Git history, decisions, relevant requirements and actual behavior. If the intended behavior cannot be established, escalate the product or security decision rather than asking an agent to guess. For potential authorization exposure, assess and contain the risk promptly.

## Tooling: useful workflows, not automatic maturity

The following capabilities were checked against public official documentation on 1 December 2026. They describe documented workflows, not tools executed during this session.

| Tool | Relevant approach |
| --- | --- |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | Structures feature development around project principles, specification, planning, tasks, implementation and a convergence step. Review its reports and independently verify the result. |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Separates change proposals from maintained specifications. Its documented archive workflow updates the specs, making it a natural fit for a spec-anchored process. |
| [Kiro](https://kiro.dev/docs/specs/) | Supports feature and bugfix specifications, requirements-first and design-first workflows, and a lighter Quick Spec option that skips approval gates. |
| Codex or Claude Code without an SDD toolkit | A team can establish the same artifact lifecycle and review conventions with normal repository files and agent instructions. |

Installing a toolkit does not establish a living-spec process. A team that abandons its generated specs after implementation is still practicing spec-first in lifecycle terms. Conversely, a team that maintains and reviews plain Markdown contracts can practice spec-anchored development without specialized tooling.

## What the evidence actually supports

SDD is plausible as a way to clarify intent, retain knowledge and control delegation. Evidence for universal quality or productivity improvements is more limited.

Brenn Hill's [Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects: An Empirical Test of Spec-Driven Development Claims](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84) (ESEM 2026) examined ordinary open-source pull request workflows. After matching on observed risk factors, the study did not find a statistically significant defect reduction associated with specification artifacts, nor a protective effect on rework. Its artifacts were predominantly linked issues and tickets, not the output of modern dedicated SDD tools. Observational design and defect attribution limitations constrain the conclusions. This is evidence against assuming that documentation alone reduces defects, not a demonstration that every SDD workflow fails.

A newer revision of [Spec-Driven Development as Prescribed and as Practiced](https://arxiv.org/abs/2608.25202v5), by Shyam Agarwal, Anmol Singhal, Andrew Macvean, Bogdan Vasilescu and Travis Breaux (first submitted 25 August 2026; v5, 16 November 2026), extends the SpecMine work discussed in the original session. It reports a corpus of 470,795 spec files from 73,030 public GitHub repositories, alongside analysis of 266 repositories, practitioner interviews and online discussions. Practitioners described improved agent reliability but also added planning and review effort, and tended to check alignment around delivery rather than continuously. These findings illuminate actual practice; they do not establish causal superiority over alternative workflows.

The practical conclusion is to treat SDD as an engineering control, evaluate its effects in the local context, and avoid using the amount of specification text as a proxy for quality.

## Choosing the right amount of specification

| Situation | Reasonable starting point |
| --- | --- |
| Obvious CSS correction | Direct fix and appropriate regression check |
| Small list filter | Short acceptance criteria or lightweight spec-first |
| New feature with several unresolved decisions | Spec-first with reviewed requirements |
| Long-lived business module | Spec-anchored for stable behavior worth retaining |
| Authorization and tenant isolation | Maintained contracts plus strong negative tests and review |
| Backend–SDK–frontend interface | Maintained API and compatibility contracts |
| Generated TypeScript SDK | Spec-as-source within the generation boundary |
| Entire app generated from natural-language specs | Experimental; require strong evidence and recovery mechanisms |

These are recommendations, not rules. A small security change can deserve more care than a large cosmetic feature. Consider ambiguity, consequences of mistakes, future reuse of knowledge, coordination across interfaces, and the cost of keeping documentation accurate.

Common mistakes include specifying implementation details that are already clear from the repository, retaining every task document as if it were current policy, allowing agents to modify acceptance criteria to conceal defects, and assuming generated tests independently validate generated implementation. Another mistake is pursuing level three because it sounds more advanced. The best level is the one that gives the necessary control at a sustainable maintenance cost.

A small optional way to evaluate the approach is to apply it to the next nontrivial feature: agree on a short behavior spec, ask an agent to identify ambiguities, implement it, and review the diff against the spec. Record which decisions were clarified and which defects the review found. If the behavior will matter to future work, retain the spec; otherwise keep it as a historical task artifact. This is a practical trial, not a mandatory laboratory or proof of general effectiveness.

The central lesson is that the three levels are distinguished by **the authority and lifecycle of the specification**, not its length, format or the sophistication of the coding agent. Preserve intent where it is valuable, make its ownership clear, and verify that the implementation actually conforms.

## Sources / Further reading

- Birgitta Böckeler, [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), 15 October 2025. Original source for the three-level classification and historical tool observations.
- GitHub, [Spec Kit official repository](https://github.com/github/spec-kit), checked 1 December 2026.
- Fission AI, [OpenSpec official repository](https://github.com/Fission-AI/OpenSpec), checked 1 December 2026.
- Kiro, [Specs documentation](https://kiro.dev/docs/specs/), page updated 15 November 2026; checked 1 December 2026.
- Brenn Hill, [Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects: An Empirical Test of Spec-Driven Development Claims](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84), ESEM 2026, DOI 10.4230/LIPIcs.ESEM.2026.84.
- Shyam Agarwal et al., [Spec-Driven Development as Prescribed and as Practiced](https://arxiv.org/abs/2608.25202v5), arXiv:2608.25202, revision 5, 16 November 2026. Updated version of the SpecMine research discussed in the session.
