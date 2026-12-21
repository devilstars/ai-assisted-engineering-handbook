---
title: "Tessl"
tags:
  - ai-engineering
  - agent-teams
  - context-engineering
  - tessl
  - agent-skills
  - evaluation
last_verified: "2026-12-09"
---

# Tessl

[Learning roadmap](../../ROADMAP.md)

Tessl is a platform for managing, distributing and evaluating the engineering context used by AI coding agents, and for automating development workflows built on that context. It matters because adding more agents does not automatically scale engineering knowledge: every agent must work with appropriate conventions, procedures and constraints, and those instructions need to evolve alongside the software.

A useful mental model is **a package manager and evaluation system for agent context**. Composer and npm manage software dependencies; Tessl offers a similar approach to dependencies that influence agent behavior. Unlike executable library code, however, natural-language instructions do not guarantee deterministic behavior.

## Historical and current meanings of Tessl

Tessl has evolved substantially. In 2025, its experimental Tessl Framework pursued specification-driven development (SDD), potentially making specifications the primary maintained artifact and generating implementation code from them. Birgitta Böckeler's [independent analysis of Kiro, Spec Kit and Tessl](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), published October 15, 2025, described three levels of SDD:

- **Spec-first:** write a specification before implementing a change.
- **Spec-anchored:** retain and maintain the specification throughout the feature's lifetime.
- **Spec-as-source:** edit specifications as the primary source and generate implementation from them.

The historical Tessl Framework explored the latter two levels. In the private beta examined in that article, specs could map to individual source files marked as generated. The author observed that repeated generation from the same spec still produced different results.

