---
title: "Dedicated Execution Environment per Task"
tags:
  - ai-engineering
  - organizational-adoption
  - execution-environments
  - isolation
last_verified: 2026-12-11
---

# Dedicated Execution Environment per Task

[Learning roadmap](../../ROADMAP.md)

A dedicated execution environment per task is an engineering practice in which a task receives its own working environment for modifying code, executing commands, and validating results. The goal is to prevent one task's mutable state and side effects from interfering with another task or the developer's normal work.

This matters especially when AI agents can execute commands autonomously. Even a competent agent cannot reliably test its changes if another agent is simultaneously replacing dependencies, switching branches, or clearing the database it uses.

The unit of isolation is the **task**, not necessarily the agent or conversation. Several agents cooperating on one task may share a task environment if their actions are coordinated. Independent tasks normally need independent mutable state.

The idea extends established practices in Git, containerization, CI/CD and reproducible development environments. It is not a particular AI product or a requirement to provision a virtual machine for every request.

## A concrete example: parallel Symfony and Nuxt work

Imagine a developer working on a monorepo with a Symfony API, a Nuxt application, and shared UI components. Three agents receive independent tasks:

- Task A: implement a content management API endpoint.
- Task B: fix a MultiSelect component bug.
- Task C: update Nuxt dependencies and check compatibility.

These are illustrative scenarios, not experiments performed on an actual employer's repository.

### Without dedicated environments

All agents work in the developer's checkout, share dependencies, and use the same local services. Agent A changes an API resource. Agent B runs a formatter that also touches Agent A's changes. Agent C updates dependencies. An integration test clears a database that another agent needs. Meanwhile, the developer switches branches for a code review.

None of these actions necessarily represents bad reasoning. The underlying problem is **shared mutable state**: several independent actors can change the conditions under which the others operate.

Tests may fail for unrelated reasons, or pass against a mixture of changes that will not exist in the final PR. It becomes difficult to associate the resulting diff and evidence with a single task.

### With dedicated environments

Each task starts from an identified Git revision and receives its own checkout, dependencies where necessary, and isolated test services where relevant.

```text
             Shared environment definition
            (runtime, setup, policies, tools)
                     /       |       \
                Task A    Task B    Task C
                API       UI fix    Nuxt update
                own       own       own
                workspace workspace workspace
                     \       |       /
                  PRs + verification
                       Review
                       CI / Merge
```

Agent C can break its own dependency installation without stopping Agent A. Agent A can reset its own test database without interrupting Agent B. The human can continue reviewing code in the main checkout.

This does not eliminate semantic incompatibilities or Git merge conflicts. Instead, it moves conflicts out of uncontrolled execution and into explicit integration, where they can be inspected and resolved. For example, two individually passing PRs may still alter the same interface incompatibly; testing the integrated result remains necessary.

## What exactly needs to be isolated?

An execution environment is more than a Git branch or a container. Think about it as a collection of independently configurable boundaries.

| Layer | Relevant state |
| --- | --- |
| Source code | Checkout, Git index, branch, uncommitted changes |
| Dependencies | Composer vendor directory, node_modules, runtime versions |
| Processes | PHP workers, Nuxt server, background jobs |
| Data | MySQL, Redis, queues, search indices, fixtures |
| Configuration | Environment variables, ports, service endpoints |
| Authority | Filesystem access, credentials, network and tool permissions |
| Resources | CPU, memory, disk, execution time |

Not every task needs every layer to be separate. A documentation task does not need its own MySQL instance. A migration task usually needs its own disposable data state. The key is to identify which mutable resources and permissions could make the task interfere with other work or exceed its authority.

### Operational isolation versus security isolation

These solve different problems.

| | Operational isolation | Security isolation |
| --- | --- | --- |
| Purpose | Tasks do not accidentally interfere | Tasks cannot exceed authorized boundaries |
| Example | Separate Git worktrees | Restricted filesystem, credentials and network |
| Protects against | Overwrites, port conflicts, mixed test state | Unauthorized access and external side effects |

