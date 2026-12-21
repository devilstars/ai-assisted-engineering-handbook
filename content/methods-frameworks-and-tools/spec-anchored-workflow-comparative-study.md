---
title: "Specification-based delivery — Spec-anchored workflow: comparative study"
tags:
  - ai-engineering
  - specification-driven-development
  - spec-anchored
  - coding-agents
  - software-delivery
last_verified: 2026-12-03
---

# Spec-anchored workflow: comparative study

[Learning roadmap](../../ROADMAP.md)

Spec-anchored workflow is an approach to software development in which a maintained specification serves as a durable reference for implementing, verifying and evolving functionality. It matters because an AI coding agent working on an existing system cannot reliably infer which parts of its current implementation reflect deliberate requirements and which are accidents, compromises or bugs.

The code tells us how the system is implemented. The specification tells us how it is supposed to behave. Keeping these two descriptions separate gives us a basis for detecting defects rather than automatically treating existing behavior as correct.

The important distinction is not whether we write Markdown documents or ask an agent to produce a plan. It is whether agreed intent survives the delivery of a feature and remains available for future changes, reviews and agent sessions.

## A concrete example: preserving the meaning of recorded data

Imagine a Symfony API, shared TypeScript SDK and Nuxt frontend for a water tracker. Users can enter water consumption in milliliters or US fluid ounces. Switching their preferred display unit must not change the underlying amount consumed.

In an ordinary agent-driven workflow, we might give Claude Code or Codex this instruction:

```text
Add support for milliliters and fluid ounces to the water tracker.
Allow users to switch between units.
Update the backend, SDK and frontend. Add tests.
```

The agent implements the feature, we review the pull request, and the task is completed. Three months later, another agent is asked to add custom bottle sizes. It reads the implementation and tests, trying to reconstruct the original intent. It might mistake a rounding implementation for a product requirement, preserve an existing bug, or change an important invariant because nothing clearly identifies it as such.

With a spec-anchored workflow, we maintain a document such as `docs/specs/water-tracking.md`:

```markdown
# Water tracking

## Requirements

- Users can record water in ml or US fl oz.
- Water consumption is persisted in milliliters.
- Input and display units are independent of the persisted amount.

## Invariants

- Changing display units must not change persisted consumption.
- Repeated unit switches must not accumulate rounding errors.

## Acceptance scenario

Given a recorded amount of 500 ml
When the user changes their display unit
Then the persisted amount remains 500 ml.
```

For the later feature, we can instruct the agent:

```text
Read docs/specs/water-tracking.md.
Extend water tracking to support custom bottle sizes.
Preserve existing invariants.
Propose changes to the specification before changing agreed behavior.
```

The agent no longer needs to reconstruct all product intent from code. It can compare its proposed changes against an independent reference. The particular persistence unit here is an illustrative design decision, not a universal requirement for metric systems. The example is hypothetical; no implementation or experiment was executed during the session.

## Comparing five approaches

Birgitta Böckeler's [Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) (15 October 2025) distinguishes three levels: spec-first, spec-anchored and spec-as-source. This is a useful practitioner taxonomy, not an industry standard. Adding prompt-driven and plan-driven work gives us a broader comparative model.

| Approach | Main reference during delivery | What survives delivery? | How the next change begins |
|---|---|---|---|
| Prompt-driven | Current request and repository context | Primarily code and tests | New prompt; infer intent from available evidence |
| Plan-driven | Agreed implementation plan | Code and tests; optionally the plan | Inspect the system and make another plan |
| Spec-first | Specification for the current feature or change | Code and tests; spec retention is optional | Define requirements for the new change |
| Spec-anchored | Maintained specification of intended behavior | Current specification, code and tests | Read the existing spec and propose an intentional change |
| Spec-as-source | Specification treated as the primary authoring source | Source specification and generated implementation | Change the source specification and regenerate or reconcile |

These categories describe workflow priorities, not mutually exclusive tool capabilities. A prompt-driven team can still document important decisions. A spec-anchored team can use plans, TDD and direct code editing. The dividing line is the role of the specification after delivery.

### Prompt-driven and plan-driven development

A prompt-driven task is often sufficient when the change is local, reversible and easy to verify. Plan-driven development adds an explicit implementation plan, helping the developer inspect scope and approach before allowing the agent to edit files.

A plan might say:

```markdown
1. Add a unit conversion service.
2. Update the water entry endpoint.
3. Extend the SDK types.
4. Add a unit selector to the frontend.
5. Write integration tests.
```

All five steps could be completed while still violating the requirement that unit changes preserve the stored amount. A plan describes **how we intend to achieve a result**; a specification describes **what must be true of that result**.

