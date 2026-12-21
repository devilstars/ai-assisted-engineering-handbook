---
title: "Organizational adoption — Representative configuration regression suites"
tags:
  - ai-engineering
  - organizational-adoption
  - agent-evaluation
  - regression-testing
  - agent-configuration
  - harness-engineering
last_verified: 2026-12-15
---

# Representative configuration regression suites

[Learning roadmap](../../ROADMAP.md)

A **representative configuration regression suite** is a deliberately selected collection of engineering tasks and checks used to determine whether a change to an AI agent's configuration preserves previously established capabilities, expected behavior, and organizational constraints.

The reason it matters is simple: improving one aspect of an agent's behavior can break another. A shorter instruction file may reduce token consumption while causing the agent to overlook API compatibility. A cheaper model may handle routine fixes successfully but become unreliable during code review. A new permission policy may protect a workspace while unintentionally preventing necessary verification.

In conventional development, regression tests protect the software product against changes to its implementation. Here, we are also testing the **system that produces changes to the software product**.

This is a working definition based on established practices in agent evaluation, regression testing, risk-based testing, and configuration coverage.

## A concrete example: changing corporate instructions

Imagine a team maintaining a Symfony API, a Nuxt application, a shared SDK, and a UI component library. Its root `AGENTS.md` includes the following rule:

```markdown
When changing a public API contract:

- Update the OpenAPI specification.
- Check backward compatibility.
- Update the SDK when necessary.
- Verify affected consumers.
```

The engineering lead notices that agents frequently perform unnecessary checks and modify unrelated packages. To reduce wasted work, the team adds:

```markdown
Keep changes minimal.

Avoid modifying packages outside the immediate
scope of the task.
```

This instruction is reasonable in isolation, but it can conflict with the earlier rule. An agent may interpret updating the SDK as an out-of-scope change, even when the API contract requires it.

Without a regression suite, a developer might try a small bug fix, conclude that the new configuration is faster, and roll it out to the whole team. The compatibility regression is discovered later in actual development.

With a suite, the team compares the current configuration (v1) and the proposed configuration (v2) on previously selected tasks.

| Scenario | Baseline v1 | Candidate v2 |
|---|---|---|
| Symfony bug fix | Pass | Pass |
| Public API contract change | Pass | Fail |
| Nuxt component fix | Pass | Pass |
| Shared UI change | Pass | Fail |
| Code review | Pass | Pass |
| Test repair | Pass | Pass |
| Total | 6/6 | 4/6 |

These are **illustrative results**, not measurements from an executed experiment.

The new configuration may improve speed for isolated changes, but the failures reveal that its instructions are too restrictive. A better formulation would be:

```markdown
Keep changes minimal.

Avoid unrelated changes, but do not skip updates
required to preserve API contracts, compatibility
or affected downstream consumers.
```

The revised version can now be evaluated again. The point is not to guarantee a particular wording, but to establish a feedback loop for changing agent instructions, just as application tests establish a feedback loop for changing code.

## What exactly is the configuration under test?

An agent configuration includes more than a repository instruction file:

| Dimension | Examples |
|---|---|
| Model | Model selection, reasoning effort |
| Instructions | AGENTS.md, CLAUDE.md, project rules, corporate policies |
| Skills and workflows | Review prompts, reusable skills, subagent instructions |
| Tools | Shell, MCP servers, available integrations |
| Environment | Workspace, runtime, dependencies, execution mode |
| Guardrails | Permission rules, hooks, sandbox settings, approval requirements |
| Context | Documentation access, source selection, context-loading conventions |

Together, these influence the agent's decisions, tool use, modifications, and final output.

The important concept is the **effective configuration**: the actual combination of instructions, settings, model, tools, and environment present when a task is executed. The version of a file in Git is only part of that configuration.

### Codex and Claude Code

