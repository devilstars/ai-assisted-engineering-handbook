---
title: "Two-pass AGENTS.md"
tags:
  - ai-engineering
  - coding-agents
  - context-engineering
  - repository-instructions
  - feedback-loops
last_verified: 2026-12-01
---

# Two-pass AGENTS.md

[Learning roadmap](../../ROADMAP.md)

Two-pass AGENTS.md is a technique for developing repository-level agent instructions in two stages: establish a small set of known project rules, then enrich it with useful knowledge discovered during actual engineering work. It matters because coding agents otherwise repeatedly rediscover project conventions, make avoidable mistakes, or spend context and inference time on unnecessarily broad instructions.

The goal is not to document everything an agent might ever need. It is to preserve the smallest useful set of durable knowledge that improves future work.

The detailed workflow below is a practical engineering interpretation. Two-pass is not a special Codex or Claude Code mode.

## The mental model

Consider three ways to prepare an existing repository for coding agents:

| Approach | What happens | Main drawback |
|---|---|---|
| No standing instructions | Each agent explores the repository as needed | Repeated discovery and repeated mistakes |
| Comprehensive upfront generation | An agent inspects the repository and writes a large instruction file | Unverified assumptions, redundant context and maintenance costs |
| Two-pass instructions | An engineer establishes a baseline, then improves it using evidence from real tasks | Requires judgment about what deserves to become a permanent rule |

The third approach creates a feedback loop for the agent's working environment:

```text
Pass 1: minimal project instructions
        ↓
Real engineering task and verification
        ↓
Pass 2: reflect on discoveries, mistakes and friction
        ↓
Human review of proposed instruction changes
        ↓
Updated repository instructions → future tasks
```

A normal feedback loop improves the current implementation. This loop also improves the context in which subsequent implementations will be produced. Repository instructions persist across independent sessions and can be shared by the team through Git. They are not model training or a guarantee that the agent will remember everything from a previous conversation.

The two passes establish the initial artifact; they do not impose a lifetime limit of two edits. Later tasks can reveal new rules or invalidate old ones. An unchanged file is a perfectly valid outcome of reflection.

## Pass 1 — establish a minimal contract

Start with what the engineering team already knows to be important: architectural boundaries, invariants, approval requirements, non-obvious workflows and verification expectations. Do not invent a policy simply because a repository inspection suggests one.

Imagine a Symfony API and Nuxt application in a monorepo. The following is an illustrative scenario, not an experiment performed on a real project.

```text
project/
├── backend/
├── frontend/
├── sdk/
├── ui-components/
└── AGENTS.md
```

An initial root `AGENTS.md` might contain:

```markdown
# Project instructions

## Architecture

- The backend owns business rules and authorization.
- The frontend consumes the API through the shared SDK.
- Shared UI components must not depend on application state.

## Boundaries

- Do not change public API contracts without approval.
- Do not add production dependencies without approval.
- Do not modify unrelated modules.

## Verification

- Add regression tests for bug fixes.
- Run relevant tests and static analysis.
- Report verification failures explicitly.
```

This is a starting contract, not a complete architecture document. An agent still needs to read relevant code and understand the task. Existing documentation, package manifests and tests remain useful sources of context. Link to authoritative documentation when it is more appropriate than duplicating it.

An agent can help draft the initial file, but the engineer should validate the proposed constraints. A generated description of existing code is not automatically an approved architectural direction.

## Perform a real task

Suppose the next task is to add pagination to a content library API and integrate it into the Nuxt application. The requested API change is the intended scope; any additional contract changes still require approval.

During implementation, the agent might discover that:

- The SDK is generated from an OpenAPI specification, and manual changes to generated files will be overwritten.
- Backend integration tests need a dedicated Docker test environment.
- The frontend already provides a shared pagination composable.
- Some older components use a deprecated data-loading approach.

Without reflection, these discoveries may remain confined to the current session. A future agent may repeat the investigation or make the same mistakes.

Complete and verify the actual task first. Reflection should be informed by what happened, not by an imaginary account of what might happen. There is no need to create a training application or deliberately cause failures.

## Pass 2 — extract reusable knowledge

Ask the agent to review its completed work and propose a minimal change to the instructions. The agent can identify recurring friction, non-obvious commands, incorrect initial assumptions, failed approaches and developer corrections. Require evidence, because an agent's retrospective can itself contain mistakes.

A practical prompt for Codex or Claude Code:

