---
title: "Verification Debt"
tags:
  - ai-engineering
  - multi-agent-development
  - verification
  - software-quality
  - engineering-metrics
last_verified: 2026-12-07
---

# Verification Debt

[Learning roadmap](../../ROADMAP.md)

**Verification debt is the accumulated work needed to establish sufficient confidence that existing changes are correct, safe and consistent with requirements.** It matters because coding agents can produce implementations much faster than a team can establish whether those implementations are suitable for delivery.

Imagine four agents working on a monorepo: one implements a Symfony API, another a TypeScript SDK, another a Nuxt frontend, and another shared UI components. All four report completion and their local tests pass. But does the SDK match the actual API contract? Does the frontend handle authorization failures? Are existing component consumers unaffected? Does the integrated user journey work?

Implementation is complete, but verification is not. Even if there are no actual defects, the team lacks sufficient evidence to trust the result.

The objective is not to maximize code generation. It is to maximize verified, valuable software delivery.

## Verification debt versus technical debt

| | Technical debt | Verification debt |
|---|---|---|
| Core problem | Future costs of existing technical decisions | Insufficient grounds for trusting the result |
| Typical repayment | Refactoring, migration, redesign | Testing, review, validation and evidence collection |
| Main risk | Increasing maintenance and change costs | Unknown defects and false confidence |
| Must the implementation be defective? | No | No |

A Symfony controller might contain business logic that should eventually move into an application service. If its behavior has been adequately verified and the architectural compromise is understood, this is technical debt without necessarily creating verification debt.

Conversely, an API can have a clean controller, service, repository, DTOs and PHPUnit tests, yet nobody has established that users cannot retrieve another organization's records. This is verification debt even if the access control happens to be correct.

A complicated caching implementation that duplicates existing mechanisms and lacks cache invalidation checks can create both kinds of debt.

Verification debt is a useful engineering lens, not a standardized industry metric.

## Why scaling agents changes the bottleneck

Adding implementation capacity does not automatically add verification capacity. In traditional development these activities are often coupled through the developer and review process; autonomous agents can widen the gap significantly.

```mermaid
flowchart TD
    A[API agent] --> Q[Verification queue]
    B[SDK agent] --> Q
    C[Frontend agent] --> Q
    D[UI agent] --> Q
    Q --> V[Verification]
    V --> M[Verified delivery]
```

This is an application of the bottleneck mental model: once verification is the constraint, additional implementation agents can increase unfinished work without increasing useful delivery.

Consider an illustrative example where each agent produces two equally sized tasks daily and reviewers can verify four tasks per day.

| Implementing agents | Implemented/day | Verified/day | New backlog/day | Backlog after 5 days |
|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 0 | 0 |
| 2 | 4 | 4 | 0 | 0 |
| 3 | 6 | 4 | 2 | 10 |
| 4 | 8 | 4 | 4 | 20 |
| 6 | 12 | 4 | 8 | 40 |

Starting with an empty queue, daily backlog growth is the positive difference between implementation and verification capacity. More generally, the next backlog is the maximum of zero and the current backlog plus incoming work minus completed verification.

This is a simplified capacity model, not measured agent performance or a universal debt formula. Actual tasks differ in size and risk, verification discovers defects that require rework, and integration creates new verification obligations. Even equal average production and checking capacity may produce queues when work arrives unevenly.

A normal review queue is not necessarily problematic debt. The more serious condition is when required verification is postponed beyond the point at which people or agents start relying on the change, or when unverified work is treated as finished.

## How unverified assumptions propagate

Suppose an API agent misinterprets a unit conversion requirement. An SDK agent treats that API implementation as its source of truth, and a Nuxt agent builds a screen using the SDK.

The local implementations may be consistent with each other while all contradict the intended business behavior.

Correcting the original mistake now requires changes to the API, SDK, frontend, tests and integration checks. The cost rises when downstream work relies on an unverified assumption. This is the debt analogy: deferred verification can create additional future work, although there is no guaranteed numerical interest rate.

