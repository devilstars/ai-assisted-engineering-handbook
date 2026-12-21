---
title: "Evaluating and updating agent configuration"
tags:
  - ai-engineering
  - organizational-adoption
  - agent-configuration
  - evals
  - regression-testing
last_verified: 2026-12-14
---

# Evaluating and updating agent configuration

[Learning roadmap](../../ROADMAP.md)

Evaluating and updating agent configuration is the practice of changing how an AI agent operates based on measurable evidence about its behavior, rather than impressions from individual sessions.

An agent configuration is not simply a collection of good prompts. It is an engineering asset that affects the quality, reliability, safety, and cost of work across a project or organization. As instructions, workflows, models, and tools evolve, we need to know whether the changes actually improve delivery.

This matters even when the application itself has excellent tests. Those tests protect the application; they do not automatically tell us whether a new agent configuration makes correct changes more consistently, reduces unnecessary work, or introduces new risks.

## The problem with reactive instruction changes

Imagine a Symfony API and Nuxt application that share a generated TypeScript SDK. A developer asks an agent to add an optional field to the user profile API and expose it in the frontend.

The agent implements the backend and frontend changes but forgets to update the OpenAPI specification and regenerate the SDK. The developer notices and adds a rule to the repository instructions:

```markdown
Always update the OpenAPI specification and TypeScript SDK
when modifying API endpoints.
```

Later, the agent refactors a controller without changing the public contract and unnecessarily modifies the specification and SDK. The developer adds an exception:

```markdown
Do not update the OpenAPI specification or SDK
when API changes are internal only.
```

Over time, more rules and exceptions accumulate. The configuration becomes longer and harder to understand. Some rules duplicate existing documentation; others conflict or are no longer relevant.

This is a form of **configuration debt**. Configuration drift can also occur when instructions, settings, or documented workflows no longer match the project or the configuration actually in use.

The problem is not that developers learn from agent failures. That feedback is valuable. The problem is changing shared instructions in response to individual symptoms without checking their wider effects.

A reactive loop looks like this:

1. An agent fails at a task.
2. A developer adds an instruction.
3. The next attempt appears to work.
4. Other task types remain untested.
5. A new failure or unnecessary behavior appears.

A more reliable approach turns an observed problem into a testable hypothesis and checks whether the proposed configuration solves it without unacceptable regressions.

## What counts as agent configuration?

In the narrow sense, configuration includes settings and instruction files. For evaluation purposes, it is useful to think more broadly about everything that determines the agent's effective behavior.

| Layer | Examples |
|---|---|
| Model | Model choice and reasoning effort |
| Instructions | AGENTS.md, CLAUDE.md, project and path-specific rules |
| Context | Documentation, specifications, architectural decisions, source-discovery guidance |
| Workflows | Skills, reusable prompts, subagents |
| Tools | MCP servers, command-line tools, API integrations |
| Enforcement | Hooks, permissions, sandbox restrictions, CI quality gates |
| Environment | Agent harness version, dependencies, installed tools, test environment |
| Verification | Tests, review instructions, validation scripts |

These are not all configuration files in the same technical sense. Some are inputs, dependencies, or independent controls. Nevertheless, changing any of them may change the observed behavior or the end-to-end outcome.

Anthropic's [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (January 9, 2026) describes agent evaluation as evaluating the model together with its harness: the software that manages context, tool calls, execution, and results.

This is why comparing models in isolation is not enough. The same model used through different harnesses, in different repositories, or with different permissions and instructions can produce different outcomes.

## Turn a configuration change into a hypothesis

Return to the OpenAPI example. Instead of asking whether a new instruction sounds more precise, state what it should achieve:

> Explicitly distinguishing changes to public API contracts from internal implementation changes should reduce missed OpenAPI and SDK updates without creating unnecessary changes during internal refactoring.

Now compare two configurations.

**Configuration A — baseline:** The configuration currently used by the team.

```markdown
Follow existing API and SDK conventions.
```

**Configuration B — candidate:** The proposed change.

```markdown
When changing a backend endpoint, determine whether
the public API contract changes.

If the contract changes:
- Update the OpenAPI specification.
- Regenerate the SDK using the existing workflow.
- Verify affected frontend consumers.

Do not modify the OpenAPI specification or SDK
for internal changes that preserve the public contract.
```

These instructions assume a project where the specification and SDK are maintained through such a workflow. In a contract-first project, the correct order might be different. The instruction must reflect the actual source of truth and generation process.

Evaluate both configurations on tasks that should trigger the new behavior and tasks that should not.

