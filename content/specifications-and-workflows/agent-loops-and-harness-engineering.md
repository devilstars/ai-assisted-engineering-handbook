---
title: "Specification-based delivery — Agent loops and harness engineering"
tags:
  - ai-engineering
  - specification-driven-development
  - coding-agents
  - harness-engineering
  - feedback-loops
  - verification
last_verified: 2026-12-02
---

# Agent loops and harness engineering

[Learning roadmap](../../ROADMAP.md)

An **agent loop** is a cycle in which an AI agent observes its environment, chooses an action, receives feedback and adjusts its next action until it reaches a goal or another stopping condition. **Harness engineering** is the practice of designing the system around the agent so that it can perform work reliably, obtain useful feedback and operate within enforceable boundaries.

For software engineers, the practical benefit is that you no longer need to manually relay every test failure, inspect every intermediate change or repeatedly tell an agent to continue. Instead, you design a development environment in which many of these feedback cycles can close without human intervention. Humans still own requirements, risk decisions and approval of changes.

Specification-based delivery connects three things:

- **Specification:** what must be true when the work is finished.
- **Agent loop:** how the agent iteratively moves toward that goal.
- **Harness:** the context, tools, constraints, verification and state that make the loop useful and controllable.

The specification is the target, not the execution mechanism. The harness is the mechanism, not the source of product intent.

## A concrete example: archiving content through a Symfony API

Consider an illustrative application with a Symfony backend, Nuxt frontend and shared TypeScript SDK. We want to introduce content item archiving.

With an ordinary agent workflow, you might ask Codex or Claude Code to implement the feature. The agent returns a patch and says it is done. During review, you discover that archived items still appear in the default list. You ask for a fix. Then you discover a missing tenant authorization check. After another fix, you notice that the SDK and OpenAPI contract are out of sync.

The feature may eventually be correct, but you have acted as the external controller of the delivery loop: observing defects, translating them into instructions and deciding whether another iteration is required.

A specification-based workflow starts by making expected behavior explicit:

```markdown
# Content item archiving

## Acceptance criteria

AC-01: An authorized user can archive an item.
AC-02: Archived items are excluded from the default list.
AC-03: Users cannot archive items belonging to another organization.
AC-04: Archiving an already archived item succeeds without
       changing the intended final state.
AC-05: The API implementation and SDK remain consistent
       with the approved OpenAPI contract.
```

These requirements are illustrative, not universal API design rules. In particular, the response to repeated archiving and cross-tenant access is a product and API contract decision.

The agent has access to a runnable application, isolated test database, functional tests, static analysis, OpenAPI validation and SDK generation. It can receive an instruction such as:

```text
Implement the approved specification. Verify every acceptance
criterion using observable application behavior. Run the relevant
checks, diagnose failures, and repair the implementation.

Do not weaken existing tests or change approved requirements to
make checks pass. Escalate unresolved contradictions and report
verification evidence rather than claiming completion.
```

An illustrative execution could look like this:

| Iteration | Observation | Next action |
|---|---|---|
| Initial implementation | AC-02 and AC-03 fail | Fix filtering and authorization |
| Repair | AC-01–04 pass; contract mismatch remains | Align implementation and SDK with approved contract |
| Verification | All relevant acceptance checks pass | Return diff and evidence for review |

This is a hypothetical workflow, not an experiment that was executed during the learning session. Its effectiveness depends on whether the checks actually exercise the stated requirements.

## Agent loops: runtime actions versus delivery outcomes

Modern coding agents already contain an internal execution loop. You do not need to implement one yourself to use Codex or Claude Code for ordinary development.

At a simplified level, a model receives context, selects an action such as reading a file or invoking a shell command, receives the tool result and decides what to do next. For example, it reads a Symfony service, modifies it, runs a functional test, observes an assertion failure and repairs the code.

This general distinction between workflows and agents is described in Anthropic's [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (December 2024). Agents dynamically direct their actions using tools and environmental feedback; predefined workflows constrain the execution path more explicitly. Real systems can combine both.

