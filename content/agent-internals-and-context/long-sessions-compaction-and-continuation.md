---
title: "Long Sessions, Compaction and Continuation"
tags:
  - ai-engineering
  - context-management
  - coding-agents
  - session-management
last_verified: 2026-11-29
---

# Long Sessions, Compaction and Continuation

[Learning roadmap](../../ROADMAP.md)

Compaction is the process of reducing an AI agent's accumulated working context into a smaller representation that allows it to continue working. Continuation is the act of carrying on with a task using previously preserved state, whether by resuming a session or handing the work to a new one.

These mechanisms matter because the lifetime of a coding session is not the same as the amount of information available to the model at any given moment. You can work with Codex or Claude Code for eight hours without the model being able to see every detail from the beginning of those eight hours.

The engineering challenge is not simply keeping a conversation alive. It is ensuring that important requirements, decisions and unfinished work survive changes to the agent's context.

## How context grows during a long session

Imagine implementing a content library across a Symfony API, a shared SDK and a Nuxt frontend. The agent reads a specification, explores the repository, implements the backend, runs tests, fixes failures, regenerates the SDK and starts working on the frontend.

Each of these activities can contribute to the working context. It is not just the conversation between you and the agent: file contents, command output, test results, tool calls and intermediate implementation details can also occupy space. The agent's harness determines which material is actually included in each model request.

By the time the agent reaches the frontend, much of its context might concern obsolete versions of backend files, errors that have already been fixed, or approaches that were considered and rejected. That information was useful earlier, but keeping all of it indefinitely is expensive and eventually becomes impractical.

This is where compaction helps. Instead of carrying the entire accumulated working context forward, the agent replaces some of it with a smaller representation and makes room for further work.

## What compaction actually does

A useful mental model is:

```text
Before compaction
  Original requirements
  Repository exploration
  Intermediate implementations
  Failed tests and debugging output
  Decisions and fixes
  Recent messages

                 |
                 v

After compaction
  Compact representation of earlier work
  Retained context
  Space for subsequent work
```

For example, a compact representation of the backend phase might convey the following information:

```markdown
Task: Implement the Content Library module.

Completed:
- Symfony API endpoints implemented.
- Database migration created.
- Backend tests passing.
- SDK regenerated from OpenAPI.

Decisions:
- Use cursor-based pagination.
- Keep existing authorization policies.
- Do not expose draft content to regular users.

Next step:
- Implement the Nuxt frontend using the SDK.
```