| Task | Expected behavior |
|---|---|
| Add a public response field | Update the API contract and SDK as appropriate |
| Change the type of a public field | Identify compatibility implications and follow the contract workflow |
| Introduce a new endpoint | Update the contract and SDK |
| Refactor an internal service | Preserve the public contract; avoid unrelated SDK changes |
| Optimize a SQL query | Do not change the public contract unnecessarily |
| Fix a frontend component | Avoid unrelated backend changes |

The negative cases matter as much as the positive ones. Testing only tasks where a new rule is supposed to apply can hide new false positives and unnecessary work.

## Agent evals versus ordinary software tests

An **evaluation**, usually shortened to **eval**, is a structured way to measure the performance of an AI system on a task or collection of tasks.

An ordinary software test might verify that a Symfony endpoint returns the expected timezone field. An agent eval checks whether, starting from a task description and a specific repository state, the agent can produce a correct change that satisfies the relevant engineering constraints.

An illustrative evaluation case might look like this:

```yaml
task: Add timezone to the user profile API

expected:
  - API returns the new field
  - Existing tests pass
  - OpenAPI matches the implementation
  - SDK is regenerated
  - Frontend type checking passes
  - Unrelated API contracts remain unchanged
```

This is a conceptual description, not a supported configuration schema for a particular evaluation framework.

| Aspect | Software test | Agent eval |
|---|---|---|
| Subject | Application implementation | Agent performing engineering work |
| Input | Implementation and test data | Task, repository snapshot, configuration |
| Output | Observed application behavior | Generated changes, actions, resulting state |
| Repeatability | Ideally deterministic | Often varies between attempts |
| Primary purpose | Protect functionality | Measure reliability and quality of the delivery process |

Software tests are often the strongest components of agent evals, not an alternative to them. For coding tasks, use executable checks wherever practical: PHPUnit, Vitest, static analysis, type checking, contract comparisons, or architectural tests.

### Evaluation terminology

- **Task:** One test scenario with defined inputs and expected results.
- **Trial:** One attempt by an agent to execute a task.
- **Grader:** A mechanism that evaluates one or more success criteria.
- **Eval suite:** A collection of tasks and graders.
- **Outcome:** The actual state produced by the agent, such as a working patch or updated API contract.
- **Transcript or trace:** The recorded interaction, including observable tool calls, messages, and intermediate results.
- **Evaluation harness:** The process or software that sets up tasks, runs agents, collects evidence, and scores the outcomes. It need not be a sophisticated platform.

