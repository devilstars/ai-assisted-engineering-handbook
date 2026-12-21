---
title: "Organizational adoption — Economics of completed work: cost, capacity and cash"
tags:
  - ai-engineering
  - organizational-adoption
  - engineering-economics
  - productivity
  - finops
last_verified: 2026-12-11
---

# Economics of completed work: cost, capacity and cash

[Learning roadmap](../../ROADMAP.md)

Economics of completed work evaluates AI-assisted software engineering by the resources required to produce a finished, verified outcome, rather than by the speed or price of generating code. It matters because an agent can write code four times faster while barely improving delivery, increasing review costs, or leaving the company's payroll unchanged.

Three questions must be answered separately:

- **Cost:** Has a comparable completed unit of work become cheaper?
- **Capacity:** Can the existing team deliver more useful work with its available resources?
- **Cash:** Has actual expenditure decreased, or has credible future expenditure been avoided?

A successful adoption can improve the first two while increasing monthly spending. Conversely, cheap AI usage can be economically unsuccessful if it creates substantial human rework.

## Measure completed work, not generated code

Consider a feature crossing a Symfony API, OpenAPI specification, SDK and Nuxt frontend, with automated tests and review. The following example is illustrative, not an experiment or a claim about a particular repository.

| Human effort | Without AI | With AI |
|---|---:|---:|
| Requirements and analysis | 2 h | 2 h |
| Implementation | 8 h | 2 h |
| Verification and review | 2 h | 4 h |
| Corrections | 1 h | 2 h |
| **Total** | **13 h** | **10 h** |

Implementation effort falls by 75%, but total effort falls by only about 23%. Some work moved from implementation to verification. These are labor hours, not necessarily elapsed lead time: several people may work concurrently or wait for a review, and an agent may run without occupying the developer continuously.

Distinguish four levels of outcome:

1. **Code generated:** the agent produces changes.
2. **Code accepted:** someone accepts those changes.
3. **Work completed:** the intended outcome meets its acceptance and quality criteria.
4. **Value delivered:** the result is available and creates the intended benefit.

Define completion according to the task. For a shared component, it might mean a tested, published component with Storybook coverage and verified integration. For a security fix, it might require confirming that the vulnerability is removed and deploying the patch. A merged PR is not automatically a completed feature, and a completed feature is not automatically valuable.

Keep the completion definition and quality standard stable when comparing approaches. Otherwise, faster delivery may simply reflect less testing, less functionality or deferred maintenance.

## Cost: the economics of one completed unit

