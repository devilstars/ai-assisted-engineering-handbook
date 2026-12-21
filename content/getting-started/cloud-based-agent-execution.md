---
title: "Cloud-based agent execution"
tags:
  - ai-engineering
  - coding-agents
  - cloud-execution
  - delegation
  - development-environments
last_verified: 2026-11-29
---

# Cloud-based agent execution

[Learning roadmap](../../ROADMAP.md)

Cloud-based agent execution means running an AI agent's engineering task in a remote computing environment rather than on the developer's computer. The agent can inspect a repository, edit files, execute commands and run tests without depending on the developer's local machine remaining available.

The practical benefit is independent delegation. You can continue developing a Symfony API while an agent fixes an unrelated Nuxt bug in its own workspace. When the agent finishes, you review its changes rather than supervising every step of the implementation.

Cloud execution does not inherently make the model smarter or the generated code more reliable. It changes where work happens, how tasks are isolated, and how developers coordinate and verify the results.

## The mental model: where does the work happen?

It helps to distinguish three components:

- **Model:** the language model that interprets instructions, reasons about the task and selects actions.
- **Agent harness:** the software that connects the model to tools, manages the execution loop and handles permissions, context and tool results.
- **Execution environment:** the filesystem, terminal, runtimes and services where the agent actually performs its work.

When using Codex CLI or Claude Code locally, the model may already be hosted in the cloud. However, the agent's commands and file changes happen on your computer. Remote inference alone is not cloud-based agent execution.

```text
Local execution
  Remote model <--> Local agent harness
                         |
                    Local files, shell, tests and services

Cloud execution
  Developer interface --> Remote task
                              |
                       Model and agent harness
                              |
                       Remote workspace, shell, tests and services
```