```text
Review the completed task and your interaction with this repository.

Identify durable project knowledge that would help future agents
avoid mistakes, repeated discovery, or unnecessary work.

For each candidate instruction, provide:
- Proposed rule.
- Evidence from the repository or task execution.
- Why it matters for future tasks.
- Appropriate scope and destination.

Exclude task-specific details, obvious conventions, and information
that is easily discoverable from existing documentation.

Propose a minimal AGENTS.md diff. Do not apply it without approval.
```

For the illustrative pagination task, a proposed patch could be:

```diff
 ## Architecture

 - The backend owns business rules and authorization.
 - The frontend consumes the API through the shared SDK.
 - Shared UI components must not depend on application state.
+ - The SDK is generated from docs/openapi.yaml.
+ - Never edit generated SDK files manually.

 ## Verification

 - Add regression tests for bug fixes.
 - Run relevant tests and static analysis.
 - Report verification failures explicitly.
+ - Run backend integration tests inside the Docker
+   test environment, not against the host database.
```

The engineer checks that the specification path is correct, the SDK really is generated, and the test-environment requirement is accurate. If these rules apply only to particular packages, move them to appropriately scoped instructions rather than adding everything to the root file. A reference to the canonical test command or developer guide may be more useful than a vague instruction to use Docker.

After review, commit the approved changes. A future agent can start with the improved context. The patch above is hypothetical; no commands or tests were executed in this learning session.

## Knowledge filtering: observations are not rules

The most important judgment in the second pass is deciding what to preserve. An observation can be accurate without being a desirable convention.

Distinguish three kinds of knowledge:

- **Descriptive knowledge:** how the project currently works, such as the source of generated SDK files.
- **Prescriptive knowledge:** how the team expects work to be done, such as a prohibition on editing generated files.
- **Task-specific knowledge:** requirements and discoveries that belong to one task, such as which endpoint needs pagination.

Both descriptive and prescriptive knowledge can belong in standing instructions, but the latter requires approval from the people responsible for the project.

For example, an agent notices that several old Symfony controllers access `EntityManager` directly and proposes:

```markdown
- Access EntityManager directly from controllers.
```

The observation may be true, but the rule may be wrong. The team could be migrating toward application services and explicit persistence boundaries. The agent has mistaken legacy implementation for intended architecture. A human must resolve the distinction, ideally using the project's existing architectural decisions.

Use the following filter before accepting a candidate instruction:

| Discovery | Appropriate response |
|---|---|
| SDK files are generated and overwritten | Preserve the generation rule and source of truth |
| The repository uses Symfony | Usually omit; easily discovered |
| A particular endpoint needs pagination | Keep in the task specification |
| Legacy controllers contain SQL | Do not automatically turn this into a convention |
| Integration tests require a special environment | Record the non-obvious requirement or link to its instructions |
| A test failed due to a transient outage | Do not make it permanent policy |
| All data access must respect tenant isolation | Record the invariant and enforce it with tests |

A useful candidate is durable, actionable, supported by evidence, relevant to future tasks and difficult or costly to rediscover. It should prevent meaningful rework or risk. It should not duplicate information already obvious from a manifest, local code or an authoritative document.

The filter is a recommendation, not a formal scoring system. A rare but high-impact security constraint can be worth keeping even if the agent has never violated it. Conversely, repeated minor friction may be better solved by improving developer tooling than by adding prose.

## Instructions are not enforcement

An instruction such as `Never expose another tenant's data` communicates intent, but does not technically prevent an agent from writing a query that violates it. Repository instructions belong to the steering layer of an agentic system, not its security boundary.

The second pass should sometimes produce an engineering improvement instead of a text change:

| Problem discovered | Better mechanism |
|---|---|
| Agent does not know how to run tests | Repository instructions or developer guide |
| Agent violates architectural dependencies | Architecture tests or static analysis |
| Agent forgets tenant isolation | Authorization and integration tests |
| Agent attempts dangerous operations | Permissions, sandbox and approval controls |
| Agent repeats a complex procedure | A reusable skill or script |
| Agent misunderstands feature requirements | A better task specification |

Use instructions to communicate intent and navigation, and deterministic mechanisms to enforce what must always hold. A rule can be worth documenting even when a test enforces it, because the two mechanisms serve different purposes.

## Using the technique with Codex and Claude Code

The workflow is independent of the coding agent. What differs is how each tool discovers and loads instruction files. The following behavior was checked against official documentation on 2026-12-01; it may change with later releases.

### Codex

