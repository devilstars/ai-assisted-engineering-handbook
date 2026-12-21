---
title: "Total Cost of Accepted Changes"
tags:
  - ai-engineering
  - organizational-adoption
  - delivery-economics
  - cost-accounting
  - code-review
last_verified: 2026-12-11
---

# Total Cost of Accepted Changes

[Learning roadmap](../../ROADMAP.md)

The total cost of an accepted change is the combined cost of bringing a software change to the point where a team is willing to accept it. It includes understanding the requirement, implementation, verification, correction, coordination and integration, not just writing code.

This matters in AI-assisted engineering because generating code can become dramatically cheaper without making successful delivery cheaper. A coding agent may produce a patch in minutes, but a senior engineer may spend an hour discovering whether it is correct. The organization pays for both.

The question is not simply “How quickly can the agent implement this?” It is “How much does it cost us to obtain a correct, verified, accepted result?”

This is the change-level counterpart to [Economics of completed work - cost, capacity and cash](economics-of-completed-work-cost-capacity-and-cash.md), which considers cost, capacity and cash at the organizational level.

The model below is a practical synthesis, not a standardized industry accounting framework.

## Why faster implementation is not necessarily cheaper delivery

Imagine adding a Symfony API endpoint for listing library items with filtering and pagination. The work includes authorization, an OpenAPI contract update, SDK changes, integration tests and code review.

Here are two illustrative workflows for the same requirements and acceptance standard. These figures are hypothetical, not measured project results.

| Human effort | Without AI | With an AI agent |
|---|---:|---:|
| Preparation | 30 min | 40 min |
| Implementation and agent steering | 120 min | 30 min |
| Verification | 45 min | 90 min |
| Corrections | 15 min | 80 min |
| **Total** | **210 min** | **240 min** |

The agent reduced human implementation effort by 75%, but total human effort increased by roughly 14%.

Suppose that during review the engineer discovers that the agent:

- used an inappropriate authorization mechanism;
- did not test access to another user's resources;
- generated SDK code inconsistent with the API contract;
- modified unrelated files.

The patch appeared quickly, but understanding and correcting it took longer than expected.

This is **local optimization**: improving one stage while making the overall delivery process less efficient. The example does not imply that agents normally increase costs. It shows why implementation speed alone cannot establish whether they reduce costs.

## The cost model

An accepted change normally moves through several stages:

1. **Intent and specification:** understand the problem, clarify requirements, establish constraints and acceptance criteria.
2. **Implementation:** write code or delegate it to an agent, supply context and steer its work.
3. **Verification:** inspect the diff, run tests, check architecture and security, and compare the result with the intended behavior.
4. **Rework:** fix problems, repeat verification and potentially discard unsuccessful implementations.
5. **Integration and acceptance:** synchronize dependent components, resolve conflicts, satisfy required approvals and integrate the result.

The sequence is not necessarily linear. Verification can reveal a problem with the requirements, sending the work back to the specification stage.

A useful cost classification is:

| Cost category | What it includes |
|---|---|
| Specification | Analysis, requirements, context preparation, clarification |
| Implementation | Human coding and agent steering |
| Compute | Model usage, attributable subscription charges, agent execution |
| Verification | Human review, AI review, testing and CI |
| Rework | Corrections, retries and repeated checks |
| Integration | Merge conflicts, cross-package changes, contract synchronization |
| Coordination | Communication, handoffs, approvals |
| Shared setup | Attributable cost of maintaining agent rules, tools, workflows and verification infrastructure |

A simple monetary model is:

```text
Cost of accepted change =
    human labor
  + model and agent execution costs
  + attributable infrastructure costs
  + allocated shared setup and support costs
```

Human labor includes time spent in all the stages above. Verification and rework are categories of activity, not additional charges to add on top of labor and compute a second time.

Use loaded labor rates where appropriate: the organization's cost of an engineer's time, not necessarily their salary divided by working hours. Keep assumptions consistent across workflows.

### Human time, elapsed time and cash are different

An agent running for 30 minutes while an engineer works productively elsewhere does not necessarily consume 30 minutes of human labor. It does consume execution resources, and can affect elapsed delivery time.

Similarly, saving an hour of salaried engineering effort usually releases capacity rather than immediately reducing cash expenditure. That capacity has economic value if it can be used to deliver useful work or relieve a bottleneck.

