---
title: "Scaling to agent teams — Task, team and organizational orchestration"
tags:
  - ai-engineering
  - multi-agent
  - orchestration
  - engineering-workflows
  - scaling
last_verified: 2026-12-09
---

# Task, team and organizational orchestration

[Learning roadmap](../../ROADMAP.md)

Orchestration is the management of interdependent work to achieve a shared outcome. In AI-assisted software engineering, it determines what work runs, in what order, who performs it, how results are checked and integrated, and what happens when something fails.

This matters because increasing the number of agents is not the same as increasing engineering throughput. Several agents can produce individually reasonable changes that are incompatible when combined. A good orchestration system optimizes delivery of verified, integrated outcomes, not the number of active agents.

The underlying problem predates AI. Malone and Crowston's 1994 [coordination theory paper](https://ccs.mit.edu/papers/CCSWP157.html) explains coordination through dependencies between activities, including shared resources, producer-consumer relationships and tasks with subtasks. AI agents make these dependencies more visible because they can execute quickly, independently and with different contexts.

## Three levels of orchestration

| Level | Unit of management | Main question |
|---|---|---|
| Task | An engineering task | How do we execute and verify this work? |
| Team | Several collaborating executors | How do we coordinate dependencies and integrate their results? |
| Organizational | Teams, products and delivery processes | How do we deliver value reliably across the organization? |

These are nested scales, not a standardized maturity model. At every level, orchestration may be performed by a human, an agent, deterministic software, or a combination.

This note uses a practical engineering interpretation of the three-level framework.

## One feature at all three levels

Consider an illustrative Content Library feature spanning a Symfony API, OpenAPI specification, TypeScript SDK, shared UI components and Nuxt frontend.

Without explicit orchestration, a developer might prompt an agent:

> Implement the Content Library module according to the specification.

A single agent may successfully navigate the implementation, but much of the execution plan and state remain implicit in its context. With several agents, each might invent different assumptions about pagination, error responses, permissions or data structures.

Instead, agree on the dependencies between deliverables:

```mermaid
flowchart TD
    A["Feature specification"] --> B["API contract"]
    A --> C["UI components"]
    B --> D["Symfony backend"]
    B --> E["TypeScript SDK"]
    C --> F["Nuxt frontend"]
    E --> F
    D --> G["Integration tests"]
    F --> G
    G --> H["Final review"]
```

This is a graph of work dependencies, not an org chart. The SDK and backend can proceed in parallel once the contract is agreed; the frontend can use the SDK and mocks before the actual API is available. The final integration still requires compatible implementations.

- At task level, the backend agent implements the endpoint, runs tests and fixes failures.
- At team level, a lead coordinates backend, SDK, UI and frontend work and validates the combined result.
- At organizational level, humans and delivery systems manage feature priorities, cross-product compatibility, resources and release policy.

The example is illustrative, not an experiment or a description of a specific employer's codebase.

## Task orchestration: manage the lifecycle

Task orchestration controls a bounded unit of work from requirements to verified completion. It does not require multiple agents.

For a new Symfony endpoint, an explicit lifecycle might look like this:

```mermaid
flowchart TD
    A["Read requirements"] --> B["Inspect existing code"]
    B --> C["Implement"]
    C --> D["Run checks"]
    D --> E{"Checks pass?"}
    E -->|No| F["Diagnose failure"]
    F --> C
    E -->|Yes| G["Review acceptance criteria"]
    G --> H{"Satisfied?"}
    H -->|No| C
    H -->|Yes| I["Submit evidence"]
```

The important elements are initial state, permitted actions, transitions, success criteria, recovery rules and stopping conditions. In practice, failed checks should not cause indefinite retry loops: escalate when progress stalls, a decision exceeds the scope of the task, or the specification conflicts with existing constraints.

### Workflow versus agent

Anthropic's [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (19 December 2024) distinguishes workflows, where code controls the execution path, from agents, where the model dynamically chooses its next actions.

Both approaches can coexist.

| Operation | Appropriate controller |
|---|---|
| Inspect architecture and identify constraints | Agent |
| Choose an implementation within approved boundaries | Agent |
| Require tests to run before merge | Deterministic workflow |
| Diagnose an unexpected test failure | Agent |
| Enforce mandatory CI checks | GitHub or CI policy |
| Approve a change to product requirements | Human owner |

Use model reasoning when the path is uncertain. Use deterministic rules when a requirement is already sufficiently precise to enforce. Start with the simplest adequate mechanism.

### State and completion

An orchestrator should track at least five concerns: task state, dependencies, execution, verification and recovery.

An agent reporting that its execution completed is not proof that the engineering task is done. For example, unit tests may pass while contract compatibility fails and integration tests remain pending. The task must remain incomplete until the relevant acceptance conditions are satisfied.

This distinction matters even more when a downstream agent relies on the result. Unverified completion can cause errors to propagate across the whole feature.

Useful states may include ready, in progress, blocked, awaiting verification, failed and verified. These are illustrative workflow states, not a requirement to build a custom state machine.

### Sample agent instruction

A simple task contract is often enough to begin:

