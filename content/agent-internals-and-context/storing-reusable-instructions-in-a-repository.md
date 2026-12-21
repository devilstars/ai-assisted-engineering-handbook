---
title: "Storing reusable instructions in a repository"
tags:
  - ai-engineering
  - coding-agents
  - context-engineering
  - repository-instructions
last_verified: 2026-11-29
---

# Storing reusable instructions in a repository

[Learning roadmap](../../ROADMAP.md)

Repository-level instructions are persistent instructions for AI coding agents that live alongside the source code and are versioned through Git. They describe how work should be done in a particular project, so developers do not have to repeat the same requirements in every task prompt.

A coding agent may understand Symfony, Nuxt and TypeScript without knowing which architectural decisions your team has made. It can inspect existing code, but that code may contain several generations of architecture, deprecated patterns and exceptions. Persistent instructions help the agent distinguish what exists from what should be done next.

Think of the file as a small set of engineering working agreements for an experienced developer joining the project. The aim is not to teach programming or make the model smarter. It is to give the model the missing project-specific knowledge needed to make better decisions.

The main mechanisms discussed here are `AGENTS.md` in Codex and `CLAUDE.md` in Claude Code. [AGENTS.md](https://agents.md/) is an open convention intended to work across different coding agents, although individual tools implement discovery differently.

## A concrete example: adding a confirmation dialog

Imagine a monorepo containing a Nuxt frontend, a shared component library and an SDK. The following is an illustrative scenario, not an executed experiment or a description of a real employer's repository.

Without persistent instructions, you ask the agent:

> Add a confirmation dialog before deleting a content item.

The agent implements a new dialog inside the frontend and sends a direct HTTP request. The feature works, but the implementation violates two existing architectural decisions: dialogs should reuse shared UI primitives, and API calls should go through the SDK.

You correct the implementation. A few days later, another session may repeat the mistake. You could add the architectural requirements to every task prompt, but that makes consistency depend on what each developer remembers to mention.

Instead, create an `AGENTS.md` file at the repository root:

```markdown
# Project instructions

## Architecture

- Reuse components from packages/ui-components.
- API requests must go through packages/sdk.
- Do not introduce direct HTTP requests in frontend code.
- Keep business logic out of shared UI components.

## Workflow

- Inspect relevant existing implementations before introducing new patterns.
- Run relevant tests and type checks after changes.
- Report checks that could not be completed.
```

Now you can use the same short task prompt. The agent has the additional architectural context and is more likely to reuse the dialog primitive and call the SDK.

This is an expected benefit, not a guaranteed outcome. You still need to inspect the diff and verify the behavior. The key improvement is that project expectations are shared, reviewable and independent of any single conversation.

## What belongs in repository instructions?

The highest-value information is knowledge that the agent cannot reliably infer from the code or standard tooling.

| Category | Example |
| --- | --- |
| Architecture | All frontend API requests go through the SDK. |
| Conventions | Use API Platform for new endpoints. |
| Workflow | Find a relevant implementation before introducing a new pattern. |
| Verification | After changing a shared package, check affected consumers. |
| Boundaries | Do not change public contracts without approval. |

Consider a Symfony project with both traditional controllers and API Platform resources. Reading the code tells the agent that both approaches exist, but not that the team has decided to stop introducing traditional controllers.

A short instruction resolves that ambiguity:

```markdown
## API development

Use API Platform for new API endpoints.
Existing Symfony controllers are legacy implementations.
Do not use them as reference patterns for new features.
```

That is more useful than listing every Symfony dependency or explaining what PHP attributes are. It communicates a decision, not just a fact about the repository.

Build and test commands are also useful when discovering the correct command is difficult, particularly in monorepos or projects with nonstandard tooling. Prefer actual, maintained project commands over generic suggestions. Do not add a command merely because it is common in another project.

## How instructions reach the model

An instruction file is ordinary Markdown, not executable configuration. The agent harness — the software that manages the model, tools and working environment — discovers applicable files and supplies their contents to the model.

The conceptual flow is:

```text
Repository and instruction files
              |
              v
Agent harness discovers and loads instructions
              |
              v
Model context (instructions, task, conversation, tool results)
              |
              v
Agent reads, edits, executes and verifies
```

This diagram is a mental model, not a specification of the exact internal message ordering of either product.

Persistence comes from loading the instructions again in new sessions. The model does not have to remember a previous conversation, and no model training or weight updates are involved. This is a form of context engineering: selecting and supplying information that helps the model perform the current task.

A file existing somewhere in the repository does not necessarily mean its contents are already in context. Discovery rules, working directory, settings, tool version and context limits matter.

## Scope and instruction discovery

A monorepo may benefit from several levels of instructions:

```text
monorepo/
├── AGENTS.md
├── apps/
│   ├── frontend/
│   │   └── AGENTS.md
│   └── backend/
│       └── AGENTS.md
└── packages/
    ├── sdk/
    │   └── AGENTS.md
    └── ui-components/
        └── AGENTS.md
```

The root file should contain shared working agreements. Local files can describe requirements that apply only to a particular service or package. For example, the SDK may have rules about generated files, while the UI library may have requirements about component isolation and stories.

Do not assume every agent recursively loads this entire tree before doing work.

### Codex

According to the [official Codex AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md), the initial instruction chain is constructed from the global Codex directory and the directories between the project root and the current working directory. At each level, an override file takes precedence over the ordinary file. Closer project instructions are appended later and take precedence within this chain. The documented default combined project-document limit is 32 KiB (`project_doc_max_bytes`).

For example, starting in `apps/frontend/` makes the root and frontend instructions part of the initial project chain. Starting at the root does not automatically include the SDK, backend or frontend child files in that initial chain.

The agent may subsequently read local instructions during its work. For a task spanning multiple packages, explicitly tell it to consult the relevant nested instructions rather than relying on recursive startup discovery. Start a fresh session when checking changed startup instructions.

### Claude Code

The [Claude Code memory documentation](https://code.claude.com/docs/en/memory) describes hierarchical `CLAUDE.md` loading and on-demand discovery of subdirectory instructions as Claude reads files. It also supports path-specific rules in `.claude/rules/`.

An important version change: direct `AGENTS.md` support starts with Claude Code v2.1.277. In its default mode, a project-level `CLAUDE.md` (including `.claude/CLAUDE.md` or `CLAUDE.local.md`) in the working directory or an ancestor prevents the normal direct AGENTS.md fallback. Global user instructions and managed instructions are not the same as those project files. Settings and session compatibility can change this behavior.

| Feature | Codex | Claude Code |
| --- | --- | --- |
| Main project file | `AGENTS.md` | `CLAUDE.md` or supported `AGENTS.md` fallback |
| Global file (default location) | `~/.codex/AGENTS.md` | `~/.claude/CLAUDE.md` |
| Nested instructions | Supported | Supported |
| `AGENTS.override.md` | Recognized | Not recognized by direct AGENTS.md discovery |
| Path-scoped Markdown rules | Use directory organization or other appropriate mechanisms | `.claude/rules/` with `paths` |

These details describe documented behavior as checked on 29 November 2026, not a promise that every older client or integration behaves identically.

### Sharing instructions across agents

A practical approach is to maintain shared engineering requirements in `AGENTS.md` and avoid copying the same content into multiple files. On compatible Claude Code installations, a repository containing only `AGENTS.md` may need no additional file.

Where direct loading is unavailable, or a `CLAUDE.md` is needed for Claude-specific instructions, the official Claude documentation supports an import:

```markdown
@AGENTS.md

## Claude Code

Use plan mode for changes that affect public API contracts.
```

This is an illustrative `CLAUDE.md` next to the shared file. The plan-mode line is an example team preference, not a universal recommendation. Do not assume one root import also imports every nested instruction file.

For a cross-package task, a useful prompt is:

> Before editing, identify the packages affected by this task and read the applicable root and local instruction files. Follow their architecture and verification requirements. Flag conflicting instructions before making an irreversible decision.

To troubleshoot, check the actual working directory and agent version, ask which instructions are loaded, and inspect the relevant files yourself. Claude Code provides `/memory` for inspecting loaded instructions, with version-dependent support for showing directly loaded AGENTS.md files. A model's summary is useful but is not conclusive evidence that it received or followed every instruction.

## Writing effective instructions

A common mistake is asking an agent to analyze the entire repository and generate a comprehensive AGENTS.md. The result may be a large document describing directory structure, dependencies and general software engineering principles that the agent already understands or can discover cheaply.

| Low-value instruction | More useful project-specific instruction |
| --- | --- |
| Use clean code. | Reuse existing shared UI primitives before adding new ones. |
| Follow best practices. | Do not manually edit generated SDK files. |
| This project uses TypeScript. | Regenerate the SDK after changing the OpenAPI contract. |
| Write high-quality tests. | Run checks for affected consumers after changing shared packages. |

The right-hand examples are valuable only if they reflect real project decisions. They are not a generic checklist to copy into every repository.

For each proposed instruction, ask: if this line were removed, would the agent be materially more likely to make a wrong decision or waste time discovering something important?

Use clear conditions and actions. Explain rationale where it resolves ambiguity, and keep rules scoped to the work they actually affect. Avoid requiring expensive exploration or broad test runs for every trivial change. Detailed architectural documentation can remain in normal project docs; reference it when a task genuinely needs it rather than loading all of it into every session.

## What the research says

Persistent context files are widely used, but there is no established universal improvement in task correctness. The studies discussed in the learning session measure different things.

| Study | Reported finding |
| --- | --- |
| [Gloaguen et al., Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988v3) (February 2026; revised September 2026) | No general improvement in success rate; mean inference cost rose by more than 20%. The initial February version reported a tendency toward lower success. |
| [Lulla et al., On the Impact of AGENTS.md Files](https://arxiv.org/abs/2601.20404) (January 2026; revised March 2026) | Across 124 PRs in 10 repositories, median execution time was 28.64% lower and output tokens 16.58% lower with instructions, with similar completion behavior. |
| [Khatri, Do Context Files Help Coding Agents?](https://arxiv.org/abs/2607.27250) (July 2026) | Across 288 runs on 17 tasks in three repositories, the tested injection strategies did not measurably improve correctness. |

These are published study results, not experiments conducted for this handbook. The first study's later revisions clarify the earlier finding: repository overviews offered little benefit, while instructions remain useful for specifying unusual project practices. The second study focuses on efficiency, not proof of a general correctness gain. The third study has a limited task sample and does not establish that instructions never matter.

The findings are compatible with a distinction between communicating a project decision and improving a model's implementation ability. If a model does not know that an SDK must be regenerated, a rule can supply that fact. If it cannot correctly design a complex pagination algorithm, additional repository instructions may not solve the problem.

There is also a cost to supplying instructions that are irrelevant to a task: they occupy context, may encourage unnecessary exploration and can distract from the actual goal. Treat instruction design as an engineering intervention to evaluate, not an automatic quality upgrade.

## Instructions are not enforcement

Consider this rule:

```markdown
Never deploy to production.
```

It tells the model what not to do. It does not technically revoke access to a deployment tool.

| Mechanism | Role |
| --- | --- |
| `AGENTS.md` / `CLAUDE.md` | Communicate expected behavior. |
| Linter / architecture check | Detect violations of machine-checkable conventions. |
| Automated tests | Check selected properties of system behavior. |
| Sandbox and permissions | Restrict accessible resources and actions. |
| CI and branch protection | Enforce configured integration gates. |

If an agent must never access a production database, do not provide it with production credentials or an unrestricted network path. A Markdown rule can reinforce the policy but cannot replace the technical boundary.

The same principle applies to generated SDK files, API contract compatibility and dependency direction. If a rule can be reliably enforced with a script or an existing CI check, prefer that enforcement and use the instruction to tell the agent how to satisfy it.

Instruction files are also part of the repository's trust surface. Review changes to them as carefully as changes to other development configuration. Do not put secrets in them or blindly trust instructions introduced by an untrusted branch.

## Maintaining instructions through a feedback loop

Start small and let the file evolve with actual engineering experience.

1. Give the agent a normal task.
2. Review its implementation and identify a recurring or consequential mistake.
3. Determine whether missing project knowledge caused the mistake.
4. If it did, write a short, reusable and appropriately scoped instruction.
5. Commit and review the change through Git.
6. Check whether subsequent relevant tasks improve, and remove rules that become obsolete or cause unnecessary work.

Three examples illustrate when this is appropriate:

- The agent repeatedly creates custom components rather than reusing the shared library. A persistent architectural instruction is a good candidate.
- The agent once introduces a subtle pagination bug. Better tests or a clearer task specification are more likely to help than a generic permanent rule.
- The agent changes OpenAPI but forgets to regenerate the SDK. Add the project-specific workflow instruction, and consider a CI check if the invariant can be verified automatically.

Not every failure deserves a new instruction. Diagnose whether the problem was missing knowledge, an ambiguous task, a capability limitation, unavailable tools or insufficient verification.

For an optional lightweight evaluation, compare a few representative tasks with and without a proposed rule, keeping the agent, starting state and task prompt as similar as practical. Inspect architecture compliance, diff quality, test results, time and unnecessary work. This is a suggested evaluation method, not an experiment already performed. Avoid judging a general rule from a single stochastic run.

## Choosing the right mechanism

Use persistent repository instructions for stable project-wide or locally scoped agreements. Keep one-off acceptance criteria in the task prompt or specification. Keep detailed explanations in project documentation. Consider reusable skills for specialized procedures that are relevant only to certain tasks. Use executable tooling for hard constraints and repeatable verification.

If a small repository follows ordinary conventions and an agent can easily discover everything it needs, a very short instruction file — or no file at all — may be sufficient. A large monorepo may benefit from layered instructions, but complexity is justified only when it resolves real ambiguity.

The human engineer remains responsible for deciding architecture, approving exceptions and defining acceptable risk. The agent can apply those decisions, propose improvements and execute checks, but should not silently redefine the project's working agreements.

The central takeaway: **treat repository instructions as versioned engineering agreements, not as a universal programming system prompt. Keep them short, specific, scoped, current and backed by actual verification.**

## Sources / Further reading

Official documentation checked on 29 November 2026:

- [AGENTS.md — open format for guiding coding agents](https://agents.md/)
- [OpenAI — Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Anthropic — How Claude remembers your project](https://code.claude.com/docs/en/memory)

Research:

- Gloaguen et al., [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988v3). First submitted 12 February 2026; revision 3 dated 29 September 2026. The original result discussed in the session is in [version 1](https://arxiv.org/abs/2602.11988v1).
- Lulla et al., [On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents](https://arxiv.org/abs/2601.20404). Submitted 28 January 2026; revised 30 March 2026.
- Khatri, [Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real Repositories](https://arxiv.org/abs/2607.27250). Submitted 28 July 2026.

Coverage note: the session focused on the mental model, useful content, research evidence and enforcement boundaries. Detailed monorepo discovery was introduced but not explored through follow-up experiments; the discovery summary above is based on the official documentation, not a local agent test.
