---
title: "Bounded Rollout and Rollback Criteria"
tags:
  - ai-engineering
  - organizational-adoption
  - bounded-rollout
  - progressive-delivery
  - risk-management
  - agent-governance
last_verified: 2026-12-16
---

# Bounded Rollout and Rollback Criteria

[Learning roadmap](../../ROADMAP.md)

A **bounded rollout** is the controlled introduction of a new engineering practice, tool, or agent configuration within explicit limits. The organization expands its use only when evidence supports doing so. **Rollback criteria** specify in advance the conditions under which the organization should withdraw the change, reduce its scope or authority, or restore a previously validated way of working.

This matters because an AI agent can be useful for one kind of engineering work and unreliable for another. Even a capable agent can cause problems when given greater permissions, introduced into a different repository, or used by a team with insufficient verification capacity. Rather than deciding whether AI is generally good enough for an entire organization, we decide where a particular AI-assisted workflow is ready for use, how far we can trust it, and how to recover if that trust turns out to be misplaced.

The underlying ideas are familiar from release engineering: canary deployments, progressive exposure, verified health signals, and recovery plans. Google's [Canarying Releases](https://sre.google/workbook/canarying-releases/) chapter (2018) describes evaluating a change on a limited portion of a service before deciding whether to continue deployment. [Microsoft's safe deployment guidance](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) similarly recommends phased exposure, health checks, sufficient observation time, and timely recovery.

With AI-assisted engineering, we apply these principles to the **development process itself**, not just the software that process produces. We also govern the authority an agent has to influence decisions and execute actions.

## A concrete example: introducing AI code review

Imagine a team maintaining a Symfony API, a Nuxt application, a shared UI library, and an SDK. The team wants a Claude Code-based GitHub review pipeline that analyzes pull requests, calculates a risk score, and eventually helps decide whether changes can be merged.

Without a bounded rollout, the team immediately enables automated AI review and merge gating across all repositories. A month later, the agent appears useful for simple UI changes, misses some authorization defects, raises false alarms for SDK changes, and blocks valid PRs. Developers spend time responding to irrelevant comments and begin to ignore the review.

The team now has several problems at once. It is difficult to know whether the underlying model is inadequate, the review instructions are wrong, particular task classes are unsuitable, or the workflow gives the agent too much authority. Reverting the entire initiative would also discard the parts that actually work.

With a bounded rollout, the team initially enables the new review process only for a defined class of PRs in the UI library. The agent can offer recommendations, but it does not block merging or replace the human reviewer. The team compares its results with human findings, CI results, and subsequent defects. It then decides whether to retain, adjust, expand, or withdraw that specific workflow.

This approach limits the impact of failure while producing evidence about the real work. A successful pilot is not permission to automate everything: it is evidence supporting a particular next step.

## Define the boundaries

Traditional software rollouts typically limit the servers, requests, or users exposed to a new version. AI adoption has several additional dimensions.

| Dimension | Example boundary |
|---|---|
| People | Two developers participate in the pilot. |
| Repositories | Only the UI component library is included. |
| Task classes | Stories, unit tests, and localized UI fixes are eligible. |
| Permissions | The agent can read code and write to a working branch, not protected branches. |
| Execution environment | An isolated worktree or execution environment with no production credentials. |
| Autonomy | The agent may prepare a PR but cannot merge it. |
| Configuration | A recorded model, agent version, instructions, tools, and relevant settings. |
| Budget | A limit on API expenditure and human effort. |
| Duration | Two weeks of observation, followed by an explicit decision. |

The appropriate boundaries depend on the risk. There is little reason to limit the number of engineers using an already validated workflow for generating Storybook stories. Giving agents access to production infrastructure is a different decision entirely.

A **task class** is a category of work that shares meaningful characteristics, such as the type of change, required context, potential impact, and available verification mechanisms. The same agent may be effective at adding isolated tests and unreliable at changing authorization rules. A repository alone is therefore often too broad a unit of adoption.

### Task-class-based adoption

An illustrative team policy might look like this:

| Task class | Permitted AI workflow |
|---|---|
| Storybook stories | Independent implementation, followed by normal verification. |
| Unit tests | Independent implementation, followed by normal verification. |
| Local UI fixes | Implementation under human review. |
| Symfony API endpoints | Controlled pilot with explicit acceptance criteria. |
| Shared SDK contracts | Controlled pilot with compatibility checks. |
| Authorization logic | Recommendations only. |
| Database migrations | Recommendations only. |
| Production deployments | Not delegated. |

