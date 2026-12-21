---
title: "Working directories, editors and terminals"
tags:
  - ai-engineering
  - coding-agents
  - working-directories
  - developer-tooling
  - monorepos
last_verified: 2026-11-28
---

# Working directories, editors and terminals

[Learning roadmap](../../ROADMAP.md)

A working directory is the starting location from which a process resolves relative paths. For an AI coding agent, the session's working directory also helps determine how it discovers project instructions, configuration and source files, and where it begins executing commands.

This matters because an agent can produce technically correct code in the wrong project, run the wrong test suite, or start without the project-level permissions and hooks you expected. A human developer usually carries an implicit understanding of the environment. An agent needs to discover that environment or receive enough information to work within it reliably.

The key idea is that choosing where to start an agent is part of configuring its working environment, not merely a convenience for navigating files.

## A concrete example: a monorepo

Consider this illustrative repository containing a Symfony API, a Nuxt application, a TypeScript SDK and a shared component library:

```text
health-platform/
├── .git/
├── AGENTS.md
├── CLAUDE.md
├── .claude/
│   └── settings.json
├── apps/
│   ├── backend/
│   │   ├── composer.json
│   │   ├── src/
│   │   └── tests/
│   └── frontend/
│       ├── AGENTS.md
│       ├── package.json
│       └── components/
├── packages/
│   ├── ui-components/
│   └── sdk/
├── docs/
├── package.json
└── pnpm-workspace.yaml
```

Suppose the user profile page displays stale data after a successful update. There are two reasonable ways to start Claude Code:

```bash
cd ~/projects/health-platform
claude
```

Or:

```bash
cd ~/projects/health-platform/apps/frontend
claude
```

The model, task and repository may be identical, but the initial environment is different. Relative paths resolve from different locations. The agent may discover different instructions and settings, start searching different parts of the codebase, or choose different commands to validate its work. Depending on the tool's permission policy, its permitted write area may also differ.

The second launch is not inherently better because it is more focused. The first is not inherently better because it exposes more of the system. The right choice depends on the task and the way the agent is configured.

## Five concepts that should remain separate

The word *workspace* is overloaded. It is useful to distinguish these concepts explicitly:

| Concept | Meaning |
| --- | --- |
| Current working directory (CWD) | The directory a particular process uses to resolve relative paths. |
| Git root | The top-level directory of the current Git working tree. |
| IDE workspace | The folder or collection of folders opened in an editor, together with its workspace configuration. |
| Agent working directory | The primary directory associated with an agent session, used by its harness for project discovery and tool execution. |
| Sandbox boundary | The technically enforced limits on what operations the agent or its tools can perform. |

### Process working directory and Git root

Each process has its own CWD. A human's interactive shell, an agent process and a test runner started by that agent need not have the same one. A command can also be executed with a different working directory from the agent session's primary directory.

Git can locate the working tree root from a nested directory. For example, assuming the illustrative repository was checked out under `/projects`:

```bash
pwd
# /projects/health-platform/apps/frontend

git rev-parse --show-toplevel
# /projects/health-platform
```

