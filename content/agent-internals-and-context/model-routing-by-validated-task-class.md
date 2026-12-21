---
title: "Organizational adoption — Model routing by validated task class"
tags:
  - ai-engineering
  - organizational-adoption
  - model-routing
  - agent-evaluation
  - engineering-economics
last_verified: 2026-12-15
---

# Model routing by validated task class

[Learning roadmap](../../ROADMAP.md)

Model routing by validated task class means selecting an AI model and its execution configuration for a particular category of engineering work based on measured results. The aim is to use the least costly configuration that meets the required quality and reliability standards, within acceptable risk limits.

This matters because using the most powerful model for everything can waste money, capacity and time. Using a cheaper model indiscriminately can be even more expensive if its work requires additional review, correction or repeated execution. A successful routing policy optimizes the cost and reliability of accepted engineering outcomes, not simply the price of tokens.

Consider three recurring tasks in a Symfony and Nuxt monorepo:

- Creating Storybook stories for existing Vue components.
- Implementing API endpoints from approved specifications.
- Investigating authorization bugs that might expose another user's data.

There is no reason to assume that all three require the same model or reasoning effort. Equally, there is no reason to assume that a smaller model is safe for the first two merely because they appear routine. The appropriate configuration should be established through evaluation.

## From personal model choice to organizational policy

Without routing, developers often use a favorite model for everything, or switch between models according to how difficult a request looks. These choices may work well for individuals but are difficult to justify, reproduce or improve across a team.

With validated routing, the team identifies recurring categories of work, evaluates candidate configurations on representative examples, and establishes a default route for each category. Results still go through the appropriate quality gates. Unknown or out-of-scope tasks are handled conservatively.

The basic mechanism is:

```text
Incoming engineering task
        |
Identify task class and risk boundaries
        |
Select a validated execution profile
        |
Execute the task
        |
Verify the outcome
        |
Accept, rework, escalate, or stop
```

Routing does not replace specification, testing, code review or human responsibility. It decides which configuration should attempt the work under those controls.

This topic connects three earlier subjects in the handbook:

- **Total cost of accepted changes:** defines the economic outcome that routing should optimize.
- **Evaluating and updating agent configuration:** explains how to compare candidate configurations.
- **Representative configuration regression suites:** provides the tasks and checks needed to support those comparisons.

Model routing turns the evidence produced by those activities into an operating decision.

## Defining a useful task class

A task class is a group of engineering tasks with sufficiently similar requirements, constraints, verification mechanisms and failure risks. A useful class has recognizable boundaries and can be evaluated against common acceptance criteria.

Technology alone is usually a poor classification. For example, all of these are frontend tasks, but they make quite different demands on an agent:

| Task class | Main demand on the agent |
|---|---|
| Storybook story generation | Follow known component conventions and templates. |
| Component implementation from a specification | Implement the required behavior and respect the component contract. |
| Reactivity bug fixing | Discover the cause of unexpected behavior. |
| Changing a shared component's public API | Analyze consumers, migration and compatibility. |
| SSR hydration mismatch investigation | Reason about interactions across server and client execution. |

A large task may be straightforward. Creating 40 Storybook stories can involve hundreds of lines of code, but most of the work is repetitive. A one-line fix preventing unauthorized cross-user access may require understanding several layers of authentication, caching and persistence.

The size of a diff, the number of files, and the length of the prompt are therefore weak proxies for the required model capability.

Better classification dimensions include:

- How clearly the intended behavior is specified.
- Whether the agent must discover a solution or implement an established pattern.
- How many architectural or application boundaries are involved.
- How reliably correctness can be checked.
- The consequences of an undetected error and the reversibility of a change.
- Whether the task involves sensitive data, security or other special controls.

Suppose a team defines a class called “routine Storybook story generation.” It might require that the existing component behavior and public API remain unchanged, that accepted examples exist, and that Storybook builds and relevant interaction tests pass. A task that changes the public component contract is outside this class, even if it also adds a story.

A class should not be so broad that very different risks are hidden behind one label. It also should not be so narrow that collecting evidence or maintaining the routing policy becomes impractical.

## What makes a route validated?

“Use a cheaper model for unit tests” is a hypothesis, not a validated route. Validation means collecting evidence that a specific configuration is suitable for the defined class, under specified conditions and quality requirements.

