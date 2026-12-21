---
title: "Prompting versus Context"
tags:
  - ai-engineering
  - prompt-engineering
  - context-engineering
  - coding-agents
last_verified: 2026-11-30
---

# Prompting versus Context

[Learning roadmap](../../ROADMAP.md)

Prompt engineering** is the practice of designing instructions and requests so that a model produces the desired result. **Context engineering** is the broader practice of managing the information available to a model when it makes decisions, including how that information is selected, retrieved, organized and maintained during a task.

The distinction matters because a coding agent can misunderstand a perfectly clear instruction when it lacks the relevant business rules, architectural decisions or evidence about the current state of the application. Rewriting the instruction is not necessarily the solution. Sometimes the missing piece belongs in a specification, a test, a repository instruction file or a tool result.

A useful mental model is:

- **Prompting:** Have I explained what the agent should do?
- **Context engineering:** Does the agent have what it needs to do it correctly?

These are complementary approaches, not alternatives. Anthropic describes prompting as part of the broader discipline of context engineering in [Effective context engineering for AI agents (2025)](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents). The terminology is an engineering framework rather than a universal formal standard.

## One task, three approaches

Consider an illustrative monorepo containing a Symfony API, a Nuxt application and a shared TypeScript SDK. We need to add an operation for archiving an item in a content library. The following examples are hypothetical; they are not results of an executed experiment.

### 1. A basic prompt

```text
Implement an API endpoint for archiving library items.
```

A capable coding agent can explore the repository and may implement this successfully if existing patterns and requirements are sufficiently clear. However, it still needs to determine what archiving means, how authorization works, what API conventions apply and whether consumers of the API need changes.

Some answers may be discoverable in the code. Others may be missing altogether. The agent might fill those gaps with plausible but incorrect assumptions.

### 2. A more detailed prompt

```text
Implement an API endpoint for archiving library items.

Follow existing architecture and coding conventions.
Use the existing authorization mechanism.
Do not physically delete items.
Ensure backward compatibility.
Add functional tests.
Update the OpenAPI specification.
Do not modify unrelated code.
```

This is better prompting. The objective and several constraints are clearer. But important questions remain:

- Should archived items appear in search results?
- What happens to existing references to an archived item?
- Who is authorized to archive items?
- Is there an existing operation with equivalent semantics elsewhere in the backend?

The first three questions may require business decisions. The last can usually be delegated to the agent as repository investigation. A well-written prompt cannot establish requirements that nobody has decided.

### 3. A context-oriented approach

Suppose the repository already contains these sources of information:

```text
monorepo/
├── AGENTS.md
├── docs/
│   ├── library-spec.md
│   ├── architecture.md
│   └── openapi.yaml
├── backend/
├── frontend/
└── sdk/
```

The functional specification defines the behavior of archiving. The architecture document describes application boundaries. OpenAPI defines the API contract. Repository instructions describe recurring engineering rules. Existing code and tests provide examples and evidence.

The task can now be expressed differently:

```text
Implement library item archiving according to
docs/library-spec.md.

Inspect existing archive operations in the backend
and reuse established patterns where appropriate.

Keep the implementation scoped to the backend
and API contract. Verify the acceptance criteria
with functional tests.

Report any unresolved requirements before making
business-level assumptions.
```

The prompt identifies the goal, the authoritative source of requirements, the scope and the expected verification. It delegates the investigation and implementation details without delegating unspecified product decisions.

The backend-only scope is an illustrative engineering decision, not a general rule: SDK or frontend updates may be necessary in a real project and can be handled explicitly in a subsequent task.

The advantage is not simply a shorter prompt. The project becomes less dependent on every developer remembering to include every relevant rule in every request. Requirements can be reviewed and updated independently of the conversation, and the same sources can support implementation, review and future changes.

## What the model actually sees

Three related terms are worth distinguishing:

| Term | Meaning |
| --- | --- |
| Prompt | Instructions or a request supplied to the model. In broader technical usage, it can also mean the assembled model input. |
| Context | Information supplied to the model for a particular invocation. |
| Context window | The bounded token capacity within which the model processes information; exact accounting depends on the model and system. |

In this note, *user prompt* means the task or message written by the developer, rather than the entire assembled input.

A coding agent's context can include system instructions, tool definitions, project instructions, the current user request, conversation history, retrieved source code and documentation, and results from commands, tests and other tools. The agent's harness — the software that manages model calls, tools and execution — decides how much of this information is supplied and when.

