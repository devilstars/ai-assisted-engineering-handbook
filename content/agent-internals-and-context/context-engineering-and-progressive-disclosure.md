---
title: "Context Engineering and Progressive Disclosure"
tags:
  - ai-engineering
  - context-engineering
  - progressive-disclosure
  - coding-agents
  - agent-skills
last_verified: 2026-12-01
---

# Context Engineering and Progressive Disclosure

[Learning roadmap](../../ROADMAP.md)

Context engineering is the practice of designing the information environment in which an AI agent makes decisions and performs work. Progressive disclosure is a technique within context engineering: give the agent sufficient information initially, then make additional knowledge discoverable and load it when it becomes relevant.

This matters because a coding agent can have access to an entire repository without actually knowing the constraints governing the code it is about to change. Conversely, giving it every available document can obscure the few rules that matter. The engineering goal is not maximum context or minimum context, but **the right information at the right moment, with a reliable way to obtain it**.

[Anthropic's Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (September 2025) describes context engineering as a broader discipline than prompt engineering, including the selection and maintenance of information presented to a model during agentic execution.

## The mental model

Prompt engineering asks how to formulate the task and instructions. Context engineering also asks what the agent needs to know, where that knowledge lives, how it is retrieved, and how it remains useful as the task progresses. The two overlap: a prompt can itself specify a context retrieval strategy.

Think of onboarding a senior developer. Before fixing a small bug, the developer does not need to read every architectural decision, deployment procedure and component specification. They need essential project rules, a map of the system, and a way to find the relevant details. Coding agents benefit from a similar arrangement, although their ability to recognize missing knowledge is less reliable and their active context is bounded.

Distinguish three things:

| Concept | Meaning |
| --- | --- |
| Available information | Everything the agent can access through files, tools and external sources. |
| Context window | The bounded token capacity of a model invocation, subject to the model and harness's budgeting rules. |
| Active context | The information actually presented to the model for its current step, including instructions, relevant conversation history and tool results. |

A repository containing a million lines of code does not automatically place those lines in the context window. The agent sees selected files, search results and other material supplied by its harness. A large repository is therefore not inherently a context problem. The selection, relevance and interpretation of information are what matter.

## One task, two approaches

Consider an illustrative monorepo containing a Symfony API, a Nuxt application, a TypeScript SDK and shared UI components. The request is:

> Add pagination to the content library. Preserve existing API compatibility and follow project conventions.

### Before: context stuffing

Suppose the root `AGENTS.md` contains detailed instructions for every application, database migration policies, authentication, deployment, mobile development, SDK generation, UI conventions and infrastructure.

The agent receives all of this even when the task is a small CSS fix. For the pagination task, API contracts and SDK integration are useful, but much of the remaining information is irrelevant. It can consume attention and tokens, obscure important rules, or suggest unnecessary changes.

### After: progressive disclosure

Instead, provide a compact repository guide with global constraints and explicit routes to more specific knowledge.

```markdown
# Repository guide

## Project structure

- apps/api — Symfony backend
- apps/frontend — Nuxt application
- packages/sdk — TypeScript API client
- packages/ui — Shared UI components

## Global constraints

- Preserve backward compatibility.
- Do not modify generated SDK files manually.
- Do not introduce unrelated changes.

## Task-specific context

- API changes: docs/api-contracts.md
- SDK changes: docs/sdk-workflow.md
- UI changes: docs/ui-conventions.md
- Database changes: docs/migrations.md
- Deployment: docs/deployment.md

Read the relevant documentation before modifying
or reviewing the corresponding part of the system.
```

The agent starts with the task, repository map and global constraints. It reads the API contract and existing pagination implementation before changing the backend. If the public contract changes, it reads the SDK workflow and affected consumer code. When implementing the UI, it loads the relevant frontend conventions and components. During verification, it examines tests, the diff and actual execution results.

Deployment, SSO and migration documentation remain available, but are not loaded unless the work actually touches those concerns.

The task and model have not changed. Neither has the amount of knowledge available. What changed is the **architecture of information delivery**.

This is an illustrative design, not an experiment conducted on a real project or a guarantee that an agent will follow every link.

## Why a larger context window is not enough

A context window measures capacity, not how reliably a model uses every piece of information within it. Managing context therefore involves two different problems:

- **Capacity management:** keep the input and accumulated session history within the available budget.
- **Quality management:** select information that is relevant, current, authoritative and useful for the next decision.

The paper [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/) (Liu et al., 2024) demonstrated that retrieval performance on the tested models could depend on where relevant information appeared in the input. Information in the middle was sometimes harder to use than information near the beginning or end. This is historical evidence of a limitation, not a measured performance curve for current Codex or Claude models.

Chroma's [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot) (2025) investigated input length, semantic similarity and distracting information. Its experiments show that adding distractors can impair performance and that different distractors have different effects. These are controlled long-context experiments, not direct measurements of success on arbitrary software engineering tasks.

Consider a repository with two pagination contracts: a legacy API using offset pagination and a new API using cursor pagination. An agent given both documents without clear applicability may choose the wrong contract even though the correct information is present. Better context means identifying which contract applies to which endpoint, not merely adding another document.

Larger context windows can reduce pressure on capacity, but they do not automatically resolve ambiguity, conflicting instructions, irrelevant information or outdated documentation.

## Designing layers of context

Progressive disclosure is more than splitting a long Markdown file into smaller files. The agent needs to discover that knowledge exists, recognize when it applies, locate it and understand its authority.

The following four-layer model is a practical design heuristic, not an official industry standard.

| Layer | Purpose | Typical artifacts |
| --- | --- | --- |
| 0 — Always-on context | Essential constraints and orientation. | Root AGENTS.md or CLAUDE.md, project map. |
| 1 — Discovery | Identify available knowledge and its applicability. | Documentation index, links, skill metadata. |
| 2 — Task-specific context | Provide the rules or procedure for the task. | Functional specifications, scoped instructions, SKILL.md. |
| 3 — Detailed evidence | Establish actual behavior and implementation details. | Source code, schemas, tests, diffs, logs. |

These are logical layers rather than a mandatory sequence of tool calls. An agent may inspect source code early, revisit a specification later, or move between layers repeatedly.

### Layer 0: what must not be missed

Global invariants belong in reliably supplied instructions rather than a reference the agent might never discover.

```markdown
- Never bypass tenant isolation.
- Do not edit generated SDK files manually.
- Preserve public API compatibility.
```

Keep these rules short and actionable. Where violations would be unacceptable, enforce the constraint through architecture, tests, static checks or CI. Natural-language instructions are not enforcement mechanisms.

### Layer 1: make knowledge discoverable

A document index should communicate when a source is needed, not simply list filenames.

```markdown
For changes affecting API contracts, read
`docs/api-contracts.md` before implementation.

For shared UI component changes, read
`docs/ui-conventions.md` before modifying the component.
```

Discoverability is the ability to locate relevant knowledge. A document can exist and still be effectively invisible to an agent that does not know to search for it.

### Layer 2: provide task-specific knowledge

For example, the API contract reference might contain:

```markdown
New collection endpoints use cursor pagination.
Existing offset-based endpoints must remain backward compatible.
Regenerate the SDK after modifying the OpenAPI contract.
```

These rules are important for API work but need not occupy every frontend-only session. The examples describe hypothetical project conventions, not universal Symfony requirements.

### Layer 3: inspect evidence

The agent reads the actual Symfony provider, existing pagination implementation, OpenAPI schema and integration tests. This establishes how the system behaves and how the documented rules apply.

Do not treat code and documentation as interchangeable. Code and tests provide evidence of current behavior; a specification may define intended behavior that the current implementation fails to satisfy. If these conflict, the agent should surface the discrepancy rather than silently choose whichever source it encountered last.

## Agent Skills: a concrete implementation

The [Agent Skills specification](https://agentskills.io/specification) formalizes progressive disclosure through three levels:

| Level | Content | Loading strategy |
| --- | --- | --- |
| Metadata | Skill name and description. | Available during skill discovery. |
| Instructions | Full SKILL.md. | Loaded when the skill is activated. |
| Resources | Supporting references, scripts and assets. | Accessed as needed. |

The specification recommends roughly 100 tokens for metadata, keeping instructions under approximately 5,000 tokens and the main `SKILL.md` under 500 lines. These are design recommendations, not universal hard runtime limits.

Anthropic's [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) (October 2025) and OpenAI's [Build skills](https://learn.chatgpt.com/docs/build-skills) describe this general pattern. Codex and Claude Code support skills, but exact discovery, activation and instruction-loading behavior depends on the product and configuration. Do not assume that an arbitrary linked Markdown file is automatically loaded.

### Example: an API contract review skill

```text
api-contract-review/
├── SKILL.md
└── references/
    ├── compatibility.md
    ├── pagination.md
    └── error-responses.md
```

An illustrative `SKILL.md`:

```markdown
---
name: api-contract-review
description: Review Symfony API and OpenAPI changes for backward
  compatibility, pagination, error responses and SDK integration.
---

# API contract review

1. Inspect the proposed API changes.
2. Identify affected consumers.
3. Check compatibility with existing clients.
4. Report findings with supporting evidence.

## Additional references

- Breaking changes: [compatibility](references/compatibility.md)
- Collection endpoints: [pagination](references/pagination.md)
- Error handling: [error responses](references/error-responses.md)
```

When asked to review pagination changes, an agent can discover this skill through its description, load the review procedure and then read the compatibility and pagination references. It may not need the error-handling reference unless response errors are affected. It then inspects the actual diff, API contracts, consumers and tests.

The reference files are hypothetical project artifacts; no installation or external files are required to understand this example.

### Metadata is an interface to knowledge

Compare these descriptions:

```yaml
description: Helps with backend development.
```

```yaml
description: Review Symfony API and OpenAPI changes for backward
  compatibility, pagination, error responses and SDK integration.
```

The second is more useful because it tells the agent what the skill does and when it applies. This is analogous to naming a function or designing an interface: good metadata helps a caller choose the right capability without reading its implementation.

However, skill activation is not a guarantee of correct execution. A description can be missed, a reference can go unread, or the agent can misunderstand the task. Explicitly request the relevant skill or source when its use is essential.

## Retrieval and the unknown-unknowns problem

Progressive disclosure relies on a retrieval mechanism. An agent might search repository files, follow documentation links, inspect symbols or use a retrieval system such as RAG (retrieval-augmented generation). RAG retrieves relevant material from an indexed collection; agentic search lets the agent decide which searches or file reads to perform. These can coexist. For an ordinary coding repository, a clear index and native file-search tools may be sufficient.

Just-in-time context means retrieving information near the point at which it becomes useful, rather than loading it all at the beginning. It is not necessarily a particular tool or framework.

The difficult part is that an agent cannot always recognize what it does not know. A generic instruction to read relevant documentation delegates both discovering the requirement and deciding whether it matters. For a critical rule, that delegation may be too risky.

A practical distinction is between optional discovery and mandatory retrieval. If the task changes a public API, explicitly require reading its contract and inspecting affected consumers. If it only changes a visual label, allow the agent to decide whether additional UI documentation is necessary.

An example task instruction for Codex or Claude Code:

```text
Add pagination to the content library while preserving existing
client compatibility.

Before changing the API, read docs/api-contracts.md and inspect
existing collection endpoints and their integration tests.
If the OpenAPI contract changes, consult docs/sdk-workflow.md.

Report any conflict between the specification and current behavior.
Verify the affected contract and consumer behavior with relevant tests.
```

This specifies information dependencies and expected evidence without dictating individual class names, file edits or implementation steps. The engineer retains authority over compatibility requirements and architectural trade-offs; the agent can investigate and implement within those boundaries.

## Context stuffing versus context starvation

The opposite of context stuffing is context starvation: insufficient information to make a sound decision. Both can occur even when the repository contains excellent documentation.

| Too little context | Too much or poorly organized context |
| --- | --- |
| Missing project constraints. | Irrelevant or conflicting instructions. |
| Incorrect assumptions about current behavior. | Confusion between legacy and current conventions. |
| Repeated investigation of known information. | Unnecessary reading and tool calls. |
| Missed references and compatibility risks. | Greater distraction and token consumption. |

Progressive disclosure is a way to manage this trade-off, not a guarantee that the smallest input wins. Retrieval itself has a cost: tool calls, latency, attention, maintenance and the possibility that useful information is missed. Sometimes supplying a short relevant document directly is simpler and more reliable than building a retrieval hierarchy.

## Context across a long session

Progressive disclosure controls when new material enters the context. It does not automatically remove information already read. A long implementation session can accumulate obsolete plans, test failures that have since been fixed, duplicate file contents and tool output.

Related techniques address different problems:

- **Compaction:** summarize earlier context to retain useful state while reducing its size.
- **Pruning:** selectively remove unnecessary material where the harness supports it.
- **Isolation:** give a separate agent or session a focused context, for example for independent review.

These are complementary to progressive disclosure. Important decisions and verified evidence should remain recoverable outside ephemeral session history when needed. A separate reviewer can receive the task, governing contracts and current diff without inheriting every abandoned implementation idea.

## Choosing the right project artifact

| Information | Preferred location or mechanism |
| --- | --- |
| Global architectural invariant | AGENTS.md / CLAUDE.md, backed by enforcement where possible. |
| Rule specific to a module | Scoped instructions supported by the agent harness. |
| Repeatable procedure | Skill. |
| Detailed architectural knowledge | Reference documentation. |
| Requirements of one task | Task specification or prompt contract. |
| Actual system behavior | Source code, schemas and tests. |
| Machine-checkable constraint | Tests, linter, CI or an appropriate hook. |
| Temporary task decision | Session context or task notes. |

This is a recommended allocation, not a universal directory convention. In particular, AGENTS.md and CLAUDE.md loading and scoping are harness-specific. A reference link is not equivalent to an automatically supplied instruction. Check the behavior of your chosen agent before depending on it.

A small Symfony project with short, consistent instructions may not need skills, a deep document tree or a retrieval service. Start with a clear guide and add layers when repeated tasks, incompatible domain rules or growing documentation justify them. Avoid turning documentation navigation into a second application the team has to maintain.

## What the empirical evidence establishes

Two studies discussed in the session are particularly relevant to repository context files.

[Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) (Gloaguen et al., February 2026) reports that automatically generated repository context files can reduce task success, whereas developer-authored instructions show more favorable but limited effects in the tested conditions.

[Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real Repositories](https://aclanthology.org/2026.realm-1.5/) (Prakhar Khatri, REALM 2026) was discussed as a comparison involving Codex and Claude Code, with no measurable change in correctness attributable to the tested context-file strategies. The session reported 17 tasks across three repositories and 288 evaluated runs. Many failures concerned implementation or design rather than missing repository knowledge.

The studies are limited to their tasks, agents and tested context strategies. They do not compare every possible progressive-disclosure design and cannot establish that context files always help or never help. Their practical implication is that documentation should solve an identifiable information problem rather than be generated indiscriminately.

If the agent does not know the project's authorization model, improved context may help. If it already knows that model but cannot implement the required access checks correctly, more documentation may not help. Context engineering improves the information conditions for reasoning; it does not replace reasoning, implementation ability or verification.

## Evaluating your own context design

An optional small experiment is to compare the same representative task using the existing repository guide and a more selective guide. Use the same model, comparable settings and equivalent starting state. Repeat runs when feasible because agent behavior is variable. Avoid comparing a difficult task under one configuration with an easy task under another.

Evaluate correctness first: acceptance tests, compatibility, security invariants, review findings and unnecessary changes. Also observe whether the agent discovers required documents, reads irrelevant material, makes repeated searches or needs corrective prompting. Token use, latency and tool calls are secondary measures: a cheaper incorrect solution is not an improvement.

When reviewing failures, distinguish missing or inaccessible context from ignored instructions, ambiguous requirements, incorrect reasoning and inadequate verification. Each requires a different remedy. Do not respond to every failure by making AGENTS.md longer.

The central decision is which knowledge must be supplied reliably, which knowledge can be discovered on demand, and which constraints must be enforced independently of the model. Good context architecture makes those boundaries explicit.

## Sources / Further reading

Sources below are carried over from the learning session of December 1, 2026. Product documentation is evolving; the note does not claim a fresh independent verification of every tool capability at export time.

- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), September 29, 2025 — context selection, just-in-time retrieval and long-running agent context.
- Anthropic, [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills), October 2025 — progressive disclosure in skills.
- [Agent Skills Specification](https://agentskills.io/specification), living specification — metadata, instructions and resources; recommendations rather than universal runtime limits.
- OpenAI, [Build skills](https://learn.chatgpt.com/docs/build-skills), living product documentation — skills in OpenAI tooling.
- Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/), 2024 — historical evidence on information position and long-context retrieval.
- Chroma, [Context Rot: How Increasing Input Tokens Impacts LLM Performance](https://www.trychroma.com/research/context-rot), 2025 — context length, distractors and semantic similarity.
- Gloaguen et al., [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988), February 2026 — empirical evaluation of repository-level context files.
- Prakhar Khatri, [Do Context Files Help Coding Agents? A Two-Agent Ablation Study on Real Repositories](https://aclanthology.org/2026.realm-1.5/), REALM 2026 — a limited comparison of context-file strategies.

The four-layer model and project examples are teaching heuristics and illustrative scenarios, not findings from an executed repository experiment.
