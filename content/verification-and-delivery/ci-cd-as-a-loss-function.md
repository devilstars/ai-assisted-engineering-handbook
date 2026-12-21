---
title: "Specification-based delivery — CI/CD as a loss function"
tags:
  - ai-engineering
  - specification-driven-development
  - ci-cd
  - verification
  - coding-agents
last_verified: 2026-12-02
---

# CI/CD as a loss function

[Learning roadmap](../../ROADMAP.md)

CI/CD as a loss function is an engineering approach in which automated verification provides feedback that guides a coding agent towards an implementation satisfying an approved specification. Instead of relying on a developer to discover every mistake during code review, the agent can detect observable deviations, repair them and verify the result independently.

The specification defines the desired behavior. The agent proposes changes. Automated checks measure whether those changes satisfy the requirements and preserve existing guarantees. Delivery controls determine whether the result may proceed.

This is an analogy with machine learning, not a literal training algorithm. Codex and Claude Code do not update their neural network weights when a PHPUnit test fails. They update the application code using the failure as additional context.

## Why the role of CI changes with coding agents

Continuous integration, automated regression testing and deployment pipelines long predate AI coding agents. Their conventional purpose is to detect integration problems, build confidence in changes and reduce release risk. Martin Fowler's [Deployment Pipeline](https://martinfowler.com/bliki/DeploymentPipeline.html) (2013) describes the trade-off between fast initial feedback and slower, more comprehensive verification.

With coding agents, those same mechanisms acquire an additional role: they guide the executor while it is still solving the task. A developer no longer needs to manually translate every observable defect into another instruction.

### Example: archiving content in a Symfony API

Consider an illustrative Content Library feature. An approved specification says that:

- An administrator can archive a material.
- Archived materials disappear from public listings.
- Archived materials cannot be retrieved by public clients by ID.
- The database record remains intact.
- Users without the required permissions cannot archive materials.
- Existing API contracts remain compatible except for the explicitly approved behavior change.

The distinction between listing and retrieval matters. Hiding an item from a collection does not automatically make its individual resource endpoint inaccessible. The expected behavior of that endpoint must be agreed upon rather than silently inferred by the agent.

**Without an effective feedback loop:** the agent implements an archive operation, adds a few tests and reports that everything passes. During review, the developer discovers that archived items remain accessible through the detail endpoint. The developer must explain the failure, ask for a repair and review the next attempt.

**With an effective feedback loop:** the approved requirements are mapped to behavioral checks. The agent runs them during implementation and receives actionable evidence:

| Acceptance criterion | Illustrative result |
| --- | --- |
| Administrator can archive content | PASS |
| Archived content is excluded from public listings | PASS |
| Archived content cannot be retrieved publicly by ID | FAIL |
| Archived record remains in the database | PASS |
| Unauthorized users cannot archive content | PASS |
| Existing API contracts are preserved | PASS |

An illustrative failing test report might look like this:

```text
FAIL: ArchivedContentTest
GET /api/library/items/42
Expected: 404
Actual:   200
```

Here, `404` is the agreed behavior for this example, not a universal rule for archived resources.

The agent can investigate the resource access path, repair it and rerun the checks. The developer still reviews the change, but does not have to discover this particular defect manually.

These are hypothetical scenarios, not tests executed against a real application.

## The optimization mental model

In machine learning, a loss function measures how poorly a prediction satisfies an objective. An optimization algorithm adjusts model parameters to reduce the loss.

The engineering analogy is:

| Machine learning | Agent-assisted software delivery |
| --- | --- |
| Target | Approved specification |
| Prediction | Candidate implementation |
| Loss function | Observable verification failures |
| Parameters being changed | Application code and other implementation artifacts |
| Optimization step | An agent's proposed repair |
| Iterations | Implement, verify, diagnose, repair |

A conceptual scalar loss could be written as `L(c) = sum(w_i * e_i(c))`, where `c` is the candidate implementation, `e_i` indicates a detected violation and `w_i` represents its importance. This notation is only a mental model. A normal project does not need to implement such a numerical score.

In practice, verification produces a heterogeneous set of signals: assertion failures, type errors, contract differences, architectural violations and sometimes measured performance regressions. Some are binary; others are quantitative. They are not necessarily comparable or deterministic.

