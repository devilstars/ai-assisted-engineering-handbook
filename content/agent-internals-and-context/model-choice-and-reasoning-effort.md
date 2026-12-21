---
title: "Model choice and reasoning effort"
tags:
  - ai-engineering
  - coding-agents
  - reasoning
  - model-selection
  - cost-optimization
last_verified: 2026-11-29
---

# Model choice and reasoning effort

[Learning roadmap](../../ROADMAP.md)

Model choice is the decision about which AI model should perform a task. Reasoning effort is a setting that influences how much computational work that model puts into solving it. Together, they let us balance correctness, speed, cost and the amount of human intervention required when working with coding agents such as Codex and Claude Code.

The goal is not to use the most powerful available model for everything. It is to use enough capability to produce a trustworthy result without wasting resources on work that does not need them.

## The mental model

Consider two tasks in a Symfony API:

**Task A:** Add a nullable `description` field to `LibraryItem`. Update the migration, API schema and existing tests.

**Task B:** Investigate why concurrent requests occasionally create duplicate `LibraryItem` records despite application-level validation. Identify the root cause and propose a backward-compatible fix.

Both tasks might change only a few files. However, their reasoning requirements are different. In the first case, the solution is largely known: the agent must understand the existing conventions and follow them. In the second, the agent must explore competing explanations, understand transaction boundaries, examine database constraints and potentially reproduce a race condition.

Using the strongest model at maximum effort for both tasks may waste resources on the first. Using a cheap model at minimum effort for both may produce a superficial fix for the second.

There are two separate controls:

| Control | What it changes |
|---|---|
| Model choice | The underlying model's capabilities, including its ability to understand code, follow instructions, make decisions and use tools. |
| Reasoning effort | How much work the selected model is encouraged or permitted to devote to reasoning and, depending on the implementation, verification and tool use. |

A stronger model at low effort is not necessarily better than a cheaper model at high effort. Nor is the reverse necessarily true. The relationship depends on the task, model and agent environment.

## What reasoning effort actually does

**Test-time compute** (also called inference-time compute) means computation performed while solving a task, after the model has been trained. Increasing reasoning effort does not retrain the model, add parameters or automatically give it new knowledge. It changes how much computation the model can devote to the problem.

OpenAI describes reasoning models in terms of internal reasoning tokens that support planning, considering alternatives and using tools. Anthropic's effort control also affects activities such as tool calls and self-verification. Neither control should be understood as an exact, portable token budget. Models may adapt their thinking to the problem even within a selected effort level. See the [OpenAI reasoning guide](https://developers.openai.com/api/docs/guides/reasoning) and [Anthropic effort documentation](https://platform.claude.com/docs/en/build-with-claude/effort).

For the duplicate-record example, imagine two possible outcomes:

| Shallow investigation | More thorough investigation |
|---|---|
| Inspect the application validator. | Inspect the validator and persistence path. |
| Add another existence check. | Examine how two requests can pass the check concurrently. |
| Run ordinary sequential tests. | Check transaction behavior, database constraints and concurrent execution. |
| The race condition may remain. | Propose an appropriate database invariant and error-handling behavior, with a regression test. |

This is an illustrative scenario, not an experiment demonstrating what a particular model will do at a particular effort. A lower-effort agent could find the correct answer immediately, and a higher-effort agent could still get it wrong.

The important point is that reasoning effort is not the amount of code written, the number of files changed or the length of the final explanation. More investigation can lead to a smaller, better-targeted diff.

### Internal and external test-time compute

Internal test-time compute is additional computation within model inference. External test-time compute is work orchestrated around the model, such as generating alternative patches, executing tests, retrying failures or comparing independently produced solutions.

Increasing a model's effort is primarily an internal control, although it can influence external actions taken by an agent. Running three independent agents and selecting a verified patch is an external strategy. These approaches can complement each other, but they are not equivalent. More effort in one session does not automatically provide independent review.

### What the original research established