### Illustrative comparison

Imagine running three configurations against the same 50 representative tasks: writing PHPUnit tests for existing Symfony validators whose intended behavior is documented.

The following numbers were invented for the learning discussion; no model experiment was executed.

| Configuration | Accepted on first attempt | Acceptance rate | Cost per run |
|---|---:|---:|---:|
| Fast | 46/50 | 92% | $0.20 |
| Standard | 47/50 | 94% | $0.80 |
| Powerful | 48/50 | 96% | $2.40 |

If the fast configuration satisfies the team's quality requirements and unsuccessful attempts are reliably detected, it becomes a reasonable candidate for the default. But the difference between 46 and 48 successes does not establish statistical equivalence. The strength of evidence needed depends on the risk, the variability of results and the ability to monitor behavior after rollout.

Now imagine an evaluation of authorization failure investigations:

| Configuration | Correctly solved |
|---|---:|
| Fast | 48% |
| Standard | 68% |
| Powerful | 88% |

Again, these are illustrative values, not measured performance. Here the powerful configuration has a substantial advantage. Even so, solving 88% of evaluation cases would not justify dispensing with independent security review.

The same models can warrant different routes because their suitability depends on the class and its acceptance criteria.

### Building useful evidence

A practical evaluation can reuse an existing representative configuration regression suite. For each candidate:

1. Run comparable tasks from the same starting revision and clean execution environment.
2. Keep the agent harness, instructions, tools and permissions consistent where possible. If comparing different harnesses, acknowledge that the result compares complete configurations, not isolated models.
3. Define acceptance criteria before examining results.
4. Check the actual outcome: behavior, correctness, architecture, compatibility, scope, and test quality. Do not rely on the agent's own claim of completion.
5. Record first-attempt acceptance, review time, rework, escalations, usage and total cost. Track serious defects separately rather than hiding them in an average success rate.
6. Include ordinary cases and boundary cases, and repeat selected runs to expose nondeterminism.
7. Validate the chosen route on representative tasks not used to tune the policy.

For example, test generation evaluation should establish that the generated tests catch the intended failure and cover important behavior, not merely that the new tests pass. Where possible, check the tests against a known faulty implementation or use another independent oracle.

