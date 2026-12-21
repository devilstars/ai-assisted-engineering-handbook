---
title: "Specification-based delivery — Deferred context disclosure"
tags:
  - ai-engineering
  - specification-based-delivery
  - context-engineering
  - agent-skills
  - coding-agents
last_verified: 2026-12-03
---

# Deferred context disclosure

[Learning roadmap](../../ROADMAP.md)

Deferred context disclosure is the practice of giving an AI agent information when it becomes necessary for a particular task, decision or delivery stage, rather than loading everything at the beginning. It matters because a well-documented software project can contain far more information than an agent needs to make its next engineering decision.

The goal is not to write less documentation. It is to distinguish **information available to an agent from information actually loaded into its working context**. A repository can contain hundreds of specifications, architectural decisions, contracts and workflows without requiring every agent to read them for every change.

In specification-based delivery, this becomes especially important as requirements, designs, plans, implementation tasks and verification artifacts accumulate. The engineer must manage not only what these artifacts contain, but also when and by whom they are consumed.

## Mental model: the same task with two context strategies

Consider an illustrative monorepo with a Symfony backend, Nuxt frontend, shared SDK and component library. The current task is to implement an endpoint that archives Content Library items. This is a hypothetical example, not an experiment or a description of a real employer's repository.

The repository contains documentation like this:

```text
AGENTS.md
docs/
  architecture.md
  authorization.md
  database-conventions.md
  api-conventions.md
  frontend-conventions.md
  sdk-conventions.md
  release-process.md
specs/archive-content/
  requirements.md
  technical-design.md
  api-contract.yaml
  implementation-plan.md
  acceptance-criteria.md
```

### Eager context loading

A broad instruction might be:

> Read all project documentation, architecture rules, specifications, implementation plans and conventions. Then implement the archive endpoint.

The agent may read frontend conventions, SDK generation instructions and release procedures even though the current task is entirely backend work. The documents may all be accurate; their relevance to the current decision is the issue.

### Deferred context disclosure

A more targeted instruction would be:

> Implement the backend endpoint for archiving Content Library items. Before implementation, read the approved requirements, relevant technical design, API contract, authorization rules, applicable backend conventions and acceptance criteria. Consult database conventions if a schema change is required. Do not implement SDK or frontend changes; those belong to subsequent tasks. If a change would affect a downstream contract, identify the impact rather than silently expanding the task.

The agent still has access to the repository. What changes is the strategy for loading information.

```text
Eager loading
  All documentation ───────────────> Backend implementation

Deferred disclosure
  Required rules and contracts ────> Backend implementation
  Migration rules ── if needed ────> Backend implementation
  SDK/UI/release details ──────────> Later tasks, unless relevant now
```

The second approach does not mean ignoring frontend compatibility. If the endpoint changes a shared contract, that compatibility information becomes relevant immediately. The distinction is between information needed to respect a boundary and information needed to implement work beyond that boundary.

## Terminology and scope

Deferred context disclosure is used here as a working engineering term, not as the name of a formally standardized methodology.

Several established concepts help explain it:

| Concept | Meaning |
|---|---|
| Context engineering | Designing and managing the information supplied to a model during its work. |
| Progressive disclosure | Revealing information gradually, commonly from a short overview to more detailed instructions and references. |
| Just-in-time context | Retrieving information close to the moment it is needed. |
| Lazy loading | Loading a resource only when required rather than eagerly. |
| Deferred context disclosure | Deliberately postponing the delivery of context until a relevant task, stage or condition. |

These concepts overlap. Progressive disclosure often describes the depth of information loaded, whereas deferred disclosure in a delivery workflow also concerns timing, responsibilities and stage transitions. This is a useful distinction, not a universal taxonomy.

Anthropic's [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) (29 September 2025) describes just-in-time retrieval through lightweight references, file paths and tools, as well as hybrid approaches in which essential information is supplied upfront and other information is retrieved dynamically. It also discusses the costs of runtime exploration and the need for effective navigation.

