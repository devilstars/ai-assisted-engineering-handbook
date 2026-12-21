---
title: "Scaling to agent teams — Architectural tests"
tags:
  - ai-engineering
  - agent-teams
  - software-architecture
  - architectural-testing
  - quality-gates
last_verified: 2026-12-08
---

# Architectural tests

[Learning roadmap](../../ROADMAP.md)

Architectural tests are automated checks that verify whether a system continues to respect agreed architectural constraints as its implementation changes. They matter because software can remain functionally correct while its architecture deteriorates. With multiple coding agents producing changes in parallel, relying on a reviewer to notice every structural regression creates a bottleneck.

A functional test asks whether the system behaves correctly. An architectural test asks whether the implementation preserves the boundaries and properties we have chosen to protect. Neither replaces the other.

## A working component that breaks the architecture

Consider an illustrative TypeScript monorepo with three packages:

- `hm-frontend`: a Nuxt application.
- `hm-ui-components`: a reusable UI library.
- `hm-sdk`: a backend API client.

The team has decided that the UI library must remain independent of application-specific code. The application can depend on the library, not vice versa.

An agent tasked with adding a profile component might put this inside the UI library:

```vue
<script setup lang="ts">
import { useCurrentUser } from '@hm/frontend/composables'

const { user } = useCurrentUser()
</script>

<template>
  <div>{{ user.name }}</div>
</template>
```

Assuming the import resolves, the component could work in the browser, type-check and pass its functional tests. Yet the library now depends on an application that consumes it. This undermines reuse and isolated testing and can introduce a package-level cycle.

A boundary-preserving implementation receives data from the consumer instead:

```vue
<script setup lang="ts">
defineProps<{ name: string }>()
</script>

<template>
  <div>{{ name }}</div>
</template>
```

The application obtains the user data and renders:

```vue
<UserProfile :name="user.name" />
```

The second implementation is not universally superior. It is preferable here because it respects a deliberate architectural decision. The scenario is illustrative, not a finding about any actual employer repository.

## From architectural intent to executable invariants

An architectural invariant is a property that must remain true across ordinary implementation changes. For example, a reusable UI library must not import the application that consumes it.

There are several complementary ways to express the same decision:

| Artifact | Responsibility |
| --- | --- |
| ADR (Architecture Decision Record) | Explains the decision and its rationale. |
| AGENTS.md or project guidance | Tells agents how to work within the boundary. |
| Architectural test | Checks whether the implementation respects the boundary. |
| CI quality gate | Prevents ordinary integration when a mandatory check fails. |

An instruction in AGENTS.md is useful, but it is not enforcement. An agent may miss the instruction during context selection or compaction, misunderstand it, or choose a locally convenient implementation. A test provides feedback independently of the agent's interpretation.

The distinction is especially important when increasing the number of agents. Shared architecture rules are part of the engineering environment, not something every agent needs to rediscover from documentation.

## Architectural fitness functions