The [Claude Code documentation](https://code.claude.com/docs/en/how-claude-code-works) describes the context window as containing conversation history, file contents, command outputs and other instructions and resources. The exact composition and loading behavior vary between agents and versions; the following is a conceptual model, not an exact serialization format:

```text
System and tool instructions
Project instructions
Current user task
Relevant conversation history
Retrieved code and documentation
Tool results
              |
              v
        Model decision
```

### Available information is not active context

A repository might contain 10,000 files. An agent with permission to read all of them does not necessarily supply all their contents to the model.

| Information state | Example |
| --- | --- |
| Available | `architecture.md` exists and the agent can access it. |
| Retrieved | The agent has read the relevant parts of the file. |
| Active context | Those parts, or a representation of them, are included in the model's current input. |

A document can be available but never discovered. A document read earlier in a long session may no longer be present in full after context compaction. Even information present in the input is not guaranteed to be used correctly.

This is why writing good documentation is necessary but not always sufficient. The agent also needs a reasonable way to discover it, recognize its authority and retrieve the relevant parts at the right moment.

## Context changes throughout an agent loop

A coding agent does more than generate a single answer. It repeatedly selects actions, calls tools, observes their results and decides what to do next.

```text
Initial context + task
          |
          v
    Model decision <---------+
          |                  |
          v                  |
     Tool action             |
          |                  |
          v                  |
     Tool result             |
          |                  |
          v                  |
    Updated context ---------+
```

For the archive endpoint, the agent might first read the functional specification, then inspect an existing authorization policy and a similar operation. It implements the endpoint and runs functional tests. A failing test provides new information, which informs the next edit and verification attempt.

The developer has not sent another message, but the model's context has changed substantially.

This connects context engineering with feedback loops: **the evidence produced by a verification step becomes context for the next decision.** A useful test failure is therefore more than a signal that something went wrong; it can also help the agent determine what to repair.

The human engineer remains responsible for defining the desired behavior and appropriate verification. An agent can run tests and investigate failures, but passing tests cannot establish correctness against a requirement that was never specified or tested.

## Why more context is not always better

It is tempting to provide the model with the entire architecture documentation, all source files, all team conventions and all previous conversations. This avoids some retrieval problems, but introduces others.

Long inputs consume context capacity and can increase processing cost or latency, depending on the system. Irrelevant or outdated material can distract from the task or introduce conflicting instructions. Long-running sessions may require compaction, which can lose details.

The paper [Lost in the Middle: How Language Models Use Long Contexts (2024)](https://aclanthology.org/2024.tacl-1.9/) demonstrated that, in several evaluated long-context tasks, model performance depended on where relevant information appeared. Performance was often better when the relevant material appeared near the beginning or end rather than in the middle.

This is empirical evidence that having information somewhere in a context does not guarantee effective use of it. It is not a measurement of current Codex or Claude Code models, nor proof that every modern model has the same performance curve.

A good context is sufficiently complete for the task, relevant, current, discoverable and internally consistent. Maximizing the number of tokens is not the objective.

### Retrieval and progressive disclosure

A practical alternative to supplying everything upfront is to provide a small set of stable instructions and pointers to relevant sources, allowing the agent to read additional information when needed. This is often called progressive disclosure or just-in-time retrieval; Anthropic discusses the latter in its [context engineering article](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents).

For example, the root repository instructions can identify the architecture document and location of functional specifications without embedding their entire contents. A task involving authorization can explicitly direct the agent to the relevant policy and tests. The agent can discover related implementation files using repository search.

Retrieval is not automatically reliable: the agent may overlook a file or select the wrong source. For consequential requirements, explicitly identify the authoritative document and ask the agent to verify the relevant behavior. The right balance depends on the cost of missing information versus the cost of supplying irrelevant material.

Detailed retrieval strategies and context lifecycle management are separate topics for further study; they were introduced but not explored experimentally in this session.

## Where information should live

The following is a practical division of responsibility, not a mandatory repository layout or formal standard.

| Information | Typical home |
| --- | --- |
| Current objective, scope and task-specific constraints | User prompt or task description |
| Stable repository conventions and recurring instructions | `AGENTS.md` or `CLAUDE.md` |
| Product behavior and business rules | Functional specification |
| Architectural boundaries and rationale | Architecture documentation or ADRs (architecture decision records) |
| API interface and schemas | OpenAPI contract |
| Existing implementation patterns | Source code and relevant examples |
| Expected behavior and completion criteria | Acceptance criteria and tests |
| Reusable workflow instructions | Skill |
| Current implementation and runtime state | Git diff, logs, test and tool results |
| Information outside the repository | MCP or other authorized retrieval tools |

MCP (Model Context Protocol) is one way of connecting an agent to external resources and tools. It is not required for context engineering, and it does not mean that all external data is automatically supplied to the model.

### Persistent repository instructions

An illustrative `AGENTS.md` could contain:

```markdown
# Repository guidelines

- Follow existing architectural boundaries.
- Treat docs/openapi.yaml as the API contract.
- Do not introduce new dependencies without approval.
- Verify authorization for new API operations.
- Run relevant tests before completing a task.

## Documentation

- Architecture: docs/architecture.md
- Functional specifications: docs/specs/
```

Codex supports automatic discovery of `AGENTS.md` instructions and directory-specific guidance; see [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Claude Code uses `CLAUDE.md` for persistent project guidance; see [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works). These mechanisms have different loading rules, so do not assume the filenames or hierarchy are interchangeable.

Stable instructions belong here because they apply across tasks. Detailed product behavior belongs in the relevant specification instead of being copied into every repository instruction file. Pointers help make that information discoverable without automatically loading every detail into every session.

Project instructions are not enforcement mechanisms. Telling an agent not to modify a resource is different from denying write access to it. Use permissions, sandboxing and appropriate review gates when a restriction must be enforced independently of model behavior.

### Applying this to a monorepo and team workflow

In a Symfony/Nuxt monorepo, a shared component library may have design and accessibility conventions different from those of backend modules. Keep common rules at the shared level and place relevant local rules close to their area of responsibility, using the instruction-loading mechanism supported by the agent.

For a change affecting several applications, make the contract and architectural boundaries discoverable. Specify which layer is in scope and how the outcome will be verified. For review, give the reviewing agent access to the relevant specification and diff rather than relying solely on the implementing agent's summary.

The general principle is to maintain a shared, reviewable information environment that different developers and agents can use. The concrete structure should follow actual project needs rather than introducing artifacts simply because a tool supports them.

## Diagnose the failure before rewriting the prompt

When an agent produces incorrect code, the problem may lie in its instructions, its access to evidence or its reasoning. These require different interventions.

| Observed problem | Possible intervention |
| --- | --- |
| The agent misunderstood the objective | Clarify the task prompt. |
| A business rule was absent | Resolve the requirement and update the specification. |
| The agent missed an existing service | Improve discovery or point it to relevant examples. |
| The agent repeatedly ignores project conventions | Review persistent instructions, conflicts and enforcement mechanisms. |
| The agent does not know how to verify the result | Provide acceptance criteria, tests or verification instructions. |
| A previously accepted decision was lost | Record the decision in a durable project artifact and make it discoverable. |
| The agent had the right information but reasoned incorrectly | Consider task decomposition, targeted verification or a more capable model. |

These are diagnostic hypotheses, not guaranteed explanations. A failure can have several causes. For example, an agent that ignores an authorization rule may never have retrieved it, may have received conflicting instructions, or may simply have made a reasoning error.

Inspect the evidence before changing the workflow. Did the agent read the relevant specification? Did it use the existing authorization mechanism? Does the diff match the intended scope? Do the tests actually cover the business rule? A stronger model can help with reasoning, but cannot reliably infer an undecided business requirement.

An optional small exercise is to compare two similar tasks in an existing non-sensitive repository: one with only a task prompt, and one with explicit pointers to relevant requirements and verification. Inspect the resulting diffs, assumptions and tests. Keep the model and other conditions as similar as practical. A single comparison is useful for local learning, not proof of a universal performance improvement.

## When context engineering is excessive

A typo fix, local rename or straightforward unit test rarely needs a new specification, skill or external tool integration. A clear request and the surrounding code may be enough.

The investment becomes more valuable when tasks involve complex business rules, multiple applications, long-running work, recurring mistakes, cross-team conventions or expensive verification failures.

Much of the necessary infrastructure may already exist: a well-organized repository, maintained specifications, architecture decisions, clear API contracts and reliable tests. Context engineering often means making these existing engineering artifacts accessible and useful to agents, rather than building a new system around them.

## The shift in engineering thinking

A prompt-oriented approach optimizes individual requests: how can I explain this particular task better?

A context-oriented approach also optimizes the surrounding process: how can I organize information so that agents and developers can repeatedly make well-founded decisions?

Both matter. A clear prompt still establishes intent, priorities and scope. A good context environment makes that intent actionable without requiring the developer to manually restate the entire system each time.

The transferable lesson is to treat agent instructions, relevant project knowledge and verification evidence as distinct but connected inputs. Delegate discovery and implementation when appropriate, retain ownership of business and architectural decisions, and improve the information environment when failures reveal missing or inaccessible knowledge.

## Sources / Further reading

Public sources referenced in the learning session, with the session's reported verification date of 2026-11-30:

- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), 2025. Definitions, context selection and dynamic retrieval.
- OpenAI, [Codex Best Practices](https://learn.chatgpt.com/guides/best-practices). Practical guidance for coding-agent workflows; evolving documentation.
- OpenAI, [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Repository instruction discovery and scope; evolving documentation.
- Anthropic, [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works). Agent operation and context composition; evolving documentation.
- Nelson F. Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/), Transactions of the Association for Computational Linguistics, 2024. Experimental evidence on the use of information in long contexts.

This note uses independently described engineering concepts. No coding-agent experiment was executed during the session, and no comparative performance claims about current models are made. The product documentation links and verification date are carried forward from the session, not independently rechecked during note creation.