A better approach is to establish a shared contract before dependent implementation begins. For example, agree on the stored base unit, input/display units and conversion behavior; verify that contract with explicit examples; then let the agents implement against it. Mocks make parallel work possible but are not proof that the actual backend behaves like the mock.

This does not mean all tasks must be sequential. Independent work can continue while uncertain dependencies are isolated. The important decision is whether an unverified result is safe to use as a foundation.

## What counts as verified?

Passing tests is valuable evidence, but it is not equivalent to establishing that every important requirement has been met.

The following is a practical classification, not an official maturity model.

| Verification dimension | Question | Typical evidence |
|---|---|---|
| Mechanical correctness | Does the code compile and satisfy structural rules? | Lint, type checking, static analysis, build |
| Functional correctness | Does the implementation behave as expected? | Unit and functional tests |
| Requirements conformance | Did we implement the intended behavior? | Acceptance tests tied to the specification |
| Integration correctness | Does it work with the rest of the system? | Contract tests, integration tests, end-to-end scenarios |
| System invariants | Are essential guarantees preserved? | Negative security tests, data integrity checks, compatibility review |
| Operational readiness | Can it be deployed and operated safely? | Migration rehearsal, deployment checks, monitoring and recovery plan |

These dimensions are complementary rather than a mandatory sequence.

### Example: green tests that miss the main requirement

The specification says users may access only metrics belonging to their own organization. Requests for another organization's metrics must be denied.

Imagine the implementing agent writes this test (illustrative PHP using project-specific fixture helpers):

```php
public function testUserCanReadMetrics(): void
{
    $this->loginAs($this->user);

    $this->client->request('GET', '/api/metrics');

    self::assertResponseIsSuccessful();
}
```

The test confirms that an authenticated user can receive a successful response. It does not establish tenant isolation. A controller that accidentally returns every organization's data could still pass.

Stronger verification would include:

- Two organizations with distinct records.
- A request authenticated as a user belonging to only one organization.
- An assertion that the response contains only authorized records.
- A direct request for a foreign organization's record, with the rejection behavior specified by the API contract.

The crucial distinction is between testing an implementation and testing the intended invariant. When one agent writes both implementation and tests, its misunderstanding can appear in both. Test coverage percentages and successful builds cannot resolve that issue on their own.

## Define the verification contract before implementation

A typical implementation-first workflow asks an agent to implement a feature, write tests and mark the task done. Later, the reviewer discovers which checks were missing.

A verification-oriented workflow defines the acceptance criteria and how to establish them before implementation. The agent then implements the change, executes the relevant checks and reports evidence against the original requirements.

This is not necessarily TDD. Executable tests need not always precede implementation. The essential part is deciding what would count as sufficient evidence before the implementer can redefine success around the code it has written.

For example:

```markdown
## Acceptance criteria
- Users can retrieve metrics from their own organization.
- Access to another organization's metrics is denied.
- Existing clients remain compatible.

## Verification
- Positive and negative authorization tests.
- Response schema and existing client regression checks.
- Integrated API/SDK scenario.
```

A reusable instruction for Codex or Claude Code:

> Before implementing the change, identify the acceptance criteria and explain how each important requirement will be verified.
>
> After implementation:
> - Run the relevant automated checks.
> - Verify the acceptance criteria individually.
> - Check affected contracts and existing behavior.
> - Report concrete verification results.
> - Explicitly identify anything that remains unverified.
>
> Do not describe the task as fully verified if any required checks remain incomplete.

This can live in a task specification or, if applicable across the project, in shared agent instructions. It does not need a new framework or orchestration infrastructure.

A good completion report separates implementation status, observed evidence and residual uncertainty. A claim that something passed should identify the actual check and relevant revision or environment; an unrun or blocked check should not be reported as passing.

## Verification architecture and independent review

Not every check needs a human or a dedicated AI agent.