If a simpler implementation becomes apparent, the agent can revise the plan without changing the specification. This is a useful delegation boundary: the human controls agreed behavior and constraints, while the agent can choose technical details within that boundary.

### Spec-first versus spec-anchored

Spec-first means defining requirements before implementation. The specification may be an excellent acceptance reference for a particular feature but need not be maintained afterward.

Spec-anchored adds a lifecycle obligation: the relevant specification remains current as the feature changes. A feature ticket saved indefinitely in Git is not automatically a living specification. If it only describes what was intended six months ago, it is historical evidence, not necessarily the current behavioral contract.

Conceptually:

```text
Spec-first:
  Change request -> Task spec -> Implementation -> Acceptance

Spec-anchored:
  Current spec + Change request -> Agreed revised intent
       -> Implementation -> Verification -> Updated current spec
       -> Basis for the next change
```

### Spec-as-source

In the stricter spec-as-source model, the specification becomes the primary artifact that developers edit, and the implementation is generated from it. Direct editing of generated code is generally avoided under that model. Practical systems can be hybrid: for example, generating SDK types from OpenAPI while maintaining application behavior through ordinary code and living specifications.

Spec-anchored development does not require generation, nor does it assume that natural-language specifications are executable or complete enough to replace source code. It allows developers and agents to edit code directly while checking that it remains aligned with agreed intent.

There is no reason to treat these approaches as a mandatory maturity ladder. More structure can mean more control, but also more maintenance and review overhead.

## The delivery lifecycle

A lightweight spec-anchored workflow can be implemented without installing any SDD toolkit:

```text
Product intent
    |
Clarification
    |
Proposed specification or change to existing spec
    |
Human review of intended behavior
    |
Design / plan / tasks (as needed)
    |
Implementation and tests
    |
Verification against agreed intent
    |
Accepted code + maintained specification
    |
Next change
```

Clarification identifies ambiguous requirements, conflicting constraints and missing decisions before they become implementation assumptions. The specification captures the agreed result. Design and planning describe how to reach it, when that additional structure is useful. Verification checks the result, not just whether the planned steps were completed.

A mismatch can send work back to the implementation, tests, design or specification. Changing intended behavior requires an explicit decision rather than an agent silently adjusting the requirements to match its own code.

The workflow stages can have predictable inputs, outputs and review conditions. This does not make the model's reasoning or generated code deterministic. A natural-language specification is not a compiler input with a guaranteed unique interpretation.

### Evolving an existing specification

A later change should begin by identifying the current behavior, the requested difference and the invariants that remain in force. There are several reasonable ways to represent the change:

- **Direct revision:** edit the maintained spec on the feature branch and review its diff alongside the code. Simple for small changes and repositories with straightforward ownership.
- **Separate change specification:** maintain a proposal describing the new intent without immediately rewriting the baseline. Useful when a change is substantial, under discussion or being developed in parallel.
- **Delta specification:** explicitly describe added, modified and removed requirements relative to the baseline. This supports a clear distinction between current and proposed behavior, at the cost of a reconciliation step.

For the custom bottle feature, a delta might add the requirement that users can define a positive bottle capacity and log consumption using that capacity, while leaving the unit-independence invariant unchanged. The team must still decide unresolved behavior such as what happens to historical entries when a bottle definition changes. That question should not be answered accidentally through implementation.

These are practical alternatives, not an exhaustive methodology or a claim that one was tested in the session. The central obligation is to ensure the accepted change and maintained specification eventually describe the same intended behavior. Git history can preserve previous revisions without requiring duplicate permanent copies of every spec. During development, it is useful to distinguish proposed requirements from accepted baseline requirements; during staged rollout, deployed behavior may also lag the accepted repository state.

## Repository artifacts and their responsibilities

A possible monorepo structure is:

```text
project/
├── AGENTS.md
├── docs/
│   ├── specs/
│   │   ├── water-tracking.md
│   │   └── authorization.md
│   ├── decisions/
│   │   └── 001-metric-base-units.md
│   └── openapi.yaml
├── backend/
├── frontend/
├── sdk/
└── ui-components/
```

| Artifact | Responsibility |
|---|---|
| `AGENTS.md` | Rules for agent behavior and how to locate relevant project knowledge |
| Functional specification | Current intended product behavior and constraints |
| Invariants | Properties that must remain true across relevant changes |
| ADR (Architecture Decision Record) | Important architectural decisions and their rationale |
| OpenAPI | Machine-readable HTTP API contract |
| Tests | Executable checks of selected behavior and constraints |
| Plan and task list | Organization of the current implementation work |
| CI results | Evidence of checks performed on a particular revision |

