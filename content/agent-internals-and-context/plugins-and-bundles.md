---
title: "Specification-based delivery — Plugins and bundles"
tags:
  - ai-engineering
  - specification-driven-development
  - agent-plugins
  - workflows
  - claude-code
  - codex
  - spec-kit
last_verified: 2026-12-02
---

# Plugins and bundles

[Learning roadmap](../../ROADMAP.md)

A plugin packages reusable agent capabilities into a distributable unit. A bundle assembles capabilities into a ready-to-install setup for a particular engineering process, role, or team. The exact distinction depends on the ecosystem.

In specification-based delivery, this matters because a successful engineering process eventually needs to work across repositories and developers. Instead of repeatedly copying prompts, specification templates, review instructions, and validation scripts, a team can maintain and release a shared toolkit.

Think of a Symfony Bundle: it makes related services and configuration reusable across applications. An agent plugin plays a similar role, except that it can package parts of the engineering process itself rather than only application functionality.

A plugin is not a new development methodology. It is a distribution mechanism for capabilities that support a methodology.

## From a local process to a shared toolkit

Imagine a team maintaining a Symfony API, a Nuxt frontend, a TypeScript SDK, and a shared component library. The team has established a feature delivery process:

1. Write a specification.
2. Clarify ambiguous requirements.
3. Evaluate the specification before implementation.
4. Produce an implementation plan.
5. Break the plan into tasks.
6. Implement the changes.
7. Independently verify the implementation against the approved specification.

Each stage has its own instructions, templates, or checks. Initially, keeping them in the repository is perfectly reasonable.

The problem appears when several independent repositories need the same process. Copying the files creates multiple sources of truth. If the team discovers that agents regularly overlook API backward compatibility, every copy of the review instructions must be updated. Some repositories may remain on outdated instructions without anyone noticing.

A shared delivery plugin gives the team one maintained source of those capabilities. The team can improve the compatibility review, test it, release an updated package, and roll it out deliberately.

```text
Without a shared package:
  Symfony API    -> local skills, templates, checks
  Nuxt frontend  -> local skills, templates, checks
  UI library     -> local skills, templates, checks

With a shared package:
  Delivery plugin (versioned skills, templates, checks)
       |              |              |
  Symfony API    Nuxt frontend    UI library
  local rules    local rules      local rules
```

The advantage is not that all projects become identical. It is that they can share a process while retaining their own engineering constraints. Versioning also makes differences between installations explicit rather than accidental.

## Distinguishing the building blocks

The terminology is not universal. The following table is a useful engineering model, not a standardized taxonomy across all agent products.

| Building block | Responsibility | Example |
| --- | --- | --- |
| Skill | Instructions and resources for a reusable task | Evaluate a specification |
| Template | Expected structure of an artifact | `spec.md` outline |
| Subagent | A delegated agent role or execution context | Independent specification reviewer |
| Hook | Behavior triggered by an agent lifecycle event | Invoke a validation script |
| MCP server | Access to external tools or information | Read an issue from a tracker |
| Workflow | Ordering and coordination of tasks | Specify → clarify → plan → implement → verify |
| Plugin | Package and distribute reusable capabilities | Specification delivery toolkit |
| Bundle | Compose capabilities into an installable setup | Backend delivery configuration |
| Extension | Add capabilities to an existing system | API compatibility analysis |
| Preset | Customize existing capabilities or defaults | Backend-specific specification templates |

A skill encapsulates how to perform a task. A workflow coordinates tasks. A plugin distributes capabilities, potentially including workflows. A bundle may combine multiple independently maintained components.

In some ecosystems a plugin is already a bundle in the general sense. In Spec Kit, however, *bundle* has a more specific technical meaning: a declarative composition of existing installable components.

## Example: a specification delivery plugin in Claude Code