There is no universal minimum sample size. A small evaluation can reveal large differences and help choose candidates, but subtle differences and rare severe failures need stronger evidence. [Anthropic's guide to agent evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) explains the importance of clear grading criteria, isolated execution environments and multiple trials. It suggests that small initial suites drawn from real failures can be useful, rather than treating hundreds of tasks as a prerequisite.

Because agents are nondeterministic, distinguish the probability of one successful attempt from the probability of consistent success. Pass@k measures whether at least one of k attempts succeeds; pass^k measures whether all k attempts succeed. The former can be useful when alternatives are acceptable; the latter expresses repeatability. For ordinary coding workflows, first-attempt acceptance is particularly relevant to cost and review effort.

## Route an execution profile, not just a model

A coding agent's performance is a property of the system in which the model operates.

An execution profile can include:

- The model identifier and version.
- Reasoning effort.
- Agent harness, such as Codex or Claude Code.
- Instructions, skills and available context.
- Tools, environment and permission boundaries.
- Execution budget, retry limits and stopping conditions.
- Verification requirements.

Changing one or more of these can alter the outcome. A high-performing model with insufficient repository context may do worse than a more economical model with excellent guidance and feedback loops.

The following profiles are conceptual labels, not built-in Codex or Claude Code names:

| Profile | Model tier | Reasoning effort |
|---|---|---|
| Routine | Economical | Medium |
| Standard | Main workhorse | Medium |
| Deep analysis | More capable | High |
| Complex review | More capable | Extra high, if supported and validated |

Increasing reasoning effort is an alternative to switching models. It is not necessarily cheaper or better, so both options should be evaluated. Available settings vary by model and product.

OpenAI's [model selection guidance](https://developers.openai.com/api/docs/guides/model-selection) recommends comparing models and reasoning settings on the same inputs, including the time spent checking or editing outputs. The [reasoning model guide](https://developers.openai.com/api/docs/guides/reasoning) describes the trade-off between reasoning effort, speed and resource usage. Treat these vendor recommendations as starting points, not proof of suitability for a repository.

The official [SWE-bench Verified](https://www.swebench.com/verified) leaderboard illustrates why the harness matters: it distinguishes arbitrary agent systems from comparisons conducted using a shared minimal harness. Even different major versions of that harness may produce results that cannot be directly compared.

“Claude is better than Codex for frontend” is therefore too vague. A defensible statement is: “Configuration A produces a higher first-attempt acceptance rate on specification-driven Nuxt component implementation in our environment, at a comparable execution budget.”

## Three routing mechanisms

### Static routing

A known class maps to a predefined profile. The selection can be performed manually by a developer or by a deterministic rule.

```text
Storybook story generation -> Routine profile
Approved API implementation -> Standard profile
Cross-package debugging -> Deep analysis profile
```

This is transparent, cheap to implement and easy to audit. It is often enough for a small engineering team. It does not require an AI gateway or a separate model-router service.

Its weakness is that classification and class boundaries must be maintained. An incorrectly classified task may be assigned an unsuitable profile.

### Dynamic routing

A classifier examines a new request before execution and selects a route. The classifier could be an LLM, a trained predictive model or simpler rules using task metadata.

Dynamic routing is useful when there are many requests and manual classification is expensive. It adds another component that needs its own evaluation. Correctly identifying a task's category is not the same as predicting which model will successfully complete that individual task.

A conservative implementation allows uncertain or unknown tasks to fall back to a known safe default or human selection.

### Cascading

A cascade starts with an economical model and escalates to another configuration when the initial result fails a quality gate.

```text
Economical profile -> Independent verification
                         | success -> accept
                         | failure -> escalate
                                      |
                                Powerful profile
                                      |
                                Verify again
```

For example, a reproducible Symfony bug with a known failing integration test and independently defined constraints is a plausible case. If the economical configuration cannot fix the bug within its budget, a stronger profile can take over.

Cascading is less reliable for architectural analysis or security review where incorrect results may be convincing and the verifier may miss omissions. If the gate cannot detect failure, there is no dependable trigger for escalation.

An escalation is not a permission escalation. Tool access, security policies and human approval requirements remain in effect regardless of which model is selected. If requirements are ambiguous, clarifying them is often better than changing models. Likewise, an environment failure should be fixed rather than repeatedly retried by more expensive models.

For agentic tasks a failed attempt can include harmful or misleading repository changes and large amounts of context. Preserve useful evidence, but decide whether the next attempt should start clean or continue from an inspected partial result. Do not blindly build on an untrusted patch.

## What research shows — and what it does not

The broader field of LLM routing studies how to select among models with different cost and performance characteristics. Results from single-response tasks should not be assumed to transfer to multi-step coding agents.

### FrugalGPT (2023–2024): cost-aware cascades

[FrugalGPT](https://arxiv.org/abs/2305.05176) explores sequential use of models, with a scoring mechanism deciding whether to accept a response or continue to the next model. The Stanford researchers showed that substantial inference-cost savings were possible on selected NLP datasets. Their results included very large savings on a financial-headline classification task.

The paper also identifies an important limitation: a learned cascade needs representative labeled data, and its training has a cost. Its results do not establish how much a Symfony or Nuxt development team can save.

### RouteLLM (ICLR 2025): routing before generation

[RouteLLM](https://arxiv.org/pdf/2406.18665) investigates predicting the need for a stronger model before generating a response. It learns routing decisions using preference data.

The authors report more than a twofold cost reduction under some benchmark conditions. But routers trained only on Chatbot Arena data initially performed close to random routing on MMLU and GSM8K. Adding more relevant examples improved performance.

The transferable lesson is that the distribution of evaluation cases matters. The [official RouteLLM repository](https://github.com/lm-sys/RouteLLM) explicitly recommends calibrating thresholds on queries similar to the actual incoming workload.

### CodeRouteBench (December 7, 2026): coding requests

[CodeRouteBench](https://arxiv.org/abs/2612.10245) is a recent preprint examining 2,000 anonymized enterprise coding requests. It compares responses from a reference model and lower-cost candidates using category-specific evaluation criteria.

The authors find that a cheaper acceptable candidate exists for 89.2% of requests, under their reference-quality criterion. Nevertheless, predicting the correct downgrade in advance remains difficult. At an allowed quality-violation rate of 10%, the strongest learned router saves 46% of reference-model inference cost.

Those numbers are not a guarantee of savings or production reliability. The evaluation uses judged substitutability of responses, not acceptance of working code changes in a live development process. The reference model is a quality anchor, not absolute ground truth. The allowed violation rate is experimental and may be unacceptable in a particular engineering workflow.

### RouteMatrix (December 6, 2026): actual agent runs

[RouteMatrix](https://arxiv.org/abs/2612.09311) is a recent preprint examining 28 routers and 19 model pools using real agent runs on SWE-bench Verified and Terminal-Bench 2.

Its findings are less optimistic about dynamic routing. In some model pools, routing produces a predictable cost-quality trade-off; in others, routers perform worse than using the best single model, even when cost is considered. Which models a router can choose from matters greatly.

An oracle that knows in hindsight which models succeed demonstrates potential savings, but it does not demonstrate that a deployable router can identify those choices in advance.

### Implications for engineering organizations

Routing has genuine potential, but automatic model selection is not a solved problem. Coding agents magnify mistakes because an incorrectly routed task may waste an entire multi-step run, not simply one response.

Narrow task classes and explicit, locally validated routes are therefore a reasonable starting point. That is a practical recommendation, not a research claim that static routing always outperforms dynamic routing.

## Economics: the cost of the accepted result

An inexpensive run is not necessarily an inexpensive engineering outcome. Include the cost of failures, repeat attempts, verification, human interruptions, and the capacity consumed by agents.

Consider a simplified cheap-first cascade:

- Cheap run: $0.50.
- Powerful run: $3.00.
- Probability of escalation: 25%.
- Additional developer effort when escalation occurs: 5 minutes.
- Developer time valued at $60 per hour.

The expected cheap-first cost per task is:

```text
C_cascade = C_cheap + p_escalation × (C_powerful + C_extra_human)
          = 0.50 + 0.25 × (3.00 + 5.00)
          = $2.50

C_powerful_first = $3.00
```

At a 40% escalation rate, the same cascade costs $3.70 and is more expensive than starting with the powerful configuration. In this example the break-even escalation rate is 31.25%.

The general break-even condition under these assumptions is:

```text
C_cheap + p_escalation × (C_powerful + C_extra_human) < C_powerful
```

These calculations assume that both routes have equal baseline review costs, that the powerful model produces an acceptable result, and that all unsuccessful initial attempts are detected. They omit missed defects, routing overhead, additional latency and cases where the stronger model fails too. They are illustrative, not measured costs.

For real evaluations, a useful economic metric is total attributable cost across all attempts divided by the number of accepted outcomes, alongside quality and risk metrics. Do not hide unacceptable failures behind a favorable cost average.

Subscription plans such as Claude Code Max or ChatGPT/Codex may not charge a separate dollar amount for each run. Even then, model usage can consume scarce allowance or developer capacity that could otherwise serve other tasks. Distinguish incremental spending, capacity consumption and actual cash savings.

## Implementing routing in a team

Start with a small version-controlled policy rather than a routing platform. A document such as `docs/engineering/model-routing.md` is sufficient in many teams.

The following is an example of its structure, not an already validated recommendation for any particular employer or repository.

| Task class | Proposed default | Scope and safeguards |
|---|---|---|
| Storybook story generation | Routine | Component API and behavior unchanged. |
| PHPUnit test generation | Routine | Expected behavior already established; assess test effectiveness. |
| Specification-driven implementation | Standard | Approved spec, scoped changes, acceptance checks. |
| Cross-package debugging | Deep analysis | Diagnose the root cause before applying a fix. |
| Authorization review | Deep analysis | Independent verification and human approval. |
| Unknown or mixed task class | Manual choice or conservative default | Clarify scope and risks before proceeding. |

For a real route, record which profile and version were evaluated, the evidence supporting the decision, the limits of applicability, escalation criteria, the responsible owner and the date of the last validation.

A conceptual routing record could look like this:

```yaml
task_class: storybook-stories-existing-component
status: proposed
profile: routine
scope:
  component_api_changes: false
  existing_behavior_changes: false
verification:
  - storybook build
  - relevant interaction tests
  - review of changed files
escalate_if:
  - new behavior or unclear requirements
  - public component contract needs changing
  - repeated verification failures
evidence: not-yet-collected
```

This is an illustrative organizational artifact, not a supported configuration schema for Codex or Claude Code. The proposed status is intentional: it must not be marked validated without evidence.

A concise instruction to an agent or dispatcher could be:

> Classify this task using the team's model-routing policy. Identify any conditions that put it outside the selected task class. Use an approved configuration only if the task satisfies its scope and risk limits. If the requirements are unclear or a quality gate repeatedly fails, report the reason and propose escalation rather than silently expanding the task.

Instructions in AGENTS.md or a skill can communicate the policy, but they do not automatically enforce model selection. Actual configuration should be selected by the developer, a supported harness setting, or an orchestrator. Human owners should define risk limits and approve changes to the routing policy. The agent can help classify work and collect evaluation evidence.

A new model release is a reason to compare configurations, not to immediately change the default. Re-run the representative suite, compare with the current validated baseline, and introduce the candidate in a bounded way. Retain the ability to return to the previous profile if quality, cost or reliability worsens.

## Failure modes and when not to use routing

- **Benchmark substitution:** assuming that a public leaderboard establishes performance on a private workflow. Use external benchmarks to shortlist candidates, then validate locally.
- **Classification by estimated difficulty alone:** ignoring the reliability of verification, architectural boundaries and consequences of errors.
- **False verification:** accepting green tests while missing inadequate test coverage, contract changes or architectural violations.
- **Unconditional cheap-first:** overlooking repeated runs and developer rework.
- **Over-routing:** assigning the highest-cost configuration to tasks that would meet the quality bar using a simpler one.
- **Under-routing:** selecting a model that cannot reliably satisfy the task's requirements.
- **Silent drift:** changing model aliases, harnesses, instructions or tools without checking whether the previous evidence still applies.
- **Premature infrastructure:** building a sophisticated classifier and gateway before establishing that multiple routes are economically useful.

Always using one well-tested configuration is a legitimate baseline. It may be preferable when the team is small, tasks are highly heterogeneous, the cost difference is insignificant, or the evaluation and maintenance overhead of routing exceeds its benefit.

Alternatives include improving task specifications, providing better repository context, strengthening verification, automating deterministic work with normal scripts, reducing unnecessary retries, and tuning reasoning effort without changing the model. These may deliver larger improvements than model switching alone.

## A practical maturity model

The following three levels summarize the learning session. They are an illustrative heuristic, not a published standard or an author-specific framework.

1. **Intuition:** “This looks hard; I'll use Opus.”
2. **Rules:** “Use the standard profile for implementation and the powerful profile for debugging.”
3. **Validated decisions:** “We evaluated these profiles on representative tasks and selected the one that meets the required quality and risk limits at lower total cost.”

The transition from rules to evidence-backed decisions is the central idea of model routing by validated task class. The end goal is not to maximize the number of models in use. It is to make the team's choice of agent configuration defensible, reproducible and economical.

## Sources / further reading

Public sources inspected on December 15, 2026. Product documentation is subject to change; the two December 2026 papers are recent preprints and their findings should be interpreted within their evaluation settings.

- Lingjiao Chen, Matei Zaharia and James Zou, [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176) — May 2023 preprint; [TMLR publication, 2024](https://mlanthology.org/tmlr/2024/chen2024tmlr-frugalgpt/).
- Isaac Ong et al., [RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/pdf/2406.18665) — ICLR 2025; [repository and calibration guidance](https://github.com/lm-sys/RouteLLM).
- Zou et al., [CodeRouteBench: A Quality-Constrained Benchmark for Cost-Optimal Model Routing in Coding Assistants](https://arxiv.org/abs/2612.10245) — December 7, 2026, preprint.
- Yan et al., [RouteMatrix: Do Routers Adapt to Different Model Pools in Agentic Coding?](https://arxiv.org/abs/2612.09311) — December 6, 2026, preprint.
- SWE-bench, [SWE-bench Verified](https://www.swebench.com/verified) — benchmark and common-harness comparison methodology; see also OpenAI's [introduction, August 13, 2024](https://openai.com/index/introducing-swe-bench-verified/).
- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — task selection, grading, repeated trials and stable evaluation environments.
- OpenAI, [Model selection](https://developers.openai.com/api/docs/guides/model-selection) and [Reasoning models](https://developers.openai.com/api/docs/guides/reasoning) — current model and effort selection guidance as inspected during the session.