Spec-anchored does not mean saving everything permanently or loading all documents into every agent session. Keep durable knowledge discoverable and load the relevant specifications when needed. Plans and task lists can be archived or discarded according to their continuing value. An ADR may remain valuable even when the implementation plan that led to it does not.

Avoid duplicating the same requirement across multiple documents unless there is a good reason and a clear synchronization mechanism. For example, OpenAPI can define the shape of the request and response, while a functional spec explains the domain invariant that a unit preference must not alter persisted consumption.

## Authority and conflicts between artifacts

Calling the specification the single source of truth is too simplistic. Different artifacts have authority over different questions:

| Question | Appropriate reference |
|---|---|
| What should the feature do? | Agreed functional spec |
| What is the agreed HTTP interface? | OpenAPI contract |
| Why did we choose this architecture? | ADR |
| What does the system actually do? | Implementation and observed runtime behavior |
| Which properties were checked? | Tests and CI evidence |
| What actions may the agent perform? | Project rules, permissions and execution harness |

Consider the following discrepancy:

```text
Specification: store water in milliliters.
Implementation: stores water in fluid ounces.
Tests: all green.
```

There are at least two explanations. The implementation might violate an agreed requirement, in which case code and tests need correction. Alternatively, the intended persistence model may have changed through a legitimate decision that was never reflected in the spec. The specification needs an approved revision in that case.

A third possibility is that the available evidence is insufficient to tell which explanation is correct. The agent should surface the conflict and request a decision rather than assuming either artifact is automatically right. In this example, a database migration could be expensive and affect existing data, so the agent should not undertake it merely because it found a mismatch.

