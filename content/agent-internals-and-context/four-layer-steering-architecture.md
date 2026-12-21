---
title: "Four-layer steering architecture"
tags:
  - ai-engineering
  - coding-agents
  - context-engineering
  - harness-engineering
  - agent-steering
last_verified: 2026-12-01
---

# Four-layer steering architecture

[Learning roadmap](../../ROADMAP.md)

Four-layer steering architecture is a way to guide AI coding agents by separating persistent project rules, task-specific specifications, reusable working procedures, and automated controls. It matters because an agent can understand a task correctly while still violating project conventions, skipping a required workflow, or claiming completion without verification.

Instead of trying to prevent every failure by writing a longer prompt, we organize the environment in which the agent works. The engineer defines the boundaries, desired outcomes, and verification mechanisms; the agent has freedom to make implementation decisions within those boundaries.

The four-layer framing uses rules, specs, skills, and hooks. This is a practical engineering interpretation, not a formal industry standard.

## The mental model

| Layer | Question it answers | Typical artifacts | Lifetime |
| --- | --- | --- | --- |
| 1. Rules and invariants | What must remain true across tasks? | `AGENTS.md`, `CLAUDE.md`, scoped rules | Many tasks |
| 2. Specifications | What must this change achieve? | Task description, acceptance criteria, API contract | A task or feature |
| 3. Skills | How do we perform this kind of work? | `SKILL.md`, references, reusable scripts | Many related tasks |
| 4. Hooks and enforcement | What happens automatically, and what cannot be allowed? | Lifecycle hooks, permissions, sandbox, CI gates | Execution events and integration boundaries |

This is separation of concerns applied to agent steering. The layers are complementary, not a strict execution sequence or an instruction-precedence hierarchy. A skill may run during implementation or review; a hook may fire before a tool call, while a specification remains relevant throughout the task.

The fourth layer is used here in a broader engineering sense: hooks are one mechanism, while permissions, sandboxing and required CI checks are complementary controls. They are not all agent lifecycle hooks.

## A concrete example: archiving content in a monorepo

Consider an illustrative Symfony API, TypeScript SDK and Nuxt frontend. We want to archive a content item. This is a hypothetical scenario, not an experiment or a claim about a real employer's codebase.

Without a steering architecture, a developer might give the agent this prompt:

> Implement content item archiving. Follow the existing architecture, preserve API compatibility, check authorization, update OpenAPI, regenerate the SDK, update the frontend, write tests, run PHPStan and TypeScript checks. Do not edit generated files manually.

This is a reasonable prompt. The problem is that much of it applies to almost every API change. The developer must remember to repeat these instructions, and their presence does not guarantee execution.

With separate layers, the same work can be organized as follows:

| Layer | Responsibility in this example |
| --- | --- |
| Rules | Preserve tenant isolation and API compatibility. Do not manually edit generated SDK files. |
| Specification | Archiving hides an item from the active library without deleting it. Only authorized administrators can archive items within their tenant. |
| Skill | Follow the API-change workflow: inspect the backend and contract, implement and test the change, regenerate the SDK, and update affected consumers. |
| Enforcement | Run automated checks for authorization, static analysis, and generated SDK consistency. Require appropriate checks to pass before merging. |

The task prompt can now become much shorter:

> Implement content item archiving according to `docs/specs/content-archiving.md`. Use the API-change workflow. Report verification results and any unresolved requirements.

The short prompt works only if the relevant artifacts exist and the agent can discover or is explicitly directed to them. We have not eliminated the complexity; we have moved it into maintainable engineering artifacts.

## Layer 1 — Rules and invariants

Rules describe persistent project policy. They give the agent the context it needs to make acceptable decisions even when the current task does not repeat those requirements.

An **invariant** is a condition that must remain true after every valid change. A naming convention and tenant isolation can both be project rules, but their consequences differ. A naming violation may create maintenance friction; a tenant isolation violation can expose confidential data. An invariant written in Markdown is still only an instruction until backed by suitable implementation and verification.

An illustrative `AGENTS.md`:

