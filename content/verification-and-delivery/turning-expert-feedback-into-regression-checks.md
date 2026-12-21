---
title: "Organizational adoption — Turning expert feedback into regression checks"
tags:
  - ai-engineering
  - organizational-adoption
  - regression-testing
  - agent-evaluation
  - code-review
  - feedback-loops
last_verified: 2026-12-16
---

# Turning expert feedback into regression checks

[Learning roadmap](../../ROADMAP.md)

Turning expert feedback into regression checks means converting a significant expert observation into a repeatable verification mechanism that can detect the same failure, or a wider class of related failures, in future work.

The reason this matters in AI-assisted engineering is that correcting an agent once does not guarantee that another agent, session, model, or configuration will avoid the same mistake. A team can repeatedly pay for knowledge it has already acquired. A regression check makes that knowledge usable without requiring the expert to rediscover the problem each time.

This is not a new testing principle invented for AI. It extends established regression testing and feedback loops to the work of coding agents, review agents, and the configurations and workflows that govern them.

## 1. From fixing a defect to retaining engineering knowledge

Imagine an agent implementing a Symfony endpoint for retrieving a library item. The user must be authenticated, but the agent fails to check whether the requested resource is accessible to that user.

The problematic fragment might look like this:

```php
$item = $repository->find($id);

return $this->json($item);
```

An experienced reviewer notices:

> Authentication is not enough. A user must not be able to access resources belonging to another tenant simply by knowing their ID.

The agent fixes the authorization issue, the PR is approved, and the change is merged. Two weeks later, another agent implements a similar endpoint in a different module and makes the same mistake.

The initial review was valuable, but its value was largely consumed by that one PR. The organization did not capture the expert's knowledge in a form that could reliably influence or verify subsequent work.

Compare these two feedback loops:

```text
Conventional feedback loop

Implement -> Expert review -> Fix defect -> Merge
                                   |
                         Knowledge stays with reviewer
                         or in the historical PR comment
```

```text
Feedback loop with organizational learning

Implement -> Expert review -> Fix defect -> Merge
                    |
                    +-> Identify reusable requirement
                        -> Create and validate check
                        -> Run against future relevant changes
```

In the second loop, the review produces two outputs: a corrected implementation and a reusable mechanism for detecting a known problem.

The scope of the second output depends on the check. A test for one endpoint protects that endpoint, not automatically every endpoint in the system. Wider protection requires wider coverage or a more general enforcement mechanism.

## 2. Three different objects of regression testing

AI-assisted engineering introduces additional objects of verification alongside the application itself. It is important not to confuse them.

| Object | Question being answered | Example |
|---|---|---|
| Application regression | Does the application still behave correctly? | Can a user retrieve another tenant's resource? |
| Coding agent behavior | Can this agent configuration reliably complete this kind of task? | When implementing a new endpoint, does the agent enforce resource authorization? |
| Review agent behavior | Can the reviewer identify relevant defects without producing too many false positives? | Does the AI reviewer detect a missing authorization check? |

### Application regression

For the specific Symfony endpoint, the natural starting point is an integration or API test.

```php
public function testCannotAccessAnotherTenantsResource(): void
{
    // Authenticate as a user from tenant A.
    // Create a resource belonging to tenant B.
    // Request the resource through the API.

    self::assertResponseStatusCodeSame(403);
}
```

This is a schematic PHPUnit/Symfony test, not a complete executable example. The fixtures and request must be implemented in the real project's test infrastructure. The status code is also contractual: another project might intentionally return 404 rather than 403.

The important point is that the test protects application behavior regardless of who writes the code.

However, passing the existing application tests does not establish that an agent knows how to implement authorization correctly in a different endpoint.

### Coding agent regression

To evaluate the agent, start from a fixed repository state in which a new endpoint does not exist. Ask the agent to complete the task:

> Implement an endpoint for retrieving a library item. Follow the existing authorization conventions and API contracts.

Run the agent and assess its resulting changes against independently defined criteria:

- An authorized user can access the resource.
- A user without the required access cannot retrieve it.
- Legitimate exceptions follow the existing contract.
- Existing endpoints and their tests continue to work.

The agent may solve the problem in several valid ways. The grader should check the required outcome rather than require an exact copy of a reference patch.

