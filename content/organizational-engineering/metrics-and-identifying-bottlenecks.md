---
title: "Metrics and Identifying Bottlenecks"
tags:
  - ai-engineering
  - multi-agent-development
  - engineering-metrics
  - bottlenecks
  - delivery-flow
last_verified: 2026-12-07
---

# Metrics and Identifying Bottlenecks

[Learning roadmap](../../ROADMAP.md)

A bottleneck is a constraint that limits the overall capacity of a system. In AI-assisted software engineering, identifying bottlenecks means discovering what actually prevents requirements from becoming verified, integrated software faster.

When working with one coding agent, you might ask how quickly and accurately it implements a task. When working with several agents, the more important question is how much useful work the entire engineering system can deliver. Those are different questions: agents may generate code much faster than a human can review, integrate or safely release it.

The goal is not to maximize agent activity. It is to improve delivery throughput, quality and resource efficiency together.

## From local speed to system performance

Imagine a monorepo containing a Symfony API, a TypeScript SDK, a Nuxt application and a shared component library. You assign separate agents to backend implementation, SDK changes, frontend integration and acceptance tests.

This can work well when responsibilities and contracts are stable. Nevertheless, someone must resolve architectural decisions, check API compatibility, inspect the combined changes, handle conflicts and verify the result. If those activities cannot keep up with implementation, they become the constraint.

Consider this simplified example, assuming comparable independent tasks, sufficient demand and no downstream restriction beyond review.

| Metric | One agent | Three agents | Five agents |
|---|---:|---:|---:|
| Changes produced per day | 4 | 12 | 20 |
| Review capacity per day | 6 | 6 | 6 |
| Changes accepted per day | 4 | 6 | 6 |
| Daily growth of review backlog | 0 | 6 | 14 |

Five times as many agents deliver only 1.5 times as many accepted changes. Meanwhile, token consumption, outstanding work, and coordination demands may rise.

This is **local optimization**: improving one part without improving the performance of the system as a whole. The human review capacity is the bottleneck in this example. In another team it could be specification quality, test infrastructure, integration, authorization decisions or even insufficient demand for more changes.

All numerical workflow examples in this note are illustrative, not results from an experiment on an actual repository.

## Flow metrics: measure the work, not just the agent

