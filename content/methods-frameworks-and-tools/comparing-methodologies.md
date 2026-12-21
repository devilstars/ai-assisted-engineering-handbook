---
title: "Specification-based delivery — Comparing methodologies"
tags:
  - ai-engineering
  - specification-based-delivery
  - spec-driven-development
  - engineering-workflows
last_verified: 2026-12-07
---

# Comparing methodologies

[Learning roadmap](../../ROADMAP.md)

Specification-based delivery is a way of organizing software development around explicit, agreed expectations and verification of the resulting implementation. Comparing methodologies means comparing the mechanisms they provide for turning human intent into accepted software, rather than simply comparing their ability to generate specifications.

This matters particularly with AI coding agents because they can implement large changes faster than an engineer can inspect all the decisions embedded in them. An effective workflow makes important decisions visible before implementation, preserves intent across sessions, and produces evidence that the delivered change satisfies it. The goal is not maximum process or maximum autonomy. It is reliable delivery at a reasonable total cost.

## A concrete mental model

Imagine adding search and filtering to an existing content library spanning a Symfony API, a TypeScript SDK, and a Nuxt frontend.

A conventional agent request might be:

> Add search and filtering to the content library. Update the backend, SDK and frontend. Follow existing conventions and add tests.

The agent can investigate the repository and implement the feature, but must infer several important requirements: which fields are searchable, how filters combine, whether filtering happens before pagination, whether permissions affect results, how the frontend stores filter state, and whether existing API consumers must remain compatible.

Some of those decisions may be obvious from the repository. Others are product decisions that the agent should not silently make. Reviewing the resulting diff means reviewing both implementation quality and potentially undocumented business decisions.

A specification-based approach first agrees on the intended behavior:

```markdown
## Content Library Filtering — Requirements

- Search matches content titles, case-insensitively.
- Selected filters combine using AND.
- Filtering happens before pagination.
- Users can retrieve only authorized content.
- Existing API consumers remain compatible.

## Non-goals

- Full-text search in content bodies.
- Search ranking.
- New search infrastructure.
```

This example is illustrative, not a specification from an actual employer's repository. Details such as URL persistence and exact matching semantics might still require clarification.

Now an agent can investigate technical alternatives, propose a design, implement the change and demonstrate compliance with the agreed behavior. The engineer can review the product decisions separately from the code.

The difference is not just that the second prompt is more detailed. Important decisions are captured in a reviewable artifact, and verification is anchored to independent expectations rather than the implementation alone.

## Methodology, workflow and tooling

These concepts overlap but should not be confused.

| Concept | What it determines | Example |
| --- | --- | --- |
| Methodology | Principles governing how work is organized | Maintain specifications as a long-term anchor |
| Workflow | Stages, artifacts, handoffs and checks | Requirements → design → tasks → implementation |
| Tooling | Mechanisms that help execute the workflow | Skills, hooks, Git, CLI, IDE integrations, CI |

A team can use a spec-anchored methodology, Claude Code for implementation, Codex for independent review, Superpowers-inspired TDD practices, and GitHub Actions as a verification gate. These choices are not mutually exclusive.

This is why the six approaches below are not perfectly interchangeable products. One is a general principle; others are toolkits, frameworks or integrated development experiences.

## The six approaches at a glance

The following comparison describes the main emphasis of each approach, not an exclusive list of its capabilities. Tool behavior was checked against public documentation on 7 December 2026.

| Approach | Main mechanism | Especially useful for | Main trade-off |
| --- | --- | --- | --- |
| Spec-anchored | Persistent behavioral specification | Long-term preservation of intent | Keeping specifications current |
| GitHub Spec Kit | Structured stages and project constitution | Repeatable feature delivery | Reviewing and managing intermediate artifacts |
| OpenSpec | Change artifacts and baseline specifications | Evolution of existing behavior | Maintaining consistency between specs and implementation |
| Kiro | Integrated requirements, design and task execution | Guided delivery in a connected environment | Portability of tooling-specific automation |
| specs.md | Selectable flows with varying rigor | Different task classes and monorepos | Selecting and configuring the appropriate flow |
| Superpowers | Engineering skills and review gates | Disciplined implementation and verification | Additional planning, checks and review time |

These are qualitative engineering assessments, not measured benchmark results.

### Spec-anchored development

The defining principle is that a specification remains useful after the original implementation. When the feature evolves, the intended behavior and verification should evolve with it.

