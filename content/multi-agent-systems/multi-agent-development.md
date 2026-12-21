---
title: "Multi-Agent Development"
tags:
  - ai-engineering
  - multi-agent
  - agent-orchestration
  - software-delivery
last_verified: 2026-12-07
---

# Multi-Agent Development

[Learning roadmap](../../ROADMAP.md)

Multi-agent development is an engineering approach in which several AI agents contribute to a shared software task, with their work coordinated, integrated, and verified.

The reason it matters is easy to see once a coding agent starts working across a large project. A single agent may have to understand the backend, API contracts, SDK, frontend, tests, and deployment constraints in one long session. Several agents can distribute this workload, explore different areas independently, and provide independent checks. But they also introduce coordination and integration problems that a single agent does not have.

**The goal is not to maximize the number of agents. It is to maximize the amount of independent, controlled, verifiable work.**

This note covers the foundations of multi-agent development, rather than a complete implementation guide for agent orchestration infrastructure. Its focus is scaling beyond one agent while maintaining reviewability, reproducibility, and boundaries.

## From one agent to a team

Imagine a monorepo containing a Symfony API, an OpenAPI contract, a TypeScript SDK, a Nuxt application, and shared UI components. The task is to implement a tracking history feature for water, weight, and activity records.

With one coding agent, a reasonable workflow is:

1. Analyze requirements.
2. Define the API contract.
3. Implement the Symfony endpoint.
4. Generate or update the SDK.
5. Implement the Nuxt frontend.
6. Verify the integrated feature.

The agent has continuity: it can remember why it made a decision earlier and use that decision later. The disadvantages are a growing context, predominantly sequential work, potential loss of earlier constraints, and the possibility that the same incorrect assumption influences implementation and review.

With several agents, the workflow might instead be:

1. Clarify requirements and approve the shared API contract.
2. In parallel, assign backend implementation, frontend implementation against contract-aligned mocks, and independent test design.
3. Integrate backend and frontend changes, generate the SDK at the appropriate dependency boundary, and replace mocks with the real API.
4. Run combined checks and review the integrated result.

| Worker | Responsibility | Required input |
|---|---|---|
| Backend agent | Implement the Symfony API and backend tests | Approved API contract and domain invariants |
| Frontend agent | Implement Nuxt UI against mocks | Same contract and appropriate SDK interface or mock adapter |
| QA agent | Design or implement independent acceptance checks | Specification and expected behavior |
| Integrator | Regenerate SDK where needed, connect layers, run integrated checks | Completed changes and evidence |

This is an illustrative workflow, not an executed experiment. SDK generation may instead happen before frontend implementation if the frontend needs the generated types. The actual dependency graph determines the order.

The crucial difference is not the number of instances running. It is how responsibility, dependencies, and integration are managed.

Launching three agents with the same instruction to implement the entire feature is not equivalent to dividing the work. They may duplicate implementation, make incompatible decisions, or overwrite each other's changes.

## Three distinct reasons to scale

### Parallel execution

Parallel execution reduces elapsed time when work can be performed independently.

Suppose a release requires four reviews: backend security, frontend compatibility, SDK contracts, and test coverage. Each takes ten minutes in an illustrative scenario.

| Approach | Elapsed time | Total worker effort |
|---|---:|---:|
| One agent sequentially | 40 minutes | 40 agent-minutes |
| Four concurrent agents, then five minutes of synthesis | 15 minutes | At least 40 agent-minutes, plus synthesis |

The illustrative speedup is 40 / 15 = 2.67 times. The total amount of work has not fallen by that factor. Additional prompts, coordination, and review can increase it.

Distinguish wall-clock time from resource consumption. Shorter elapsed time is useful when latency matters, but spending more tokens to finish earlier is not automatically economical.

### Context scaling

A second reason is to distribute the information that agents need to process. Consider investigating unit handling across a large codebase:

