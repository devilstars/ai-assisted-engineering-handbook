---
title: "Organizational adoption — Recurring work, heartbeats and scheduling"
tags:
  - ai-engineering
  - organizational-adoption
  - agent-workflows
  - scheduling
  - observability
last_verified: 2026-12-21
---

# Recurring work, heartbeats and scheduling

[Learning roadmap](../../ROADMAP.md)

Recurring work is work that runs repeatedly without depending on a person remembering to initiate it. In AI-assisted software engineering, this means delegating not only the execution of a task, but also its initiation under agreed conditions.

Consider a weekly code review preparation task. A senior engineer needs to examine recently merged pull requests, identify risky changes to Symfony APIs, the SDK, Nuxt applications and shared UI components, find gaps in regression tests, and summarize unresolved architectural questions. A coding agent can already help with that analysis. But if the engineer still needs to remember the task, open Claude Code or Codex, provide the prompt and wait for the results every week, the engineer remains the initiator.

With a recurring workflow, a scheduler starts the analysis at the agreed time. The agent gathers evidence, assesses the relevant changes, and produces an actionable report. The engineer reviews findings and makes decisions rather than repeatedly initiating the same work.

This is why the subject belongs to organizational adoption rather than only prompting or automation. An organization can delegate an ongoing, bounded operational duty to an agent, while keeping human ownership of its quality, permissions and consequences.

A useful progression is:

1. **Task delegation:** the engineer asks the agent to perform a specific task.
2. **Workflow delegation:** the engineer defines a repeatable process and its trigger.
3. **Operational responsibility:** the workflow performs an ongoing duty, with an owner, evidence requirements, limits and a policy for handling problems.

The term operational responsibility here describes the activity assigned to the workflow, not moral or organizational accountability. Accountability remains with people.

## Three ways to initiate work

Scheduling, heartbeats and event-driven execution all remove the need for a fresh human command every time. Their main difference is the reason an execution starts and what it is expected to do.

### Scheduled work

A scheduled job performs a known task at a defined time or interval.

Examples include a Monday dependency review, a morning summary of failed CI jobs, a weekly documentation audit, and a monthly analysis of accumulated technical debt.

The work is known in advance. The model may decide how to perform an analysis, but the job already has a defined objective.

### Agentic heartbeat

An agentic heartbeat is a periodic opportunity to inspect the current state and decide whether something needs attention.

For example, every 30 minutes a workflow might check whether:

- an open pull request has new review comments or failed checks;
- another agent's task has stopped making progress;
- a delivery task is blocked;
- an issue requires an engineer's decision.

The check may produce no visible result. If the state is unchanged, it can record that the check succeeded and finish quietly. If something requires action, the agent performs only an authorized action or escalates to a human.

The point is not that an LLM must have a heartbeat mechanism of its own. This is a useful description of a monitoring policy, and a conventional scheduler can implement it.

### Event-driven execution

An event-driven workflow starts because something occurred in another system:

- A pull request opens or changes: review the relevant diff.
- CI fails: inspect the failed jobs and diagnose the problem.
- The OpenAPI specification changes: check compatibility with the SDK.
- A shared UI component changes: identify affected consumers and test requirements.

Here, the trigger is an event rather than a regular time interval.

| Characteristic | Scheduled work | Agentic heartbeat | Event-driven work |
| --- | --- | --- | --- |
| Trigger | Time or interval | Periodic check | External or lifecycle event |
| Intent | Perform defined recurring work | Determine whether action is needed | React to a particular change |
| Reaction latency | According to cadence | Until the next successful check | Usually shortly after event delivery |
| Idle executions | Possible | Expected | Usually fewer when events are well filtered |
| Typical application | Weekly risk report | PR or task monitoring | Review on PR update |

These are operational patterns, not necessarily different infrastructure. A scheduled report and a heartbeat can use the same scheduler; a workflow triggered by an event can also decide to take no action. The categories describe the intent, not mutually exclusive implementation mechanisms.

Choose the mechanism according to the required response time, the availability of reliable events, the need to aggregate work and the cost of checking. If a repository provides a reliable event for each relevant change, polling may be unnecessary. A periodic report is still useful for aggregating trends, and periodic reconciliation can help detect events that were missed.

## Heartbeats have two different meanings

The word heartbeat has an established meaning in distributed systems and a less standardized meaning in agent products. Do not confuse them.

### Infrastructure heartbeat

In a distributed system, a heartbeat is a periodic signal from a running process or worker to a supervising system. It helps the supervisor detect a failure, and it may communicate progress.