## Why a large context window does not eliminate the problem

### Capacity is not the same as effective use

A model's ability to accept a large number of tokens does not guarantee that it will use every relevant detail equally well. [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/) (2024) demonstrated that performance in the evaluated tasks depended on where relevant information appeared within long inputs.

The study used earlier generations of models. It is evidence that context organization can matter, not a quantitative prediction about current Codex or Claude Code performance.

### Irrelevant information can steer decisions

Imagine the backend implementation agent reads a frontend design proposing optimistic updates. It might start changing backend response semantics specifically for that UI even though the approved API contract does not require the change.

The issue is not only wasted tokens: information can encourage scope expansion or premature decisions. Keeping the current responsibility explicit helps the agent focus on the approved contract while still investigating relevant dependencies.

### Retrieval itself has a cost

Loading unnecessary documents can increase input processing, consume working context and bring context compaction closer. Depending on caching, pricing and the harness, it may also increase cost or latency.

Deferred loading has its own costs: searching, tool calls, reading files, and the risk that the agent fails to find or recognize an important dependency. A complicated documentation hierarchy can be worse than a straightforward set of short documents.

The objective is therefore **sufficient, relevant, timely context**, not the smallest possible prompt.

## Four categories of context

The following classification is an engineering recommendation developed in the session, not a vendor standard.

| Category | When to load | Examples |
|---|---|---|
| Always-on | From the beginning of applicable work | Tenant isolation, security boundaries, architectural invariants, essential project rules. |
| Stage-specific | When the current delivery stage or task begins | Approved requirements, technical design, API contract, acceptance criteria. |
| Conditional | Before making a decision affected by a particular condition | Migration conventions, caching rules, external service contracts. |
| Discoverable | When investigation or implementation requires it | Existing code, tests, historical ADRs and examples. |

Always-on does not mean copying the entire architecture manual into every prompt. It means making essential rules reliably available before decisions they constrain. Detailed explanations can live in separate references.

For example, tenant isolation should not be deferred until a reviewer finds a security problem. Detailed migration procedures can be deferred until schema modification becomes relevant. If the agent must decide whether to modify the schema, any rules that constrain that decision must be loaded before the decision, not afterwards.

A useful test is: **Could the absence of this information cause a wrong or unsafe decision before the agent realizes it needs the information?** If so, relying only on optional discovery is risky.

## Applying disclosure to specification-based delivery

A specification-based workflow has stages with different inputs, responsibilities and outputs. That creates a natural opportunity to manage context deliberately.

The following sequence is illustrative; projects may combine stages or use different artifacts.

| Stage | Context needed | Output |
|---|---|---|
| Specification | Business requirements, domain rules, existing behavior and relevant constraints | Approved specification |
| Technical design | Approved specification, architecture, existing contracts and dependencies | Technical design |
| Implementation planning | Specification, design, dependencies and delivery constraints | Implementation tasks |
| Implementation | Current task, applicable requirements, approved design and contracts, acceptance criteria, code and tests | Working implementation |
| Verification | Authoritative requirements, acceptance criteria, implementation diff and relevant tests | Verification evidence |

The point is not to hide earlier artifacts from later stages. It is to avoid making every stage consume the entire history by default. An implementation task can be concise, provided that it points to authoritative requirements and contracts and makes important constraints discoverable before implementation decisions are made.

A detailed implementation task is not automatically a replacement for the functional specification. It may omit edge cases, cross-cutting requirements or the reason behind a constraint. Whether the entire specification must be read depends on its size, the scope of the task and how reliably the task identifies relevant sections. For a small feature, reading the entire specification may be simpler and safer.

### Independent verification

A reviewer does not necessarily need the complete conversation in which the implementation agent developed its solution. Instead, it can start from approved requirements, acceptance criteria, the actual Git diff and relevant tests.

