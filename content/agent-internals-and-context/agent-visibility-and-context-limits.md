---
title: "Agent visibility and context limits"
tags:
  - ai-engineering
  - coding-agents
  - context-engineering
  - context-window
last_verified: 2026-11-29
---

# Agent visibility and context limits

[Learning roadmap](../../ROADMAP.md)

**Agent visibility** is the information a coding agent can obtain from its environment. **Context limits** are the restrictions on how much information its model can process at once and how effectively it can use that information.

These concepts matter because an agent can produce correct-looking code while missing an architectural decision, an API contract, or a compatibility requirement. Choosing a stronger model does not necessarily solve this problem: the model may simply lack the information needed to make the right decision.

The central distinction is between information that exists, information the agent can access, information currently supplied to the model, and information the model actually uses successfully.

Managing these differences is part of **context engineering**. Unlike prompt engineering, which focuses mainly on instructions, context engineering also concerns the documents, tool results, history and other information supplied throughout an agent's work. See Anthropic's [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents).

## A concrete example: pagination across a monorepo

Imagine a repository with the following structure:

```text
project/
├── backend/          # Symfony API
├── frontend/         # Nuxt application
├── ui-components/    # Shared components
├── sdk/              # TypeScript SDK
└── docs/
    ├── architecture.md
    └── openapi.yaml
```

The initial instruction is:

```text
Add pagination to the Content Library.
```

The agent might find the list component in the frontend and implement client-side pagination. The code compiles, the tests pass, and the interface looks correct. However, the project might require server-side pagination and mandate that the frontend communicate with the API through the SDK.

The implementation is locally plausible but architecturally wrong. Perhaps the agent never inspected the relevant contract or documentation.

A better instruction is:

```text
Add pagination to the Content Library.
Before implementing, inspect the existing pagination conventions,
the OpenAPI contract, the SDK integration and the architecture documentation.
Reuse existing patterns.
```

This does not prescribe classes, variable names, files to modify or a specific algorithm. Instead, it directs the agent toward the evidence it needs before making decisions. That is a useful way to retain agent autonomy while improving engineering control.

This and the other scenarios in this note are illustrative, not results from an executed experiment or observations of a real employer's repository.

## Four levels of visibility

| Level | Meaning | Example |
| --- | --- | --- |
| Information exists | A fact or requirement is known somewhere. | The team agreed on an authorization policy during a meeting. |
| Information is accessible | The agent has a way to retrieve it. | The policy is in a readable architecture document. |
| Information is in context | The relevant content has been supplied to the model for its current work. | The agent has read the policy. |
| Information is successfully used | The model recognizes its relevance and applies it correctly. | The implementation respects the authorization policy. |

These are different stages, not a guarantee that one leads to the next.

### Information that exists but is inaccessible

A decision may live in Slack, a ticket, a meeting or another developer's head. Unless it is provided to the agent or accessible through an authorized tool, the agent cannot reliably know it. It may infer a convention from existing code, but that inference is not the same as a confirmed requirement.

The appropriate solution is to record or supply the decision, not to keep increasing reasoning effort.

### Accessible does not mean loaded

Launching Codex or Claude Code at the root of a repository does not automatically put every file into the model's context. A document can be readable but remain unexamined. An agent may also have permission to read something without permission to modify it.

### Loaded does not mean understood

Even after a requirement has been read, the model can overlook it, misinterpret its scope, or fail to apply it. A test or review criterion is often more useful than repeating the same instruction several times.

## How an agent explores a codebase

A coding agent is more than a language model. Its surrounding software, often called the **agent harness**, manages interactions with tools, the working environment and the model.

The model can decide which information it needs, request a tool operation, receive the result, and use that result to decide what to do next.

```text
User task
    ↓
Model decides what it needs to know
    ↓
Tool call: search, read, Git, tests, etc.
    ↓
Tool result supplied to the model
    ↓
Model decides the next step
    ↳ repeat as necessary, then implement or answer
```

For example, to investigate a Symfony authorization bug, an agent might start with:

```bash
rg "IsGranted" src/
cat config/packages/security.yaml
```

It could then inspect the relevant controller, voter, entity and tests. The commands are examples, assuming those paths exist and the tools are installed. Each result helps narrow the investigation.