The following is an illustrative design, not an existing product or an executed experiment. Its directory layout follows the [Claude Code plugin authoring documentation](https://code.claude.com/docs/en/plugins/create).

```text
spec-delivery/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   ├── specify/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── spec-template.md
│   ├── clarify/
│   │   └── SKILL.md
│   ├── evaluate/
│   │   └── SKILL.md
│   ├── plan/
│   │   └── SKILL.md
│   └── verify/
│       └── SKILL.md
├── agents/
│   └── spec-reviewer.md
├── hooks/
│   └── hooks.json
└── scripts/
    └── validate-spec.py
```

There is nothing fundamentally new about the individual skills or scripts. The new concept is the package boundary: they can be maintained, installed, and released together.

The manifest identifies the package. For example, `.claude-plugin/plugin.json` might contain:

```json
{
  "name": "spec-delivery",
  "description": "Specification-based feature delivery",
  "version": "1.0.0"
}
```

The version is illustrative, not a published release. The manifest alone does not implement any skills or hooks; the referenced components must exist and contain their actual definitions.

Claude Code documents these commands for validating a plugin and loading it in a local session without a marketplace:

```bash
claude plugin validate ./spec-delivery
claude --plugin-dir ./spec-delivery
```

The skills are namespaced using the package name. Inside Claude Code, the example would expose commands such as:

```text
/spec-delivery:specify
/spec-delivery:clarify
/spec-delivery:evaluate
/spec-delivery:plan
/spec-delivery:verify
```

Namespacing prevents similarly named skills in different plugins from directly colliding. See the [authoring guide](https://code.claude.com/docs/en/plugins/create) for the actual loading and validation behavior. These commands were checked against documentation but not executed during the learning session.

### Using the plugin for a real engineering task

Suppose a product needs to support archiving content library items. A developer could start with:

```text
/spec-delivery:specify

Allow authorized users to archive library items.
Archived items must not appear in active lists.
Existing references must remain valid.
```

The specification skill helps turn this request into a reviewable artifact. The clarification stage could then expose unresolved decisions: whether archived items can be restored, what direct access means, and how existing references should behave.

The agent can draft requirements and identify ambiguity, but the product owner or engineer still decides the intended behavior. Packaging a process does not give the agent authority to settle product decisions silently.

## A plugin is not a workflow

This is the most important distinction in the topic. Installing five skills does not guarantee that the agent will execute all five, in the intended order, or stop when a stage fails.

A plugin makes capabilities available. An orchestration mechanism decides when and how they run.

For example:

```text
Specify -> Clarify -> Evaluate -> Plan -> Implement -> Verify
              ^           |
              |-----------|
              return if evaluation finds unresolved issues
```

The sequence can be coordinated manually by a developer, described in a controlling skill, or executed through a workflow runner. A controlling skill is instruction-based orchestration; it should not be confused with a runner that mechanically checks prerequisites and controls state transitions.

If a verification gate must prevent a stage from completing, its enforcement needs to exist in the runner, a suitable hook, CI, or a human approval process. A written instruction to stop is not equivalent to a guaranteed stop.

A useful analogy is that a plugin is a library, while a workflow is a program that composes its capabilities. The package can support several workflows without forcing every engineering task into the same sequence:

- Feature delivery: specify, clarify, plan, implement, verify.
- Bug fixing: reproduce, investigate, fix, regression-test.
- API contract changes: identify consumers, check compatibility, update contracts, verify.
- Security review: establish scope, inspect risks, collect evidence, report.

These workflows can reuse the same reviewers, skills, and validation scripts where appropriate.

## Separate the methodology from project context

A shared delivery toolkit should normally not hard-code the authorization architecture of one Symfony application, the location of one OpenAPI file, or the test commands of a particular Nuxt project.

A useful separation is:

| Layer | Owns |
| --- | --- |
| Shared plugin | Artifact templates, clarification approach, review criteria, planning procedure, verification method |
| Repository instructions | Architecture, invariants, local conventions, test commands, paths to authoritative contracts |
| Feature specification | Intended behavior, acceptance criteria, constraints, approved product decisions |
| Workflow execution | Current stage, evidence, approval status, and decisions to proceed or return to an earlier stage |

The repository instructions might live in `AGENTS.md` for Codex or in `CLAUDE.md` and the relevant project instructions for Claude Code. Do not assume both agents automatically discover the same instruction file in the same way. Follow the actual client configuration.

For the Symfony API, repository instructions could explain authorization rules, Doctrine migrations, OpenAPI contracts, and PHPUnit checks. For the Nuxt application, they might describe SDK usage, component conventions, TypeScript checks, and accessibility requirements.

A shared verification skill could then contain instructions like these:

```markdown
Verify the implementation against the approved specification.

Read the project's engineering instructions and identify the applicable
acceptance criteria.

Run the relevant project-defined checks.
Report evidence for each acceptance criterion, including any criteria
that could not be verified.

Do not modify the specification to make the implementation pass.
Report discrepancies and unresolved decisions to the developer.
```

This skill defines a reusable verification approach without embedding a particular application's architecture. The actual tests and contracts remain local to the project.

If the specification conflicts with a project invariant, the agent should expose the conflict instead of silently choosing which rule to ignore. The human decides whether the requirement or the invariant should change.

This separation is a design recommendation, not a restriction imposed by plugin formats. A team-specific plugin can legitimately contain technology-specific rules if that is its intended scope.

## Current implementations

The following tool-specific details were checked against public documentation on December 2, 2026. They describe documented capabilities rather than locally tested compatibility with a specific installed CLI version.

### Claude Code: a native plugin format

Claude Code can load a package containing skills, agents, hooks, and MCP configuration. Its native manifest resides in `.claude-plugin/plugin.json`. A plugin can be developed locally before distribution through a marketplace or another supported sharing mechanism.

Anthropic's [plugin creation guide](https://code.claude.com/docs/en/plugins/create) explicitly distinguishes standalone project or personal components from packages intended for sharing across projects and versioned releases.

This is a good fit when the team already uses Claude Code and wants to distribute a cohesive set of agent capabilities. Native features can be useful, but they also introduce client-specific dependencies.

### Codex and the portable Agent Plugins format

OpenAI's [plugin packaging documentation](https://developers.openai.com/plugins/build/plugins) describes two relevant layouts:

- Root `plugin.json`: the portable entry point recommended for new packages.
- `.codex-plugin/plugin.json`: an existing compatibility format that remains supported.

The portable layout follows [Agent Plugins 1.0.0](https://agent-plugins.org/), an open specification for sharing skills and MCP server configuration. Its portable core uses root `plugin.json`, `skills/`, and optional root `mcp.json`. Client-specific extensions can carry additional settings; OpenAI uses `extensions.com.openai`.

One important nuance: OpenAI's built-in plugin creator currently scaffolds the compatibility layout. The recommended portable layout and the current scaffold are therefore not necessarily the same thing.

Do not infer universal runtime support from the ability to load a package. For instance, the OpenAI packaging guide limits bundled lifecycle hooks to manually installed Codex desktop plugins and describes a separate trust review for those hooks. The exact capabilities available depend on the surface and installed version.

### Portability is not behavioral equivalence

The portable specification standardizes a common package structure for a limited set of capabilities. Installation, permissions, invocation, orchestration, and client extensions remain client concerns.

A shared `SKILL.md` may be usable by several agents while the associated hooks or reviewer roles still require client-specific integration. Even when both agents can read the same instructions, they may choose different tools or produce different results.

A practical design is to maintain one shared core of instructions, templates, and portable components, with thin client-specific integrations where needed. Test behavior in both clients before claiming compatibility. This is a recommended approach, not a claim that the example Claude Code package above works unchanged in Codex.

### GitHub Spec Kit: bundles as composition

[Spec Kit's bundle documentation](https://github.github.com/spec-kit/bundles/overview.html) gives the term *bundle* a precise meaning. Its `bundle.yml` declares a versioned composition of existing extensions, presets, workflows, and workflow step types. The bundle itself does not introduce execution behavior; component installers handle the individual pieces.

The broader customization model distinguishes capabilities, overrides, executable steps, sequences, and agent integrations. See [Spec Kit customization](https://github.com/github/spec-kit/blob/main/docs/how-to/customization.md).

For example, a hypothetical backend delivery bundle could combine:

| Component | Purpose |
| --- | --- |
| Extension | API compatibility analysis |
| Preset | Backend specification templates |
| Workflow | Specification-based feature delivery |
| Workflow step type | OpenAPI validation |

This is an illustrative composition, not a published bundle or a valid manifest example.

A documented first-party bundle is `bugfix`, which combines the `bug` extension and `bugfix` workflow. Spec Kit documents these discovery and installation commands:

```bash
specify bundle search
specify bundle info bugfix
specify bundle install bugfix
```

Installing a workflow does not execute it. The distinction between installing capabilities and using them applies here just as it does to agent plugins.

Bundle lifecycle management also has dependency-management implications. An existing compatible component can satisfy a bundle requirement without becoming owned by the bundle. Removing a bundle need not remove independently installed or still-shared components. The documentation also warns that updates are not globally transactional: a later failure need not undo changes made to previously installed components.

## Distribution, versions, and verification

A shared package introduces a dependency on an engineering process. Treat changes to that process with the same care as changes to other team tooling.

For example, changing a specification template to require a new acceptance-criteria format could make existing reviewers or validators incompatible. Changing a hook could unexpectedly block an otherwise valid development workflow.

A practical release approach is to keep the shared package in version control, review changes, document what changed, and test the relevant behaviors before updating consuming projects. Record which package version is in use where the tooling permits it, and retain a way to restore a previously working setup. Exact version-selection mechanisms vary by product; a manifest version by itself is not a lockfile or an enforcement mechanism.

Distinguish three kinds of verification:

| Check | What it establishes |
| --- | --- |
| Package validation | Manifest and component metadata are structurally valid |
| Behavioral verification | The loaded agent capabilities produce the intended artifacts and follow the relevant process |
| Delivery verification | The actual application implementation satisfies its approved requirements |

Passing the first check does not imply passing the second or third. A valid package may still contain misleading instructions or a broken validator.

An optional small behavioral check is to give the specification evaluator a deliberately ambiguous requirement and see whether it identifies the missing decision instead of approving the specification. Repeat the same scenario after a package update, or in both Codex and Claude Code if cross-client support matters. There is no need to build a separate training application for this.

## Risks and common failure modes

Plugins can contain executable scripts, event-triggered hooks, external tool connections, and instructions that influence model behavior. They are a supply-chain dependency, not merely a collection of harmless Markdown files.

Before adopting a third-party package, inspect its source, scripts, requested permissions, MCP connections, update provenance, and transitive components. Avoid granting access to production systems or sensitive information just because a plugin asks for it. Prefer least-privilege access and trusted, reviewed versions. Spec Kit explicitly states that inclusion in its community catalogs is not a security audit or endorsement ([bundle documentation](https://github.github.com/spec-kit/bundles/overview.html)).

Other common mistakes include:

- **Confusing availability with enforcement.** A loaded reviewer or validation skill does not prove that review happened.
- **Duplicating project instructions inside a shared plugin.** This makes local architectural changes depend on unrelated package releases.
- **Building a universal workflow too early.** Feature delivery and bug fixing often need different sequences and approval points.
- **Assuming portability means identical behavior.** Shared package formats do not standardize every runtime feature.
- **Updating everyone immediately.** A process change may break downstream checks or introduce unexpected agent behavior.
- **Treating generated artifacts as proof.** A verification report is useful only when its claims are supported by actual evidence.

Human ownership remains important: engineers decide the approved process, requirements, access boundaries, exceptions, and release policy. Agents can perform repeatable drafting, analysis, planning, and verification tasks within those boundaries.

## When to use plugins and when not to

Start with the smallest mechanism that solves the actual reuse problem.

| Situation | Reasonable starting point |
| --- | --- |
| One-off task | A prompt |
| Repeated task | A reusable skill |
| Repeated multi-stage process | A workflow |
| One monorepo and one team | Repository-local shared skills and workflows |
| Independent repositories sharing a process | A shared plugin |
| Different teams needing different configurations | Plugins and composed bundles |
| Organization-wide rollout and version governance | A managed package catalog and release process |

This is a decision heuristic, not a mandatory maturity ladder. A team can use a useful third-party plugin immediately, and a monorepo can benefit from a plugin if its distribution requirements justify one.

For a single monorepo containing an API, frontend, SDK, and UI library, shared repository-local components may be entirely sufficient. Moving them into a package prematurely adds maintenance, compatibility testing, and distribution work without necessarily improving the engineering process.

A good trigger for packaging is a proven reuse need: several independent consumers, repeated synchronization problems, or a requirement to release and adopt process changes deliberately.

## Takeaway

Skills encapsulate reusable tasks. Workflows coordinate their execution. Plugins distribute capabilities. Bundles compose an installable setup. The terms overlap across ecosystems, but separating these responsibilities helps avoid confusing installation with execution or enforcement.

The goal of specification-based delivery is still to produce software that satisfies approved requirements, supported by evidence. Packaging helps distribute a process that achieves this goal; it does not make the process reliable by itself.

## Sources / Further reading

Public sources checked on December 2, 2026:

- Anthropic — [Claude Code plugins overview](https://code.claude.com/docs/en/plugins/overview) and [Create a Claude Code plugin](https://code.claude.com/docs/en/plugins/create). Native packaging, component layout, validation, and local loading.
- OpenAI — [Package your plugin](https://developers.openai.com/plugins/build/plugins). Portable and compatibility manifests, OpenAI-specific extensions, and surface-specific hook limitations.
- Agent Plugins — [Open specification and documentation](https://agent-plugins.org/), version 1.0.0. Portable package structure and interoperability boundaries.
- GitHub Spec Kit — [Bundles](https://github.github.com/spec-kit/bundles/overview.html). Composition, installation, lifecycle ownership, first-party bundles, and security warnings.
- GitHub Spec Kit — [Customization](https://github.com/github/spec-kit/blob/main/docs/how-to/customization.md). The broader customization model.

The note uses public documentation and independently explained engineering concepts. The example package, project scenarios, and release versions are illustrative; no package was installed and no CLI commands or behavioral experiments were executed during the session. Tool capabilities should be checked against the installed client before practical adoption.
