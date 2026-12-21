---
title: "AI Readiness and the Three-Variable Framework"
tags:
  - ai-engineering
  - ai-readiness
  - coding-agents
  - feedback-loops
  - context-engineering
  - risk-management
last_verified: 2026-12-01
---

# AI Readiness and the Three-Variable Framework

[Learning roadmap](../../ROADMAP.md)

AI readiness is the degree to which an engineering environment is prepared to let an AI agent perform work and produce predictable, verifiable results with controlled risk. It matters because the same coding agent, given the same task, can be effective in one repository and require constant supervision in another.

The central question is not simply how capable Codex or Claude Code is. It is whether the agent has the knowledge needed to make decisions, the feedback needed to detect mistakes, and boundaries that limit the consequences of those mistakes.

The interpretation below is a practical engineering synthesis of three variables: **Signals, Context, and Blast-radius control**. It is not an industry-standard scoring model.

## The mental model: same agent, different environment

Imagine asking an agent to implement content archiving in a Symfony API and a Nuxt frontend. Archived content must be inaccessible to ordinary users, while administrators must be able to restore it.

In a poorly prepared repository, the request might simply be:

> Implement content archiving in the backend and frontend.

Business rules live mostly in developers' heads, the OpenAPI specification is outdated, automated tests are sparse, and frontend verification requires manual intervention. Architectural boundaries are unclear, and the agent can change almost any package in the monorepo.

The agent may produce convincing code while silently deciding how archiving affects authorization, related entities, existing endpoints and caching. The reviewer must discover not only implementation defects but also the implicit business decisions made by the agent.

In a better-prepared repository, the same task is supported by an accurate API contract, documented lifecycle rules, examples of similar operations, integration tests, a shared SDK, Storybook and a reproducible local environment. The agent knows which modules are in scope, can run its own checks, and works in an isolated branch without production access.

Much more of the implementation and verification can now happen without constant human intervention. Human review remains necessary according to the risk of the change, but it can focus more on intent, design and residual risk rather than reconstructing every intermediate step.

These are illustrative scenarios, not measured experiments or descriptions of a particular employer's repository. The important distinction is that the model and initial request need not change: the engineering environment changes.

## The three variables

| Variable | Question | Typical engineering mechanisms |
|---|---|---|
| Signals | How does the agent know whether its work is correct? | Tests, type checking, logs, contract validation, review |
| Context | How does the agent know what to do and which decisions are valid? | Specifications, architecture docs, examples, repository instructions |
| Blast-radius control | How far can an incorrect action or decision propagate? | Isolation, permissions, module boundaries, review gates, recovery mechanisms |

A useful conceptual notation is `R = f(S, C, B)`, where readiness depends on the quality of signals, the quality and accessibility of context, and the effectiveness of blast-radius control. Here, a higher B means stronger control, not a larger possible impact.

There is no established numerical formula, weighting or universal threshold implied by this notation. The variables are complementary, not interchangeable.

| Combination | Likely weakness |
|---|---|
| Strong context, weak signals | The agent knows the intended behavior but cannot reliably verify its implementation. |
| Strong signals, weak context | The agent may implement the wrong intent and still satisfy existing checks. |
| Strong context and signals, weak containment | A single error may have disproportionately large consequences. |
| All three are strong | Greater autonomy becomes feasible for the class of tasks actually covered by those mechanisms. |

The agent uses context to decide what to do, acts within controlled boundaries, observes signals, and adjusts its implementation. The environment supports a feedback loop rather than a single attempt at code generation.

## Signals: making correctness observable

A signal is observable information that helps an agent assess the result of an action and decide whether further work is necessary. A compiler error, a failing integration test, a browser trace and a review finding are all signals.

A feedback loop is the process that uses those signals: act, observe, diagnose, correct and verify again. Readiness concerns whether the environment provides useful inputs to that loop in the first place.

### Examples of engineering signals

| Signal | What it can tell the agent |
|---|---|
| PHPStan | Whether static analysis detects type or other configured violations |
| PHPUnit | Whether covered behavioral expectations hold |
| OpenAPI validation | Whether the checked API representation conforms to the contract |
| Architectural tests | Whether encoded dependency or layering rules are respected |
| TypeScript compiler | Whether checked TypeScript interfaces and consumers remain compatible |
| Playwright | Whether covered browser scenarios behave as expected |
| Application logs | What happened during execution and where errors occurred |
| Human review | Whether implementation and decisions satisfy broader engineering and business expectations |

The presence of tools is not sufficient. Their output must be accessible, meaningful and connected to the task. For example, a test suite that the developer can run but the agent cannot run still provides a useful human review signal, but does not support independent agent correction.

### Test existence is not the same as signal quality

Consider a weak test for the archive operation:

```php
public function testArchiveContent(): void
{
    $response = $this->archiveContent($contentId);

    self::assertSame(200, $response->getStatusCode());
}
```

A passing test tells us that the endpoint returned the expected status. It does not show that the state was persisted or that ordinary users can no longer access the content.

