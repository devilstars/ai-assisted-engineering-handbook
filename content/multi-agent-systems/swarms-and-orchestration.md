---
title: "Scaling to agent teams — Swarms and orchestration"
tags:
  - ai-engineering
  - multi-agent-systems
  - orchestration
  - swarms
  - coding-agents
last_verified: 2026-12-08
---

# Swarms and orchestration

[Learning roadmap](../../ROADMAP.md)

**Agent orchestration is the coordination of multiple agents working toward a common goal.** It determines who does what, in which order, how information and dependencies are exchanged, and how partial results become one verified outcome. A swarm is a loosely defined family of multi-agent architectures in which agents have greater autonomy over coordination itself.

This matters because running more coding agents is easy compared with ensuring that their changes form a coherent application. A Symfony API, TypeScript SDK and Nuxt frontend can each pass their own tests while disagreeing about the API contract. Orchestration is how we manage that gap.

## From one coding agent to a swarm

Consider implementing a Content Library in a monorepo containing a Symfony API, SDK, shared UI components, a Nuxt application and integration tests. This is an illustrative scenario, not an experiment performed on a real repository.

With one agent, the agent investigates the requirements, implements each layer and runs tests in a single session. Coordination is straightforward, but unrelated exploration and logs compete for its context. Some work could happen independently.

With several independent agents, a human assigns separate sessions to backend, SDK, frontend and testing. Work may proceed concurrently, but the human must communicate contract changes, resolve dependencies and integrate results. This is multi-agent development with a human orchestrator.

With a hierarchical team, a lead agent takes over much of that coordination. It decomposes the work, invokes specialists, handles blockers and synthesizes the results. The human retains responsibility for goals and constraints.

A swarm-like approach goes further: agents can discover available tasks, exchange findings directly and propose new work within their authority. For example, the backend agent discovers a required database migration and records a task. An eligible worker claims it; the SDK agent detects an incompatible response shape and contacts the backend owner; the testing agent starts integration checks when its prerequisites are ready. The lead does not need to manually relay every message.

The important distinction is **coordination autonomy, not merely parallel execution**. A swarm may still have a lead and a shared task service. Conversely, launching ten agents at once does not make a decentralized swarm.

## What does swarm mean?

The term is overloaded:

