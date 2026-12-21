---
title: "How to Study Engineering Methodologies"
tags:
  - ai-engineering
  - engineering-methodologies
  - learning
  - evidence-based-engineering
last_verified: 2026-12-01
---

# How to Study Engineering Methodologies

[Learning roadmap](../../ROADMAP.md)

Studying an engineering methodology means learning how to make engineering decisions, not merely memorizing a workflow. The aim is to understand which problem a methodology solves, why it works, when it is worth using, and how to adapt it without losing its benefits.

This matters particularly in AI-assisted software engineering. Coding agents such as Codex and Claude Code can produce specifications, plans, tests, implementations and review reports. Generating these artifacts is not the same as solving the engineering problems they are supposed to address. The engineer remains responsible for choosing an appropriate approach, defining meaningful outcomes and verifying that the work actually achieves them.

## Start with the problem, not the procedure

Consider Test-Driven Development (TDD). Suppose we need to add content-item archiving to a Symfony API. This is an illustrative scenario, not an experiment performed during this session.

A superficial understanding of TDD consists of remembering its cycle:

1. **Red:** write a failing test.
2. **Green:** implement enough behavior to make it pass.
3. **Refactor:** improve the implementation without changing verified behavior.

The engineer might instruct an agent:

```text
Implement content item archiving using TDD.
Follow the Red–Green–Refactor cycle.
```

The agent may return working code and passing tests. But the tests might cover only a successful request while overlooking authorization, persistence or the behavior of archived items. The workflow can look correct without delivering its intended value.

A deeper understanding begins with the behavior that needs to be established. For example:

- An archived item disappears from the active list.
- Archiving preserves the underlying data rather than physically deleting it.
- A user cannot archive an item belonging to another organization.
- Repeated archiving does not corrupt application state.

These are illustrative product requirements; the real behavior must be agreed with the relevant stakeholders.

A more useful instruction would be:

```text
Implement content item archiving using TDD.

Start with one observable behavior at a time.
Write a test expressing the expected behavior.
Run it and verify that it fails for the expected reason.
Implement the smallest change that makes it pass.
Refactor while preserving verified behavior.

Do not weaken existing assertions to make tests pass.
Report the observed test results and any unresolved behavior.
```

The difference is not simply a more detailed prompt. The second engineer understands the mechanism: expressing behavior before implementation creates a short feedback loop that guides the implementation. A meaningful failing test demonstrates that the check can detect the missing behavior. Small changes make failures easier to localize.

A green test suite is evidence about the behavior it checks, not proof that every requirement is satisfied. A test that fails because of broken fixtures rather than missing behavior does not establish a meaningful Red phase either.

Martin Fowler's [Self Testing Code](https://martinfowler.com/bliki/SelfTestingCode.html) (2014) distinguishes TDD from the broader practice of maintaining effective automated tests. TDD is one way of producing self-testing code, but tests written after implementation can also provide a valuable regression safety net. Understanding this distinction helps you choose a technique rather than treating test-first development as the only legitimate way to test software.

## Decompose a methodology into its essential parts

A methodology becomes easier to reason about when separated into layers. The following is a proposed study framework, not a standardized taxonomy.

| Layer | Question |
|---|---|
| Problem | What is going wrong in the existing way of working? |
| Goal | What improvement are we trying to achieve? |
| Principles | What ideas guide decisions and trade-offs? |
| Mechanism | How is the improvement expected to arise? |
| Practices | What concrete actions put the mechanism into operation? |
| Artifacts | What is produced: tests, specifications, code, reports? |
| Evidence | What observations indicate that the goal has been achieved? |

Also examine prerequisites, limitations, costs and alternatives. A method that depends on quick, reliable tests becomes less effective when the tests take an hour or fail unpredictably.