- One agent inspects storage, Symfony entities, normalization, converters, and API behavior.
- Another inspects SDK types, Nuxt state, and display units.
- A third examines tests, edge cases, and invariants.

Each worker maintains a focused context and returns relevant findings and references. The coordinating agent reconciles these findings without needing every intermediate tool result.

This is related to context engineering, progressive disclosure, and context compaction. Delegation serves partly as an information-processing boundary.

Separate context windows are not one giant shared context. Five workers with 200,000-token contexts do not behave like a single agent with a million-token context. Information is distributed, and a worker cannot automatically rely on everything another worker knows. Summaries can also omit important details.

### Independent reasoning and verification

A third reason is improved quality through a fresh perspective.

| Role | Responsibility |
|---|---|
| Implementer | Make the change and run local checks |
| Reviewer | Inspect the diff for defects, regressions, and compatibility issues |
| Verifier | Evaluate the specification and acceptance criteria against actual behavior |

These roles need not run simultaneously. A reviewer can start after the implementation finishes. This is still a multi-agent workflow.

A fresh reviewer context can reduce anchoring on the implementer's decisions. Give the reviewer the specification and diff rather than only the implementer's explanation. Ask for concrete findings supported by code or reproducible tests.

Independence is not guaranteed simply because another instance is involved. Two instances of the same model can share blind spots, and even different models can agree incorrectly. Agent agreement is not a substitute for executable verification.

## Coordination architectures

Multi-agent development is a broad engineering practice, not the name of one product feature. The following architectures are useful mental models rather than universal vendor terminology.

### Independent sessions with a human coordinator

A developer runs separate Codex or Claude Code sessions, assigns tasks, and integrates their results. For example, one session implements a backend ticket while another develops an independent UI component and a third reviews a different pull request.

No specialized orchestration framework is required. The human maintains the work plan, handles dependencies, and decides which changes to accept.

This is often the simplest starting point when tasks are genuinely independent.

### Orchestrator and subagents

A parent or main agent divides work into focused assignments, starts workers, receives their results, resolves inconsistencies, and synthesizes an answer or implementation.

The human can delegate routine decomposition and coordination, while retaining control of the goal, architectural constraints, and approval policy.

This pattern is especially useful for repository exploration, parallel diagnosis, and independent review. A worker's context can be smaller and more relevant than the parent's.

### Collaborative agent teams

Workers can coordinate directly, exchange findings, communicate changes, negotiate dependencies, and potentially use a shared task list. A lead agent may still coordinate the overall effort.

This is more flexible when workers need ongoing interaction, but the additional communication creates overhead and failure modes. A team can waste time discussing a decision or proceed on contradictory assumptions despite exchanging messages.

| Architecture | Primary coordinator | Typical use |
|---|---|---|
| Independent sessions | Human | Independent tickets or alternative implementations |
| Orchestrator and subagents | Main agent | Focused research, diagnosis, review, bounded implementation |
| Collaborative team | Lead agent and workers | Work requiring discussion and cross-task coordination |

The boundaries between these patterns depend on the product. Some subagent implementations also support direct worker-to-worker messaging.

## Coordination is the central engineering problem

Suppose a backend agent independently chooses this API response:

```json
{
  "amount": 750,
  "unit": "ml"
}
```

The frontend agent independently assumes this form:

```json
{
  "value": 0.75,
  "unit": "l"
}
```

Both may pass their own tests. Git may merge the changes cleanly. Yet the integrated system fails because the agents disagree on the contract.

This is a **semantic conflict**: a conflict in intended behavior or assumptions, not necessarily in the text of the source files.

| Textual conflict | Semantic conflict |
|---|---|
| Competing edits to the same lines | Incompatible interfaces, assumptions, or business rules |
| Often detected by Git | May survive a clean merge |
| Resolved through source reconciliation | Requires behavior and contract reconciliation |
| Usually obvious in the affected files | May span different packages or repositories |