For example, during a long Temporal Activity, the worker can record heartbeats. If the service does not receive one within the configured heartbeat timeout, it can mark the attempt as failed and retry according to its policy. Heartbeat details can carry a small progress checkpoint for the next attempt. This does not guarantee that the old attempt has stopped; the work must remain safe if repeated. See [Temporal — Detecting Activity failures](https://docs.temporal.io/encyclopedia/detecting-activity-failures) for the concrete semantics.

An infrastructure heartbeat is not a request for a model to analyze the world.

### Agentic heartbeat

Some agent systems instead use the term to mean periodically waking an agent so it can observe its environment and evaluate whether there is anything useful to do.

```text
Scheduler wakes the agent
    -> Read the relevant current state
    -> Evaluate standing responsibilities
    -> Act within permissions, escalate, or do nothing
    -> Record the outcome
    -> Return to idle
```

OpenClaw is one example of this terminology. Its current documentation describes periodic monitoring as ordinary automation jobs with their own schedule, context, execution policy, delivery policy and history. Earlier heartbeat monitors can be migrated into these jobs. It explicitly supports quiet results when nothing needs attention. See [OpenClaw — Automation](https://docs.openclaw.ai/automation).

This is also an example of why product terminology is not a durable architectural standard. A separate heartbeat subsystem may disappear while the underlying monitoring pattern remains.

| Question | Infrastructure heartbeat | Agentic heartbeat |
| --- | --- | --- |
| Main purpose | Detect worker liveness or track progress | Decide whether something needs attention |
| Receiver | Supervising infrastructure | Agent runtime or monitoring workflow |
| Requires an LLM? | No | Sometimes, depending on the analysis |
| Missing signal | Possible failure of an active worker | Possible missed monitoring execution |

A production workflow can use both: a scheduler initiates monitoring work, while infrastructure heartbeats and timeouts supervise the execution itself.

## An agent is not continuously thinking

A scheduled agent does not normally keep a model running continuously. The scheduler, a background runtime or an event listener may remain available, but model execution happens in individual runs or turns.

```text
Time            09:00          09:30          10:00
Scheduler       -----------------------------------
Agent           [Run]  idle    [Run]  idle    [Run]
State             |              |              |
                  +--------------+--------------+
```

Separating responsibilities makes the system easier to reason about:

- **Scheduler or event receiver:** decides when to initiate work.
- **Harness:** supplies the environment, instructions, tools and enforced boundaries.
- **Model:** interprets the task and analyzes evidence or chooses authorized actions.
- **State storage:** records progress and outcomes across executions.
- **Human owner:** defines the duty, decides acceptable risk and remains responsible for the process.

A standing instruction in AGENTS.md or a CLAUDE.md file does not create an independent scheduler. It can define how work should be performed when the agent is invoked, while scheduling and tool permissions are runtime concerns.

The [Anthropic engineering article Building effective agents](https://www.anthropic.com/research/building-effective-agents) (19 December 2024) distinguishes workflows with defined control paths from agents that dynamically choose their own steps and tools. It recommends starting with simple, composable approaches and adding autonomy only where it improves the outcome. This is a useful principle for recurring work: a schedule does not require every step after it to be an agentic decision.

## Combine deterministic automation with AI judgment

Dependency vulnerability monitoring is a good example. A scheduled job can run existing audit tools:

```bash
composer audit
npm audit
```

Those commands are conventional automation, not AI. There is little benefit in asking a model to perform a routine operation that a reliable tool already performs directly.

The harder work is assessing relevance:

- Is the affected version actually installed, and is the advisory applicable?
- Does the application use the relevant functionality?
- Which API boundaries, applications or shared libraries may be affected?
- Could the upgrade break a contract?
- Which regression checks are appropriate?
- Does a finding require urgent attention or ordinary maintenance?

An effective design can be:

```text
Daily scheduler
    -> Run deterministic checks and collect sources
    -> Detect new or changed findings
        -> No changes: record successful check and finish
        -> Relevant changes: invoke agent for contextual analysis
    -> Provide evidence and recommendation
    -> Human owner decides what action to take
```

This design saves unnecessary model calls and keeps evidence collection grounded in tools. An agent's assessment of applicability is not a replacement for security verification, testing or an authorized patch decision.

The personal daily vulnerability monitoring and AI research discovery tasks discussed in the learning session are already examples of recurring agent work. Their organization-level counterpart would use current project data, a known owner, explicit access boundaries and a reviewable execution history.

## Define the recurring duty as a contract

A one-off prompt might say, “Review recently merged pull requests and identify potential architectural problems.” In an interactive session, an engineer can clarify ambiguous scope, correct the model's direction and stop unsafe work.

A recurring job cannot assume the same supervision is immediately available. Define the job's operational contract before enabling it.

| Contract element | Example |
| --- | --- |
| Objective | Identify integration risks across Symfony API, SDK and Nuxt |
| Trigger | Monday morning |
| Scope | Relevant PRs merged since the last successful review |
| Sources | GitHub, OpenAPI specification, architectural documentation |
| Permissions | Read-only access to the relevant repositories and records |
| Output | Concise findings with PR links and supporting evidence |
| Escalation | Breaking contracts, security concerns and missing critical verification |
| Failure policy | Report unavailable sources or incomplete coverage |
| Owner | An engineer responsible for the review process |
| Limits | Time or cost budget, permitted tools, stop or disable mechanism |

The following is an illustrative reusable instruction, not a required product-specific configuration:

```markdown
# Weekly integration risk review

Review merged pull requests since the last successful run.

Prioritize:
- API contract changes.
- Shared component changes affecting multiple applications.
- Missing regression tests for high-risk changes.
- Unresolved architecture decisions.

Support each finding with a PR link, file reference,
or relevant test result.

Do not modify code, merge pull requests,
or change issue statuses.

Do not repeat unchanged findings.

If required sources are unavailable,
report incomplete coverage rather than claiming success.

Notify the engineering owner when a material
risk requires human attention.
```

The scheduler, credentials, runtime sandbox, cost and time limits should be controlled by the platform where possible rather than left to a natural-language request. The instruction may live in a skill or a version-controlled workflow. Shared project rules may live in AGENTS.md or CLAUDE.md. The scheduler's job configuration should reference the appropriate instructions and sources.

Human approval is a separate concern from scheduling. Authorizing an agent to run a review every Monday does not automatically authorize it to merge PRs, deploy code or modify project records.

## Persistent state and reliable execution

### Why a previous conversation is not sufficient

Suppose an agent finds the same architectural issue every day and sends the same alert. The report may be accurate, but the process quickly becomes noise. People may start ignoring it.

A recurring workflow needs to distinguish:

- new findings;
- previously reported findings that remain unchanged;
- changes in severity or evidence;
- resolved findings;
- findings waiting for human decisions.

A conversation may help provide context, but it does not by itself establish a reliable processing checkpoint, an alert history or proof that a job ran successfully. The important distinction is between context carried into the model and durable execution state.

A lightweight design might store a last successful review boundary, identifiers of inspected changes, known finding identifiers and statuses, and the latest run outcome. The exact storage mechanism depends on the platform and the scale of the job; a dedicated orchestration service is not automatically necessary.

For example, a weekly report should use the last successfully completed review as its boundary rather than blindly assuming it covered the previous calendar week. If a run fails, advancing that boundary incorrectly could cause changes to be missed.

### Quiet success is different from silence caused by failure

For a monitor configured to notify only about significant issues, define at least three outcomes:

| Outcome | Meaning |
| --- | --- |
| Success, no findings | Required checks completed; nothing material needs attention |
| Success, findings detected | Checks completed; a finding needs action or review |
| Failed or incomplete | One or more required checks did not complete |

If GitHub is inaccessible, the workflow must not interpret an empty response as evidence that the repository is healthy. It must preserve the difference between no findings and missing coverage.

An external run history or other reliable status record is especially useful when the end-user notification policy is quiet. Otherwise, a broken monitor and a healthy quiet monitor look exactly alike.

### Missed launches, repeated launches and overlapping work

Scheduling does not automatically provide exactly-once execution. For example:

- [Google Cloud Scheduler](https://docs.cloud.google.com/scheduler/docs/overview) describes at-least-once delivery and recommends idempotent targets. It can provide a stable scheduled invocation time for deduplicating retries.
- [Kubernetes CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) documents approximate scheduling, possible duplicated or missed jobs, concurrency behavior and missed-start deadlines.

These are properties of specific schedulers, not guarantees that every agent platform behaves identically.

An idempotent operation is one that can be repeated without producing additional unintended side effects. For a recurring AI report, the text does not need to be identical every time; the durable effects must nevertheless be safe. Retrying the review should not create multiple identical issues or send duplicate alerts.

Practical safeguards to consider:

- Assign a stable identity to a scheduled occurrence or finding.
- Only advance checkpoints after the relevant coverage succeeds.
- Decide whether overlapping executions should be skipped, queued or permitted.
- Make write operations safe to retry, or leave them behind an approval boundary.
- Set an explicit policy for missed runs and expired work.
- Make it possible to pause the workflow and inspect errors.

The stochastic nature of a model adds another difficulty: repeated runs on the same input can reach different analytical conclusions. Deduplication of notifications and evaluation of the findings are separate responsibilities.

## Cost and cadence

Frequency is an organizational decision, not a contest to use the fastest available scheduler.

If a heartbeat runs every five minutes around the clock, a 30-day month has 8,640 scheduled checks. At an illustrative average cost of $0.05 per check, that is $432. A daily check under the same assumptions costs $1.50.

| Cadence | Runs per 30 days | Illustrative cost at $0.05/run |
| --- | ---: | ---: |
| 5 minutes | 8,640 | $432 |
| 15 minutes | 2,880 | $144 |
| 30 minutes | 1,440 | $72 |
| 1 hour | 720 | $36 |
| 1 day | 30 | $1.50 |

These figures are arithmetic examples, not current product prices or measured consumption. A real run may involve variable tokens, tool costs, infrastructure, retries and the engineer's review time; subscriptions may use different consumption models.

Set the cadence according to the maximum acceptable discovery delay. A temporary deployment check and a weekly architecture assessment have different urgency. If reliable events are available, use them to avoid unnecessary polling. If a cheap deterministic check can establish that no input changed, use that before invoking a model.

An organization should evaluate the accepted results, not just how many times agents run. Assess useful findings, misses, duplicate and noisy alerts, incomplete coverage, resource consumption and time required for human follow-up. Compare the process with a conventional script or manual review before assuming AI adds value.

## Current implementation options

The product details below were verified against public documentation on 21 December 2026. Features, plans, configuration interfaces and session lifetimes can change; consult the linked documentation before implementation.

### Claude Code

[Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks) documents three execution options:

| Option | Execution environment | Typical use |
| --- | --- | --- |
| /loop | A running CLI session | Short-term polling during development |
| Desktop scheduled tasks | The local machine | Recurring work requiring local files and tools |
| Cloud scheduled tasks | A cloud environment | Work that should run without the local computer |

For example, in an active CLI session:

```text
/loop 10m Check whether the current PR has new failed CI runs
or unresolved review comments. Do not modify code.
```

This is suitable for monitoring a particular PR temporarily. Session-scoped tasks run while Claude Code is running and available to execute them. The docs describe restoration of some saved tasks on session resume, but missed occurrences during downtime do not automatically replay. The documented recurring-task expiration changed from seven days to 30 days starting in v2.1.330; tasks created on older versions retain their earlier limit.

The CLI supports fixed intervals and, for suitable loops, agent-selected intervals. The documented project-level .claude/loop.md can customize the default prompt for a bare /loop, but it is not a registry of separately scheduled jobs.

For persistent organization-level work, [Claude Code cloud scheduled tasks](https://code.claude.com/docs/en/routines), formerly called routines, provide schedule-based execution and support API and GitHub event triggers. They are distinct from a loop bound to the developer's current session.

### Codex and ChatGPT

[OpenAI's Scheduled tasks documentation](https://developers.openai.com/codex/automations) redirects to the current ChatGPT documentation and describes standalone and chat-scoped scheduled tasks.

The documented options include:

- Desktop-based tasks working with a local project or an isolated Git worktree. The local computer and application have to remain running when local files are needed.
- Web-based tasks using accessible uploads, connected services and available skills, rather than a local project folder.
- Supported event-triggered tasks on eligible plans and interfaces, including GitHub pull request activity.
- Cloud Team Tasks for managed team use, with the team's configured account and connections.

The Codex CLI and IDE extension can help prepare and test a reusable instruction or script; the Scheduled management interface itself is not provided there. Use the web or desktop surface as appropriate.

The [OpenAI Agents API scheduled automations guide](https://developers.openai.com/api/docs/guides/agents-api/sessions/automations) separately describes starting new agent sessions or continuing existing ones on a cron schedule. That is relevant when designing a custom agent platform, not a requirement for using the built-in ChatGPT feature.

Do not assume that a hosted task has access to a developer's uncommitted local code or local MCP configuration. The execution environment and connected sources determine what is available.

### GitHub Actions and ordinary CI

A team does not have to adopt an agent product's scheduler. Existing CI can own initiation, invoke a supported agent integration when needed and retain workflow history.

A scheduling fragment for GitHub Actions:

```yaml
on:
  schedule:
    - cron: '15 8 * * 1'
      timezone: 'Europe/Warsaw'
  workflow_dispatch:
```

This declares a Monday 08:15 local-time schedule and a manual trigger. It is not a complete workflow or an agent invocation. The current [GitHub Actions event documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) describes IANA time zone support, execution from the default branch and the possibility of delays or dropped scheduled jobs under heavy load.

One important team advantage is that the schedule and referenced instructions can live in version control and go through code review. Existing jobs can run conventional checks before invoking an agent.

Prefer the simplest environment that meets the access, reliability and ownership requirements. Personal local loops are useful for temporary work but may be inappropriate for a shared responsibility that must continue when their creator is offline.

## Selecting work for organizational adoption

| Engineering activity | Good initial mechanism | Reason |
| --- | --- | --- |
| Review each pull request | Event-driven | PR events identify the relevant work |
| Weekly architecture and integration risk review | Scheduled | Aggregate changes into a reviewable report |
| Monitor an active PR during development | Temporary heartbeat | Check for relevant changes while work is in progress |
| Check whether staging is available | Ordinary monitoring | No LLM is needed for an availability probe |
| Diagnose repeated CI failures | Event-driven or scheduled analysis | Contextual reasoning may help classify causes |
| Audit documentation freshness | Scheduled | Periodic comparison against current implementation |
| Detect stalled agent tasks | Infrastructure monitoring or heartbeat | Use reliable status and progress signals first |
| Fix findings automatically | Separate bounded workflow | Writing code needs independent verification and appropriate authorization |

Begin with a defined read-only task that is already understood and useful when performed manually. Test it once using representative data, review its evidence, then schedule it with an owner and limits. Inspect the first few runs, including quiet results and failures, and compare the net benefit with its original manual or deterministic alternative.

Avoid a universal agent with a standing request to monitor all engineering activity and fix whatever it discovers. Broad objectives make coverage, costs, authority and escalation harder to evaluate. Several independent workflows with clear contracts are generally easier to maintain and disable.

Ask, before increasing autonomy:

- Is there a regular duty worth delegating, rather than an automation looking for a use case?
- Can a deterministic tool do it more reliably?
- What triggers the work, and what happens if a trigger is missed?
- Which sources and permissions are required?
- What state must survive the run?
- Who handles an escalation or failed run?
- How can the team determine whether the process provides net value?
- Can another engineer inspect, change or disable it without its creator?

These questions connect recurring work to other organizational adoption topics: corporate source contracts, agent configuration regression checks, limited authority, delivery economics, human oversight capacity and transfer of practices without their original author.

## Main takeaway

Recurring work is a way to make AI-assisted engineering a managed operating practice rather than an occasional interaction. Scheduling defines when a known duty is performed; an agentic heartbeat checks whether something needs attention; an event-driven workflow reacts to a change. Ordinary automation and AI judgment should be combined according to their respective strengths.

The difficult organizational question is not whether an agent can wake up repeatedly. It is whether the resulting work remains useful, verifiable, bounded, safe to retry, observable when it fails, and owned by the team.

## Sources and further reading

The following sources were inspected during the learning session on 21 December 2026. Product documentation is evolving; the verification date is not a guarantee of later availability.

- Anthropic Engineering, [Building effective agents](https://www.anthropic.com/research/building-effective-agents), published 19 December 2024. Architectural distinction between predefined workflows and model-directed agents; emphasizes simple composable patterns and evaluation.
- Claude Code Docs, [Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks) and [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines). Verified 21 December 2026, including documented session limits and v2.1.330 change.
- OpenAI, [Scheduled tasks](https://developers.openai.com/codex/automations), and [Scheduled automations — Agents API](https://developers.openai.com/api/docs/guides/agents-api/sessions/automations). Verified 21 December 2026.
- OpenClaw Docs, [Automation](https://docs.openclaw.ai/automation). Verified 21 December 2026; current treatment of periodic monitoring, quiet results, and heartbeat migration.
- Temporal Docs, [Detecting Activity failures](https://docs.temporal.io/encyclopedia/detecting-activity-failures). Verified 21 December 2026; heartbeat timeouts, progress details and retry behavior.
- Google Cloud Docs, [About Cloud Scheduler](https://docs.cloud.google.com/scheduler/docs/overview). Inspected documentation dated 29 July 2026; at-least-once delivery and deduplication.
- Kubernetes Docs, [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/). Verified 21 December 2026; scheduling limitations, idempotency, concurrency and missed schedules.
- GitHub Docs, [Events that trigger workflows — schedule](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule). Verified 21 December 2026; timing, default branch, time zones and reliability limitations.

The engineering examples and cost calculations in this note are illustrative, not executed experiments or evidence of productivity gains. Persistent state was introduced in the session as a foundation for reliable recurring work, not explored through a full implementation or recovery experiment.