Record active human effort, elapsed time and direct spending separately before combining them into an economic decision.

## Why an expensive model can be cheaper

Suppose an engineer costs the organization $60 per hour. Consider two hypothetical models performing the same task.

| Cost or activity | Cheaper model | More expensive model |
|---|---:|---:|
| Preparation | 15 min | 15 min |
| Agent steering | 20 min | 10 min |
| Verification | 45 min | 20 min |
| Correction | 40 min | 10 min |
| Human time | 120 min | 55 min |
| Human labor cost | $120 | $55 |
| AI cost | $1 | $8 |
| **Total** | **$121** | **$63** |

The higher-priced model is cheaper overall because the reduction in human effort outweighs its $7 additional model cost.

The break-even point is easy to calculate:

```text
Required human time saved (minutes) =
    extra AI cost / hourly labor cost * 60
```

At $60/hour, a model costing $7 more only needs to save seven minutes of human work to break even, assuming equivalent outcomes and other costs.

This is not a recommendation to always choose the strongest model. For a routine Storybook story or a small mechanical update, two models may deliver equivalent results with little human intervention. The cheaper model can then be the better choice.

Model selection is therefore a task-class decision. Compare actual accepted outcomes, not only token prices, model benchmarks or time until the first patch appears.

## Cost per attempt versus cost per accepted result

An agent run is not necessarily a delivered result. Suppose a team assigns ten comparable tasks to agents:

- Six are accepted without substantial corrections.
- Two are accepted after substantial rework.
- Two are abandoned because the proposed implementations are unsuitable.

Assume total spending across all ten attempts is $800, including review and correction.

| Metric | Calculation | Result |
|---|---|---:|
| Cost per task attempted | $800 / 10 | $80 |
| Accepted changes | 6 + 2 | 8 |
| Cost per accepted change | $800 / 8 | $100 |
| Acceptance rate | 8 / 10 | 80% |

The cost of unsuccessful attempts cannot disappear from the numerator merely because their patches were rejected.

For a cohort of comparable work:

```text
Average cost per accepted change =
    total attributable cost of all attempts
    / number of accepted results
```

Count retries and abandoned attempts, but do not count repeated attempts at the same task as multiple delivered changes. A task that ultimately falls back to manual implementation should include that fallback's cost when evaluating the end-to-end workflow.

Define the observation period and distinguish unfinished tasks from final rejections. If no changes are accepted, the ratio is undefined; report the expenditure and zero accepted outcomes rather than inventing a unit cost.

This distinction is particularly important with parallel agents. Starting five agents can accelerate exploration, but the effort spent reviewing and discarding four alternatives still belongs to the economics of the result.

## Define the acceptance boundary

What exactly counts as an accepted change?

| Event | Enough to count as accepted? |
|---|---|
| Agent declares completion | No |
| Code compiles | No |
| CI passes | Not necessarily |
| Pull request is opened | No |
| Required review and quality gates pass | Possibly, depending on the agreed boundary |
| Change is merged | Often, if acceptance criteria are met |
| Change is deployed and verified | A stricter possible boundary |

A reasonable working definition for a Symfony/Nuxt project is:

> A change satisfies agreed requirements, passes the required verification and approvals, and is integrated into the intended target branch.

The organization can instead choose verified deployment as its boundary. What matters for comparisons is consistency.

A human remains responsible for deciding what acceptance means, which risks are permissible, and what evidence is sufficient. Automated approvals can operate within that policy; an agent declaring its own work complete is not an independent acceptance decision.

### Acceptance is not proof of long-term quality

Imagine an update to a shared Nuxt UI component. Its Storybook examples work, CI passes and the PR is merged. A week later another application consuming the library reveals a compatibility regression.

The change was accepted under the original policy, but it created additional costs afterward.

Distinguish:

- **Cost of accepted change:** costs up to the defined acceptance boundary.
- **Lifecycle cost of change:** initial costs plus attributable subsequent maintenance, production fixes, rollback and incident response.

Measure downstream quality alongside acceptance cost. A workflow must not look cheaper merely because it moves verification and repair beyond the accounting boundary.