For example:

> Review the archive endpoint against the approved requirements, API contract, authorization rules and acceptance criteria. Inspect the actual diff and relevant existing behavior. Identify missing cases, contract violations and security regressions independently. Report findings with evidence before reading the implementation agent's explanation, unless additional context is necessary to resolve an ambiguity.

This reduces the opportunity for the implementing agent's rationale to anchor the reviewer. It does not guarantee independence or correctness. A reviewer still needs relevant approved design decisions and must be able to request missing information. A fresh session or separately scoped subagent is more suitable if previous implementation discussion should not be in the reviewer's initial context.

The broader lesson is that disclosure can influence the quality of engineering decisions and verification, not just token consumption.

## Implementing the approach with repository documentation

Start with ordinary Markdown files and a predictable directory structure. A short instruction file can act as a context router: it contains essential rules and tells agents where and when to obtain more detailed information.

For example, a section in `AGENTS.md` for Codex could be:

```markdown
## Project documentation

Always preserve tenant isolation and API backward compatibility.

Before implementing a task, read its approved requirements,
relevant design, contracts and acceptance criteria.

Consult additional documentation when applicable:

- API changes: docs/api-conventions.md
- Authorization decisions: docs/authorization.md
- Database schema decisions: docs/database-conventions.md
- SDK changes: docs/sdk-conventions.md
- UI changes: docs/frontend-conventions.md

Do not load unrelated documentation by default.

Before changing or making decisions about an architectural
boundary, read the documentation governing that boundary.

If required context is missing or conflicts with the approved
specification, report the issue rather than inventing a rule.
```

This is an illustrative instruction, not a tested configuration. For Claude Code, use the corresponding project instructions in `CLAUDE.md` or a deliberately configured shared-instruction arrangement; do not assume that both tools automatically load the same instruction file.

The router performs two jobs: it communicates mandatory rules and gives agents reliable navigation instructions. A rule about when to consult authorization documentation must include decisions affecting authorization, not merely tasks explicitly titled “authorization changes.”

No MCP server, embedding database, retrieval service or custom plugin is necessary to start. Existing code search and file-reading tools are often enough. More advanced retrieval may make sense if documents are distributed across systems or conventional navigation is demonstrably inadequate.

## Native progressive disclosure through Agent Skills

