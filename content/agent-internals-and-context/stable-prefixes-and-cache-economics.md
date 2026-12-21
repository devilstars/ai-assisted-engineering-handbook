---
title: "Organizational adoption — Stable prefixes and verifiable cache economics"
tags:
  - ai-engineering
  - organizational-adoption
  - context-engineering
  - prompt-caching
  - agent-economics
last_verified: 2026-12-16
---

# Stable prefixes and verifiable cache economics

[Learning roadmap](../../ROADMAP.md)

A **stable prefix** is the unchanged beginning of the context supplied to a language model. When subsequent requests share that prefix, an inference system may reuse the results of processing it instead of performing the same computations again.

This matters because coding agents repeatedly send instructions, tool definitions, specifications, source code and previous observations to a model. Much of that context does not change between calls. **Prompt caching** makes repeated processing less expensive and potentially faster. **Verifiable cache economics** means measuring whether this actually reduces the cost of completing engineering work without sacrificing quality.

The organizational objective is not to maximize cache hits. It is to complete reliable work at a lower total cost.

## A concrete mental model

Imagine an automated code reviewer for a Symfony API and Nuxt monorepo. Each review requires:

| Context | Illustrative tokens |
| --- | ---: |
| Corporate engineering policies | 2,000 |
| Architectural constraints | 3,000 |
| Review criteria | 2,000 |
| Tool definitions | 1,000 |
| Current PR information | 2,000 |
| Total | 10,000 |

The same 8,000 tokens of shared information are useful for many PRs.

Suppose a custom harness assembles the requests like this:

```text
Request 1: [PR #101] [Shared instructions and tools]
Request 2: [PR #102] [Shared instructions and tools]
Request 3: [PR #103] [Shared instructions and tools]
```

Even though 80% of the content is the same, the repeated portion follows a changing section. A conventional prefix cache cannot reuse that entire repeated portion.

Instead, arrange the reusable material first:

```text
Request 1: [Shared instructions and tools] [PR #101]
Request 2: [Shared instructions and tools] [PR #102]
Request 3: [Shared instructions and tools] [PR #103]
```

The first request processes the shared material and may cache it. The next requests can potentially reuse the computation for those 8,000 tokens and process only the new suffix normally.

This is a conceptual view of the rendered model input. APIs may impose their own order for tools, instructions and conversation messages, so changing the order of properties in an arbitrary JSON object does not necessarily change the model's actual prefix.

The model still receives the relevant information. The optimization concerns how often it must be processed, not how much information the engineer decides to provide. Reordering context can nevertheless affect model behavior, so verify output quality rather than assuming equivalent text guarantees equivalent results.

## What is actually cached?

Prompt caching is different from caching an HTTP response or database query in Redis.

| Application response cache | LLM prompt cache |
| --- | --- |
| Stores a previous result | Stores intermediate model state |
| Can return the same answer without executing the operation | Allows reuse of input processing while generating a fresh answer |
| Usually controlled by application code | Usually controlled by the model provider or inference engine |

Language model inference has two useful conceptual phases:

- **Prefill:** process the supplied input and calculate the internal states needed to use it.
- **Decoding:** generate new tokens sequentially, such as text, reasoning or tool-call arguments.

In a transformer, attention uses key and value representations of preceding tokens. A **KV cache** (key-value cache) can retain these states. Prefix caching extends their reuse across compatible requests with a common beginning.

```text
Stable input + new input
          |
          v
Reuse eligible cached KV state
Process remaining new input (prefill)
          |
          v
Generate new output (decoding)
```

A cache hit can reduce input processing time and time to first token (TTFT). It does not directly accelerate generation of new output tokens or return the answer to an earlier question. It is also not a durable agent memory, a retrieval index or a mechanism that makes the context window larger. A cached 100,000-token input still occupies the logical context of a request.

For a deeper technical explanation, compare [OpenAI's prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) with [vLLM's automatic prefix caching documentation](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/). The latter independently explains the separation between prefill reuse and decoding.

## Why the beginning matters

Consider two token sequences:

```text
Request A: A B C D E F
Request B: A B C X E F
           ^^^^^
           common prefix
```

Although E and F are identical in both requests, their internal states can depend on the different preceding token. The matching portion is therefore A B C, rather than all tokens that happen to be equal.

Real implementations reuse eligible cache boundaries, not necessarily every individual leading token. A short common prefix may not meet the minimum cacheable length. A **cache breakpoint** is a supported boundary that identifies the end of a reusable prefix.