The [DORA software delivery metrics](https://dora.dev/guides/dora-metrics/) provide complementary measures, including change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate. They measure delivery performance rather than monetary cost per change.

For high-impact risks, use explicit safeguards and risk decisions rather than assuming a cheap expected cost makes an unsafe change acceptable. A rare authorization breach cannot be adequately assessed from a handful of successful PRs.

## Compare comparable work

A shared component update, an authorization redesign and a documentation correction are fundamentally different kinds of work.

Counting all PRs as equally valuable makes cost per PR misleading. A feature could be delivered through one PR or ten without changing its underlying value.

Use a meaningful unit of accepted work and group comparable tasks.

| Task class | Possible unit |
|---|---|
| UI component development | Accepted component or defined component behavior |
| API development | Completed API capability |
| Bug fixing | Resolved defect |
| Dependency updates | Verified upgrade |
| Refactoring | Agreed architectural outcome |
| Test development | Covered behavioral scenario |

Within a class, pay attention to complexity, risk, acceptance criteria and repository familiarity. Compare an AI-assisted workflow against a reasonable baseline under comparable conditions.

This is not an individual performance KPI. It is a team-level diagnostic for improving a delivery system. Otherwise people may optimize the metric by splitting changes artificially, avoiding difficult work, relaxing acceptance criteria or failing to record unsuccessful attempts.

The [SPACE framework](https://www.microsoft.com/en-us/research/publication/the-space-of-developer-productivity-theres-more-to-it-than-you-think/) (Forsgren et al., 2021) likewise argues that developer productivity cannot be captured by a single activity measure. Satisfaction, performance, activity, communication and collaboration, and efficiency and flow provide complementary perspectives.

## Apply the model to AI code review

Consider a GitHub pipeline in which Claude reviews a PR, produces a risk score and informs a merge decision.

The number of reviewed PRs, generated comments and automatically approved changes tells us something about activity, but not whether review creates economic value.

Here is an illustrative comparison of the review portion of the workflow, using a $60/hour labor rate.

| Review activity | Human review | AI-assisted human review |
|---|---:|---:|
| Human review effort | 40 min | 15 min |
| Correction effort | 20 min | 10 min |
| AI cost | $0 | $3 |
| **Total review and correction cost** | **$60** | **$28** |

The combined workflow saves $32 if it delivers a comparable quality of review and all relevant review costs are included. This is not a measurement of a particular employer's pipeline or the total implementation cost.

Evaluate the real workflow using:

- Human time spent reviewing and resolving comments.
- Useful, evidence-supported findings.
- False positives and the effort required to dismiss them.
- Material defects missed during review and found later.
- Repeated review and correction cycles.
- Post-merge rework and production regressions.

A low risk score is an assessment, not proof of correctness. A review system that produces numerous plausible but irrelevant warnings can increase cost. One that misses serious defects can make acceptance artificially cheap while increasing downstream risk.

Use the risk score to route work to the appropriate level of scrutiny, not as the only evidence for trusting AI-generated code. Deterministic tests and architectural checks, independent review where warranted, and human ownership of consequential decisions remain important.

## A lightweight way to collect evidence

The session did not develop a complete cost-ledger methodology. The following is an optional practical starting point, derived from the cost model.

For a small sample of comparable tasks, record a task identifier, class, workflow, rough human effort by stage, AI and infrastructure cost if available, outcome, and any subsequent material rework. Record work that fails or falls back to manual implementation.

Avoid tracking every minute if the overhead outweighs the value of the information. Rounded effort estimates and existing CI or billing records are useful for an initial diagnosis, provided their uncertainty is understood. Do not equate time between commits or PR timestamps with active human effort.

A simple instruction to Codex or Claude Code could be:

```text
Implement the agreed change within the stated scope.

Before editing, identify any missing acceptance criteria or
contract and authorization assumptions that need clarification.

Keep the diff focused. Verify the relevant behavioral and
integration requirements using the project's existing checks.

In your final report, identify the checks actually run, retries
or abandoned approaches, remaining uncertainty, and any changes
requiring human review.
```

The report makes verification and rework more visible. It does not replace reliable usage records or human confirmation of effort, and the agent should not invent measurements it cannot observe.

A useful initial comparison might involve routine dependency upgrades or narrowly scoped UI changes, rather than a mixed backlog containing unrelated risk levels.

For trivial changes or occasional personal experimentation, a formal accounting system is unnecessary. Use simple judgment. More detailed measurement becomes worthwhile when choosing models, investing in reusable workflows, changing review policies, or expanding AI adoption across a team.

## What empirical studies tell us

The central economic principle is supported by evidence that AI's effects on coding activity and completed work can differ. The studies do not establish a universal total-cost coefficient.

### METR: experienced open-source developers

In July 2025, Becker et al. published [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089).

The randomized study involved 16 experienced developers completing 246 real tasks in repositories they knew well. The tools primarily included Cursor and Claude 3.5/3.7 Sonnet.

Developers anticipated a 24% reduction in completion time and afterward estimated a 20% reduction. The measured result was instead a 19% increase in completion time.

Screen recording analysis showed a shift away from direct coding and information search toward prompting, waiting and reviewing AI outputs. The paper treats its analysis of individual slowdown mechanisms cautiously.

This illustrates why perceived speed and measured completion effort can differ. It does not establish that current coding agents slow developers down in general.

METR's [February 24, 2026 update](https://metr.org/blog/2026-02-24-uplift-update/) reported indications that newer tools improved productivity, but warned that participant selection and difficulty measuring concurrent agent workflows made the new estimate unreliable. The earlier result is historical evidence about a particular setting, not a current performance forecast.

### Microsoft, Accenture and another Fortune 100 company

Cui et al.'s [The Effects of Generative AI on High-Skilled Work](https://doi.org/10.1287/mnsc.2025.00535), published online February 27, 2026 in Management Science, combines three randomized field experiments involving 4,867 developers.

The pooled estimate was a 26.08% increase in completed tasks among developers using the AI coding assistant, with a standard error of 10.3 percentage points. Less experienced developers showed higher adoption and greater gains.

This is not necessarily inconsistent with METR. The populations, work settings, tools and definitions of productivity differ. These experiments concerned coding assistance and completed tasks, not a complete monetary accounting of lifecycle costs.

### DORA: organizational performance

The [2025 State of AI-assisted Software Development report](https://dora.dev/research/2025/dora-report/) emphasizes that AI amplifies existing organizational strengths and weaknesses. Its practical implication is that investment in the delivery system matters, not just access to a stronger tool.

This supports investigating whether a team's actual bottleneck is implementation, review, requirements, coordination or integration. It does not prove that a particular agent workflow will reduce costs in every organization.

## Engineering decisions and trade-offs

The objective is to reduce the cost of obtaining trustworthy results, not to minimize every individual input.

Sometimes spending more on specifications, context engineering, architecture tests, a stronger model or independent review reduces total cost because expensive rework becomes less frequent.

Sometimes those investments are excessive. A simple, easily reversible change may need only a short instruction and routine CI. Adding a separate planning agent, extensive specifications and multiple competing implementations may make the result more expensive without improving quality.

Use the accounting model to ask:

- Which stages consume the most scarce human capacity?
- Does the workflow actually reduce effort, or just shift it to reviewers?
- Are unsuccessful attempts and shared setup costs visible?
- Is accepted quality comparable?
- Do cheaper accepted changes generate more downstream work?
- Is the cost of measuring the process justified by the decisions it enables?

Cost per accepted change is not the same as return on investment. ROI also depends on the value of the outcome, the ability to use released capacity, and whether savings translate into cash, improved delivery or avoided risk.

## Takeaway

The meaningful economic unit in AI-assisted software engineering is an accepted change of comparable value and quality, not a token, agent run, line of code or PR.

A model that writes code faster can be more expensive overall. A more expensive model can be cheaper overall. An additional verification step can reduce total costs. The correct decision depends on the complete workflow and its evidence, including unsuccessful attempts and downstream quality.

## Sources / Further reading

Sources inspected during the learning session on December 11, 2026:

- Becker et al., [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089), July 2025. See also the [full study PDF](https://metr.org/Early_2025_AI_Experienced_OS_Devs_Study-paper.pdf).
- METR, [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/), February 24, 2026.
- Cui et al., [The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers](https://doi.org/10.1287/mnsc.2025.00535), Management Science, published online February 27, 2026.
- DORA, [State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/), 2025.
- DORA, [Software Delivery Performance Metrics](https://dora.dev/guides/dora-metrics/), current guide at verification date.
- Forsgren et al., [The SPACE of Developer Productivity: There's More to It Than You Think](https://www.microsoft.com/en-us/research/publication/the-space-of-developer-productivity-theres-more-to-it-than-you-think/), ACM Queue, 2021.