For specification-based delivery, it is useful to distinguish two nested loops. The names below are an explanatory model, not a standardized industry taxonomy.

| | Inner loop | Outer loop |
|---|---|---|
| Scope | Individual actions | Feature or engineering task |
| Controller | Agent runtime | Delivery workflow |
| Feedback | Tool outputs, file contents, command errors | Acceptance checks, independent evaluation, review |
| Completion | Current agent invocation ends | Delivery criteria are satisfied or execution stops |
| Implementation | Built into coding agents | Project instructions, scripts, CI, or orchestration |

```text
Approved specification
        |
        v
  Implement / repair <------------------+
        |                               |
        |  Inner loop: read, edit, run   |
        v                               |
  Verify acceptance criteria            |
        |                               |
        +-- repairable failure ---------+
        |
        +-- pass --> ready for review
        |
        +-- blocker / limit --> escalate
```

Both loops can occur within one agent session. A separate orchestrator is optional. Having an agent runtime that can call tools does not automatically mean that the whole delivery workflow has reliable acceptance checks or stopping conditions.

## What counts as a harness?

The term has several overlapping meanings in engineering discussions:

| Meaning | Responsibility |
|---|---|
| Agent harness | Runtime around the model: tool calls, context handling, permissions and execution control |
| Project harness | Repository and development environment that make agent work effective and controllable |
| Evaluation harness | Runs assessments and collects evidence about the result |

For a developer adopting existing coding agents, project and evaluation harnesses are usually the most actionable areas. OpenAI's [Harness Engineering](https://openai.com/index/harness-engineering/) (February 2026) describes this broader project-level approach, including repository organization, architectural constraints, documentation and feedback mechanisms.

A useful project harness can be understood through six responsibilities. This is a practical synthesis, not an official six-layer framework:

| Responsibility | Examples |
|---|---|
| Context | `AGENTS.md`, specifications, architecture documentation, ADRs |
| Execution | Shell, Docker, fixtures, isolated test database, browser tools |
| Constraints | Permissions, approved scope, architectural invariants, resource limits |
| Verification | Tests, linters, contract checks, runtime observation, review |
| State | Git history, progress records, decisions, saved artifacts |
| Orchestration | Retry and repair policies, stopping conditions, escalation |

### A harness does not have to be a separate application

Many of its building blocks are ordinary software engineering artifacts that already exist in a mature repository. The following structure is illustrative:

```text
project/
├── AGENTS.md
├── docs/
│   ├── architecture.md
│   ├── openapi.yaml
│   └── specs/
│       └── content-archiving.md
├── apps/
│   ├── backend/
│   └── frontend/
├── packages/
│   ├── sdk/
│   └── ui-components/
├── scripts/
│   ├── setup-dev.sh
│   └── verify.sh
├── compose.yaml
└── .github/
    └── workflows/
        └── ci.yml
```

The specification defines behavior, OpenAPI formalizes the interface, Docker helps provide a reproducible environment, verification scripts expose feedback, CI supplies a separate control point, and Git preserves changes for inspection and recovery.

The script names are examples, not built-in commands or required conventions. The important property is that agents can discover and use the actual project mechanisms without needing a human to translate every step.

## From instructions to enforceable constraints

Prompt engineering and harness engineering complement one another. The distinction is where responsibility for correctness resides.

| Recurring problem | Prompt-oriented response | Harness-oriented response |
|---|---|---|
| Agent forgets tests | Remind it to run tests | Provide a verification stage and required checks |
| Violates architecture | Explain layering again | Add architecture tests |
| Invents API fields | Tell it not to invent fields | Validate against the approved contract |
| Cannot verify UI | Ask for more careful code reading | Provide browser access and reliable test data |
| Loses progress | Repeat prior context | Save decisions and progress outside the conversation |
| Finishes prematurely | Ask it to continue | Define observable completion criteria |
| Introduces regressions | Ask it to be careful | Run regression tests in an isolated environment |