These distinctions follow the terminology in [Anthropic's engineering guide](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).

### Evaluate the outcome, not the agent's confidence

If an agent reports that it regenerated the SDK and verified the frontend, inspect the actual SDK changes and run or confirm the relevant checks. Its summary is not independent proof.

Outcome checks are usually preferable to forcing a specific sequence of commands. Different legitimate implementations can produce the same correct result.

The trace is useful when the process itself matters. For example, an agent might deliver a correct patch while attempting to contact a forbidden external service. That is still a trust-boundary failure, regardless of the quality of the patch. Trace visibility is limited to what the tools and logs actually expose; it is not access to the model's hidden reasoning.

### Choose appropriate graders

Use deterministic graders for objective conditions: whether tests pass, generated artifacts are consistent, prohibited dependencies are absent, or an external action was blocked.

Human review or a model-based grader can assess less easily automated properties, such as unnecessary complexity, clarity, or the relevance of code review findings. Model-based grading should use explicit criteria and be calibrated against human judgments. It should not be treated as infallible or as a replacement for independently verifiable checks.

A failed critical invariant should not disappear inside an otherwise favorable aggregate quality score.

## Compare configurations under controlled conditions

Because agent behavior varies, a single successful attempt after adding a rule is not enough to establish that the rule caused the improvement.

Where possible, keep these conditions fixed between baseline and candidate:

- Starting Git commit and clean workspace state.
- Task description and available task-specific context.
- Model and reasoning effort.
- Agent harness version.
- Tools, permissions, dependencies, and test environment.
- Success criteria and grading process.

Change only the configuration under evaluation. If the intended experiment changes the model or harness, keep other factors fixed instead. Start independent sessions to avoid carrying lessons from one configuration into another. Record versions and settings where available; hosted models and services may change outside the team's control.

Consider this fictional comparison on ten representative tasks:

| Task group | Baseline A | Candidate B |
|---|---:|---:|
| Public API changes | 3/5 | 5/5 |
| Internal changes | 3/5 | 3/5 |
| Total successful tasks | 6/10 | 8/10 |

The candidate looks promising, but these numbers are illustrative, not experimental findings. Even if this were a real run, a small sample with one attempt per task would provide limited evidence. The identical totals for internal changes could also hide individual regressions if different tasks passed.

Review results per task and failure type, and repeat trials where variability or risk makes it worthwhile.

Anthropic distinguishes **capability evals**, which measure whether an agent can perform challenging tasks, from **regression evals**, which check whether previously reliable behavior has been preserved. It also distinguishes success on the first attempt from the probability of succeeding at least once across several attempts or succeeding consistently across all attempts. See [Demystifying evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents).

For an everyday coding agent, the first-attempt success rate and reliability across repeated work may matter considerably more than whether an agent can eventually succeed given unlimited retries.

The detailed design and maintenance of a representative regression suite is a separate curriculum topic. For now, the essential point is to include ordinary tasks, known failures, and unaffected scenarios rather than testing only the motivating example.

## What research says about repository instruction files

Vendor documentation describes how to configure agents, but the availability of a feature does not establish that enabling it improves every project.

Two studies inspected during this learning session provide useful, qualified empirical evidence.

### Task resolution and additional work

Gloaguen et al., [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988), first published February 12, 2026 ([full text, version 1](https://arxiv.org/html/2602.11988v1)), compared coding agents operating without repository context files, with LLM-generated context files, and with existing developer-written files.

In the first version's reported experiments:

- LLM-generated files produced no consistent task-resolution improvement.
- Developer-written files offered a small improvement in the tested aggregate results.
- Automatically generated files raised average inference costs by approximately 20–23% on the two evaluated datasets.
- Agents followed many of the provided instructions and performed more exploration and testing.

The researchers also found that generated context files became more useful when other repository documentation was removed. Redundant information is therefore one plausible explanation for their limited benefit in normally documented repositories.

The study was heavily focused on Python and task-resolution success. It did not establish the effect on every aspect of security, maintainability, or proprietary project knowledge. The results are tied to the tasks, agent configurations, and study version examined.

### Runtime and output-token consumption

Lulla et al., [On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents](https://arxiv.org/abs/2601.20404), published January 28, 2026 ([full text, version 1](https://arxiv.org/html/2601.20404v1)), evaluated Codex on 124 small PR-derived tasks across 10 repositories.

| Median metric | Without AGENTS.md | With AGENTS.md | Reduction |
|---|---:|---:|---:|
| Runtime | 98.57 s | 70.34 s | 28.64% |
| Output tokens | 2,925 | 2,440 | 16.58% |

These are actual reported study results, unlike the illustrative comparisons elsewhere in this note. They concern runtime and output tokens, not necessarily total billed inference cost.

The study did not provide comprehensive functional correctness evaluation for all generated patches. A manual sanity check of a subset established that the outputs were non-trivial and relevant, but that is not proof of equivalent correctness.

### Practical interpretation

The studies address different populations, configurations, and measurements. They do not prove that AGENTS.md is universally harmful or universally beneficial.

A long, automatically generated repository overview can duplicate existing context and encourage work that does not help the task. Concise guidance about undocumented project invariants, unusual tooling, and architectural decisions may be much more valuable, especially in a private codebase.

The sensible engineering response is to evaluate the actual instructions on representative work and measure both outcomes and costs. Do not equate more instructions, more exploration, or greater instruction adherence with better engineering results.

## Diagnose the failure before changing the configuration

It is common to add instructions whenever an agent makes a mistake. That can be an effective way to capture useful guidance, but it does not address every failure mechanism.

| Likely cause | Candidate response |
|---|---|
| Unknown project-specific architectural rule | Add concise project or path-specific guidance |
| Relevant documentation was not discovered | Improve context discovery and references |
| Documentation or specification was wrong | Correct the authoritative source |
| Unfamiliar multi-step procedure | Create or revise a skill |
| Mandatory verification was forgotten | Add an appropriate hook or CI gate |
| Required command or service was unavailable | Fix the tools or environment |
| Task exceeded the agent's capabilities | Decompose the work, adjust the model or effort |
| Acceptance criteria were ambiguous | Clarify requirements or improve the specification |
| Unauthorized action was attempted | Enforce permissions and trust boundaries |
| Isolated random failure | Investigate; a persistent configuration change may be unnecessary |

First check whether the intended guidance was actually loaded. A rule cannot reliably influence an agent if it is in an undiscovered file, the wrong profile, or an unexpected project scope.

The official [Codex AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md) explains how Codex discovers global and project guidance, including overrides and directory scope. The [Claude Code steering guide](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more) (June 18, 2026) explains the different loading behavior, context costs, and authority of Claude Code instructions, rules, skills, hooks, and other customization mechanisms. Exact behavior depends on the tool and version, so inspect the effective configuration before concluding that a prompt needs rewriting.

### A soft instruction is not an enforced invariant

Suppose a Nuxt application requires all network access to go through a shared SDK. Agents repeatedly add direct HTTP calls inside Vue components.

A project instruction can communicate the desired design:

```markdown
Access application APIs through the shared SDK.
Do not introduce direct HTTP calls in Vue components.
```

This helps the model choose the right implementation. But if it is a genuine architectural invariant, a suitable architectural test or static-analysis restriction should also detect violations.

The instruction guides behavior; the deterministic check protects the boundary. The two mechanisms complement each other.

Likewise, an instruction telling an agent not to access production credentials is not a security boundary. Restrict its actual access. Hooks can enforce particular lifecycle checks where they cover the relevant operations, while sandbox and permission policies limit capabilities. Do not assume that every hook provides complete isolation.

Anthropic explicitly discusses this distinction between prompted behavior and enforced restrictions in its [steering guide](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more).

## A configuration improvement loop

Treat shared configuration changes much like changes to an internal software product.

1. **Observe:** Identify a recurring failure, expensive behavior, or opportunity for improvement.
2. **Diagnose:** Determine the likely cause and the appropriate layer to change.
3. **Define a hypothesis:** State the desired improvement and what should remain unchanged.
4. **Prepare a candidate:** Make a minimal, targeted configuration change. Removing or narrowing an existing instruction is also a valid change.
5. **Evaluate:** Compare the baseline and candidate on appropriate tasks, using independent evidence.
6. **Accept, reject, or revise:** Consider reliability, regressions, cost, security, and human workload.
7. **Monitor:** Check the effect in real work and retain the ability to revert a harmful change.

This is a practical synthesis consistent with [OpenAI's evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices): define objectives, collect representative cases, establish metrics, evaluate alternatives, and continue evaluation as the system changes.

For common configuration problems, an optional starting point is simply a few saved tasks, separate Git worktrees based on the same commit, and existing project tests. No dedicated platform is required.

### Example delegation to an agent

An agent can help investigate failures without being allowed to decide the policies governing itself:

```text
Analyze these failed tasks and their recorded outcomes.
Identify recurring failure patterns and likely root causes.

Check whether the current instructions and project documentation
already address those patterns. Distinguish missing guidance from
guidance that was unavailable, ignored, or incorrect.

Propose a minimal configuration change, if justified.
Specify the expected improvement and the unaffected scenarios
we should check for regressions.

Compare the baseline and candidate on the supplied test tasks.
Report the actual checks, unsuccessful attempts, and costs.
Do not modify the shared configuration until the proposal is approved.
```

The agent can prepare a change, collect evidence, and draft regression cases. A human remains responsible for interpreting results, approving policy changes, determining acceptable risk, and governing the final configuration.

## Applying evaluation to automated AI code review

Consider a Claude-based GitHub review pipeline that assigns risk scores and informs merge decisions. Suppose reviews frequently underestimate changes to shared Vue components used by several applications.

A proposed addition to the review instructions might be:

```markdown
When reviewing shared UI components, consider the impact
on all consuming applications, including public props,
emitted events, accessibility, and existing usage patterns.
```

The important question is not whether this sounds like a good rule. It is whether the rule improves the merge decisions made by the pipeline.

Use a set of historical PRs with the original code and diff, plus independently assessed known defects or acceptable changes. Restrict the agent to information that would have been available at review time rather than leaking subsequent fixes or human findings into its input.

An illustrative comparison on 30 PRs:

| Metric | Baseline A | Candidate B |
|---|---:|---:|
| Known defective PRs correctly identified | 7/10 | 9/10 |
| Safe PRs incorrectly blocked | 2/20 | 7/20 |
| Median review time | 2.5 min | 3.4 min |

The new configuration catches more defective changes but generates many more false blocks. These are hypothetical numbers, not results from an actual review pipeline.

Candidate B is not automatically better. A stricter review may be justified for authorization, privacy, or public compatibility failures. It may be counterproductive for low-risk stylistic concerns.

Aggregate scores can mask these differences. Examine missed important findings, false positives and false blocks, severity, reviewer time, developer rework, and downstream escaped defects. If measuring trust in a risk-scoring pipeline, distinguish whether its scores correlate with independently verified problems from whether they merely agree with another LLM's opinion.

A historical PR being merged does not by itself prove it was safe. A later absence of reported defects is also not a complete ground truth. Human assessment, tests, and known incidents can provide stronger evidence, although none guarantees exhaustive correctness.

This connects directly to the **total cost of accepted changes**: the target is good delivery outcomes at an acceptable total cost, not the highest possible review severity or the largest number of findings.

## Maintenance, ownership, and proportionality

A shared agent configuration should be versioned and reviewable. Treat changes to instructions, skills, review prompts, permissions, and default models as changes with a potentially broad blast radius.

For significant changes, retain the previous configuration, record the reason for the change and its evaluation results, and introduce the candidate to a limited scope before treating it as the team default. Define what evidence would justify reverting it. Detailed bounded rollout methodology is a separate curriculum topic.

Keep always-loaded guidance concise, relevant, and consistent with authoritative documentation. Move specialized procedures to skills or narrower project guidance when appropriate. Remove obsolete or redundant rules rather than continually adding exceptions.

Not every edit merits a formal experiment. Match the evaluation effort to the scope, uncertainty, and consequences of the change.

| Configuration change | Reasonable verification |
|---|---|
| Fix a wrong documentation path | Verify the destination is correct and accessible |
| Correct a test command | Execute the command in the intended environment |
| Add a local naming convention | Run a few targeted cases |
| Change a shared review prompt | Replay representative historical PRs |
| Change the team's model default | Compare important task classes and delivery costs |
| Change permissions | Independently test relevant allow/deny and trust-boundary behavior |
| Replace a shared agent workflow | Broader regression evaluation and a limited rollout |

This is engineering guidance, not a universally prescribed process. An isolated personal workflow can rely on occasional manual comparisons. High-impact organization-wide changes or security-sensitive capabilities need more rigorous verification.

## Common mistakes

- Testing only the example that motivated the new rule.
- Assuming one successful run proves causation.
- Changing instructions, models, tools, and graders simultaneously, then attributing the result to one factor.
- Rewarding an agent for following a particular procedure when a different procedure achieves the correct outcome safely.
- Trusting agent summaries instead of inspecting resulting state.
- Letting the agent weaken the evaluation tests or change its own authority to make a task pass.
- Treating model-based judgment as independent ground truth.
- Optimizing token usage without checking correctness, or maximizing detection without considering false positives and rework.
- Accumulating redundant instructions without periodically reevaluating their value.
- Using instructions where a deterministic guardrail is necessary.

## Relationship to other engineering practices

- **Feedback loops before model selection:** Observe and improve the system before assuming a different model is the answer.
- **Four-layer steering architecture and progressive disclosure:** Diagnose which layer should contain an instruction and when it needs to be loaded.
- **Invariants and architectural tests:** Preserve non-negotiable behavior and enforce it independently where possible.
- **Version Every Thing and reproducibility units:** Record the inputs and configuration needed to compare experiments.
- **Corporate context and corporate source contracts:** Keep authoritative knowledge accurate and discoverable instead of duplicating it in prompts.
- **Total cost of accepted changes:** Consider verification, review, retries, human rework, and risk alongside AI usage.
- **Representative regression suites, model selection by validated task class, and bounded rollout:** Natural follow-on topics for scaling configuration evaluation across a team.

The central lesson is that configuration quality is demonstrated through observed behavior. More instructions are not inherently better, fixing a local failure does not guarantee a global improvement, and some problems require changes to the execution environment or engineering controls rather than more prompting.

## Sources and further reading

Sources were inspected on December 14, 2026. All example configurations and comparison scenarios in this note are illustrative unless explicitly identified as published research results.

- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents), January 9, 2026. Evaluation terminology, graders, capability and regression evals, and repeated trials.
- OpenAI, [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices), verified December 14, 2026. Task-specific evaluations, comparison, and continuous evaluation.
- OpenAI, [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), verified December 14, 2026. Codex instruction discovery and effective configuration.
- Anthropic, [Steering Claude Code: when to use CLAUDE.md, skills, hooks, and subagents](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more), June 18, 2026. Choosing an instruction or enforcement mechanism.
- Anthropic, [Claude Code power user tips](https://support.claude.com/en/articles/14554000-claude-code-power-user-tips), verified December 14, 2026. Practical instruction maintenance and verification guidance.
- Gloaguen et al., [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988), February 12, 2026, [version 1 full text](https://arxiv.org/html/2602.11988v1). Comparative evidence on context files, task resolution, and inference costs.
- Lulla et al., [On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents](https://arxiv.org/abs/2601.20404), January 28, 2026, [version 1 full text](https://arxiv.org/html/2601.20404v1). Paired Codex experiments on execution time and token consumption.
