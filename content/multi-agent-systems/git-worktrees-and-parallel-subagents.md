---
title: "Scaling to agent teams — Git worktrees and parallel subagents"
tags:
  - ai-engineering
  - multi-agent-development
  - git
  - worktrees
  - parallel-execution
last_verified: 2026-12-08
---

# Git worktrees and parallel subagents

[Learning roadmap](../../ROADMAP.md)

Git worktrees let you maintain multiple working copies of one Git repository without cloning its entire history again. Parallel subagents let an AI coding agent delegate independent tasks to workers with their own contexts. Together, these techniques make concurrent implementation possible without forcing agents to edit the same working directory.

The distinction matters: **subagents separate context and responsibility; worktrees separate working copies of code.** Neither automatically provides the other, and neither guarantees runtime or security isolation.

## Why this matters

Imagine a monorepo containing a Symfony API, a Nuxt frontend and a shared TypeScript SDK. A feature requires a new endpoint, a frontend component and integration tests. Assume the API contract has already been agreed upon.

With one coding agent, implementation can proceed sequentially: backend, frontend, tests. This is simple and often sufficient, but independent work waits for earlier tasks.

With three agents sharing one checkout, work can proceed concurrently, but each agent sees the same mutable files, HEAD and staging area. One agent might overwrite another's edit, stage unrelated changes through `git add .`, switch branches while another agent is working, or test against an incomplete implementation.

With three separate worktrees, each agent starts from the same agreed commit and can edit, stage, commit and test its own work independently, provided that the runtime resources used by its tests are also appropriately isolated. The coordinator then reviews and integrates the changes.

| Approach | Main advantage | Main drawback |
|---|---|---|
| One agent, one checkout | Low coordination overhead | Independent tasks may wait |
| Parallel agents, shared checkout | Fast parallel exploration | Concurrent writes can interfere |
| Parallel agents, separate worktrees | Independent changes and reviewable commits | Integration and setup overhead |

Worktrees move many conflicts from uncontrolled concurrent editing into an explicit Git integration process. They do not eliminate conflicts or make the architecture automatically consistent.

## How Git worktrees work

