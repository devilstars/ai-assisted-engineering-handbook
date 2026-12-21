---
title: "Gas Town on Gas City"
tags:
  - ai-engineering
  - multi-agent
  - orchestration
  - gas-town
  - gas-city
  - beads
last_verified: 2026-12-09
---

# Gas Town on Gas City

[Learning roadmap](../../ROADMAP.md)

Gas Town on Gas City is an approach to organizing AI-assisted software development in which a fleet of coding agents operates through a persistent, supervised workflow rather than a collection of manually managed chat sessions. Its practical value is reducing the coordination work that otherwise falls on an engineer as more agents execute tasks concurrently.

The central idea is not to make a single agent smarter. It is to make the work independent of any particular agent session, establish explicit dependencies and responsibilities, and coordinate execution and integration through an orchestration system.

## The mental model: from sessions to a software factory

Consider a Content Library feature in a Symfony/Nuxt monorepo. The team needs an approved functional specification, an OpenAPI contract, backend implementation, shared UI components, a TypeScript SDK update, frontend integration and verification.

Without orchestration, an engineer might launch several Claude Code or Codex sessions in separate Git worktrees. The engineer then assigns tasks, communicates changes to the API contract, checks which dependencies are ready, recovers interrupted sessions, reviews results and coordinates merges. The agents execute work, but the human is effectively the orchestrator.

With Gas Town on Gas City, the engineer defines the process and boundaries. A coordinating agent can help decompose the work, a persistent ledger records tasks and dependencies, workers execute ready tasks, and the platform supervises sessions and drives configured workflows forward.

| Manual multi-agent development | Orchestrated development |
|---|---|
| Start each session | Define session lifecycle and capacity |
| Assign each task manually | Define work routing and dependencies |
| Relay context between sessions | Maintain shared, versioned artifacts |
| Recover interrupted sessions | Define recovery and retry policy |
| Manually coordinate branches | Define an integration process |
| Inspect each agent's progress | Observe workflow state and exceptions |
| Decide acceptance case by case | Establish quality gates and escalation rules |

Product intent, architectural trade-offs and accountability remain human responsibilities. The system can execute an agreed process; it cannot establish that the process is appropriate merely by executing it successfully.

## Three projects, three layers

The names are easy to confuse because Gas Town originally contained its own orchestration machinery.

| Component | Purpose |
|---|---|
| **Gas Town** | An opinionated organizational model for agent development, with specialized roles and workflows |
| **Gas City** | A configurable orchestration platform and SDK for building agent-based software factories |
| **Beads** | A durable, versioned work ledger for tasks, relationships and progress |
| Claude Code, Codex and other providers | Coding-agent processes that perform the actual work |

An analogy is a reusable application framework and a specific application built on it. Gas City provides the infrastructure; Gas Town supplies a particular organizational design. Beads supplies durable state. The coding agents supply reasoning and tool execution.

