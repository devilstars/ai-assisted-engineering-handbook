---
title: "Ask-before-writing clarification"
tags:
  - ai-engineering
  - requirements-engineering
  - coding-agents
  - clarification
last_verified: 2026-12-01
---

# Ask-before-writing clarification

[Learning roadmap](../../ROADMAP.md)

Ask-before-writing is a collaboration pattern in which an AI coding agent identifies and resolves consequential uncertainty about a task before implementing it. Its purpose is to prevent the agent from silently turning its own assumptions into software requirements.

The more capable an agent becomes at implementing large changes autonomously, the more work it can complete on the basis of a misunderstood requirement. A technically correct implementation with passing tests can still be the wrong product.

The underlying engineering practice is requirements elicitation: discovering and clarifying what a system should do. The AI-specific addition is making the agent responsible for recognizing when it lacks the information or authority to proceed.

## The mental model: implementation is not intent

Consider an illustrative Content Library module with a Symfony API, Nuxt frontend and shared SDK. The developer asks:

> Add the ability to delete a library item.

Without clarification, an agent might choose hard deletion, administrator-only authorization, cascading deletion of related records, an HTTP 204 response and immediate removal from frontend state. It could implement the endpoint, update the SDK, add the UI and write passing tests.

But perhaps the intended behavior was archival, with existing assignments remaining accessible and only the owner permitted to archive an item.

The problem is not necessarily poor coding. The agent has implemented a plausible but unauthorized interpretation of the task. Its tests may even reinforce that interpretation because they were derived from the same assumptions as the implementation.

With clarification, the agent first reads the relevant entities, API contracts, authorization rules, tests and existing deletion conventions. It might then respond:

> Library items can be referenced by other records. Should deletion permanently remove the item or archive it? What should happen to existing references and assignments? Who should be allowed to perform this operation? I recommend archival if existing references must remain valid. No implementation changes have been made.

The developer decides the required behavior. The agent remains free to design the implementation within those boundaries.

The difference is the order of work:

```text
Without clarification:
Request -> assumptions -> implementation -> tests -> discover mismatch

With clarification:
Request -> explore -> resolve material unknowns -> agreed requirements
        -> implementation -> verification against requirements
```

This is an intent-alignment problem. Passing tests provide evidence that the implementation satisfies the behavior encoded in those tests, not that the behavior represents the user's actual intention.

## Four kinds of uncertainty

An agent should not ask about everything it does not know. It should distinguish missing information from decisions requiring human authority.

| Kind | Example | Appropriate response |
| --- | --- | --- |
| Missing context | Which modal component is used in this Nuxt application? | Explore the repository. |
| Ambiguous requirement | Does deletion mean archival or permanent removal? | Clarify the intended behavior. |
| Missing requirement | What happens to existing assignments after archival? | Surface the overlooked scenario and clarify it. |
| Delegated decision | What should a private helper method be called? | Decide within project conventions. |

**Missing context** is information that already exists somewhere accessible: source code, specifications, ADRs, tests, component libraries or Storybook. Asking a developer to locate an existing component wastes attention when the agent can discover it independently.

**Ambiguous requirements** admit multiple meaningful interpretations. For example, “allow administrators to manage users” could include editing, suspension, deletion, role changes and password resets. The agent should not automatically interpret this as permission to implement all of them.

**Missing requirements** are scenarios that nobody has specified yet. The Content Library assignment behavior is a good example. An agent can contribute as an analyst by discovering questions the developer did not initially consider.

**Delegated decisions** are choices the developer intentionally leaves to the implementer. Whether to extract a small helper or reuse an existing service can normally be decided autonomously, provided the agent respects architectural boundaries and project invariants.

An existing implementation is evidence of current behavior, not automatically proof of desired future behavior. A legacy pattern, conflicting documentation or a task explicitly changing an existing contract can still require clarification.

## Decision model: Explore, Decide, Assume or Ask

The following is a practical engineering heuristic developed in our discussion, not a standardized framework.

| Action | Use when | Example |
| --- | --- | --- |
| Explore | Reliable evidence can resolve the uncertainty. | Locate a design token or authorization service. |
| Decide | The choice is delegated and within established constraints. | Name a local variable or select a suitable internal helper. |
| Assume | The remaining uncertainty is low-risk, easily reversible and not a protected decision. | Use standard spacing when a mockup omits an exact value. |
| Ask | The unresolved choice materially changes expected behavior, scope, compatibility or risk. | Decide whether to break a shared component API or change data access. |

Start by asking whether repository exploration can settle the question. If not, determine whether the decision is explicitly or reasonably delegated. For remaining uncertainty, consider whether an incorrect assumption would be cheap and safe to reverse. If it would not, ask the person responsible for the decision before implementing the affected behavior.

A small code change can have a large blast radius — the set of consumers, data and workflows affected by a decision. A one-line authorization change can matter more than hundreds of lines of internal refactoring. New runtime dependencies, breaking API changes and database migrations may also require agreement depending on team policy and impact.

### The economics of clarification