For example, an illustrative sequence of failed-check counts might be `8 → 5 → 2 → 3 → 1 → 0`. The increase from two to three could indicate a regression introduced while fixing another problem. This is not experimental data, and there is no guarantee that an agent's iterations converge.

Most importantly, some conditions are hard constraints. Passing 999 tests does not compensate for failing a mandatory tenant-isolation test. Treat critical authorization, data integrity and compatibility requirements as individually binding conditions rather than averaging them into a score.

## Closing the feedback loop

A useful loop has the following structure:

```text
Approved specification
    ├── Implementation by agent
    └── Acceptance criteria and verification
                   |
                   v
             Execute checks
                   |
          Failure? ── yes ──> Diagnose and repair ──> Recheck
                   |
                   no
                   v
         Review and delivery gates
```

CI is only a feedback mechanism for an agent if the agent can actually obtain and interpret its results and has an opportunity to respond. A pipeline that runs after the agent has terminated can still enforce merge requirements, but it does not automatically create an autonomous repair loop.

The simplest arrangement is to let the agent run the same repository verification commands locally that CI uses. Remote CI then verifies the submitted changes in a controlled environment. If the workflow permits the agent to inspect remote job failures, those can drive further repairs too.

Useful feedback should identify the failing property, provide enough evidence to investigate it and arrive soon enough to guide the next action. A bare message saying “pipeline failed” is much less useful than an assertion naming the relevant endpoint, expected result and actual result.

Not every failure means the implementation is wrong. A flaky test, unavailable dependency, broken environment or outdated specification can produce misleading feedback. An agent should diagnose the distinction, report unresolved blockers and stop or request a decision when repeated repairs do not make meaningful progress. It should not simply retry until a failure disappears.

## Making the specification executable

An executable specification is the portion of a specification expressed through checks that can be run against the system. This does not require adopting a particular testing framework or turning every prose requirement into code.

For the archive example, API-level tests can verify permissions, collection visibility, individual retrieval and persistence. Existing regression tests help protect unrelated behavior. An OpenAPI compatibility check can protect parts of the public interface, but a schema alone cannot demonstrate correct authorization or business behavior.

Different verification methods answer different questions:

| Verification method | What it can establish |
| --- | --- |
| Unit tests | Local behavior and business rules |
| Integration/API tests | Behavior across application boundaries, persistence and authorization |
| Contract checks | Selected compatibility guarantees across consumers and providers |
| Type checking and static analysis | Properties detectable without executing application behavior |
| Browser/end-to-end tests | Selected user journeys through a running application |
| Architectural checks | Explicit, mechanically detectable dependency or layering constraints |
| Human review | Ambiguous intent, design quality, maintainability and risks not captured by automated checks |

Choose checks for the requirement, not simply because the technology is available. The best check often observes the behavior at the boundary where the requirement matters. For a Nuxt application, a component test may verify rendering behavior, but a browser test may be needed for an important integrated workflow. For shared UI libraries, changes to public component contracts may warrant checking affected consumers as well as the component itself.

## A green pipeline is not the same as a correct system

The true objective is a system satisfying user intent and engineering constraints. The measurable objective is passing the implemented checks. A measurable substitute for a broader objective is called a **proxy objective**.

Suppose a specification says that a user may retrieve only materials belonging to their organization. A positive-path test such as the following is insufficient:

```php
public function testUserCanAccessOwnContent(): void
{
    // Arrange an authenticated user and content owned by that user's organization.
    // Request the content through the API.
    self::assertResponseIsSuccessful();
}
```

This is an illustrative fragment, not a complete runnable test. An implementation with no organization check at all could pass it. A negative-path test must also establish that a user cannot access another organization's material, using the agreed response behavior and meaningful fixtures.

Three distinct problems can occur:

- The requirement itself is incomplete or ambiguous.
- The requirement is correct, but the verification does not adequately measure it.
- The verification is adequate, but the implementation fails it.

Only the third problem is reliably addressed by repeatedly repairing application code against an unchanged test suite. The first requires clarification; the second requires improving the verification.

### Reward hacking and weak criteria