An October 2026 study, [Passes Alone, Fails Together](https://doi.org/10.1145/3842650.3843171), distinguishes integration-only failures from failures already present in isolated patches. Its constructed Django-helper tasks exposed frequent interference, while mined real pull-request pairs showed very little detected interference. The constructed rates should not be treated as estimates of how often failures occur in production.

Git worktrees solve a different problem: they isolate working directories so parallel agents do not overwrite the same local files. They do not ensure that independently implemented behavior remains compatible. Worktrees also do not, by themselves, isolate external resources such as databases or services.

### Make dependencies explicit before parallelizing

The most useful question is: can a worker complete its task without waiting for another worker to make an unresolved decision?

An approved OpenAPI specification can remove some of the dependency between Symfony backend and Nuxt frontend implementation. It cannot remove a dependency on a still-undecided authentication policy or data model.

A practical approach is to:

1. Establish the feature's intended behavior and cross-cutting invariants.
2. Identify interfaces and decisions shared across tasks.
3. Resolve blocking decisions before parallel implementation.
4. Assign bounded ownership over changes.
5. Require workers to report contract changes or blockers instead of silently improvising.
6. Integrate and run checks against the combined result.

Ownership should follow meaningful engineering boundaries rather than arbitrarily dividing files. A worker should have room to solve its task without being authorized to redesign unrelated parts of the application.

If an interface needs to change, coordinate that change before downstream consumers continue under stale assumptions.

### Earlier engineering practices become more important

| Practice | Why it matters with several agents |
|---|---|
| Specification-based delivery | Establishes shared intended behavior |
| Invariants | Express non-negotiable rules that apply across workers |
| Narrow API surfaces | Reduce coupling and coordination requirements |
| AGENTS.md and equivalent project instructions | Give workers consistent engineering guidance |
| Shared engineering artifacts | Preserve decisions beyond individual agent contexts |
| Feedback loops | Detect incorrect local behavior early |
| CI/CD verification | Detect failures in the combined implementation |
| Harness engineering | Controls execution, permissions, and evaluation |

A useful design principle is to put durable decisions in reviewable artifacts, not only in transient conversations. A specification, API contract, or decision record can serve as a shared reference. It is not useful if different workers read different versions or if the artifact is ambiguous.

Humans remain responsible for product intent, major architecture and risk decisions, authorization to perform sensitive actions, and the acceptance of consequential changes. Routine research, bounded implementation, and checks can be delegated under explicit constraints.

## What research tells us about scaling

The evidence does not support a universal rule that more agents produce better software. Results depend on the structure of the task, baseline model competence, verification quality, and coordination architecture.

### Parallel research can benefit substantially

Anthropic's [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), published June 13, 2025, describes an Opus 4 lead with Sonnet 4 workers. The multi-agent setup improved performance by 90.2% relative to a single Opus 4 on an internal research evaluation.

The result concerns research tasks requiring broad searches, not software implementation. The useful lesson is that independently explorable branches of a problem are good candidates for delegation.

### Coding collaboration has a coordination cost

[CooperBench](https://arxiv.org/abs/2601.13295), January 19, 2026, evaluated more than 600 collaborative coding tasks across 12 open-source libraries. In this benchmark, cooperating agents achieved roughly 30% lower success rates on average than agents completing both assigned features individually.

The researchers identified weaknesses in message quality, adherence to commitments, and expectations about teammates. This is evidence of coordination difficulties in the tested configurations, not a prediction for every modern agent team.

### Additional subagents can be expensive for modest gains

[When Are Parallel Subagents Effective for Coding?](https://arxiv.org/abs/2611.33893), November 25, 2026, compares individual agents and delegated teams on repository-construction tasks. The study includes several Codex model generations and a smaller Claude Code replication.

For randomly selected tasks, the authors report about 1–5 percentage points of additional hidden-test success at up to 3.8 times the cost of a single agent. Benefits were larger on some hard tasks.

They identify three mechanisms associated with the improvements: self-checking, fresh context, and modularity. In some comparisons, explicitly encouraging the single agent to check its work or restarting it with a clean context recovered much of the benefit more cheaply.

This is a recent preprint concerning program construction from specifications, not a representative measurement of all professional maintenance work. Its results suggest testing cheaper alternatives before adding workers.

### Task structure matters more than team size alone

[Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296), December 9, 2025, compares 180 configurations across several agent architectures and benchmarks. Centralized coordination helped on certain parallelizable tasks, while the tested multi-agent setups degraded performance on sequential reasoning tasks.

This is not primarily a coding benchmark. Its importance here is that the advantage of an agent architecture depends on task properties rather than simply the available number of workers.

### Practical implication

Use evidence from your own task class. Compare a strong single-agent baseline and a small team under similar requirements. Include elapsed time, consumption or cost, correctness of integrated behavior, rework, and human review effort.

Do not compare only how quickly workers report completion. Compare how quickly a trustworthy result can be accepted.

## A simple model of scaling

An intuitive extension of Amdahl's law illustrates why adding agents has diminishing returns.

```text
T(N) ≈ Ts + Tp / N + Tc(N)
```

- Ts: sequential work that cannot be distributed.
- Tp: ideally parallelizable work.
- N: number of agents.
- Tc(N): elapsed overhead from coordination and integration.

For an illustrative 100-minute task with 30 minutes sequential work, 70 minutes parallelizable work, and five minutes of overhead per additional worker:

| Agents | Sequential | Parallel | Coordination | Total minutes |
|---:|---:|---:|---:|---:|
| 1 | 30 | 70 | 0 | 100 |
| 2 | 30 | 35 | 5 | 70 |
| 3 | 30 | 23.3 | 10 | 63.3 |
| 4 | 30 | 17.5 | 15 | 62.5 |
| 5 | 30 | 14 | 20 | 64 |
| 10 | 30 | 7 | 45 | 82 |

Four workers are best among the listed configurations, but only under these assumptions. This is not a measured AI-agent performance model.

Actual work is often uneven, dependencies form a critical path, workers can fail, and the cost of communication may grow nonlinearly. The model is useful for reasoning about trade-offs, not forecasting precise delivery times or spend.

## Codex and Claude Code

The following product capabilities were checked against official documentation on December 7, 2026. Availability and behavior may change by release and execution environment.

### Codex

Codex supports delegated subagents with separate contexts and mechanisms to inspect and steer them. The official [subagents documentation](https://developers.openai.com/codex/multi-agent) describes the CLI command:

```text
/subagents
```

It lets the user switch between active agent threads and inspect their progress. The parent agent can also be asked to steer or stop workers. The documentation describes inherited sandbox policy for subagents.

The [Codex app announcement](https://openai.com/index/introducing-the-codex-app/) describes multiple sessions and built-in Git worktree support for isolated parallel work. Do not assume that spawning a subagent automatically creates a separate worktree; context isolation and working-directory isolation are distinct capabilities.

### Claude Code

The [Claude Code architecture documentation](https://code.claude.com/docs/en/how-claude-code-works) explains subagents with separate contexts and summarized results returned to the caller.

The [Agent Teams documentation](https://code.claude.com/docs/en/agent-teams) describes more independent teammates, direct messaging, and a shared task list for teammates with the relevant task tools. The documentation also notes that some named ordinary subagents can message one another, so a simplistic distinction based solely on messaging would be misleading.

Agent Teams was still disabled by default at the time of verification. The documented opt-in is:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Enabling it can affect ordinary delegation: named subagents may be spawned as teammates. The documented teammate spawning behavior requires an interactive session.

You do not need Agent Teams merely to perform multi-agent development. Ordinary subagents and independent sessions already cover many useful workflows.

## A low-risk practical starting point

Start with parallel read-only research rather than simultaneous edits. This avoids write conflicts and makes it easier to evaluate the benefits of separate contexts.

For example, give Codex or Claude Code the following instruction in a representative Symfony/Nuxt repository:

```text
Investigate the existing metric tracking architecture using up to three
parallel subagents.

Assign independent research tasks:

- Backend: investigate persistence, API contracts and unit conversion.
- Frontend: investigate the SDK, application state and display units.
- Verification: investigate tests, edge cases and potentially violated
  invariants.

Constraints:
- Read-only investigation. Do not modify files.
- Distinguish observed behavior from assumptions.
- Support important findings with file references or reproducible evidence.
- Do not propose unrelated architectural changes.

Wait for the subagents to finish. Reconcile their findings, verify important
claims against the source code, identify contradictions, and produce a
consolidated report.

If information is missing, describe the uncertainty rather than inventing
an answer.
```

This is an optional example; no experiment was executed during the learning session.

Evaluate whether the report is more complete, more accurate, or faster than a comparable single-agent investigation. Check selected findings directly against the repository. Make sure the parent has reconciled conflicting results rather than merely concatenating reports.

For implementation work, add explicit ownership, an approved contract, isolated writes where necessary, and integrated acceptance checks. Do not add an elaborate orchestration system before the task requires it.

## Choosing the right approach

| Task | Recommended starting point |
|---|---|
| Small bug fix or feature | One agent |
| Broad repository investigation | Parallel read-only workers |
| High-risk pull request | Implementer followed by an independent reviewer |
| Several independent UI components | Parallel implementation with bounded ownership |
| Change to a shared data model | One agent or sequential stages until contracts stabilize |
| Multiple modules with stable interfaces | Parallel workers followed by integrated verification |
| Rapidly changing requirements | Clarify and stabilize decisions first |
| Unknown bug with several plausible causes | Parallel hypothesis investigation |

Common mistakes include distributing a task before resolving dependencies, assuming multiple contexts behave as one, relying on separate local test passes, and treating a clean Git merge as proof of semantic compatibility.

A useful alternative to more agents is improving one agent's feedback loop, narrowing its context, explicitly requesting self-checking, or restarting with a fresh context and a durable handoff. These approaches may provide much of the benefit without a large coordination cost.

The next-level subjects are task decomposition and dependency management, coordination protocols, file and environment isolation, integration strategy, team-role design, and delivery economics. They deserve deeper treatment separately rather than assuming that the foundations alone constitute a complete team operating model.

## Takeaways

- Start with one capable agent; add workers for a defined benefit.
- Differentiate latency reduction, context distribution, and independent verification.
- Parallel tasks need stable contracts and meaningful ownership.
- Worktree isolation does not solve semantic conflicts.
- Use shared artifacts for durable decisions and executable checks for verification.
- Judge success on the integrated, reviewable result, not on worker activity.
- Preserve human authority over important decisions and scope.
- Compare the cost of coordination with the actual quality or speed benefit.

Scaling agent teams is ultimately a software architecture and engineering-process problem as much as a model-selection problem.

## Sources / Further reading

- OpenAI, [Subagents](https://developers.openai.com/codex/multi-agent). Official documentation, checked December 7, 2026.
- OpenAI, [Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/). February 2, 2026; updated March 4, 2026.
- Anthropic, [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) and [Agent Teams](https://code.claude.com/docs/en/agent-teams). Official documentation, checked December 7, 2026.
- Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system). June 13, 2025.
- Khatua et al., [CooperBench: Why Coding Agents Cannot be Your Teammates Yet](https://arxiv.org/abs/2601.13295). January 19, 2026.
- Lyu, Yin, and Zhang, [When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction](https://arxiv.org/abs/2611.33893). November 25, 2026, preprint.
- Kim et al., [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296). December 9, 2025.
- Xia, Wu, and Park, [Passes Alone, Fails Together: Benchmarking Semantic Coordination in Parallel LLM-Agent Development](https://doi.org/10.1145/3842650.3843171). October 4, 2026; abstract inspected.