This is a conceptual diagram, not a claim about the precise deployment architecture of any particular provider. The important distinction is where the agent's actions execute. See [OpenAI's agent architecture documentation](https://developers.openai.com/api/docs/guides/agents-api/architecture) for the separation between agent orchestration and execution environments.

### The same task, executed in two different ways

Suppose a Nuxt application needs better handling of HTTP 422 validation errors. The expected behavior is to map validation messages to form fields, preserve entered values and add regression tests. Meanwhile, you are working on a separate Symfony API endpoint.

With local execution, you start Codex in the frontend directory. It reads the SDK, edits components and runs Vitest on your machine. If you want to work concurrently, you can give the agent a separate Git worktree. This already provides useful workspace isolation, but both tasks still depend on your machine and its resources.

With cloud execution, you delegate the frontend task to a remote agent. It obtains the relevant repository revision, prepares its environment, implements the change and returns a diff or pull request. You continue working on the backend without sharing a working directory or local compute resources with the agent.

This is an illustrative scenario, not an experiment performed during the learning session.

The key point is that parallelism is possible locally too. Cloud execution makes independent parallel work easier to organize and removes the dependency on the developer's computer.

### Cloud execution is not the same as remote control

Being able to control an agent from a browser or phone does not tell you where it executes commands.

| Mode | Where commands execute | Can you turn off your laptop? |
|---|---|---|
| Local CLI | Your laptop | No, not while the task needs it |
| Local Git worktree | Your laptop | No |
| Remote control of a local agent | Your laptop | No |
| Agent running on a VPS through SSH | VPS | Yes, if the process is kept alive independently of SSH |
| Managed cloud agent | Provider-managed environment | Yes, once the remote task is running |

A self-managed VPS is also a form of remote execution. Managed cloud execution additionally delegates environment provisioning, workspace isolation and lifecycle management to a provider. A VPS can be a useful alternative when you need more control over services, network access or installed software, but you must manage those responsibilities yourself.

Anthropic distinguishes remote control of a local agent from independently hosted cloud sessions in its [Claude Code documentation](https://code.claude.com/docs/en/claude-code-on-the-web).

## The lifecycle of a cloud task

A typical managed cloud task follows this pattern:

1. **Task submission:** provide the task, repository and starting revision or branch.
2. **Environment provisioning:** the platform creates or restores a remote execution environment.
3. **Repository checkout:** the relevant source code becomes available inside the workspace.
4. **Environment setup:** runtimes, dependencies and supporting tools are prepared.
5. **Agent execution:** the agent investigates the problem, edits code and runs checks.
6. **Result delivery:** the platform returns changes, a summary and whatever verification evidence the agent collected.
7. **Human review:** a developer evaluates the implementation, resolves any integration issues and decides whether to merge.

This resembles a CI pipeline, but there is an important difference. A CI job normally follows a predefined workflow. An agent dynamically chooses which files to investigate, what changes to make and which commands to run. Think of a cloud coding agent as a developer working on a temporary remote machine, rather than as an ordinary CI job.

The exact ordering, reuse of environments and delivery mechanism vary by product. Do not assume that every task starts with a completely fresh VM, or that every platform automatically opens a pull request.

## The execution environment is part of the task

A Git repository describes the source code, but it does not necessarily describe everything needed to run it. A local Symfony/Nuxt development environment might include a particular PHP version and extensions, Node.js and pnpm, MySQL, Redis, private packages, local environment variables, neighboring repositories and MCP servers.

A remote agent does not automatically inherit these resources. A repository that works perfectly on your machine may be difficult for an agent to test in a clean remote environment.

There are two separate questions:

- Can the agent understand and modify the code?
- Can it execute the code and verify the behavior it claims to have implemented?

An agent may be able to produce a plausible patch even when dependency installation fails or the database is unavailable. That does not mean the patch has been validated.

### Reproducibility and AI readiness

A project becomes easier to delegate when its development environment can be reconstructed from documented, version-controlled inputs. Existing lockfiles, runtime declarations, development setup instructions, test fixtures and CI workflows are useful starting points.

For a Symfony/Nuxt monorepo, practical questions include whether the remote workspace can install Composer and npm dependencies, whether the necessary PHP extensions exist, whether integration tests need a database, and whether a shared SDK is available in the correct revision.

A repository instruction file such as `AGENTS.md` can point the agent to the correct setup and verification commands. It does not itself install missing runtimes or grant access to private dependencies.

Prefer using the project's established setup and checks rather than introducing a separate agent-only environment without a reason. Existing Docker Compose configurations may provide a useful description of required services, but whether they can run unchanged depends on the remote platform's container support and permissions. Do not assume Docker, privileged containers or arbitrary networking are available.

This is why reproducible development environments are an important part of AI readiness. They reduce the amount of undocumented local knowledge that an autonomous agent needs to complete and verify a task.

### Environment, workspace and session state

It is useful to distinguish reusable environment configuration from the mutable workspace in which a particular task runs. An environment can describe dependencies and access settings shared by several tasks, while each task operates on its own working files. The conversation or session history is another kind of state.

A saved conversation does not necessarily imply that running services, temporary files or the underlying VM will survive indefinitely. Providers have different caching, restoration and expiration policies. Treat Git commits, specifications and recorded test results as durable engineering artifacts, rather than relying on a temporary workspace as the only copy of important work.

## Cloud, local or hybrid execution

Two useful decision criteria are **task independence** and **verifiability**.

Task independence measures how much the agent depends on your current uncommitted changes, immediate decisions or other tasks in progress. Verifiability measures how easily the agent can obtain evidence that its result is correct using the available environment.

| Independence | Verifiability | Useful starting approach |
|---|---|---|
| High | High | Delegate to a cloud agent |
| Low | High | Local or hybrid execution to coordinate related changes |
| High | Low | Delegate investigation or a proposal rather than an unquestioned implementation |
| Low | Low | Interactive local work with frequent feedback |

This is a practical heuristic, not a standardized methodology or a measured benchmark.

For an experienced full-stack developer, suitable candidates might include:

| Task | Preferred starting mode |
|---|---|
| Add unit tests for an existing SDK | Cloud |
| Fix a reproducible bug with clear acceptance criteria | Cloud |
| Find deprecated API usage across a monorepo | Cloud |
| Add Storybook stories for existing components | Cloud |
| Design a new API contract through interactive discussion | Local or hybrid |
| Debug an authentication failure reproducible only in the local environment | Local |
| Implement a large feature from a reviewed specification | Hybrid, depending on dependencies and verification |
| Investigate architectural issues | Cloud or local, depending on available context |

Cloud execution is excessive when a quick local edit or short interactive exchange would finish the task before remote setup and handoff become worthwhile. It is also a poor choice when the remote environment cannot reproduce the relevant behavior, or when the task requires sensitive access that you cannot safely grant.

Hybrid execution combines both approaches. For example, investigate a problem locally, commit or otherwise deliberately transfer the required context, delegate an independently verifiable implementation to a cloud agent, and then continue reviewing or debugging locally.

## Writing tasks for asynchronous agents

An interactive local agent can ask for clarification while you are watching it work. A cloud agent may operate for a significant period without your involvement. This increases the value of clear initial instructions, not necessarily longer instructions.

A weak instruction is:

```text
Improve error handling in the frontend.
```

It leaves the expected behavior, scope and completion criteria open to interpretation. The agent might redesign unrelated components or make changes that cannot be meaningfully verified.

A more useful instruction is:

```text
Fix HTTP 422 validation error handling in the Nuxt frontend.

Expected behavior:
- Map API validation errors to the corresponding form fields.
- Preserve entered values after a failed submission.
- Keep the existing behavior for other HTTP errors.

Follow the existing SDK and UI component conventions.
Do not change the backend API contract.

Add regression tests and run the relevant existing checks.

Return:
- Summary of changes
- Test results
- Any unresolved issues or assumptions
```

This defines the desired outcome, constraints and verification requirements without prescribing variable names, file names or a detailed implementation sequence. The agent remains responsible for discovering the relevant code and selecting an appropriate implementation.

The instruction is useful for either Codex or Claude Code. Cloud execution does not introduce a new prompting language; it increases the importance of a self-contained task and a reliable handoff.

## Context and handoff

Remote execution creates a boundary between your current local state and the agent's workspace. When an agent starts by cloning a repository, it normally sees the selected published revision, not your uncommitted files, local-only branches or untracked configuration. Some products offer explicit local workspace transfer mechanisms, but these should not be assumed to happen automatically.

Before delegating, identify the starting revision and ensure that the relevant specification, API contract and repository instructions are available. If you are changing the SDK or backend contract in parallel, decide whether the cloud task should wait for that contract or work against a reviewed, stable version of it.

On return, inspect the actual diff and compare it with the task's requirements. Check whether tests were really executed, which checks passed and which could not run. CI against the eventual integration branch remains valuable even if the agent reports that all tests passed in its workspace.

This makes cloud delegation closer to a developer-to-developer handoff than an ordinary IDE completion. The agent can own implementation steps; the human still owns product intent, architectural decisions and merge approval.

## Parallel execution and its limits

Separate workspaces prevent agents from directly overwriting one another's working files. They do not prevent semantic conflicts.

For example, one agent could change the shared SDK's validation error representation while another implements form error mapping based on the old representation. Both changes might pass their own tests and still fail when integrated.

Prefer parallel tasks with stable interfaces, clear boundaries and independent acceptance criteria. When tasks must change the same contract, coordinate the dependency first or execute them in sequence. Review the combined result, not only the individual patches.

Parallel execution can reduce elapsed time, but it does not inherently reduce token consumption or subscription usage. More simultaneous tasks can also produce more review work. Delegation is useful when the developer's review capacity and the cost of coordination are proportionate to the work being delegated.

## Security and permissions

An isolated execution environment is a useful security boundary, but it is not a substitute for careful access control. The agent may still read data available inside its workspace, execute dependency installation scripts and interact with permitted services.

Before enabling remote execution, consider which repositories, private packages, credentials and network destinations the agent actually needs. Prefer narrowly scoped, non-production credentials and disposable test data. Avoid transferring local secret files wholesale. Review the provider's network and secret-handling policies, including whether credentials are available during setup or agent execution.

Repository content and external responses can also contain misleading instructions. Treat them as data rather than authority to expand the task or its permissions. Keep destructive operations, production deployment and merge approval outside routine autonomous delegation unless there is an explicitly designed and reviewed workflow for them.

These are engineering recommendations, not claims that every cloud platform implements the same security controls.

## Current tooling

The following product details reflect the documentation reviewed during the session on November 29, 2026. These are evolving services, so consult the linked documentation before relying on exact interfaces, CLI commands, supported integrations or retention periods. No live cloud sessions were executed during the lesson.

### Codex Cloud

[Codex Cloud](https://learn.chatgpt.com/docs/cloud) provides remote coding tasks with separate workspaces and reusable environments. The session's documentation described support for GitHub and GitLab.com repositories, including environments containing multiple repositories and configured dependencies and service access.

The documented interface used `Work in → Cloud`. The newer product was distinguished from Codex Cloud (Legacy), so older tutorials may describe a different setup flow.

The [cloud environments documentation](https://learn.chatgpt.com/docs/environments/cloud-environments) covers environment configuration, network access, credentials and VM state. The session reported a default seven-day restoration window after the most recent task start or resume. Treat that as a dated product detail rather than a durable architectural guarantee.

The important transferable mechanism is that reusable setup and per-task working state are separate concerns.

### Claude Code Cloud Sessions

[Claude Code Cloud Sessions](https://code.claude.com/docs/en/claude-code-on-the-web) provide independently hosted sessions that can be initiated from the terminal and managed through remote interfaces. A cloud session is distinct from remote control of a locally running Claude Code process.

The session reviewed the following commands for creating a cloud task and resuming a cloud session locally:

```bash
claude --cloud "Fix the HTTP 422 error handling and add regression tests"
```

```bash
claude --teleport
```

The first starts a cloud session; the second allows selection of an existing session for local continuation. Check current CLI documentation and your installed version before using these commands. They were reviewed in the documentation, not executed in this lesson.

Cloud-to-local continuation is useful for hybrid workflows, particularly when you want an agent to perform an independent implementation and then want to finish the review or debugging on your own machine.

Anthropic's documentation also discusses VM expiration. Running background processes should not be treated as persistent simply because the session history is retained.

### GitHub Copilot Cloud Agent

[GitHub Copilot Cloud Agent](https://docs.github.com/en/copilot/tutorials/cloud-agent/get-the-best-results) emphasizes integration into GitHub workflows: delegating issues, working in a remote environment, creating pull requests and responding to review feedback.

This is useful when the issue and pull request are the primary units of team coordination. The same engineering requirements still apply: clear tasks, reproducible setup, appropriate permissions and human review.

## Practical conclusions

Cloud-based agent execution is primarily an execution and collaboration architecture. Its value comes from allowing independent work to continue without occupying the developer's machine or requiring continuous supervision.

The main failure modes are treating a remote workspace as a copy of the local development environment, delegating tasks with unstable dependencies, granting excessive access, confusing a completed session with a verified result, and allowing important state to exist only inside a temporary environment.

A useful default is to delegate independent, verifiable tasks to cloud agents; use local agents for tightly coupled interactive work; and combine both when investigation, implementation and review have different environment requirements.

The optional first experiment is small: choose an existing reproducible bug with a regression test, delegate it against a known repository revision, then review the diff and test evidence locally. There is no need to build a separate training application or elaborate orchestration system to learn the workflow.

## Sources / Further reading

Official documentation used in the session (verification date reported in the session: November 29, 2026):

- OpenAI, [Codex Cloud](https://learn.chatgpt.com/docs/cloud) — cloud task workflow and current product terminology.
- OpenAI, [Codex Cloud Environments](https://learn.chatgpt.com/docs/environments/cloud-environments) — environment setup, network access, credentials and workspace lifecycle.
- OpenAI, [Agent Architecture](https://developers.openai.com/api/docs/guides/agents-api/architecture) — the separation of model, orchestration and execution environment.
- Anthropic, [Claude Code Cloud Sessions](https://code.claude.com/docs/en/claude-code-on-the-web) — cloud sessions, remote execution, local continuation and session lifecycle.
- GitHub, [Getting the best results from Copilot Cloud Agent](https://docs.github.com/en/copilot/tutorials/cloud-agent/get-the-best-results) — repository preparation and delegation practices.

Coverage is centered on execution models, environment reproducibility, task delegation and tool comparisons. Detailed platform-specific setup for Docker Compose, MySQL, Redis, private registries and enterprise security policies was identified as a possible next topic but was not experimentally investigated. The decision matrix and engineering scenarios are illustrative recommendations, not benchmark results.