This kind of case can be reused after changes to the model, reasoning effort, repository instructions such as AGENTS.md or CLAUDE.md, skills, available tools, or the execution workflow. It belongs in a representative regression suite for the agent configuration.

In [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (January 2026), Anthropic describes evaluations of agents in terms of tasks, repeated trials, grading logic, traces, and final outcomes. Coding tasks are especially amenable to outcome-based grading through ordinary software tests. The object of evaluation includes both the model and the harness that enables it to work.

### Review agent regression

A review agent needs a different input and a different expected outcome.

Provide a fixed PR fixture containing the missing authorization check. The implementation is already written; the review agent is asked to assess it, not fix it.

The expected result is a finding that:

- Identifies the missing resource-level authorization.
- Describes the actual consequence.
- Points to the relevant change.
- Applies the team's agreed severity and merge policy.

Also provide a comparable correct PR. A reviewer that flags every endpoint as unsafe might detect many actual defects but introduce unacceptable review noise.

Application tests, coding-agent evals, and reviewer evals can complement one another. They are not interchangeable, and creating all three for every defect is rarely necessary.

## 3. Instructions are not checks

A common response to an agent mistake is to add documentation to AGENTS.md or CLAUDE.md:

```markdown
All access to tenant-scoped resources must enforce tenant isolation.

Authentication alone is not sufficient.
```

This is useful when it reflects an actual project requirement. It does not, however, demonstrate that the agent followed it.

| Instruction | Regression check |
|---|---|
| Describes what should happen | Assesses what actually happened |
| Guides subsequent agent behavior | Evaluates the result of that behavior |
| May be misunderstood or ignored | Detects violations within its coverage |
| Usually inexpensive to introduce | Has implementation and maintenance costs |
| Preventive control | Detective control |

A rule can help prevent a defect; a check can detect it when prevention fails. Neither guarantees correctness outside its own scope.

The best solution may combine a clear rule with an executable test. In some cases, a stronger architectural design can prevent invalid operations entirely. For example, an authorization-aware access boundary may reduce the number of places that need individual access checks.

Avoid making the agent's own statement that it complied with a rule the sole evidence of compliance.

## 4. How to turn expert feedback into a check

The following workflow is a practical synthesis of established software testing, error analysis, and agent evaluation practices.

### Capture the original finding

Keep enough context to understand what happened: the affected change, expected behavior, observed failure, and why the failure mattered. A PR comment, issue, incident, or evaluation trace can serve as the source.

For the Symfony example:

> The endpoint requires authentication but does not check whether the current user can access the requested resource.

Preserving a source reference makes it possible to review the resulting check later, especially if the underlying contract changes.

### Extract the underlying requirement

Ask what knowledge allowed the expert to recognize the problem.

The original feedback concerns a particular controller, but the underlying rule is broader:

> Access to tenant-scoped resources requires the permissions and tenant boundaries specified by the authorization contract.

This is an invariant: a property that must remain true within the scope defined by the project.

Other useful examples:

| Specific observation | Potential reusable requirement |
|---|---|
| A controller omits a Voter call | Resource access must enforce the agreed authorization policy |
| A Nuxt component omits loading feedback | Relevant asynchronous states must be represented correctly |
| An SDK change breaks an existing consumer | Public API changes must comply with the agreed compatibility policy |
| A retried worker creates duplicate records | Repeated processing must be safe where idempotency is required |

The generalization must remain justified. Not every operation in a system needs idempotency, every UI element a loading indicator, or every authorization decision a Symfony Voter. The invariant is the required property, not necessarily the implementation used in the original fix.

### Define observable acceptance criteria

Translate the rule into outcomes that can be inspected.

For resource authorization:

- An appropriately authorized user receives the expected resource.
- A user without access is denied.
- An unauthenticated request is rejected according to the API contract.
- Legitimate cross-tenant access, if permitted for a particular role, works according to the contract.

Include both failing and valid cases. A test that rejects everything is not a useful demonstration of authorization correctness.

If the criterion is ambiguous, ask the relevant expert or contract owner for clarification before turning it into an enforceable rule.

### Select the narrowest reliable verification mechanism

Use the simplest suitable mechanism rather than treating every failure as a reason to build a new AI evaluator.

| Property being checked | Suitable starting point |
|---|---|
| Business logic | Unit or integration test |
| API behavior and compatibility | API or contract test |
| Dependency or architecture boundary | Architecture test or dependency analysis |
| Types and mechanically detectable code properties | Static analysis |
| Nuxt or shared component behavior | Component or end-to-end test |
| AI review findings | Reviewer eval with defect and clean fixtures |
| Coding agent completion of a task | Agent eval with deterministic outcome checks |
| Adherence to a required workflow | Observable artifacts, tool actions, or resulting state |
| Context-dependent architectural reasoning | Expert review or a calibrated evaluation rubric |

A deterministic check is generally preferable when it can reliably measure the property. Its result is easier to reproduce and investigate. A model-based grader is useful when acceptable outputs vary substantially or when the evaluation requires semantic interpretation.

Anthropic's [agent eval guidance](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) discusses code-based, model-based, and human graders with different cost, flexibility, and reliability characteristics. Model-based graders need calibration against expert judgment; they should not automatically become the authority on what constitutes acceptable engineering work.

### Validate the check itself

A newly generated test is not trustworthy merely because it passes.

For an ordinary regression test, demonstrate the intended red-green behavior:

1. Run it against the original defect and verify that it fails for the expected reason.
2. Run it against the corrected implementation and verify that it passes.
3. Where reasonable, test alternative valid implementations and nearby invalid cases.

For an agent eval, confirm that the grader succeeds on known-good results and rejects known-bad ones. If the outputs are variable, evaluate more than one trial and inspect surprising outcomes.

A check that demands the original fix's exact implementation may falsely reject valid alternatives. A check that only looks for a particular string in a generated review may be easy to satisfy without correctly identifying the problem. A check that exercises too little behavior may accept incomplete fixes.

### Integrate and maintain the check

Choose when the check runs according to its purpose and cost:

- Every relevant application PR for fast deterministic checks.
- Changes to a specific package or application in a monorepo for scoped checks.
- Agent configuration changes, model upgrades, or scheduled evaluation runs for more expensive agent-level cases.

Keep its expected behavior connected to the current source of truth. If the API contract or security policy changes, the check may need an intentional revision. A stale check can preserve an obsolete requirement just as effectively as a current one preserves a valid requirement.

## 5. Applying this to an AI code review pipeline

Consider an AI reviewer that analyzes GitHub PRs, calculates a risk score, and recommends whether merging is acceptable.

Suppose a human reviewer discovers a significant defect that the AI reviewer missed. Fixing the PR resolves the immediate problem; updating the reviewer prompt may reduce future misses. A reviewer regression case makes future improvement measurable.

A compact, illustrative case definition might look like this:

```yaml
id: cross-tenant-resource-access
source: PR-123
failure_type: missed-authorization-defect

context:
  fixture: tenant-resource-controller

expected:
  finding: missing-resource-authorization
  required_merge_decision: block
```

This is a conceptual data format, not a configuration for a particular evaluation framework. The fixture and grading mechanism would need to exist for it to be executable. The merge decision is an example of a team-approved policy, not a universal severity rule.

The expected finding should describe a semantic result. It need not require the exact wording of the original expert comment. Include clean fixtures and permitted exceptions as well as examples of actual defects.

When comparing configurations, look at both detection and false positives.

| Illustrative evaluation | Config A | Config B |
|---|---:|---:|
| Confirmed defective PRs detected (out of 20) | 12 | 18 |
| Detection rate (recall) | 60% | 90% |
| Correct PRs falsely blocked (out of 20) | 1 | 5 |
| False block rate among correct PRs | 5% | 25% |

The numbers are hypothetical; no real pipeline was run in the learning session.

Configuration B has better detection but creates more unnecessary blocking. Neither number alone establishes the better reviewer. It depends on the severity of missed defects, the cost of investigating unnecessary findings, the allowed risk, the quality of the fixtures, and the evidence available about how representative they are.

Also distinguish whether the reviewer found a defect from whether it applied the appropriate merge decision. Finding and blocking are different behaviors. Measure the behavior that actually matters.

A small dataset is useful for discovering specific regressions, but it does not establish a precise production failure probability. Use representative examples and retain human oversight while interpreting results.

## 6. Capability evals versus regression evals

A capability eval measures whether an agent can perform a particular class of work. A regression eval measures whether a previously achieved capability has been retained.

Suppose a reviewer initially detects only 30% of the authorization defects in a curated dataset. The team changes its instructions, context, or workflow and reaches a measured 95%. Once the performance is sufficiently reliable for the intended use, the selected cases can become a regression suite for later changes.

These percentages are illustrative, not empirical findings or recommended thresholds. For critical security behavior, even a 95% result may be insufficient.

The same case may therefore have different roles over time:

- During improvement, it reveals a capability gap.
- After acceptable performance has been established, it protects against loss of that performance.

This distinction is described in [Anthropic's engineering report](https://www.anthropic.com/research/demystifying-evals-for-ai-agents). Regression suites are intended to detect backsliding while capability evaluations can target unsolved problems.

Unlike a deterministic application test, an agent task may produce different results across repeated attempts under the same configuration. Record the setup and use multiple trials when deciding whether performance is reliable. A single success demonstrates one successful attempt, not a stable capability.

## 7. Generalizing without overfitting to the expert's comment

Not all feedback is an invariant.

| Type of feedback | Appropriate treatment |
|---|---|
| Mandatory business or security requirement | Encode in the contract and enforce through suitable checks |
| Agreed architectural convention | Consider instructions and architecture checks |
| Heuristic that is usually helpful | Treat as guidance with exceptions |
| Subjective implementation preference | Discuss or leave to review rather than automatically enforce |
| Decision specific to one situation | Preserve the decision context; do not make a global rule without justification |

For example, after an agent forgets cache invalidation when changing a Symfony entity, several responses may be appropriate:

- Test the affected write and subsequent read.
- Document the invalidation responsibility for future tasks.
- Add a general architecture or behavior check if the rule has a well-defined scope.
- Add an AI review case if the reviewer has demonstrably missed this kind of problem.
- Redesign the relevant write boundary so the required invalidation cannot easily be forgotten.

These are alternative or complementary engineering responses, not a mandatory checklist. The right choice depends on what failed and how broadly the underlying contract applies.

A useful distinction is between a known regression fixture and evidence of generalization. A fixed example is intentionally retained to catch recurrence. To find out whether the configuration improved at the entire task class, include related but different examples that were not used to tune it.

For recurring problems, collect a few varied real examples before defining a broad taxonomy. [Hamel Husain and Shreya Shankar's AI eval guidance](https://hamel.dev/blog/posts/evals-faq/index.html) describes error analysis as expert annotation of interaction traces followed by grouping related observations into categories and iterating. This helps derive evaluation criteria from the failures that actually occur rather than from generic quality metrics.

## 8. Incorrect evaluations create their own regressions

Poorly designed checks can reject valid engineering work or accept invalid work.

OpenAI's [Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/) (July 8, 2026) reported an audit of SWE-Bench Pro. It estimated that roughly 30% of tasks had serious evaluation problems. The reported causes included overly restrictive tests, requirements missing from prompts, inadequate test coverage, and prompts that conflicted with expected behavior. OpenAI consequently withdrew its earlier recommendation to adopt that benchmark.

The estimate is specific to the audited benchmark; it is not evidence that a comparable percentage of internal engineering checks will be wrong. The relevant lesson is that evaluation correctness must itself be verified, even in professionally built benchmarks.

In team-owned suites, investigate at least these common failure modes:

- **Over-specification:** the evaluator requires one implementation rather than the contract.
- **Under-specification:** the agent does not have a fair way to infer an expected behavior.
- **Insufficient coverage:** a partial or incorrect implementation passes.
- **Uncalibrated model grader:** the review scoring does not match expert judgment.
- **Stale expectations:** the product or architecture has legitimately changed.
- **Misleading aggregate score:** better performance in simple cases hides deterioration in critical cases.
- **Overfitting:** the agent has been tuned to the exact known fixtures, but fails on variants.

[OpenAI's evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) recommends task-specific criteria, representative examples, ongoing evaluation, and calibration of automated scoring against human feedback. These are engineering recommendations, not guarantees that an evaluation suite will correctly measure every relevant capability.

## 9. Delegating the transformation to an agent

An expert does not need to implement every check personally. Codex or Claude Code can help examine PR feedback, identify recurring patterns, propose verification mechanisms, write tests, and gather evidence.

A useful instruction is:

```text
Analyze the expert feedback from this pull request.

Do not just fix the reported issue. Determine whether the
feedback reveals a reusable engineering invariant or a
recurring failure mode.

For each significant finding:
- Identify the underlying requirement and its scope.
- Distinguish mandatory requirements from recommendations
  and personal preferences.
- Propose the simplest reliable regression check.
- Prefer deterministic tests or static checks where possible.
- Ensure the check detects the original failure without
  rejecting valid alternative implementations.
- Explain when the check should run.

Do not turn context-specific feedback into global project
rules without approval. Present the proposed checks
before implementing them.
```

The planning boundary in this example is useful when a check may introduce a new global policy. In a routine, clearly specified bug fix with an established testing convention, the agent can usually write the regression test directly.

The agent may perform much of the analysis and implementation. The expert or responsible team must still decide whether the extracted rule reflects the real contract, what exceptions are valid, how much risk to accept, and whether a check should block delivery.

For important cases, review the evidence that the check detects the defect. Do not rely solely on the implementing agent reporting that its new test is sufficient.

No proprietary code is needed to explore this practice. The examples here are illustrative; no real repositories, reviewer runs, or application tests were executed in the session.

## 10. Organizational learning and cost

The organizational value is not simply increasing the number of tests. It is reducing the need to rediscover already understood problems.

A team that only fixes individual issues remains dependent on experts repeatedly noticing the same kinds of errors. A team that captures meaningful feedback in maintainable tests, contracts, rules, and evaluation cases turns some of that expertise into organizational memory.

These artifacts can remain useful after a particular engineer leaves, a coding session ends, a new model is selected, or another team begins working with the same components. Their usefulness depends on continued ownership, relevant coverage, and the ability of others to understand and run them.

This connects directly to two companion topics: representative regression suites for agent configuration and practice transfer verified without the author. The former provides a place to accumulate and rerun relevant cases. The latter asks whether other people can successfully use a practice without relying on its original author. Here the corresponding question is whether a known requirement can be verified without requiring its original expert to manually inspect every result.

### When the investment makes sense

Prioritize feedback when:

- The failure occurs repeatedly across tasks.
- The consequences of recurrence are substantial.
- Discovery requires expensive expert review.
- Existing tests do not detect the problem.
- The issue may recur after model or configuration changes.
- The property is shared across multiple packages, applications, or teams.

Do not build an elaborate agent evaluation pipeline for every typo, one-off implementation mistake, or personal style preference. Human review, a clarified task specification, a simple regression test, or a structural design improvement may be enough.

Consider total cost: writing and maintaining the checker, repeated agent runs, investigating failures and false positives, and the expected value of detecting the defect earlier. Use the existing PHPUnit, Vitest, static analysis, architecture tests, and CI infrastructure wherever suitable. Add specialized AI evaluations only where they answer a question these simpler mechanisms cannot.

An optional way to start is to select a recent PR with a confirmed recurring defect, reproduce it, extract the underlying rule, and create the smallest appropriate check. Show that it rejects the defective case and accepts the corrected case before deciding where to run it regularly.

### Takeaway

Instructions preserve knowledge about how work should be done. Regression checks retain the ability to assess whether that knowledge has been applied. Expert oversight determines which requirements are correct and which risks are acceptable.

The purpose is not to eliminate experts. It is to let them spend less time rediscovering known, checkable problems and more time on new, ambiguous engineering decisions. The practical measure of success is better control of meaningful failures, not the number of evaluation cases created.

## Sources / Further reading

Sources below were inspected during the learning session on December 16, 2026.

- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), January 9, 2026. Agent evaluation structure, trial variability, grader selection, capability versus regression evals, and coding-agent evaluation.
- OpenAI, [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices), living documentation, verified December 16, 2026. Representative datasets, task-specific criteria, continuous evaluation, and human calibration.
- OpenAI, [Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations/), July 8, 2026. Coding benchmark audit and evidence of failures in evaluation design.
- Hamel Husain and Shreya Shankar, [AI Evals: Everything You Need to Know](https://hamel.dev/blog/posts/evals-faq/index.html), originally published in 2025 and updated in 2026; verified December 16, 2026. The error-analysis sections discuss expert annotation, grouping failures, and iterative refinement.

The central workflow and examples in this note are an engineering synthesis of those sources and the learning discussion.