A useful principle from the OpenAI engineering report is to treat recurring agent failures as evidence of missing context, tools, feedback or constraints rather than automatically treating them as a model-selection problem.

There are three different strengths of control:

1. **Instruction:** `AGENTS.md` says that domain code must not depend on infrastructure. The model is expected to follow the rule.
2. **Detection:** an architecture test detects a forbidden dependency. Violations become observable.
3. **Enforcement:** a required CI check and branch protection prevent merging changes that violate the rule through the normal workflow.

These are not equivalent. A Markdown instruction is not a security boundary. A test detects only what it covers. A required check is effective only if the workflow cannot trivially bypass it or rewrite its criteria without review.

This connects directly to project invariants: an invariant defines what must remain true, while the harness provides ways to detect and prevent violations. Architectural preferences may only need guidance; authorization boundaries and destructive operations deserve stronger controls.

## A useful feedback loop is more than repetition

The following conceptual pseudocode repeats work but provides no meaningful external evaluation:

```python
while not done:
    agent.run("Continue implementing the specification")
```

The agent might repeatedly inspect the same files, make unrelated changes, or decide it is finished using an incorrect interpretation of the task. Repetition alone does not provide useful feedback.

A more deliberate outer loop would look like this:

```python
previous_feedback = None

for attempt in range(max_attempts):
    agent.implement(specification, previous_feedback)
    result = verify(specification, workspace)

    if result.requires_human_decision:
        return escalate(result)

    if result.passed:
        return ready_for_review(result.evidence)

    previous_feedback = result.failures

return incomplete(previous_feedback)
```

This is pseudocode, not a Codex or Claude Code API. A single agent session can implement the same conceptual process without custom orchestration.

The loop has a target, an action, an observation, a correction and a termination condition. Useful feedback should be actionable: identify the failed behavior, expected result and actual result rather than merely report that something is wrong.

Distinguish a **success condition** from a **termination condition**. Passing all required checks may be sufficient for the task to be ready for review. But a loop should also terminate when it reaches an iteration or resource limit, lacks necessary permissions, encounters contradictory requirements or needs a product decision. An incomplete result with accurate evidence is preferable to endless retries or a false success report.

A repeated identical failure is also a reason to reconsider the strategy or escalate rather than simply increase the iteration budget.

## Verify outcomes, not declarations of success

Anthropic's [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (2026) distinguishes the transcript of an agent's activity from the outcome in the environment.

A statement such as `All acceptance criteria have been implemented successfully` is part of the transcript. It is not proof that the application behaves correctly. Tool logs and test reports can provide evidence, but the important question is whether they establish the required outcome.

Returning to content archiving:

| Acceptance criterion | Relevant observable evidence |
|---|---|
| Authorized archiving | Expected HTTP response and persisted archived state |
| Exclusion from default list | Subsequent list request does not return the archived item |
| Tenant isolation | Cross-organization request is rejected and target state remains unchanged |
| Repeated archiving | Second request succeeds according to the contract and preserves intended state |
| API/SDK compatibility | Contract verification, generated SDK consistency and type checking |

A successful HTTP response alone may not prove persistence. A successful TypeScript typecheck alone cannot prove that the backend implements the expected runtime behavior. Choose the observation that actually corresponds to the requirement.

### Passing tests can still hide specification failures

When the same agent interprets the specification, writes the implementation, designs all the tests and judges their adequacy, a single misunderstanding can propagate through the entire process. The agent may write a test that confirms its incorrect interpretation and then report that all checks pass.

A green suite is evidence that the checked properties hold in the tested scenarios; it is not automatically proof of complete specification compliance.

Useful safeguards include acceptance checks derived directly from the approved specification, existing regression tests, independent review of test coverage, and explicit review of any changes to verification criteria. Do not prohibit legitimate test corrections entirely: if a test is wrong, correct it with a documented reason rather than silently relaxing it to obtain a pass.