The underlying idea predates generative AI. Neal Ford, Rebecca Parsons and Pat Kua described evolutionary architecture in 2017 as an approach to guiding incremental architectural change. [Thoughtworks' fitness function-driven development article](https://www.thoughtworks.com/en-gb/insights/articles/fitness-function-driven-development) explains how continuous checks can evaluate alignment with architectural objectives, alongside tests of functional behaviour.

An architectural fitness function is a mechanism for objectively evaluating a desired architectural property. Architectural tests often refer more narrowly to checks of structural constraints, although usage varies. Fitness functions can include runtime checks and quantitative thresholds.

| Desired property | Possible fitness function |
| --- | --- |
| Module independence | Dependency graph boundary check |
| Absence of cycles | Cycle detection |
| Persistence independence | Check that domain code does not depend on infrastructure |
| API compatibility | OpenAPI compatibility comparison |
| Performance | Latency or throughput budget under a defined workload |
| Operability | Structured logging checks |
| Resilience | Runtime recovery or restart test |

A dependency checker cannot establish a runtime performance property, and an OpenAPI comparison cannot prove semantic compatibility. Choose the verification mechanism based on the property rather than the label.

[ArchUnit](https://www.archunit.org/userguide/html/000_Index.html), for example, uses Java bytecode analysis to check package dependencies, architectural layers and cycles. It demonstrates that structural constraints can be integrated into an existing test workflow without an AI reviewer.

## How dependency analysis works

A dependency analysis tool constructs a graph of relationships between source files, classes or packages. It assigns nodes to architecture layers or groups and evaluates the graph against configured rules.

A forbidden edge is a concrete counterexample. A useful report identifies the source, destination and violated rule, giving both a developer and an agent something specific to fix.

Different tools see different kinds of relationships. Direct imports, transitive dependencies, dynamic loading, dependency injection, generated code, aliases and package exports may require different analysis. A clean report means no violations were found within the analysis scope, not that the whole architecture has been proven correct.

## Symfony example: Deptrac

[Deptrac](https://github.com/deptrac/deptrac) is a PHP static analysis tool for defining layers and allowed dependencies. Consider a Symfony API organized into Domain, Application, Infrastructure and Presentation.

One possible dependency policy is:

| Source layer | Allowed other application layers |
| --- | --- |
| Domain | None |
| Application | Domain |
| Infrastructure | Domain, Application |
| Presentation | Application |

These are source-code dependencies, not the order in which runtime calls occur. An application port can be implemented by infrastructure without the application depending on the concrete implementation. The policy is one possible design, not a Symfony requirement.

An illustrative `deptrac.yaml`:

```yaml
deptrac:
  paths:
    - ./src
  layers:
    - name: Domain
      collectors:
        - type: classLike
          value: '^App\\Domain\\.*'
    - name: Application
      collectors:
        - type: classLike
          value: '^App\\Application\\.*'
    - name: Infrastructure
      collectors:
        - type: classLike
          value: '^App\\Infrastructure\\.*'
    - name: Presentation
      collectors:
        - type: classLike
          value: '^App\\Presentation\\.*'
  ruleset:
    Domain: []
    Application: [Domain]
    Infrastructure: [Domain, Application]
    Presentation: [Application]
```

If a domain service starts using an infrastructure mailer directly, the rule should detect the dependency:

```php
<?php
namespace App\Domain\Service;

use App\Infrastructure\Email\SmtpMailer;

final class NotificationService
{
    public function __construct(private SmtpMailer $mailer) {}
}
```

The analysis can be invoked after installing Deptrac and creating the configuration:

```bash
vendor/bin/deptrac analyse --config-file=deptrac.yaml
```

The [configuration reference](https://deptrac.github.io/deptrac/configuration/) documents YAML layers and rulesets; the current [getting started guide](https://deptrac.github.io/deptrac/) also documents PHP configuration as the default.

An important subtlety: Domain: [] does not automatically prohibit every third-party dependency. It prohibits dependencies to other defined layers under this configuration. To enforce framework independence, explicitly account for relevant external classes and uncovered dependencies. Deptrac provides `--fail-on-uncovered` and reports uncovered dependencies separately from violations. See [Deptrac Concepts](https://deptrac.github.io/deptrac/concepts/).

This example was not executed and is not a complete production policy. Validate collectors, coverage, installed version and actual namespace conventions before adoption.

## Nuxt and TypeScript example: dependency-cruiser

[dependency-cruiser](https://github.com/sverweij/dependency-cruiser) analyzes JavaScript and TypeScript dependencies. For the monorepo example, an illustrative `.dependency-cruiser.cjs` could contain:

```javascript
module.exports = {
  forbidden: [
    {
      name: 'ui-must-not-depend-on-frontend',
      severity: 'error',
      from: { path: '^packages/hm-ui-components/' },
      to: { path: '^packages/hm-frontend/' },
    },
    {
      name: 'no-circular-dependencies',
      severity: 'error',
      from: { path: '^packages/' },
      to: { circular: true },
    },
  ],
}
```

With dependency-cruiser installed locally:

```bash
npx depcruise --config .dependency-cruiser.cjs packages
```

The first rule prohibits direct UI-to-frontend edges matching the configured paths. The second detects cycles in the analyzed module graph. Neither guarantees that every indirect dependency or package-level cycle is covered. A package-level cycle may even exist without a particular file importing itself transitively.

The [rules reference](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md) and [CLI documentation](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md) describe this rule format.

For a real Nuxt workspace, validate Vue single-file component coverage, TypeScript and Nuxt aliases, workspace package resolution, auto-imports and generated dependencies. Test intentional violations and permitted imports before trusting the check. These snippets are illustrative and were not executed.

## Choosing the simplest tool

| Mechanism | Good fit |
| --- | --- |
| Deptrac | PHP namespaces, layers and module dependencies |
| dependency-cruiser | JS/TS dependency graphs and cycle checks |
| ESLint import restrictions | A small set of straightforward forbidden imports |
| ArchUnit | Java architectural tests |
| Custom PHPUnit or Vitest checks | Project-specific invariants that existing tools cannot express |
| Contract comparison and integration tests | Public API compatibility and cross-boundary behaviour |
| Runtime tests and monitoring | Operational properties not visible in source code |

Prefer existing tools when they express the rule reliably. Adding an architecture framework for two simple restrictions may cost more than it saves.

## Scaling independent coding agents

Imagine one agent implementing a backend endpoint, another updating the SDK, and a third implementing the Nuxt feature. Each has local context and its own task. The architectural constraints apply across all three.

Without executable checks, the lead needs to repeatedly inspect whether the frontend bypasses the SDK, shared components acquire application dependencies, backend modules consume private internals, or API changes break existing consumers.

With architectural checks, a detected violation can be returned to its author immediately. The agent can adjust its implementation before submitting the PR. This shortens the feedback loop and reduces repetitive review work in principle; the session did not measure the size of that benefit experimentally.

Run fast checks locally and in CI. Where concurrent changes can interact, verify the combined integration state as well: two branches may pass independently while their combined dependency graph violates a rule.

This is a practical connection to verification debt and blast-radius control. Stable executable rules preserve accumulated engineering decisions and allow bounded delegation. They do not replace task decomposition, integration tests, ownership boundaries or human accountability.

## Architectural checks versus AI code review

An AI reviewer may help identify design smells, missing tests, inappropriate abstractions, or whether implementation aligns with architectural intent. These are often contextual judgments.

Deterministic checks are a better primary mechanism for objectively expressible rules. Given the same inputs, configuration and analyzer environment, a forbidden dependency should not depend on the reviewer's model or reasoning effort.

For example, imagine a PR with passing functional tests, a low risk score from Claude Review, and a failed mandatory architecture check. The recommended merge decision is blocked. A probabilistic risk score must not silently override a hard invariant.

The two approaches can reinforce each other:

1. AI or human review identifies recurring structural problems.
2. Engineers decide whether a stable invariant can express the pattern.
3. A deterministic check is introduced and validated.
4. Future reviewers focus on problems that still require judgment.

This is how engineering experience becomes executable policy. It does not establish a quantitative level of trust in AI-generated code or AI review by itself.

## Protecting the tests themselves

An agent faced with a failing check can fix the implementation, but it might instead weaken the rule, add an exception, exclude a file or disable the CI step. All these paths can produce a green build, but only the intended implementation fix preserves the existing policy.

A useful project instruction is:

```markdown
## Architectural constraints

- Run architectural checks before completing a task.
- Fix violations in the implementation.
- Do not weaken architecture rules, add exclusions,
  or disable checks merely to make CI pass.
- If a task requires an architectural change,
  explain the conflict and request approval.
```

The instruction is not sufficient on its own. Give architectural policy changes explicit ownership, and protect the check configuration, exception lists, test implementation and CI workflow.

An illustrative GitHub CODEOWNERS configuration:

```text
/deptrac.yaml                @org/architecture-owners
/.dependency-cruiser.cjs     @org/architecture-owners
/tests/Architecture/        @org/architecture-owners
/.github/workflows/         @org/architecture-owners
/.github/CODEOWNERS          @org/architecture-owners
```

Replace the example team with the real authorized team and include every relevant policy file. CODEOWNERS alone is not a mandatory approval gate. Configure required code-owner reviews and required status checks using the applicable branch protection or ruleset, verify permissions and bypass settings, and consider stale-review handling. See [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) and [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).

The human owns the architectural decision; agents can implement changes within it. Changing the architecture is legitimate, but it should happen through a deliberate, reviewed decision rather than as an accidental way to satisfy CI.

## Adoption, trade-offs and failure modes

Start with a few high-value constraints whose violation has a real consequence. Ask which boundaries enable reuse, independent ownership, safe integration or maintainability. Do not mistake the current folder structure for intentional architecture.

| Candidate invariant | Typical priority |
| --- | --- |
| Reusable UI library cannot depend on its application | High when independence is required |
| Domain cannot depend on infrastructure | High if the team chose this layering |
| Cross-module access uses a public contract | High when module isolation matters |
| All services have the same naming suffix | Usually low |
| All modules have identical directory layouts | Context-dependent |

In a legacy codebase, a reasonable incremental approach is to inventory existing violations, agree on a baseline of specific known exceptions, block new violations once the detection is reliable, and reduce the exceptions over time. Deptrac supports explicit [skip_violations](https://deptrac.github.io/deptrac/configuration/). Treat exceptions as owned debt rather than automatically extending them to make every PR pass. This adoption strategy is a recommendation; the session did not explore a full legacy migration or run an experiment.

Common failure modes include:

- Implementing too many rules before architectural decisions are stable.
- Protecting accidental implementation details rather than meaningful boundaries.
- Uncovered files or dependencies making a passing report misleading.
- Confusing direct edge checks with transitive independence.
- Failing to validate that deliberate violations actually trigger a failure.
- Allowing agents to modify checks and exceptions without oversight.
- Treating a passing architecture suite as evidence of correctness, security or good design in general.
- Making unreliable or expensive checks mandatory on every small change.

Architecture tests create maintenance costs and can constrain legitimate evolution. Prefer advisory signals while a rule is ambiguous or noisy. Use blocking checks for clear, agreed and reliably detectable invariants. For exploratory prototypes or small projects with little structural risk, ordinary review and simple lint rules may suffice.

## Optional agent-assisted architecture assessment

Before introducing any tool, ask an agent to inspect the existing architecture and propose a small set of checks. For example:

> Analyze the repository's existing architectural boundaries and dependency structure.
>
> Identify the most important architectural invariants that should remain true as the codebase evolves, particularly when multiple coding agents work in parallel.
>
> For each proposed invariant, explain:
>
> - What architectural decision it protects.
> - What could happen if it is violated.
> - Whether it can be verified deterministically.
> - Which existing or additional tool could verify it.
> - Whether the current codebase already violates it.
> - Whether it should be a blocking check or an advisory warning.
>
> Prioritize a small number of high-value rules. Distinguish documented architectural decisions from patterns inferred from existing code. Do not treat accidental implementation details as architectural requirements.
>
> Do not modify the repository or implement any checks yet. Present findings and recommendations for review.

Evaluate its proposal by looking for actual dependency evidence, meaningful consequences, feasible checks, and explicit discussion of what the analyzer cannot see. Once a rule is approved, a useful small verification is to demonstrate both a passing allowed dependency and a failing forbidden one, restore the intentional violation, and ensure the real project remains green.

## Takeaway

Architectural testing turns chosen architectural constraints into repeatable feedback. It allows coding agents to discover and repair a class of structural errors without relying on a human or another AI model to rediscover every rule.

The goal is not to lock architecture permanently or to eliminate review. It is to distinguish ordinary implementation freedom from changes to the rules governing the system, and to preserve important properties while development scales.

## Sources and further reading

Sources inspected on 2026-12-08 unless otherwise noted:

- Neal Ford, Rebecca Parsons and Pat Kua, *Building Evolutionary Architectures* (2017), [sample chapter](https://www.thoughtworks.com/content/dam/thoughtworks/documents/books/bk_building_evolutionary_architectures_en.pdf).
- Thoughtworks, [Fitness function-driven development](https://www.thoughtworks.com/en-gb/insights/articles/fitness-function-driven-development).
- ArchUnit, [User Guide, version 1.5.1](https://www.archunit.org/userguide/html/000_Index.html).
- Deptrac, [official repository](https://github.com/deptrac/deptrac), [Getting Started](https://deptrac.github.io/deptrac/), [Configuration](https://deptrac.github.io/deptrac/configuration/) and [Concepts](https://deptrac.github.io/deptrac/concepts/).
- dependency-cruiser, [official repository](https://github.com/sverweij/dependency-cruiser), [Rules Tutorial](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-tutorial.md), [Rules Reference](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md) and [CLI](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md).
- GitHub Docs, [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets) and [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).

The tool documentation supports the mechanisms and configuration formats described above. The practical examples are not executed experiments, and the anticipated benefits for AI agent teams are engineering recommendations rather than measured findings from a controlled study.
