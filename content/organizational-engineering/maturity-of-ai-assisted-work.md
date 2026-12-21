---
title: "Maturity of AI-assisted Work: Nine Levels"
tags:
  - ai-engineering
  - maturity-models
  - coding-agents
  - engineering-workflows
last_verified: 2026-11-30
---

# Maturity of AI-assisted Work: Nine Levels

[Learning roadmap](../../ROADMAP.md)

AI-assisted engineering maturity is the ability to delegate engineering work to AI agents while keeping the results reliable, verifiable, maintainable and under appropriate human control. It matters because generating code quickly is not the same as delivering useful software quickly. An agent can produce a large implementation in minutes and still leave a developer with hours of review, debugging and integration work.

Consider two developers using the same model. One asks an agent to implement a feature, reads the diff, discovers incorrect assumptions and repeatedly asks for fixes. The other provides a specification, repository conventions, architectural constraints and acceptance criteria. The agent implements the feature, runs relevant checks and reports evidence for review. Both may deliver correct software, but the second process is less dependent on continuous manual steering and is easier to reproduce.

The central idea is to move recurring knowledge, constraints and feedback from the developer's head and chat history into the engineering system itself.

## What the nine levels represent

The following nine-level model is a practical teaching framework and an independent synthesis, not an industry standard or a scientifically validated progression.

| Level | Name | What changes |
|---|---|---|
| 1 | Conversational AI | AI provides explanations, advice and answers. |
| 2 | AI-assisted coding | AI generates individual code fragments or edits. |
| 3 | Interactive agent | An agent works directly in the repository under developer guidance. |
| 4 | Context-aware agent | Persistent project knowledge and conventions guide the agent. |
| 5 | Specification-driven development | Explicit requirements and acceptance criteria guide implementation. |
| 6 | Verified agentic workflows | Repeatable implementation and verification loops provide evidence of correctness. |
| 7 | Multi-agent engineering | Work is delegated across agents with coordinated roles and dependencies. |
| 8 | Autonomous workflows | Bounded engineering processes run with limited ongoing human intervention. |
| 9 | AI-native engineering organization | AI workflows become part of the team's operating model, with governance and accountability. |

The first three levels concern using AI as a tool. Levels four through six concern making agent work systematic and reliable. The final three concern scaling delegation and integrating it into engineering operations.

These are overlapping practices rather than exclusive categories. A mature team can use a simple chat for an explanation, an interactive agent for a small fix and a governed workflow for repetitive maintenance. There is no requirement to adopt every level in order.

## Maturity is not autonomy, capability or productivity

Four related concepts need to remain separate:

| Concept | Question it answers |
|---|---|
| Model capability | What can the model actually do? |
| Agent autonomy | What is the agent allowed to do without further approval? |
| Engineering maturity | How reliably is the work organized, verified and controlled? |
| Productivity | What useful outcome is delivered for the resources spent? |

A powerful model with terminal access, repository access, MCP integrations and parallel workers offers substantial capability. None of those features proves that the resulting process is mature.

Imagine ten agents producing ten pull requests in an hour. If reviewing and repairing them takes two days, the number of pull requests tells us very little about the actual gain. A single agent with strong tests and clear specifications may be more effective.

Maturity and autonomy are independent dimensions. High autonomy with weak controls is uncontrolled automation. Low autonomy with strong controls can be entirely appropriate: for example, requiring explicit approval before changing authorization rules or migrating production data. High maturity with high autonomy is possible when the workflow is bounded, tested and supported by evidence.