Questions cost developer attention, interaction time and inference resources. Guessing can cost rework, review effort, regressions, architectural debt and incidents.

A useful conceptual model is:

$$
C_{guess} \approx P_{wrong} \times C_{error}
$$

If the expected cost of an incorrect assumption exceeds the cost of clarification, asking is usually worthwhile. There is no need to estimate numerical probabilities in ordinary work.

This is not a substitute for authorization or safety constraints. Some decisions must be approved regardless of their estimated probability of failure, particularly changes involving destructive operations, security policy or protected data.

## A practical clarification workflow

The workflow can be implemented with a normal interactive session; no additional agent infrastructure is necessary.

1. Explore relevant code, documentation, contracts and tests without implementing the change.
2. Separate discoverable facts, confirmed requirements, unresolved decisions and implementation choices.
3. Ask targeted questions about consequential uncertainties. Explain the trade-off and recommend an option when useful.
4. Capture the answers in an agreed requirement summary or specification. Keep assumptions visibly distinct from confirmed decisions.
5. Implement against that agreement, then verify the resulting behavior against it.

Clarification can also happen during implementation when new information reveals a consequential unknown. Pause the affected work rather than silently extending the scope. Independent, safe work can continue if the developer has not required a complete pre-implementation gate.

A strict approval gate is useful for substantial changes, but not every task needs one. Also distinguish permission to run a tool from agreement about product behavior: approving a file write does not establish that hard deletion is the intended requirement.

### Reusable instruction for substantial tasks

```text
Before modifying any files:

1. Inspect the relevant code, documentation, contracts and tests.
2. Identify missing or ambiguous requirements that materially affect the
   expected behavior, scope, architecture or compatibility.
3. Resolve discoverable questions independently.
4. Ask me targeted questions about unresolved decisions. Explain why each
   decision matters and recommend an option when appropriate.
5. Do not invent business requirements. Make reasonable decisions about
   delegated, low-risk implementation details.
6. Summarize the agreed requirements and remaining assumptions.
   Wait for my approval before implementation.
```

This deliberately separates investigation from implementation. If the desired output of the clarification phase is a specification file, explicitly allow writing that file while prohibiting implementation edits. Otherwise the first line also prohibits creating the specification itself.

### A lighter standing instruction

For ordinary work, the following shorter policy is a reasonable starting point for `AGENTS.md` or `CLAUDE.md`:

```markdown
## Clarification policy

Investigate the repository before asking questions. Resolve discoverable
facts independently and follow existing project conventions.

Before implementing unresolved changes to business behavior, authorization,
public contracts or other high-impact decisions, ask the developer.
Explain the trade-off and recommend an option where useful.

Make delegated, low-risk implementation decisions independently.
Disclose material assumptions rather than treating them as requirements.
```

This is a suggested adaptation, not a built-in configuration format. Use a task-specific prompt for occasional clarification, standing instructions for recurring team policy, or a reusable skill if the team needs a more elaborate interview procedure. Prompt-based instructions influence behavior but do not guarantee compliance; enforce actual write restrictions through appropriate tool controls where required.

## Codex and Claude Code

### Codex