For the library example, keep a maintained specification of filtering behavior. If the product later changes from AND to OR, update the agreed behavior and corresponding tests as part of that change.

There is no inherent requirement for a particular CLI or directory layout. A small team could maintain a behavioral document in Git and enforce the relationship through its ordinary task and PR workflow.

Birgitta Böckeler's [Understanding Spec-Driven-Development](https://birgitta.info/posts/spec-driven.html) distinguishes spec-first, spec-anchored and spec-as-source approaches; this classification is an analytical framework rather than a universally standardized definition.

### GitHub Spec Kit

[Spec Kit](https://github.com/github/spec-kit) organizes specification delivery into repeatable stages. Its current official README describes a project-wide constitution followed by specification, planning, task decomposition, implementation and convergence for each feature. Clarification and consistency analysis are also available in the broader workflow.

For the filtering feature, the constitution provides project invariants, the feature specification captures business expectations, the plan describes architectural changes, and the task list separates implementation into manageable increments. Convergence helps identify and address remaining discrepancies.

The strength is consistent process structure, particularly when multiple developers or agents work on similarly scoped features. The cost is the number of artifacts that need to be generated, read and kept coherent.

The current README also documents a separate bug-fixing extension rather than requiring the complete feature workflow for every bug. Do not assume old tutorials accurately reflect the latest stages or command syntax.

### OpenSpec

[OpenSpec](https://github.com/Fission-AI/OpenSpec) makes the difference between baseline specifications and proposed changes explicit.

A baseline describes established behavior; a change describes what should be added, modified or removed. After implementation and verification, the change can be archived and the baseline updated as appropriate.

For an existing library, this is valuable because adding a search capability is not the same as redefining the entire library. A later AND-to-OR change can describe the behavior delta while preserving unaffected expectations.

Illustrative structure:

```text
openspec/
  specs/
    content-library/
      spec.md
  changes/
    add-library-search/
      proposal.md
      design.md
      tasks.md
      specs/
        content-library/
          spec.md
```

The structure illustrates the change-oriented model, not a required layout for every configuration. OpenSpec documents a default workflow and expanded options. Its value depends on whether the team actually maintains the baseline and does not archive changes before their behavior is verified.

### Kiro

[Kiro's Specs documentation](https://kiro.dev/docs/specs/) describes an integrated approach centered on requirements (or bug analysis), design and tasks.

The key files for an ordinary feature are requirements.md, design.md and tasks.md. The documentation also describes bugfix specifications, quick specifications, task execution and platform-dependent verification capabilities.

For the filtering feature, requirements establish expected behavior, design describes the API and data flow, and tasks track implementation across backend, SDK and frontend.

Kiro's particular emphasis is the integration between those artifacts and execution. This can reduce manual coordination. However, distinguish the portability of Markdown documents from the portability of the particular execution interface, hooks or automated validation. The former can survive a tool switch even when the latter needs replacement.

### specs.md

[specs.md](https://specs.md/) offers multiple pluggable flows rather than one uniform process:

| Flow | Primary purpose |
| --- | --- |
| Ideation | Explore and refine ideas before deciding to implement |
| Simple | Generate requirements, design and task documents |
| FIRE | Adapt execution rigor and checkpoints to the work |
| AI-DLC | More comprehensive lifecycle and traceability |

FIRE is particularly relevant to brownfield development and monorepos. Its documentation describes hierarchical standards and complexity-dependent checkpoints. These are documented mechanisms and intended benefits, not independent evidence that the framework always recognizes architectural boundaries correctly.

An important design question is who decides the appropriate rigor. An agent's assessment can inform that decision, but authorization, destructive migration and similarly sensitive work should have mandatory project-defined controls even if the agent considers the task easy.

### Superpowers

[Superpowers](https://github.com/obra/superpowers) emphasizes engineering discipline through reusable agent skills: brainstorming, design agreement, implementation planning, worktree isolation when applicable, TDD, systematic debugging, code review and final verification.

It provides execution options such as fresh subagents with reviews or implementation in the current session. Its design approval and task planning rules aim to prevent agents from prematurely implementing ambiguous requests.

For the filtering feature, the brainstorming stage helps clarify behavior and alternatives; a design is agreed, followed by a plan and test-driven execution. Reviews check whether the implementation matches the agreed requirements and meets code-quality expectations.

The [current writing-plans skill](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md) calls for detailed implementation guidance. This may be useful for fresh agents with little context, but unnecessary precision can also constrain a capable engineer or agent. Specify names, paths and signatures when they are important decisions or interfaces, not automatically for every task.

The [brainstorming skill](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) defines a human design approval gate with exceptions. Its effectiveness still depends on actual agent behavior and the surrounding execution controls.

## Eight dimensions for comparing methodologies

### 1. Specification lifecycle

Ask what happens to the specification after the code is merged.

| Level | Lifecycle |
| --- | --- |
| Spec-first | A specification guides the current change; it may not be maintained afterward. |
| Spec-anchored | The specification remains a maintained reference for subsequent evolution. |
| Spec-as-source | Humans primarily modify the specification; implementation is generated from it rather than manually edited. |

This distinction, from [Böckeler's analysis](https://birgitta.info/posts/spec-driven.html), concerns the role of artifacts over time, not the number of files or how strictly a tool enforces planning.

For a long-lived API contract, maintained specifications are particularly valuable. For an isolated internal improvement, a short-lived feature specification may be sufficient. Spec-as-source is a stronger commitment, not something established merely by using AI to generate code.

Long-lived specifications have maintenance costs and can drift. Spec-as-source also raises questions about nondeterministic generation, verification, and whether the abstraction is actually easier to maintain than code. Do not assume a newer or more ambitious level is universally preferable.

### 2. Granularity of specifications

Ask what a specification describes: a product, subsystem, capability, feature, change request or bug.

A feature crossing Symfony, SDK and Nuxt boundaries can still represent one behavioral capability. Three disconnected specifications organized purely by technical layer risk losing the shared contract. A single enormous specification for the entire application creates the opposite problem: excessive context and difficulty identifying affected behavior.

Choose boundaries according to coherent behavior and ownership. Implementation tasks may be split by dependency or layer while sharing a common feature specification.

### 3. Process rigidity

Ask which stages are mandatory, optional or adaptable.

A staged process can prevent the omission of important clarification or verification steps, but causes unnecessary overhead when applied to trivial changes. Flexible processes are faster for straightforward work but depend more heavily on engineer judgment and agent reliability.

Adaptive workflows try to balance these trade-offs. The most important controls should be risk-based, not determined only by the agent's subjective impression of task complexity.

A straightforward migration can have greater consequences than a complex UI animation. Complexity and risk are separate dimensions.

### 4. Human decision points

Ask which decisions remain with the engineer or product owner and which can be delegated.

| Decision | Sensible default |
| --- | --- |
| Business semantics of filtering | Human |
| Breaking a public API contract | Human |
| Changing authorization semantics | Human |
| Choosing an ordinary internal helper | Agent |
| Reusing an established Vue composable | Agent |
| Implementing and executing agreed tests | Agent |
| Accepting a significant compatibility risk | Human |

Human approval is valuable when a decision materially affects the product, risk or architecture. Requiring approval for every internal class name wastes attention and defeats the purpose of delegation.

A good workflow preserves human control over meaningful decisions and grants autonomy over routine, reversible implementation details.

### 5. Verification strategy

Ask how the workflow establishes that its output is correct.

Possible mechanisms include:

- Agent self-review.
- Independent comparison of the implementation with the specification.
- Independent code-quality review.
- Unit, integration, regression and contract tests.
- Static analysis and deterministic CI gates.
- Human acceptance of product outcomes.

These mechanisms provide different kinds of evidence. A Markdown report claiming that authorization was checked is not equivalent to a passing test that attempts unauthorized access. A passing test is useful evidence only for the behavior it actually exercises.

Spec compliance and code quality are also distinct: perfectly maintainable code may implement the wrong business rule, while behaviorally correct code may introduce unnecessary coupling or poor maintainability.

For the filtering example, useful verification includes a case-insensitive search test, combined-filter behavior, filtering before pagination, unauthorized-content exclusion, and compatibility when no new parameters are supplied. SDK and UI tests should confirm that the agreed contract is consumed correctly.

Do not let the implementing agent redefine the requirements or weaken failing tests to make its implementation appear successful.

### 6. Brownfield support

Ask how the approach handles existing software rather than a blank repository.

Relevant considerations include legacy behavior, architectural conventions, existing tests, public contracts, implicit assumptions, cross-module dependencies, and incomplete or outdated specifications.

OpenSpec's change-based organization and specs.md's FIRE flow explicitly address parts of this problem. Spec Kit also supports adoption in existing projects. Those documented capabilities are not comparative performance guarantees.

When existing specifications are missing, derive provisional behavioral expectations from code, tests and observed behavior, and ask humans to resolve significant ambiguity. Existing behavior is evidence of what the system does, not necessarily what it should do.

A successful greenfield demonstration does not establish that the same process works well on a mature Symfony API with numerous consumers.

### 7. Portability and integration

Ask what remains if Claude Code is replaced with Codex or another agent.

Separate portable artifacts from portable execution:

- Markdown specs, contracts and architectural decisions can usually be read by different agents.
- Skills, command syntax, hooks, approval mechanisms and task orchestration may require harness-specific adaptation.
- Test suites and CI gates can remain independent of the agent performing implementation.

A tool calling itself agent-agnostic may still behave differently across supported agents. Inspect the actual integration rather than assuming equivalent semantics.

Prefer keeping core engineering knowledge independent of a specific tool when long-term migration matters.

### 8. Delivery economics

Ask how much it costs to obtain an accepted change, not just how much code an agent generates.

A conceptual cost model is:

```text
Total delivery cost =
    preparation and generation
  + human review
  + verification and rework
  + ongoing artifact maintenance
```

Include setup, agent usage, engineering time, context loading, repeat runs, and the later cost of maintaining specifications. Compare against comparable changes that satisfy the same acceptance criteria.

A slower generation workflow may reduce overall delivery time if it avoids expensive rework. Conversely, an elaborate planning process may cost more than a small change is worth.

No controlled independent benchmark covering all six approaches was established during this learning session. Treat claims that one framework is categorically faster, cheaper or more correct as unverified unless backed by appropriate evidence.

## Selecting a workflow by task class

A single project does not need a single fixed workflow for every kind of work.

| Example task | Reasonable starting point |
| --- | --- |
| Adjust a component's spacing | Direct instruction and focused verification |
| Fix a reproducible bug | Regression test and systematic debugging |
| Add an isolated shared UI component | Short behavior specification, Storybook and tests |
| Add a feature across API, SDK and frontend | Staged specification workflow |
| Change an existing business rule | OpenSpec-inspired change workflow |
| Evolve a shared data contract | Maintained specification and contract tests |
| Modify authorization | Explicit requirements, design approval and independent verification |
| Investigate unfamiliar technology | Time-boxed exploratory spike |

Use uncertainty, complexity, blast radius and the need for long-term specification maintenance to select the controls.

| Task profile | Suggested rigor |
| --- | --- |
| Clear, low-risk, local change | Short acceptance criteria, targeted implementation and a focused check |
| Moderate uncertainty or multiple components | Focused spec, meaningful technical plan, tests and review |
| High impact or substantial uncertainty | Agreed requirements and design, bounded tasks, stronger verification, independent review, and recovery planning where relevant |

Choose the specification lifecycle separately. Existing behavior may benefit from a change-oriented spec; a durable system contract may justify maintaining its specification indefinitely; a new feature may use a conventional staged workflow.

This is a decision heuristic, not a validated risk-scoring model.

## When a full methodology is excessive

Suppose a button needs to show an existing loading indicator while a request is pending. If behavior and component conventions are clear, a direct task, a focused test and a small review are enough. Creating a constitution, requirements document, research report and comprehensive implementation plan would add ceremony without addressing additional uncertainty.

However, unifying loading behavior across an entire shared component library, possibly changing public props and interaction semantics, is a different task. It has broader compatibility consequences and may justify an explicit behavioral contract and staged rollout.

The scale of consequences, not the superficial task name, determines the appropriate process.

Other common failure modes:

- Treating generated documentation as evidence of correctness.
- Allowing agents to decide ambiguous business semantics during coding.
- Keeping historical specs that are mistaken for current behavior.
- Duplicating the same contract across layers and allowing those copies to diverge.
- Making multiple redundant approvals mandatory without clarifying what each catches.
- Requiring exhaustive implementation detail when only outcomes and constraints matter.
- Installing a framework before defining the actual engineering problems it should solve.
- Assuming a prompt-based gate is as reliable as a deterministic enforcement mechanism.

## Combining useful mechanisms in a custom workflow

A reasonable starting point for a Symfony/Nuxt team already using Claude Code and Codex is to define delivery policies first, then decide which mechanisms to adopt from existing tools.

For example:

- Maintain behavioral specs for important shared contracts.
- Use a change-oriented specification for modifications to established behavior.
- Require staged requirements and design for significant features.
- Adopt test-driven development and systematic debugging where appropriate.
- Ask an independent reviewer to check spec compliance and quality for high-risk changes.
- Use ordinary CI checks as deterministic gates.
- Avoid overlapping frameworks that create competing task lists or contradictory instructions.

An illustrative AGENTS.md policy:

```markdown
## Delivery workflow

Select the workflow based on uncertainty,
complexity, and the impact of the change.

### Small changes
Use direct implementation with focused verification.

### Feature changes
Agree on requirements and acceptance criteria
before implementation.

Create a technical design when meaningful
architectural decisions are required.

### High-risk changes
Require explicit approval of consequential
design decisions.

Include independent review and appropriate
automated verification.

### Existing specifications
Update affected specifications when intended
behavior changes.

Do not introduce unnecessary artifacts.
```

This is a policy example, not an assertion that Markdown alone reliably enforces every requirement. Where failure to follow a rule is consequential, implement a complementary test, CI control or approval boundary.

A natural instruction to an implementing agent could be:

> Inspect the existing API, SDK and frontend conventions. Identify unresolved behavioral decisions and ask only questions that materially affect the feature. Propose the smallest compatible design. Do not change public contracts or authorization semantics without approval. Once requirements are agreed, split the work into independently verifiable outcomes and provide test evidence against each requirement.

An independent review request could be:

> Compare the diff and executed test results against the agreed filtering specification. Identify missing behavior, unauthorized scope changes, compatibility risks and weaknesses in verification. Distinguish actual defects from optional improvements. Do not assume that completed task checkboxes prove compliance.

These instructions preserve meaningful agent autonomy. They do not require the human to prescribe every class name, variable or file path.

## Evaluating the process rather than its claims

A useful optional experiment is to compare two workflows on a handful of representative, bounded changes. Keep the model, starting repository, acceptance criteria, test environment and available tools comparable. Record preparation time, review time, rework, test failures and unresolved defects. Include the cost of maintaining generated artifacts.

One example of why this matters comes from the [Superpowers release notes](https://github.com/obra/superpowers/releases). In v7.0.1 (21 October 2026), the maintainers reported a test scenario in which skipping a design document decreased from 24 of 24 runs to 3 of 24 after changes to the workflow. This is a maintainer-reported experiment, not independent evidence of general effectiveness. It illustrates that stating a mandatory instruction is different from demonstrating that agents consistently follow it.

No experiment was executed as part of this study. The content library scenario, suggested process policy and evaluation design are illustrative.

## Key takeaways

The most useful question is not which specification-driven framework is best in general, but which engineering controls are necessary to delegate a particular class of work reliably.

Compare mechanisms, lifecycle, granularity, process rigidity, human decisions, verification, brownfield support, portability and total delivery cost. Select the lightest approach that adequately addresses uncertainty and risk. Keep important specifications current, preserve independent checks, and combine practices from different approaches when they complement rather than duplicate each other.

The specification should reduce ambiguity and make evidence-based review easier. If the process merely produces additional documents that nobody reads or maintains, it is not achieving that goal.

## Sources and further reading

Public sources inspected on 7 December 2026. Tool documentation changes over time; consult current documentation before adopting commands or integrations.

- [Birgitta Böckeler — Understanding Spec-Driven-Development](https://birgitta.info/posts/spec-driven.html): specification lifecycle classification, definitional ambiguity, and limitations of code-from-spec approaches.
- [GitHub Spec Kit — official repository](https://github.com/github/spec-kit): current staged workflow, convergence, project constitution and alternative task workflows.
- [OpenSpec — official repository](https://github.com/Fission-AI/OpenSpec): change-based specifications, archiving and baseline updates.
- [Kiro — Specs documentation](https://kiro.dev/docs/specs/): requirement, design and task artifacts and integrated execution.
- [specs.md — framework introduction](https://specs.md/): pluggable flows, FIRE's adaptive checkpoints and monorepo support.
- [Superpowers — official repository](https://github.com/obra/superpowers): workflow and engineering-skills overview.
- [Superpowers — brainstorming skill](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md): design clarification and approval.
- [Superpowers — writing-plans skill](https://github.com/obra/superpowers/blob/main/skills/writing-plans/SKILL.md): task decomposition and implementation guidance.
- [Superpowers — release notes](https://github.com/obra/superpowers/releases): v7.0.1, 21 October 2026, and maintainer-reported workflow adherence experiment.