These are illustrative outputs, not results collected from a real project. See the [Git rev-parse reference](https://git-scm.com/docs/git-rev-parse).

### IDE workspace and agent workspace

An IDE workspace is an editor-level concept, not an operating-system process boundary. VS Code supports [multi-root workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces), so a single editor window can contain several independent repositories.

An agent harness is the software around the model that manages its session, instructions, tools and execution. Its primary directory may be chosen by the CLI launch location or by the integration hosting the agent. Do not assume that every folder visible in the editor is automatically included in the agent's working scope.

### Working directory is not a security boundary

Starting an agent in `apps/frontend` does not, by itself, prevent it from reading `../backend` or writing elsewhere. The actual restrictions come from the tool's permissions, sandbox configuration and operating-system access controls.

**A working directory is a point of reference. A sandbox is an enforcement mechanism.**

Likewise, telling an agent not to modify a directory is a useful task instruction, but it is not equivalent to technically denying writes to that directory.

## How the working directory affects project instructions

Persistent instructions are particularly important in AI-assisted engineering because they communicate conventions that a human teammate would otherwise learn through experience or onboarding.

### Codex: AGENTS.md discovery

Consider a root `AGENTS.md`:

```markdown
# Project instructions

- Use pnpm for JavaScript dependencies.
- Do not modify generated SDK files manually.
- Preserve backwards compatibility of public APIs.
- Run relevant tests before completing a task.
```

And a more specific `apps/frontend/AGENTS.md`:

```markdown
# Frontend instructions

- Use shared UI components whenever possible.
- Keep API calls inside the SDK layer.
- Follow existing Nuxt composable patterns.
- Run frontend type checking after changes.
```

At startup, Codex builds its project guidance along the path from the project root (normally the Git root) to its current directory. Guidance closer to the launch location is placed later and takes precedence in the documented instruction hierarchy. It also supports `AGENTS.override.md` and configured fallback filenames. See [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

| Launch location | Initial project guidance in this example |
| --- | --- |
| Repository root | Root `AGENTS.md` |
| `apps/frontend` | Root and frontend `AGENTS.md` |

This describes initial discovery, not every file Codex might subsequently encounter. Starting at the root does not imply that nested instructions are irrelevant or will never be read. Nor should instruction precedence be confused with deterministic permission enforcement.

### Claude Code: instructions and settings are different mechanisms

Claude Code collects `CLAUDE.md` and local instruction files from the launch directory and its ancestors. It discovers nested instructions when it starts working with files in those directories. These instructions are combined as context rather than replacing each other mechanically. Avoid contradictory rules even when one file is more specific than another.

Claude Code also supports direct `AGENTS.md` discovery as of v2.1.277, subject to the session's configuration and availability of the feature. By default, a project `CLAUDE.md` or `CLAUDE.local.md` in the working directory or above it takes precedence over the direct `AGENTS.md` loading mechanism. A team using both Codex and Claude Code can share common guidance using an explicit import in `CLAUDE.md`:

```markdown
@AGENTS.md
```

Claude-specific instructions can follow that import. Current versions also offer a project-instructions setting for loading both formats. Check the [Claude Code memory documentation](https://code.claude.com/docs/en/memory) for the exact behavior on your version.

The more surprising distinction concerns `.claude/settings.json`. Unlike ancestor instruction files, the shared settings file is selected from the session's primary working directory. Launching from `apps/frontend` can therefore omit the shared settings committed at the repository root, even though the root `CLAUDE.md` is still discovered.

Local settings have a different rule: since v2.1.211, Claude Code normally stores and reads `.claude/settings.local.json` at the Git root when launched from a nested directory. There are exceptions, including Windows, ownership restrictions and a repository rooted at the user's home directory. Older directory-local settings can also remain relevant. Relative permission paths are not necessarily anchored at that settings file's location.

See [Settings files and precedence](https://code.claude.com/docs/en/settings) for the version-specific details and exceptions.

The practical risk is starting a session without expected project hooks or permission rules. Always verify that the configuration you rely on is active; do not infer this merely from the presence of a settings file somewhere in the repository.

## Choosing the scope of work

Return to the stale profile problem. The root cause could be in any of three layers:

```text
Symfony API       → returns stale or unexpected data
TypeScript SDK    → caches or transforms the response incorrectly
Nuxt application  → fails to update reactive state
```

An overly narrow investigation could lead the agent to force a frontend refresh when the real bug is in the SDK. Conversely, a broad investigation of the entire monorepo would be wasteful for a purely cosmetic button change.

These are plausible failure modes, not measured outcomes from an executed experiment.

| Too narrow | Too broad |
| --- | --- |
| Missing architectural context | Unnecessary exploration |
| Fixing symptoms rather than causes | More potential token and time usage |
| Overlooking dependencies | Distraction by unrelated problems |
| Incomplete integration checks | Changes outside the task |

Access to a large repository does not mean that all its source code is automatically placed in the model's context window. The agent generally retrieves relevant information through its tools. The available filesystem and the context actually supplied to the model are different things.

There is no evidence from this session that starting in a nested folder always improves quality or reduces token usage by a predictable amount.

### Separate discovery, modification and verification

Instead of trying to express every task boundary through the working directory, separate three scopes:

- **Discovery scope:** what the agent may need to inspect to understand the problem.
- **Modification scope:** what the agent is tasked with changing.
- **Verification scope:** what must be checked to establish that the result works.

This is a practical engineering framework, not official Codex or Claude Code terminology.

For a frontend bug with uncertain origins, launch from the monorepo root and give a task like this:

```text
Fix the issue where the user profile page displays stale data after a successful update.

Investigate the frontend, SDK and API contract as needed to identify the root cause.

Keep implementation changes within apps/frontend. If the root cause requires changes to the SDK or backend, explain your findings before expanding the scope.

Run the relevant frontend tests and type checking. Report any integration behavior that could not be verified.
```

The agent can now investigate the interaction between layers without being asked to rewrite unrelated parts of the system. It can choose implementation details itself, but expanding the modification scope remains a human decision.

If a restriction must hold regardless of agent behavior, enforce it using the appropriate permissions or sandbox rather than relying only on the task description.

## Working across separate repositories

A different project structure might look like this:

```text
~/projects/
├── backend/
│   └── .git/
├── frontend/
│   └── .git/
├── ui-components/
│   └── .git/
└── unrelated-project/
    └── .git/
```

Launching from `~/projects` would make the starting area unnecessarily broad, and that directory is not itself a Git repository. For a task that primarily concerns the frontend but depends on the backend and component library, Claude Code supports explicitly adding directories:

```bash
cd ~/projects/frontend
claude --add-dir ../backend ../ui-components
```

The [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference) documents this as additional read and edit access, subject to applicable permissions. It is not a read-only mechanism. Most `.claude/` configuration in the added directories is not automatically discovered as if each were the primary project. Additional instruction-file loading has its own opt-in behavior, described in the [memory documentation](https://code.claude.com/docs/en/memory).

The general lesson is that granting filesystem access to multiple repositories does not automatically combine their project configuration, instructions or validation workflows. If the task requires access to a second project, expose it intentionally and establish what the agent is supposed to do there.

## Editors, terminals and agent sessions do not automatically stay in sync

Suppose you open the monorepo in VS Code:

```bash
cd ~/projects/health-platform
code .
```

Then you open the integrated terminal and run:

```bash
cd apps/frontend
claude
```

At that point, the environment looks like this:

| Component | Directory |
| --- | --- |
| VS Code workspace | `health-platform/` |
| Human shell CWD | `apps/frontend/` |
| Claude Code primary directory at launch | `apps/frontend/` |
| Git working tree root | `health-platform/` |

Opening a Symfony controller in the editor does not by itself relocate the already running CLI agent. Changing directory in the terminal does not change the editor workspace. VS Code's [terminal documentation](https://code.visualstudio.com/docs/terminal/basics#_working-directory) describes its initial terminal directory and the `terminal.integrated.cwd` setting separately from editor workspace configuration.

An IDE integration may provide the agent with selected code, open files or other editor context. That is a separate integration mechanism, not evidence that the editor and every agent command share the same CWD.

Similarly, the agent's command execution context should not be assumed to share the state of your interactive shell. When command location matters, establish it explicitly and verify it. This is particularly relevant when multiple packages have similarly named build or test scripts.

A fuller comparison of CLI and IDE agent integrations, shell state and environment inheritance, host versus container execution, and parallel sessions was identified as follow-up material but was not explored in depth in this learning session.

## Optional experiment: inspect the environment before editing

Use an existing repository; no training application is necessary. Launch a fresh agent session from the repository root and another from a nested application. Give each the same request:

```text
Before making any changes, inspect your current working environment.

Report:
- Your current working directory.
- The Git working tree root and current branch.
- The project instructions and settings you can confirm are active.
- The package manager and relevant test commands.
- Your effective filesystem permission boundaries, if you can verify them.

Clearly distinguish verified facts from assumptions. Do not modify any files.
```

Independently verify the basic directory and Git state using:

```bash
pwd
git rev-parse --show-toplevel
git branch --show-current
```

In Claude Code, `/status` identifies loaded settings sources, while `/context all` can help inspect loaded instruction files. The settings-source list does not show which source supplied each individual key. See the [settings reference](https://code.claude.com/docs/en/settings#confirm-what-loaded) and [memory documentation](https://code.claude.com/docs/en/memory).

Compare what differs between sessions, not just whether the agent successfully runs `pwd`. Pay attention to missing configuration, instructions and test commands. An agent's own claim about permissions is not proof of enforcement; check the actual policy rather than testing it through potentially destructive operations.

This experiment was proposed during the session, not executed.

## Practical defaults

For routine monorepo work, prefer starting at the repository root when project settings and workflows are centralized there. For a genuinely self-contained package task, a nested launch can be convenient once you understand its configuration implications. A broad root launch with a narrow task description is often sufficient; there is no need to create additional workspace machinery for every small change.

Before delegating substantial work, establish the intended repository and branch, the active project configuration, the permitted modification scope and the relevant verification commands. Delegate exploration and implementation details where appropriate, but retain control over access to sensitive data, changes across project boundaries and the acceptance criteria.

The durable principle is to treat the agent's execution environment as an explicit engineering input. Do not confuse where the agent starts, what information it receives, what it is asked to do and what it is technically allowed to do.

## Sources / Further reading

The following official documentation was rechecked on 2026-11-28. Product-specific behavior may change; consult the documentation for the installed version when configuring a team workflow.

- OpenAI — [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md). Project instruction discovery and precedence. The earlier developers.openai.com guide redirects here.
- Anthropic — [How Claude remembers your project](https://code.claude.com/docs/en/memory). Ancestor and nested instructions, imports and AGENTS.md support.
- Anthropic — [Settings files and precedence](https://code.claude.com/docs/en/settings). Primary-directory settings, local settings resolution and verification.
- Anthropic — [CLI reference](https://code.claude.com/docs/en/cli-reference). Additional working directories and session commands.
- Microsoft — [VS Code: Multi-root Workspaces](https://code.visualstudio.com/docs/editing/workspaces/multi-root-workspaces). Editor workspace structure.
- Microsoft — [VS Code: Terminal Basics](https://code.visualstudio.com/docs/terminal/basics). Integrated terminal working directory; page dated 2026-11-25.
- Git — [git-rev-parse](https://git-scm.com/docs/git-rev-parse). Git working tree root discovery.

The examples are independent teaching examples, not proprietary project code. The main coverage is working directories and their relationship to agent instructions, configuration, permissions and editor workspaces.