The [Agent Skills specification](https://agentskills.io/specification) describes a layered mechanism for making reusable instructions available without loading all their content upfront.

| Level | Information | Typical loading point |
|---|---|---|
| Metadata | Skill name and description | Discovery, before activation |
| Instructions | Full `SKILL.md` content | When the skill is activated |
| Resources | Additional references, templates and scripts | When the activated workflow requires them |

A skill description is important because it helps the agent recognize when the skill is relevant. The full instructions explain the procedure and direct the agent to supporting resources. Optional reference files are not supposed to be mandatory reading for every invocation.

Both Codex and Claude Code support this general pattern, as described in [OpenAI's Build skills documentation](https://learn.chatgpt.com/docs/build-skills) and [Claude Code's Skills documentation](https://code.claude.com/docs/en/skills). The session also identified an important Claude Code exception: skills explicitly preloaded into subagents can have their full contents injected at startup rather than discovered and loaded progressively.

These are product-dependent behaviors; the portable specification describes the pattern, not a guarantee that every harness uses identical loading, selection, permission or context-budget rules. Consult the current product documentation before relying on exact runtime behavior. No particular CLI release or flags are required by the approach described here.

Skills are useful for reusable procedures such as specification review, API compatibility checks or release verification. They are not a replacement for mandatory project invariants. A security rule that must apply to every relevant task should not depend solely on an optional skill being selected.

## Important distinctions and failure modes

| Deferred disclosure is not… | Why it matters |
|---|---|
| Context isolation | An agent may still read other accessible files. A separate context may be needed for independent review. |
| Access control | Omitting a reference does not protect secrets. Use permissions, sandboxing and appropriately restricted tools. |
| Context eviction | Once a document has been read, moving to a later stage does not automatically remove it from the conversation context. |
| Guaranteed instruction compliance | An instruction to read a document does not prove that the agent read, understood or applied it. |

Other common failures include hiding necessary constraints behind vague triggers, relying on stale indexes or broken links, creating excessively deep reference hierarchies, and allowing implementation tasks to drift away from authoritative specifications.

Keep the navigation shallow and explicit. Prefer one authoritative source for a rule rather than duplicating slightly different versions across many instructions. If context is missing, conflicting or difficult to discover, the agent should surface that problem before making a consequential decision.

The human engineer remains responsible for deciding which invariants are non-negotiable, which artifacts are authoritative, what constitutes an acceptable stage result and what permissions agents receive. Routine discovery, reading relevant references, implementation within an approved scope and collecting verification evidence can be delegated.

## When to use it — and when not to

For a small bug fix in a small repository, a clear prompt plus ordinary code exploration may be enough. Creating a context manifest, several skills and a separate session for each tiny change would add unnecessary overhead.

The approach becomes more attractive in a large monorepo, a project with many reusable workflows, multi-stage specification-based delivery, work spanning distinct architectural boundaries, or independent agent review.

Start with a short instruction file, explicit references and a sensible documentation structure. Add more elaborate routing or isolated stages only when there is a concrete problem to solve. Conversely, never defer a critical security or compatibility constraint merely to save tokens.

## Evaluating whether it helps

The session established the conceptual approach but did not execute a coding-agent experiment or measure its effectiveness. The following is an optional practical evaluation, not a required lab.

Take a representative task and compare a broad-context instruction with a targeted-context instruction using the same model, repository snapshot, permissions and acceptance criteria. Keep the runs separate to avoid carrying context from one to the other. Compare:

- Whether the agent discovered and respected all relevant requirements and invariants.
- Whether it modified unrelated files or crossed architectural boundaries unnecessarily.
- Whether tests and independent review reveal missing behavior or regressions.
- Which documents were actually read, where observable, and whether required context was missed.
- Token usage, tool calls, latency and cost, where reliable measurements are available.

A smaller context is not a success if the implementation becomes less correct. Likewise, a single successful run does not establish that the approach is consistently better. Repeat representative tasks if the decision warrants the effort.

## Takeaway

When designing an agent-assisted delivery workflow, separate four questions:

1. What must the agent know?
2. When must it know it?
3. How will it find the information?
4. How will we verify that it used the information correctly?

Deferred context disclosure primarily answers the second question, but depends on the other three. Treat context delivery as an engineering design decision: provide critical constraints early, reveal relevant detail before the decision it affects, and verify outcomes against authoritative artifacts.

## Sources / Further reading

- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), 29 September 2025. Just-in-time retrieval, hybrid context strategies and navigation trade-offs.
- Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://aclanthology.org/2024.tacl-1.9/), *Transactions of the Association for Computational Linguistics*, 2024. Evidence about sensitivity to information position in long inputs; not a benchmark of current coding agents.
- [Agent Skills Specification](https://agentskills.io/specification), living specification, consulted during the session on 3 December 2026. Metadata, instructions and resource disclosure.
- OpenAI, [Build skills](https://learn.chatgpt.com/docs/build-skills), living documentation, consulted during the session on 3 December 2026.
- Anthropic, [Claude Code — Skills](https://code.claude.com/docs/en/skills), living documentation, consulted during the session on 3 December 2026.

Source coverage: the session also discussed a purported July 2026 preprint on progressive disclosure in long-context agents. Its bibliographic details and reported findings could not be independently substantiated during preparation of this note, so they are not used as evidence here. The classification, workflow examples and evaluation suggestions above are engineering recommendations rather than experimentally established results. The source-check date records the session date; living product documentation may change.