```markdown
# Project instructions

## Architecture
- Preserve application boundaries.
- Keep business logic independent of HTTP controllers.
- Justify new dependencies.

## Invariants
- Never expose another tenant's data.
- Preserve existing public API compatibility.
- Do not edit generated SDK files manually.
- Do not use production data in local tests.

## Verification
- Run relevant tests after changes.
- Report failed or skipped checks.
- Do not weaken existing tests merely to make them pass.

## Decision boundaries
Ask before making breaking public contract changes,
introducing dependencies, or performing destructive operations.
```

This is deliberately not a detailed architecture manual or implementation recipe. It defines durable constraints and decisions that require human approval.

A useful test for inclusion is whether the rule will still matter across future tasks. A requirement to add an Archive button belongs in the specification; the complete release procedure belongs in a skill. Local conventions should be scoped to the relevant subsystem rather than loaded for every task.

### Loading and scope

Codex recognizes `AGENTS.md` and assembles guidance along its documented directory hierarchy at startup. Claude Code uses `CLAUDE.md` and additional instruction mechanisms, with nested instructions discovered as relevant directories are accessed. These are similar ideas, not identical loading semantics. Consult the current [Codex AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md) and [Claude Code extension overview](https://code.claude.com/docs/en/features-overview) when setting up a monorepo.

Do not assume that both tools automatically load the same files or that a deeper instruction can override a security boundary. Keep shared policy consistent and use tool-specific entry points where necessary. If a task conflicts with an invariant, the agent should surface the conflict rather than silently choose a convenient interpretation.

### Avoid an instruction encyclopedia

Adding a new global rule after every agent mistake creates an ever-growing context burden. It can also introduce contradictions or constrain tasks that do not need those rules.

Prefer short, durable instructions, scoped guidance for subsystem-specific conventions, and links to detailed material when relevant. Revisit instructions as models improve. [OpenAI's September 11, 2026 guidance on skills and prompts](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) explicitly recommends removing unnecessary micromanagement and avoiding mandatory reading of irrelevant documents.

## Layer 2 — Specifications

A specification describes the intended outcome of a change, rather than the general policy of the repository or the procedure for implementation. It gives the agent a target against which its work can be evaluated.

For the archive feature, a small illustrative specification might contain:

```markdown
# Archive a content item

- An authorized administrator can archive an item in their tenant.
- Archived items are excluded from the active library.
- Archiving does not delete the persisted item.
- Users without the required access cannot archive the item.
- Existing API consumers remain compatible.
- The SDK exposes the new archive operation.
```

The actual API contract, error behavior and edge cases should be decided or clarified when relevant. The example intentionally does not invent an endpoint, response code, database field or class name.

The specification is not required to be a separate document. A well-written issue or task prompt can be enough for a small change. A persistent document is particularly useful when several agents, repositories or review sessions need the same understanding of the desired behavior.

The human owns product decisions and acceptable compatibility trade-offs. The agent can investigate implementation options, ask about ambiguity, propose acceptance tests and implement the agreed behavior.

## Layer 3 — Skills

A skill packages reusable knowledge or a workflow for a class of tasks. It answers how the project normally performs work, without turning every task into a detailed procedural prompt.

An API-change skill could be represented by the following illustrative `SKILL.md`:

```markdown
---
name: api-change
description: Implement and verify changes to the Symfony API contract and affected SDK consumers.
---

1. Inspect the affected API behavior and existing contract.
2. Implement the agreed change, including authorization checks.
3. Add or update relevant backend tests.
4. Update the OpenAPI contract and regenerate the SDK using
   the repository's documented generation process.
5. Update affected frontend consumers.
6. Run relevant verification and report any failures or skips.

If the specification conflicts with compatibility requirements,
stop and request an explicit decision before proceeding.
```

This is a starting point, not a mandatory order for every API change. Some projects generate OpenAPI from implementation; others develop from a contract first. The skill should reflect the actual source of truth and tooling of the repository.

Both Codex and Claude Code support reusable skills. Their discovery and loading mechanisms allow a short description to guide selection before the full procedure is loaded. This is **progressive disclosure**: the agent receives detailed guidance when needed instead of carrying every workflow in every task. See the [Agent Skills specification](https://agentskills.io/specification) and [Claude Code extension overview](https://code.claude.com/docs/en/features-overview).

Descriptions should be specific enough to distinguish a relevant task from unrelated ones. Overlapping descriptions and unnecessarily long workflows increase context cost and can cause poor skill selection. For a critical workflow, name the skill explicitly rather than assuming it will always be selected automatically.

Use deterministic scripts for repeated mechanical work such as code generation and checks; reserve model judgment for interpreting contracts, selecting relevant tests and resolving context-dependent questions. OpenAI describes this combination in its [Agents SDK maintenance report](https://developers.openai.com/blog/skills-agents-sdk), including repository rules, skills, scripts and CI integration.

A skill is not a security permission. Describing a deployment workflow does not authorize an agent to deploy to production.

## Layer 4 — Hooks and enforcement

Hooks execute at configured events in the agent's lifecycle. They allow the surrounding tooling to perform actions independently of whether the model remembers to request them.

For example, a pre-tool hook may inspect a proposed operation, while a post-tool hook may run a targeted check or record an event. A hook can also simply supply additional context or a warning.

As checked on December 1, 2026, [Codex hooks documentation](https://developers.openai.com/codex/hooks) describes `PreToolUse` and `PostToolUse` among its lifecycle events. Supported pre-tool calls can be denied. However, some paths are not covered, and hook failures or malformed responses can allow execution. A post-tool hook runs after the operation and cannot undo it merely by returning an error. The documentation therefore treats hooks as guardrails, not a complete enforcement boundary. Claude Code also provides event-driven hooks, described in its [extension overview](https://code.claude.com/docs/en/features-overview).

Prefer narrow hooks with a clear purpose. Running a full test suite after every file edit would usually be expensive and disruptive. A fast diagnostic after an edit or a targeted check at a completion boundary may be more useful. Keep full verification in an appropriate CI stage when possible.

### Soft steering versus hard enforcement

Rules, specs and skills ordinarily influence decisions through context. The model interprets them, so they can be misunderstood, missed or forgotten. This is **soft steering**.

Hard enforcement is a technical restriction imposed by the environment. The model's agreement is not required. For example:

```markdown
Never access production databases.
```

This instruction is useful but does not prevent access. Withholding production credentials and restricting network access provide stronger protection. Their effectiveness depends on the actual environment, including indirect access routes and available permissions.

Similarly, a test command written in a skill does not prove that the test ran. A required CI check can prevent merging when verification fails, provided that branch protection and the check itself cannot be bypassed by the agent. CI is an integration gate, not necessarily a restriction on local actions.

Not every hook is hard enforcement, and not every automated check is a security boundary. Evaluate what a mechanism actually prevents, detects or merely reports.

## How the layers reinforce one another

Suppose an agent frequently forgets to regenerate the TypeScript SDK after changing the Symfony API contract. Each layer addresses a different part of the same problem:

| Layer | Example | What it provides |
| --- | --- | --- |
| Rules | Regenerate the SDK after changing the API contract. | Persistent obligation |
| Specification | The SDK exposes the archive operation. | Task-specific expected outcome |
| Skill | Update the contract, run the documented generator, verify consumers. | Reusable procedure |
| Enforcement | Regenerate in CI and fail when generated artifacts differ from committed files. | Independent detection |

This overlap is useful rather than redundant because the mechanisms have different responsibilities. A generated-artifact check should use reproducible generation and compare the relevant outputs. It detects drift, not every possible defect in the API contract itself.

The same principle applies to tenant isolation: a rule communicates the invariant; the specification defines access behavior for the feature; a workflow helps implement authorization; and negative integration tests check that cross-tenant access fails. Application-level access controls enforce the actual runtime boundary.

Avoid maintaining four copies of the same prose. Keep each kind of knowledge in its appropriate place and reference the authoritative source where needed.

## Diagnosing failures and improving the environment

When an agent makes a mistake, identify why the surrounding environment allowed it rather than reflexively expanding the prompt.

| Observed failure | Likely steering gap | Useful response |
| --- | --- | --- |
| Cross-tenant access is possible | Invariant or runtime verification is insufficient | Clarify policy; implement access controls and negative tests |
| Archiving deletes the item | Requirements were unclear or misinterpreted | Clarify the specification and test persistence behavior |
| Generated SDK edited manually | Rule or generation verification is missing | Document the rule and check generated output |
| OpenAPI update skipped | Workflow was unavailable, not selected or incomplete | Improve skill discoverability or explicit invocation; verify contract consistency |
| Agent reports success without tests | Completion criteria or external gate is insufficient | Require actual verification evidence and CI checks |

These are diagnostic hypotheses, not proof of root cause. A correct instruction may already exist but have been ignored. Inspect which instructions were loaded, what tools actually ran, and what the resulting diff and checks show.

A practical feedback loop is to fix the immediate defect, improve the smallest appropriate steering artifact, and see whether the same failure recurs. Keep failed and skipped checks visible instead of accepting a generic success summary.

## Choosing the minimum useful architecture

The four layers are a design vocabulary, not a checklist requiring four new files for every repository. Existing issue tracking, scripts, tests and CI may already provide most of the structure.

A small repository might need only a concise instruction file, clear task prompts and existing CI. Add a skill when a meaningful workflow repeats across tasks or people. Add a hook when a particular event must reliably trigger an action and ordinary scripts or CI do not meet that need. Use sandboxing and least-privilege permissions for consequential access boundaries regardless of how sophisticated the prompts are.

For a Symfony/Nuxt monorepo, a sensible arrangement is shared project policy, subsystem-specific guidance, task specifications where cross-component coordination warrants them, and a few reusable workflows for API changes, SDK generation or review. Reuse existing verification instead of creating parallel agent-only machinery.

The cost of steering includes context tokens, execution time, maintenance, false positives and lost flexibility. Overly rigid skills can prevent a capable agent from choosing a better implementation. Excessive hooks can interrupt normal work. Stale rules can be worse than missing rules when they confidently direct the agent toward obsolete processes.

Human judgment remains necessary for requirements, risky permissions, breaking changes, architectural trade-offs and unresolved conflicts. Agents can carry out implementation, routine verification, and reporting within agreed boundaries.

## Evidence and limits

The underlying mechanisms are documented capabilities of current coding tools. Real engineering teams also use combinations of persistent instructions, skills and automation. OpenAI's March 2026 Agents SDK maintenance report is an example of such adoption, but its reported benefits are practitioner evidence rather than a controlled comparison of architectures.

Galster et al., [Harness Engineering for Agentic AI Coding Tools: An Exploratory Study](https://arxiv.org/abs/2602.14690), submitted February 16, 2026 and revised June 30, 2026 (v5), identifies eight configuration mechanisms and examines 2,853 GitHub repositories. Persistent context files dominate adoption. The earlier learning discussion quoted 2,926 repositories; the revised abstract supports 2,853, which is the number used here. Adoption frequency does not establish causal improvements in reliability or productivity.

There is no established evidence from the sources examined that exactly four layers are universally optimal. Other frameworks may classify the same mechanisms differently or include additional layers for tools, delegation, feedback and context management. The value of this particular model is the clarity of its responsibility boundaries.

## Key takeaway

Rules communicate policy. Specs communicate intent. Skills package procedures. Hooks automate event-driven behavior, while stronger enforcement mechanisms constrain actions or integration outcomes.

The aim is not to micromanage an agent or eliminate human review. It is to make the desired outcome, relevant knowledge and acceptable decision boundaries explicit, while putting independently verifiable controls around important risks.

## Sources / Further reading

- OpenAI, [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md) — official documentation, checked December 1, 2026.
- OpenAI, [Hooks](https://developers.openai.com/codex/hooks) — official documentation, checked December 1, 2026; includes event coverage and failure behavior.
- Anthropic, [Extend Claude Code](https://code.claude.com/docs/en/features-overview) — official documentation, checked December 1, 2026; compares extensions, scope and context costs.
- [Agent Skills specification](https://agentskills.io/specification) — referenced by OpenAI's maintenance report; portable skill structure and progressive disclosure.
- OpenAI, [Using skills to accelerate OSS maintenance](https://developers.openai.com/blog/skills-agents-sdk) — March 2026 engineering report, rechecked December 1, 2026.
- OpenAI, [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) — September 11, 2026; rechecked December 1, 2026.
- Matthias Galster et al., [Harness Engineering for Agentic AI Coding Tools: An Exploratory Study](https://arxiv.org/abs/2602.14690) — February 16, 2026; v5, June 30, 2026; abstract rechecked December 1, 2026.