The distinction between principles and practices has a precedent in Extreme Programming. In [Principles of XP](https://martinfowler.com/bliki/PrinciplesOfXP.html) (2003), Fowler describes Kent Beck's principles as an intermediate layer between broad values and concrete practices. Principles help engineers select and adapt practices rather than follow them mechanically.

### Compare TDD, Spec-Driven Development and Tracer Bullets

| Layer | TDD | Spec-Driven Development (SDD) | Tracer Bullets |
|---|---|---|---|
| Problem | Unclear behavior and unsafe changes | Ambiguous or inconsistent requirements | Integration problems discovered too late |
| Goal | Controlled implementation of behavior | Implementation aligned with agreed requirements | Early validation of a connected solution |
| Mechanism | Rapid feedback from tests | Explicit shared expectations | A minimal working end-to-end slice |
| Practice | Red–Green–Refactor | Specify, implement, verify | Build a thin vertical slice through relevant layers |
| Artifacts | Tests and implementation | Specification, code and checks | Working vertical slice |
| Evidence | Relevant observed behavior passes checks | Agreed acceptance criteria are met | Real components interact as intended |

These are simplified analytical models, not exhaustive definitions. In particular, SDD has competing interpretations; its name alone does not establish a specific tool or workflow.

The approaches are not necessarily competitors. They address different kinds of uncertainty. For a new Symfony API, TypeScript SDK and Nuxt feature, a specification can clarify the contract, a Tracer Bullet can validate the integration path, and TDD can guide individual operations. A successful vertical slice does not establish that all business rules or production requirements are satisfied.

## Distinguish mechanisms from rituals

A **mechanism** is the proposed causal connection between an action and its benefit. A **ritual** is the outward performance of an action without preserving that connection.

| Practice | Intended mechanism | Ritual or failure mode |
|---|---|---|
| TDD | Observable behavior guides implementation | Agent writes trivial tests or weakens assertions |
| Code review | Scrutiny reveals defects and poor decisions | Agent approves a diff without examining risks |
| Specification | Shared expectations reduce ambiguity | Agent generates a long document nobody validates |
| Planning | Resolve relevant uncertainty before implementation | A plan is created but ignored |
| Context Engineering | Relevant information improves decisions | All documentation is loaded regardless of relevance |
| Independent review | A separate assessment can reveal overlooked defects | Another agent simply repeats the implementer's reasoning |

Agents make rituals particularly cheap. A polished report can give the impression of control without providing meaningful evidence of control. Even a second agent is not automatically independent in its judgment: it may share assumptions, context or systematic blind spots with the first.

A useful diagnostic question is:

> If an agent follows every prescribed step but fails to deliver the expected benefit, how would I notice?

For TDD, inspect whether the tests express meaningful externally observable behavior and whether the relevant failure was observed before the fix. For code review, look for grounded findings and evidence of the risks actually examined. For specifications, check whether important ambiguity has been resolved and whether acceptance criteria match the intended behavior.

Do not confuse an artifact with its outcome. A specification is not agreement, a plan is not execution, and a review report is not evidence that a system is defect-free.

## Learn through contrasting cases

Studying only successful demonstrations creates a distorted understanding. If every example of SDD involves a large feature, you may conclude that every change requires a detailed specification. Instead, compare cases that differ in uncertainty, coupling, risk and reversibility.

| Scenario | Appropriate approach and reasoning |
|---|---|
| Change a button color in Nuxt UI | If the desired appearance is clear and the change is local and reversible, a short instruction and visual check may suffice. A full specification would probably add overhead. |
| Change the public API of a shared component | Existing consumers and compatibility matter. A compact contract describing accepted inputs, outputs and migration expectations may be worthwhile. |
| Build a module across Symfony API, SDK and Nuxt | Cross-layer contracts, authorization and business rules create meaningful coordination risks. A more substantial specification and integration checks may pay off. |

The important lesson is not that one artifact size fits each category. A seemingly small change can be risky if it affects a widely used shared component. The relevant distinction is the cost of getting the decision wrong, not the number of lines changed.

This study technique is known as **contrasting cases**. Schwartz and Bransford's [A Time for Telling](https://doi.org/10.1207/s1532690xci1604_4) (1998) examines how comparing cases can prepare learners to recognize distinctions and benefit from subsequent explanations. The research supports an educational approach combining comparison with explanation, not a guarantee that comparison alone produces understanding.

Applying this research to experienced software engineers studying AI-assisted methodologies is a reasoned adaptation. The study did not directly evaluate that population or coding-agent workflows.

When studying a new method, compare at least three situations: one where it is useful, one where it is unnecessary overhead, and one where it is followed correctly in appearance but fails in substance. Then explain which differences between the situations matter. This develops knowledge that can transfer to unfamiliar tasks.

## Treat methodological claims as engineering hypotheses

A claim such as “Spec-Driven Development improves AI developer productivity” is too broad to guide an engineering decision. What kinds of tasks? What definition of productivity? Compared with which alternative? At what cost?

A more useful hypothesis is:

> For changes spanning Symfony API, TypeScript SDK and Nuxt frontend, a preliminary contract specification should reduce repeated corrections caused by incompatible assumptions between layers.

This identifies a task class, an intervention, an expected outcome and a proposed mechanism. It can be evaluated against the alternative of proceeding with a shorter task description and clarifying requirements during implementation.

Kitchenham, Dybå and Jørgensen's [Evidence-Based Software Engineering](https://ebse.webspace.durham.ac.uk/ebse-bibliography/evidence-based-software-engineering/) (ICSE 2004) argues for using research evidence in software engineering decisions while recognizing domain-specific limitations. Participants' skills influence experimental results, and effects after deployment can be difficult to establish.

Separate three kinds of support when studying a method:

- **Empirical evidence:** observations from experiments or systematic measurement, interpreted within the study's scope.
- **Practitioner experience:** useful reports from real work, potentially affected by selection bias and local conditions.
- **Recommendations and reasoning:** plausible guidance based on mechanisms and trade-offs, which may still require validation.

Vendor documentation is useful for understanding how a tool works; it is not by itself proof that using the tool improves delivery outcomes. An agent's explanation of why a workflow should work is similarly a hypothesis unless supported by evidence.

### A concrete warning from AI productivity research

In its [July 2025 randomized study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), METR examined 16 experienced open-source developers completing 246 tasks in familiar repositories using tools available in February–June 2025. Participants predicted that AI would reduce completion time by 24%, but the measured result was a 19% increase in completion time.

In its [24 February 2026 follow-up](https://metr.org/blog/2026-02-24-uplift-update/), METR reported indications that newer tools were likely helping developers complete work faster. However, changes in participation, task selection and the difficulty of measuring work involving concurrent agents made the size of that effect unreliable.

These are historical findings, not measurements of December 2026 models or a comparison of engineering methodologies. The important lesson is that subjective productivity, measured outcomes and the applicability of results to another setting are separate questions.

### Evaluate a methodology locally when worthwhile

For a recurring task class, a small comparison can help establish whether a practice is worth retaining. This is optional, not a required laboratory.

For example, compare similar cross-layer changes using a short task description versus an explicit contract specification. Consider total human effort, including clarification, review and rework; contract mismatches; missed acceptance criteria; and agent time or cost where relevant. Keep the quality bar comparable and avoid attributing every difference to the methodology: task complexity, agent choice, repository familiarity and tooling can confound the result.

A handful of tasks may justify a local workflow adjustment but cannot establish a universal causal result. Stop collecting measurements when the cost of greater certainty exceeds the value of the decision.

## Translate understanding into agent instructions

The human should define the goal, constraints, meaningful acceptance criteria and which decisions require clarification. The agent can often perform the mechanics: investigate the repository, draft a specification, implement incremental changes, run checks and collect evidence.

When delegating a methodology, describe its essential mechanism and verification requirements, not only its name. For instance, for a shared component API change, ask the agent to identify affected consumers, clarify ambiguous compatibility expectations, implement the agreed change, and verify representative callers. A detailed spec may not be necessary if those needs can be captured in a short contract.

Reusable project rules, such as instructions in an `AGENTS.md` file or an agent skill, can encode recurring practices when they are genuinely appropriate across the relevant project scope. Task-specific business decisions belong in the task or specification. Do not turn a useful practice into an unconditional repository-wide rule merely because an agent can execute it.

The execution of a method may be delegated; responsibility for choosing it and judging its effectiveness cannot be delegated away.

### Use AI as a comparative research tutor

Instead of asking an agent simply to explain a methodology and list best practices, ask it to help evaluate the underlying engineering decision.

```text
Help me understand [methodology] as an engineering decision,
not just as a workflow.

Explain the problem it solves, its underlying mechanism,
and the conditions required for it to work.
Compare it with alternative approaches that solve the same problem.

Show three realistic software engineering scenarios:
- One where the methodology is valuable.
- One where it is unnecessary overhead.
- One where following it mechanically produces a poor result.

Distinguish empirical evidence, practitioner experience,
and your own recommendations.

Explain how AI coding agents change its execution, risks,
costs, and verification requirements.

Do not assume the methodology is inherently superior to its alternatives.
```

For unfamiliar or rapidly evolving methods, request primary sources and verify the actual passages and dates. The agent can help identify alternatives and challenge assumptions, but you should be able to explain your final decision independently.

## Reusable methodology study checklist

- [ ] **Problem:** What specific engineering problem does the method address?
- [ ] **Mechanism:** Why should its practices produce the desired effect?
- [ ] **Prerequisites:** Which technical, organizational or knowledge conditions must hold?
- [ ] **Practices:** Which actions are essential, and which are optional implementations?
- [ ] **Evidence:** Which benefits are demonstrated, and which are merely expected?
- [ ] **Failure modes:** How could the method fail even when its visible steps are followed?
- [ ] **Alternatives:** What other approaches solve the same problem, and at what cost?
- [ ] **Delegation:** What can an agent execute and what must the engineer decide or verify?

The depth of study should be proportional to the cost, risk and reversibility of adopting the approach. A lightweight practice may need little more than a clear mechanism and a useful comparison. A team-wide mandatory workflow deserves stronger evidence and a careful evaluation of overhead.

## Levels of mastery

The following is a proposed learning model, not an official maturity scale:

| Level | Capability |
|---|---|
| 1. Recognition | I can identify and describe the methodology. |
| 2. Execution | I can carry out its practices. |
| 3. Understanding | I can explain how those practices produce benefits. |
| 4. Selection | I can choose when to use it and when not to. |
| 5. Adaptation | I can change the workflow while preserving the useful mechanism. |
| 6. Delegation | I can instruct an agent to execute it and evaluate the resulting evidence. |

These capabilities can develop together; they are not mandatory sequential gates. For an experienced engineer using coding agents, understanding, selection, adaptation and delegation are especially valuable. Adaptation does not mean every modified workflow should retain the original methodology's label. If the essential mechanism changes, it may be better understood as a different approach.

The ultimate goal is not to collect methodologies. It is to design engineering workflows from understandable, justified and verifiable mechanisms, combining techniques where they address different problems and removing them where their costs outweigh their benefits.

## Sources / Further reading

- Martin Fowler, [Principles of XP](https://martinfowler.com/bliki/PrinciplesOfXP.html), 4 October 2003. Principles as a bridge between values and practices.
- Martin Fowler, [Self Testing Code](https://martinfowler.com/bliki/SelfTestingCode.html), 1 May 2014. Distinguishes automated regression safety from the specific practice of TDD.
- Daniel L. Schwartz and John D. Bransford, [A Time for Telling](https://doi.org/10.1207/s1532690xci1604_4), *Cognition and Instruction*, 16(4), 1998. See also the [ERIC record](https://eric.ed.gov/?id=EJ582423). The publisher page was inaccessible during the final recheck; the bibliographic record and publicly indexed paper passages support the limited educational claim used here.
- Barbara A. Kitchenham, Tore Dybå and Magne Jørgensen, [Evidence-Based Software Engineering](https://ebse.webspace.durham.ac.uk/ebse-bibliography/evidence-based-software-engineering/), ICSE 2004, pp. 273–281. [Paper PDF](https://www.st.cs.uni-saarland.de/edu/empirical-se/2006/PDFs/kitchenham04_.pdf).
- METR, [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 10 July 2025. [Research paper](https://arxiv.org/abs/2507.09089).
- METR, [We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/), 24 February 2026. Discusses selection effects and the limits of newer productivity estimates.