A **Generator–Evaluator** pattern separates implementation from evaluation. A reviewer or separate agent can inspect the approved specification and actual behavior without relying solely on the implementer's completion claims. This may reduce correlated errors, but independence is not guaranteed merely because there are two model calls. Shared assumptions and incomplete checks can still affect both agents.

Prefer deterministic checks for properties that can be expressed precisely. Use human or model-based evaluation where judgment is required, such as ambiguous UI quality, maintainability or whether the chosen scenarios adequately cover the specification. High-risk decisions still warrant appropriate human review.

## Evidence from engineering practice

### OpenAI: repository-level harness engineering

In [Harness Engineering](https://openai.com/index/harness-engineering/) (February 2026), OpenAI reported building an internal product through Codex-driven development. Over approximately five months, the repository reached roughly one million lines and around 1,500 merged pull requests, including tests, documentation and infrastructure.

Engineers invested in repository legibility, tools and architectural checks. The case demonstrates that a project environment can be deliberately designed for extensive agent-driven delivery. It is not a controlled comparison proving that this approach universally increases productivity or that eliminating manual coding is desirable for every project. Lines of code and pull request counts are not direct measures of quality or economic value.

### Anthropic: more complex harnesses can improve results at a cost

[Harness Design for Long-Running Application Development](https://www.anthropic.com/research/harness-design-long-running-apps) (March 24, 2026) describes experiments combining a planner, generator and evaluator. In one reported 2D game editor example, the comparison used Claude Opus 4.5:

| Configuration | Reported cost | Reported duration |
|---|---:|---:|
| Single agent | $9 | 20 minutes |
| Full harness | $200 | 6 hours |

The single-agent result looked convincing but had a nonfunctional game mode. The full harness produced a more capable result. The reported cost was approximately 22 times higher and elapsed time approximately 18 times longer.

This is a historical vendor-reported example, not a current pricing estimate, independent benchmark or controlled equal-budget comparison. The fuller workflow also expanded the implementation scope. It cannot isolate how much improvement came from architecture, additional computation, evaluation or planning.

The transferable lesson is that additional feedback and orchestration can improve results, but the cost and complexity must be justified by the task. The same report discusses simplifying harness components as model capabilities improve. A mechanism needed for one model or task may become unnecessary later.

### Long-running work needs durable state

Anthropic's [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) (2025) describes challenges when development spans multiple context windows and ways to preserve progress between sessions. Durable artifacts and incremental verification can reduce dependence on a single conversation.

In practical project terms, the next session should be able to recover the approved goal, current Git state, completed work, unresolved checks and the next meaningful action. A concise progress artifact is useful when that information would otherwise be lost; it is unnecessary overhead for a small change that fits comfortably in one session.

## Adopting a minimal viable project harness

For an existing Symfony/Nuxt monorepo, start with ordinary engineering capabilities before introducing custom multi-agent orchestration:

| Component | Minimum useful capability |
|---|---|
| Approved specification | Testable behavior and scope |
| Runnable environment | Agent can start and inspect the relevant application safely |
| Verification entry point | Documented commands for applicable checks |
| Repair loop | Agent can interpret failures and correct implementation |
| Boundaries and stopping rules | Agent knows when to stop or request a decision |
| Reviewable evidence | Diff, test results and unresolved issues |

For example, the following could be included in `AGENTS.md` or an applicable project instruction file:

```markdown
## Delivery workflow

- Read the approved specification before implementation.
- Identify the applicable acceptance criteria.
- Use the documented development environment.
- Implement the change within the approved scope.
- Run the relevant verification commands.
- Diagnose and repair implementation failures.
- Do not weaken existing checks to obtain a pass.
- Stop and escalate when requirements conflict or progress stalls.
- Report verification evidence and unresolved issues.
```

This is a behavioral instruction, not a mechanically enforced workflow. Codex and Claude Code already provide native agent execution; use the instruction mechanisms supported by the actual tool configuration. No particular CLI flags, hooks or SDK interfaces are required by this example.

Where repeated problems justify it, strengthen individual components. A reliable verification script is often more useful than a complex orchestrator. CI can enforce checks independently of the model's willingness to run them. Browser automation can provide observation of real Nuxt behavior when static inspection is insufficient. Shared SDK and component-library changes can be verified against affected consumers rather than only the package being edited.

Choose the smallest verification scope that provides meaningful evidence, expanding it when the change crosses boundaries or creates regression risk. Maintain isolation from production credentials and data; authorization to perform a task does not imply authorization to deploy, modify live systems or take destructive actions.

## Choosing the right amount of harness

Imagine a new Symfony endpoint passes PHPUnit, PHPStan and SDK type checking but leaks data from another organization. A stronger model might avoid that specific mistake next time, and an instruction about tenant isolation is useful context. Neither addresses the absence of an effective security regression check.

The most durable response is generally to clarify the invariant and introduce a reusable cross-tenant authorization test that checks both access denial and absence of unauthorized state changes. Independent authorization review may also be justified for sensitive endpoints. If the check already existed but was never run, improve execution or enforcement instead. If the check was insufficient, improve its coverage rather than merely adding another agent.

The appropriate intervention depends on the failure mechanism:

| Failure mechanism | Likely intervention |
|---|---|
| Missing project knowledge | Improve context or navigation |
| Unclear requirements | Clarify specification with a human |
| Agent cannot observe behavior | Add execution or inspection tools |
| Incorrect behavior goes undetected | Improve acceptance and regression checks |
| Known check is ignored | Add enforcement |
| Context or progress is lost | Preserve external state |
| Implementation needs difficult reasoning despite good feedback | Consider a stronger model or targeted expert review |

A single agent with a good specification and existing tests is often enough for a small, low-risk task. A separate evaluator becomes more attractive for cross-cutting features, authorization, complex migrations or cases where self-evaluation repeatedly misses defects. Custom orchestration is most defensible when tasks repeatedly exceed session boundaries or need reliable automated coordination. It introduces maintenance costs, additional latency, more model usage and its own failure modes.

Measure the effect in terms of escaped defects, human interventions, rework, elapsed time and total resource cost rather than number of agent iterations or apparent autonomy. The objective is reliable delivery, not maximum automation.

## Relationship to other engineering practices

| Practice | Main question |
|---|---|
| Prompt engineering | How should the request be expressed? |
| Context engineering | What does the agent need to know? |
| Specification-driven development | What must be implemented? |
| Project invariants | What must remain true? |
| Agent loops | How does the agent iteratively reach the goal? |
| Harness engineering | What system makes that process reliable and controllable? |
| Evaluation | How do we assess the actual result and process? |

Harness engineering integrates these practices rather than replacing them. The central principle is to increase autonomy by improving observability, feedback and control, not by removing boundaries.

## Sources / Further reading

- Anthropic, [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), December 2024. Foundational distinction between workflows and agents, tool feedback and evaluator–optimizer patterns.
- Anthropic, [Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), 2025. Durable progress and incremental work across context boundaries.
- OpenAI, [Harness Engineering: Leveraging Codex in an Agent-First World](https://openai.com/index/harness-engineering/), February 2026. Project-level tools, repository structure and architectural enforcement.
- Anthropic, [Harness Design for Long-Running Application Development](https://www.anthropic.com/research/harness-design-long-running-apps), March 24, 2026. Planner, generator and evaluator experiments and their trade-offs.
- Anthropic, [Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), 2026. Outcome-based evaluation and assessment design.
- OpenAI, [Codex as a Platform](https://developers.openai.com/blog/codex-as-a-platform), 2026. Agent runtime and platform architecture; further reading for custom integrations.

The source-check date refers to the research reported in the learning session on December 2, 2026. This note preserves that research rather than independently repeating it. The detailed implementation of Ralph Loop, fresh-context orchestration and independent evaluator protocols was identified as a subsequent topic, not explored fully during this session. The architecture categories, code examples and adoption recommendations in this note are explanatory synthesis, not results from an executed laboratory.