This is an illustrative example, not an actual captured compaction output. The internal representation does not have to be human-readable Markdown. For example, the [OpenAI Responses API compaction mechanism](https://platform.openai.com/docs/guides/conversation-state) supports an opaque encrypted compaction item that can carry state into subsequent requests. An API mechanism illustrates the concept but does not establish that every Codex client uses precisely the same implementation.

### Compaction is not a ZIP archive

A ZIP archive can reconstruct the original data without loss. Compaction should not be treated as having that property. It is closer to lossy compression: useful information is retained in a more economical form, but not every original detail is guaranteed to survive.

An architectural decision may survive while the reasoning behind it disappears. A test result may be summarized as “tests passed” without preserving exactly which scenarios were tested. An important qualification may become an overly broad statement.

The saved transcript and the model's working context are different things. A message may still exist in the session history even though it is no longer supplied to the model verbatim.

## Three kinds of state

Distinguishing these three layers makes session management much easier.

| State | What it contains | Why it matters |
| --- | --- | --- |
| Active context | Information supplied to the model for its current inference | Compaction changes this layer. It is finite and selective. |
| Session history | Saved conversation and interaction records, subject to the client's persistence behavior | History may support resumption, but its existence does not mean all of it is visible to the model. |
| Persistent project state | Files, Git commits, specifications, tests, documentation and saved decisions | This provides a way to reconstruct the task independently of the original conversation. |

Compaction does not itself undo changes already written to the repository. The agent can reread source files, inspect a diff or rerun tests to recover relevant facts. Unsaved information that exists only in the conversation is much less dependable.

A related distinction is between the model's context window and the session's lifetime. A session may continue across multiple context windows and compactions. Resuming it does not magically expand the model's context window.

## Compaction, resume, fresh sessions and handoffs

These are related but different operations.

| Operation | Meaning |
| --- | --- |
| Compaction | Continue the current session using a reduced representation of earlier context. |
| Resume | Reopen a previously saved session and continue from its retained state. |
| Fresh session | Start a new conversation without inheriting the previous conversation's active context. Project instructions and other configured context may still be loaded. |
| Handoff | Explicitly transfer enough task state for another session or agent to continue the work. |

For example, closing Claude Code in the evening and launching `claude --continue` the next morning is resumption. It is not a restoration of every original message into a fresh context window. The [Claude Code sessions documentation](https://code.claude.com/docs/en/sessions) explains how previously compacted sessions resume using the retained compacted state and subsequent messages rather than replaying the replaced messages into the active context.

A handoff is different because it makes the transfer explicit. A fresh Codex or Claude Code session can continue from the same repository and a short progress note even when it has no access to the original conversation.

## What can go wrong after compaction

Consider a security requirement stated early in a session:

> Library entries must never be visible to users from another organization, even when accessed directly by ID.

After several rounds of implementation and debugging, a compacted representation might instead say:

> Implemented authorization for Library endpoints.

These statements are not equivalent. The first is a precise security invariant: a property that must remain true across the implementation. The second is merely a general report about work already done.

If the agent subsequently introduces another endpoint, it might not remember the direct-ID access restriction. This is an illustrative failure mode, not an observed incident in a real project.

| Information | What can be lost |
| --- | --- |
| Requirements | Qualifiers, edge cases and security invariants |
| Architectural decisions | The rationale behind the selected approach |
| Rejected approaches | Why they failed or were unsuitable |
| Acceptance criteria | Individual scenarios that still need verification |
| Test results | Which tests were run, on which state, and what they established |
| Temporary constraints | Limits on scope or changes that were only communicated in chat |

The solution is not to preserve every piece of old tool output. It is to make high-value information recoverable from durable project artifacts.

For the authorization example, retain the exact invariant in the specification and, where practical, encode it in a regression test. A test that proves a user cannot retrieve another organization's entry by ID is stronger evidence than a compacted message saying authorization was implemented.

## Working with Codex and Claude Code

Both agents support automatic compaction and session-management operations. The following commands were covered using their official documentation during the learning session on November 29, 2026. They are client-specific and may change; consult the linked command references for your installed version.

| Action | Codex CLI | Claude Code |
| --- | --- | --- |
| Inspect context or session status | `/status` | `/context` |
| Request compaction | `/compact` | `/compact` |
| Resume a previous session | `/resume` | `/resume` |
| Start a fresh conversation | `/new` | `/clear` |
| Branch the conversation | `/fork` | `/branch` |

See the [Codex CLI slash command reference](https://developers.openai.com/codex/cli/slash-commands) and the [Claude Code context window documentation](https://code.claude.com/docs/en/context-window).

### Guiding compaction

Claude Code supports an optional focus instruction when requesting compaction. For example:

```text
/compact Preserve architectural decisions, acceptance criteria, known issues, and test results.
```

This gives the compaction process a useful priority. It does not guarantee verbatim preservation of every detail, and it is not a substitute for saving critical requirements elsewhere.

Claude Code also documents how project instructions such as the root `CLAUDE.md` are reloaded following compaction. See its [context window documentation](https://code.claude.com/docs/en/context-window). Stable project rules belong in project-level instructions; task-specific acceptance criteria normally belong in the task specification or tests. Do not turn a global instruction file into a log of every debugging session.

### Checking context usage

Context inspection is useful when a session has accumulated a large amount of investigation or debugging output. However, a context percentage is only a signal. It does not tell you whether the retained information is correct, useful or sufficient.

There is no universal threshold at 50%, 70% or 90% at which every session should be reset. The logical boundary of the work and the quality of the current context matter more than an arbitrary percentage.

## Making the task independent of the session

The most useful principle is that the session should be replaceable, while the task state should be recoverable.

For a normal feature, existing engineering artifacts are often enough:

- The specification or issue describes the goal, constraints and acceptance criteria.
- Git history and the working tree show what has changed.
- Tests provide repeatable evidence about behavior.
- A short progress note captures unresolved questions or decisions that cannot be recovered easily from code.

Not every task needs a new progress file. A small bug fix may be fully described by its issue, diff and regression test. A multi-stage change involving a backend, SDK and frontend may benefit from a short handoff note at a natural boundary.

For example, an optional instruction before ending a substantial implementation session is:

```text
Prepare a short handoff for a new agent. Refer to the existing specification
and repository rather than duplicating them. Record completed work, important
decisions and their rationale, remaining acceptance criteria, known failures,
and the next useful action. Distinguish verified test results from assumptions.
```

This is a suggested workflow, not a command or experiment executed during the session. The handoff should complement the repository, not become a competing source of truth. A receiving agent should inspect the current working tree and rerun relevant checks when the evidence is stale or incomplete.

## When to keep a session and when to reset it

| Situation | Reasonable choice |
| --- | --- |
| The agent is making coherent progress on one task | Continue the session. |
| Old tool output is consuming context, but the current approach is sound | Allow or request compaction. |
| Work needs to resume the next morning | Resume the saved session and check the current project state. |
| Backend implementation is complete and a separate frontend phase begins | Consider a fresh session with the specification and relevant handoff. |
| The agent repeatedly pursues a wrong approach | Correct the task framing and consider a fresh session. |
| An unrelated task begins | Start a fresh session. |
| An independent code review is needed | Use a fresh session with the requirements and diff. |

Keeping a session avoids unnecessary rediscovery. The agent may retain useful reasoning and knowledge about the current implementation that would otherwise have to be reconstructed. Compaction is often enough for coherent ongoing work.

A fresh session can remove stale assumptions, irrelevant debugging history and the tendency to continue an unsuccessful approach. It also costs time and tokens to reread files and reconstruct decisions. A new session is not automatically more capable, nor does it fix an ambiguous specification.

Independent review is a particularly useful case for a fresh context: give the reviewing agent the requirements and actual changes rather than the implementing agent's narrative of why its solution is correct. This can reduce anchoring on the previous reasoning, though it cannot guarantee an independent or accurate result.

## What research on long-running agents tells us

Anthropic's [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), published November 26, 2025, describes difficulties with agents working across multiple context windows. Agents could leave functionality partly implemented, lose track of progress or prematurely declare work complete despite automatic compaction. The researchers used Git history and progress artifacts to help later sessions reconstruct the task.

The follow-up engineering report, [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps), published March 24, 2026, explores context resets and structured handoffs as alternatives to relying exclusively on compaction. The session's research takeaway was that a fresh context can help in some experimental settings, at the cost of rediscovery and additional orchestration.

These are findings from particular experimental agent harnesses, not universal proof that resets outperform compaction in everyday software development. No controlled experiments were executed as part of this learning session. For a developer using interactive coding agents, the transferable lesson is to preserve task state in ordinary engineering artifacts rather than assume conversation continuity is sufficient.

## The practical test

Imagine that your current agent loses its entire conversation history. Could another agent, given the repository, specification and tests, correctly determine what has been completed and what to do next?

If so, the work is reasonably resilient to compaction, session resets and switching between Codex and Claude Code. If not, important task state is probably trapped in the conversation.

The human engineer remains responsible for deciding which constraints are important enough to preserve, where the source of truth belongs, and whether the evidence is sufficient to move to the next stage. Summarizing progress, inspecting the repository and rerunning checks can be delegated to the agent; determining that a critical requirement has truly been satisfied should depend on evidence rather than its recollection.

## Sources / Further reading

The official documentation and engineering reports below were used in the learning session on November 29, 2026. Tool-specific commands should be checked again when upgrading clients.

- OpenAI — [Codex CLI slash commands](https://developers.openai.com/codex/cli/slash-commands). Living documentation; session verification date: November 29, 2026.
- OpenAI — [Conversation state and compaction](https://platform.openai.com/docs/guides/conversation-state). Living API documentation; session verification date: November 29, 2026.
- Anthropic — [Claude Code context window](https://code.claude.com/docs/en/context-window). Living documentation; session verification date: November 29, 2026.
- Anthropic — [Claude Code sessions](https://code.claude.com/docs/en/sessions). Living documentation; session verification date: November 29, 2026.
- Anthropic — [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents). November 26, 2025.
- Anthropic — [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps). March 24, 2026.