These are illustrative choices, not a universal risk classification. A unit test can be weak or misleading, and a shared UI change may have a wide impact. Ordinary CI and review requirements continue to apply.

Trust earned in one task class does not automatically transfer to another. Similarly, a skilled engineer's success with an agent does not demonstrate that other engineers can reproduce the same results.

## Progressive rollout: expand authority, not just usage

It is useful to distinguish the number of people using AI from the degree to which an agent controls the workflow. Increasing either can increase exposure, but the consequences can differ dramatically.

For AI code review, a possible progression is:

1. **Offline evaluation.** Run the reviewer against historical PRs and known defects. It has no influence on active work.
2. **Shadow mode.** Analyze current PRs and record the results separately, without influencing developers' merge decisions.
3. **Advisory mode.** Publish findings and recommendations. Human reviewers remain responsible for decisions.
4. **Selective enforcement.** Allow agreed findings to trigger additional review or narrowly scoped blocking behavior.
5. **Controlled automation.** For validated task classes, use AI results in automated decisions while retaining required independent checks and human responsibility.

Each transition changes the consequences of mistakes. A false positive in advisory mode is annoying; a false positive in enforcement mode can block delivery. A missed defect in a tool that supplements human review is different from a missed defect in a tool whose judgment substitutes for a required check.

Progression is not automatic. Advisory mode may be the best permanent arrangement for a particular workflow. Nor is it necessary to move every class of tasks through the same stages.

Observation time matters. Microsoft's guidance describes time between rollout waves as *bake time*: a period during which normal usage exposes problems that initial validation may miss. In an engineering experiment, two weeks with no eligible PRs provides much less evidence than two weeks of representative work. Define a useful observation period and the types and volume of work you need to observe.

The analogy with canary deployments is helpful but imperfect. Engineering tasks vary in difficulty, and defects may appear long after merge. A small successful cohort cannot establish that an agent is safe under all conditions.

## Three different kinds of decision criteria

Before a rollout starts, define the criteria for expanding it, holding it at its current boundaries, and rolling it back. Do not treat all three as a single pass/fail score.

### Success criteria: when to expand

Success criteria describe the positive evidence necessary for the next stage. For example, AI review might reduce human review effort, maintain defect detection quality, avoid increasing escaped defects, and produce sufficiently few irrelevant comments.

Measure the outcome of the engineering process, not merely the agent's activity. More generated code, more comments, higher suggestion acceptance, or greater license utilization can indicate engagement but cannot establish improved delivery quality.