This explains how an agent can work on a repository containing millions of lines without loading the entire repository at once. It retrieves portions of the project as needed. It can still miss a dependency if its search strategy is incomplete.

### What is automatically available?

| Information source | Typical behavior |
| --- | --- |
| User request | Supplied to the model. |
| System and harness instructions | Supplied by the agent runtime. |
| `AGENTS.md` / `CLAUDE.md` | Applicable instructions are loaded according to product-specific discovery rules. |
| Source files, README, OpenAPI documents | Usually retrieved selectively; not all loaded by default. |
| Git history and diffs | Available through Git or related tools; not necessarily inspected. |
| Open IDE tabs and selections | Depends on the integration and settings. |
| Slack, tickets and external documents | Require suitable authorized access and retrieval. |
| Database contents and browser state | Require access to the actual runtime or appropriate tools. |
| Previous independent sessions | Full history is not guaranteed to be available automatically. |

The exact behavior depends on the client, version, workspace, permissions and configuration. A connected MCP (Model Context Protocol) server, for example, provides a way to access information; it does not mean all of that information is already in context.

### Source code visibility versus runtime visibility

Reading a Vue component does not establish how it renders in a real browser. Reading a Doctrine entity does not reveal the actual data in staging. Reading a configuration file does not prove that a running process uses that configuration.

If the task depends on runtime behavior, provide a safe way to inspect it or perform the relevant check yourself. Ask for evidence such as a test result, browser observation or relevant log rather than accepting a claim inferred solely from source code.

Do not grant broad production access merely to improve visibility. Use the least access necessary, prefer safe development environments, and avoid supplying secrets or unnecessary personal data.

## The context window

A **context window** is the bounded token capacity available to a model for a single inference request. Tokens are units of text or other encoded input; they are not equivalent to words, files or lines of code.

A long agent session consists of many inference requests. The harness decides how to assemble the working context for each request. The visible chat transcript and the actual model input are not necessarily identical.

The budget can include system instructions, tool definitions, project guidance, conversation history, retrieved code and documentation, command results and earlier assistant responses. Depending on the model and client, capacity may also be reserved for output or internal processing.

Consider this hypothetical 200,000-token window:

| Category | Illustrative tokens |
| --- | ---: |
| System instructions and tools | 12,000 |
| Project instructions | 8,000 |
| Conversation history | 20,000 |
| Source code and documentation | 70,000 |
| Tool outputs and agent responses | 50,000 |
| Remaining nominal capacity | 40,000 |
| Total | 200,000 |

The figures are invented for explanation, not measured usage or a claim about a particular model. In this example, 80% of the nominal window is occupied. Actual usable capacity depends on the runtime and its reservations.

Three consequences follow:

- A new session need not start with an empty context: the harness and project guidance already consume space.
- Context can grow without another user message. A single task can trigger many searches, file reads and test runs.
- A repository larger than the context window is not automatically too large for an agent. The challenge is discovering and retaining the relevant portions.

### Context is not persistent memory

A rough analogy with ordinary software architecture helps:

| Agent concept | Approximate analogy |
| --- | --- |
| Context window | RAM or working memory |
| Repository | Filesystem |
| Project instruction files | Application configuration |
| Tool calls | I/O operations |
| Persistent notes or memory | Stored data that can be retrieved later |
| Context compaction | Condensing working state |

The analogy is deliberately imperfect. The model cannot independently address repository files like a process addressing RAM. It needs the harness and tools to retrieve information. Persistent storage also does not guarantee automatic retrieval.

## Why more context is not always better

A model's advertised context capacity tells us how much it can accept, not how reliably it will locate, interpret and apply every requirement in that input.

In [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/) (Liu et al., 2024), researchers tested multi-document question answering and key-value retrieval. In the evaluated models, performance was often better when the relevant information appeared near the beginning or end of the input than when it appeared in the middle.

This establishes that input position can affect performance. It does not establish the same degradation curve for every modern coding agent, nor a universal safe token threshold. The study was not an end-to-end Codex or Claude Code software engineering benchmark.

Useful terminology:

