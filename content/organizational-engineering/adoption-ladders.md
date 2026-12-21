---
title: "Adoption Ladders"
tags:
  - ai-engineering
  - organizational-adoption
  - adoption-ladders
last_verified: "2026-12-10"
---

# Adoption Ladders

[Learning roadmap](../../ROADMAP.md)

An **adoption ladder** describes the progression from individual experimentation with AI to a sustainable organizational capability. It helps an engineering team identify what it can already do reliably, what prevents it from getting more value from AI, and which capabilities are worth developing next.

Buying Claude Code or Codex subscriptions for every developer distributes a tool. Building a system in which those developers can use agents to deliver reliable software is a different achievement. The first does not automatically produce the second.

Imagine a team maintaining a Symfony API, a Nuxt application, and a shared component library. One developer uses Claude Code with carefully developed prompts, another uses Codex with different instructions, and a third works mostly without AI. Each developer decides how to provide context, implement changes, and verify results. The team has individual AI skills, but successful practices may disappear when a developer leaves.

Now imagine the same team with maintained specifications, repository-level agent instructions, reusable workflows, and shared CI checks. Developers can still choose different tools, but they work within the same engineering constraints. A new teammate can learn the process without reconstructing everything from someone else's chat history.

The adoption ladder describes the transition between those states.

## Research background and scope

There is no universally accepted ladder specifically for AI-assisted software engineering. The five-stage model below is a practical synthesis, not an official standard.

Several established approaches inform the synthesis:

- The [CMU Software Engineering Institute AI Adoption Maturity Model v1.0](https://www.sei.cmu.edu/library/ai-adoption-maturity-model/) (June 30, 2026) describes five maturity levels: Exploratory AI, Implemented AI, Aligned AI, Scaled AI, and Future Ready AI. Its [project overview](https://sei.cmu.edu/projects/ai-adoption-maturity-model-improving-how-organizations-adopt-ai-solutions/) explains that maturity is assessed separately across eight dimensions of organizational change and lifecycle engineering. Its scope is broader than coding agents.
- The [MITRE AI Maturity Model](https://www.mitre.org/sites/default/files/2023-11/PR-22-1879-MITRE-AI-Maturity-Model-and-Organizational-Assessment-Tool-Guide.pdf) (November 2023) similarly distinguishes isolated exploration from defined organizational practices, governance, and systematic management. It predates widespread use of contemporary coding agents and is not an agent-specific model.
- The [2025 DORA State of AI-assisted Software Development report](https://dora.dev/research/2025/dora-report/) and its [AI Capabilities Model](https://dora.dev/ai/capabilities-model/report/) focus on conditions that make AI-assisted software development effective. DORA characterizes AI as an amplifier of the strengths and weaknesses of the existing engineering system.
- Martin Fowler's [Maturity Model](https://martinfowler.com/bliki/MaturityModel.html) (August 2014) explains the usefulness and dangers of staged maturity models in engineering.

These sources support a capability-oriented view of adoption, but they do not establish that every organization must follow the exact sequence below.

## A practical five-stage adoption ladder

| Level | Stage | Main capability | Typical remaining limitation |
|---|---|---|---|
| 1 | Individual experimentation | Discover useful AI use cases | Results depend on individual skill |
| 2 | Repeatable individual workflows | Reproduce successful practices | Knowledge remains personal |
| 3 | Team adoption | Share and maintain practices | Compliance depends on people |
| 4 | Workflow integration | Enforce and verify workflows systematically | Infrastructure and maintenance costs |
| 5 | Organizational scaling | Transfer and govern practices across teams | Coordination and standardization overhead |

### Level 1 — Individual experimentation

Developers explore where AI is helpful: investigating unfamiliar code, generating tests, implementing endpoints, refactoring components, or comparing architectural options. Each developer decides how to communicate with the agent and assess its output.

The objective is learning which use cases actually work. There is little reason to invest in complex agent orchestration or specification frameworks before understanding what kinds of work are worth delegating.

A useful experiment might be to ask an agent to implement a small Symfony behavior change and compare the effort, correctness, and review burden with the ordinary workflow. A successful demonstration is evidence about that task, not proof of organization-wide readiness.

### Level 2 — Repeatable individual workflows

Rather than inventing a prompt for every task, a developer develops repeatable ways of working. These might include personal skills, reusable prompts, repository instructions, task templates, or standard verification procedures.

For example, an individual workflow for changing a Symfony API might be:

1. Understand requirements and clarify ambiguous behavior.
2. Inspect existing API contracts and relevant implementation.
3. Add a failing test that captures the new behavior.
4. Implement the smallest appropriate change.
5. Run relevant verification and report its results.
6. Review the change before integration.

The following is an illustrative instruction for Codex or Claude Code:

```text
Inspect the existing API contract and implementation first.
Identify any ambiguous requirements or compatibility risks.
Add tests for the requested behavior, then implement the change.
Run the relevant checks and report what passed, what failed,
and what still needs human review. Keep unrelated code unchanged.
```

This turns a successful approach into something reusable. Red-green-refactor is particularly useful when the behavior can be specified and tested clearly; it is not mandatory for every task.

The remaining limitation is ownership. Even an expert running several agents in parallel through Git worktrees may still be at this stage organizationally if nobody else can reproduce or maintain the workflow.

### Level 3 — Team adoption

Useful individual practices become shared engineering assets. The team agrees on rules, stores them under version control, and takes responsibility for maintaining them.

An illustrative monorepo might contain:

```text
monorepo/
├── AGENTS.md
├── docs/
│   ├── architecture/
│   ├── specifications/
│   └── engineering/
├── .agents/
│   └── skills/
├── hm-frontend/
├── hm-sdk/
└── hm-ui-components/
```

This is a conceptual arrangement, not a required layout or a claim that every tool recognizes the same skill directory automatically. Adapt agent-specific configuration to the tools in use.

Shared API engineering instructions could include:

```markdown
## API changes

- Preserve backward compatibility unless explicitly approved.
- Update the public API contract when its behavior changes.
- Add tests for changed behavior.
- Do not modify unrelated modules.
- Require human approval for breaking changes.
```

The important transition is from knowledge residing in one engineer's head or chat history to a maintained asset that others can use. Developers need not use the same model or identical prompts, provided that they respect the same contracts and quality requirements.

A file existing in Git is not evidence that the team uses it effectively. Instructions must remain relevant, accessible to the agent, and subject to review. The team should be able to show that different developers can reproduce the intended workflow.

### Level 4 — Workflow integration

AI becomes an ordinary part of software delivery, with engineering infrastructure supporting and verifying the process.

A typical flow might be:

```text
Specification and acceptance criteria
               ↓
Agent implementation in a bounded scope
               ↓
Automated tests, type checks, architecture and security checks
               ↓
AI-assisted review and risk analysis
               ↓
Risk-based approval and integration
```

At the previous level, an instruction asks an agent not to break an API contract. At this level, contract compatibility tests or other appropriate checks help detect violations independently of whether the agent followed the instruction.

The same applies to architectural constraints: an agent-facing rule is useful guidance, whereas an architectural test can enforce a specific machine-checkable invariant. Neither proves that all architectural decisions are correct.

A Claude-based pull request review pipeline that assigns a risk score is an example of one capability at this stage. It can identify suspicious changes, missing evidence, and areas requiring extra review. It does not by itself establish the maturity of the entire delivery process, and its score should not be mistaken for a calibrated probability of safety without validation.

Keep deterministic checks separate from probabilistic AI judgments. A successful test run is evidence about the tested behavior; a favorable AI review is an assessment that may miss defects. Human owners should decide which risks can be accepted and which changes require additional approval.

The additional infrastructure has a cost: maintaining tests, evaluation criteria, prompts, permissions, review policies, and the execution environment. Integrate the parts that solve a genuine reliability or delivery problem.

### Level 5 — Organizational scaling

The organization can transfer effective practices across projects rather than requiring every team to discover them again. Typical capabilities include:

- Maintained shared engineering assets and reusable workflows.
- Approved tool inventories, access rules, and data-handling policies.
- Ownership of shared infrastructure and evaluation criteria.
- Internal training, AI champions, and channels for spreading successful practices.
- Monitoring of cost, quality, and delivery outcomes.
- A process for updating or retiring outdated tools and workflows.

The objective is not to force every team to use identical prompts, models, or architectures. Standardize what benefits from common governance, such as data access, security requirements, approval boundaries, and evidence of verification. Allow teams to adapt implementations to their own domains.

This stage is valuable when duplicated effort, inconsistent controls, or cross-team coordination are real problems. In a small single-product team, much of this can be accomplished through lightweight ownership and shared repository artifacts rather than a dedicated platform or department.

## Adoption, maturity, autonomy, and effectiveness are different

The ladder combines aspects of adoption and organizational maturity, but it is important to distinguish four dimensions.

| Dimension | Question |
|---|---|
| Adoption | How widely is AI used? |
| Maturity | How reproducible, maintainable, and governable is the process? |
| Autonomy | How independently can agents act? |
| Effectiveness | What useful outcomes does the process produce relative to its costs and risks? |

These dimensions need not progress together.

Imagine Company A, where a hundred engineers use AI primarily for supervised assistance. The organization has shared instructions, tests, security policies, and clear approval boundaries. Company B has one developer running ten autonomous coding agents while everyone else works as before.

Company B has greater agent autonomy in that developer's workflow. Company A has broader adoption and may have greater organizational maturity. Neither description alone establishes which company delivers more value.

This distinction also separates scaling agent teams from organizational adoption. Git worktrees, parallel agents, hierarchical orchestration, and shared agent memory are mechanisms for executing work. Organizational adoption concerns whether the surrounding human and technical system can use such mechanisms sustainably.

High maturity may deliberately mean low autonomy for authorization changes, sensitive data processing, or irreversible migrations. Greater autonomy is not the ultimate goal of adoption.

## What changes between stages?

Every transition should remove a meaningful constraint.

| Transition | Constraint to address | Evidence of progress |
|---|---|---|
| 1 → 2 | Successful results are difficult to repeat | A workflow produces acceptable results on comparable tasks |
| 2 → 3 | Knowledge depends on a particular engineer | Another teammate can use and improve the shared practice |
| 3 → 4 | Rules rely excessively on manual compliance | Relevant violations are independently detected and handled |
| 4 → 5 | Effective practices are difficult to transfer | Another team adopts a maintained workflow with appropriate local adaptations |

Consider the same task at each stage: creating a new component in a shared Nuxt UI library.

1. **Individual experiment:** a developer asks an agent to implement the component, explains the design, and checks the result.
2. **Personal workflow:** the developer creates a reusable skill for implementing components, tests, and Storybook stories.
3. **Team standard:** the skill is version-controlled, reflects the design system, and is maintained by the team.
4. **Workflow integration:** CI checks types, tests, Storybook builds, and applicable component boundaries. Changes still undergo appropriate review.
5. **Organizational scaling:** multiple frontend teams share and maintain the relevant assets, while adapting their local workflows.

The model can remain the same throughout. What changes is the engineering system around it.

## Using the ladder as a decision-making tool

Start with a bounded workflow rather than assigning a single score to the whole company. For example, assess API changes, UI component development, or pull request review separately.

Ask:

- What useful outcomes does the workflow already produce?
- Can the results be reproduced without the original developer?
- Which requirements are documented, and which are enforced?
- What happens when the agent produces incorrect or incomplete work?
- Who maintains the workflow and has authority to change it?
- What is the most important obstacle to improving outcomes?

Choose an investment that addresses the obstacle. If knowledge is trapped in one engineer's personal workflow, a shared skill with useful examples may be more valuable than a stronger model. If the team has shared rules but repeatedly violates them, adding a reliable verification mechanism may help more than writing additional instructions. If reviews are already overloaded, generating more PRs could amplify the bottleneck.

Fowler's [discussion of maturity models](https://martinfowler.com/bliki/MaturityModel.html) emphasizes that the useful output of an assessment is a set of improvement priorities, not a maturity score. He also highlights a deeper objection: an ordering of capabilities by maturity does not necessarily establish the best order in which to learn or implement them.

In practice, teams need not progress mechanically through every stage. Basic security boundaries and tests should exist before risky experiments, not be postponed until workflow integration. Existing CI and engineering standards can accelerate adoption without rebuilding them specifically for AI.

Different workflows may have different profiles: a component library could have integrated checks at level 4, while architecture exploration remains an intentionally supervised level-2 activity. These are illustrative assessments, not findings about any particular employer.

A lightweight assessment is often better than a formal maturity program. In a small team, good repository instructions, a few reusable skills, clear specifications, ordinary CI, and human code review may be sufficient. Beyond that point, complexity must justify itself.

## Measuring effectiveness rather than activity

Adoption telemetry has a legitimate role: it shows whether people actually try and continue using tools. But number of licenses, active users, tokens, generated code, agents, and merged PRs cannot independently establish economic or engineering value.

For a concrete workflow, consider the complete cycle: implementation, verification, review, rework, and integration. Useful evidence can include task lead time, review waiting time and effort, escaped defects, change failures, rework, and model or infrastructure costs. Select measures appropriate to the workflow and compare reasonably similar work. These are recommended evaluation dimensions, not universal targets.

Three research findings illustrate why this distinction matters.

### Microsoft Research — CLI coding agents, July 2026

[Adoption and Impact of Command-Line AI Coding Agents](https://www.microsoft.com/en-us/research/publication/adoption-and-impact-of-command-line-ai-coding-agents-a-study-of-microsofts-early-2026-rollout-of-claude-code-and-github-copilot-cli/) studied tens of thousands of Microsoft engineers during the early-2026 rollout of Claude Code and GitHub Copilot CLI.

Initial use spread primarily through social connections. Continued use was associated more strongly with coding activity than demographic characteristics. The researchers estimated approximately 24% more merged PRs among adopters over their counterfactual estimate, with the increase persisting during their four-month observation period.

This supports taking peer demonstrations and retention seriously during rollout. It does not establish a universal 24% productivity improvement: the study uses merged PRs as an output proxy, which cannot directly measure business value or quality.

### METR — experienced developers, 2025–2026

In a [randomized controlled trial published July 10, 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 16 experienced open-source developers completed 246 tasks in familiar repositories. With early-2025 AI tools enabled, tasks took 19% longer on average.

The [February 24, 2026 follow-up](https://metr.org/blog/2026-02-24-uplift-update/) suggested that later tools probably improved the situation, but participation selection and difficulty measuring concurrent agent work made the size of the improvement unreliable.

Do not universalize the original slowdown or the later tentative improvement. Tool capabilities, task types, developer experience, and measurement methods differ.

### DORA — generation versus verification, March 2026

[DORA's qualitative analysis](https://dora.dev/insights/balancing-ai-tensions/) describes how savings in initial code generation can be consumed by auditing and verification. Its discussion also notes associations between higher AI adoption, increased delivery throughput, and increased delivery instability.

This is not proof of universal causality. It illustrates the importance of examining the complete software delivery system rather than treating generation speed as the primary objective.

These studies address different populations, tools, time periods, and outcome measures. Their results should not be combined into a single estimate of AI productivity.

## Common failure modes and trade-offs

- **License rollout mistaken for transformation.** Tool availability matters, but it does not demonstrate sustainable use or improved outcomes.
- **Hero-dependent adoption.** A highly skilled engineer produces good results, but the workflow cannot be transferred.
- **Artifact theater.** Instructions and skills accumulate without owners, evaluation, or actual use.
- **Premature automation.** The team automates an unreliable process, increasing the rate at which it produces errors.
- **AI grading AI without independent evidence.** An AI review can help find issues but cannot replace appropriate deterministic checks or human risk acceptance.
- **Overstandardization.** Teams are required to use one technique regardless of domain, task, or existing infrastructure.
- **Maturity as a performance target.** Teams optimize for a higher score rather than a better engineering outcome.
- **Verification overload.** More generated changes increase reviewer workload and rework, shifting the bottleneck instead of removing it.

Alternatives to a formal ladder include a capability checklist, workflow-specific retrospectives, or direct bottleneck analysis. These may be more useful when capabilities develop independently or when a sequential maturity model suggests the wrong investment order.

## Connections to AI-assisted engineering practices

| Practice | Contribution to adoption |
|---|---|
| Prompt engineering | Finding effective individual interactions |
| Context engineering | Making outcomes less dependent on ad hoc context |
| Skills and reusable workflows | Preserving and transferring useful practices |
| AGENTS.md and invariants | Expressing shared engineering constraints |
| Specification-driven development | Defining expected behavior and acceptance evidence |
| Harness engineering | Providing bounded execution and feedback |
| CI/CD and architectural tests | Enforcing machine-checkable quality constraints |
| Multi-agent orchestration | Scaling task execution when appropriate |
| AI champions | Sharing practices through colleagues |
| Adoption authority and responsibility | Clarifying decisions, ownership, and accountability |
| Governed tool inventories | Managing approved tools, access, and risks |

These are complementary capabilities, not a mandatory checklist. The adoption ladder helps decide when a particular practice is worth introducing.

The central lesson is that adoption is not a progression from weak AI to strong AI. It is a progression from isolated tool use to a sustainable organizational ability to deliver useful, verified outcomes. The goal is not the highest stage but an appropriate engineering system for the work, risks, and scale involved.

## Sources / Further reading

Sources inspected during the learning session; last checked December 11, 2026.

- CMU SEI, [The AI Adoption Maturity Model v1.0](https://www.sei.cmu.edu/library/ai-adoption-maturity-model/), June 30, 2026; see also the [project overview](https://sei.cmu.edu/projects/ai-adoption-maturity-model-improving-how-organizations-adopt-ai-solutions/).
- MITRE, [The MITRE AI Maturity Model and Organizational Assessment Tool Guide](https://www.mitre.org/sites/default/files/2023-11/PR-22-1879-MITRE-AI-Maturity-Model-and-Organizational-Assessment-Tool-Guide.pdf), November 2023.
- DORA, [State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/), 2025.
- DORA, [AI Capabilities Model](https://dora.dev/ai/capabilities-model/report/), November 25, 2025.
- DORA, [Balancing AI tensions: Moving from AI adoption to effective SDLC use](https://dora.dev/insights/balancing-ai-tensions/), March 10, 2026.
- Microsoft Research, [Adoption and Impact of Command-Line AI Coding Agents](https://www.microsoft.com/en-us/research/publication/adoption-and-impact-of-command-line-ai-coding-agents-a-study-of-microsofts-early-2026-rollout-of-claude-code-and-github-copilot-cli/), July 2026.
- METR, [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), July 10, 2025.
- METR, [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/), February 24, 2026.
- Martin Fowler, [Maturity Model](https://martinfowler.com/bliki/MaturityModel.html), August 26, 2014.