- **Classical swarm intelligence** concerns collective behavior emerging through local interactions of relatively simple agents. Bonabeau, Dorigo and Theraulaz describe this distributed approach in [Swarm Intelligence: From Natural to Artificial Systems](https://academic.oup.com/book/40811/chapter-abstract/348771121) (1999). An ant colony is a useful analogy, not a literal model for LLM software teams.
- **OpenAI Swarm** was an experimental educational framework using agents and handoffs. A handoff transfers active conversational control to a specialist; it need not be parallel. The [original repository](https://github.com/openai/swarm) now directs production users to the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/).
- **Swarm in coding-agent practice** often refers more broadly to cooperating autonomous agents, ranging from centrally managed workers to peer-coordinated teams. It is not a standardized architectural label.

Rather than trusting the label, ask who creates and claims tasks, who may communicate with whom, who can change the plan, who resolves disagreements and who decides that the overall goal is satisfied.

## Orchestration patterns

### Fixed workflow

A program defines the execution graph. For example, implementation is followed by review, deterministic tests and a bounded correction loop. Agents make decisions within their steps, but the program controls transitions.

This fits a GitHub review pipeline with explicit inputs, required checks and branch protection. A fixed workflow does not make LLM output deterministic; it makes the process and its enforced transitions more predictable.

### Dynamic orchestrator-workers

A lead agent decides which workers to invoke based on the actual problem and their findings. It can request follow-up investigation and combine results. Unlike predefined parallelization, the subtasks are discovered dynamically.

Anthropic distinguishes this from static parallelization in [Building effective agents](https://www.anthropic.com/research/building-effective-agents) (19 December 2024). Static parallelization also has two useful forms: splitting independent work into sections and running multiple attempts or perspectives on the same problem.

The OpenAI [agent orchestration guide](https://openai.github.io/openai-agents-python/beta/multi_agent/) distinguishes a manager calling specialists as tools, where the manager retains control, from handoffs, where a specialist becomes the active agent. It also distinguishes model-directed and code-directed flows. These dimensions can be combined; neither handoffs nor a manager necessarily imply concurrency.

### Decentralized coordination

Agents use shared state, messages or a task queue to coordinate without asking a central lead about every action. Self-claiming work is one possible mechanism, not an essential definition of a swarm.

This can reduce coordination bottlenecks, but makes coherent decisions, permissions and termination harder to enforce. A central queue can provide atomic task ownership without a central agent deciding each assignment.

### Hybrid orchestration

A human defines goals and invariants; a lead agent handles decomposition and integration; workers coordinate locally where useful; code enforces mandatory checks. This is usually the most sensible starting point when a software task genuinely benefits from autonomy.

| Dimension | Fixed workflow | Dynamic lead | Decentralized coordination |
| --- | --- | --- | --- |
| Who defines next step? | Program | Lead agent | Workers operating under shared rules |
| Task discovery | Usually predefined | Dynamic | Potentially distributed |
| Peer communication | Optional | Optional | Often important |
| Process predictability | Higher | Variable | Often lower |
| Coordination overhead | Usually lower | Moderate | Potentially high |
| Natural fit | Repeatable pipeline | Open-ended decomposition | Independent work with changing local dependencies |

These are qualitative design tendencies, not benchmark measurements. Hybrid systems choose different mechanisms for different decisions.

## Shared state and task ownership

In the Content Library example, workers need an agreed contract and visibility into dependencies. A shared task list can record what is ready, blocked, claimed or complete. A task should identify its scope, owner, prerequisites and expected evidence. For a small team, an existing task mechanism and versioned specification may suffice; a custom scheduler is not required.

A useful dependency model is to agree on an OpenAPI contract first. Backend and SDK work may then proceed independently against that contract, while UI components can be built against stable interfaces. Frontend integration depends on the necessary SDK and UI work; end-to-end verification depends on the integrated application. Parallelize only where those dependencies genuinely allow it.

If a discovery would change the contract, the worker should report it and coordinate with the contract owner rather than silently redefining the interface. Self-claiming a task is not permission to modify another worker's files or change product requirements.

Shared task state and shared memory solve different problems. The task list coordinates ownership and progress; versioned specifications, decisions and evidence preserve durable shared understanding. Git worktrees isolate changes, but do not automatically reconcile semantic conflicts. A merge strategy and post-integration checks remain necessary.

## Preserve the engineering control plane

Delegate decisions that benefit from reasoning, not decisions that can be enforced reliably in code.

| Responsibility | Appropriate owner |
| --- | --- |
| Business intent, architecture invariants, acceptance of material risks | Human |
| Exploration, decomposition, specialist selection, routine blocker handling | Agent orchestrator and workers |
| Implementation and proposed fixes within agreed boundaries | Workers |
| Mandatory type checks, tests, contract checks, architectural rules, merge protection | Deterministic tooling |
| Final integration and evidence review | Explicitly accountable lead, with human escalation where necessary |

Agents may decide which files to investigate and what additional tests to write. They should not waive a mandatory test, change the approved API contract, bypass branch protection or redefine requirements to make implementation easier.

This connects directly to [Invariants as project rules](../specifications-and-workflows/invariants-as-project-rules.md), harness engineering and [Quality gates and blast-radius control](../verification-and-delivery/quality-gates-and-blast-radius-control.md). Autonomy within boundaries is different from autonomy over the boundaries themselves.

## How this maps to coding tools

Tool capabilities below were checked against official documentation on 8 December 2026. They are not claims about every installed version or configuration.

### Codex subagents

The [Codex subagents documentation](https://learn.chatgpt.com/docs/agent-configuration/subagents) describes specialist agent threads with separate contexts, parallel work and a main agent that combines findings. Current releases support explicit requests for delegation, including through applicable AGENTS.md or skill instructions. The interactive CLI documents `/subagents` for inspecting and switching threads. Separate contexts are useful for keeping verbose exploration outputs out of the main planning session.

A practical read-only review request:

```text
Investigate this PR using three parallel subagents.

One should examine API contract compatibility.
Another should examine authorization and data access.
The third should examine regression test coverage.

Keep all investigations read-only. Synthesize their findings,
verify conflicting claims, and produce one consolidated review
with evidence from the diff and repository.
```

Independent review perspectives offer useful coverage without write conflicts. The lead still needs to validate findings against the code; three opinions are not automatically three independent proofs.

### Claude Code Agent Teams

[Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams) provides a team lead, separate teammate contexts, direct messaging and shared tasks, including dependencies and self-claiming. Agent Teams remains experimental and disabled by default as of the verification date. The documented environment setting can be placed in the appropriate settings.json:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

The documentation warns about limitations in resuming sessions, task coordination and shutdown. A team can be closer to a hybrid swarm than ordinary parent-worker delegation because teammates can communicate directly and take eligible tasks themselves. It is not fully decentralized because the lead still coordinates the team.

| Capability | Codex subagents | Claude Code Agent Teams |
| --- | --- | --- |
| Separate contexts | Yes | Yes |
| Lead coordinates results | Yes | Yes |
| Concurrent work | Yes | Yes |
| Shared self-claim task list | Not established by the Codex documentation inspected | Documented |
| Peer messaging | Not the primary documented Codex subagent coordination pattern | Documented |

This comparison concerns the specific documented features, not a claim that Codex lacks other communication mechanisms or that all Claude Code workflows use Agent Teams.

## Reliability and the limits of scaling

More agents do not necessarily mean better outcomes. Common design risks include:

- Overlapping ownership: two workers edit the same module. Establish scope and use isolated worktrees when appropriate.
- Contract drift: workers implement incompatible assumptions. Agree on versioned contracts and run integration checks.
- Duplicate work or blocked tasks: make ownership and prerequisites visible; task claiming should be atomic if automated.
- Message loops and uncontrolled expansion: bound delegation, retries and task creation; escalate ambiguous requirements rather than indefinitely spawning workers.
- Premature completion: a worker's success report is not equivalent to an integrated, verified result. Check actual artifacts and CI status.
- Correlated review errors: multiple agents can share blind spots. Validate important claims with independent evidence, tests and human review where risk warrants it.
- Cost and context overhead: each worker performs additional model and tool work; communication and integration may exceed the savings from parallelism.

These mitigations are engineering recommendations, not guarantees that a particular product enforces them.

### What research establishes

Anthropic's [multi-agent research system report](https://www.anthropic.com/research/multi-agent-research-system) (13 June 2025) reports that an Opus 4 lead with Sonnet 4 workers outperformed a single Opus 4 by 90.2% on its internal research evaluation. This is a relative improvement on that evaluation, not a 90.2 percentage-point improvement or evidence of an equivalent coding productivity gain. The report explicitly notes that coding tasks often involve more dependencies and fewer genuinely independent workstreams than research.

The NeurIPS 2025 paper [Why Do Multi-Agent LLM Systems Fail?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html) describes over 1,600 annotated traces across seven frameworks and identifies 14 failure modes grouped around system design, alignment between agents and verification. It observes that improvements on popular benchmarks can be limited. Its results do not imply that every team architecture fails, but challenge the assumption that adding agents alone solves reliability problems.

The findings are compatible: broad research can exploit independent exploration, while tightly coupled work needs stronger coordination and verification. Neither source establishes a universal optimum for the number of coding agents.

## Choosing an architecture for real work

| Engineering task | Starting approach |
| --- | --- |
| Small Symfony validator fix | One agent |
| Exploration of a large monorepo | Parallel read-only subagents |
| Large PR review | Independent specialized reviewers with consolidated evidence |
| Debugging several plausible causes | Concurrent hypothesis investigations, possibly peer discussion |
| Implementation from an agreed specification | Hierarchical team where independent work exists |
| Several independent modules with evolving dependencies | Hybrid coordination |
| Mandatory CI checks | Fixed workflow |
| Breaking change in a shared API or SDK | Explicit dependency sequence and controlled migration |

Start with the simplest design that addresses the actual bottleneck. If a single agent spends most of its time exploring unrelated areas, delegation may help. If the hard part is an unresolved API contract, adding workers before resolving it may merely increase rework. If integration and review are already the bottleneck, increasing implementation throughput is not the solution.

An optional small experiment is to compare the same read-only PR review using one agent and three specialists. Record elapsed time, token consumption where available, confirmed findings, false positives and reviewer effort. Use the same diff and acceptance criteria; do not infer general productivity gains from one run. No such experiment was executed during this learning session.

## Three independent dimensions of scaling

1. **Execution parallelism:** how much work can run concurrently.
2. **Coordination autonomy:** how much of the scheduling and communication agents manage themselves.
3. **Verification capacity:** how much completed work can actually be checked and integrated safely.

Increasing the first does not require increasing the second: ten independent reviewers with fixed roles are already a parallel system. Increasing the second does not require adding workers: three existing agents may begin taking their own eligible tasks. But increasing throughput without verification capacity accumulates [Verification debt](../verification-and-delivery/verification-debt.md).

The goal is not the largest possible swarm. It is the smallest architecture that coordinates autonomous work effectively while preserving accountable, verifiable results.

## Sources and further reading

- Bonabeau, Dorigo and Theraulaz, [Swarm Intelligence: From Natural to Artificial Systems — Preface](https://academic.oup.com/book/40811/chapter-abstract/348771121), 21 October 1999.
- OpenAI, [Swarm experimental repository](https://github.com/openai/swarm) and [Agents SDK: Agent orchestration](https://openai.github.io/openai-agents-python/beta/multi_agent/), checked 8 December 2026.
- Anthropic, [Building effective agents](https://www.anthropic.com/research/building-effective-agents), 19 December 2024. Architectural patterns remain useful; the page notes that its original tooling landscape has changed.
- Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), 13 June 2025.
- Cemri et al., [Why Do Multi-Agent LLM Systems Fail?](https://proceedings.neurips.cc/paper_files/paper/2025/hash/b1041e52d3be19f0a9bc491657488e4a-Abstract-Datasets_and_Benchmarks_Track.html), NeurIPS 2025; final proceedings abstract consulted.
- OpenAI, [Codex Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), checked 8 December 2026.
- Anthropic, [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams), checked 8 December 2026.

The session focused on mental models, orchestration architectures, tool mappings and decision criteria. Detailed scheduler implementation, task leases, recovery protocols and distributed termination were identified as possible further topics, not studied in depth or tested during this session.