```text
Implement the feature according to the approved specification.

Execution rules:
- Inspect the existing implementation and identify relevant constraints.
- Follow the agreed API contract without unapproved breaking changes.
- Implement the feature and its required tests.
- Run the relevant verification checks.
- If a check fails, diagnose and resolve the underlying issue.
- Review the final changes against the acceptance criteria.
- Escalate unresolved specification conflicts instead of changing requirements.

Consider the task complete only when the acceptance criteria are
satisfied and the required checks pass.

Report the implementation, verification evidence, remaining risks,
and unresolved decisions.
```

This describes expected behavior and outcomes without prescribing class names or implementation details.

Instructions alone are soft controls: the agent can misunderstand or skip them. Mandatory checks should be enforced where practical by the harness, CI, branch protection, hooks, contract tests, architectural tests or permissions. A prompt defines the expected behavior; executable controls make important violations harder to ignore.

## Team orchestration: manage dependencies and integration

A team of agents needs more than parallel execution. It needs a shared understanding of tasks, ownership and the artifacts that connect them.

For the Content Library example, a lead can assign independent work after the API contract is approved, make the contract available to all relevant agents, prevent overlapping edits, and require integration checks on the combined changes.

A practical task handoff specifies:

- The goal and acceptance criteria.
- The inputs and their authoritative versions.
- The output artifact and ownership boundary.
- Dependencies and conditions for starting.
- Verification evidence and escalation rules.

The lead does not need to micromanage every implementation decision. It does need to know whether a change invalidates downstream assumptions. If the backend needs a contract change, for instance, the change must be reviewed and communicated to the SDK and frontend owners rather than quietly introduced.

A task graph, shared specification, Git branches or worktrees, CI and a task tracker may already provide most of the required infrastructure. Worktrees isolate edits, but do not by themselves guarantee semantic compatibility.

### Coordination patterns