The [Codex Plan Mode source template](https://github.com/openai/codex/blob/main/codex-rs/collaboration-mode-templates/templates/plan.md) describes three phases: environment investigation, clarification of intent and implementation planning. It distinguishes discoverable repository facts from preferences and trade-offs, and prohibits implementation mutations while allowing investigation. Some checks may still produce local build or cache artifacts.

The [Default Mode template](https://github.com/openai/codex/blob/main/codex-rs/collaboration-mode-templates/templates/default.md) instead favors completing tasks autonomously with reasonable assumptions, while allowing questions where needed.

These are the upstream `main` templates checked on December 1, 2026, not a guarantee of behavior in every installed release or client. Plan Mode is an implementation mechanism for separating planning and execution; ask-before-writing is a decision policy. They are complementary, not synonymous.

### Claude Code

Anthropic's [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices#brainstorm-with-claude-first) recommends interviewing the developer when requirements are not yet settled, recording the outcome in `SPEC.md`, then optionally starting a fresh implementation session using that specification as context. Its example involves API rate limiting, where the scope of limits and treatment of excess requests need clarification.

This creates a durable artifact for implementation and review rather than relying entirely on the conversation history. The same documentation distinguishes model instructions from enforced harness controls, an important distinction when pre-implementation restrictions must be reliable.

## Research evidence

### Ask or Assume? (2026)

Nicholas Edwards and Sebastian Schuster evaluated clarification-seeking agents using an underspecified version of SWE-bench Verified. In [Ask or Assume? Uncertainty-Aware Clarification-Seeking in Coding Agents](https://arxiv.org/abs/2603.26233v3), version 3 dated September 7, 2026, the reported Claude Sonnet 4.5 task resolution rates were:

| Experimental configuration | Resolved tasks |
| --- | ---: |
| Hidden information, standard execution | 54.80% |
| Uncertainty-aware single agent | 61.20% |
| Uncertainty-aware multi-agent system | 69.40% |
| Prompted interactive baseline | 70.40% |
| Fully specified baseline | 70.80% |

The multi-agent design separated detection of underspecification from execution. It was more selective than the interactive baseline, which asked on nearly every task. Its resolution rate was not significantly different from the interactive baseline for Sonnet 4.5. Results for Kimi K2.6 differed substantially, showing that the effectiveness of the interaction strategy depends on the underlying model.

A practical takeaway is to begin with a simple interactive workflow before investing in separate agents. This is a recommendation, not a demonstrated universal cost optimum.

### Don't Guess, Just Ask (2026)

Mingyu Chen and colleagues introduced ReqClarifyBench, covering 341 repository-level development tasks. Their [October 9, 2026 preprint](https://arxiv.org/abs/2610.13022v1) compared code generation from initial intent, a directly generated requirement document and a document produced after interactive clarification.

| Benchmark | Initial intent | Direct document | Clarified document |
| --- | ---: | ---: | ---: |
| GameCraft-Bench | 0.012 | 0.273 | 0.418 |
| MiniAppBench | 0.451 | 0.543 | 0.943 |
| WebGen-Bench | 0.271 | 0.384 | 0.659 |

These are benchmark scores, not percentages of resolved tasks. The figures come from Table 5. The authors also observed that improved questioning by coding-agent harnesses did not necessarily yield better final requirement documents.

The transferable lesson is to verify the specification itself: asking good questions and accurately integrating the answers are separate capabilities. Drafting a specification may also help when interaction is unavailable, but it does not turn assumptions into confirmed requirements.

### Evidence limitations

Both studies use simulated users and constructed benchmark conditions. The second is a preprint. The numbers are tied to the reported models, scaffolds and evaluation protocols; they are neither current model rankings nor expected productivity gains for a Symfony/Nuxt project. We did not run a local experiment during the learning session.

## When clarification is excessive

Consider two tasks involving a shared component:

> Fix the TypeScript error in `DatePicker.vue` without changing its public API.

The goal, constraint and verification mechanism are already clear. Unless investigation reveals an actual conflict or hidden requirement, the agent should fix the error rather than conduct an interview.

> Redesign the DatePicker API to make it easier to use across all applications.

This is a different kind of task. It may affect multiple consumers and backward compatibility. The developer and agent should establish the target API behavior, compatibility expectations and migration scope before implementation.

The distinction is not task size alone. It is the uncertainty and consequences of the available decisions.

## Failure modes and review

| Failure mode | Better approach |
| --- | --- |
| Asking for facts available in the repository | Explore first. |
| Requiring approval for every local implementation choice | Preserve delegated autonomy. |
| Treating a plausible assumption as a confirmed business rule | Label it and clarify material consequences. |
| Writing tests from unconfirmed requirements | Derive acceptance checks from agreed behavior. |
| Asking good questions but losing answers in the final spec | Review the requirement summary before implementation. |
| Assuming a plan or instruction file guarantees no writes | Use enforced restrictions when the boundary must be strict. |
| Continuing dependent implementation after discovering a new blocker | Reopen clarification before committing to the affected behavior. |

In a team workflow, a reviewed task description or specification can serve as the reference for code review. The reviewer should compare the implementation and tests with the agreed behavior, not only inspect code quality. For a small task, the ticket itself may be sufficient; avoid unnecessary document production.

For unattended execution, provide stronger requirements up front and define which uncertainties can be handled through defaults. If a necessary decision is not delegated and no responsible person is available, mark the affected work as blocked rather than inventing the answer.

## Key takeaway

Ask-before-writing is not about making agents constantly request permission. It is about assigning decision authority correctly. The agent investigates, identifies missing requirements, proposes alternatives and makes delegated technical choices. The human or relevant stakeholder retains authority over unresolved consequential requirements and boundaries.

Start with a lightweight instruction, increase the level of clarification when uncertainty or blast radius warrants it, and verify that the final agreement is faithfully reflected in implementation and tests.

The learning session covered the mental model, uncertainty categories, decision heuristic, basic prompting and research. Detailed interview design, question ordering and skill implementation were identified as possible follow-up topics rather than fully explored material.

## Sources / Further reading

- Nicholas Edwards and Sebastian Schuster, [Ask or Assume? Uncertainty-Aware Clarification-Seeking in Coding Agents](https://arxiv.org/abs/2603.26233v3). First submitted March 27, 2026; version 3, September 7, 2026. See Section 4 for results.
- Mingyu Chen et al., [Don't Guess, Just Ask: Evaluating Interactive Requirement Clarification for Repository-Level Software Development](https://arxiv.org/abs/2610.13022v1). Version 1, October 9, 2026. See Sections 5.4–5.5 and Table 5.
- OpenAI, [Codex Plan Mode template](https://github.com/openai/codex/blob/main/codex-rs/collaboration-mode-templates/templates/plan.md) and [Default Mode template](https://github.com/openai/codex/blob/main/codex-rs/collaboration-mode-templates/templates/default.md). Upstream `main`, checked December 1, 2026.
- Anthropic, [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices). Checked December 1, 2026; see the sections on brainstorming, instruction files and deterministic controls.