Gas City is not a replacement for Codex or Claude Code. Its [official repository](https://github.com/gastownhall/gascity) describes support for these and other providers, with runtime options including tmux, subprocess, ACP and Kubernetes.

## Historical and current architecture

- October 2025: Beads emerged as a coding-agent memory and work-tracking system.
- January 1, 2026: Steve Yegge open-sourced the original Gas Town.
- April 2026: Gas City emerged as a more general, composable orchestration platform.
- June 18, 2026: Gas City 1.3 introduced explicit provider catalogs and pinned pack imports. The Gas Town pack moved to a separate repository.
- October 5, 2026: Gas City 1.5.0 was released as a stable version.

Yegge now describes the original Gas Town as retired and Gas City as its successor in his [Gas Town retrospective](https://www.yegge.ai/gastown). This is not a reason to consider the continuing Gas City project retired as well.

As checked on December 9, 2026, the public [release page](https://github.com/gastownhall/gascity/releases) confirmed 1.5.0. The [release workflow](https://github.com/gastownhall/gascity/actions/workflows/release.yml) showed a successful 1.5.1 run on October 24, but the [project dashboard](https://github.com/gastownhall/gascity/wiki/Dashboard) dated December 6 listed 1.5.1-rc1. Final public availability of 1.5.1 was therefore not conclusively established during the research. The [official pack registry](https://registry.gascity.com/) listed the Gas Town pack at 0.1.13. Engine and pack versions are independent.

The modern approach is to use Gas Town as configuration on Gas City, rather than assume that the original `gt` commands and directory layout still apply to the successor platform. The [migration guide](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/coming-from-gastown.md) and [changelog](https://github.com/gastownhall/gascity/blob/main/CHANGELOG.md) explain the distinction. Gas City is MIT-licensed; that does not make model inference or infrastructure free.

## Gas City's six primitives

The [architecture overview](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/how-gas-city-works.md) describes six composable concepts.

| Primitive | Meaning | Example |
|---|---|---|
| Agent | Configured worker with a provider, prompt and scope | Symfony developer using Claude Code |
| Bead | Durable record representing a unit of work | Implement content search endpoint |
| Formula | Reusable description of how work should proceed | Implement, test, review and integrate |
| Rig | Registered project, usually a Git repository | Application monorepo |
| Pack | Reusable configuration bundle | Backend delivery workflow |
| Event | Observable notification of activity | Session interruption or task completion |

A **City** is a configured deployment with local settings and imported packs. A monorepo can be a single Rig even if multiple workers own different packages. Repository boundaries and responsibility boundaries need not coincide.

An **Order** can trigger a formula on a schedule or in response to activity. It is a useful mechanism for recurring maintenance but need not be introduced for ordinary feature development.

Underneath these concepts, the orchestrator manages sessions and workflow progress, the bead store maintains durable state, and an event mechanism exposes activity. The control loop works through shared state rather than relying exclusively on callbacks from a live agent. This separation is important for recovery.

### Agent versus session

An agent definition describes a role, whereas a session is a running process executing that role. A configured worker pool may have several concurrent sessions, with capacity adjusted to queued work and configured limits.

This means that the agent's identity and its work need not disappear when an individual model process exits. It also means that adding another role does not intrinsically require another always-running LLM session.

### Beads: persistent memory of work

A bead has an identity, type and status, for example open, in progress or closed. The ledger can represent tasks, dependencies, communication and other orchestration records. A **convoy** is a way to track related work together.

The valuable distinction is between transient reasoning context and durable engineering state. A worker can record decisions, references and progress so that another session can continue without replaying the entire conversation.

For example, after a backend agent commits a completed API change, the next worker should be able to recover the task identifier, accepted contract, commit reference, test results and outstanding issues. Simply remembering that the task is marked closed is insufficient.

The recent architecture documentation also distinguishes the work ledger from local infrastructure state in newly configured cities. Not every workflow record necessarily lives in the same Beads database. Version 1.5.0 moved ownership of the Dolt process for new cities to Beads. Older deployments may differ. Avoid relying on historical descriptions of JSONL storage or a particular directory structure as universal current behavior.

Beads is not a substitute for source control, specifications, test evidence or an authoritative organizational issue tracker. It can complement those systems, provided task ownership and synchronization are clearly defined.

## Gas Town roles

The original model uses memorable names for specialized responsibilities. The modern platform makes these roles configurable rather than hardcoding them into the orchestration engine.

| Role | Original responsibility | Gas City interpretation |
|---|---|---|
| Mayor | Global coordinator and human point of contact | Configured planning and coordination agent |
| Polecat | On-demand worker, often operating in a worktree | Transient or scalable worker pool |
| Witness | Per-project worker lifecycle supervision | Optional observer role using events and lifecycle mechanisms |
| Refinery | Merge queue and integration | Configured post-processing or integration workflow |
| Deacon | Background watchdog and infrastructure supervision | Built-in health reconciliation, with optional agent assistance |
| Crew | Persistent workers for longer-running work | Named persistent sessions |
| Dog | Infrastructure and support work | Scripts, orders or specialized utility agents |

Sources: [original Gas Town overview](https://github.com/gastownhall/gastown/blob/main/docs/overview.md) and [Coming from Gas Town](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/coming-from-gastown.md).

These names are not required for every City. If your process needs a backend worker and an independent reviewer, those can be the configured roles. You do not need to recreate the entire original hierarchy.

A particularly transferable design lesson is to avoid using LLMs for operations that conventional code can perform reliably.

| Operation | Appropriate mechanism |
|---|---|
| Check whether a process is alive | Runtime supervision |
| Determine which dependencies are ready | Orchestrator |
| Run PHPUnit or TypeScript checks | Script |
| Validate an API contract | Validator |
| Interpret ambiguous requirements | Agent, escalating to a human when needed |
| Investigate semantic defects | Independent reviewer plus tests |
| Accept a change to authorization policy | Accountable human |

## Formulas: from instructions to executable workflows

A single coding agent can receive a prompt containing several stages:

```markdown
Implement the Content Library API against the approved contract.
Write tests, review the implementation and fix discovered issues.
Report the final evidence.
```

The sequence is managed by the model itself. It may skip verification, lose context or decide that incomplete work is finished.

Gas City distinguishes formula v1, where a workflow runs within a session, from formula v2, where the platform can coordinate a graph of work across multiple sessions. The latter is a significant architectural difference from the original Gas Town. See the [migration guide](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/coming-from-gastown.md).

For the illustrative Content Library feature, the graph could be:

- Approve the OpenAPI contract.
  - Implement the Symfony API, then execute backend integration tests.
  - Independently implement shared UI components.
  - Generate or update the TypeScript SDK from the approved contract.
- Implement the Nuxt integration once the SDK and required components are ready.
- Run end-to-end checks against the actual API and frontend.
- Conduct independent review of the integrated change.
- If checks fail, route corrections to the responsible worker and repeat affected checks within a bounded retry policy.
- Present the verified result for acceptance.

This is a conceptual workflow, not a built-in Gas City formula or a tested deployment.

A managed graph externalizes dependencies, readiness and task progress. It does not guarantee that the semantic instructions of a step are followed. A deterministic gate should evaluate actual evidence where possible, rather than trusting an agent's assertion that tests passed.

## Packs and configuration

A pack bundles reusable definitions such as agent prompts, formulas, orders, skills, commands, MCP configuration and support scripts. A City is itself a local root pack that can import shared packs.

The [official pack guide](https://github.com/gastownhall/gascity/blob/main/docs/guides/understanding-packs.md) shows a minimal example of a versioned pack and associated reviewer configuration. A representative structure is:

```text
review-pack/
  pack.toml
  agents/
    reviewer/
      agent.toml
      prompt.md
  formulas/
    review.toml
```

The following configuration fields come from that guide; these excerpts alone are not a complete runnable setup.

```toml
# pack.toml
[pack]
name = "review-pack"
schema = 2
version = "1.0.0"
```

```toml
# agents/reviewer/agent.toml
scope = "city"
provider = "codex"
default_sling_formula = "review"
```

The provider alias must be configured and the referenced formula must exist. Since version 1.3, explicit provider catalogs and pinned imports are important; consult the documentation corresponding to your installed version.

The [official packs repository](https://github.com/gastownhall/gascity-packs) contains separately maintained workflows for Gas Town, BMAD, Superpowers, PR review and other capabilities. Pack composition means that choosing Gas City as an execution platform does not force a single delivery methodology.

Version the imported definitions and review the changes to their prompts, scripts, permissions and dependencies before upgrading. A content hash proves which pack version was imported, not whether its behavior is safe or correct.

## A practical operating model

For the Content Library example, a human could agree on the specification and API compatibility rules, then provide a coordinating agent with an instruction such as:

```markdown
Decompose the approved Content Library specification into independently
verifiable tasks.

Use the approved OpenAPI contract as the interface between backend and SDK.
Keep implementation work in isolated branches. Record task dependencies,
artifact references and acceptance criteria in the shared work ledger.

Do not change the contract, authorization policy or persistence design
without explicit approval. Escalate conflicting requirements.

Require automated checks and an independent review of the integrated result.
Stop after the agreed retry limit and report unresolved failures.
Do not merge or deploy without the required authorization.
```

This is an illustrative role prompt, not a tested built-in Gas Town prompt. Important restrictions should also be enforced outside the prompt with appropriate tool permissions, CI requirements and branch protection.

A useful genuine example is the [PR pipeline pack](https://github.com/gastownhall/gascity-packs/blob/main/pr-pipeline/README.md). Its documented formulas include planning, blast-radius analysis, outgoing PR review and a pre-push readiness process. The shipping workflow stops at a report; the caller retains control over pushing or opening a PR. Another documented workflow can optionally open a PR when explicitly configured. These are author-side workflows, not a universal incoming-PR merge policy.

This is a practical distinction between delegating evidence collection and delegating authority to accept a change.

## Recovery, integration and quality

Persistent orchestration helps recover execution after interruption, but a durable task record alone does not ensure durable code changes. A reliable workflow also needs recoverable commits or workspace state, clear ownership and recorded evidence.

Consider a worker that crashes after implementing an endpoint but before completing the handoff. A restarted or replacement session should inspect the actual repository state, determine what has already happened and resume or repair the work. Blindly rerunning a stage may duplicate side effects or discard useful changes. Idempotent operations, bounded retries and explicit checkpoints for external effects are engineering recommendations, not guaranteed properties of every Gas City formula.

Git worktrees avoid simultaneous edits in the same checkout, but they do not prevent semantic conflicts. Two agents can independently modify different files and still break a shared contract. Integration must check the combined result against a known revision. A merge queue coordinates integration; it does not establish semantic correctness by itself.

Likewise, an event stream and task ledger are useful operational evidence, not automatically a complete audit trail. High-assurance workflows should preserve the relevant specification and configuration versions, model/provider identity where available, commit hashes, check results, review findings and acceptance decisions.

The same boundaries apply to security: repository isolation is not a security sandbox. Review tool permissions, credentials, network access and deployment privileges separately. Agents should not receive production access merely because they participate in a development workflow.

## Relationship to other engineering techniques

Gas Town is best understood as an operational example that brings several familiar techniques together.

| Technique | Application |
|---|---|
| Git worktrees and parallel subagents | Isolated concurrent execution |
| Branch-and-merge orchestration | Integration of worker outputs |
| Hierarchical agent teams | Specialized responsibility and coordination |
| Shared memory | Durable work records and shared artifacts |
| Agent loops and harness engineering | Supervision, retries and recovery |
| Reusable workflows | Formulas |
| Plugins and bundles | Packs |
| Quality gates and blast-radius control | Acceptance checks and constrained execution |
| Version Every Thing | Versioned workflow definitions and evidence |
| Reproducibility units and audit trails | Traceable inputs, actions and outputs |
| Human-in-the-loop | Escalation and authority boundaries |

Other tools operate at different levels. GitHub Spec Kit and OpenSpec focus on specification-based delivery; BMAD provides roles and a delivery methodology; Tessl focuses on specifications and agent context. Gas City focuses on executing and supervising multi-agent work. These are not necessarily mutually exclusive choices.

A smaller alternative is to use two or three agents with Git worktrees, repository instructions, an issue tracker and CI. Beads alone can add durable work tracking without requiring a full orchestration platform. The choice should reflect the actual coordination bottleneck rather than a desire to maximize the number of agents.

## Failure modes and trade-offs

More agents do not imply proportionally greater productivity.

- **Bad decomposition:** workers operate efficiently on the wrong tasks or incompatible assumptions.
- **Verification debt:** implementation throughput exceeds the ability to verify changes.
- **Integration bottlenecks:** individually successful branches accumulate faster than they can be integrated.
- **Retry storms:** agents repeatedly attempt an unsatisfiable task and consume tokens.
- **Context drift:** task records or instructions become stale relative to the specification.
- **Model changes:** a workflow tuned to one provider or model can become brittle after an upgrade.
- **Operational overhead:** debugging the orchestrator and maintaining packs becomes a separate engineering responsibility.
- **Cost:** planning, supervision, implementation and review all consume resources.

The independent [Orchestrator's Toolkit survey](https://readorchestrator.com/toolkit/?v=20261121-book2), November 2026, reports that Yegge encountered difficulties with the original Gas Town after a model change and switched to a specialized harness. That is a report about his deployment, not proof that every Gas Town installation failed or that Gas City cannot work. The original author's retrospective confirms the retirement and successor relationship.

The session did not find independent, reproducible measurements establishing that Gas City reliably reduces the cost of accepted changes or improves productivity for typical engineering teams. Project activity and release numbers are not evidence of such outcomes.

## When to use it — and when not to

Consider a platform like Gas City when a stable process already exists, work can be divided into bounded tasks, reliable tests and acceptance criteria are available, and manual coordination is an observed bottleneck. Session recovery and recurring background work can make persistent orchestration especially valuable.

It is likely excessive when only one or two agents are active, requirements change continuously, most tasks demand architectural judgment, tests are unreliable, or human review is already the limiting factor.

For a small full-stack team, a reasonable optional experiment is a bounded workflow for several independent low-risk bug fixes. Compare it with the existing manual worktree-and-review workflow. Keep merge and deployment authority separate, cap concurrency and retries, and measure:

- Lead time to an accepted change, not just generated code.
- Human coordination and review time.
- Rework and failed verification attempts.
- Cost per accepted change, including orchestration overhead.
- Recovery effort after interrupted execution.
- Defects discovered after integration.

This experiment was proposed, not executed. No proprietary repository or running Gas City instance was examined in the session.

## Key takeaway

Gas Town is an organizational design for persistent agent development. Gas City makes that design configurable and provides the execution infrastructure. Beads makes work state independent of individual model sessions.

The important transition is from manually directing sessions to engineering the process in which sessions operate. This is valuable only if the resulting system produces accepted, verifiable changes at a sustainable cost. Automation does not transfer accountability away from the engineer.

## Sources / Further reading

Sources inspected during the learning session on December 9, 2026, unless otherwise noted:

- [Gas City — official repository](https://github.com/gastownhall/gascity): platform capabilities, supported providers and runtimes.
- [How Gas City Works](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/how-gas-city-works.md): primitives, execution model and durable state.
- [Coming from Gas Town](https://github.com/gastownhall/gascity/blob/main/docs/getting-started/coming-from-gastown.md): role mapping and formula generations.
- [Gas Town — original architecture overview](https://github.com/gastownhall/gastown/blob/main/docs/overview.md): historical roles and convoys.
- [Understanding Packs](https://github.com/gastownhall/gascity/blob/main/docs/guides/understanding-packs.md): configuration and import model.
- [Gas City changelog](https://github.com/gastownhall/gascity/blob/main/CHANGELOG.md): particularly the June 18, 2026 version 1.3 migration.
- [Gas City releases](https://github.com/gastownhall/gascity/releases): version 1.5.0, October 5, 2026; [release workflow](https://github.com/gastownhall/gascity/actions/workflows/release.yml) and [dashboard](https://github.com/gastownhall/gascity/wiki/Dashboard) provide the conflicting 1.5.1 status described above.
- [Gas City packs](https://github.com/gastownhall/gascity-packs) and [registry](https://registry.gascity.com/): reusable workflows and versioned releases.
- [PR pipeline pack](https://github.com/gastownhall/gascity-packs/blob/main/pr-pipeline/README.md): concrete author-side review and readiness workflows.
- [Steve Yegge — Gas Town](https://www.yegge.ai/gastown): creator's retrospective and historical context.
- [The Orchestrator's Toolkit — Living Survey](https://readorchestrator.com/toolkit/?v=20261121-book2), November 2026: independent comparative analysis and limitations.

Documentation on the main branch may evolve beyond released versions. The note records the architecture examined during this session rather than certifying an installation or benchmarking a production deployment.