The [Spec Kit guide to evolving specifications](https://github.github.com/spec-kit/how-to/evolving-specs.html) discusses distinguishing changes to intended behavior from corrections to implementation. This distinction is essential if specifications are to remain independent acceptance references.

An agent that is allowed to rewrite requirements whenever its implementation fails effectively controls its own evaluation criteria. This defeats the purpose of the anchor.

### A reusable agent instruction

The following is an illustrative repository instruction, not a tool-specific configuration requirement:

```markdown
## Specification-driven changes

When modifying existing functionality:

- Read the relevant maintained specifications.
- Identify affected requirements and invariants.
- Report conflicts between specifications, implementation and tests.
- Do not silently change agreed behavior.
- Obtain approval for changes to intended behavior.
- Verify implementation against the agreed specification.
- Keep affected specifications up to date.

Do not rewrite requirements merely to make the implementation appear compliant.
```

This works as a policy for Codex or Claude Code when supplied through their applicable project instructions or explicitly in the task context. It defines decision boundaries rather than prescribing class names, methods or file-level implementation details. The policy alone does not enforce compliance; review, permissions and executable checks may still be necessary.

## Comparing lightweight workflows and SDD tooling

Tools package useful parts of specification-based delivery, but adopting one does not automatically make a team's specifications authoritative or current. The following comparison reflects the official documentation inspected during the session on 3 December 2026, rather than a benchmark or hands-on tool trial. Exact installed versions and CLI commands were not established and are intentionally omitted.

### A custom lightweight workflow

Maintain a small set of specifications in the repository, define rules for updating them, and use existing agents, tests and PR review. Create plans and task lists only when the complexity justifies them.

The benefit is flexibility and low tooling overhead. The drawback is that the team must establish its own artifact conventions, review rules, change reconciliation process and maintenance discipline. This is often a reasonable starting point when a team already has mature engineering practices.

### GitHub Spec Kit

[GitHub Spec Kit](https://github.com/github/spec-kit) provides a structured process for turning requirements into implementation artifacts. Its documentation describes specification, planning, task decomposition, implementation and convergence, with additional mechanisms for clarification and consistency analysis.

A conceptual workflow is:

```text
Specify -> Plan -> Tasks -> Implement -> Converge
```

This is a description of stages, not an executable command sequence. The official guides on [evolving specifications](https://github.github.com/spec-kit/how-to/evolving-specs.html) and [persisting specifications](https://github.github.com/spec-kit/how-to/persisting-specs.html) describe how specifications can evolve and how teams can choose retention strategies. As a result, Spec Kit can support either a task-oriented spec-first process or a longer-lived spec-anchored process, depending on how the team manages accepted artifacts.

Do not assume that preserving every generated plan or task file is necessary. A team still needs to decide which artifacts represent current intent and which are historical delivery records.

### OpenSpec

[OpenSpec](https://github.com/Fission-AI/OpenSpec) explicitly separates current specifications from proposed changes. Its [concepts documentation](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) describes the use of change artifacts and delta specifications, while its [team workflow documentation](https://github.com/Fission-AI/OpenSpec/blob/main/docs/team-workflow.md) addresses collaboration and integration with repository workflows.

An illustrative structure is:

```text
openspec/
├── specs/
│   └── water-tracking/
│       └── spec.md
└── changes/
    └── custom-bottle-sizes/
        ├── proposal.md
        ├── design.md
        ├── tasks.md
        └── specs/
            └── water-tracking/
                └── spec.md
```

The baseline represents current agreed requirements. The change directory contains the proposal and its differences from the baseline. On completion, the accepted changes are reconciled into the maintained specification and the completed change is archived.

This makes OpenSpec particularly relevant to the problem of evolving existing software. Its structural distinction between baseline and proposed behavior is an explicit mechanism rather than a convention the team has to invent from scratch. However, the quality of the resulting specs and their alignment with code still depend on the workflow and review process.

### Kiro

[Kiro Specs](https://kiro.dev/docs/specs/) integrates specification-based work into the agent environment. Its main artifacts include `requirements.md`, `design.md` and `tasks.md`.

The documentation inspected during the session (page updated 15 November 2026) describes Feature Specs, Bugfix Specs and Quick Spec, as well as requirements-first and design-first approaches for feature work. These options matter because not every task warrants the same amount of ceremony.

Kiro can help organize a delivery process, but the existence of these artifacts does not by itself establish a living, consolidated specification of all current product behavior. A team still needs conventions for retaining and evolving them. Criticism of a tool's workflow in 2025 should not be assumed to describe its 2026 capabilities without checking its current documentation.

### Comparative summary

| Criterion | Lightweight | GitHub Spec Kit | OpenSpec | Kiro |
|---|---|---|---|---|
| Main emphasis | Team-defined policy | Structured delivery stages | Baseline and change evolution | Integrated agent workflow |
| Long-lived specification | Team convention | Chosen retention strategy | Explicit baseline mechanism | Depends on artifact management |
| Existing feature changes | Direct edits or custom proposals | Specification revision workflow | Delta specifications | Spec workflows |
| Artifact conventions | Custom | Structured | Structured | Structured |
| Workflow flexibility | High | Configurable | Configurable | Within the integrated environment |
| Additional tooling | Not required | Toolkit | Toolkit | Agent platform |

This is a qualitative comparison of documented mechanisms, not evidence that any tool produces fewer defects, consumes fewer tokens or delivers features faster than another. Choose based on the actual workflow problem: inconsistent delivery stages, poor change history, difficulty maintaining intent, or insufficient integration with agent work.

## Relationship to TDD and executable specifications

TDD provides a tight feedback loop for implementation: write a failing test, make it pass, and refactor. Spec-anchored delivery provides the longer-lived statement of intent from which relevant checks can be derived.

```text
Maintained specification
    -> Select a requirement or acceptance scenario
    -> Red -> Green -> Refactor
    -> Verify the result against the specification
    -> Check for uncovered requirements
```

For the water tracker, the unit-switching invariant supplies a reason to write a regression test that verifies the persisted quantity remains unchanged. Passing that test provides evidence about the tested scenario, not proof that every requirement is satisfied. Repeated conversions, rounding boundaries and behavior across interfaces may require additional checks.

An agent can implement both the code and tests incorrectly in mutually consistent ways. Independent review of the requirements-to-tests mapping is useful for high-risk changes, especially when the implementing agent also authored the tests.

Executable specifications, contract tests and BDD scenarios can themselves serve as durable anchors for properties they express clearly. OpenAPI may provide formal constraints for an HTTP interface. There is no need to duplicate all these rules in Markdown simply to satisfy an SDD process. Natural-language specs remain valuable for rationale, product boundaries and cross-cutting behavior that is not adequately captured by existing executable artifacts.

## Spec drift and maintenance

Spec drift is divergence between a maintained specification, agreed intent and the implementation. Suppose a team adds custom bottles, automatic imports and mobile synchronization across several PRs. Each PR passes CI, but nobody updates the functional spec. A future agent may use the obsolete spec to undo correct behavior.

An outdated document that appears authoritative can be worse than an explicitly missing specification. It supplies false confidence instead of merely exposing an information gap.

Useful safeguards include reviewing requirement changes with code changes, validating API contracts in CI, identifying affected requirements in pull requests, and using independent agent or human review for risky changes. A PR can explicitly state that the change does not affect documented behavior when it is purely a refactoring. Do not require superficial documentation changes for every code edit.

A small review prompt could be:

```text
Review this diff against the relevant maintained specifications.
Identify changed behavior, violated invariants, missing verification
and specifications that may need updating.
Distinguish confirmed defects from ambiguous requirements.
Do not modify the code or requirements during this review.
```

This separates assessment from implementation. It does not guarantee independent correctness, particularly if both agents rely on the same incomplete context. Human review remains important when requirements are ambiguous or the consequences of a mistake are significant.

## Choosing the right amount of process

Three useful decision variables are the risk of incorrect behavior, the expected lifetime of the functionality and the number of affected components or teams. These are engineering heuristics, not empirically calibrated thresholds.

| Example task | Reasonable starting point |
|---|---|
| Local CSS fix or typo | Prompt-driven with focused verification |
| Vue component internal refactoring | Plan-driven if coordination is needed |
| Disposable technical spike | Lightweight plan or exploratory prompt |
| Small feature with clear acceptance criteria | Spec-first |
| Shared component library | Spec-anchored for stable public behavior |
| Symfony API consumed by Nuxt, mobile and SDK | Spec-anchored with contract verification |
| Shared metrics and unit conversion model | Spec-anchored with explicit invariants |
| Authorization and data-access rules | Spec-anchored with strict security verification |

For a long-lived feature with nontrivial risks or multiple consumers, maintaining intent is likely to be useful. For a one-off, low-risk and easily reversible change, a full specification lifecycle may cost more than it saves. A short-lived but high-risk migration may still justify a structured spec-first process and rigorous verification without introducing a permanent functional specification just for that task.

A monorepo can support several approaches simultaneously. Shared interfaces may need stronger guarantees than private component implementation details. Methodology should respond to the scope and risk of the change, not force every task through the same pipeline.

## Costs, limits and common mistakes

The [2025 practitioner comparison by Böckeler](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) raises concerns about excessive review burden, document volume, inconsistent agent adherence and repeating some of the problems of model-driven development. These are relevant cautions, even where individual tools have evolved since that article.

A living spec consumes review and maintenance effort. If it repeats the implementation line by line, it adds another artifact that can drift without providing an independent view of intent. If it becomes too large, an agent may not load the relevant part or may spend unnecessary context on unrelated requirements. If every task generates multiple permanent documents, maintaining the documentation can become more expensive than the original problem.

Conversely, an overly vague specification gives the agent little meaningful constraint. A good spec should capture the important behavior, boundaries and invariants at a level appropriate to the task. Avoid dictating implementation details unless they are actual requirements or architectural constraints.

Spec-anchored workflows do not guarantee deterministic generation, correct interpretation, complete tests, automatic drift detection or lower total cost. Automated checks can establish particular properties, while semantic alignment often needs judgment. The session established tool mechanisms through documentation and discussed practitioner evidence; it did not establish controlled comparative measurements of defect rates, cost or productivity.

The human remains responsible for product intent, resolving ambiguity, accepting significant architectural trade-offs and authorizing changes to important constraints. Agents can help draft and critique specifications, identify affected modules, propose designs, implement changes and gather verification evidence. How much they can safely do without review depends on the risk and available feedback mechanisms.

## Takeaway

The core value of spec-anchored development is not merely improving the first code generation. It is preserving an explicit, independent statement of intent that remains usable after many changes, agent sessions, model upgrades and developer handovers.

A minimal viable workflow needs a maintained specification, rules for changing agreed intent, an implementation process and verification against that intent. Additional frameworks, task artifacts and approval gates are useful when they solve a real coordination or risk problem, not because they are required by the label SDD.

## Sources and further reading

- Birgitta Böckeler, [Understanding Spec-Driven Development: Kiro, spec-kit, and Tessl](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), 15 October 2025 — practitioner taxonomy and critical comparison. Historical product observations should be distinguished from current documentation.
- GitHub Spec Kit, [Evolving specifications](https://github.github.com/spec-kit/how-to/evolving-specs.html) and [Persisting specifications](https://github.github.com/spec-kit/how-to/persisting-specs.html) — official guidance inspected 3 December 2026.
- OpenSpec, [Concepts](https://github.com/Fission-AI/OpenSpec/blob/main/docs/concepts.md) and [Team workflow](https://github.com/Fission-AI/OpenSpec/blob/main/docs/team-workflow.md) — official repository documentation inspected 3 December 2026. Links target evolving documentation, not pinned commits.
- Kiro, [Specs](https://kiro.dev/docs/specs/) — official documentation inspected 3 December 2026; page update dated 15 November 2026 in the session research.

Source dates above reflect the research recorded in the learning session. Tool capabilities were compared from documentation, not independently exercised. No exact tool versions or unverified CLI commands are asserted.