[OpenAI's AGENTS.md documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md) describes startup discovery: global instructions in the Codex home directory (normally `~/.codex`), followed by files along the path from the project root to the current working directory. `AGENTS.override.md` takes precedence over `AGENTS.md` in the same directory. More local guidance appears later in the combined instructions. The default combined size limit is 32 KiB.

Do not assume that every nested instruction file is included in the startup context when launching from the repository root. Start in the relevant working directory when appropriate and verify what guidance applies. After changing instructions, begin a fresh session to ensure the startup chain is rebuilt.

### Claude Code

[Anthropic's project memory documentation](https://code.claude.com/docs/en/memory) confirms direct AGENTS.md support from version 2.1.277, with some early-version and session exceptions. By default, applicable project `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` files take precedence over direct AGENTS.md discovery. User-level and managed CLAUDE.md files do not themselves disable it. Nested instructions can load as Claude reads files in subdirectories.

If both kinds of instructions are needed, `/config` exposes the Project instructions setting where supported. The `claude-md-and-agents-md` option loads both. Alternatively, a project `CLAUDE.md` can explicitly import the common file:

```markdown
# CLAUDE.md

@AGENTS.md
```

This import is useful for older or otherwise unsupported sessions as well. Use `/memory` to inspect loaded files on supported current versions. Direct AGENTS.md support differs from CLAUDE.md in certain hook and additional-directory behaviors; consult the documentation if relying on those features.

### Shared instructions in a monorepo

For a team using both agents, keeping common engineering policy in `AGENTS.md` avoids maintaining two copies of the same rules. Keep tool-specific guidance separate when necessary. Use root instructions for cross-package invariants, and more local instructions for package-specific conventions and verification workflows. For example, SDK generation details may belong under `sdk/`, while backend test-environment rules may belong under `backend/`.

Verify discovery and precedence in both tools rather than assuming identical behavior. Avoid creating conflicting rules at different levels. The `/init` workflow can help bootstrap instructions, but it does not replace review or the evidence-based second pass.

## What the empirical evidence says

Gloaguen et al., [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988), first published on 12 February 2026 and revised on 29 September 2026 (v3), compared agents operating without context files, with LLM-generated files and, on CTXbench, with developer-provided files.

The [full v3 paper, section 4.2](https://arxiv.org/html/2602.11988v3) reports:

| Context file | Benchmark | Average resolution-rate change (as reported) | Average inference-cost change |
|---|---|---:|---:|
| LLM-generated | SWE-bench | −0.5% | +20% |
| LLM-generated | CTXbench | −2% | +23% |
| Developer-provided | CTXbench | +2.4% | Up to +19% (reported maximum, not average) |

The resolution-rate differences against the no-file baseline were not statistically significant. The generated-file cost increases were significant. Developer-provided files performed significantly better than generated files on CTXbench, but their improvement over the no-file baseline was not significant.

The authors found that agents followed the supplied guidance, yet repository overviews did not improve navigation as expected. Better compliance with an instructed process is not necessarily better task completion. Inference cost is also different from total engineering cost: additional verification could be worthwhile if it reduces human review or prevents serious defects.

These results are evidence against assuming that more instructions automatically improve performance. They are not a direct test of the two-pass pattern and do not establish its effectiveness for Symfony/Nuxt repositories or every later model. The study's specific benchmarks, agents and model versions limit generalization.

The practical recommendation is to favor short, evidence-backed, non-obvious instructions and evaluate them on your own work.

## Maintaining a living artifact

Treat the instruction file as shared engineering configuration, not an append-only diary. Review changes in Git, verify them against code and agreed policies, remove stale rules, and consolidate duplicates. Update instructions when architecture or tooling changes. Do not grant the agent unchecked authority to redefine the rules under which future agents operate.

Reflection is most useful after meaningful mistakes, expensive discovery, repeated human corrections or changes to shared infrastructure. For a trivial change with no new reusable knowledge, skip the second pass or accept an empty diff. A small, well-documented repository may need very little standing guidance.

To assess whether the file helps, observe future tasks: fewer repeated corrections, fewer unnecessary discovery steps, correct use of project tooling, adherence to architectural boundaries, regression-test results and human review effort. Consider elapsed time and inference cost as well. For a more controlled optional comparison, use comparable tasks on equivalent repository snapshots with the same model and configuration, with and without a candidate rule. Do not treat a single successful run as proof of improvement.

The transferable lesson is that project context should be engineered using feedback, not merely accumulated. Preserve knowledge that helps future agents act correctly, keep the human responsible for policy, and turn critical constraints into enforceable checks wherever possible.

## Sources / Further reading

- OpenAI, [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) — discovery and precedence; checked 2026-12-01.
- Anthropic, [How Claude remembers your project](https://code.claude.com/docs/en/memory) — instruction loading and compatibility; checked 2026-12-01.
- Thibaud Gloaguen et al., [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/html/2602.11988v3) — 2026-02-12, v3 dated 2026-09-29; checked 2026-12-01.