| Term | Meaning |
| --- | --- |
| Context degradation | Reduced task performance under certain longer or more difficult context conditions. |
| Context pollution | Accumulation of irrelevant, stale or conflicting information. |
| Context rot | Informal term for deteriorating usefulness as context grows. |
| Effective context | A practical description of information the model can use reliably for the task; not a universal fixed token limit. |

Imagine two agents implementing the same feature. One reads hundreds of files, lengthy logs and unrelated architecture documents. The other reads a handful of relevant contracts, analogous implementations and tests. The second agent may have a better working context despite consuming fewer tokens.

The reverse can also happen: an overly narrow investigation can omit important cross-module dependencies. The goal is not the smallest possible context at any cost. It is enough relevant, current information to support the decision, without unnecessary noise.

## Three strategies for directing an agent

Consider adding a date range filter to a Nuxt application using a shared component library.

### 1. Autonomous discovery

```text
Add a date range filter to the Library.
Follow existing project conventions.
```

This can be entirely appropriate for a localized change in a well-organized repository. The task is simple and the agent can discover nearby patterns without an elaborate prompt.

The risk is that the agent chooses the wrong investigation boundary. It may focus on the UI while missing an API or SDK constraint.

### 2. Load everything up front

```text
Before implementing, read the entire backend, frontend, SDK
and shared component library. Read all architecture documentation.
```

This is generally excessive for a small feature. It consumes time and context on unrelated material. Some of the early findings may no longer be available in full by the time implementation begins.

Broad investigation can still be justified when the actual task is an architecture audit or a cross-cutting migration. Even then, organize the investigation by subsystem rather than indiscriminately loading everything.

### 3. Directed discovery

```text
Add a date range filter to the Library.

Before implementing:
- Find existing date range filter patterns.
- Inspect the relevant shared components.
- Check the API contract and SDK support.
- Identify any compatibility constraints.

Reuse existing patterns. Report any missing or conflicting
requirements before making changes.
```

This is a useful middle ground for changes spanning several layers. The engineer defines the information boundaries and requirements; the agent explores the implementation options.

When a requirement is missing or ambiguous, the engineer remains responsible for the product or architectural decision. The agent can identify alternatives and explain the evidence, rather than silently inventing a requirement.

## Project instructions and monorepos

Project guidance makes important constraints discoverable across sessions. Codex uses `AGENTS.md`, while Claude Code supports `CLAUDE.md`. These are useful places for durable rules and pointers to authoritative documents, not substitutes for reading the relevant implementation.

For example, a short root instruction file could contain:

```markdown
## Architecture

- Frontend API access goes through the shared SDK.
- For API behavior changes, inspect docs/openapi.yaml.
- For shared component changes, inspect existing consumers
  and compatibility requirements.
- Report conflicts between the specification and implementation.
```

The example is a proposed project convention, not a built-in agent rule.

Codex's [AGENTS.md discovery documentation](https://developers.openai.com/codex/guides/agents-md) describes loading global guidance and project guidance along the path from the project root to the current working directory. More local instructions can refine broader ones. The documented default combined project-document limit, `project_doc_max_bytes`, is 32 KiB. This is a byte limit on automatically discovered guidance, not a model context-window limit.

In a monorepo, starting an agent at the root does not imply that every nested instruction file has been preloaded. Ensure that applicable module guidance is discovered when work crosses package boundaries. Check the current client documentation rather than assuming identical instruction discovery in every interface.

Keep project rules concise, accurate and easy to find. Put detailed specifications in their own documents and reference them when relevant. A large instruction file containing every historical decision can create its own context problem.

## Long sessions and context compaction

When a session grows large, agents may use **context compaction** to reduce the working history and make room for continued work. This can retain a condensed account of the goal, decisions and progress without retaining every earlier detail in its original form.

Compaction should not be confused with deleting repository files or rolling back code. The working tree can remain unchanged while the information available to the model changes. Nor should compaction be assumed to preserve every constraint or every previously read code fragment exactly.

For the same ongoing objective, compaction may be more convenient than restarting. For an unrelated task, a new session can avoid carrying over irrelevant assumptions. For important work spanning either boundary, maintain a short handoff with the goal, decisions, unresolved issues, relevant file paths and verification results. Re-read authoritative sources when exact details matter.