A normal clone has a main working tree. Additional linked worktrees have their own checked-out files and working state while using the same underlying Git repository. See the [Git worktree manual](https://git-scm.com/docs/git-worktree).

| Resource | Relationship between worktrees |
|---|---|
| Checked-out files and uncommitted edits | Separate |
| HEAD | Separate |
| Staging area (index) | Separate |
| Git object database and commit history | Shared |
| Branch and tag references | Shared, with exceptions for certain worktree-specific refs |
| Stash | Shared |
| Repository configuration | Shared by default; per-worktree configuration is possible |

A linked worktree commonly contains a small `.git` file pointing to administrative metadata in the original repository rather than its own independent object database.

Suppose the backend agent creates a commit. Other worktrees can immediately refer to that commit through Git without pushing or pulling. Their checked-out files do not change automatically, however. They must explicitly integrate or check out the relevant changes. Uncommitted backend edits do not appear in the frontend worktree.

Git normally refuses to check out the same named branch in two worktrees simultaneously. A branch is a shared mutable reference, so this safeguard prevents ambiguity about which checkout advances it. Different branches can start from the same commit, as can multiple detached-HEAD worktrees.

### Minimal manual workflow

From a repository with an agreed, committed starting point and a clean working state:

```bash
git worktree add -b agent/api ../wt-api HEAD
git worktree add -b agent/ui ../wt-ui HEAD
git worktree list
```

This creates two branches and two sibling directories, leaving the main checkout available. Open Claude Code or Codex independently in each directory.

Illustrative layout:

```text
workspace/
├── project/     # main checkout
├── wt-api/      # agent/api
└── wt-ui/       # agent/ui
```

Each worker can create commits on its branch. The integrator can inspect the differences from the agreed base, for example:

```bash
git diff main...agent/api
git diff main...agent/ui
```

Here, `main` is assumed to be the intended comparison branch; in a real workflow retain the original base SHA if the branch might advance.

After preserving the results, integrating or otherwise retaining the commits, and confirming the worktrees are clean and no longer needed:

```bash
git worktree remove ../wt-api
git worktree remove ../wt-ui
```

Removing a worktree does not delete its branch. Git normally refuses to remove a dirty worktree. Do not use force merely to bypass this protection. If an agent works in detached HEAD, retain important commits through a branch or another durable reference before cleanup.

For a disposable experiment without a named branch:

```bash
git worktree add --detach ../wt-experiment HEAD
```

These commands illustrate the documented Git mechanism; they were not executed as an experiment during the learning session.

## Three independent kinds of isolation

### Context isolation

Subagents have separate contexts. They can inspect different parts of a repository, investigate competing hypotheses or perform specialist reviews without filling the main conversation with every search result, stack trace and intermediate analysis.

Separate context does not imply private files. A subagent might start in the parent's directory and have access to the same mutable resources.

### Source-code isolation

A Git worktree gives each agent its own checkout, index and HEAD. This is particularly valuable for concurrent implementation and competing experimental changes.

It is not an access-control boundary. An agent with suitable filesystem permissions can still access neighboring directories or shared Git metadata. A global Git operation such as stash manipulation or repository configuration changes can affect other worktrees. Avoid unrestricted operations on shared references.

### Runtime isolation

Worktrees do not isolate databases, TCP ports, Docker daemons, Redis, external services or credentials.

For example, two Symfony agents can have different code checkouts but use the same MySQL database. If one runs a Doctrine migration while the other runs tests expecting the old schema, both can receive misleading results. Likewise two Nuxt servers can compete for the same port, or two agents can publish jobs to the same queue.

Depending on the task, use separate test databases, Redis namespaces, ports or Docker Compose projects. For stronger boundaries use an appropriate sandbox, container or virtual machine with controlled permissions and external access. Different Compose project names alone do not isolate explicitly shared volumes, external networks or fixed host ports.

A normal Git worktree starts with tracked content from the selected commit. It does not inherit arbitrary untracked or ignored files such as local environment configuration, dependency directories and build caches. Plan for the necessary setup, and avoid distributing production credentials simply because an agent needs a functioning test environment.

## Claude Code

Claude Code exposes several related mechanisms:

- **Subagents:** delegate bounded tasks with separate context.
- **Worktree isolation:** give a worker a separate checkout.
- **Agent teams:** coordinate separate Claude sessions that may communicate directly and share task coordination mechanisms.

By default a regular custom subagent does not necessarily have its own worktree. The [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents) describes the `isolation: worktree` frontmatter option and worktree-specific working-directory checks.

For example, a reusable project subagent could be defined in `.claude/agents/feature-implementer.md`:

```markdown
---
name: feature-implementer
description: Implements a bounded feature in an isolated worktree.
isolation: worktree
---

Implement only the assigned task.

Follow the accepted specification and project rules.
Escalate any required changes to shared contracts.

Run relevant tests and report:
- Implementation summary
- Test results and any checks not run
- Remaining risks
- Commit SHA
```

The frontmatter is documented configuration; the instructions in the body are an illustrative engineering recommendation. The worktree option does not replace runtime sandboxing.

[Agent teams](https://code.claude.com/docs/en/agent-teams) are designed for more involved collaboration, including direct communication and task coordination. As of December 8, 2026, the documentation describes them as experimental and disabled by default. The documented opt-in environment variable is `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`.

Do not assume enabling teams automatically gives every teammate a separate checkout. Anthropic explicitly advises assigning different files to different teammates to avoid overwrites. Ordinary subagents are usually sufficient when workers simply report findings to a coordinator. Teams become interesting when workers need ongoing discussion or self-coordination, at additional token and coordination cost.

## Codex

Codex supports [parallel subagent workflows](https://developers.openai.com/codex/multi-agent) and [managed worktrees](https://developers.openai.com/codex/app/worktrees). Treat these as distinct features.

A practical read-only review instruction:

> Review the current branch using three parallel subagents. Assign security risks, test gaps and architectural consistency to separate agents. Do not modify files. Wait for all agents, then consolidate findings with file references, evidence and uncertainty.

There is no need to create a worktree for each reviewer if they are inspecting the same stable revision and not generating conflicting artifacts.

The desktop client can create managed worktrees from a selected branch, normally using detached HEAD. This allows independent work without automatically creating a named branch for every task. Its handoff feature supports moving work between the local checkout and a managed worktree. The documentation also describes special handling of local changes and ignored files; these are client features, not properties of raw Git worktrees.

Do not assume that spawning multiple Codex subagents automatically allocates a distinct Git worktree to each. The inspected documentation describes orchestration and worktree management separately. For predictable local CLI behavior, manually create the worktrees and run independent sessions in the corresponding directories.

Capabilities and configuration vary across client versions. Consult the current documentation rather than assuming that features of the desktop client, CLI, cloud agent or API are interchangeable.

## Decompose before parallelizing

Consider a feature involving these tasks:

1. Change the OpenAPI contract.
2. Implement the Symfony endpoint.
3. Regenerate the TypeScript SDK.
4. Implement the Nuxt frontend.
5. Prepare integration tests.

Creating five simultaneous workers before the contract is agreed is risky. The backend might return a different response shape from the one expected by the SDK; the frontend might use incompatible types; tests might encode a third interpretation.

A better delivery sequence is:

- Agree on the contract and acceptance criteria first.
- Generate the SDK from that contract.
- Implement backend and frontend independently once their required interfaces are available. The frontend can use contract-aligned mocks while backend work continues.
- Prepare test scenarios in parallel from the agreed requirements.
- Integrate the results and execute the relevant combined verification.

The SDK and frontend are dependent tasks unless the required SDK interface already exists. A worktree does not change that dependency.

The general principle is to **reduce dependencies between tasks before increasing parallelism**. Specification-based delivery, narrow API surfaces and shared engineering artifacts establish the boundaries that make independent execution useful.

### File conflicts versus semantic conflicts

A worktree prevents two workers from directly overwriting each other's working files. Git can still report a merge conflict when their separate commits modify overlapping lines.

More importantly, a merge can succeed even when the resulting program is incorrect. For example, one worker changes an authorization policy while another modifies an endpoint based on the old policy. Their changes may touch different files and merge cleanly, yet violate a security invariant.

This is why parallel implementation must end with integration verification rather than merely successful Git merges.

## Coordination and evidence

A lightweight orchestration workflow is usually enough:

1. Establish the agreed specification and base commit.
2. Assign independent responsibilities and identify shared interfaces.
3. Decide who owns contract changes and integration.
4. Start writing agents in separate worktrees where appropriate.
5. Ask each worker to return its commit SHA, summary, test evidence and unresolved issues.
6. Review changes and integrate them into a controlled branch before merging through the normal PR process.
7. Run the relevant checks on the combined revision.

A coordinator should not interpret an agent's claim that tests passed as proof that the integrated result works. Evidence must identify the revision and the commands or checks used. Two green branches can produce a failing integrated build.

Example instruction for a writing worker:

> Implement the API behavior described in the agreed specification in your assigned worktree. Own only the backend portion. Do not independently change the public contract or unrelated modules. If the contract is insufficient, report the blocker. Run relevant checks, commit the result and return the commit SHA, verification evidence and remaining risks. Do not merge into the main branch.

Example instruction for an integrator:

> Review the worker commits against the agreed contract and base revision. Integrate compatible changes in a dedicated integration branch. Investigate conflicts instead of blindly accepting either side. Run combined backend, SDK and frontend checks, and report any unverified acceptance criteria before proposing a merge.

These are examples of responsibility and evidence boundaries, not tool-specific guarantees or a mandatory workflow. The human engineer remains responsible for architectural decisions, acceptable risk, permissions and final delivery policy.

## When to use worktrees

| Task | Recommendation |
|---|---|
| Read-only codebase exploration | Usually share a stable checkout |
| Architectural analysis | Usually no separate worktree |
| Independent read-only PR review | Usually no separate worktree |
| Test coverage analysis | Usually no separate worktree |
| Tests that mutate local artifacts | Separate worktree if interference is possible; isolate runtime resources too |
| Concurrent feature implementation | Separate worktrees recommended |
| Experimental refactoring | Separate worktree recommended |
| Competing implementations | Separate worktrees recommended |
| Small, tightly coupled change | Prefer one agent |

Both [OpenAI](https://developers.openai.com/codex/multi-agent) and [Anthropic](https://code.claude.com/docs/en/agent-teams) recommend starting with bounded, read-heavy work before expanding concurrent implementation.

Alternatives include sequential development, several read-only subagents with a single implementation agent, independent clones, or remote execution environments. A clone may provide separate repository metadata but does not automatically provide runtime or security isolation. A remote environment may offer stronger separation at the expense of environment setup and result transfer.

## Economics: faster execution is not necessarily faster delivery

Suppose three genuinely independent tasks take 20, 25 and 15 minutes.

Sequential execution takes 60 minutes. Ideal concurrent execution takes 25 minutes, but with ten minutes of setup, coordination, review and integration overhead it takes 35 minutes. That is a 25-minute saving, or roughly 1.71 times faster.

If overhead grows to 35 minutes, the parallel approach merely breaks even.

These figures are illustrative, not a measured benchmark. The simplified calculation assumes all three workers can run concurrently, their individual durations stay unchanged, and the overhead is on the critical path.

Distinguish elapsed wall-clock time, total agent effort and coordination overhead. More agents can reduce elapsed implementation time while increasing token consumption, disk usage, dependency installation, CPU contention and review workload.

For a team, measure time to a verified deliverable rather than time until agents announce completion. Parallel generation without matching verification capacity increases verification debt. It may reduce overall delivery throughput despite apparently higher implementation productivity.

## Common mistakes and practical safeguards

- **Confusing context isolation with filesystem isolation.** Verify where each agent actually writes.
- **Treating worktrees as security sandboxes.** Restrict permissions and external access separately.
- **Sharing one mutable runtime.** Separate databases, queues and ports where needed.
- **Starting dependent tasks simultaneously.** Agree on contracts first and sequence dependent work.
- **Ignoring shared Git metadata.** Avoid indiscriminate stash operations, branch resets or changes to repository configuration.
- **Relying on a clean merge as verification.** Run tests and quality gates on the integrated revision.
- **Deleting worktrees before preserving results.** Keep important commits reachable and check for uncommitted files.
- **Parallelizing every task.** Use a single agent when the work is small or tightly coupled.
- **Letting review become the bottleneck.** Limit concurrent work to the capacity to verify and integrate it.

The transferable lesson is that worktrees provide an inexpensive mechanism for managing concurrent source changes. Successful agent teams depend on predictable task boundaries, stable contracts, appropriate runtime isolation and verifiable integration.

## Sources / Further reading

Primary documentation inspected during the session, verified December 8, 2026:

- [Git — git-worktree documentation](https://git-scm.com/docs/git-worktree): creation, branch safeguards, shared references, per-worktree metadata and cleanup.
- [Anthropic — Create custom subagents](https://code.claude.com/docs/en/sub-agents): custom subagent configuration and worktree isolation.
- [Anthropic — Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams): experimental teams, coordination, costs and file ownership.
- [OpenAI — Subagents](https://developers.openai.com/codex/multi-agent): orchestration, delegation and parallel task selection.
- [OpenAI — Worktrees](https://developers.openai.com/codex/app/worktrees): managed desktop worktrees, detached HEAD and handoff.

This note is based on the public documentation and our discussion. The Symfony/Nuxt scenarios, commands and timing calculations were illustrative rather than executed experiments. The session introduced integration and semantic conflicts, but did not perform a full integration lab or benchmark.
