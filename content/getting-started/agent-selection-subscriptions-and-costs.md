---
title: "Agent selection, subscriptions and costs"
tags:
  - ai-engineering
  - coding-agents
  - model-selection
  - decision-models
  - cost-optimization
last_verified: 2026-11-27
---

# Agent selection, subscriptions and costs

[Learning roadmap](../../ROADMAP.md)

Agent selection is the process of choosing the AI system, model and execution environment that can complete an engineering task to an acceptable standard with the lowest reasonable overall cost. That cost includes much more than tokens: it includes developer time, verification, failed attempts, rework and the consequences of defects.

For example, a stronger model might cost five times as much per task but save twenty minutes of developer time. Depending on the cost of that time, it can be the cheaper option overall. Conversely, using a frontier model to check whether a test command succeeded is unnecessary: ordinary code can answer that question reliably.

The goal is not to use the most powerful or cheapest model everywhere. It is to choose the simplest mechanism that reliably meets the requirements of each operation.

## Models, agents and execution environments

Three concepts are worth separating:

- **Model:** the AI component that interprets information, makes judgments, reasons or generates content.
- **Agent:** a system that uses a model and tools to pursue a goal through a sequence of actions.
- **Agent harness:** the software around the model that manages context, tool calls, permissions, sessions, execution and feedback.

The terminology is not completely standardized. In practice, people often use *agent* to refer to the entire system, including its harness. Codex and Claude Code are examples of coding-agent products rather than simply individual models.

```text
Developer: goal, requirements, constraints, acceptance
                         |
                         v
              Coding agent / harness
       Model + context + tools + agent loop
                         |
                         v
              Execution environment
       Repository, filesystem, shell, Git, tests
```

A typical agent loop involves inspecting the available context, choosing an action, using a tool, observing the result and deciding what to do next. The harness controls which actions are possible and how results are returned to the model. The loop might finish successfully, request clarification or stop when a limit is reached.

Two products using the same underlying model can therefore produce different results. They may discover different files, load different project instructions, provide different tools or manage long conversations differently. Model quality matters, but it is not the same as agent quality.

The execution environment also matters. An agent with access to a working test suite, relevant documentation and an appropriate development environment has a better opportunity to verify its work than one that can only generate a patch. This does not guarantee that it will use those capabilities correctly.