Unit economics connects spending to the output or outcome that spending supports. The [FinOps Foundation's Unit Economics capability](https://www.finops.org/framework/capabilities/unit-economics/) provides a useful foundation: establish meaningful units, agree on included costs, and use the resulting metrics to make decisions. Applying this to engineering work is an adaptation, not a standardized AI-specific formula.

A basic measure is:

**Unit cost = total attributable cost / number of comparable completed units**

Using the preceding example, assume human labor costs €60 per hour and AI consumption costs €15 per successful outcome.

| Cost | Without AI | With AI |
|---|---:|---:|
| Analysis | €120 | €120 |
| Implementation | €480 | €120 |
| Verification | €120 | €240 |
| Corrections | €60 | €120 |
| AI | €0 | €15 |
| **Total** | **€780** | **€615** |

The calculated economic cost falls by €165, or 21.2%. This is not a €165 cash saving if the developer remains on the same payroll. It is an estimate of the resources consumed to produce a comparable outcome.

### What belongs in the cost

Include costs relevant to the decision:

- Human analysis, implementation, review, communication and corrections.
- AI subscriptions, API consumption, cloud agent execution and retries.
- Additional CI, test environments and infrastructure.
- Adoption overhead: instructions, skills, documentation, training and maintenance of the agent workflow.
- Downstream defects, incident response, and relevant maintenance or verification debt.

Allocate shared costs consistently and avoid counting the same review or incident twice. For example, corrections already included in recorded human hours should not be added again as a separate labor charge.

Failed attempts belong in the economics too. If an agent fails five times before succeeding, its successful sixth run is not the whole cost. Include abandoned work and failed runs in the numerator even when they produce no completed unit in the denominator. Be explicit about the observation window and costs not yet measurable; future risk is an estimate, not an observed expense.

### Fully loaded versus marginal cost

**Fully loaded cost** includes compensation, employer contributions, equipment, licenses and an appropriate allocation of overhead. It is useful for understanding the resources consumed and comparing approaches over time.

**Marginal cost** is the additional cost of completing another unit under current conditions. A salaried engineer and an already-paid subscription may create little incremental cash expenditure for another task, while still consuming scarce engineering time. Variable model usage and CI costs may increase.

**Opportunity cost** is the value of the best alternative use of those scarce resources. It is not necessarily equal to an hourly salary rate.

Choose the cost boundary to fit the question. A marginal spending decision is not the same as a long-term staffing or staffing-capacity decision.

## Capacity: what the team can actually deliver

Capacity is the sustainable ability to perform work under resource and quality constraints. Throughput is the amount actually completed in a period. They are related but not identical: a team may have unused capacity, insufficient ready work, or an external dependency preventing delivery.

Suppose a five-developer team costs €30,000 a month. After adopting AI it spends another €500 per month, and completed comparable work rises from 40 to 52 tasks.

| Metric | Before AI | After AI |
|---|---:|---:|
| Developers | 5 | 5 |
| Monthly expenditure | €30,000 | €30,500 |
| Completed tasks | 40 | 52 |
| Average cost per task | €750 | €586.54 |

Throughput increases 30%, unit cost decreases 21.8%, and total spending increases 1.7%. All three are true simultaneously, assuming equivalent task mix, quality and cost boundaries.

A useful practical distinction:

- **Potential capacity:** the resources we expect to free up.
- **Released capacity:** the resources we have evidence were actually freed up.
- **Utilized capacity:** the portion directed towards useful work.

For example, 100 freed engineering hours could support new features, test coverage, security fixes, technical debt reduction or documentation. They might also reduce unsustainable workloads or allow the team to absorb unexpected incidents. Not all benefits need to increase ticket counts. The important question is whether the freed resources have a valuable use.

Under ideal conditions, reducing labor per unit from 13 to 10 hours means that the same labor budget could support 30% more units, not merely 23% more. This assumes labor is the limiting resource, the tasks are comparable, and ready work is available; actual throughput need not follow this arithmetic.

## Cash: actual savings versus avoided spending

The UK government's [Government Efficiency Framework](https://www.gov.uk/government/publications/the-government-efficiency-framework/the-government-efficiency-framework--2) distinguishes efficiencies that directly reduce spending from benefits that do not release money from the budget. It also emphasizes net costs, sustained results, quality and avoiding double counting. Although written for public-sector financial reporting, this distinction is useful in private engineering organizations.

Consider three independent scenarios:

| Scenario | Relevant comparison | Result |
|---|---|---|
| Capacity gain | €30,000 before vs €30,500 after | €500 more monthly spending, 12 additional completed tasks |
| Cost avoidance | €36,000 credible future spending with an additional hire vs €30,500 with AI | €5,500 per month in avoided spending |
| Cash savings | €34,000 actual prior spending with a contractor vs €30,500 after replacing that capacity | €3,500 per month lower expenditure |

In the last two scenarios, assume the target outcomes and quality are maintained. The hiring scenario requires a credible counterfactual: a hire that really would have been needed, not an imaginary budget increase. It is not a reduction from the original €30,000 monthly payroll.

The contractor scenario requires expenditure to actually cease, net of any transition costs. Neither scenario implies that reducing headcount is the objective of AI adoption.

### The misleading saved-hours calculation

Suppose a manager claims that ten developers each save two hours a day, over twenty working days, with an hourly cost of €50:

2 × 10 × 20 × €50 = €20,000 per month.

This calculation monetizes 400 potential labor hours. It does not show €20,000 of actual cash savings. Salaries are still paid.

A defensible statement would distinguish whether the 400 hours are estimated or measured, deduct additional effort for verification and rework, and explain what the team can now accomplish. Account for AI and infrastructure spending separately.

Avoid adding the full monetary value of the released capacity to the financial value of the extra work produced with those same hours. Those are often two descriptions of the same benefit.

## Model choice: optimize the outcome, not the token bill

An expensive reasoning model can be cheaper overall if it reduces human verification and corrections. A cheaper model can be the right choice for mechanical work where extra capability adds little.

For identical accepted outcomes, assume the following:

| Metric | Cheaper model | More capable model |
|---|---:|---:|
| AI cost | €2 | €15 |
| Human time | 90 minutes | 25 minutes |
| Human labor at €60/h | €90 | €25 |
| **Total cost** | **€92** | **€40** |

The second model costs 7.5 times as much in direct AI usage but reduces the total cost by 56.5%.

Break-even logic: the additional €13 of AI cost is justified on this labor-cost model if it saves more than 13 minutes of human effort at €60/h. This is not automatically a cash saving and assumes equivalent quality.

When using Codex or Claude Code, compare model and reasoning choices by task class. A low-cost option may work for a routine schema update, while a more capable model may make sense for investigating cross-module regressions. Include retries, failed attempts, and the human effort required to reach a trustworthy result. Do not treat the example prices as current vendor pricing; they are invented inputs for exploring the trade-off.

## Bottlenecks: local speed does not guarantee delivery speed

Suppose the stages in a delivery pipeline can sustainably process the following comparable tasks per week:

| Stage | Capacity |
|---|---:|
| Analysis and specification | 12 |
| AI-assisted implementation | 30 |
| Code review | 8 |
| QA and release | 15 |

In this simplified serial pipeline, review is the bottleneck, so sustainable throughput cannot exceed eight tasks per week. Generating 100 implementations instead of 30 only increases the queue if tasks must pass through the same review process.

This is why adding parallel agents may increase work in progress, review pressure, lead time and verification debt without increasing delivered value. In a real team, capacities vary, tasks differ and stages can overlap; eight is a simplified upper bound rather than a prediction.

A better intervention may be improved tests, clearer specifications, smaller PRs, better reviewer tooling or reduced dependence on one architectural reviewer. Improving verification at the constraint may produce more benefit than buying additional agent execution capacity. Preserve review quality rather than removing the gate merely to increase the measured throughput.

Related topics: model choice and reasoning effort; scaling to agent teams; verification debt; metrics and identifying bottlenecks.

## What empirical research tells us

External research helps establish plausible effects and measurement pitfalls. It does not establish a reliable universal productivity multiplier or financial forecast for your team.

### Cui et al.: field experiments with coding assistants

[The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf#page=1), February 2025 draft; also [published in Management Science, 2026](https://doi.org/10.1287/mnsc.2025.00535).

The study combined three randomized field experiments involving 4,867 developers at Microsoft, Accenture and another Fortune 100 company. The preferred pooled estimate for tool usage was a 26.08% increase in completed tasks, with a standard error of 10.3 percentage points. Less experienced developers showed larger estimated gains overall.

This is evidence that coding assistants can improve measured engineering output in some business settings. It is not a finding that modern autonomous agents universally save 26% of developer time, nor that firms cut salary expenditure by 26%. The outcome measures and experimental adoption environments matter, and individual subgroup estimates have uncertainty.

### METR: experienced developers in mature repositories

[Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089), July 2025.

Sixteen experienced open-source developers performed 246 tasks in mature projects with which they were familiar. Randomly allowing the available early-2025 AI tools increased measured implementation time by 19%. Participants nevertheless estimated afterward that AI made them around 20% faster.

The discrepancy illustrates why self-reported time savings are insufficient. Screen-recording analysis also showed a shift away from active coding toward prompting, reviewing and waiting for AI.

Importantly, [METR's update of February 24, 2026](https://metr.org/blog/2026-02-24-uplift-update/) states that later tools probably provide greater speedups, but selection effects and the difficulty of measuring parallel agent usage make their newer experiment unreliable for quantifying the effect. Do not apply the 2025 slowdown as a universal estimate for today's tools.

### DORA: organizational conditions shape results

The [2025 State of AI-assisted Software Development report](https://dora.dev/research/2025/dora-report/) emphasizes that AI amplifies existing organizational strengths and weaknesses. This supports evaluating the delivery system rather than just individual coding speed. It is not a universal randomized causal estimate of financial return.

Together these sources suggest that tool generation, developer experience, task characteristics, verification burden and organizational processes all matter. Their results are not directly contradictory because they measure different contexts and outcomes.

## Applying the economics to a real engineering team

Start with a bounded evaluation of comparable task classes rather than asking how much AI accelerates all software development.

| Task class | Meaningful unit and evidence |
|---|---|
| CRUD endpoints | Verified endpoint meeting its API contract and tests |
| Shared UI components | Tested, documented component integrated as intended |
| Bug fixes | Diagnosed and corrected defect with confirmation |
| Automated tests | Useful coverage and regression detection, not test count |
| Architectural changes | Verified architectural outcome and human review effort |
| Security fixes | Confirmed mitigation with appropriate deployment |
| Documentation | Correct, useful documentation and checking effort |

A practical evaluation can compare a recent baseline with a bounded AI-assisted period, preferably using matched tasks or controlled comparisons where feasible. Record the tool generation, complexity, acceptance criteria, quality indicators, human effort, AI spend and downstream corrections. Differences in task mix and developer experience can otherwise dominate the apparent effect.

For heterogeneous features, raw ticket counts and story points are weak substitutes for comparable outcomes. Do not reward splitting one feature into many small tickets or generating more PRs. Use task classes, representative examples and contextual explanation instead of manufacturing precision.

### Using a coding agent to analyze completed PRs

For a GitHub pipeline with automated Claude review and risk scoring, there is useful evidence in review delays, iteration counts, CI outcomes, risk scores, reverts, reopened work and subsequent fixes. These are indicators, not automatic measures of labor or quality. A high risk score is not itself a realized defect.

Git timestamps reveal elapsed intervals, not how long someone actively worked. GitHub does not provide complete payroll, AI spending or business-value data by itself.

An example instruction for Codex or Claude Code:

```text
Analyze completed engineering tasks by task class to evaluate
the economic impact of AI-assisted development.

Focus on completed and verified outcomes, not generated code,
commit counts, or lines of code.

For each task class, examine available evidence of:
- Human implementation and review effort.
- AI usage and infrastructure costs.
- Failed attempts, rework, and reopened tasks.
- Delivery lead time and quality outcomes.
- Downstream defects attributable to the changes.

Distinguish observed measurements from estimates and assumptions.
Separate unit cost improvements, released engineering capacity,
avoided future spending, and actual cash savings.

Do not infer labor savings from pull request timestamps alone.
Identify missing evidence needed for reliable conclusions.

Recommend where AI adoption should be expanded, restricted,
or further evaluated.
```

The agent can collect evidence, classify work, calculate metrics, identify patterns and propose hypotheses. Humans must validate the classifications, decide acceptable quality and risk, establish business value and confirm financial effects with the relevant budget owner.

For small, low-risk experiments, a simple spreadsheet or a short sampling exercise is often enough. Do not build an elaborate tracking system or impose individual quotas before knowing which decisions the metrics will support. Avoid using noisy productivity proxies to evaluate individual engineers.

## Adoption decisions and the connection to ROI

Return on investment (ROI) asks whether benefits justify the costs of adopting a technology. A full ROI evaluation would include adoption and operating costs, realized benefits, opportunity costs, uncertainty, time horizon and a credible no-adoption counterfactual. This was identified as a natural extension of the session, not a fully developed financial model.

For example:

| Metric | Option A | Option B |
|---|---:|---:|
| Monthly AI spend | €100 | €1,000 |
| Released labor | 20 h | 100 h |
| Extra completed tasks | 2 | 10 |
| Quality | Equivalent | Equivalent |

A costs less per released hour (€5 vs €10) and less in direct AI spend per extra task (€50 vs €100). B delivers more work. Neither is automatically the better investment. The additional eight tasks must create enough value to justify the incremental €900, and the team must have the capacity elsewhere in the pipeline to deliver them.

When the backlog has critical client work or an expensive delay, the bigger investment may be rational. If there is no valuable ready work or review is already overloaded, the smaller investment may be preferable. Reduced stress or improved resilience may also justify investment even without immediate revenue.

Expand AI by task class when evidence supports acceptable quality and lower unit cost, useful capacity gains, or other credible benefits. Restrict its use when verification costs, downstream failures or governance risks overwhelm the benefits. In uncertain cases, conduct a bounded evaluation rather than mandating AI everywhere.

## Common mistakes

- Treating generated code, tokens, commits or merged PRs as delivered value.
- Multiplying self-reported saved hours by hourly compensation and calling the result cash savings.
- Comparing models without counting human effort or failed attempts.
- Ignoring task mix, quality, security, and downstream maintenance.
- Reporting avoided hiring as actual reduced payroll without a credible hiring plan.
- Double counting released capacity and the value created with that same capacity.
- Scaling implementation without testing whether review or release is the bottleneck.
- Using a published average productivity effect as a guaranteed internal ROI.
- Building a cost measurement system more expensive than the decision it supports.

The essential question is not whether AI is cheaper than an engineer or whether agents generate code quickly. It is whether the organization can achieve trustworthy, valuable outcomes with fewer resources or more useful results, and how much of that improvement translates into actual financial benefits.

## Sources / further reading

Sources inspected during the learning session on 2026-12-11:

- FinOps Foundation, [Unit Economics](https://www.finops.org/framework/capabilities/unit-economics/) — cost boundaries, meaningful units and decision-making.
- HM Treasury, [Government Efficiency Framework](https://www.gov.uk/government/publications/the-government-efficiency-framework/the-government-efficiency-framework--2) and [Summary and key definitions](https://www.gov.uk/government/publications/the-government-efficiency-framework/government-efficiency-framework-gef-summary-key-definitions-and-criteria-guide), summary updated November 24, 2025 — cash-releasing and non-cash-releasing efficiencies.
- Cui et al., [The Effects of Generative AI on High-Skilled Work](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf#page=1), February 2025 draft; [journal publication](https://doi.org/10.1287/mnsc.2025.00535), 2026.
- Becker et al., METR, [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089), July 2025.
- METR, [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/), February 24, 2026.
- DORA, [State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/), 2025.