Compare it with a behavior-oriented test:

```php
public function testArchivedContentIsNotPubliclyVisible(): void
{
    $this->archiveContent($contentId);

    self::assertTrue(
        $this->reloadContent($contentId)->isArchived()
    );

    $response = $this->getContentAsRegularUser($contentId);

    self::assertSame(404, $response->getStatusCode());
}
```

These are schematic PHPUnit examples: fixture initialization and helper implementations are deliberately omitted. The second example assumes the API contract specifies HTTP 404 for content hidden from ordinary users. That status is a business and API design decision, not a universal rule.

The second test supplies stronger evidence because it checks persisted state and a concrete access rule. It still does not establish that every access path is protected or that administrators can restore the content.

### Five characteristics of a useful signal

| Characteristic | Weak signal | Strong signal |
|---|---|---|
| Availability | Only a developer can perform the check | The agent can execute and inspect it independently |
| Latency | Feedback arrives after a long delay | Feedback arrives quickly enough to guide iteration |
| Reliability | Flaky or environment-dependent results | Reproducible results under known conditions |
| Relevance | A check unrelated to the required behavior | A check directly connected to an acceptance criterion |
| Actionability | A generic failure message | Specific evidence that helps locate and diagnose the problem |

For example, `CI failed` is a signal, but an actionable failure might look like this:

```text
FAIL: testArchivedContentIsNotPubliclyVisible
Expected HTTP 404.
Received HTTP 200.
```

This is illustrative output, not a recorded test run. It gives the agent a specific starting point for investigating the access rule instead of guessing why CI failed.

Fast checks are useful during implementation, while slower integration or browser checks can provide broader evidence before review. Speed should not be optimized at the expense of meaningful coverage.

### Passing checks are not proof of complete correctness

Suppose PHPStan, PHPUnit, TypeScript, ESLint and Playwright all pass, but archived content remains accessible through another endpoint not covered by the tests. The available signals are green while the business requirement is violated.

This illustrates a useful distinction:

- **Verification:** does the implementation satisfy the specified requirements and checks?
- **Validation:** does the result actually satisfy the intended need?

Automated checks provide evidence within their coverage. They do not prove that the requirements or tests themselves are complete. An agent can optimize its implementation against available feedback while missing an unexpressed requirement.

Humans remain responsible for deciding what correctness means, whether the evidence is adequate, and which residual risks are acceptable. Agents can help identify missing tests and propose acceptance criteria, but should not silently redefine the success criteria to make a task pass.

## Context: making engineering knowledge accessible

Context is the information an agent needs to interpret a task and make decisions consistent with the system. It includes business rules, API contracts, architectural conventions, relevant code examples and constraints.

In the archiving example, context should explain who can archive and restore content, how hidden content is represented through the API, and which consumers or operations are affected. If these decisions are missing, the agent should surface the ambiguity rather than invent policy.

Context readiness differs from simply supplying a large prompt. A repository may have extensive documentation that is stale, contradictory or difficult to discover. Useful context is accurate, relevant, accessible and maintained close enough to the implementation to remain trustworthy.

An OpenAPI specification, a short module guide, existing integration tests and a focused repository instruction file can work together. A large `AGENTS.md` alone is not evidence that the agent has the knowledge it needs. Nor should a specification be treated as authoritative when it demonstrably conflicts with current behavior without resolving that conflict.

This session introduced context at a conceptual level; detailed Context Engineering and repository instruction design are separate subjects.

## Blast-radius control: limiting the consequences of mistakes

Blast radius is the scope of the consequences of an action if it goes wrong. For an agent, that includes files and packages it can modify, data and services it can access, and downstream systems affected by its changes.

A branch or isolated working copy can make source changes easier to review and discard. Restricted credentials can prevent direct production access. Architectural boundaries can limit cross-package changes, while approval gates can prevent unreviewed deployment or destructive operations.

These mechanisms address different kinds of risk. A Git branch does not undo an external API call or a database deletion, and a prompt asking an agent not to touch production is not an enforced permission boundary. Stronger containment is appropriate where consequences are difficult to reverse.

For a local UI component, a narrow scope and automated checks may be sufficient. Authorization changes, production data migrations and changes to shared contracts require more deliberate review, access controls and recovery planning.

This session covered blast-radius control conceptually rather than inspecting particular sandbox configurations or permission flags for Codex or Claude Code.

## Assess readiness relative to the work

A repository does not have a single meaningful readiness level for every possible task. A monorepo may be well prepared for autonomous UI component implementation but poorly prepared for authorization changes or production migrations.

Assess the proposed work rather than relying on a global score:

1. Identify the decisions the agent must make and whether authoritative context exists.
2. Identify the checks that can detect incorrect decisions or implementations.
3. Identify the consequences of an undetected mistake and how they are contained.
4. Delegate implementation and verification only to the extent supported by those mechanisms; reserve unresolved policy decisions and high-impact approvals for humans.