The [Kanban Guide, May 2025](https://kanbanguides.org/the-kanban-guide/) defines four foundational measurements. They remain useful regardless of whether work is performed by humans or agents.

| Metric | Meaning |
|---|---|
| Throughput | Number of work items finished per unit of time |
| Cycle time | Elapsed time between starting and finishing a work item |
| Work in progress (WIP) | Work items started but not finished |
| Work item age | Elapsed time since an unfinished item started |

### Throughput

Choose a meaningful and consistent definition of finished. For example, an implementation task might be considered finished when its acceptance criteria pass and its change is merged. A delivery task might instead require a successful production deployment.

Suppose agents report 25 implementation tasks complete, produce 18 PRs, and eight of those changes are accepted and integrated during the week. If the measurement unit is an integrated change, throughput is eight changes per week, not 25 agent completions. Ten PRs remain outstanding. Internal tasks and PRs may have different granularity; do not silently treat them as identical units.

Throughput counts items, not necessarily value. Compare similar work or separate categories such as bug fixes, features and migrations. Pair throughput with quality and outcome measures.

### Cycle time

Agent execution time is only one component of the time needed to deliver a change.

For a hypothetical Symfony API task, define the start as the commencement of requirement clarification and the end as successful integration:

| Stage | Elapsed time |
|---|---:|
| Clarification | 10 min |
| Agent implementation | 30 min |
| Waiting for review | 120 min |
| Active review | 20 min |
| Corrections | 10 min |
| CI and integration | 20 min |
| **Total cycle time** | **210 min** |

Halving implementation time from 30 to 15 minutes reduces cycle time from 210 to 195 minutes, a reduction of just 7.1%. The implementation stage is twice as fast, but the complete task is only modestly faster.

The obvious candidate for investigation is the review wait, not the inference speed. However, a long wait for one task does not necessarily prove a persistent system bottleneck.

Distinguish these clocks:

- **Wall-clock time:** how long the change takes from start to finish, including waiting.
- **Agent execution time:** time agents spend executing their assigned work.
- **Human active time:** time a person actually spends planning, steering, inspecting, correcting and integrating.
- **Queue time:** time spent waiting for a resource or decision.

Concurrent agent times can overlap. Adding their durations measures total agent effort, not the elapsed duration of the overall feature. Human time also needs careful attribution when one developer oversees several concurrent tasks.

### WIP and work item age

Include unfinished changes in agent sessions, Git worktrees, review queues, blocked tasks and changes awaiting verification. Count each work item once even if it appears in several tools.

Starting another agent is cheap compared with finishing another change. Without a limit on outstanding work, it is easy to generate a large backlog and lose track of which assumptions are still valid.

Work item age helps expose problems that completed-task statistics omit. An API change waiting three days for an unresolved contract decision has an age of three days, even though its eventual cycle time is not yet known. Looking only at completed tasks would hide this problem.

A WIP limit is a practical way to manage this imbalance: finish or unblock existing work before starting more. The right limit depends on dependencies, review capacity and task sizes; there is no universal number of agents.

## Identify the actual constraint

Value stream mapping means making the path from a requirement to an accepted result visible. Begin with the stages you actually use, not an idealized development process.

| Stage | Outstanding items (snapshot) | Illustrative capacity/day |
|---|---:|---:|
| Specification | 1 | 8 |
| Agent implementation | 3 | 12 |
| Awaiting review | 9 | 4 |
| CI verification | 1 | 10 |
| Deployment | 0 | 10 |

The review queue and its relatively low processing capacity make review a strong candidate for the constraint. But the root cause might be upstream: ambiguous specifications, excessive PR sizes, weak self-verification or poor agent output could make reviews expensive.

Observe the flow over multiple tasks. Look for growing queues, increasing item age, sustained differences between arrival and completion rates, and recurring reasons for blocked work. A temporary queue after a batch of changes is not by itself proof of a bottleneck.

| Symptom | Possible cause | What to investigate |
|---|---|---|
| Many PRs waiting | Insufficient review capacity | Queue time versus active review time |
| Frequent clarification requests | Missing or ambiguous requirements | Repeated questions and unresolved decisions |
| Repeated rejected changes | Poor quality or unclear acceptance criteria | Why each rework cycle occurred |
| Agents waiting for each other | Strong task dependencies | Dependency graph and contract readiness |
| CI queues growing | Limited runners or expensive tests | Runner wait versus actual test duration |
| Many merge conflicts | Overlapping ownership | Task boundaries and shared files |
| High token consumption | Duplicate exploration or unnecessary context | Cost and repeated work per accepted change |

Metrics identify where to investigate. Engineering judgment identifies what to change.

### Theory of Constraints as an improvement loop

A useful application of Theory of Constraints is its five-step focusing process:

1. Identify the limiting resource or process.
2. Exploit it: make better use of its existing capacity.
3. Subordinate other work to that constraint.
4. Elevate it: increase capacity where justified.
5. Repeat as the constraint changes.

For human review, this could mean first removing routine lint, formatting and mechanical verification from the reviewer's workload; then limiting active implementation WIP; then providing stronger acceptance evidence, smaller PRs or an independent review agent.

An independent reviewer can highlight risks and save human time, but it does not guarantee correctness. Human ownership of consequential product, security and architecture decisions should remain explicit.

[DORA's delivery metrics guide](https://dora.dev/guides/dora-metrics/) recommends a similar iterative approach: establish a baseline, discuss friction, improve an important constraint, and assess the effect.

## Scaling efficiency and diminishing returns

For a simplified pipeline with independent tasks, fixed capacity per stage, sufficient demand and no failures:

```text
implementation_capacity = agent_count × tasks_per_agent_per_day
system_throughput = min(implementation_capacity, review_capacity, CI_capacity)
speedup = system_throughput / throughput_with_one_agent
scaling_efficiency = speedup / agent_count
```

With one agent producing four changes per day, review capacity of six and CI capacity of ten:

| Agents | Implementation capacity | System throughput | Throughput speedup | Scaling efficiency |
|---:|---:|---:|---:|---:|
| 1 | 4 | 4 | 1.0x | 100% |
| 2 | 8 | 6 | 1.5x | 75% |
| 3 | 12 | 6 | 1.5x | 50% |
| 5 | 20 | 6 | 1.5x | 30% |

After two agents, increasing implementation capacity alone provides no additional throughput. If review capacity increases to twelve, CI becomes the limit at ten. Bottlenecks move as the system improves.

This model measures throughput scaling, not the speedup of a single feature. A feature requiring a sequence of dependent changes has a critical path that cannot be shortened just by adding workers to unrelated tasks.

Real systems are messier: agents repeat context loading, exchange information, make incompatible changes, retry failed operations and produce work of varying quality. Coordination overhead can be large enough that adding an agent reduces throughput rather than merely producing diminishing returns.

## Agent-specific measurements

For a senior developer coordinating Codex or Claude Code sessions, start with a small set of actionable measures. The following is a suggested measurement design, not a standardized framework.

| Metric | Decision it supports |
|---|---|
| Accepted throughput | Are more useful changes being completed? |
| End-to-end cycle time | Are changes reaching acceptance sooner? |
| Human active time per task | Is AI freeing engineering attention? |
| Review waiting time | Is the review stage keeping up? |
| Rework rate | Are apparent speed gains offset by corrections? |
| Cost per accepted task | Is additional agent capacity economically worthwhile? |

Define rework explicitly, for example the share of submitted tasks requiring material correction before acceptance. Count failed or abandoned attempts in the cost of the workflow; omitting them makes unreliable agents appear cheaper. For subscription tools, precise per-task monetary attribution may not be available. Use observable resource consumption or a clearly labeled allocation estimate rather than invented API charges.

Useful additional diagnostics include first-pass acceptance (share of submissions accepted without material correction), human intervention rate (share of runs requiring substantive unplanned human assistance), and time or effort spent coordinating agents. Define the denominator and what constitutes material correction or intervention before comparing results. Do not interpret low intervention as proof of high quality: missing defects can look like autonomy.

The session introduced these additional diagnostics but did not conduct a separate deep study of their instrumentation or establish standardized formulas for them.

### A small practical measurement example

For a few representative work items, maintain a lightweight record:

```yaml
task_type: api-change
acceptance_boundary: merged-with-required-checks
agent_count: 2
implementation_elapsed_minutes: 30
review_wait_minutes: 120
human_active_minutes: null
rework_required: true
accepted: true
cost: null
```

This is illustrative data, not a required configuration schema or an agent product feature. Null means unknown, not zero. Git and PR timestamps can support elapsed-time measurements, CI logs can distinguish queue and execution times, and session records can help account for retries and model usage where available. Do not assume those sources can automatically recover human active time.

Use a simple instruction when delegating work:

> Implement the agreed task within its assigned ownership boundary. Run the relevant acceptance checks. Report the files changed, checks actually executed, their results, unresolved dependencies and any assumptions needing human review. Do not report an unverified task as accepted.

This reduces ambiguity at handoff. Verify the evidence independently rather than trusting the agent's self-report.

Compare a baseline single-agent workflow with a multi-agent workflow on similar categories of work. Keep acceptance standards comparable. Inspect overall delivery time, human effort, failures and cost, not merely completed agent runs. Small observational samples are useful for local improvement but should not be presented as universal causal evidence.

## DORA and SPACE: complementary perspectives

DORA measures software delivery outcomes rather than internal agent productivity. Its [updated five-metric model](https://dora.dev/insights/dora-metrics-history/) (January 2026) groups metrics into throughput and instability:

- Change lead time: from committed code to production deployment.
- Deployment frequency: frequency of production changes.
- Failed deployment recovery time: restoring service after a problematic deployment.
- Change fail rate: deployments requiring immediate intervention.
- Deployment rework rate: unplanned deployments responding to production incidents.

These measurements differ from task cycle time and pre-merge rework. They can reveal whether faster agent implementation actually improves production delivery without degrading stability. The [2025 DORA AI-assisted development report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) describes AI as amplifying existing organizational strengths and weaknesses.

The [SPACE framework](https://www.microsoft.com/en-us/research/publication/the-space-of-developer-productivity-theres-more-to-it-than-you-think/) (2021) adds a broader perspective: satisfaction and well-being, performance, activity, communication and collaboration, and efficiency and flow. Productivity cannot be reduced to one activity count.

Avoid making lines of code, commits, PR counts, tokens per second, number of active agents or agent utilization your primary success metrics. They may be useful diagnostics, but optimizing them directly can incentivize unnecessary output, fragmented changes and excessive WIP.

## What the research demonstrates — and what it does not

### Scaling agent architectures

[Google Research's Towards a Science of Scaling Agent Systems](https://www.research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/) (28 January 2026) reports evaluations across 180 configurations. Centralized agent collaboration improved performance by 80.9% on a parallelizable financial reasoning benchmark, whereas the tested multi-agent configurations performed 39–70% worse on a sequential planning benchmark. Coordination costs also grew with tool complexity.

These are benchmark performance results, not percentages of software delivery acceleration. The transferable lesson is to fit agent architecture to task structure rather than assume that more agents are always better.

### Production research agents

[Anthropic's engineering report](https://www.anthropic.com/research/multi-agent-research-system) (13 June 2025) reports a 90.2% improvement on its internal research evaluation using a multi-agent arrangement compared with a single Claude Opus 4 agent. Its multi-agent interactions consumed around fifteen times the tokens of ordinary chats, while agent interactions consumed around four times those of chats. The fifteen-fold figure is not a comparison against a single coding agent doing an identical task.

The report emphasizes that independent, broad research is particularly amenable to delegation. Coding often has tighter shared context and dependencies. The lesson is to assess quality, cost and task structure together.

### Measured versus perceived programmer productivity

[METR's randomized study](https://arxiv.org/abs/2507.09089) (July 2025) included 16 experienced open-source developers completing 246 tasks in familiar repositories. Participants estimated afterwards that AI had reduced their completion time by 20%, but measured tasks took 19% longer with the early-2025 tools used in the study.

In its [24 February 2026 update](https://metr.org/blog/2026-02-24-uplift-update/), METR reported that later AI tools probably provided greater acceleration, while acknowledging serious recruitment, task-selection and measurement biases. Its newer estimates were unreliable measures of the current effect. Developers switching between concurrent sessions also made time attribution difficult.

Do not generalize the 2025 slowdown to all modern tools or teams. The durable lesson is that perceived productivity and measured outcomes can diverge, and measuring concurrent agent work requires deliberate definitions.

## Choosing the next engineering improvement

When implementation is the actual constraint and tasks are independent, adding agents or employing stronger models may help. When contracts are unsettled, clarify them before parallelizing dependent backend and frontend changes. When review is overloaded, prioritize smaller batches, reliable checks, concise evidence and controlled WIP. When CI is constrained, distinguish runner queues from test execution before investing in more infrastructure.

For a small, tightly coupled bug fix, a single agent with a good feedback loop may be the simplest and cheapest option. For independent research, test exploration or clearly scoped changes across stable module boundaries, parallel agents may be worthwhile. A separate review agent is an alternative to parallel implementation when verification is the actual constraint.

Start with a few metrics and an explicit decision you want to make. Do not build complex observability infrastructure unless the frequency and scale of the work justify it. Record uncertainty and repeat measurement as models, tasks and workflows change.

The shift from single-agent work to agent teams is ultimately a shift from optimizing individual execution to optimizing the whole delivery flow. Scale the system's ability to turn requirements into verified software, not the number of agents that happen to be running.

## Sources / further reading

Sources inspected during the learning session on 7 December 2026:

- [The Kanban Guide](https://kanbanguides.org/the-kanban-guide/) — May 2025 edition; flow definitions and WIP.
- [DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics/) and [A history of DORA's software delivery metrics](https://dora.dev/insights/dora-metrics-history/) — history updated 2 January 2026; delivery outcomes and continuous improvement.
- [DORA 2025 State of AI-assisted Software Development Report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) — 2025.
- [The SPACE of Developer Productivity: There's more to it than you think](https://www.microsoft.com/en-us/research/publication/the-space-of-developer-productivity-theres-more-to-it-than-you-think/) — February 2021.
- [Towards a science of scaling agent systems: When and why agent systems work](https://www.research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/) — Google Research, 28 January 2026.
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system) — Anthropic, 13 June 2025.
- [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089) — METR, July 2025.
- [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/) — METR, 24 February 2026.
- [ROI of AI-assisted Software Development report](https://dora.dev/ai/roi/report/) — DORA, initial report version 2026.1; landing page inspected, not a detailed review of the report.

No product-specific telemetry commands or claims about current Codex or Claude Code instrumentation are asserted.