Changes to text, ordering, tool schemas, model settings or serialization can alter the effective prefix. A change does not necessarily erase an existing cached entry; the new request may simply be unable to reuse it beyond the divergent point.

A **cache hit** means eligible input was served at the cache-read rate (or reused by the inference engine, depending on the metric). A **cache miss** means the expected reusable state was not available. Exact matching may be necessary without being sufficient: model compatibility, retention, routing, cache boundaries and isolation also matter.

## Why agents amplify the effect

A coding agent's loop typically makes several model requests for one user task. Consider an agent implementing a Symfony endpoint:

1. Inspect the specification.
2. Read existing controllers and the data model.
3. Edit the implementation.
4. Run PHPUnit.
5. Inspect a failure.
6. Fix the issue and run the tests again.

Each model call may include the original task and an expanding history of previous actions and observations.

```text
Call 1: [Base context] [Task]
Call 2: [Base context] [Task] [Action 1 / result 1]
Call 3: [Base context] [Task] [Action 1 / result 1] [Action 2 / result 2]
Call 4: [Base context] [Task] [Action 1 / result 1] [Action 2 / result 2] [New event]
```

If compatible calls preserve those prefixes, an agent can potentially reuse not just its initial instructions, but also accumulated conversation history.

The [Manus engineering report of July 18, 2025](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) describes a production system whose input-to-output token ratio was about 100:1. The authors prioritize KV-cache hit rate for that workload because agent loops repeatedly process large inputs relative to their outputs.

That is a real practitioner observation, not a universal benchmark for coding agents or a claim that cache hit rate is the most important metric of every engineering organization.

## Context architecture: stable and dynamic information

Separate instructions and information by how frequently they change and by where they are needed.

| Layer | Examples | Typical lifetime |
| --- | --- | --- |
| Corporate context | Security policies, engineering invariants | Across tasks and projects where applicable |
| Project context | AGENTS.md, CLAUDE.md, architectural conventions | Across relevant repository tasks |
| Workflow context | Review criteria, testing instructions, relevant tool definitions | Across a class of tasks |
| Task context | Specification, PR diff, acceptance criteria | Within one task |
| Dynamic observations | Tool results, test failures, follow-up instructions | Across individual steps |

This is a conceptual architecture, not a requirement to concatenate every available document into every prompt. The actual representation and ordering depend on the API and harness. For example, the Claude Messages API ordinarily constructs prefixes in the order tools, system instructions, then messages.

### Put stable material before changing material

A poor prompt template places a timestamp or task identifier before large reusable instructions:

```text
Current time: {{ timestamp }}
Task ID: {{ task_id }}
Current branch: {{ branch }}

{{ corporate_instructions }}
{{ architecture_rules }}
{{ review_rules }}
```

A cache-friendlier template is:

```text
{{ corporate_instructions }}
{{ architecture_rules }}
{{ review_rules }}

Task ID: {{ task_id }}
Current branch: {{ branch }}
Current time: {{ timestamp }}
```

Omit a timestamp altogether if the task does not require it. If fresh information is necessary, keep it current and place it in an appropriate later message; never freeze it just to preserve a cache hit.

### Preserve earlier history when useful

An **append-only** history adds actions and results after existing events rather than rewriting the beginning at every step. This makes prefix reuse more likely.

This is a useful default, not an absolute rule. An agent sometimes needs to compact its history, remove irrelevant tool outputs or correct state. Doing so may break prefix reuse, but can improve total cost and quality by eliminating unnecessary context. Keep essential decisions and evidence recoverable from specifications, files or other authorized sources.

### Make context construction deterministic

The same configuration should produce the same effective context where practical.

For a custom review harness, the following simplified TypeScript example illustrates deliberate ordering:

```typescript
const context = [
  corporatePolicy,
  architectureRules,
  reviewInstructions,
  currentTask,
].join('\n\n')
```

Actual APIs should retain the correct developer, user and tool message roles rather than indiscriminately combining trusted and untrusted text.

When assembling structured requests, use predictable document ordering and stable serialization of relevant data. Avoid unnecessary changes to tool names, descriptions and schemas. Do not have a model rewrite the same corporate policy afresh for every task: this may change both its meaning and its token sequence.

A stable prefix does not require that policies remain unchanged forever. Version and update instructions deliberately, with a regression check when the change could affect results. A genuine policy change is more important than maintaining a warm cache.

## Cache economics

Model providers may use different rates for three categories of input:

- **Uncached input:** tokens processed at the ordinary input rate.
- **Cache write:** tokens processed and recorded as a reusable prefix.
- **Cache read:** tokens reused from an eligible cached prefix.