See the official [Claude Code overview](https://code.claude.com/docs/en/overview) and [Codex CLI documentation](https://developers.openai.com/codex/cli/) for concrete examples of these systems.

### Example: a cross-package API change

Suppose a task requires adding a filtering option to a Symfony API, updating its OpenAPI specification, regenerating or updating a TypeScript SDK and integrating the option into a Nuxt application.

With an ordinary chat model, the developer typically selects the relevant files, provides context, transfers suggested code into the repository, runs tests and feeds errors back into the conversation.

With a coding agent, much of this interaction can be delegated. The agent can investigate existing filtering implementations, discover shared conventions, edit the affected packages and run relevant checks. It can use failures as feedback for another attempt.

The challenge is no longer just writing correct PHP or TypeScript. It also involves discovering the right context, understanding the relationships between packages, limiting changes to the necessary scope and verifying behavior across the API boundary.

A useful instruction might be:

> Add the requested filter to the API and integrate it with the SDK and Nuxt application. Follow the existing filtering conventions. Preserve backward compatibility, run the relevant checks and report any part of the integration you could not verify. Ask before making an unrelated architectural change.

The developer still owns the API contract, business requirements, architectural boundaries and acceptance of the final result. The agent should not silently redefine them to make the implementation easier.

## How to choose a coding agent

A useful evaluation framework has five dimensions. This is a practical engineering framework, not a formal industry standard.

| Dimension | What to evaluate |
|---|---|
| Capability | Can the system solve the kinds of tasks the project requires? |
| Context management | Can it discover relevant code, instructions and cross-package dependencies without excessive noise? |
| Execution environment | Can it run the necessary build, lint, type-check and test commands? |
| Controllability | Can the developer constrain permissions, inspect changes, interrupt work and verify results? |
| Economics | What does an accepted result actually cost, including human effort? |

### Codex and Claude Code

Both products cover many of the same development workflows. Their similarities are a useful starting point, but a feature checklist does not establish which one performs better on a particular repository.

| Capability | Claude Code | Codex |
|---|---|---|
| Terminal-based coding | Supported | Supported |
| IDE integrations | Supported | Supported |
| Repository exploration and multi-file editing | Supported | Supported |
| Command execution and testing | Supported, subject to permissions | Supported, subject to permissions |
| Project instructions | `CLAUDE.md` | `AGENTS.md` |
| Reusable skills | Supported | Supported |
| Model Context Protocol (MCP) | Supported | Supported |
| Remote or cloud execution | Available in supported workflows | Available in supported workflows |
| Subscription-based access | Available on eligible plans | Available on eligible plans |
| API-based access | Available in supported configurations | Available in supported configurations |

Availability and behavior depend on the product surface, account, configuration and plan. Remote execution does not necessarily offer the same environment or permissions as a local session. Consult the [Claude Code documentation](https://code.claude.com/docs/en/overview), [Codex documentation](https://developers.openai.com/codex/cli/) and [Codex plan documentation](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) before selecting a product or purchasing access.

The important question is not whether both products can edit a monorepo. It is whether they can correctly discover and preserve the relationships between the packages in the monorepo you actually maintain.

## Choosing the type of model or computational mechanism

Comparing models only by vendor, intelligence or token price is too narrow. Different operations call for different kinds of computation.

| Mechanism | Main purpose | Engineering example |
|---|---|---|
| Deterministic code | Apply known rules or calculate facts | Check a test exit code |
| Frontier LLM | Handle difficult, open-ended generation and analysis | Plan a cross-package architectural refactor |
| Reasoning-oriented LLM | Work through difficult problems that need deliberation | Investigate an intermittent race condition |
| Lightweight LLM | Generate or transform content for more bounded tasks | Draft documentation for an existing interface |
| Decision model | Produce a constrained judgment, choice or score | Classify a task by likely review risk |
| Embedding model | Represent content numerically for similarity search | Find potentially related code or documentation |
| Reranker | Reorder retrieved items by estimated relevance | Select the most relevant files from search results |

These categories are not mutually exclusive. A frontier model may also be a reasoning model. A general-purpose LLM can produce a structured classification, and a decision API may use a general-purpose model underneath. A category describes a capability or intended role; it does not necessarily describe a distinct architecture.

For open-ended engineering work, stronger models may be appropriate when ambiguity, architectural impact or the cost of an error is high. For bounded transformations with clear acceptance criteria, a less expensive model may be sufficient. These are starting hypotheses to evaluate, not universal rules. A short task description can conceal a difficult investigation.

The detailed comparison of individual frontier models, reasoning settings and model-specific performance was not covered in the learning session. Avoid treating this table as a ranking of current models.

## Decision models and structured judgments

A decision model, in the sense used here, is a model designed or exposed through an interface to answer a constrained question about supplied information. Rather than asking it to generate arbitrary text, the caller defines the allowed answer space.

Examples include choosing one category from a fixed list, estimating whether a condition holds or scoring something against a rubric. The response may include probabilities or confidence-like values, depending on the interface.

This is particularly useful for software that needs to incorporate a judgment about unstructured information without handing control of the whole workflow to an autonomous agent.

### A judgment is not an execution policy

TypeSafe calls its Jev model a *System One* model and explicitly distinguishes producing a judgment from making a software-controlled decision. Its [November 3, 2026 explanation](https://typesafe.ai/blog/dont-call-it-a-decision-model) argues that the model should supply a narrow assessment while application code decides how to act on it.

This is a useful distinction even when using a product with “decision” in its name. An AI assessment can be uncertain or wrong. The application remains responsible for permissions, business rules, thresholds, fallbacks and any resulting action.

For example, a model can judge whether a code change appears security-sensitive. It should not have authority to disable security checks or grant permissions on the basis of that judgment.

### Current examples

- **TypeSafe Jev:** a specialized model for typed judgments over supplied information, rather than open-ended text generation. See [TypeSafe's terminology and design explanation](https://typesafe.ai/blog/dont-call-it-a-decision-model) and the independent preprint [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647).
- **OpenAI Decisions API:** an interface that returns constrained choices, probability estimates and rubric-based scores. The [official API guide](https://developers.openai.com/api/docs/guides/decisions), checked on November 27, 2026, identifies `gpt-6-luna` as the supported model. This is an API capability, not a separate coding agent or necessarily an entitlement included in a ChatGPT subscription.
- **Research and open-weight approaches:** the preprint [Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents](https://arxiv.org/abs/2611.17167) explores structured judgments as action selection, evaluation and training signals. This is an emerging research area; individual models should be evaluated for their actual supported tasks, licensing and deployment requirements rather than assumed equivalent.

A general-purpose LLM with constrained structured output is also a reasonable baseline. Compare a specialized decision model against that baseline and against simple rules before adopting it. Typed output alone guarantees neither semantic correctness nor reliable probability calibration.

### Example: routing engineering tasks

Consider a task arriving from an issue tracker:

> Add a new filtering option to the Library module.

A simple workflow sends every task to a frontier coding agent. This avoids routing mistakes but uses the same class of model even for routine work.

An alternative workflow first gathers enough context to assess the task, then asks a decision model to classify its complexity, ambiguity or risk. Application code chooses an execution route from that assessment.

```text
Incoming task + relevant project context
                  |
                  v
        Structured judgment
                  |
                  v
     Deterministic routing policy
        /          |          \
 Lightweight    Frontier     Human
    model        model       review
```

For example, the system might route a clear, local modification to a lightweight model, a cross-package change to a stronger model, and an ambiguous requirement or sensitive architectural change to a human.

The following TypeScript is illustrative application-side logic, not a vendor SDK example or an executed experiment:

```ts
type Assessment = {
  complexity: 'low' | 'high' | 'unknown';
  risk: 'low' | 'high' | 'unknown';
};

type Route = 'lightweight' | 'frontier' | 'human';

function selectRoute(
  assessment: Assessment,
  requiresApproval: boolean,
): Route {
  if (
    requiresApproval ||
    assessment.risk !== 'low' ||
    assessment.complexity === 'unknown'
  ) {
    return 'human';
  }

  return assessment.complexity === 'high'
    ? 'frontier'
    : 'lightweight';
}
```

The assessment must be validated at the system boundary. The `requiresApproval` value should come from trusted policy or an authorized human, not an untrusted model response. The example deliberately uses conservative fallbacks; a real team would choose its policy based on the costs of incorrect routing.

The issue title alone does not establish complexity. The requested filter might require a trivial UI change or an API contract migration across several packages. A router needs appropriate evidence and a safe way to represent uncertainty.

### Where decision models fit inside agent workflows

A constrained judgment can be useful at many points, not only when selecting the initial model:

| Operation | Potential mechanism |
|---|---|
| Determine whether tests passed | Exit codes and parsed test results |
| Estimate task complexity | Decision model or structured LLM judgment |
| Find related implementations | Text search, embeddings or both |
| Rank candidate files | Reranking model or structured judgment |
| Decide whether more investigation is warranted | Policy informed by a model judgment |
| Implement a new feature | Generative coding agent |
| Analyze uncertain architectural consequences | Strong reasoning model with relevant context |
| Check whether acceptance criteria are met | Tests, deterministic checks and supplementary AI review |
| Approve a sensitive architectural or security decision | Authorized engineer, supported by evidence and AI |

The distinctions matter. Whether a test passed is a fact supplied by the test runner. Whether the existing test suite adequately covers a behavioral change is a judgment that may benefit from model assistance.

### Trade-offs and failure modes

Structured judgments can simplify integration and potentially reduce latency or generation costs. OpenAI reports performance benefits for its Decisions API in its [product announcement](https://openai.com/index/decisions-api/), but such vendor results depend on workload and baseline. They are not proof of savings in a particular coding workflow.

Additional model calls also introduce cost, latency, integration and maintenance work. A classification error can route a difficult task to a weak model, causing expensive retries, or unnecessarily escalate simple tasks. A numerical probability should not be treated as a reliable estimate of correctness without checking calibration on representative examples. Repository content and issue descriptions can also be untrusted inputs.

For an engineer working interactively in Codex or Claude Code, manual model selection may be simpler than building an automated router. Decision models become more attractive when judgments are repeated frequently in an automated workflow, the answer space is clearly defined, and their quality can be measured.

## Model routing and escalation

Model routing is the process of selecting a model or agent for an operation. It can be as simple as a human choosing a model or as elaborate as software selecting one based on input and intermediate results.

- **Static routing:** choose a model in advance based on a known operation. For example, use a lightweight model for release-note drafts.
- **Dynamic routing:** choose based on a task assessment or observed execution state.
- **Model cascade:** attempt a task with a less expensive mechanism first, then escalate when predefined acceptance checks fail or the task becomes uncertain.
- **Human escalation:** stop automated work and request a human decision when requirements, authority or risk make independent execution inappropriate.

These are useful design patterns, not an argument for implementing routing infrastructure in every project. An unsuccessful cheap attempt consumes resources as well. If a task is clearly complex, starting with a stronger model may avoid duplication. Conversely, automatically escalating every failure can hide broken tests, missing requirements or environmental problems that a different model will not fix.

## Subscriptions, usage limits and API costs

A subscription and an API account have different economic characteristics.

| Aspect | Subscription-based access | Usage-based API access |
|---|---|---|
| Payment | Recurring plan fee; additional usage may be available separately | Metered consumption according to the provider's pricing |
| Main constraint | Included allowances, rate limits, shared quotas or credits | Spend, rate limits and configured budgets |
| Cost of an additional task | May have no immediate extra charge within the included allowance | Generally adds billable usage |
| Optimization target | Useful work within available capacity, avoiding disruptive limits | Cost and quality per operation or accepted task |

Plan names, included models, quota windows, additional credit options and regional availability change. Check the actual account and provider's plan documentation rather than assuming that a subscription includes unlimited agent usage or general-purpose API access.

A subscription task may appear free at the margin while allowance remains. However, it still uses capacity that could be needed for later tasks. Once a limit is binding, that capacity has an opportunity cost: work may be delayed or additional access may be needed.

An API-based decision service can introduce a new cost even if the coding agent itself is covered by a subscription. This is especially important when considering an automated router for an otherwise subscription-based workflow.

The learning session introduced these distinctions but did not complete a live comparison of subscription tiers, exact prices, usage windows, credit conversion or token rates. Those details should be treated as separate research rather than inferred here. Current provider references include [Codex plan documentation](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan), [Claude Code documentation](https://code.claude.com/docs/en/overview) and [OpenAI API pricing](https://developers.openai.com/api/docs/pricing).

### Why token price alone is insufficient

Agent workloads can involve repeated model requests, repository context, tool outputs and multiple attempts. A lower per-token price does not guarantee a lower task cost if the agent needs more iterations or processes more context.

When evaluating metered usage, distinguish input, output, cached input where applicable, and any separately metered resources. Reasoning settings can affect the amount of computation and generated tokens. Exact billing and cache behavior are provider-specific and were not examined in detail in this session.

For subscription workflows, measure the actual effect on available capacity and human time rather than converting every task to a hypothetical API invoice. An allocated subscription cost, such as monthly spend divided by accepted tasks, can be useful for retrospective comparison, but it is not the marginal cost of an additional request.

## Cost per accepted task

The most useful economic unit is often an engineering task whose result meets the acceptance criteria, rather than a model request or a million tokens.

A simplified cost model is:

```text
Total task cost = AI cost
                + human time cost
                + additional rework cost
```

Human time includes preparing instructions, monitoring or redirecting the agent, reviewing changes and verifying results. Rework includes only additional costs not already counted in the other categories. Avoid double-counting review or repeated model calls.

More comprehensive accounting can include infrastructure, delivery delays and the expected cost of defects. These factors are difficult to estimate precisely, so start with the ones that are measurable.

### Example: a more expensive model is cheaper overall

Suppose two models successfully fix the same authorization bug in a Symfony API. Both deliver equivalent accepted results. Assume an engineer costs $60 per hour.

| Cost | Model A | Model B |
|---|---:|---:|
| AI usage | $1 | $5 |
| Active engineer time | 30 minutes | 10 minutes |
| Engineer time cost | $30 | $10 |
| Total cost | **$31** | **$15** |

Model B costs five times as much in AI usage but less than half as much overall. Its additional $4 in AI expenditure is justified by the $20 of engineer time it saves.

At $60 per hour, an extra $4 of AI spending needs to save just four minutes of active engineering time to break even, assuming the quality and other costs remain equal.

This is an illustrative calculation, not a measurement of Codex, Claude Code or any particular model. In practice, model quality, elapsed waiting time and failure rates can differ. A faster agent is also not automatically more productive if its results need extensive verification or introduce maintenance costs.

## Benchmarks and real engineering productivity

A coding benchmark evaluates a defined set of tasks under particular conditions. It can indicate model or agent capability but does not directly establish productivity in a real engineering environment.

For example, a model scoring 85% instead of 80% on a benchmark does not necessarily produce a corresponding improvement when developing a Nuxt application. A real task can involve ambiguous requirements, legacy constraints, architectural conventions, collaboration and long-term maintenance.

METR's [July 10, 2025 randomized study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) involved 16 experienced open-source developers completing 246 tasks in familiar repositories. Under those conditions, allowing early-2025 AI tools increased completion time by 19%, even though developers believed that the tools accelerated them.

That result is historically specific. METR's [February 24, 2026 update](https://metr.org/blog/2026-02-24-uplift-update/) reported preliminary indications of acceleration with newer tools, while identifying substantial selection effects and measurement limitations. The researchers did not regard their newer data as a reliable estimate of the magnitude of current productivity gains.

The transferable lesson is not that AI makes developers slower or faster by a fixed percentage. It is that benchmark capability, perceived productivity and measured productivity are different things. Evaluate tools in the context where they will be used.

## Evaluating agents on a real project

A small comparison using ordinary engineering tasks can be more useful than an elaborate evaluation framework, particularly when choosing tools for an individual or small team.

| Representative task | What to observe |
|---|---|
| Fix a Vue component | Precision and speed of local edits |
| Add a Symfony endpoint | Adherence to existing conventions and behavior |
| Change API, SDK and frontend together | Cross-package reasoning and integration verification |
| Diagnose a difficult bug | Ability to find the root cause instead of patching symptoms |
| Review a change | Valid findings, missed defects and false positives |
| Refactor legacy code | Preservation of behavior and control of scope |

For a fair comparison, start from the same repository state and supply the same requirements and acceptance criteria. Record the model, agent and relevant configuration. A different execution environment or unequal access to tests may otherwise explain an apparent difference in model performance.

Observe more than whether the patch looks correct. Record how often a developer needed to intervene, how much rework was required, which checks were run, whether relevant behavior was verified and whether the change is maintainable. Failed attempts must count toward cost as well as successful ones.

A handful of tasks offers useful local evidence, not a statistically reliable universal ranking. Repeat the comparison when tools or project requirements materially change. There is no need to create a training application or a mandatory evaluation system simply to learn which agent works best.

## Individual and team adoption strategies

There are three reasonable starting strategies:

| Strategy | Advantage | Trade-off |
|---|---|---|
| Single primary agent | Low setup and maintenance overhead | Dependence on one tool and its limits |
| Primary and secondary agent | Alternative for difficult tasks, independent review or exhausted allowances | Additional subscription or configuration overhead |
| Task-based routing | Potentially better matching of capabilities and costs to work | More operational complexity and routing mistakes |

For a developer already comfortable with both Claude Code and Codex, the primary-and-secondary approach is a reasonable starting option, not a requirement. A second agent should solve a concrete problem rather than be maintained merely because another model exists.

Independent AI review can be helpful, but different models can make correlated mistakes. It is not a substitute for tests, human review or explicit acceptance criteria. A stronger reviewing model also cannot compensate for missing requirements or unavailable verification evidence.

Automated routing, dedicated decision models and additional APIs make more sense when a recurring workload justifies their maintenance and the improvement can be demonstrated. Start with the simplest approach and expand only when there is a clear bottleneck.

## Principles to remember

- Select the whole agent system, not just its underlying model.
- Use the execution environment and project context as part of the evaluation.
- Optimize for accepted engineering work, not token price or benchmark scores alone.
- Distinguish subscription capacity from metered API expenditure.
- Prefer deterministic code for known facts and rules, constrained judgments for bounded ambiguity, and generative models for open-ended work.
- Keep execution policy and authority outside probabilistic model judgments.
- Measure whether routing, escalation or multiple agents actually improve outcomes before adding permanent complexity.

## Sources and further reading

Product documentation is subject to change. The following sources were checked or revisited on November 27, 2026. Research publication dates are listed separately where known.

- Anthropic — [Claude Code overview](https://code.claude.com/docs/en/overview). Product documentation; checked 2026-11-27.
- OpenAI — [Codex CLI](https://developers.openai.com/codex/cli/). Product documentation; checked 2026-11-27.
- OpenAI — [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan). Plan documentation; checked 2026-11-27.
- OpenAI — [API pricing](https://developers.openai.com/api/docs/pricing). Pricing reference; checked 2026-11-27. Consult the live page for actual rates.
- METR — [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/). 2025-07-10.
- METR — [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/). 2026-02-24.
- TypeSafe — [Don't Call It a Decision Model](https://typesafe.ai/blog/dont-call-it-a-decision-model). 2026-11-03.
- OpenAI — [Decisions API guide](https://developers.openai.com/api/docs/guides/decisions). API documentation; checked 2026-11-27.
- OpenAI — [Build more responsive apps with the Decisions API](https://openai.com/index/decisions-api/). Product announcement; checked 2026-11-27.
- [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647). Research preprint; further reading, not evidence of measured savings in this handbook.
- [Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents](https://arxiv.org/abs/2611.17167). Research preprint, November 2026; further reading on agent roles for decision models.

## Coverage

This note focuses on the parts actually explored: agent selection, the model/harness distinction, representative project evaluations, task economics and structured decision models. It includes introductory explanations of routing and subscription economics to connect those ideas. Detailed tariff comparisons, current model rankings, token accounting, cache mechanics and team-wide budget planning remain topics for further study. No coding experiments or head-to-head product measurements were performed.
