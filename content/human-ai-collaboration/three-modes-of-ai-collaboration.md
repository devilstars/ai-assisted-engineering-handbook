---
title: "Three Modes of AI Collaboration"
tags:
  - ai-engineering
  - coding-agents
  - human-ai-collaboration
  - delegation
  - engineering-workflow
last_verified: 2026-11-30
---

# Three Modes of AI Collaboration

[Learning roadmap](../../ROADMAP.md)

Three modes of AI collaboration are three ways to distribute engineering work, decisions and control between a developer and AI: **Assistance, Collaboration and Delegation**. The distinction matters because the same coding agent can be useful as a consultant, an active implementation partner or an independent executor of a bounded task. Each arrangement requires different instructions, supervision and verification.

The central question is not which model is most powerful, but which parts of the engineering process should be performed by the human, which should be performed by the agent, and which decisions should remain under human control.

These three modes are a practical framework for this handbook, not a universally accepted scientific taxonomy. Other classifications distinguish interaction scope, autonomy and human oversight differently. For example, [From Code Completion to Agentic Development](https://doi.org/10.1007/s41019-026-00371-9) describes completion, conversational coding, agentic coding and lifecycle-wide targets. Our framework focuses on how engineers organize work rather than on the features of particular tools.

## The mental model

| Mode | Human role | AI role | Typical unit of work |
|---|---|---|---|
| Assistance | Primary executor | Adviser or helper | Question, suggestion or small action |
| Collaboration | Active co-worker | Implementation partner | Step or stage of a task |
| Delegation | Task owner and reviewer | Executor | Bounded engineering task |

The modes form a spectrum, not three rigid product settings. The same Codex or Claude Code session can move between them. An agent editing files does not automatically mean that the task has been delegated. Conversely, delegation does not require cloud execution, unrestricted permissions or the absence of human review.

## One task in all three modes

Consider a Symfony API for a content library. We need to add filtering by publication status, potentially affecting the API, OpenAPI contract, shared SDK, Nuxt frontend and tests. This is an illustrative scenario, not an experiment performed against a real repository.

### 1. Assistance — AI as a helper

The developer remains the primary executor and directs the work. AI helps with individual questions, analysis or small pieces of implementation.

Suppose you inspect the API yourself, decide how filtering should work and implement the feature. Before doing so, you ask the agent:

```text
Look at this API Platform resource. Explain the available approaches
to implementing status filtering and their trade-offs.
Do not modify any files.
```

The agent might compare a built-in filtering mechanism with a custom query implementation. You evaluate the options, choose one and make the changes yourself. AI reduces the cost of finding and understanding information without taking over the engineering process.

Assistance is useful for understanding unfamiliar code, learning technologies, comparing designs, generating small snippets, diagnosing failures and obtaining a second opinion during code review.

Its advantage is close human control. Its limitation is that the developer remains the main execution bottleneck. A suggestion can still be wrong, and reviewing advice about unfamiliar systems may be expensive; the mode does not eliminate the need for verification.

### 2. Collaboration — AI as an implementation partner

In Collaboration, both the developer and agent participate actively in solving the task. The agent investigates the repository, proposes decisions and implements changes, while the developer provides feedback and makes important decisions as the work progresses.

Start with investigation:

```text
Investigate how filtering is implemented in our existing Symfony API
resources. Propose an approach for adding publication status filtering
to the content library. Do not implement it yet.
```

Imagine the agent proposes two approaches, one of which changes the existing public API contract. You reject that change and ask it to use the compatible approach:

```text
Use the second approach. Implement the backend changes and integration
tests first. Leave the SDK and frontend unchanged for now.
```

After inspecting the backend diff and test results, you decide how to proceed with the contract, SDK and frontend. The task is solved through a shared feedback loop rather than a single handoff.

The important difference from Assistance is not simply that AI writes code. It participates in investigation, implementation and intermediate decisions. This resembles AI pair programming, although the interaction need not follow traditional driver/navigator roles.

Collaboration works especially well for new modules, architectural changes, complicated bugs, legacy systems and tasks whose requirements are still evolving. Its cost is the developer's continued attention: unnecessary approval steps and excessive steering can make a capable agent slower than doing the work directly.

Claude Code's documented [agentic workflow and Plan Mode](https://code.claude.com/docs/en/how-claude-code-works) support this kind of investigation and implementation loop. Plan Mode is a useful mechanism for separating investigation from edits, but it is not itself a definition of Collaboration.

### 3. Delegation — AI as an executor

Delegation means handing over a coherent engineering task instead of directing every intermediate action. The developer defines the desired result, constraints and acceptance criteria; the agent determines much of the implementation strategy.

A more complete handoff for the same feature might look like this:

```text
Implement publication status filtering for the content library
according to the existing API conventions.

Requirements:
- Support filtering by published and draft status.
- Preserve existing behavior when no filter is provided.
- Preserve authorization and tenant isolation.
- Update the OpenAPI contract and SDK.
- Integrate the filter into the Nuxt frontend.
- Add relevant automated tests.

Do not introduce unrelated refactoring or new dependencies.
Stop if a breaking API change or an unresolved product decision is required.

Run the relevant checks and report the changes, verification results,
and remaining risks.
```

The agent investigates the code, chooses an implementation, edits the necessary files, runs checks and attempts to repair failures. The developer can attend to other work rather than direct every step, then review the resulting diff and evidence.

This independent execution loop is a characteristic of agentic systems. [Anthropic's Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (December 2024) distinguishes workflows with predefined execution paths from agents that dynamically direct their own processes and tool use.

[Codex Cloud](https://help.openai.com/en/articles/20001545-using-codex-cloud) provides an example of isolated remote task execution with results available for review. Local Codex or Claude Code can also be used in a delegation-oriented workflow. Execution location and collaboration mode are separate decisions.

Delegation can reduce the need for continuous human involvement, particularly for clear, independently verifiable tasks. However, it shifts effort toward specification, environment preparation and acceptance review. If the task is poorly defined, the agent may produce a polished implementation of the wrong requirement.

## Comparing the modes

| Dimension | Assistance | Collaboration | Delegation |
|---|---|---|---|
| Implementation decisions | Mainly human | Shared | Mainly agent, within bounds |
| Human involvement | Continuous direction | Intermediate feedback | Exceptions and acceptance |
| Requirements | Can be informal | Can evolve during work | Need enough clarity for independent execution |
| Verification | Review advice and own changes | Inspect intermediate results | Review final changes and evidence |
| Parallel human work | Limited | Partial | Potentially substantial |
| Main risk | Misleading advice | Excessive steering or inconsistent decisions | Wrong assumptions or unchecked side effects |

These are typical patterns, not technical restrictions. A delegated task can have approval gates, and a collaborative task can contain independently executed subtasks.

## Autonomy, permissions and authority are different

A common mistake is to treat autonomy as the absence of control. In practice, there are three distinct dimensions:

| Concept | Question |
|---|---|
| Autonomy | Which decisions can the agent make independently? |
| Permissions | Which actions can the agent technically perform? |
| Authority | Who is entitled to approve the result or consequential decisions? |

For example, an agent can independently implement an entire Symfony module while operating in an isolated workspace with restricted credentials. It may be allowed to edit files and run tests but not access production or merge the PR. The human retains authority over acceptance and release.

That is still Delegation. Restricting the agent's actions does not mean the developer must direct its every decision.

Typical boundaries include preserving public contracts unless explicitly approved, avoiding unrelated dependencies, prohibiting production access, escalating irreversible operations and requiring human approval before merge or release.

Instructions such as `AGENTS.md`, a task specification or repository-specific guidance communicate expectations. They are not substitutes for enforceable permissions, sandboxing or access controls. A textual prohibition and a technical restriction serve different purposes.

The session also discussed [From Delegation to Action Approval](https://arxiv.org/abs/2611.10058) (November 2026), a preprint reporting survey responses from 203 developers. Its reported findings distinguish scrutiny of generated code from scrutiny of agent actions, and associate willingness to delegate with observable, bounded and reversible actions. This is self-reported evidence, not proof that any particular collaboration mode is superior.

## Choosing the appropriate mode

Higher autonomy is not inherently more mature. Maturity means choosing the amount of delegation appropriate to the task, rather than progressing permanently from Assistance to Collaboration to Delegation.

| Task | Reasonable starting mode |
|---|---|
| Learning a new technology | Assistance |
| Discussing monorepo architecture or shared SDK boundaries | Collaboration |
| Implementing an agreed specification | Delegation |
| Adding tests for well-understood existing behavior | Delegation |
| Investigating an ambiguous legacy bug | Collaboration |
| Planning a critical production schema migration | Collaboration, with explicit approval boundaries |
| Mass repetitive changes | Delegation or a deterministic script |
| Tiny, obvious fix | Manual work or Assistance |

Four useful factors for choosing a mode are requirement uncertainty, blast radius (the scope of potential consequences), reversibility and verifiability. The session identified these as the next area for deeper study; the following is a practical decision heuristic, not a validated scoring model.

- **Uncertainty:** if important product or architectural decisions remain unresolved, collaborate before delegating implementation.
- **Blast radius:** changes to shared contracts, authentication, authorization or production data deserve more explicit boundaries and review than isolated changes.
- **Reversibility:** changes confined to a branch are usually easier to recover from than externally visible actions or destructive migrations.
- **Verifiability:** delegation is easier when the expected result can be checked through reliable tests, contract checks, diffs or other observable evidence.

Consider the complete cost of the task: prompting, investigation, execution, review, repairs and any downstream consequences. Faster code generation does not necessarily mean faster delivery.

Anthropic's [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) recommends starting with the simplest sufficient approach and increasing complexity when needed. Sometimes a deterministic script or manual edit is better than an autonomous agent. Sometimes discussing a design for ten minutes prevents hours of delegated rework.

## Switching modes during a task

A useful engineering workflow combines modes rather than choosing one for an entire project.

For a new content library module in a monorepo, a possible sequence is:

1. **Assistance:** explore architectural options and their trade-offs.
2. **Collaboration:** agree on product behavior, module boundaries and API contracts.
3. **Delegation:** implement backend changes and automated tests within those boundaries.
4. **Collaboration:** review results and resolve unexpected contract or design decisions.
5. **Delegation:** update the SDK and frontend according to the agreed contract.
6. **Assistance:** use AI for an independent review or risk analysis while the human owns acceptance.

This fits a specification-first, backend-first workflow without requiring every task to be executed end to end by one agent. Once a decision is settled, the next implementation stage can be delegated. If the agent discovers ambiguity or a potentially breaking change, switch back to Collaboration.

An independent review can also be delegated as a bounded task in its own right. The classification depends on how the review is organized, not on the word "review".

Useful handoff artifacts include a specification, acceptance criteria, an OpenAPI contract, repository instructions such as `AGENTS.md`, automated tests and clearly recorded decisions. These make the context durable between stages and help different agents or developers work from the same understanding.

## Verification and responsibility

The verification strategy should change with the mode, but responsibility for acceptance remains with the human team.

For Assistance, check whether the advice is applicable to the repository and technology versions. For Collaboration, inspect intermediate decisions, diffs and test results before moving to dependent stages. For Delegation, verify both the delivered behavior and the scope of the actions performed.

In the content filtering example, a useful acceptance review would check that filtering works, the unfiltered behavior remains compatible, authorization and tenant isolation are preserved, the OpenAPI contract and SDK agree, and the frontend handles the relevant states. Passing tests are evidence, but their coverage and assertions matter. An agent's summary that all checks passed should not replace inspection of meaningful verification results.

A practical delegation report can include changed areas, relevant checks actually executed, failures or checks not run, assumptions and remaining risks. Review should focus on whether the requirement is satisfied, not merely whether the generated code looks reasonable.

At team level, shared conventions for task boundaries, escalation and review can make delegation more predictable. There is no need to impose a single mode on every developer or every task. This team-level implication follows from the framework; the session did not explore a full adoption process.

## What the productivity evidence does and does not show

In a [METR randomized study published on July 10, 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 16 experienced open-source developers completed 246 real tasks in familiar repositories. With the AI tools available in that study, tasks took 19% longer on average.

A [February 24, 2026 update](https://metr.org/blog/2026-02-24-uplift-update/) discussed indications of improved performance with newer tools, while acknowledging substantial limitations caused by selection effects involving developers and tasks.

Neither result directly compares Assistance, Collaboration and Delegation as defined here. The 2025 result should not be generalized to every developer, task or later model. The later update should not be treated as a definitive measurement of productivity either.

The transferable lesson is to evaluate the full engineering feedback loop. A mode is useful when it improves the cost, reliability or speed of delivering an acceptable result, not simply because the agent performs more actions independently.

## Takeaways

Assistance helps the engineer do the work. Collaboration makes the agent an active partner in solving the problem. Delegation gives the agent responsibility for executing a bounded task while the engineer retains authority over requirements, important decisions and acceptance.

The strongest workflow is often a combination: use Assistance to understand, Collaboration to resolve uncertainty, and Delegation to execute well-defined work. Return to Collaboration whenever an unexpected decision exceeds the delegated scope.

AI engineering is not the elimination of human involvement. It is the deliberate allocation of work, decisions and verification between humans and agents.

## Sources / Further reading

Sources discussed during the learning session on November 30, 2026. Product documentation is evolving; the note does not depend on specific CLI flags or version numbers.

- [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), December 19, 2024. Workflows, agents, feedback loops and the value of simplicity.
- [From Code Completion to Agentic Development](https://doi.org/10.1007/s41019-026-00371-9), November 2026, as identified in the session. Alternative research taxonomy of AI-assisted development.
- [Claude Code — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works). Agentic workflow and planning capabilities.
- [OpenAI — Using Codex Cloud](https://help.openai.com/en/articles/20001545-using-codex-cloud). Remote execution and review workflow.
- [From Delegation to Action Approval](https://arxiv.org/abs/2611.10058), November 6, 2026, as identified in the session. Preprint on human oversight of agent actions; survey evidence.
- [METR — Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), July 10, 2025. Randomized productivity study.
- [METR — Developer productivity update](https://metr.org/blog/2026-02-24-uplift-update/), February 24, 2026. Newer evidence and measurement limitations.