Cache writes can cost more than ordinary input. Cache reads typically cost less. Creating a cache entry with no later reuse may therefore make a request more expensive.

The **TTL** (time to live) governs the lifetime or pricing eligibility of cached state according to the provider's rules. A longer TTL may be useful for repeated tasks separated by longer gaps, but can come with a higher write rate. A pricing guarantee is not necessarily a guarantee of physical reuse or faster inference.

### Worked example: ten PR reviews

For illustration, use the Claude Sonnet 4.6 API rates documented on December 16, 2026:

| Token category | Price per million |
| --- | ---: |
| Ordinary input | $3.00 |
| Cache write, five-minute TTL | $3.75 |
| Cache read | $0.30 |

Assume ten independent 10,000-token requests, each with a common 8,000-token prefix and a unique 2,000-token suffix. Assume one cache write, nine complete prefix hits, and no caching of the suffix. Ignore outputs, other services and taxes. This is a calculation, not an executed benchmark.

Without caching:

```text
10 × 10,000 × $3 / 1,000,000 = $0.3000
```

With caching:

| Category | Tokens | Cost |
| --- | ---: | ---: |
| First prefix write | 8,000 | $0.0300 |
| Nine prefix reads | 72,000 | $0.0216 |
| Ten unique suffixes | 20,000 | $0.0600 |
| Total | 100,000 | $0.1116 |

The input cost falls by **62.8%**, while the same quantity of information is supplied to the model. This does not imply a 62.8% reduction in total task cost. Output, reasoning, tool execution, review and rework can all contribute additional costs.

If the cache never receives a hit, the same workload instead costs $0.3600 under these assumptions: the extra write charge makes it more expensive than uncached input.

### Break-even point

Let:

- N be the total number of uses of an unchanged prefix, including the first write.
- w be the write price divided by the ordinary input price.
- r be the read price divided by the ordinary input price (assuming r < 1).

Without caching, the normalized prefix cost is N. With one write followed by N − 1 full reads, it is w + (N − 1) × r.

Caching is strictly cheaper when:

```text
N > (w - r) / (1 - r)
```

For a 1.25× write and a 0.1× read, caching pays off on the second use. For a 2× write and a 0.1× read, it pays off on the third use.

In practice account for partial hits, repeated writes, changes in the prefix, concurrent cold requests and lifetime expiry. For different expiry categories, calculate each write at its actual rate.

## Provider differences and changes over time

The following is a snapshot of official API documentation inspected on December 16, 2026, not a timeless specification or a promise about subscription pricing.

| Feature | OpenAI GPT-5.6 and later | Claude Messages API |
| --- | --- | --- |
| Activation | Enabled by default on supported models | Opt in using cache_control; automatic breakpoint placement or explicit markers |
| Cacheable prefix minimum | 1,024 visible tokens | Model-dependent |
| Breakpoints | Implicit and explicit | Automatic and explicit |
| TTL options | 30 minutes or 12 hours in Responses API | Five minutes or one hour |
| Write multipliers | 1.25× / 2.5× | 1.25× / 2× |
| Read multipliers | Often 0.1×; selected models 0.05× | Often 0.1×; selected models lower |

