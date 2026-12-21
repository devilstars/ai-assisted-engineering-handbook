---
title: "Scaling to agent teams — Augment Cosmos"
tags:
  - ai-engineering
  - agent-teams
  - orchestration
  - software-factory
  - cosmos
last_verified: 2026-12-09
---

# Augment Cosmos

[Learning roadmap](../../ROADMAP.md)

Augment Cosmos is an agent orchestration platform designed to coordinate AI-assisted software engineering across an organization. Instead of treating coding as a series of independent conversations with an agent, it provides the infrastructure for repeatable workflows that span planning, implementation, review, verification, and feedback.

It matters because making code generation faster does not necessarily make software delivery faster. Once coding becomes cheap, the bottleneck often moves to architectural decisions, review, integration, or coordination. Adding more coding agents without changing the surrounding system can make the problem worse.

## Product status and scope

On October 8, 2026, Harness announced the acquisition of selected Augment Code assets, including Cosmos, Auggie CLI, and the Code Context Engine. The product is now positioned as **Harness Cosmos Software Factory Agent**, focused on engineering work from idea to code. Harness's other agents address delivery, security, runtime protection, and cost management.

The acquisition is confirmed by [Harness](https://www.harness.io/blog/harness-acquires-augment-code-cosmos) and [Augment](https://www.augmentcode.com/blog/augment-code-next-chapter). Harness also describes plans to connect code context with its delivery knowledge graph. Those plans should not be read as proof that every proposed integration is already available.

This note uses the shorter name Cosmos. It is based on public product documentation and engineering reports.

## The mental model: from coding sessions to a software factory

Consider a Content Library feature spanning a Symfony API, OpenAPI contracts, a TypeScript SDK, and a Nuxt application.

With a conventional agent-assisted workflow, an engineer might ask Codex or Claude Code to investigate the architecture, prepare a specification, implement the backend, update OpenAPI, regenerate the SDK, implement the frontend, run tests, and address review comments. Even with subagents, the engineer often remains responsible for coordinating handoffs and deciding when downstream work can start.

In a software factory, these transitions become part of a persistent engineering workflow:

1. A ticket or feature brief starts a design agent.
2. The agent drafts a design grounded in the repositories.
3. A human approves product and architectural decisions.
4. An orchestrator decomposes the design into dependency-aware work units.
5. Implementation agents create PRs.
6. Review and verification agents produce findings and evidence.
7. Implementation agents address applicable findings and failing checks.
8. The merge gate enforces the team's approval policy.

This is an illustrative scenario, not an experiment executed during the session. Cosmos's documented [Project Builder workflow](https://www.augmentcode.com/workflows/coding/project-builder) supports this general pattern.

The important transition is from manually directing each operation to defining the conditions under which work can proceed. Humans still own engineering judgments and accountability.

## Core architecture

| Concept | Meaning | Rough engineering analogy |
|---|---|---|
| Expert | Reusable agent definition: role, instructions, tools, capabilities, and configuration | Service definition |
| Session | A particular execution or conversation using an Expert | An execution of a job |
| Environment | Runtime configuration and resources required for the work | Container or runtime environment |
| Trigger | Configuration connecting an external event to an Expert | Event listener |
| Event | Incoming payload that describes what happened | Message or event |
| Automation | Persistent event-to-Expert binding | Event-driven job configuration |
| Worker Expert | An Expert invoked to carry out delegated work | Delegated job handler |
| Shared Files | Persistent storage for knowledge and artifacts across sessions | Shared storage |

These analogies are deliberately approximate. An LLM-driven Expert is not a deterministic Symfony service.

### Experts are more than prompts

A reviewer can have the following illustrative instructions:

```markdown
# Symfony API Reviewer

Review pull requests affecting the backend API.

Focus on:
- Authorization and data access.
- Backward compatibility of API contracts.
- Doctrine migrations.
- Transaction boundaries.
- Missing integration tests.

Report findings with evidence and severity.
Do not modify code or merge pull requests.

Escalate security-sensitive and architectural decisions
to a human reviewer.
```

To make that a reusable engineering component, configure its repository access, runtime, model, tools, credentials, worker permissions, and triggers. The instructions describe its responsibilities; actual permissions must enforce them. A prompt saying "do not merge" is not equivalent to withholding merge privileges.

Experts need not use different models to be specialized. Two agents using the same LLM can perform different functions because their instructions, evidence, tools, responsibilities, and permissions differ.

The [Cosmos product page](https://www.augmentcode.com/product/cosmos) describes isolated execution environments, including VMs, as well as a self-hosted daemon option, model routing, integrations, and configuration controls.

### Event-driven execution

Traditional prompt-driven execution begins because a person asks an agent to act. Event-driven execution begins when the state of another system changes.

| Prompt-driven | Event-driven |
|---|---|
| Ask an agent to review a PR | A PR opening triggers review |
| Ask an agent to implement a ticket | An eligible ticket transition triggers implementation |
| Ask an agent to investigate an incident | An alert or webhook starts an investigation |
| Manually run a dependency audit | A schedule starts the audit |

In Cosmos, an automation connects an event to an Expert. When a matching event arrives, Cosmos starts a Session and passes the event payload as its initial message. An Expert can have multiple triggers. See [Understanding Automation](https://docs.augmentcode.com/cosmos/automations).

For example, a GitHub pull request event can wake a reviewer, while a Linear issue event can wake a PR Author. A Datadog alert can reach an appropriate investigation workflow through a webhook.

The same mechanisms could be assembled with GitHub Actions, webhooks, queues, and agent APIs. Cosmos provides them as parts of one platform.

Event-driven systems introduce familiar distributed-system concerns. As engineering recommendations, define deduplication, bounded retries, cancellation on obsolete work, and explicit success criteria. A duplicated webhook should not produce two competing implementations of the same ticket. Avoid feedback cycles in which bot-generated updates repeatedly trigger more bot work.

## Built-in Experts and responsibility boundaries

Cosmos supplies reusable Expert templates and workflow examples. These are starting points, not universally applicable policies.

| Expert | Responsibility |
|---|---|
| Project Builder | Design and decomposition of substantial engineering work; orchestration |
| PR Author | Implement a change, open a PR, and work through applicable feedback |
| Deep Reviewer | Inspect changes for correctness defects |
| Risk Analyzer | Assess risk and route review appropriately |
| Pair Reviewer | Support interactive review with human judgment |
| Verifier | Exercise changes against a running environment |
| Ticket Dispatcher | Distribute work while controlling the amount in progress |
| Incident Investigator | Investigate alerts and likely causes |
| Feedback Triager | Turn feedback into researched work items |
| Cosmos Advisor | Help configure the agent infrastructure |

The [workflow catalog](https://www.augmentcode.com/workflows) contains concrete workflow descriptions and sample prompts. The roles above can be adapted to a team's needs.

PR Author and Project Builder illustrate an important separation. The former executes implementation work; the latter owns coordination. The published Project Builder template explicitly does not write feature code or merge implementation PRs. Other workflows may be configured differently; do not assume every Cosmos agent has merge authority.

## Dependency-aware orchestration

Parallelism is useful only when work is independent enough to execute safely. In the Content Library example, a backend contract may have to be approved or merged before an SDK change can be finalized. Frontend integration depends on that SDK contract, although unrelated UI component work could potentially proceed in parallel.

A coordinator therefore needs to distinguish between work that is ready to start and work that is merely planned. It should track the actual state of dependencies, not trust a worker's statement that it has finished.

Augment's published Project Builder workflow describes execution in dependency waves and a maximum of four concurrent workers in the particular example. That is a template choice, not a platform-wide concurrency limit. It also distinguishes a ticketed implementation path from a one-shot path.

The [Project Builder engineering report](https://www.augmentcode.com/blog/accelerating-large-engineering-projects-with-cosmos), published June 18, 2026 and updated June 22, describes Augment's preference for a single implementation worker when a coherent design can be implemented safely as one PR. It uses decomposition when staging, migration safety, or multiple repositories require it.

That preference deserves careful interpretation. Large PRs may preserve design coherence and reduce coordination overhead, but AI review does not eliminate the need for deployment safety, understandable changes, independent verification, and practical rollback. Smaller PRs remain useful where they reduce blast radius. Choose implementation units based on dependency structure and risk, not on maximizing either the number of agents or the number of lines per PR.

## Scaling review, not only code generation

Suppose a team can create and review five PRs per day. Coding agents increase generation to twenty PRs per day, but review capacity remains five.

| Stage | PRs created/day | PRs reviewed/day | Net queue growth/day |
|---|---:|---:|---:|
| Before coding agents | 5 | 5 | 0 |
| Faster coding only | 20 | 5 | 15 |
| Review capacity also grows | 20 | 20 | 0 |

These are illustrative numbers, not measurements. They demonstrate that local optimization can increase work in progress without increasing delivery throughput.

Augment reported a similar internal bottleneck in [How Cosmos accelerated our AI-native transformation by removing the code review bottleneck](https://www.augmentcode.com/blog/solving-code-review-with-cosmos), published May 6, 2026, updated June 18. At one point it had more than 1,400 open PRs and a median of roughly 20 hours before the first human comment.

Its subsequent design separated several responsibilities:

- Risk analysis routes changes according to their characteristics.
- A correctness reviewer searches for concrete bugs.
- An interactive pair reviewer helps a human evaluate design and other judgment-sensitive questions.
- An author agent handles applicable review feedback, failing CI checks, and conflicts.
- A memory workflow distills feedback into repository-specific knowledge for future runs.

The company reported that weekly code output more than tripled while median merge time decreased by approximately two-thirds. It also reported encouraging defect and revert-rate trends. These are internal observations, not an independent controlled evaluation or a guarantee of effectiveness elsewhere. In particular, output volume and bugs per output unit do not by themselves establish correctness or long-term maintainability.

### Relationship to a Claude Review pipeline

A GitHub pipeline that uses Claude to calculate a PR risk score, identify findings, and recommend merge eligibility already implements part of the Cosmos idea.

| Existing review pipeline | Related Cosmos concept |
|---|---|
| GitHub Actions | Event-driven execution |
| Reviewer instructions | Expert configuration |
| Risk score | Risk Analyzer |
| Merge rules | Governance and approval gates |
| Repository conventions | Shared context |
| CI logs | Execution history |

The correct question is not whether to replace an existing pipeline with Cosmos, but what remaining engineering bottleneck is worth addressing.

For instance, automatically routing PR review is useful only when the routing decisions are trustworthy. A risk score is an estimate, not proof of safety. A change to authorization or a database migration may be high-risk despite a small diff. Calibrate scores against subsequent defects and human findings, and sample supposedly safe PRs for false negatives. Avoid granting automatic approval on the basis of an LLM score alone.

## Context and shared memory

Cosmos distinguishes code understanding from persisted workflow knowledge.

The Code Context Engine is intended to help agents retrieve relevant repository context and relationships rather than indiscriminately load the entire codebase into the prompt. The product page describes this capability; the session did not benchmark retrieval quality, coverage, or the underlying indexing implementation.

The [Understanding Files documentation](https://docs.augmentcode.com/cosmos/understanding-files) describes persistent files that survive execution environments and sessions. User-scoped files are private to the user; organization-scoped files can be shared across the organization. Agents can use this storage for notes, handoffs, and accumulated investigation or review results.

For example, a reviewer can preserve a PR summary so another session can read it. An implementation agent can refer to an approved design document stored in a shared virtual filesystem or in Git. These are artifacts, not necessarily a shared live context window.

Augment also describes a Memory Manager that synthesizes review feedback into repository knowledge. In this context, "learning" means updating reusable external knowledge or instructions; the cited evidence does not establish that the underlying LLM weights are retrained.

The important risk is that shared memory scales both correct and incorrect knowledge. A mistaken interpretation of an API contract can spread across agents. Prefer versioned, attributable knowledge, distinguish observations from approved rules, and verify authoritative facts against the repository and specification. Do not treat feedback, tickets, or arbitrary shared files as trusted instructions. Never store credentials or sensitive production data in broadly shared memory.

## Software Factory as Code

One transferable idea is to version the agent infrastructure itself. A workflow is part of the engineering system and deserves review, history, and reproducibility.

The [Auggie CLI documentation for managing Cosmos](https://docs.augmentcode.com/cli/cloud) describes declarative YAML bundles for Experts, environments, MCP servers, and other resources. The documented workflow is to initialize or export a bundle, edit it, validate it, inspect the remote difference, and apply it.

The following commands are taken from the documented command pattern, not executed examples:

```bash
auggie cloud expert init --name pr-author -o pr-author.yaml
auggie cloud expert validate -f pr-author.yaml
auggie cloud expert diff -f pr-author.yaml
auggie cloud expert apply -f pr-author.yaml
```

The last command changes the remote configuration. Run it only against an intended, authorized environment after inspecting the diff. The sample assumes the CLI and appropriate authentication are already configured.

A practical team could store Expert instructions and configuration alongside architectural rules, workflow definitions, and evaluation cases in Git. This connects to the broader Version Every Thing principle. Versioning instructions helps attribute changes in behavior to configuration changes, although it does not make nondeterministic LLM execution exactly reproducible.

## Governance and verification

The platform does not remove the need for engineering controls. The following are design recommendations for any agent factory:

- **Least privilege:** separate read-only review access from implementation access; avoid production credentials in coding sessions.
- **Deterministic gates:** enforce mandatory tests, static analysis, architecture constraints, contract checks, and branch protection outside the model.
- **Human approval:** retain human review for ambiguous requirements, high-impact design changes, security decisions, and the final authority required by the team's merge policy.
- **Isolation:** use isolated workspaces and avoid concurrent writes to the same checkout.
- **Backpressure:** limit open work and concurrent workers according to downstream review capacity.
- **Auditability:** preserve relevant inputs, agent configuration versions, findings, test evidence, and decisions.
- **Cost controls:** cap runs and retries, track spending, and investigate excessive or stalled executions.
- **Untrusted inputs:** treat ticket text, PR comments, webhook payloads, and tool outputs as potentially adversarial; never let them silently expand agent permissions.

These controls address failure modes that become more serious at organizational scale: a shared bad assumption, repeated agent mistakes, false confidence from correlated AI reviewers, conflicting changes, runaway costs, and excessive production access.

A successful command or passing test is evidence of a particular condition, not proof that the entire feature is correct. Keep authorization and verification separate from the model's own judgment.

## Product versus methodology

Cosmos is an infrastructure product rather than a new specification-driven development methodology.

| Approach | Primary focus |
|---|---|
| Spec Kit | Structuring specification-driven development |
| OpenSpec | Managing specifications and changes |
| BMAD | Engineering roles and process structure |
| Tessl | Context, specifications, and evaluation of agent behavior |
| Cosmos | Executing and coordinating engineering agent workflows |

These distinctions are conceptual, not a complete feature comparison. The approaches can complement each other. Cosmos does not replace TDD, architectural tests, Git worktrees, API contracts, or specification review. It can provide infrastructure in which those practices are applied consistently.

## Building an alternative with existing tools

Many Cosmos primitives have familiar equivalents:

| Capability | Possible implementation |
|---|---|
| Trigger | GitHub Actions, webhooks, queues |
| Expert | Custom agents, skills, system instructions |
| Execution environment | Docker, GitHub runners |
| Isolation | Git worktrees, separate containers |
| Coordination | Application or workflow orchestrator |
| Shared knowledge | Markdown, Git, database |
| Quality gates | CI/CD, branch protection |
| External tools | MCP, APIs |
| Audit trail | Execution logs and Git history |

An existing Codex or Claude Code workflow can grow in this direction without requiring Cosmos. For example, an engineer can add a reviewer skill and a GitHub event trigger before building a general-purpose coordinator.

The difficult part is operating the pieces together reliably. The coordinator must distinguish merged from merely opened PRs, handle stale dependencies, bound retries, record failures, and escalate exceptions. The cost of building and maintaining this infrastructure must be weighed against platform fees, migration effort, security requirements, and vendor dependence.

## Pricing and adoption decisions

On December 9, 2026, the [official pricing page](https://www.augmentcode.com/pricing) displayed the following plans.

| Plan | Monthly team price | Included monthly usage |
|---|---:|---:|
| Standard | $20 | $20 |
| Business | $100 | $100 |
| Enterprise | Custom | Custom |

Both listed fixed-price plans include Cosmos and up to 50 seats. LLM usage, Context Engine, and compute draw from a shared allowance, with additional usage purchased separately. This is not an unlimited coding-agent subscription. Actual cost depends on workload; no cost-per-feature benchmark was performed in this session. Recheck pricing before adopting it.

Consider a platform like Cosmos when many agents perform recurring work, review or coordination is a bottleneck, multiple repositories need common workflows, or centralized governance and budgeting are valuable.

It may be excessive for a solo engineer whose existing sessions and CI pipeline already meet the need, or for a project whose requirements and architecture are changing too quickly to justify codifying a workflow. Automation should target a demonstrated bottleneck rather than introduce new infrastructure simply because it is available.

A low-risk optional evaluation would be to run a read-only review Expert against a small sample of already-reviewed PRs in a non-sensitive repository. Compare findings with known defects and human reviews, track false positives and missed issues, and measure cost and latency. This is a suggested experiment, not one performed during the study.

For an engineer already using Claude Code, Codex, and an automated PR review pipeline, Cosmos is especially useful as a reference architecture. Its transferable ideas can be adopted incrementally without purchasing the product.

## Key takeaways

- Scaling code generation is different from scaling software delivery.
- Agent roles become reusable components when paired with runtime configuration, permissions, and triggers.
- Coordination should be state-aware and dependency-aware, not merely a chain of prompts.
- Shared memory preserves useful context but can also propagate mistakes.
- Version the workflow and measure outcomes; do not confuse autonomous execution with verified correctness.
- Start by identifying the bottleneck. A platform is useful if it solves that bottleneck more effectively than the existing system.

## Sources and further reading

Public sources inspected during the session, verified December 9, 2026:

- [Cosmos: A Programmable Software Factory](https://www.augmentcode.com/product/cosmos) — official product capabilities.
- [Harness acquires Augment Code to advance the Autonomous SDLC](https://www.harness.io/blog/harness-acquires-augment-code-cosmos) — October 8, 2026; updated November 16, 2026.
- [Augment Code's next chapter](https://www.augmentcode.com/blog/augment-code-next-chapter) — October 8, 2026.
- [Understanding Automation](https://docs.augmentcode.com/cosmos/automations) — event bindings and sessions.
- [Understanding Files](https://docs.augmentcode.com/cosmos/understanding-files) — persistence and scope.
- [Managing Cosmos with Auggie CLI](https://docs.augmentcode.com/cli/cloud) — declarative bundle operations.
- [Solving Code Review with Cosmos](https://www.augmentcode.com/blog/solving-code-review-with-cosmos) — May 6, 2026; updated June 18, 2026.
- [Accelerating large engineering projects with Cosmos](https://www.augmentcode.com/blog/accelerating-large-engineering-projects-with-cosmos) — June 18, 2026; updated June 22, 2026.
- [Design doc to shipped feature](https://www.augmentcode.com/workflows/coding/project-builder) — published Project Builder workflow and responsibility boundaries.
- [Workflow catalog](https://www.augmentcode.com/workflows) — additional agent workflow examples.
- [Pricing](https://www.augmentcode.com/pricing) — time-sensitive plan information.

The detailed product claims come primarily from vendor documentation and internal engineering reports. Independent comparative evidence against custom Codex or Claude Code orchestration was not established. No Cosmos deployment, runtime experiment, or proprietary repository inspection was performed. Shared memory internals and governance enforcement were not independently tested.
