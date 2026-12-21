---
title: "Git Snapshots and Diffs"
tags:
  - ai-engineering
  - git
  - code-review
  - coding-agents
last_verified: 2026-11-28
---

# Git Snapshots and Diffs

[Learning roadmap](../../ROADMAP.md)

A Git snapshot is a recorded state of the tracked project at a particular point in time. A diff describes the difference between two states. Together, they let you establish what existed before an AI coding agent started working, inspect what changed, and decide whether to accept or discard the result.

When you write code yourself, you usually know what you changed and why. When Codex or Claude Code works autonomously, edits files, runs commands and revises its own implementation, you no longer have the same direct awareness. Git provides an independent way to inspect the result instead of relying exclusively on the agent's summary.

## Establishing a baseline

Imagine a monorepo containing a Symfony backend, a TypeScript SDK, a Nuxt frontend and a shared UI library. You ask an agent to add pagination to a content library endpoint and integrate it into the frontend.

The agent returns a plausible summary: pagination implemented, SDK updated, frontend integrated, tests passing. But suppose it also modified the shared API client, updated a dependency, deleted an existing test and changed a reusable component. Those changes might be justified, but they deserve inspection.

If you already had uncommitted changes before the agent started, the final `git diff HEAD` combines your work with the agent's work. Git does not know who authored each uncommitted edit. Asking the agent to undo its changes may therefore put your own work at risk.

A **baseline** is the known starting state against which subsequent changes are evaluated. With a clean working tree, the current commit is usually sufficient:

```bash
git status --short
git rev-parse HEAD
```

The first command checks for outstanding changes; the second identifies the current commit. Recording its hash gives you a stable comparison point even if HEAD later moves.

```text
Baseline A ── agent edits and verification ── Result B
     │                                           │
     └────────────── diff A → B ─────────────────┘
```

Provided nobody else modifies the same working tree during execution, the resulting differences can be attributed to the agent's task and the tools it ran. They are not necessarily all intentional changes.

There is no need for an empty commit or a separate snapshot system before every task. If the repository is clean, a suitable snapshot already exists. If it is dirty, recording the HEAD hash does not preserve the uncommitted work. Consider a local commit of the intended existing changes, or an isolated Git worktree if the agent can work from a committed starting point. A separate worktree does not automatically inherit dirty changes from the original one.

## How Git represents snapshots

Git's logical model is a series of snapshots, not a chain of patches that must be replayed to reconstruct each version.

Consider three commits:

| File | Commit A | Commit B | Commit C |
|---|---|---|---|
| `Controller.php` | v1 | v2 | v2 |
| `User.php` | v1 | v1 | v1 |
| `Page.vue` | v1 | v1 | v2 |

Commit B changes the controller; commit C changes the Vue component. Each commit represents a complete tracked state, while unchanged content can be reused rather than stored again as a separate copy.

Three Git object types are central to this model:

| Object | Purpose |
|---|---|
| Blob | Stores file contents. |
| Tree | Records directory entries, names, modes and references to objects. |
| Commit | References a root tree, parent commit(s) where applicable, and commit metadata. |