The [Anthropic workflow patterns](https://www.anthropic.com/research/building-effective-agents) describe several useful mechanisms:

- **Prompt chaining:** a known sequence of stages, with checks between them.
- **Parallelization:** independent subtasks or independent perspectives on the same problem.
- **Orchestrator-worker:** a lead dynamically discovers subtasks, delegates them and integrates results.
- **Evaluator-optimizer:** a generator and evaluator form a feedback loop when evaluation criteria are meaningful.

The distinction between fixed parallelization and orchestrator-worker is important: in the latter, the necessary subtasks are not fully known before execution.

Centralized coordination offers a clear integration point but can turn the lead into a bottleneck. Peer-to-peer coordination allows direct collaboration but adds communication and conflict-resolution demands. Hybrid approaches combine them. Choose based on dependencies, not on the attractiveness of a particular topology.

For example, independent PR review is an excellent initial use of subagents: one reviews security, another examines architecture and a third checks test gaps. The lead consolidates findings with file references, removes duplicates and distinguishes evidence from speculation. Independent review reduces some forms of correlated oversight, but agreement between agents is not proof of correctness.

## Organizational orchestration: manage the delivery system

At this scale the problem is not only how agents cooperate on a feature. It is how multiple teams and delivery processes interact while pursuing organizational goals.

A shared component library may serve several product teams. An API contract or SDK release may affect multiple applications. A security policy or review gate may apply across repositories.

Organizational orchestration therefore includes prioritization, resource allocation, ownership, cross-team dependencies, shared standards, escalation and release coordination. Humans remain accountable for business priorities, accepted risks and high-impact changes.

[Team Topologies](https://teamtopologies.com/key-concepts) provides a useful organizational lens. Its four team types include stream-aligned teams delivering value, platform teams providing internal capabilities, enabling teams helping others overcome obstacles, and complicated-subsystem teams owning specialized areas. It distinguishes temporary collaboration, service-based consumption and facilitation as interaction modes.

The practical implication for agent-assisted work is not to create four matching types of AI agents. Rather, design stable interfaces and ownership so teams can consume shared capabilities without requiring constant negotiation. For example, a product team should normally consume a versioned UI library or SDK through its published contract rather than constantly asking another team's agents to modify shared internals.

A useful conceptual distinction is between a control plane (priorities, policies, task assignment, state and admission decisions) and an execution plane (agents, tools, worktrees, tests and build jobs). This is an engineering analogy, not a required product architecture. A small project can implement the distinction with ordinary issue tracking and CI.

Organizational orchestration was introduced in the session rather than explored as a full organizational-design methodology. The key transferable idea is to coordinate flows of work and responsibilities, not merely to launch more agents.

## The economics of coordination

Coordination overhead includes repeated context loading, duplicated investigation, messaging, waiting for dependencies, verification, merge conflicts and rework. It also consumes tokens and human attention.

Consider a purely illustrative elapsed-time comparison:

| Approach | Execution on the critical path | Coordination and integration | Total |
|---|---:|---:|---:|
| One agent | 60 min | Included | 60 min |
| Three largely independent agents | 20 min | 10 min | 30 min |
| Three tightly dependent agents | 45 min | 35 min | 80 min |

These numbers were not measured. They demonstrate that parallel work can reduce elapsed time while increasing total compute cost, and that dependency-heavy work can be slower than a single-agent approach.

A domain-model change with an uncertain API is a poor candidate for immediately assigning separate agents to schema migration, backend and SDK implementation. Their assumptions may diverge. First establish a contract or implement a small end-to-end tracer bullet. Parallelize subsequent work when the interfaces are stable.

### What the research actually shows

[Kim et al., Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296), first published 9 December 2025, compared 180 configurations across five coordination architectures, three model families and four benchmarks with standardized tools and token budgets.

The reported results include an approximately 80.9% relative improvement over the single-agent baseline for centralized coordination on Finance-Agent and a 39–70% performance reduction for multi-agent variants on sequential PlanCraft tasks. These are task-specific results, not percentage-point improvements or forecasts of coding productivity. The [Google Research summary](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/) (28 January 2026) explains the role of decomposability, communication overhead and error propagation.

Separately, Anthropic's [multi-agent research system report](https://www.anthropic.com/research/multi-agent-research-system) (13 June 2025) found benefits for broad research questions with independent exploration directions. Its internal evaluation is vendor-reported and concerns research, not software delivery.

Together these sources support a conditional conclusion: parallel agents can be valuable when work can be decomposed effectively, but coordination can also harm results. Neither study establishes a universal optimal team size or proves that multi-agent coding is always better.

## Codex and Claude Code

The official documentation inspected on 9 December 2026 describes these capabilities:

| Capability | Codex subagents | Claude Code Agent Teams |
|---|---|---|
| Independent contexts | Yes | Yes |
| Parallel work | Yes | Yes |
| Main-agent coordination | Yes | Yes |
| Direct teammate communication | Not the primary mechanism documented on the inspected page | Yes |
| Shared task list and dependencies | No equivalent built-in team board established by the inspected documentation | Available to agents with Task tools |
| Typical fit | Focused delegated work | Collaborative work requiring direct coordination |

See [Codex Subagents](https://developers.openai.com/codex/concepts/subagents) and [Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams).

Claude Code's agent teams were documented as experimental and disabled by default. Some named subagents can also message each other, so the distinction between subagents and teams should not be treated as an absolute prohibition on direct communication. Tool behavior depends on the client and configuration. No local execution or version-specific experiments were performed in this session.

Neither product alone constitutes organizational orchestration. They supply execution and coordination mechanisms within a larger engineering process.

A minimal practical instruction for an independent review might be:

```text
Review this branch using three parallel subagents:
one for security, one for architectural risks, and one for test gaps.
Keep reviews read-only. Wait for all results, consolidate duplicate
findings, and provide file references, evidence and severity.
Do not modify code or approve the merge.
```

Evaluate the usefulness of the output against actual defects, false positives and actionable evidence, not the number of agents or length of the report.

## Choosing the simplest adequate approach

| Work characteristic | Starting point |
|---|---|
| Small, clear and strongly sequential task | One agent |
| Repeatable stages with explicit rules | Deterministic workflow |
| Independent discovery or review | Parallel subagents |
| Unknown subtasks requiring dynamic decomposition | Orchestrator-worker |
| Work requiring ongoing peer collaboration | Agent team |
| Multiple concurrent features or teams | Cross-team coordination |
| Organization-wide delivery and governance | Organizational orchestration |

These are recommendations, not maturity levels. A well-controlled single-agent workflow may be more mature than an unreliable swarm.

Avoid introducing agent teams when boundaries are unstable, tasks modify the same files, verification capacity is already saturated, or the work is too small to justify coordination. Do not automate organizational approvals merely because an agent can express a confident recommendation.

Measure what matters: elapsed time to verified completion, total cost, time spent blocked, integration failures, rework, escaped defects and human review effort. Compare similar tasks before and after a workflow change. More generated code or more completed agent sessions are not reliable measures of delivered value.

## Key takeaways

- Task orchestration manages execution and verification.
- Team orchestration manages dependencies, handoffs and integration.
- Organizational orchestration manages delivery flows, ownership and governance.
- An agent finishing its run does not mean the underlying engineering task is complete.
- Separate model-driven decisions from deterministic enforcement.
- Parallelize independent work, not unresolved assumptions.
- Optimize verified integrated outcomes rather than agent count.

## Sources and further reading

- Malone and Crowston, [The Interdisciplinary Study of Coordination](https://ccs.mit.edu/papers/CCSWP157.html), ACM Computing Surveys, March 1994.
- Anthropic, [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), 19 December 2024.
- Anthropic, [How We Built Our Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system), 13 June 2025.
- Kim et al., [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296), first published 9 December 2025.
- Google Research, [Towards a Science of Scaling Agent Systems: When and Why Agent Systems Work](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/), 28 January 2026.
- [Team Topologies — Key Concepts](https://teamtopologies.com/key-concepts), inspected 9 December 2026.
- [Claude Code — Orchestrate Teams of Claude Code Sessions](https://code.claude.com/docs/en/agent-teams), inspected 9 December 2026.
- [OpenAI — Subagents](https://developers.openai.com/codex/concepts/subagents), inspected 9 December 2026.