See the [OpenAI guide](https://developers.openai.com/api/docs/guides/prompt-caching) and [Claude prompt caching guide](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) for current rates, minimum sizes, supported parameters and exceptions. Earlier OpenAI models used different cache controls and generally did not have these additional write charges.

An important version-specific detail: for GPT-6.2 and later in the Responses API, top-level instructions are placed after input and billed at the uncached rate. Reusable developer guidance should instead be supplied in an initial developer message. This is a rule of that API/model combination, not a statement about every coding agent.

Claude's cache is sensitive to changes in the tools/system/messages hierarchy. OpenAI likewise documents model and settings compatibility as well as exact rendered-prefix matching. Newer models and APIs offer mechanisms for appending some configuration changes or discovering tools without altering the initial prefix, so the advice that tool changes *always* destroy the entire cache is too broad.

Do not assume caches are shared across developers simply because they have equal prompts. Provider isolation rules include organization, workspace (on applicable platforms), region and configuration. Respect those boundaries and permission requirements rather than trying to work around them for efficiency.

## Codex and Claude Code: what can you control?

Using a ready-made coding agent is different from implementing a model API client. The provider implements caching; the harness constructs requests, manages history and chooses cache settings. The team controls permitted tools, project instructions, workflow artifacts and how the work is divided.

You cannot guarantee a cache hit by telling an agent to cache AGENTS.md or CLAUDE.md. The file's contents must actually be included in an eligible stable prefix by the harness. Likewise, a subscription is not an API invoice: usage limits and savings need to be evaluated through the product's actual accounting.

For Claude Code, the [cost management documentation](https://code.claude.com/docs/en/costs) describes the /usage command and prompt-cache statistics, including input-token reuse, misses, warm/cold status and expected context rebuilds. The documented session cache summary covers the main conversation, not subagents. The [monitoring documentation](https://code.claude.com/docs/en/monitoring-usage) also describes separate OpenTelemetry token categories for cache reads and creation.

For OpenAI, the Responses API exposes cached-input token counts and, on supported models, cache-write counts. [Prompt cache diagnostics](https://developers.openai.com/api/docs/guides/prompt-caching/diagnostics) can compare responses to diagnose mismatched prefixes and settings on supported models. These API capabilities should not automatically be assumed to exist in every Codex CLI version or subscription mode.

In personal agent use, sensible task boundaries, compact project instructions, relevant tools and appropriately sized sessions matter more than building custom cache infrastructure.

## Observability: prove the savings

A useful token-weighted cache hit rate is:

```text
sum(cache-read input tokens) / sum(all input tokens)
```

Do not confuse it with the percentage of requests that received any cache hit. Do not average unweighted per-request percentages when the request sizes differ substantially.

Provider usage fields have different semantics:

| OpenAI Responses API | Claude Messages API |
| --- | --- |
| usage.input_tokens is total input | usage.input_tokens excludes cache reads and writes |
| usage.input_tokens_details.cached_tokens | usage.cache_read_input_tokens |
| usage.input_tokens_details.cache_write_tokens (when supported) | usage.cache_creation_input_tokens |

For Claude, add the read, creation and ordinary input fields to obtain total input. For OpenAI models with separate write counts, subtract read and write counts from total input before charging the ordinary rate. If the necessary counts are missing, do not claim an exact charge based on incomplete information.

See [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) and [Claude prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) for the corresponding usage fields and billing rules.

Track these measures by task class, configuration version and model where possible:

- Ordinary, read and write token volumes; actual cost and applicable TTLs.
- Latency, including time to first token where available.
- Number of calls, retries, subagent work and task duration.
- Accepted results, defects discovered after review, human verification and rework.

Use aggregate telemetry with appropriate access controls. Full prompts, tool outputs and code may be sensitive; raw prompt logging is not a prerequisite for measuring cache reuse.

### A high hit rate is not the goal

Compare two hypothetical workflows with equal quality:

| | Workflow A | Workflow B |
| --- | ---: | ---: |
| Input tokens | 1,000,000 | 100,000 |
| Cache hit rate | 90% | 50% |
| Cache-read tokens | 900,000 | 50,000 |
| Other input tokens | 100,000 | 50,000 |
| Input cost | $0.570 | $0.165 |

The illustration uses $3 per million ordinary tokens and $0.30 per million reads, ignoring separate write costs. Workflow B costs about 71% less despite its lower hit rate. The absolute token volumes matter.

The priority is quality and total cost per accepted change, not achieving an impressive cache percentage. Latency and cache reuse are diagnostic and optimization metrics. A shorter, relevant context may be preferable to a very large, well-cached one.

## Organizational adoption: make the configuration reproducible

For teams repeatedly performing similar tasks, it is useful to maintain versioned, shared configuration artifacts rather than allowing every workflow to reconstruct a different corporate prompt.

An illustrative repository layout:

```text
agent-config/
  corporate-policy.md
  workflows/
    code-review.md
    backend-feature.md
    frontend-feature.md
  tools/
    review-tools.json
    development-tools.json
```

This is an example of configuration organization, not a required Codex or Claude Code directory structure. A harness must explicitly load these files if it is to use them.

Different task classes can have different stable prefixes. A review workflow does not need every tool or development instruction merely because another workflow uses it. Progressive disclosure is compatible with caching when the harness adds relevant information later without changing earlier content. Exact interactions with MCP discovery, skills, compaction and model changes depend on the chosen implementation; this session did not benchmark those combinations.

A practical team decision is to compare configurations on a representative class of PR reviews before changing the default. Keep the same review criteria, task corpus, model and safety constraints as far as practicable. Compare token accounting, latency and the number and quality of accepted findings. Repeat sufficiently to distinguish cold starts from repeat reuse, and account for normal traffic intervals rather than relying solely on back-to-back requests.

An optional instruction for a coding agent helping improve a custom review harness:

```text
Inspect how the review request is assembled and identify which context
blocks are stable across PRs and which are request-specific.

Preserve instruction roles, authorization boundaries and review criteria.
Propose the smallest change that makes shared context deterministic and
puts changing task data after reusable context where supported.

Report which token usage fields are available. Compare the old and new
configuration on representative reviews, including finding quality,
cache reads and writes, total cost, and latency. Label missing usage
data instead of estimating it as zero.
```

The engineer remains responsible for choosing suitable task classes, retaining correct policies, approving tool access and deciding which quality/cost thresholds justify rollout. The agent can inspect request construction, propose changes, run comparisons and collect evidence. Do not authorize a wider toolset solely to avoid invalidating tool definitions.

This connects directly with the handbook topics corporate context, corporate source contracts, versioning, representative configuration regression suites, model routing by validated task class, progressive disclosure and total cost of accepted changes.

## Failure modes and when not to optimize

| Failure mode | Better response |
| --- | --- |
| A timestamp or request ID precedes large shared context | Move volatile information later or omit it if unnecessary. |
| Tools or document order change arbitrarily | Keep relevant configuration deterministic; inspect the effective request. |
| Cache expires between infrequent tasks | Consider longer TTL only if projected reuse justifies its higher write cost. |
| Sessions accumulate huge irrelevant history | Compact, retrieve on demand or start a new bounded task. |
| Context is frozen even when information becomes wrong | Refresh the source, accept a rebuild and revalidate. |
| Model settings or routing change | Check model-specific compatibility and actual reuse rather than assuming a hit. |
| Team tries to maximize cache hits by granting all agents all tools | Keep authorization and least privilege intact. |
| Dashboard shows high hit rate but costs rise | Review absolute token volumes, calls, output, writes and completed-task quality. |

For a one-off short request, a task with little repeated information, or a small team that already uses an efficient ready-made harness, deliberate cache engineering may add more complexity than value. Reduce unnecessary input, improve task clarity, use appropriate model routing, and shorten feedback loops first.

A real failure illustrates why quality must remain central. In its [April 2026 Claude Code postmortem](https://www.anthropic.com/research/april-23-postmortem), Anthropic described a caching optimization intended to remove older reasoning once a previously idle session was resumed. A bug removed prior thinking repeatedly instead of just once. The result included degraded continuity, repetition and missed cache reuse; Anthropic believed this explained reports of unexpectedly fast usage-limit depletion. The fix shipped April 10 in Claude Code v2.1.101. This is a documented production incident, not an illustrative experiment.

## Key takeaways

- Preserve useful shared prefixes so a model can potentially reuse intermediate computation across requests.
- Separate reusable instructions from volatile task data, but do not sacrifice freshness, security or relevance for caching.
- Understand the model/provider's actual cache boundaries, rates and lifetime behavior.
- Add up writes, reads, ordinary input, output and the other costs of work; use actual telemetry rather than assuming savings.
- Improve context design and caching together. Cheap irrelevant context is still irrelevant.
- At organizational scale, version configurations and compare cost and accepted outcomes on representative tasks.

## Sources / further reading

- OpenAI, [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) — checked December 16, 2026; mechanism, eligibility, pricing, TTLs and usage fields.
- OpenAI, [Prompt cache diagnostics](https://developers.openai.com/api/docs/guides/prompt-caching/diagnostics) — checked December 16, 2026; diagnosis of cache reuse across responses.
- OpenAI, [Observability and usage](https://developers.openai.com/api/docs/guides/agents-api/observability) — checked December 16, 2026; agent-level accounting and its limits.
- Anthropic, [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) — checked December 16, 2026; Claude API breakpoints, rates, retention, isolation and token accounting.
- Anthropic, [Manage costs effectively](https://code.claude.com/docs/en/costs) and [Monitoring](https://code.claude.com/docs/en/monitoring-usage) — checked December 16, 2026; Claude Code usage and telemetry.
- Anthropic, [An update on Claude Code quality reports](https://www.anthropic.com/research/april-23-postmortem) — April 2026 postmortem, inspected December 16, 2026.
- Yichao “Peak” Ji, Manus, [Context Engineering for AI Agents: Lessons from Building Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) — July 18, 2025; practitioner account of stable prefixes, append-only context and deterministic serialization.
- vLLM, [Automatic Prefix Caching](https://docs.vllm.ai/en/stable/features/automatic_prefix_caching/) — checked December 16, 2026; independent inference-engine explanation.

The API details and prices are a dated reference snapshot. The examples and proposed comparisons are illustrative; no live benchmark or proprietary repository experiment was performed.