This is an introductory treatment only. Detailed product-specific compaction behavior, automatic thresholds, subagent context isolation and memory persistence were not explored in depth in the learning session.

## Inspecting context in Codex and Claude Code

| Action | Codex CLI | Claude Code |
| --- | --- | --- |
| Inspect session or context usage | `/status` | `/context` |
| Request compaction | `/compact` | `/compact` |
| Durable project guidance | `AGENTS.md` | `CLAUDE.md` |

See the [Codex CLI commands documentation](https://developers.openai.com/codex/cli/slash-commands) and [Claude Code context window documentation](https://code.claude.com/docs/en/context-window). These capabilities were checked against public documentation on 2026-11-29, not executed against a local installation. Exact interface details can vary by version.

Context usage indicators are diagnostic aids, not scores for the quality of the model's understanding. A low percentage does not prove the agent has read the right files; a high percentage does not by itself prove the current task is failing.

### Optional practical experiment

In an existing session, ask the agent:

```text
Do not modify any files.

Explain what project context you currently have.
Distinguish between:
- Instructions already loaded.
- Files you have actually inspected.
- Information inferred from the project structure.
- Information still unknown or inaccessible.

Support your claims with concrete evidence.
```

Then ask it to inspect one previously unread module and explain what changed in its understanding. Compare its response with visible tool calls and context indicators.

The self-report is not an exact dump of the model's input. It can be incomplete or mistaken, and even a tool trace proves only that a retrieval occurred, not that the model correctly understood or retained the result. This experiment was suggested, not performed.

## Diagnosing incorrect agent decisions

Before switching models or increasing reasoning effort, identify which stage failed.

| Failure | Appropriate response |
| --- | --- |
| Requirement was never recorded | Document or supply the requirement. |
| Information is inaccessible | Provide the minimum necessary authorized access or a relevant excerpt. |
| Information is accessible but was not discovered | Direct the agent toward the source or improve project guidance. |
| Information is outdated or contradictory | Resolve the conflict and establish the authoritative source. |
| Earlier details were lost or condensed during a long session | Re-read the relevant source or restore a concise handoff. |
| Model read the source but misunderstood it | Clarify the requirement; consider stronger reasoning if needed. |
| Model understood the requirement but violated it | Add acceptance criteria, tests and targeted review. |

For a cross-layer feature, ask the agent to explain which existing patterns and contracts informed its change. Review the diff and verify the behavior against those contracts. For a UI issue, verify runtime rendering rather than accepting compilation as sufficient evidence. For a code review, direct attention to relevant upstream contracts and downstream consumers, not only the modified lines.

A stronger model, a larger context window and higher reasoning effort address different problems. None guarantees access to missing information. Conversely, access to every relevant file does not guarantee sound reasoning or correct implementation.

## Key takeaways

- Repository access is not the same as repository knowledge.
- The current model context is not the entire environment or chat history.
- Context capacity is not a guarantee of effective context utilization.
- Direct the agent toward relevant evidence without prescribing unnecessary implementation details.
- Preserve important decisions in durable, discoverable artifacts and verify critical requirements with tests and review.
- Diagnose missing information before spending more on reasoning or a stronger model.

## Sources / Further reading

- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), 2025; rechecked 2026-11-29. Context selection, retrieval and long-running agent strategies.
- Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/), *Transactions of the Association for Computational Linguistics*, 12, 157–173 (2024). DOI: [10.1162/tacl_a_00638](https://doi.org/10.1162/tacl_a_00638). Study abstract and publication record rechecked 2026-11-29.
- Anthropic, [Explore the context window — Claude Code Docs](https://code.claude.com/docs/en/context-window), living documentation, checked 2026-11-29.
- OpenAI, [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md), living documentation, checked 2026-11-29.
- OpenAI, [Developer commands — Codex CLI](https://developers.openai.com/codex/cli/slash-commands), living documentation, checked 2026-11-29. The official command reference was used instead of relying only on the evolving source repository.

The note uses independently documented concepts. No quantitative performance threshold is assumed. The examples and recommendations are engineering illustrations, not measured comparisons of current agent models.