[Snell et al., Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters](https://arxiv.org/abs/2408.03314) (2024, presented at ICLR 2025) found that the effectiveness of additional inference computation depends on problem difficulty. Under particular conditions in mathematical problem solving, their smaller model could outperform a model with roughly fourteen times as many parameters. This is evidence for adaptive allocation of compute, not a direct comparison of modern coding agents.

[Ma et al., Thinking Longer, Not Larger](https://arxiv.org/abs/2503.23803) (March 31, 2025; revised April 8) explored this idea in software engineering using SWE-bench Verified. Their approach combined trained reasoning behavior with externally guided search and execution-based verification. It supports the value of additional computation in coding workflows, but is not an experiment that simply changes a commercial model's effort setting. Modern measurements below are more useful for choosing today's agent configurations.

## Modern evidence: effort, accuracy and cost

The following results are a November 2026 snapshot, not permanent rankings. The benchmark harness, model version, task distribution and success criteria matter. No benchmark was run on our own projects during this learning session.

### Claude Opus 5.5: diminishing returns

Anthropic reports these measurements on its SWE-bench Pro subset in its [cost and intelligence guide](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence):

| Effort | Tasks solved | Cost per attempted task | Gain over previous level |
|---|---:|---:|---:|
| Low | 87.4% | $0.11 | — |
| Medium | 92.8% | $0.21 | +5.4 percentage points |
| High | 95.3% | $0.29 | +2.5 percentage points |
| Extra high (`xhigh`) | 96.7% | $0.74 | +1.4 percentage points |

The successive cost increases, calculated from the rounded published prices, are approximately 91%, 38% and 155%. Extra high produces the best observed score here, but its marginal improvement is expensive. This is an example of **diminishing returns**: additional resources can produce smaller improvements as we move up the curve.

The results come from the vendor's subset, not the public leaderboard, and the extra-high measurement is based on a single run. They should not be treated as precise predictions of success or cost in a Symfony or Nuxt repository.

### Code review: more reasoning helps, but does not guarantee correctness

[Shen, Zhang and Wang, How Much Effort Does an AI Code Reviewer Need?](https://arxiv.org/abs/2611.33639) (November 25, 2026, v1) studied 90 agent-generated Django patches that passed the original benchmark tests; 55 failed stronger tests. Reviewers were evaluated across three effort levels.

The following table derives the percentage of wrong patches **not accepted** from Table 3 of the [paper](https://arxiv.org/html/2611.33639v1). Each cell also includes the average cost per review.

| Model | Low | Medium | High |
|---|---:|---:|---:|
| Opus 5.5 | 33% / $0.0441 | 53% / $0.0946 | 55% / $0.1202 |
| Sonnet 5.5 | 35% / $0.0232 | 40% / $0.0272 | 51% / $0.0470 |
| Haiku 5.5 | 22% / $0.0023 | 36% / $0.0037 | 49% / $0.0078 |

Notice that Opus Medium was close to Opus High. Haiku High was relatively close to Opus Medium at about one-twelfth the cost. Sonnet and Haiku benefited from higher effort in this sample.

An important distinction: non-acceptance is not necessarily successful defect identification. Malformed verdicts count as non-acceptances in this measure. The study also examines false alarms and whether reviewers identified actual defects. Even Opus High accepted 25 of the 55 wrong patches, approximately 45%.

This is a recent preprint with a limited Django sample; the Opus analysis was preregistered, whereas the Sonnet and Haiku analyses were exploratory. Some stronger tests may also be overly restrictive. The result suggests useful configurations to investigate, but it does not establish that cheap reviewers can replace more capable ones or human review in production.

### GPT-6.2: model substitution

In its [November 17, 2026 GPT-6.2 announcement](https://openai.com/index/introducing-gpt-6-2-astra-sol/), OpenAI reports that Sol at maximum effort came within 0.5 points of Astra at maximum effort on Cognition's FrontierCode 2.0 benchmark, for about one-fifth the cost. The benchmark evaluates whether changes are ready to merge into real codebases.

This is an example of **model substitution**: a less expensive model may be sufficiently capable for a workload, even if another model is stronger overall. The comparison is vendor-reported, and both models used maximum effort; it does not establish whether Sol High beats Astra Medium, or vice versa.

OpenAI's [API deployment checklist](https://developers.openai.com/api/docs/guides/deployment-checklist) suggests Sol Medium as a starting configuration for most API workflows. Its Codex documentation also positions Sol for ordinary coding and Astra for difficult debugging. Treat these as starting recommendations, not guarantees.

## How to classify engineering tasks

The number of files is a poor proxy for reasoning difficulty. Renaming a component across 100 imports can be relatively mechanical. Changing one authorization check can require careful analysis of an entire permission model.

A useful practical framework is to consider four dimensions. This is an engineering heuristic, not a formal industry standard.

| Dimension | Question to ask |
|---|---|
| Uncertainty | Is the solution already known, or must the agent discover it? |
| Coupling | How many other behaviors and contracts might this change affect? |
| Risk | What happens if the agent makes a mistake? |
| Verifiability | Can we reliably distinguish a correct result from a plausible-looking failure? |

High uncertainty and coupling generally justify deeper investigation. High risk calls for stronger verification as well as careful reasoning. Easy verification makes it safer to start cheaply and escalate. Poor verification makes that strategy less reliable.

For example, an authorization change in a Symfony Voter may need cross-tenant integration tests even if the patch is trivial. A high-effort model does not remove that need.

### Suggested starting levels

| Task | Starting effort |
|---|---|
| Rename a component and update imports | Low |
| Implement a CRUD endpoint using an established pattern | Medium |
| Add a component to a shared UI library | Medium |
| Implement a clear, agreed specification | Medium |
| Investigate intermittent Nuxt hydration failures | High |
| Diagnose occasional data loss | High or higher |
| Design a legacy API migration | High |
| Review multi-tenant authorization for security issues | High or higher, plus independent verification |

These suggestions are deliberately model-independent. Actual levels are calibrated differently across models and providers. Start with a balanced capable model, then adjust using evidence from your repository. Low is not automatically inadequate, and high is not automatically necessary for every important task.

## Model routing and escalation

**Model routing** means selecting a model and effort configuration according to the type of work. It can be as simple as manually switching models in a coding agent. There is no requirement to build an automated routing system.

A practical approach is to use a balanced model for ordinary implementation, a cheaper configuration for mechanical changes with strong checks, and a frontier model when difficult investigation or expensive rework justifies it.

Consider a new feature spanning a Symfony backend, OpenAPI contract, SDK, Nuxt frontend and shared UI library:

| Stage | Suggested effort | Why |
|---|---|---|
| Inspect requirements and resolve inconsistencies | High | The problem may not yet be well defined. |
| Design the API contract | High | Mistakes propagate across layers. |
| Implement the agreed backend specification | Medium | Main design decisions are settled. |
| Update the SDK from OpenAPI | Low if mechanical; Medium otherwise | Generation or well-defined mappings can be easy to verify. |
| Implement frontend behavior | Medium | Requirements and contracts should already be clear. |
| Review cross-layer behavior | High | Interactions between layers can hide defects. |

A single feature does not need the same configuration from start to finish. Human decisions about requirements and trade-offs should remain explicit, while the agent can handle implementation and evidence gathering.

### Adaptive reasoning: start lower, escalate on failure

Anthropic reconstructed retry policies from individual Opus 5.5 runs on the same SWE-bench Pro subset:

| Policy | Tasks solved | Average cost per original task |
|---|---:|---:|
| Always High | 95.3% | $0.29 |
| Medium, retry failures at High | About 97% | $0.24 |
| Low, retry failures at High | About 97% | $0.17 |

[Source: Anthropic, Re-run failures at higher effort](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence). These are retrospective estimates from benchmark runs, including the initial failed attempts, rather than measurements of a deployed production router. Much of the small improvement in success comes from the second attempt itself, not from changing effort.

Two conditions are essential: you need a trustworthy failure signal, and you must accept additional latency on tasks that require a retry. If tests miss a regression, the system may incorrectly accept the cheap first attempt. If the task is risky or very difficult to verify, starting with greater capability and arranging independent verification may be preferable.

### Should I raise effort or switch models?

There is no universal answer, but the failure mode is a good guide.

- Raise effort when the model understands the code but stops at the first plausible explanation, neglects relevant edge cases or does not investigate deeply enough.
- Try a stronger model when the current one repeatedly fails to understand architecture, follow constraints or integrate evidence despite sufficient context and effort.
- Fix the inputs when the specification, repository access or reproduction steps are missing. Neither model substitution nor higher effort is a reliable substitute for them.
- Try an independent session when the agent has become attached to a failed approach. Preserve the verified facts and inspect the previous diff rather than blindly continuing from a faulty patch.

An escalation should be purposeful. For the duplicate-record issue, rather than just asking the agent to try harder, a useful follow-up is:

> The existing fix adds another application-level check, but concurrent requests can still pass that check. Investigate the transaction boundaries and database invariants. Show how the failure can occur, propose a compatible fix, and explain how to verify it before changing code.

This gives the agent a concrete direction without dictating implementation details prematurely. Increase effort if deeper reasoning is needed, or change the model if repeated investigation shows a capability problem.

## Better specifications can reduce reasoning requirements

Compare these two requests:

> Implement support for archiving library items.

And:

> Implement library item archiving according to the existing specification. Follow the existing authorization and soft-deletion conventions. Preserve API compatibility. Add integration tests covering the visibility of archived items and cross-tenant access.

The second request reduces uncertainty. Instead of inventing business rules, the agent can focus on applying existing ones correctly. This is one reason specification-driven development, useful repository instructions (such as `AGENTS.md` in Codex), established patterns and reliable tests can make more economical model configurations viable.

A specification should communicate intended behavior, constraints and acceptance criteria. It does not need to prescribe every variable, class or implementation file. Unnecessary implementation instructions can constrain the agent without improving correctness.

Higher effort cannot guarantee that an incorrect specification will be challenged. The human remains responsible for the requirements and for judging whether the delivered behavior is acceptable.

## When higher effort will not solve the problem

| Problem | Better intervention |
|---|---|
| The agent cannot read a necessary file | Provide the relevant context or permitted access. |
| Business rules are unspecified | Resolve the requirements or ask for explicit assumptions. |
| A bug cannot be reproduced | Supply a reproducible environment or diagnostic evidence. |
| The agent uses obsolete documentation | Provide current, authoritative references. |
| Tests omit the relevant behavior | Improve the verification strategy. |
| The session has accumulated wrong assumptions | Correct the context or start an independent session. |

Higher effort may help the agent discover these blockers, but cannot magically remove them. It may also increase unnecessary exploration, repeated checks, latency and token consumption. Use effort to solve reasoning problems, not as a general-purpose response to every failure.

## Practical configuration in Codex and Claude Code

The available controls below were checked against official documentation on November 29, 2026. Model availability and effort levels depend on the client, installed version, account, provider and organizational policies.

### Codex

In the interactive CLI, use the model picker:

```text
/model
```

Choose the model and its available effort level. A persistent configuration example is:

```toml
model_reasoning_effort = "medium"
```

This is the documented configuration key; it does not guarantee that every model supports every possible value. See [Codex models](https://learn.chatgpt.com/docs/models?surface=cli) and the [configuration reference](https://developers.openai.com/codex/config-reference/).

For everyday development, GPT-6.2 Sol Medium is a reasonable initial candidate. Try higher effort or Astra for difficult investigation. The [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) also gives medium as a general-purpose starting point and reserves deeper effort for harder tasks; its guidance originated with earlier Codex models.

### Claude Code

In an interactive session, model and effort can be selected separately:

```text
/model opus
/effort medium
```

For a more difficult next task:

```text
/effort high
```

The new effort applies by the next message; it need not change an in-progress turn immediately. Explicit selections may also persist for later sessions, subject to settings precedence. See [Claude Code model configuration](https://code.claude.com/docs/en/model-config).

The Claude family currently includes Haiku (economical), Sonnet (balanced), Opus (advanced agentic work) and Fable (frontier workloads). Those are useful descriptions of positioning, not guarantees of relative performance for every task.

A subtle but important distinction: Claude Code and the Claude API can have different defaults. For example, the documentation checked on November 29 lists Medium in Claude Code for Sonnet 5.5, while the Messages API defaults to High for that model. Opus 5.5 defaults to Medium in both. Check the client you actually use rather than copying settings from another product or model generation.

### What the effort labels mean in practice

Low generally favors speed and economy; Medium is often a balanced choice; High is a candidate for investigation and difficult decisions. Extra high (`xhigh`) and maximum (`max`), where supported, are options to evaluate for the hardest tasks, not sensible universal defaults. Some clients expose additional levels or modes. A label is not a standardized measurement: High on one model is not necessarily the same computational work as High on another.

## Evaluate cost per successful task, not cost per token

A cheap model that needs multiple attempts may cost more in total than a more capable model that finishes correctly in one. Conversely, a model that spends many tokens investigating a straightforward rename can be unnecessarily expensive.

For a batch of comparable tasks, a useful API cost metric is:

```text
Cost per successful task = total cost of all attempts / number of accepted, verified tasks
```

Include retries and, where relevant, review and verification expenses. Keep the definition of success consistent. For subscription-based tools, the actual dollar amounts in API benchmarks do not directly translate into subscription costs. Measure available usage consumption, elapsed time and human rework instead, or use the API cost data as a relative reference rather than a billing prediction.

For team adoption, a small optional evaluation is more useful than relying on a leaderboard alone:

1. Select a handful of representative tasks: a routine change, an ambiguous bug, a cross-layer feature and a review.
2. Compare two or three plausible model/effort combinations using equivalent starting code, instructions, tool access and acceptance criteria. Use separate clean sessions for fair comparisons.
3. Record test outcomes, meaningful review findings, elapsed time, usage and manual interventions. Repeat selected tasks if possible, because results vary between runs.
4. Choose the configuration that meets the required reliability at acceptable cost. Keep a stronger option available for escalation.

Do not use the same agent's claim of completion as the sole success criterion. Inspect diffs, run appropriate tests and verify risky behavior independently. In code review, pay attention to missed bugs and false alarms, not merely the number of comments.

This is an optional calibration exercise, not a required lab. No additional application or infrastructure is necessary.

## Takeaways

- Model capability and reasoning effort are distinct controls, and their relative effectiveness must be evaluated on the task at hand.
- Task uncertainty, coupling, risk and verifiability are more informative than diff size.
- Additional reasoning can improve outcomes, but often has diminishing returns and cannot guarantee correctness.
- Lower-cost models and adaptive escalation can save resources when verification is reliable. High-risk or poorly verifiable tasks deserve a more conservative starting configuration and independent checks.
- Good specifications and useful project context reduce avoidable reasoning work.
- The relevant outcome is trustworthy completed engineering work, not the highest benchmark score or cheapest token price.

## Sources / Further reading

Product documentation is dynamic. The following links were checked or revisited on November 29, 2026. Benchmark claims above refer to the named model versions and measurements, not future releases.

- OpenAI, [Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) — reasoning tokens, effort and model-dependent settings.
- OpenAI, [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) — practical effort guidance; originally written for earlier Codex models.
- OpenAI, [Codex Configuration Reference](https://developers.openai.com/codex/config-reference/) and [Models in Codex](https://learn.chatgpt.com/docs/models?surface=cli) — current selection and configuration controls.
- OpenAI, [API deployment checklist](https://developers.openai.com/api/docs/guides/deployment-checklist) — recommended starting configuration.
- OpenAI, [Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/) — November 17, 2026; vendor-reported FrontierCode 2.0 comparison.
- Anthropic, [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) — effort measurements and retrospective retry strategies.
- Anthropic, [Effort](https://platform.claude.com/docs/en/build-with-claude/effort), [Choosing the right model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) and [Claude Code model configuration](https://code.claude.com/docs/en/model-config) — effort semantics, model positioning and client controls.
- Snell et al., [Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters](https://arxiv.org/abs/2408.03314) — August 6, 2024; foundational test-time compute research.
- Ma et al., [Thinking Longer, Not Larger: Enhancing Software Engineering Agents via Scaling Test-Time Compute](https://arxiv.org/abs/2503.23803) — March 31, 2025; revised April 8, 2025.
- Shen et al., [How Much Effort Does an AI Code Reviewer Need? Evidence from Claude 5.5 Models on Plausible-but-Wrong Patches](https://arxiv.org/abs/2611.33639) — November 25, 2026, v1 preprint; [full text and Table 3](https://arxiv.org/html/2611.33639v1).

The practical decision framework in this note is a synthesis of the discussion and cited evidence.