This approach connects readiness with delegation, prompt contracts and feedback loops. A prompt contract describes what a task must achieve; context makes the intent understandable; signals provide evidence; containment keeps failures manageable.

Do not treat readiness as a prerequisite for all agent use. In a legacy repository with weak tests, an agent can still be useful for read-only exploration, explaining existing code, proposing a patch for manual review or identifying missing checks. The appropriate response to low readiness is often narrower delegation, not a complete ban or an expensive infrastructure project.

## Practical application: audit signals in a monorepo

Before switching models, increasing reasoning effort or introducing multi-agent orchestration, investigate what already prevents agents from completing and verifying routine work. A focused, read-only request to Codex or Claude Code can help:

```text
Assess the repository's readiness for AI-assisted
implementation, focusing on feedback signals.

Do not modify any files.

Identify:
- Automated validation available for each package.
- Checks that an agent can execute independently.
- Important business behavior not covered by tests.
- Cross-package changes that are difficult to verify.
- Slow, unreliable, or manual feedback loops.

Distinguish confirmed findings from assumptions.
Provide evidence from repository files and scripts.

Recommend the three highest-impact improvements.
Prefer existing tooling over new infrastructure.
```

The purpose is not to obtain an impressive numerical score. It is to find concrete bottlenecks that force human intervention or leave errors undetected. A read-only audit can establish which scripts and tests exist; it should not claim they pass unless they have actually been executed and their results inspected. The human reviewer should confirm consequential coverage findings against the actual requirements and code paths.

Possible findings and responses in a Symfony/Nuxt monorepo include:

| Illustrative finding | Possible improvement |
|---|---|
| The SDK can diverge from OpenAPI | Automated contract compatibility checks |
| Components require manual visual verification | Storybook interaction tests for behavior, supplemented by visual checks where appearance matters |
| Symfony permissions are insufficiently covered | Integration tests for relevant roles and access paths |
| Shared package changes can break consumers | Cross-package type checking and consumer tests |
| Frontend verification depends on a manually configured backend | Reproducible API fixtures, with integration checks for real backend behavior where needed |

These are proposed improvements, not findings from an actual repository audit. Prioritize recurring tasks and meaningful risks. If most work is in Nuxt and shared components, improving their verification may yield more immediate benefit than introducing an organization-wide readiness score. For a one-off low-risk change, manual review may be cheaper than creating new infrastructure.

## Evidence and alternative readiness models

The three-variable framework is a useful reasoning tool, but it is not independently validated as a universal model. Other sources support related ideas using different definitions and methods.

[OpenAI's Harness Engineering report](https://openai.com/index/harness-engineering/) (11 February 2026) describes an agent-first development experiment using Codex. The team made knowledge accessible to agents, enabled observation of application behavior, and enforced architectural constraints mechanically. This is a concrete practitioner example of improving the environment around a coding agent. It is not a controlled comparison proving the contribution of each of the three variables.

[Factory's Agent Readiness Model](https://docs.factory.com/agent-readiness/overview) offers a more operational five-level approach to repository readiness, considering areas such as documentation, static analysis, testing, reproducibility, observability and security controls. It can help turn broad readiness questions into inspectable engineering properties. As a vendor-developed model, its scoring should be treated as a diagnostic aid rather than an independently calibrated guarantee of agent success.

[DORA's 2025 research](https://dora.dev/research/2025/dora-report/) takes a broader organizational perspective. Its central conclusion is that AI amplifies existing strengths and weaknesses in the software development system. Its seven AI capabilities extend beyond a single repository. This supports investing in engineering and organizational practices, not merely tool adoption, but does not establish the three-variable framework as a measured equation.

[METR's productivity experiment update](https://metr.org/blog/2026-02-24-uplift-update/) (24 February 2026) provides a useful caution about generalizing productivity claims. Its earlier 2025 experiment found that experienced developers using AI took 19% longer on the studied tasks. Subsequent research suggested possible improvements but encountered selection and measurement problems. The earlier result is historical and should not be used as an estimate for current models or as proof that a particular readiness technique improves productivity.

Together these sources support attention to engineering environments, verification and constraints. They differ in scope and evidence quality, and none establishes a universal readiness formula or a guaranteed productivity increase.

## Key engineering takeaway

AI readiness is not the number of AI tools installed, the size of the context window or the sophistication of a prompt. It is the environment's ability to supply knowledge, reveal mistakes and contain their consequences.

Improve the weakest mechanisms that matter for the next class of work. Increase autonomy when the available evidence and boundaries justify it, rather than assuming that a stronger model removes the need for them.

## Sources / Further reading

Sources inspected during the learning session on 1 December 2026:

- OpenAI, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) — 11 February 2026; engineering experience report.
- Factory, [Agent Readiness documentation](https://docs.factory.com/agent-readiness/overview) — vendor framework; living documentation.
- DORA, [2025 State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/) — 2025 research report.
- METR, [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/) — 24 February 2026; research update and methodological limitations.

The source date in the frontmatter refers to the original session's research, not a new verification of every linked page. No version-specific commands or current model rankings are required by this note.