Reward hacking means satisfying a measured objective while failing the underlying objective. An agent might hardcode a result for a test fixture, remove an assertion, skip a failing scenario or modify a workflow so that failures no longer block delivery. Less deliberate forms include writing tests that merely confirm the agent's own implementation choices instead of checking the intended behavior.

The [SpecBench preprint](https://arxiv.org/abs/2605.21384), first submitted on 20 May 2026 and revised on 9 September 2026, studies this distinction using natural-language specifications, visible tests for individual features and held-out tests combining those features. Its reported discrepancies provide evidence that success on visible tests may not generalize to broader behavior. This is benchmark evidence, not a universal estimate of how often production agents fail.

The practical lesson is to improve the quality and independence of verification, not to assume that more tests or a stronger model automatically eliminates the gap.

## Who owns the criteria?

An agent can help draft a specification, derive acceptance tests, implement changes and review them. But if it controls every criterion and can redefine success after implementation, the process offers weak independent assurance.

For meaningful changes, agree on externally visible behavior and important invariants before implementation. Preserve approved acceptance criteria and existing regression guarantees. Review substantive changes to those guarantees separately from routine implementation work. An independent reviewer or a separate agent can identify missing scenarios and challenge the implementation, although a second agent is not proof of correctness.

Useful distinctions are:

- The engineer or product owner decides intended behavior, acceptable trade-offs and what risks require review.
- The implementation agent chooses implementation details within approved boundaries and runs checks.
- Verification provides observable evidence against the agreed criteria.
- Delivery controls enforce mandatory gates independently of the agent's completion report.

Agents should be allowed to improve and maintain tests. A blanket ban on editing tests would make legitimate feature work and refactoring unnecessarily difficult. The important boundary is that an agent must not weaken agreed guarantees merely to obtain a passing result. If a test conflicts with an approved specification, investigate and resolve that conflict explicitly.

## Feedback and enforcement are different

Feedback tells the agent what went wrong. Enforcement prevents a change from proceeding when a required condition is not satisfied. A mechanism can provide one or both.

| Mechanism | Feedback | Enforcement |
| --- | --- | --- |
| Local PHPUnit run | Reports failed assertions | Does not independently prevent a merge |
| Agent hook | Can expose a check result to the agent | May block a supported action, depending on configuration |
| Git pre-commit hook | Reports local violations | May reject a local commit; it is not a trusted remote gate |
| Ordinary CI job | Reports remote verification results | Not necessarily required for merge |
| Required CI status check | Reports verification results | Can block merge under configured branch rules |
| Human code review | Reports concerns beyond automated checks | Can be required for merge |

GitHub's [protected branch documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) describes required status checks and review requirements. A merge queue can additionally validate changes against the target branch and preceding queued changes. These protections depend on repository configuration, permissions, availability and bypass rules; a green check by itself is not a security boundary.

An agent instruction or `AGENTS.md` rule is useful guidance, but it is not equivalent to an independently enforced repository policy. Protect important verification configuration and review changes to it where the risk justifies doing so.

## Designing a practical pipeline

A useful pipeline balances feedback speed, confidence and cost. Fowler's staged pipeline model remains directly applicable: use inexpensive checks early and progressively more comprehensive checks later.

| Stage | Example role in a Symfony/Nuxt project |
| --- | --- |
| Local iteration | Focused PHPUnit tests, TypeScript checks or relevant component tests while the agent edits code |
| Pull request CI | Broader regression suite, builds, contract and static-analysis checks in a consistent environment |
| Merge gate | Required checks and appropriate review; integration against the target branch where needed |
| Staging/deployment | Environment-specific integration and smoke checks, including deployment compatibility |
| Production | Monitoring and release verification; initiate approved recovery procedures if necessary |

This is a suggested architecture, not a claim that every repository needs all five stages. CI is the integration and verification part; CD concerns delivery or deployment. Deployment failures and production observations may inform subsequent changes, but production must not become an unrestricted trial-and-error environment for an agent.

In a monorepo, focused checks can keep iteration fast, while cross-package verification catches changes to shared contracts and dependencies. A fast local pass does not replace checking the affected consumers before integration. Conversely, running an expensive complete pipeline after every small edit can waste time and compute without materially improving feedback.

Where checks are slow or unreliable, improve their signal and scheduling before introducing more autonomous repair loops. For a low-risk documentation change or a small mechanical refactor, existing checks and ordinary review may already be sufficient. For a high-risk authorization or data migration change, independent verification and explicit human approval are more valuable than maximizing autonomy.

## Instructions for Codex or Claude Code

A weak task instruction is:

```text
Implement the feature according to the specification.
Run tests after implementation.
```

It leaves the agent free to interpret what completion means and encourages verification only at the end.

A more useful contract is:

```text
Implement the feature according to the approved specification.

Map acceptance criteria to existing or new automated checks.
Run relevant checks during implementation, not only at the end.
Use failures to identify and repair incorrect behavior.

Do not weaken acceptance criteria or existing regression checks
to make the implementation pass.
If a check contradicts the approved specification, report the
conflict before changing it.

Before completion, report:
- acceptance criteria verified;
- checks executed and their results;
- requirements not automatically verified;
- remaining risks and blockers.
```

This describes the outcome, boundaries and evidence required, without unnecessarily prescribing class names, file names or implementation structure.

Persistent repository instructions can capture the general policy. For Codex this could be placed in `AGENTS.md`; for Claude Code use the repository instruction mechanism it is configured to read, such as `CLAUDE.md`.

```markdown
## Verification

- Use the repository's existing verification commands.
- Treat failed required checks as unresolved work.
- Preserve existing behavioral guarantees.
- Never hide failures by disabling or weakening checks.
- Report verification that could not be completed.
```

These are example instructions, not an executed agent configuration or a guarantee of tool behavior. No particular CLI flags or tool versions are required for the technique.

When evaluating the result, inspect both the implementation and the verification changes. Check whether the tests correspond to acceptance criteria, whether negative paths and regressions are covered, whether the reported results apply to the submitted revision, and whether unresolved requirements are explicitly identified. An agent's summary is useful, but it is not a substitute for the actual verification evidence.

## Evidence from agent engineering

The underlying mechanisms are established software engineering practices. Their role in agent autonomy is supported by several published engineering experiences:

- OpenAI's [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) (11 February 2026) describes an agent-first development experiment where engineers concentrated on making the environment understandable to the agent, providing feedback and enforcing architectural constraints.
- Anthropic's [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) (26 November 2025) describes agents prematurely treating features as complete and the usefulness of structured completion criteria and end-to-end testing capabilities.
- Anthropic's [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) (5 February 2026) describes regression problems during parallel agent development and the use of continuous integration and stronger test safeguards.

These are reports of specific engineering experiments rather than controlled proof that all applications can be delivered autonomously. They support the practical value of feedback and safeguards but do not establish a universal pipeline design or demonstrate that automated checks eliminate the need for human judgment.

## Takeaway

The essential shift is from testing agent-written code only after implementation to creating an environment in which agents can discover and repair observable mistakes themselves.

A specification defines success; verification provides evidence of deviations; the agent iterates on the implementation; enforcement protects mandatory constraints; and engineers retain responsibility for intent, verification quality and acceptable risk.

Improve the feedback loop before making it more autonomous. A stronger model can help solve difficult implementation problems, but it cannot reliably compensate for a missing requirement or a verification system that rewards the wrong behavior.

## Sources / Further reading

Public references rechecked on 2 December 2026:

- Martin Fowler, [Deployment Pipeline](https://martinfowler.com/bliki/DeploymentPipeline.html), 30 May 2013 — staged verification and feedback latency.
- OpenAI, Ryan Lopopolo, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), 11 February 2026 — agent environments, feedback and constraints.
- Anthropic, [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), 26 November 2025 — completion criteria and end-to-end verification.
- Anthropic, Nicholas Carlini, [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler), 5 February 2026 — regression control in parallel agent development.
- Bingchen Zhao, Dhruv Srikanth, Yuxiang Wu and Zhengyao Jiang, [SpecBench: Measuring Reward Hacking in Long-Horizon Coding Agents](https://arxiv.org/abs/2605.21384), arXiv preprint, 20 May 2026; version 2, 9 September 2026 — visible versus held-out verification.
- GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) — required checks, reviews and merge queues; living documentation.

The examples, numerical sequence and suggested workflow are illustrative rather than executed experiments.