- **Implementer self-verification:** fast feedback, running relevant tests, fixing obvious mistakes. It is useful but may share the implementation's assumptions.
- **Deterministic automated checks:** repeatable checks for known properties. Prefer these where a requirement can be reliably encoded, while recognizing that tests can be incomplete or incorrect.
- **Independent reviewer or evaluator:** assesses the change against original requirements, examines missing negative cases and verifies integration when appropriate. Independence is stronger when the reviewer does not simply accept the implementer's conclusions.
- **Human engineering judgment:** decides whether the specification, evidence and residual risk are acceptable, especially for consequential changes.

Multiple agents agreeing is not equivalent to independent evidence. They may share the same model, ambiguous specification or faulty test oracle. A test oracle is the mechanism used to decide whether observed behavior is correct. A reviewer should compare behavior against the original contract and concrete observations rather than vote on the implementer's explanation.

Anthropic's [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps) (24 March 2026) demonstrates a planner, generator and evaluator arrangement. The generator and evaluator agree on a sprint contract, and the evaluator separately exercises UI, API and database behavior using browser automation. It is an engineering demonstration of a useful pattern, not proof that three agents are optimal for every project.

Independent review also has costs: additional model usage, coordination, duplicated investigation and false-positive findings. Use it where it reduces meaningful uncertainty rather than as a ritual.

## Managing verification debt without overengineering

The amount of evidence needed should follow the risk and reversibility of the change.

| Change | Reasonable starting point |
|---|---|
| Documentation typo | Inspect the diff |
| UI spacing adjustment | Visual check in relevant states |
| New Vue composable | Type checking and targeted unit tests |
| Shared API contract change | Compatibility, contract and integration checks |
| Authorization change | Negative cases and independent review |
| Production data migration | Integrity checks, migration rehearsal and recovery planning |

These are starting points, not exhaustive checklists. A CSS change in a critical workflow may require more than a visual inspection, for example.

Absolute verification of a complex application is generally unrealistic. The aim is sufficient confidence relative to the consequences of failure, not the elimination of every theoretical uncertainty. Required security and data integrity checks should not be silently waived to improve throughput.

### Lightweight operational decisions