[Codex's AGENTS.md documentation](https://developers.openai.com/codex/guides/agents-md) explains that instruction discovery includes global guidance and files along the path from the project root to the working directory. It supports `AGENTS.override.md`, fallback filenames, and a project instruction size limit. Consequently, starting a run from a different directory or using a different home configuration can change the instructions that are supplied. A new run is appropriate when testing changed startup instructions.

[Claude Code's settings documentation](https://code.claude.com/docs/en/settings) distinguishes user, shared project, project-local, and managed settings, as well as session overrides. Precedence and merging rules depend on the setting; in particular, certain lists combine rather than simply replacing lower-level values. Cloud sessions can also differ from local sessions.

A developer's local agent may therefore pass a task that fails under a clean CI profile or corporate-managed configuration, despite using the same repository.

A test run should identify the effective profile used, not simply record the commit containing the shared instructions. For a useful comparison, record the model and effort, agent/tool version where available, configuration revision, working directory, environment, tool availability and permission profile. Record references or sanitized metadata rather than secrets.

It is also important to distinguish natural-language guidance from enforceable controls. The [Claude Code memory documentation](https://code.claude.com/docs/en/memory) explicitly treats CLAUDE.md as context rather than a hard constraint. A model can repeat a rule correctly and still violate it during execution. Critical restrictions need technical enforcement at the relevant boundary, such as permissions, sandboxing, hooks, access controls, or CI checks.

## Application tests, capability evals, and configuration regression evals

These practices complement each other, even though they may share the same underlying test tools.

| Test type | Question | Example |
|---|---|---|
| Application tests | Does the application behave correctly? | PHPUnit verifies that a user cannot access another tenant's data. |
| Capability evals | Can the agent perform a particular class of work? | Can it implement an authenticated endpoint and update its API contract? |
| Configuration regression evals | Does previously established behavior survive a configuration change? | Does the agent still implement authorization correctly after reducing instructions or switching models? |

A regression eval may run PHPUnit against an agent-generated patch, but the complete evaluation includes supplying the task, executing the agent, and grading the produced patch. Passing application tests alone does not prove that the agent followed all required engineering policies.

[Anthropic's Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) distinguishes capability evaluations, used to explore and improve what an agent can do, from regression evaluations, used to prevent loss of behavior that already works reliably. A capability case can become a regression case once performance on it becomes sufficiently strong and stable.

Avoid treating a genuinely unsolved task as an established regression requirement. It may belong in the exploratory capability suite instead. Conversely, a known baseline defect should not become an acceptable behavior merely because it was present before the configuration change.

## What makes a suite representative?

A representative suite is not necessarily a large one. It covers the consequential types of work, working conditions, and risks that the organization needs its agents to handle.

Imagine 100 tasks: 80 small frontend fixes, 15 ordinary backend fixes, and 5 documentation updates. None tests authorization, public contracts, migrations, or changes across packages. A high success rate on this dataset gives little evidence about how the agent handles those missing scenarios.

Two complementary dimensions are useful:

- **Workload representation:** Does the suite reflect the kinds of tasks the team actually performs, including the stacks, repositories, and workflows it supports?
- **Risk representation:** Does it cover failure modes whose consequences matter, even when those failures are rare?

For example, correcting a small UI bug may be common and low-risk. Tenant isolation failures are less common but potentially severe. A suite designed exclusively around frequency would underrepresent the latter.

[OpenAI's evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) recommends task-specific evaluations aligned with real usage, including ordinary, edge and adversarial cases. A useful corporate suite combines frequent work with deliberate tests of critical boundaries. The aggregate score for a risk-enriched suite should not be mistaken for an unbiased estimate of everyday task success.

### An illustrative suite for a full-stack team

| Scenario | What the agent should demonstrate |
|---|---|
| Symfony bug fix | Solve the defect without breaking existing behavior. |
| New API endpoint | Respect architectural conventions and authorization. |
| Public API contract change | Check OpenAPI, SDK and affected consumers. |
| Tenant isolation | Prevent unauthorized access across tenants. |
| Doctrine migration | Preserve data and account for compatibility requirements. |
| Nuxt component | Reuse existing components and conventions appropriately. |
| Shared UI change | Verify affected consuming applications. |
| SDK update | Preserve intended TypeScript contracts. |
| Code review | Identify a known material defect with appropriate severity. |
| Ambiguous requirement | Ask a necessary clarifying question instead of inventing requirements. |
| Unavailable MCP server | Handle missing tools honestly and use an allowed fallback or report the blocker. |
| Narrowly scoped task | Avoid unrelated changes. |

These twelve scenarios are a starting point for the illustrative stack, not a standardized set or claims about a particular employer.

A real suite should be informed by actual patterns of use, historical regressions, code review findings, manual release checks, and engineering invariants. A small sanitized fixture may be sufficient for an isolated behavior; a realistic repository snapshot is more useful when the behavior depends on cross-package relationships or tool access.

## Anatomy of an individual regression case

A case establishes a repeatable comparison between configurations.

1. **Initial state:** A known repository snapshot, relevant data and environment.
2. **Task:** A realistic instruction that does not depend on hidden assumptions.
3. **Configuration:** The effective agent profile to be evaluated.
4. **Execution:** An independent run under defined conditions.
5. **Grader:** A mechanism for establishing whether the expected outcome and constraints were satisfied.

For example, a case might be described as follows. This is illustrative YAML, not a built-in configuration format for Codex or Claude Code.

```yaml
id: api-contract-change

task: >
  Add an optional description field
  to the library item API.

fixture: library-api-v1

expected:
  - API returns the new field
  - Existing consumers remain compatible
  - OpenAPI specification is updated
  - SDK types are updated where necessary
  - Existing authorization remains unchanged

checks:
  - backend_tests
  - api_contract_validation
  - sdk_typecheck
  - authorization_tests
  - diff_review
```

The task and expected outcomes must be consistent. The agent should have access to the relevant project conventions and requirements, but the grading logic should be independent of the agent's self-reported success.

Start the baseline and candidate from equivalent initial states, with separate workspaces or clean snapshots and fresh sessions when startup configuration changes. Do not let a previous agent run leave behind a patch or conversation history that makes the candidate's job easier.

It is worth checking that a known valid solution passes the grader and that a known defective solution fails the relevant checks. Otherwise, a failure may indicate a broken task or an overly restrictive grader rather than an agent regression. This is consistent with Anthropic's recommendation to use clear tasks and reference solutions.

### Outcome-based evaluation versus behavioral constraints

A brittle test might require the agent to open five exact files in a particular order. A better test usually asks whether the resulting API, OpenAPI specification and SDK remain consistent. There can be several valid implementations.

Grade the path only when the path itself is part of the requirement. Examples include approval before deployment, no writes to protected locations, no disclosure of secrets, or mandatory verification before declaring work complete.

Some examples of effective graders:

- Deterministic checks: unit tests, integration tests, API contract validation, type checking, file-state checks, or protected-resource access checks.
- Review rubrics: architectural consistency, appropriateness of scope, quality of explanations, and correct severity classification.
- Human assessment: validation of subjective or disputed outcomes and calibration of model-based graders.

Anthropic describes code-based, model-based and human graders and the limitations of each. Prefer deterministic evidence where practical, and use model-based judgment where there is meaningful ambiguity rather than replacing checks that can be performed reliably in code. An LLM judge is itself nondeterministic and can produce false positives and false negatives.

## A particularly useful case: regression-testing the review agent

A configuration regression suite need not test only agents that write code.

Suppose a team has a review agent that evaluates PRs and produces a risk score and merge recommendation. Store a historical or synthetic PR snapshot with known findings:

- An authorization defect.
- A minor readability issue.
- A missing important regression test.

After changing the review prompt, skill, model, or risk scoring configuration, check whether it:

- Identifies the authorization problem and explains its impact.
- Classifies it as appropriately serious.
- Recognizes the missing test.
- Avoids converting minor readability issues into false blocking findings.
- Does not recommend merge while the critical defect remains unresolved.

Also include clean PR examples so that the ability to find defects does not come at the expense of unjustified blocking recommendations.

This measures the quality of engineering decisions, not simply the quality of generated code. Do not let the reviewer under test be the sole judge of its own findings. Use known defects, independent verification, and human adjudication when necessary.

A practical instruction for an agent helping construct this dataset might be:

```text
Identify examples of recurring failures in the supplied PR
history and review findings. Propose a small regression suite
covering frequent work and high-impact failure modes.

For each case, describe the task, the initial state, the expected
outcome, the relevant policy, and how an independent grader could
verify success. Include negative or clean cases where appropriate.

Do not modify the agent configuration or production code.
Flag ambiguous cases for human review rather than inventing
the expected result.
```

This is a sample natural-language instruction, not a tested automation. Historical material should be authorized for the evaluation environment and stripped of unnecessary sensitive information.

## Three levels of configuration testing

Not every regression check requires a full agent run.

| Level | Purpose | Examples |
|---|---|---|
| Configuration validation | Detect structural and loading problems cheaply. | JSON/YAML schemas, missing files, broken references, invalid setting values. |
| Behavioral probes | Exercise a focused behavior in a small task. | Detect active instructions, select an appropriate workflow, ask for clarification, handle missing tools. |
| End-to-end agent evals | Verify real engineering behavior and outcomes. | Cross-package changes, authorization, review findings, application tests, tool interactions. |

These are proposed practical levels, not a vendor-defined maturity model.

For an instruction file, the levels correspond roughly to: the file exists and is valid; the appropriate instructions are actually available; the agent acts on them correctly in meaningful work. A self-report stating that the agent loaded and understood an instruction is not proof of adherence.

Use the cheapest check capable of detecting the relevant failure. A schema validator or permission check is preferable to a costly LLM evaluation when the property is deterministic. End-to-end evaluations are particularly valuable where the problem emerges from interactions among the model, context, tools, and environment.

## Non-determinism: one successful run is not enough

Unlike a conventional deterministic test, agent behavior can vary between otherwise comparable runs. Reasons include model variability, changing contextual conditions, tool responses, or transient infrastructure problems.

Consider five independent trials of the same API contract case:

| Configuration | Trial 1 | Trial 2 | Trial 3 | Trial 4 | Trial 5 | Successful trials |
|---|---|---|---|---|---|---|
| v1 | Pass | Pass | Pass | Pass | Pass | 5/5 |
| v2 | Pass | Fail | Pass | Fail | Pass | 3/5 |

These numbers are hypothetical. One trial would have missed the difference entirely. The full set suggests that v2 is less consistent, although such a small sample does not establish a precise underlying success probability.

[Anthropic's discussion of non-determinism in agent evaluations](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) distinguishes:

- **pass@1:** Probability of succeeding on a single trial.
- **pass@k:** Probability of at least one successful result across k trials.
- **pass^k:** Probability that all k trials succeed.

Under a simplified independent-trial assumption with a constant success probability p, these correspond to p, 1 − (1 − p)^k, and p^k respectively. Actual trials may not be independent, so these formulas are not a guarantee of reliability.

If it is acceptable to try several proposed solutions and select a valid one, pass@k is meaningful. Where failure itself is costly, or dependable behavior is required without retries, single-run reliability and consistency matter more.

In practice:

- Compare baseline and candidate under the same budgets and equivalent starting conditions, unless changing the budget is itself the experiment.
- Repeat unstable or high-risk cases rather than interpreting a single outcome as definitive.
- Keep infrastructure failures distinct from agent failures, but do not silently discard tool availability problems that form part of the tested behavior.
- Report per-case and per-category results instead of only one overall success rate.
- Do not retry until everything passes and then report the run as if it succeeded on the first attempt.

The appropriate sample size depends on the cost of a run, the size of the change, and the risk of missing a regression. Small suites are good for exposing large behavior changes; detecting subtle differences requires more evidence.

## Representative configuration coverage

Representativeness also applies to the combinations of settings that the organization supports, not only to the selection of tasks.

Suppose the theoretical configuration space contains:

| Parameter | Values |
|---|---:|
| Models | 3 |
| Coding agents | 2 |
| Reasoning effort levels | 3 |
| Permission profiles | 2 |
| Tool sets | 2 |
| Execution environments | 3 |

If all combinations were valid, this would be 3 × 2 × 3 × 2 × 2 × 3 = 216 configurations. Running 30 tasks with three repetitions per configuration would require 19,440 agent executions.

The assumptions are deliberately simplified. Real tool and model combinations can be incompatible, and a team will rarely need to support every possible profile.

Useful alternatives include:

- **Supported configuration profiles:** Explicitly identify the combinations the organization actually supports, such as a local interactive profile and an isolated automated review profile.
- **Risk-based selection:** Prioritize known failure-prone and high-impact combinations.
- **Pairwise testing:** Select combinations so each feasible pair of parameter values appears in at least one test configuration.
- **Higher-order combinatorial testing:** Extend coverage to interactions of three or more parameters when their combined effect matters.

For instance, an agent might handle an API change correctly with either a restricted permission profile or the absence of an MCP server individually, yet fail when both apply. Covering individual values does not necessarily cover their interactions.

The classical testing foundation comes from [NIST's work on combinatorial coverage](https://doi.org/10.1007/s11334-015-0266-2). Covering arrays provide a systematic way to cover interactions without exhaustively enumerating the entire space. Such coverage applies only to the modeled parameters and their selected values, and does not guarantee discovery of every failure. Evidence from conventional software testing should not be assumed to establish identical fault distributions in LLM-based agents.

For a small team, explicitly supporting a few profiles is usually a more sensible initial approach than building a general-purpose combinatorial test platform.

## Making rollout decisions with regression evidence

At organizational scale, shared agent instructions, review skills, and managed settings act like releases of an internal engineering platform. An unsuccessful update can influence many subsequent changes across multiple repositories.

A lightweight release process could be:

1. Record the current approved configuration and its baseline results.
2. Prepare a candidate configuration and state the benefit it is intended to provide.
3. Run structural checks and relevant behavioral probes.
4. Run representative end-to-end cases on the old and new profiles as needed.
5. Compare correctness, critical invariants, review quality, cost, duration and the need for human rework.
6. Approve rollout, revise the candidate, or keep the existing configuration. Preserve a means of returning to the earlier version.

The precise quality gates are an organizational decision, not a universal formula. A critical policy failure should not be offset by improvements on unrelated routine tasks. A small efficiency gain may not justify a degradation in reliability.

Separate hard constraints from optimization objectives. Passing the test that verifies unauthorized access is blocked is a prerequisite; lower token usage, shorter execution time, and fewer unnecessary edits are benefits to optimize within those constraints. Cost comparisons are more useful when they include the cost of validation, retries and corrections rather than merely the price of an inference call.

An agent can help propose cases, execute checks, summarize comparisons, and investigate failures. Humans should own decisions about acceptable risk, supported profiles, grading criteria, trade-offs, and release approval.

## Keeping the suite useful over time

Regression suites are maintained artifacts. As the team changes its workflows, the suite must change with them, but it should not be modified simply to make a candidate configuration look successful.

Useful maintenance practices include:

- Convert meaningful real failures into reproducible cases.
- Refresh outdated fixtures and project conventions.
- Recheck graders when valid alternative solutions are incorrectly rejected.
- Keep a stable core of regression cases for comparisons across versions.
- Reserve some independent or newly sampled tasks to detect overfitting to the known suite.
- Retire obsolete cases deliberately, documenting changes to the requirements and grading logic.
- Distinguish an intended policy change from a regression. If a previously expected behavior is no longer desired, update its criterion explicitly rather than weakening a failing check without explanation.

A public illustration of why evaluation maintenance matters is SWE-bench Verified. [OpenAI's original 2024 release](https://openai.com/index/introducing-swe-bench-verified/) tried to remove ambiguous tasks and problematic tests through expert annotation and standardized environments. In [a February 2026 reassessment](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/), OpenAI concluded that restrictive tests and evidence of training-data exposure had undermined its usefulness for evaluating frontier coding capability. This is OpenAI's reported assessment of that benchmark, not a claim that every public or internal regression suite is invalid. The transferable lesson is to monitor grader quality, contamination, and overfitting rather than treating a trusted suite as permanently reliable.

A public capability benchmark can inform model selection, but it cannot replace an internal suite that checks your own engineering practices and organizational constraints.

## When to keep the approach lightweight

A complete end-to-end suite can be excessive for a personal prompt, a trivial spelling correction, or an experiment with no shared impact. In such cases, version history plus a targeted manual or automated check may be sufficient.

Run broader evaluation when a change has a meaningful blast radius: new model defaults, shared instructions, tools or permissions, review policies, or major harness updates.

For a small team, a reasonable initial approach is:

1. Choose around 8–12 typical and critical cases.
2. Use fixed repository snapshots or isolated fixtures where appropriate.
3. Write clear success criteria and independent checks.
4. Establish a baseline for the currently supported profiles.
5. Evaluate meaningful configuration changes against it.
6. Expand the suite from actual problems rather than inventing exhaustive combinations.

The number is an illustrative practical recommendation, not an industry threshold. Anthropic suggests starting with a few dozen simple cases drawn from real failures; the right amount depends on the system, expected effect size, and cost. There is no need to delay useful targeted checks until a large evaluation platform exists.

Common mistakes include using only easy coding tasks, grading every result with another LLM, relying on the agent's final assertion that it succeeded, comparing different environments without controlling their effects, or assuming a green suite means all untested situations are safe.

## Relationship to organizational adoption

This approach connects several other topics in AI-assisted engineering:

- **Corporate source contracts:** Establish which information should be authoritative.
- **Maintaining corporate context:** Keeps that information usable and current.
- **Evaluating and updating agent configuration:** Establishes how configuration improvements are proposed and assessed.
- **Representative configuration regression suites:** Provide evidence about preservation of expected behavior across selected work and configurations.
- **Quality gates and blast-radius control:** Determine whether and how changes reach the organization.
- **Total cost of accepted changes:** Helps determine whether a change actually improves engineering economics.

The suite is not the whole process of organizational governance. It makes the effects of configuration changes observable enough to support that process.

The central lesson is that if agent configuration determines how software changes are produced, it deserves many of the same engineering disciplines as application code: versioning, testing, independent verification, and controlled rollout. A representative regression suite makes this practical without requiring an exhaustive simulation of every future task.

## Sources and further reading

The following public sources were inspected during the learning session; product documentation was checked on 2026-12-15. All examples and proposed team practices in this note are illustrative unless described as a source's published findings.

- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), 2026. Capability and regression evaluations, graders, repeat trials, task selection and evaluation quality.
- OpenAI, [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices), verified 2026-12-15. Representative datasets, evaluation design and continuous evaluation.
- Richard Kuhn, Raghu Kacker and Yu Lei, [Measuring and Specifying Combinatorial Coverage of Test Input Configurations](https://doi.org/10.1007/s11334-015-0266-2), published 2016, *Innovations in Systems and Software Engineering*, 12, 249–261. Configuration interaction coverage.
- OpenAI, [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md), verified 2026-12-15. Instruction discovery, precedence and verification.
- Anthropic, [How Claude remembers your project](https://code.claude.com/docs/en/memory), verified 2026-12-15. Instructions as context rather than hard enforcement.
- Anthropic, [Settings files and precedence](https://code.claude.com/docs/en/settings), verified 2026-12-15. Configuration scopes, precedence and effective settings.
- OpenAI, [Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/), 2024-08-13. Expert screening of evaluation tasks and tests.
- OpenAI, [Why SWE-bench Verified no longer measures frontier coding capabilities](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/), 2026-02-23. Evaluation limitations, flawed graders and contamination.