The [Pro Git chapter on Git objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) explains this representation. Git can also use delta compression in [packfiles](https://git-scm.com/book/en/v2/Git-Internals-Packfiles) to save storage space. That physical optimization does not change the logical snapshot model.

### A diff is not an execution log

An agent might rewrite a controller ten times, try three implementations and abandon two. Comparing the starting and final states shows the net change, not every intermediate edit.

For example, if an agent temporarily disables authorization, runs the application and restores authorization, the final diff will not reveal that temporary change. Git is valuable for reviewing the resulting code, but it is not a substitute for command logs, permissions or sandboxing.

## Understanding which states a diff compares

Git has three relevant states in a normal local workflow:

- **HEAD**: normally the currently checked-out commit.
- **Index (staging area)**: the tracked state prepared for the next ordinary commit.
- **Working tree**: the files currently present on disk.

```text
HEAD ─────────── Index ─────────── Working tree
     diff --staged       diff
  └────────────── diff HEAD ───────────────┘
```

| Command | Comparison or purpose |
|---|---|
| `git status --short` | Summarizes staged, unstaged and untracked changes (subject to Git's status settings). |
| `git diff` | Index versus working tree: unstaged tracked changes. |
| `git diff --staged` | HEAD versus index: staged changes. |
| `git diff HEAD` | HEAD versus working tree: net staged and unstaged changes to tracked content. |
| `git diff A B` | Committed snapshot A versus committed snapshot B. |

See the official [git diff documentation](https://git-scm.com/docs/git-diff) and [git status documentation](https://git-scm.com/docs/git-status).

### Example: staging can hide changes from a normal diff

Suppose a Symfony endpoint originally uses a page size of 20. The agent changes it to 50, stages the file with `git add`, then changes it again to 100.

| State | Value |
|---|---:|
| HEAD | 20 |
| Index | 50 |
| Working tree | 100 |

The following are illustrative excerpts, not captured command output.

`git diff` compares the index to the working tree:

```diff
- $pageSize = 50;
+ $pageSize = 100;
```

`git diff --staged` compares HEAD to the index:

```diff
- $pageSize = 20;
+ $pageSize = 50;
```

`git diff HEAD` compares HEAD to the working tree:

```diff
- $pageSize = 20;
+ $pageSize = 100;
```

If you run an ordinary `git commit` without staging again, the committed value will be 50, not 100.

This matters when an agent stages files on its own. Reviewing only `git diff` can miss staged changes entirely. Conversely, `git diff HEAD` shows the net working-tree result, not necessarily the exact contents of the next commit. If the agent has made commits, HEAD may no longer represent the original baseline either.

### Untracked files are another blind spot

Suppose the agent creates `tests/ContentLibraryTest.php` but never stages it. Its contents will not appear in `git diff` or `git diff HEAD`.

Use a combination of commands for an initial review:

```bash
git status --short
git diff HEAD --stat
git diff HEAD
```

Status reveals outstanding paths, including new untracked files under normal settings. The diff statistics show the scale of tracked changes, and the full diff shows their contents. Inspect new untracked files separately. If you want status to enumerate individual untracked files rather than summarize new directories, use `git status --short --untracked-files=all`.

Ignored files are another boundary: ordinary status and diff commands do not enumerate every change to ignored content. Git is not a general filesystem monitoring tool.

## A lightweight workflow for coding agents

For routine implementation tasks, a simple Git workflow is usually enough:

1. Inspect the working tree before starting. Identify any existing work and decide how to preserve it.
2. Establish the baseline. If the working tree is clean, record the current commit hash.
3. Give the agent the task and let it investigate, implement and verify the solution.
4. Inspect the final status, diff statistics, full diff and new files. If HEAD moved, compare against the recorded baseline rather than assuming HEAD is unchanged.
5. Decide whether to accept the implementation, request corrections or discard it.
6. Stage and commit the accepted result according to the team's usual workflow.

If the agent created commits during the task, compare the original baseline against the new commit to inspect committed changes, and against the working tree to include any remaining tracked edits. For example, replacing `BASELINE_HASH` with the recorded hash:

```bash
git diff BASELINE_HASH HEAD
git diff BASELINE_HASH
```

These comparisons still require checking untracked files separately. The commands are read-only inspections; they do not restore or modify the working tree.

Git also provides a foundation for recovery, but restoration deserves particular care when work is mixed. A baseline is not permission to run a destructive reset or delete untracked files. Preserve unrelated work and choose the recovery scope deliberately.

### Instructions for an agent

A short section in `AGENTS.md` or `CLAUDE.md` can establish a consistent change-management policy:

```markdown
## Git and change management

- Inspect the Git working tree before making changes.
- Preserve existing user changes. Do not revert or overwrite unrelated work.
- Keep changes focused on the requested task.
- Do not stage, commit, push, or rewrite Git history unless explicitly requested.
- Before finishing, inspect the resulting diff and check for new untracked files.
- Report unexpected changes, affected components, and verification results.
```

These instructions define expected behavior without prescribing the implementation. The agent still decides which files need to change.

The restriction on staging and committing is a workflow choice, not a universal rule. In an autonomous workflow built around small, meaningful commits, you may explicitly allow commits while retaining control over pushing and history rewriting.

Instructions alone are not an enforcement mechanism. Use permissions and sandboxing where an action must be technically restricted.

## Git diffs versus built-in agent checkpoints

Coding agents offer their own review and recovery features. These overlap with Git but serve different purposes.

### Codex: reviewing changes

Codex provides Git-based review capabilities, including `/review` with options for uncommitted changes, a commit or changes relative to a base branch. A Git-based review can include existing user changes, not just edits made by Codex. Establish the intended comparison scope before treating its findings as a review of one agent's work.

See [Codex code review documentation](https://learn.chatgpt.com/docs/code-review). Exact interfaces and availability can vary by client and version.

### Claude Code: checkpointing and rewind

Claude Code provides automatic checkpoints and a `/rewind` interface for restoring tracked code changes, conversation state or both. It is useful when you want to back out of an unsuccessful implementation attempt without necessarily creating a Git commit at every step.

Checkpointing is not a complete backup. Changes made through shell commands rather than tracked editing tools, as well as changes made externally, may not be captured. Consult the current documentation for the scope of restoration, including limitations involving subagents.

See [Claude Code checkpointing](https://code.claude.com/docs/en/checkpointing).

| Property | Git snapshot | Agent checkpoint |
|---|---|---|
| Durable project history | Yes, when retained in Git history | Tool-dependent, often limited |
| Sharing through normal Git workflows | Yes | Not generally |
| Code restoration | Saved tracked state | Changes captured by the checkpoint mechanism |
| Conversation restoration | No | Supported by some agents |
| Independence from the coding agent | Yes | No |

Treat built-in checkpoints as convenient local undo mechanisms and Git as the independent foundation for versioning and review. The product features discussed here were assessed from documentation, not tested in local clients during the learning session.

## What a repository snapshot cannot restore

Consider an agent that also performs one or more of these actions during implementation:

- Changes rows in a local database.
- Installs a global npm package.
- Modifies an ignored `.env.local` file.
- Sends a request to an external API.
- Starts a background process.

Restoring a Git commit will not automatically undo any of those effects. A snapshot of the repository is not a snapshot of the entire execution environment.

If a task can affect external state, consider the relevant safeguards separately: isolated environments, appropriate permissions, database backups or disposable test data, and execution logs. A clean diff is not evidence that no external side effects occurred.

## Using diffs as engineering evidence

There are three complementary sources of information when an agent finishes a task:

| Evidence | Question answered |
|---|---|
| Agent report | What does the agent say it did and why? |
| Git diff | What actually changed between the selected code states? |
| Tests and verification | Which properties of the implementation were checked? |

None replaces the others. A convincing summary is not proof of implementation. A diff is not proof of correctness. Passing tests are only evidence about the behavior those tests cover.

A practical review should also consider impact, not just the number of lines changed. A small modification to a shared Nuxt component or common API client may affect many consumers, while a larger change inside an isolated module may have a much smaller impact. Reviewing the surrounding code and affected contracts can therefore be necessary even when the diff itself is short.

The human engineering decision remains whether the implementation meets the requirement, preserves important existing behavior, and introduces an acceptable amount of risk. An agent can collect and explain evidence, but the diff gives the reviewer an independent basis for challenging that explanation.

## When additional snapshot machinery is unnecessary

For a small, isolated task on a clean branch, the existing commit, normal status and diff commands, and appropriate tests are usually enough. Creating a dedicated checkpoint framework, skill or commit before every minor edit adds ceremony without necessarily improving control.

Additional isolation becomes more useful when the working tree already contains valuable changes, multiple agents are working concurrently, the implementation is experimental, or the task may have significant side effects. Git worktrees, agent checkpoints and environment isolation address different parts of that problem; they are not interchangeable.

## Scope and further study

The session established the mental model of snapshots, baseline selection, staging-aware diffs, untracked files, lightweight agent workflows and the distinction between Git and agent checkpoints. The code scenarios are illustrative; no repository experiment was executed.

Detailed branch comparison and merge-base semantics, systematic diff-based review by a second agent, and safe rollback strategies were identified as follow-up topics but were not explored in depth. They should not be confused with completed coverage of those subjects.

## Sources / Further reading

The learning session reported checking the relevant documentation on 2026-11-28. The following are ordinary links to those sources or directly related official Git reference pages. Product documentation is continuously updated; check the applicable client version before relying on a specific interface.

- [Pro Git — Git Internals: Git Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) — snapshot representation and object relationships.
- [Pro Git — Git Internals: Packfiles](https://git-scm.com/book/en/v2/Git-Internals-Packfiles) — delta compression and physical storage.
- [Git — git diff](https://git-scm.com/docs/git-diff) — comparison endpoints and command semantics.
- [Git — git status](https://git-scm.com/docs/git-status) — staged, unstaged and untracked file reporting.
- [OpenAI — Codex code review](https://learn.chatgpt.com/docs/code-review) — review scopes and workflow.
- [Anthropic — Claude Code checkpointing](https://code.claude.com/docs/en/checkpointing) — rewind behavior and limitations.

This note uses general Git concepts and documented agent behavior.