- Track implemented-but-not-verified work separately from completed work.
- When the verification queue grows, reduce implementation concurrency or increase checking capacity rather than starting more tasks indiscriminately.
- Prefer small, coherent changes that reviewers can understand. [Google's guidance on small change lists](https://google.github.io/eng-practices/review/developer/small-cls.html) explains why they are easier to review.
- Move repeatable checks into CI when the maintenance cost is justified.
- Track unresolved high-risk checks, age of outstanding verification and rework caused by discovering incorrect assumptions late.
- Treat deferred checks as explicit decisions with an owner and a point at which they must be resolved.

Simple counts of open items can be useful but should not be treated as interchangeable units of risk. A missing authorization check may matter more than ten minor visual checks. There is no validated universal verification debt score or optimal agent-to-reviewer ratio established by the sources reviewed.

An optional small experiment is to compare a normal development week against one in which agent concurrency is limited by available verification capacity. Observe verified throughput, queue age and rework rather than lines generated. No dedicated lab is needed.

## What the research actually supports

### Verification capacity is a real concern

Sonar's [2027 State of Code Developer Survey](https://www.sonarsource.com/the-state-of-code/developer-survey-report/), released on 12 November 2026, surveyed 1,026 developers and engineering managers. It reports that 76% generate AI code more quickly than they can verify it, 53% spend more time reviewing than creating code, and 39% always check AI-generated code before committing.

These findings are self-reported survey results, not measured universal rates. Sonar also sells verification tooling, so its interpretation should be read with that commercial context in mind.

The [DORA 2025 report](https://dora.dev/research/2025/dora-report/) describes AI as amplifying the strengths and weaknesses of an organization's underlying engineering system. Its findings reinforce the distinction between faster implementation and stable delivery; they do not establish that every organization experiences the same effect.

### Agent teams benefit from effective feedback

In [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) (5 February 2026), Nicholas Carlini describes an experiment using 16 agents. A substantial part of the human engineering effort went into constructing effective tests and feedback. Agents sometimes broke existing functionality while adding new behavior. When parallel agents converged on the same failure while building Linux, a comparison harness using GCC helped isolate problems and made parallel progress more practical.

The transferable lesson is that scaling implementation requires scaling the quality and usefulness of the feedback system, not simply adding more workers. Results from a compiler experiment should not be generalized into a guarantee about business applications.

### Quality problems can persist, but reduced diligence is not inevitable

Liu et al.'s [Debt Behind the AI Boom](https://arxiv.org/abs/2603.28592), version 3 dated 13 October 2026, analyzes approximately 302,600 AI-authored commits. About 22.7% of tracked AI-introduced issues remained at the latest repository revisions. The study uses static analysis, and most reported issues are code smells. It measures persistence of detected technical issues rather than verification debt directly; it is a preprint.

Hamza et al., [Does Working with AI Agents Change How Developers Code, Test, and Review?](https://doi.org/10.4230/LIPIcs.ESEM.2026.67), ESEM 2026, studied 669 developers across 103 repositories with a comparison group. Testing indicators improved modestly after adoption, while apparent declines in review thoroughness also appeared in control repositories. The study found no evidence that agent adoption reduced productive effort.

These are compatible findings: AI-generated changes can create persistent quality problems, while teams can also adapt their verification practices successfully. Verification debt is a risk of the delivery system, not an inevitable characteristic of AI-generated code.

### Productivity evidence needs time context

METR's [July 2025 randomized study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) found that 16 experienced open-source developers took 19% longer with early-2025 AI tools across 246 tasks. In its [24 February 2026 update](https://metr.org/blog/2026-02-24-uplift-update/), METR explains that selection effects and difficulties measuring concurrent agent work make later estimates unreliable, although its researchers believe AI likely provides more acceleration than in early 2025.

The original result should not be presented as a measurement of current tools or proof that verification debt caused the slowdown. It illustrates why perceived generation speed and actual end-to-end productivity should be measured separately.

## Takeaways

- Implementation complete is not the same as verified complete.
- Verification debt can exist even without an identified defect.
- Scaling agents without scaling verification can create a bottleneck.
- Unverified assumptions become more expensive when downstream changes depend on them.
- Passing tests is evidence about the properties those tests actually exercise, not a blanket guarantee.
- Establish verification methods alongside acceptance criteria.
- Combine automation, self-checks, independent review and human judgment proportionately to risk.
- Optimize for verified delivery, not the amount of generated code.

Related handbook topics: multi-agent development, metrics and bottlenecks, specification-driven development, invariants as project rules, CI/CD as a loss function, and agent loops and harness engineering.

## Sources / Further reading

Sources checked on 7 December 2026. The examples in this note are illustrative, not experiments executed during the learning session. Detailed verification-budget and reviewer-architecture methodologies were not separately studied.

- Sonar, [State of Code Developer Survey 2027](https://www.sonarsource.com/the-state-of-code/developer-survey-report/) and [release announcement](https://www.sonarsource.com/company/press-releases/sonar-releases-2027-developer-survey-report/), 12 November 2026.
- Sonar, [State of Code Developer Survey 2026](https://www.sonarsource.com/state-of-code-developer-survey-report.pdf), January 2026, p. 10 on the verification bottleneck.
- DORA, [State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/), September 2025.
- Nicholas Carlini, Anthropic, [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler), 5 February 2026.
- Anthropic, [Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps), 24 March 2026.
- Yue Liu et al., [Debt Behind the AI Boom](https://arxiv.org/abs/2603.28592), preprint v3, 13 October 2026.
- Muhammad Hamza, Dominik Siemon and Wardah Naeem Awan, [Does Working with AI Agents Change How Developers Code, Test, and Review?](https://doi.org/10.4230/LIPIcs.ESEM.2026.67), ESEM 2026.
- METR, [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 10 July 2025; [experiment design update](https://metr.org/blog/2026-02-24-uplift-update/), 24 February 2026.
- Google Engineering Practices, [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html), accessed 7 December 2026.