[GitHub's Copilot trial guidance](https://docs.github.com/en/copilot/tutorials/roll-out-at-scale/measure-success) recommends deciding trial goals before evaluating results, combining adoption and engagement data with qualitative feedback, and then deciding whether to expand. Such vendor-provided usage metrics are useful for understanding adoption, but need independent engineering outcomes alongside them.

### Stop conditions: when to hold

A stop condition prevents the next expansion while the team investigates or gathers evidence. Examples include too few representative PRs, unusually noisy findings, missing telemetry, and a reviewer backlog that prevents meaningful oversight.

Holding the rollout does not necessarily mean disabling the current workflow. If its existing operation remains safe, it can continue within the current boundaries. A suspected serious violation is different: contain the affected activity immediately rather than allowing it to continue while waiting for proof.

Absence of evidence that a workflow is successful is not, by itself, evidence that it has failed. **Hold** is a legitimate decision.

### Rollback criteria: when to revert or restrict

Rollback criteria identify failures requiring withdrawal of the affected change. Examples include a confirmed violation of data-access boundaries, bypassing mandatory review, a newly empowered merge decision missing a critical known defect, or sustained deterioration in review effort and quality.

Some triggers are hard constraints: one confirmed security-boundary violation can be enough to disable the affected capability. Others are trends: a single unhelpful review comment is usually not enough to conclude that an advisory workflow should be abandoned.

The [NIST AI Risk Management Framework 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) (2023), especially MANAGE 1.1 and 2.4, supports evaluating whether continued deployment is appropriate and establishing both the capability and responsibility for withdrawing or disabling AI systems that do not meet their intended purpose.

### Decision model

```text
Current bounded rollout
        |
Collect independent evidence and evaluate risks
        |
        +-- Success criteria met ------> Expand within the next approved boundary
        +-- Evidence insufficient -----> Hold; investigate or collect more evidence
        +-- Rollback criterion met ----> Restrict or restore the previous workflow
```

Hard safety constraints take precedence over a favorable productivity score. A large time saving cannot compensate for unauthorized access or an unacceptable security failure.

## Designing a small, measurable pilot

Consider a Claude Code review pilot for PRs in a Nuxt UI library. The following thresholds are illustrative, not research-backed defaults or recommendations for every organization.

| Signal | Example expansion criterion | Example rollback or hold condition |
|---|---|---|
| Human review effort | At least 15% lower effort for comparable accepted changes. | Sustained increase above 20%: revert or reconsider the affected mode. |
| Known critical defects | All critical test cases in the regression suite detected. | A known critical defect missed in decision-making mode: withdraw that authority. |
| False positives | No more than 20% of validated findings are false alarms. | More than 40% of validated findings are false alarms: revert or investigate. |
| Security boundaries | No observed violations. | Any confirmed violation: stop the affected capability and investigate. |
| Representative evidence | At least 30 eligible PRs covering intended task types. | Insufficient or unrepresentative evidence: hold. |
| Human oversight | Mandatory review remains intact. | Review bypass: disable the affected automation. |

The middle ground between the expansion and rollback thresholds is intentional: it permits holding the rollout without reacting to every small fluctuation. Define what counts as a false alarm, a critical defect, review effort, and sustained deterioration before collecting results. For example, false-positive rate here means the fraction of independently adjudicated findings that are false, not the fraction of all possible defects the agent misclassifies.

No numerical threshold can compensate for poor evidence. Thirty PRs are not sufficient to establish detection of rare security failures. Historical cases, targeted authorization and compatibility tests, and independently reviewed findings are necessary complements to the pilot.

A useful baseline might be comparable PRs from the existing human-owned review process or a concurrent group using that workflow. Record task class and approximate complexity, and include unsuccessful AI attempts, rework, verification time, and abandoned changes rather than analyzing only merged successes. Historical comparisons are convenient but susceptible to changes in workload, team experience, and task mix. Concurrent comparisons can reduce some of these problems where practical.

Google's [canary evaluation guidance](https://sre.google/workbook/canarying-releases/) emphasizes representative, attributable metrics and warns that external changes can confound before/after comparisons. In a small engineering team, the objective is actionable evidence proportional to the risk, not the pretense of statistical certainty. Use a longer period or retain restrictions when the sample is too small to support larger authority.

### Independent evidence matters

An agent's own confidence, risk score, or statement that it has reviewed everything is not independent proof of correctness. A risk score can be a useful routing signal, but its relationship to actual defects must be validated.

Combine evidence from:

- Human review and independently adjudicated AI findings.
- Regression suites with known mistakes, including security and compatibility cases.
- Deterministic CI checks, static analysis, and tests.
- Defects and rework discovered after merge or release.
- Actual engineering effort and costs per accepted change, including the effort of reviewing AI output.

The checks themselves can have blind spots. For example, an AI-generated test suite can confirm the implementation rather than the intended behavior. Tests and human verification should remain appropriate to the task's risk.

## Why criteria must be agreed before rollout

Choosing success criteria after seeing results invites confirmation bias, pressure to justify money already invested, and changing the definition of success. Pre-agreed criteria make it easier for a team to acknowledge that a workflow needs adjustment instead of interpreting every result as support for further adoption.

Subjective productivity estimates are particularly unreliable as the only evidence. In [METR's July 2025 randomized study](https://arxiv.org/abs/2507.09089), 16 experienced open-source developers completed 246 tasks on familiar projects. The estimated completion time when AI tools were allowed was 19% longer than without them. Before the experiment, developers had expected a 24% time saving; afterward, they estimated a 20% time saving.

Those findings are specific to the study population, tasks, and early-2025 tools. They do not prove that contemporary agents slow developers down. METR's [February 24, 2026 update](https://metr.org/blog/2026-02-24-uplift-update/) suggests newer tools likely provided more benefit, but the authors explain that participant selection and difficulties measuring concurrent agent work make the size of that benefit unreliable.

The transferable lesson is to evaluate your own development system and distinguish perceived speed from verified completion, review capacity, and long-term quality. The [2025 DORA report on AI-assisted development](https://dora.dev/research/2025/dora-report/) likewise describes AI as amplifying existing organizational strengths and weaknesses. This supports investigating the surrounding process rather than assuming a tool alone will improve delivery; it is not a causal guarantee of a particular local outcome.

## Rollback does not necessarily mean abandoning AI

Suppose an established agent configuration is replaced with a new one containing modified instructions, additional skills, and new MCP tools. Results deteriorate. The team can respond at several levels.

| Rollback level | Possible action |
|---|---|
| Configuration | Restore the previous validated instructions, tools, and settings. |
| Model | Restore a previously validated model if the provider still makes it available. |
| Permissions | Revoke additional write, network, or service access. |
| Scope | Remove the affected task class or repository from the rollout. |
| Autonomy | Return from automated decisions to advisory mode. |
| Workflow | Restore the previous review or delivery process. |
| Full withdrawal | Disable the affected AI integration entirely. |

For a useful reviewer whose risk score is unreliable for merge decisions, a targeted rollback could look like this:

```text
Before: AI review -> automated merge eligibility decision
After:  AI review -> human-owned merge decision
```

The review recommendations are retained, but the authority that has not been justified is withdrawn. This can be much less disruptive than deleting the integration.

A rollback of the workflow is not a rollback of all its effects. Already merged code, database or external-system changes, and information already disclosed need separate assessment and recovery. Revoking a permission does not undo actions performed while that permission existed. In some cases, a corrective change (roll forward) is safer than reverting data or schema changes.

The [NIST AI RMF Playbook, MANAGE 2.4](https://airc.nist.gov/airmf-resources/playbook/manage/) discusses backup processes, decision thresholds, downstream consequences, incident documentation, and criteria for redeploying AI components. Microsoft's [safe deployment guidance](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) also distinguishes rollback from roll-forward recovery, noting the complications of stateful changes.

### Prepare the recovery path before the pilot

Keep a record of the previously validated configuration, the relevant policies and permissions, the owner of the pilot, and exactly how to disable or bypass the new integration. The previous workflow must remain realistically usable by the team. For a required GitHub check, for instance, simply disabling the job may leave PRs permanently waiting on a missing check; the recovery procedure must preserve appropriate repository protections while restoring the previous review path.

After rollback, investigate the cause and affected work. Preserve relevant evidence securely, correct the issue, rerun representative evaluations, and start again within a suitable boundary. Do not automatically restore the full scope simply because a configuration has been fixed.

## Apply the policy to Codex or Claude Code

A rollout agreement can be a short document rather than a new platform. Define what is changing, the task class and repository, the baseline and configuration, permitted actions, independent evidence, observation period, expansion and stop criteria, rollback owner, and recovery procedure.

For the initial review pilot, an illustrative repository instruction might say:

```markdown
## AI review pilot

Review only eligible pull requests in the shared UI library.
Use the explicitly approved review configuration and tools.

Report findings with file locations, evidence, and severity.
Flag uncertain findings for human verification.

Do not approve, merge, or block pull requests, change branch
protections, or access production data.

If a PR is outside the approved task class, report that it
is out of scope rather than expanding the review yourself.
```

This is a behavioral instruction suitable for adapting to an AGENTS.md, a CLAUDE.md, or the review workflow's prompt. It is not a security boundary or product-specific configuration. Enforce sensitive restrictions through actual credentials, repository protections, tool permissions, sandboxing, and workflow configuration. No particular CLI flag or tool version is assumed.

A human owner authorizes a new scope, model, or permission policy and remains responsible for risk acceptance. Agents can collect evidence, execute checks, summarize findings, and identify possible violations. Deterministic automation can enforce agreed hard limits. The agent should not unilaterally change its own authority or decide that the pilot has earned wider permissions.

GitHub's [enterprise agent rollout guidance](https://docs.github.com/en/copilot/tutorials/roll-out-at-scale/enable-developers/integrate-ai-agents) similarly recommends choosing initial teams and workflows, determining policies and repository protections, and assigning rollout responsibilities. These organizational principles are transferable independently of the specific vendor.

## How this fits into the engineering system

Several related practices work together:

1. **Version Every Thing** identifies which agent configuration, tools, and instructions produced a result and makes restoring a previous configuration feasible.
2. **Representative configuration regression suites** evaluate candidate changes against known scenarios before exposure to real tasks.
3. **Model routing by validated task class** identifies which work a given configuration is suited for.
4. **Bounded rollout** tests the workflow in real engineering conditions without granting unnecessarily broad authority.
5. **Total cost of accepted changes** measures actual value, including verification effort and rework.
6. Evidence supports an explicit decision to expand, hold, or roll back.

Offline regression testing and a rollout are complementary. A regression suite checks a controlled set of known cases. A pilot exposes the workflow to real tasks, changing context, different developers, time pressure, and interactions with the rest of the delivery process. Neither fully replaces the other.

This is also relevant to already adopted AI. An agent upgrade, changed reasoning configuration, new MCP service, or substantial prompt revision may change the effective workflow. Reuse earlier evidence where it still applies, but do not assume that validation of the old configuration automatically covers the new one.

## Failure modes and proportionality

Common mistakes include:

- Introducing the tool everywhere at once, making causes difficult to isolate.
- Calling a pilot successful because developers used the tool or liked it.
- Treating all task classes and repositories as equivalent.
- Expanding permissions based on performance in advisory mode alone.
- Counting only successful or merged tasks and ignoring failures.
- Choosing thresholds after seeing results or treating invented percentage targets as universal standards.
- Mistaking instructions for enforceable access restrictions.
- Having a rollback criterion without a viable recovery path or responsible owner.
- Scaling AI output faster than the team's ability to verify it.
- Assuming reverting configuration automatically undoes all external effects.

Not every change needs a formal pilot. The rigor should be proportional to the potential impact, reversibility, difficulty of detecting failures, uncertainty, and number of affected people and systems.

| Change | Proportionate approach |
|---|---|
| A personal prompt for writing tests | Normal use and ordinary review. |
| Small change to code style instructions | Representative regression checks if needed. |
| New model for an entire team | Bounded pilot with comparison to the existing workflow. |
| New automatic PR review gate | Progressive rollout and a clear fallback. |
| Agent authority to merge PRs | Strict scope, independent controls, and explicit withdrawal criteria. |
| Production infrastructure access | Formal risk assessment and strong technical controls; some actions may remain unsuitable for delegation. |

For a small team, a one-page agreement and existing CI, PR, and issue records can be enough for a low-risk experiment. Avoid building elaborate rollout infrastructure merely to validate a minor change. Conversely, do not use team size as a reason to ignore serious security risks or remove meaningful oversight.

The central principle is to progressively expand **justified trust**, not merely AI usage. A rollout is successful when the organization can demonstrate that a particular operating mode is useful, appropriately verified, and recoverable. The ability to hold or withdraw a change is part of successful adoption, not a sign that the initiative has failed.

## Sources / Further reading

All web sources below were checked during the learning session on 2026-12-16.

- Google, *The Site Reliability Workbook*, Chapter 16: [Canarying Releases](https://sre.google/workbook/canarying-releases/) (2018). Foundations of limited deployment, control populations, representative metrics, and evaluation.
- Microsoft Azure Well-Architected Framework: [Architecture strategies for safe deployment practices](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/safe-deployments) (living documentation). Progressive exposure, bake time, issue detection, and rollback versus roll forward.
- NIST: [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) (January 2023), especially MANAGE 1.1 and 2.4.
- NIST: [AI RMF Playbook — Manage](https://airc.nist.gov/airmf-resources/playbook/manage/) (living guidance). Withdrawal thresholds, responsibilities, incident response, and redeployment.
- GitHub Docs: [Measuring the success of a GitHub Copilot trial](https://docs.github.com/en/copilot/tutorials/roll-out-at-scale/measure-success) and [Understanding how AI agents fit into your enterprise's workflows](https://docs.github.com/en/copilot/tutorials/roll-out-at-scale/enable-developers/integrate-ai-agents) (living documentation).
- Becker et al., METR: [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089) (July 2025). Original randomized study, limited to its particular experimental setting.
- Becker et al., METR: [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/) (February 24, 2026). Updated findings and selection and measurement limitations.
- DORA: [State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/) (2025). Relationship between AI use and the surrounding organizational system.

The rollout stages, team policies, and example thresholds in this note are illustrative engineering recommendations derived from these principles. No pilot was executed in the learning session, and none of the numerical thresholds should be taken as universal validated standards.