As of December 9, 2026, the [current Tessl documentation](https://docs.tessl.io/) instead emphasizes skills, plugins, rules, context evaluation and repeatable automated workflows called software factories. This does not establish that the earlier experimental framework has been discontinued; its historical capabilities should not simply be assumed to remain available today.

This note describes independently accessible product documentation and engineering concepts.

## Context as software

Consider an illustrative engineering organization with four repositories:

- A Symfony API.
- A Nuxt frontend.
- A TypeScript SDK.
- A shared UI component library.

Its developers use Claude Code, Codex and Cursor. They have common rules about API compatibility, authorization, using the Design System, reusing SDK types, testing and code review.

Without centralized context management, each repository might contain copied versions of AGENTS.md, CLAUDE.md and skills. When the API error contract changes, somebody needs to identify the relevant instructions, update their copies, resolve contradictions and check whether the new instructions actually improve agent behavior.

This gradual divergence is **context drift**. It is not exclusively a Tessl problem: even a well-organized Git repository can contain stale or contradictory instructions. The problem grows when multiple repositories, tools and teams consume related knowledge.

With Tessl, the team can publish reusable context as versioned packages and let repositories consume the versions appropriate to them.

```mermaid
flowchart TD
    A[Engineering team] --> B[Versioned context registry]
    B --> C[Symfony API]
    B --> D[Nuxt frontend]
    B --> E[TypeScript SDK]
    C --> F[Local coding agents]
    D --> G[Local coding agents]
    E --> H[Local coding agents]
```

The registry does not replace repository-specific requirements. A Symfony API will still have local architectural decisions, and a frontend will still have its own conventions. Shared context should express what genuinely belongs to multiple consumers.

The transferable principle is to treat agent instructions as maintained engineering artifacts, with ownership, versions, evaluation and controlled rollout. This is the [Context as Software model](https://docs.tessl.io/introduction-to-tessl/core-concepts).

## Building blocks

| Concept | Purpose |
| --- | --- |
| Rule | A standing instruction applicable across relevant work. |
| Skill | Reusable procedural knowledge for a particular kind of task. |
| Plugin | Versioned bundle of context and potentially other agent capabilities. |
| Registry | Discovery and distribution of published context. |
| Workspace | Private publishing boundary for a team. |
| Organization | Broader account, repository connection and reporting boundary. |
| Eval | Measurement of how context affects agent performance on scenarios. |

### Rules

A rule describes something that should remain true across tasks.

```markdown
All API responses must follow the existing error contract.

Do not expose internal exception messages to clients.

Do not introduce breaking API changes without explicit approval.
```

Rules are guidance, not enforcement. An agent may overlook them. Critical invariants should also be covered by executable tests, static checks, access controls or CI gates wherever possible.

### Skills

A skill packages knowledge of how to perform a recurring task. Unlike a standing rule, it is intended to be loaded when relevant. This helps avoid putting every engineering procedure into every agent session.

An illustrative Symfony endpoint skill:

```markdown
---
name: create-api-endpoint
description: Use when adding or modifying Symfony API endpoints.
---

1. Inspect existing endpoints and API conventions.
2. Check authorization and validation requirements.
3. Update the OpenAPI contract when necessary.
4. Implement the smallest compatible change.
5. Add integration tests for expected and failure cases.
6. Verify backward compatibility.
```

The example is intentionally concise: it describes the procedure without unnecessarily specifying class names or implementation details.

The open [Agent Skills specification](https://agentskills.io/specification) defines a skill as a directory containing a SKILL.md file and optionally scripts, references and assets. Tessl does not invent this format, and the skill does not require Tessl to be usable.

A skill's description influences whether the agent discovers and activates it, while the body guides behavior after activation. Good instructions can fail if they are never loaded. Conversely, overly broad descriptions may cause irrelevant skills to be loaded.

### Plugins and distribution

A Tessl plugin packages related skills and rules and can include additional capabilities, such as hooks or MCP servers. The benefit is distributing a coherent set of instructions and capabilities as a single unit rather than copying individual files.

An illustrative package layout:

```text
symfony-standards/
├── .tessl-plugin/
│   └── plugin.json
├── skills/
│   ├── create-api-endpoint/
│   │   └── SKILL.md
│   └── review-api-change/
│       └── SKILL.md
└── evals/
```

This is a conceptual layout rather than a complete runnable plugin. Consult the current [configuration reference](https://docs.tessl.io/reference/configuration) before authoring a real package.

Public registry packages can provide reusable context for common technologies. An internal workspace is more appropriate for private engineering conventions. A shared package should have an owner responsible for reviewing and maintaining it. Unrelated or highly project-specific instructions do not automatically belong in a common package.

## Using Tessl as a package manager

Suppose an engineering team publishes a package named engineering/symfony-standards. A consuming repository could install a specific version:

```bash
tessl install engineering/symfony-standards@2.1.0
```

The package name and version are illustrative, not an actual published package. The command syntax is documented in the [CLI reference](https://docs.tessl.io/reference/cli-commands).

Tessl records dependencies in a project manifest, tessl.json:

```json
{
  "name": "backend",
  "dependencies": {
    "engineering/symfony-standards": {
      "version": "2.1.0"
    }
  }
}
```

The platform installs context for supported agent tools. The [FAQ](https://docs.tessl.io/support/faqs) identifies Claude Code, Codex and Cursor among supported agents. Agent support is not a guarantee of identical behavior across models or harnesses.

To inspect available updates and then update compatible dependencies:

```bash
tessl outdated
tessl update
```

For local iteration, a valid local plugin can be installed with:

```bash
tessl install file:./my-plugin
```

The [package manager guide](https://docs.tessl.io/tutorials/using-tessl-as-a-package-manager) also documents importing existing skills, publishing them into a workspace and incrementing versions. The current [installation guide](https://docs.tessl.io/introduction-to-tessl/installation) lists supported installation methods; the npm installation method is marked deprecated.

These commands were checked against documentation, not executed in a real project during the session.

The key change is not the coding agent's basic workflow. It still reads context and makes decisions. The engineering team now has a more systematic way to manage what context is available to it.

## Evaluating context: does the skill actually help?

A useful skill is not necessarily a long skill, a well-formatted skill or a skill approved by a senior engineer. The important question is whether it improves the intended outcome.

Tessl distinguishes a structural review from a scenario evaluation:

| | Review | Scenario eval |
| --- | --- | --- |
| Object | The skill itself | Agent behavior on tasks |
| Question | Is the skill well formed and actionable? | Does the context improve results? |
| Analogy | Static analysis | Behavioral or regression testing |
| Task execution | Not required | Required |

Reviews assess factors such as format, discoverability and clarity. Scenario evals compare agent runs using defined tasks and weighted grading criteria. See [Core concepts](https://docs.tessl.io/introduction-to-tessl/core-concepts).

### Example: an AI code review skill

Imagine a skill that helps a reviewer identify authorization flaws, incompatible API changes, missing tests and duplicated business logic.

Select representative review scenarios with known problems, as well as clean changes that should not generate findings. Run the same tasks under comparable conditions:

- **Baseline:** the agent does not receive the skill under investigation.
- **With context:** the agent receives that skill.
- **Rubric:** criteria used to grade both variants, such as detecting a known authorization violation, explaining its consequences and avoiding unsupported findings.

Suppose the baseline scores 60% and the with-context variant scores 85%.

| Result | Illustrative value |
| --- | ---: |
| Baseline | 60% |
| With context | 85% |
| Absolute improvement | 25 percentage points |
| Relative score ratio | 1.42× |

These are hypothetical results, not measured Tessl performance. The score is a function of the selected tasks and rubric, not a prediction that the reviewer detects 85% of production defects.

The [evaluation documentation](https://docs.tessl.io/improving-your-skills/evaluate-skill-quality-using-scenarios) describes scenario generation, plugin evaluation and comparisons among model, harness and context variants. For a valid plugin containing evaluation scenarios, the documented command is:

```bash
tessl eval run ./my-plugin
```

The [first skill improvement guide](https://docs.tessl.io/introduction-to-tessl/improve-your-first-skill) explains that the baseline and with-context variants are reported separately and that evaluations can use server-side execution and credits. A project must be created or linked as required by the setup. Check current costs and data handling before running proprietary scenarios.

### Interpreting an evaluation responsibly

An engineering team should avoid treating an aggregate score as a quality guarantee. In particular:

- Use realistic cases and include clean examples to measure false positives.
- Distinguish missing a critical defect from missing a low-priority recommendation.
- Keep the base commit, agent configuration, task input and rubric comparable.
- Repeat runs where variability could materially affect the decision.
- Check whether the skill was activated naturally, rather than only testing forced activation.
- Preserve independent or held-out scenarios to avoid optimizing only for the existing evaluation set.
- Record token cost, execution time and human verification effort when they matter.
- Prefer deterministic checks for properties that can be tested reliably; inspect subjective judgments independently.

These are engineering recommendations, not claims that Tessl automatically provides every safeguard. A rubric can itself be misleading, and an LLM judge can be wrong.

For an AI code review pipeline that assigns risk scores and merge recommendations, a particularly useful approach is to evaluate one review behavior at a time against known evidence. Historical merged PRs can help build scenarios, but being merged is not proof that a PR was defect-free. Review findings should be independently adjudicated before using them as ground truth.

This connects to feedback loops, automated evaluation, verification debt, reproducibility units and Version Everything. Instructions can be treated as components with behavioral regression tests.

## Software factories and automated loops

The current [Tessl documentation](https://docs.tessl.io/) also describes a software factory as a collection of repeatable workflows executed by coding agents.

A loop has a trigger, a flow of work and an output. For example, a labeled GitHub issue can trigger an implementation workflow that produces a reviewable PR. A review workflow can examine the changes, return findings to the coding agent and report the review outcome.

```mermaid
flowchart TD
    A[GitHub issue] --> B[Coding agent]
    B --> C[Pull request]
    C --> D[Review and checks]
    D -->|Findings| B
    D -->|Acceptable evidence| E[Merge decision]
```

This is an illustrative design, not an exact reproduction of a configured Tessl factory.

The important distinction is between context management and execution orchestration. Skills guide the work; loops automate when and how it runs. The factory assembles repeatable workflows. None of these concepts removes the need to decide who can approve, merge, deploy or override a failing check.

Tessl can be evaluated as an addition to an existing GitHub Actions and agent workflow rather than replacing the entire delivery process. The session did not configure or test a live software factory.

## Relationship to other engineering tools

| Tool or concept | Main responsibility in this comparison |
| --- | --- |
| GitHub Spec Kit | Organizing a specification-driven delivery workflow. |
| OpenSpec | Managing specifications and proposed changes. |
| Kiro | Guiding work through requirements, design and tasks. |
| Superpowers | Providing reusable engineering workflows for agents. |
| Agent Skills | Standard format for reusable procedural context. |
| Tessl | Managing the lifecycle of shared context, evaluating it and automating workflows. |
| Claude Code / Codex | Executing engineering tasks under the available context and tools. |

These descriptions are broad conceptual comparisons, not exhaustive current feature matrices. Tools can overlap and coexist: a specification workflow can define what to build, skills can describe how the organization builds it, Tessl can distribute and evaluate those skills, and agents can implement the change.

The historical Tessl Framework also overlaps with SDD tooling, but its experimental spec-as-source approach should not be confused with the current context management model.

## Adoption, alternatives and limitations

A single developer in one repository can often manage context directly in Git. For a single monorepo, local shared skills and repository instructions may be sufficient. Across independent repositories and multiple teams, versioned distribution and behavioral evaluation become more attractive.

A practical alternative is a dedicated Git repository of skills, pinned references or a synchronization script, plus custom evaluation jobs. This may offer better control or lower overhead for a small team, but requires someone to maintain distribution, compatibility and evaluation infrastructure.

Potential failure modes include stale context, conflicts between shared and local instructions, indiscriminate package updates, incorrect skill activation, weak eval rubrics, optimization against an unrepresentative benchmark and excessive instruction volume. Versioning and registry distribution help manage change but do not prevent those failures by themselves.

Agent context is also a software supply-chain surface. Skills may contain scripts or malicious instructions, and plugins may introduce MCP tools or hooks. Review third-party content and its dependencies before installation. Tessl documents security scanning and warnings in its core concepts; a scan is not proof of safety. Treat access to source code, secrets and external services as a separate permission decision.

For an organization using AI-assisted development, a reasonable first experiment is to choose one already established review workflow, encode its procedure as a skill, and compare performance with and without that skill using a few representative independently checked cases. Roll it out only if the evidence supports it. This is optional; there is no need to create a training application or replace the existing pipeline.

The guiding question is not whether Tessl is generally better than ordinary Markdown instructions, but whether its lifecycle and evaluation capabilities reduce a concrete engineering bottleneck enough to justify the operational cost.

## Sources / Further reading

Product documentation and the Agent Skills specification were checked on December 9, 2026.

- [Tessl — What is Tessl?](https://docs.tessl.io/) — current platform, loops and factories.
- [Tessl — Core concepts](https://docs.tessl.io/introduction-to-tessl/core-concepts) — context, plugins, workspaces, reviews and evals.
- [Tessl — Using Tessl as a package manager](https://docs.tessl.io/tutorials/using-tessl-as-a-package-manager) — installation, updates and publishing.
- [Tessl — Configuration files](https://docs.tessl.io/reference/configuration) — manifest structure.
- [Tessl — CLI commands](https://docs.tessl.io/reference/cli-commands) — verified command syntax.
- [Tessl — Prove a skill works using evaluation](https://docs.tessl.io/improving-your-skills/evaluate-skill-quality-using-scenarios) — scenarios and comparison variants.
- [Tessl — Improve your first skill](https://docs.tessl.io/introduction-to-tessl/improve-your-first-skill) — evaluation workflow.
- [Tessl — Installation](https://docs.tessl.io/introduction-to-tessl/installation) and [FAQs](https://docs.tessl.io/support/faqs) — setup and agent support.
- [Agent Skills — Specification](https://agentskills.io/specification) — open skill format.
- [Tessl launches spec-driven framework and registry](https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry) — historical product announcement, 2025.
- Birgitta Böckeler, [Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), October 15, 2025 — independent historical observations and limitations.

The session established the product's documented capabilities and the underlying engineering mental model. It did not independently benchmark Tessl, test a real repository installation or establish organization-wide return on investment. The evaluation example and package configurations are illustrative.