The [AI4SDLC workflow governance play](https://code.mil/AI4SDLC/plays/ai_sdlc_workflows-play/) (March 15, 2026) makes a similar distinction through a six-level, task-specific permission framework. The authorized behavior can change within a single developer session. The companion [AI Autonomy Continuum](https://code.mil/AI4SDLC/plays/ai-autonomy_continuum_play/) (July 15, 2025) describes architectural patterns that may coexist. These frameworks are designed for a defense-oriented operational context and are not universal requirements for commercial software teams. The six-level scale is also under review by its authors.

## The same feature at different maturity levels

Consider an illustrative full-stack feature: archiving content library items in a Symfony API and Nuxt application, with an OpenAPI contract, a TypeScript SDK and shared UI components. This is a hypothetical example, not an experiment or a description of an existing proprietary repository.

### Levels 1–3: From assistance to interactive delegation

At level 1, the developer discusses possible archive semantics with AI. At level 2, AI writes a Doctrine query or Vue component, which the developer integrates manually.

At level 3, a coding agent such as Codex or Claude Code can inspect the repository, edit files and run available commands within its permissions. The developer directs the implementation and corrects deviations. This is often sufficient for well-understood, small changes.

The weakness is that much of the workflow may depend on what the developer remembers to tell the agent and notices during review.

### Level 4: Persistent project context

The agent now has durable guidance about the architecture, how API changes are made, how SDK types are generated and how shared components should be used. Instead of repeating those instructions in every conversation, the developer maintains them alongside the project.

Repository context makes collaboration more consistent across developers and agent sessions. It does not guarantee compliance: outdated instructions, conflicting documentation or incomplete context can still produce incorrect changes.

### Levels 5–6: Specification and verification

The feature is defined through explicit requirements and observable acceptance criteria. The agent can work toward a known target instead of inventing product behavior. A verification workflow checks the result, supports correction and provides evidence for human review.

For example, the specification might establish that authorized editors can archive items, archived items disappear from normal listings, and unrelated items remain unaffected. The behavior of existing links and restoration must also be decided if relevant. Tests should demonstrate the agreed behavior rather than merely assert that an implementation exists.

Level 5 defines what should be built. Level 6 makes checking the result a repeatable part of the workflow. A written specification alone does not prove that the code implements it.

### Level 7: Coordinated delegation

An implementation agent can work on the backend, another can work on the frontend once the contract is stable, and a separate reviewer can examine the final change against the requirements.

Parallelism only helps when tasks are sufficiently independent. If the API is still changing, implementing the SDK and frontend simultaneously may create more rework than it saves. Establishing a contract or completing a small vertical slice first can make subsequent delegation safer.

Independent review is useful but is not proof of correctness. Agents may share the same blind spots, and their findings still require validation.

### Levels 8–9: Bounded automation and team operations

A ready task may trigger an established workflow that implements the change, runs checks and prepares a pull request. Humans define what the workflow may modify, when it must stop, which approvals are required and what counts as success.

At the organizational level, those practices are shared across teams: access policies, review rules, cost limits, ownership, evidence requirements and mechanisms for improving the workflow. The goal is not necessarily automatic deployment. It is dependable delivery with an appropriate level of delegation.

## Moving from prompts to an engineering system

The transition from interactive agents to persistent context, specification and verification is especially important in everyday software engineering.

### Before: a loosely defined request

```text
Implement content item archiving in the backend and frontend.
Follow existing project conventions. Add tests.
```

An agent might implement a plausible feature, but the instruction leaves important decisions unresolved:

- Should archived items disappear from every list or only from the default listing?
- What happens to existing links to an archived item?
- Who may archive items?
- Can an archived item be restored?
- How should the API contract change?

Some answers may already exist in the repository. Others require product or architectural judgment. If the agent guesses incorrectly, the developer discovers the decisions in the diff and enters a manual correction loop.

The loop is effectively: request → implementation → human inspection → correction → repeat. It works, but much of the feedback depends on the developer's attention.

### After: explicit inputs and repeatable feedback

A possible repository layout is:

```text
repository/
  AGENTS.md
  docs/
    architecture.md
    openapi.yaml
  specs/
    content-archiving.md
  tests/
```

These paths are illustrative, not mandatory conventions. `AGENTS.md` represents standing agent guidance; use the appropriate instruction mechanism for the chosen tool, such as `CLAUDE.md` where appropriate. Architecture documentation records system boundaries. A feature specification records requirements, OpenAPI describes the API interface, and tests provide executable checks. Keep a clear source of truth rather than duplicating rules across files.

The task instruction can now be shorter because it points to established context:

```text
Implement content archiving according to specs/content-archiving.md.

Follow repository rules and existing architecture.

If a requirement is ambiguous or requires an architectural decision,
stop and ask.

Run the relevant checks and report evidence for each acceptance criterion.
```

The workflow becomes:

```text
Specification + project context + constraints
                    |
                    v
             Implementation
                    |
                    v
          Verification and repair
                    |
                    v
           Result with evidence
                    |
                    v
          Human review and acceptance
```

The developer still owns the engineering decision and the final result. The difference is that repeated checks and routine corrections can be delegated rather than manually triggered every time.

A completion report should distinguish what actually ran, what passed, what failed and what could not be checked. A claim that all requirements are implemented is not itself evidence. Inspect the diff, relevant test assertions and CI results as appropriate. Automated checks provide evidence only for the behavior they cover.

Instructions are also not a security boundary. Where a restriction is important, enforce it using actual permissions, isolation, protected branches or other suitable controls rather than relying solely on an agent's compliance with prose.

## How to choose an appropriate level

The highest numbered workflow is not automatically the best workflow. Choose based on ambiguity, impact, reversibility, available verification and the overhead of coordination.

| Task | Reasonable approach |
|---|---|
| Correct a CSS spacing issue | Interactive agent and visual verification. |
| Small refactor | Repository-aware agent with relevant tests. |
| New cross-layer feature | Specification-driven development and contract checks. |
| Changes to independent packages | Parallel agents if coordination costs are justified. |
| Routine dependency updates | Bounded automation with compatibility checks and review. |
| Authorization changes | Explicit security requirements and strict human review. |
| Critical production data migration | Restricted permissions, explicit approval and recovery planning. |

Do not create elaborate specifications for trivial edits or introduce orchestration just to use more agents. Conversely, a vague prompt is usually a poor substitute for clarifying a consequential product decision.

## Assessing maturity in practice

Avoid assigning a single score to yourself or a team solely because a tool or technique has been used. Familiarity with specification-driven development, test-driven development, tracer bullets (small end-to-end slices), red-green-refactor or independent agent review is useful, but a one-off success is different from a repeatable capability.

Useful diagnostic questions include:

- Can another developer or a fresh agent session reproduce the workflow using repository artifacts?
- Are important requirements explicit, and are the checks capable of detecting their violation?
- How much human intervention is necessary, and is it deliberate or caused by avoidable failures?
- Are permissions and escalation conditions appropriate for the task?
- Does the workflow reduce total delivery effort without degrading quality?

A common pattern is verification debt: generated changes accumulate faster than the team can establish their correctness. Large diffs, superficial tests and a growing review backlog are warning signs. The remedy may be smaller changes, clearer contracts, stronger checks or less concurrent generation rather than a more powerful model.

For a lightweight evaluation, compare several similar tasks using different workflows. Consider elapsed delivery time, active human effort, review and repair time, agent cost, integration failures and defects found after acceptance. This is a practical suggestion, not a completed experiment or a validated scoring method. Keep comparisons within similar task classes and quality expectations.

## Research perspectives and evidence limits

### Salesforce Engineering: a practitioner's maturity curve

Richard Pack's [The Agent Coding Maturity Curve: 9 Stages from Code Generation to Trusted Automation](https://engineering.salesforce.com/the-agent-coding-maturity-curve-9-stages-from-code-generation-to-trusted-automation/) (June 16, 2026) is a separate nine-stage framework. It describes a journey from enthusiasm for code generation through expanding automation, proliferation of reusable skills, reliability problems, standardization, orchestration, management of agent teams, event-driven workflows and trusted automation.

Its emphasis on proving completed work is particularly relevant. An agent should provide observable results rather than simply declare success. The author bases the model on practitioner experience, feedback and conversations with developers, and acknowledges overlap between stages. It is not a validated universal maturity scale. Its stages should not be confused with the nine-level teaching model in this note.

### DORA: organizational capabilities matter

The [DORA AI Capabilities Model](https://dora.dev/ai/capabilities-model/report/) (2025) shifts attention from individual agent usage to the conditions that help teams benefit from AI. It identifies seven areas: AI policy clarity, data quality, accessible internal context, version control, small batches, user focus and internal platform quality.

This supports the mental model of AI as an amplifier of existing engineering strengths and weaknesses. Better tooling alone cannot compensate for unreliable delivery practices. The research supports organizational improvement, but does not establish that every team must adopt a particular nine-stage sequence or that any individual capability guarantees a specific productivity increase.

### METR: productivity must be measured, not assumed

METR's [February 24, 2026 update on developer productivity experiment design](https://metr.org/blog/2026-02-24-uplift-update/) reports that its early-2025 randomized study found experienced open-source developers took 19% longer on tasks when AI was allowed (confidence interval: 2% to 39% longer).

In the follow-up study, the raw estimates suggested possible acceleration with newer tools. However, recruitment and task-selection biases, as well as difficulties measuring work performed concurrently with agents, made the estimates unreliable as measures of the true effect. METR considers acceleration more likely than in early 2025, but cautions against treating the magnitude as established.

The important conclusion is not that AI always slows developers down or always speeds them up. The effect depends on the tools, tasks, developers and workflow. These dated findings are not a current benchmark for all models or engineering environments.

## Key takeaway

Mature AI-assisted engineering is the ability to select an appropriate delegation model and reliably turn intent into accepted software. It requires clear inputs, relevant feedback, appropriate permissions and accountable engineering decisions. More autonomy, more agents and more generated code are useful only when they improve the outcome of that system.

Related topics for deeper study include Context Engineering, Harness Engineering, Specification-Driven Development, Multi-Agent Orchestration and the economics of verification. They are separate subjects rather than prerequisites for every small change.

## Sources / Further reading

Public source pages rechecked on November 30, 2026.

- Richard Pack, Salesforce Engineering, [The Agent Coding Maturity Curve: 9 Stages from Code Generation to Trusted Automation](https://engineering.salesforce.com/the-agent-coding-maturity-curve-9-stages-from-code-generation-to-trusted-automation/) — June 16, 2026; practitioner framework.
- DORA, [DORA AI Capabilities Model](https://dora.dev/ai/capabilities-model/report/) — 2025; report landing page last updated November 25, 2025.
- AI4SDLC, [AI & Agentic Workflow Design and Governance](https://code.mil/AI4SDLC/plays/ai_sdlc_workflows-play/) — updated March 15, 2026; task-level autonomy and governance.
- AI4SDLC, [Navigating the AI Autonomy Continuum](https://code.mil/AI4SDLC/plays/ai-autonomy_continuum_play/) — updated July 15, 2025; complementary architectural patterns.
- METR, [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/) — February 24, 2026; original study findings and follow-up measurement limitations.