A worktree may provide good operational isolation while giving the agent full access to the developer's home directory and cloud credentials. A virtual machine may have a strong local boundary but still allow production writes if its cloud identity has those permissions.

A prompt saying "do not access production" is guidance; an environment that has neither production credentials nor a network route to production enforces a boundary. This connects directly to the broader topic of trust boundaries between models, harnesses and tools.

## Choosing an isolation mechanism

### Git worktrees: separate source state

A Git worktree is a separate working directory linked to the same repository. It has its own checkout and index while sharing repository objects, history and some metadata with the other worktrees. See the [Git worktree manual](https://git-scm.com/docs/git-worktree).

For example, from a repository with an up-to-date main branch:

```bash
git worktree add -b task-101 ../task-101 main
git worktree add -b task-102 ../task-102 main
```

The two tasks can edit their own files without switching the developer's branch or overwriting each other's working changes. They still need a clear integration strategy. For precise reproducibility, record the starting commit rather than assuming a branch name always identifies the same revision.

This is often enough for UI component fixes, documentation, unit tests, specifications and isolated PHP refactoring, provided the agent's other resources and permissions are suitable.

A worktree is not a security sandbox. It does not automatically separate processes, home directories, database connections, credentials or external APIs. Even Git metadata is partly shared. Avoid treating an agent's current working directory as proof that it cannot access other files.

### Containers: separate runtime and services

A container can isolate processes and runtime dependencies. A separate set of services can additionally separate test data and application state.

Consider two worktrees containing a Docker Compose configuration for PHP, MySQL and Redis. Start each from its corresponding directory using a distinct project name:

```bash
# From the first task's worktree
docker compose -p task-101 up -d

# From the second task's worktree
docker compose -p task-102 up -d
```

[Docker Compose documentation](https://docs.docker.com/compose/how-tos/project-name/) explicitly identifies parallel development environments and CI builds as uses for project names. Distinct names normally scope the created containers, networks and ordinary managed volumes to the project.

However, this is only effective if the Compose configuration supports it. Watch for:

- Fixed published host ports that collide.
- Explicit container names, external networks or volumes reused across tasks.
- Bind mounts pointing to the same writable host directory.
- Database URLs or cloud resource names inherited from a common environment file.
- An agent running on the host with unrestricted access despite its application services being containerized.

Containers use kernel isolation mechanisms and resource controls. Their security properties depend on privileges, mounts, configuration and access to the container engine. In particular, unrestricted control of a conventional privileged Docker daemon can allow host access. Read [Docker Engine security](https://docs.docker.com/engine/security/) before relying on such a boundary.

### Dedicated virtual machines and cloud environments

A dedicated VM gives the task a separate operating-system environment in which it can install tooling, change runtimes, run services and validate results without modifying the developer's machine. This is especially useful for asynchronous work, dependency upgrades and longer-running autonomous tasks.

A VM is generally a stronger local isolation boundary than a worktree, but is not a guarantee of harmless execution. Network access, identities, mounted files, shared services and tool permissions must still be constrained. A VM with production credentials can still affect production.

### Choosing the minimum sufficient boundary

| Task class | Reasonable starting point |
| --- | --- |
| Read-only code analysis | Read-only workspace with suitable data access |
| Documentation or UI component fix | Worktree |
| Symfony integration tests | Worktree plus dedicated test services |
| Database migrations | Disposable database and restricted credentials |
| Runtime or dependency upgrade | Container or VM |
| Long-running autonomous development | Dedicated cloud task environment |
| Execution of untrusted code | Hardened sandbox or appropriately isolated VM |

These are engineering recommendations, not guaranteed security classifications. Select the boundary based on the consequences of failure and the available authority, not merely the task title.

## How coding agents implement the idea

### Claude Code

The [Claude Code worktree documentation](https://code.claude.com/docs/en/worktrees) describes native worktree creation:

```bash
claude --worktree task-101
```

Claude Code starts a session in a dedicated checkout and branch. It also documents worktree isolation for subagents. This is useful for parallel local coding, but does not establish a complete runtime or security boundary by itself.

An important detail is that a fresh checkout does not automatically contain ignored local files such as an untracked .env.local. Claude Code documents a .worktreeinclude mechanism for selectively copying ignored files. Do not copy production credentials or personal secrets simply because it is convenient. Prefer task-specific test configuration.

The documentation also identifies shared repository metadata and certain project-level settings, permissions and plugins. Separate checkout does not imply separate authority or completely independent agent configuration.

### Codex Cloud

The [current Cloud environments guide](https://learn.chatgpt.com/docs/environments/cloud-environments), inspected on December 11, 2026, describes a distinction between a reusable published environment and the VM/workspace used by an individual task.

A published environment captures a prepared setup for reuse. New tasks start with separate working files from the prepared environment; reopening an existing task continues with its saved files, including uncommitted changes and installed tools. This makes it possible to prepare a Symfony or Nuxt development environment once and use it across independent tasks.

The older [Codex Cloud (Legacy) documentation](https://learn.chatgpt.com/docs/environments/cloud-environment) describes a container-based setup for legacy Code Review and integrations. Do not generalize its implementation or secret handling to the current cloud product.

Cloud execution does not automatically imply access to every service a local developer uses. Configure the required repositories, dependencies, startup procedures and permitted access. Review shared environment credentials and cloud identities before publishing a template.

### GitHub Actions: a familiar precedent

The [GitHub-hosted runners documentation](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners) describes new VMs for most hosted runners, with single-CPU runners using containers on shared VMs. CI jobs normally have their own execution context.

The same reasoning applies to agent tasks: a defined starting state, controlled execution, and explicit outputs. But an agent's successful local checks are not a replacement for independent CI or review.

## Shared definition, dedicated instance

A useful principle is to share the environment definition, not the mutable execution state.

| Shared definition or controlled resource | Task-specific state |
| --- | --- |
| Runtime image and version requirements | Running processes and containers |
| Setup and startup scripts | Working checkout and changes |
| Dependency lockfiles | Writable installed dependency trees |
| Test fixtures | Instantiated test database and queue state |
| Security policy | Scoped credential instances and permissions |
| Project instructions (AGENTS.md, CLAUDE.md) | Task instructions and execution evidence |
| CI rules | Task logs and validation results |

A dependency cache can safely be shared if it is designed for concurrent use and protected from poisoning or unintended modification. There is no requirement to download every package from scratch. Equally, a published environment or a warm cache is not proof of reproducibility: record the relevant versions and verify the actual starting state.

A practical lifecycle is:

1. **Provision:** select the task, starting revision, environment definition and required permissions.
2. **Prepare:** install dependencies, create required test services and verify that the setup works.
3. **Execute:** allow the agent to make and test changes within the task's boundaries.
4. **Preserve:** save the diff or commits, checks and relevant logs before retiring the workspace.
5. **Integrate:** review and independently validate the change against the intended target branch.
6. **Retire:** remove temporary services, state and access once the task no longer needs them.

An environment can persist while a task is paused or awaiting follow-up. Dedicated does not necessarily mean a fresh instance on every message. Disposable means it can eventually be recreated or discarded without losing essential accepted work.

## Applying the pattern in an organization

For one developer, manually creating worktrees and remembering which database to use may be manageable. When a team launches many agent tasks, the process should not depend on every developer remembering the same setup steps.

A reasonable team standard is a versioned environment definition with documented bootstrap commands, test service conventions, approved permissions and cleanup practices. Developers should be able to start a task using a known configuration without reconstructing the environment manually.

For a Symfony/Nuxt project, separate lightweight frontend-only tasks from backend integration tasks. Reuse shared instructions and images, but provision dedicated databases or Redis namespaces only where they are required and genuinely isolated. If using a shared Redis server, a naming convention alone is insufficient if an agent can issue commands that clear the entire server.

The human remains responsible for task scope, permission policy, risk classification and acceptance of results. An agent can provision approved resources, run checks, produce commits and report blockers, but should not independently grant itself production access or change team-wide policies to make a task pass.

### Example agent instruction

The following is an illustrative instruction for an agent entering a prepared task environment, not a substitute for enforcement:

> Implement the requested API change in the assigned task worktree. Check that the starting Git revision and test database correspond to this task. Use only the dedicated test services. Run the relevant tests and report the changed files, commands, results and any checks you could not run. If a necessary dependency or service is missing, report the blocker or use the approved setup procedure; do not switch to a shared or production service. Leave the changes available for review and do not merge them.

A short project rule in AGENTS.md or CLAUDE.md can establish the same expectation for recurring tasks. Prefer technically enforced credentials, network and filesystem restrictions over relying solely on instructions.

### Evaluating whether it works

The useful evidence is not simply that a tool says isolation is enabled. Check whether:

- The task starts from the intended revision and has the expected runtime.
- An unrelated task cannot overwrite its checkout or corrupt its test state.
- An attempted operation outside the intended authority is actually denied where required.
- The resulting diff contains only the intended task changes.
- Tests run in the correct environment, with actual results and failures preserved.
- The change passes independent integration checks after being combined with other work.

An optional small experiment is to create two worktrees for unrelated changes and run their tests separately. If they use integration services, inspect the connection configuration and verify that resetting the database for one task does not affect the other. This is an optional practical check, not an experiment executed during the learning session.

## Trade-offs, failure modes and when not to use it

The main expected benefits are fewer accidental conflicts, more reliable evidence, smaller blast radius and easier parallelism. These are engineering expectations, not measured productivity gains from our session.

Isolation has costs: provisioning latency, dependency installs, compute and storage, configuration maintenance, stale snapshots, and additional cleanup. Parallel agents may saturate the same host's CPU or memory even when their files are separate. A dedicated VM for every README correction is usually unnecessary.

Common mistakes include:

- Treating a branch or worktree as an authorization boundary.
- Isolating files but leaving writable database, queue or search state shared.
- Providing broad Docker daemon, SSH or cloud credentials to an ostensibly restricted agent.
- Reusing an old environment without checking its revision or dependency versions.
- Deleting a task workspace before preserving its changes and evidence.
- Assuming independent passing tests establish compatibility between concurrent changes.
- Requiring an identical full infrastructure stack for every task class.

Measure setup time, infrastructure cost, failures caused by environment conflicts, time spent debugging those failures, and completed accepted changes. The best setup is not the most isolated or complex one in the abstract. It is the least costly setup that provides the operational and security properties required by the task.

For a single sequential, low-risk task, an existing local workspace may be reasonable if its state is understood, the developer is not editing concurrently, and the authority is appropriate. For independent autonomous tasks, the case for separate mutable state becomes substantially stronger.

## Sources and further reading

The sources below were inspected on December 11, 2026. Product documentation is time-sensitive; recheck current behavior before adopting specific features.

- [Git — git-worktree documentation](https://git-scm.com/docs/git-worktree): linked working trees, shared metadata and lifecycle commands.
- [Docker Compose — Specify a project name](https://docs.docker.com/compose/how-tos/project-name/): project namespaces for parallel development and CI.
- [Docker Engine — Security](https://docs.docker.com/engine/security/): namespaces, resource controls and daemon attack surface.
- [Anthropic — Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees): worktree creation, shared settings, ignored files and subagent isolation.
- [OpenAI — Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments): prepared environments, task-specific VMs and saved state.
- [OpenAI — Codex Cloud (Legacy)](https://learn.chatgpt.com/docs/environments/cloud-environment): legacy container-based environments and integrations.
- [GitHub — GitHub-hosted runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners): fresh runner environments and exceptions.

This note is a synthesis of the inspected engineering sources. No benchmark or live infrastructure experiment was conducted in the session.
