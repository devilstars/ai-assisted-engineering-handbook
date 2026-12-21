---
title: "Organizational adoption — Separating learning and delivery modes"
tags:
  - ai-engineering
  - organizational-adoption
  - learning
  - engineering-productivity
  - human-oversight
last_verified: 2026-12-16
---

# Separating learning and delivery modes

[Learning roadmap](../../ROADMAP.md)

Separating learning and delivery modes means deliberately distinguishing work whose primary purpose is to develop engineering competence from work whose primary purpose is to deliver an accepted engineering outcome.

This distinction matters because AI agents can help engineers complete increasingly sophisticated tasks without necessarily developing the skills needed to understand, reproduce or supervise those tasks. A merged pull request can be a genuine delivery success without being a learning success. Equally, a useful technical investigation can develop important competence without producing a mergeable change.

The point is not to choose learning over productivity. It is to recognize that these are different outcomes, both valuable, and that optimizing for one does not automatically optimize for the other.

## The same task in two modes

Imagine a Nuxt application that needs optimistic updates with TanStack Query. You have worked with frontend state management before, but have not yet developed a deep understanding of this particular caching and mutation mechanism.

Without an explicit distinction between modes, you might send a coding agent this request:

```text
Implement optimistic updates with rollback on error and
appropriate cache invalidation. Add tests.
```

The agent investigates the repository, implements the feature, adds tests and runs the checks. You review the changes and accept the result.

The task may have been completed successfully. But a week later, two overlapping mutations cause an inconsistent cache state. Can you explain which state transitions are possible? Can you diagnose the problem or judge whether the agent's proposed fix is safe?

The original successful delivery does not establish that you can.

In **learning mode**, you would investigate the behavior of optimistic updates, predict what happens when requests overlap, explore rollback and cache invalidation, and test your hypotheses. An agent could generate a small example, explain the mechanism, or challenge your reasoning. The required result is a better mental model that you can apply to another problem.

In **delivery mode**, you would define the expected behavior and relevant failure scenarios, delegate implementation to an agent, and verify that the resulting change satisfies its contract. You do not need to implement every routine detail yourself.

Both modes can use the same agent, repository, tests and tools. The difference is the primary objective and the evidence required to consider the work successful.

| Aspect | Learning mode | Delivery mode |
|---|---|---|
| Primary objective | Develop reusable competence | Deliver an accepted change |
| Agent's role | Tutor, research partner, challenger | Implementer, investigator, reviewer |
| Human's role | Actively develop understanding | Direct and verify the outcome |
| Success criterion | Ability to apply knowledge to a new case | Acceptance criteria and supporting evidence |
| Experiments | Useful when they develop understanding | Justified by their contribution to the outcome |
| Errors | Potential opportunities for learning | Defects to investigate and resolve |
| Code | A means of studying a mechanism | Part of the deliverable |
| Efficiency | Effective acquisition of knowledge | Time and total cost of an accepted outcome |

This is not a binary distinction between writing code manually and generating it with AI. An agent can generate code in learning mode, and an engineer can learn something during delivery. The modes define what must be achieved, not everything that may happen during the task.

## Learning is different from performance

The distinction between learning and immediate performance predates generative AI.

In their 2015 review, [Learning Versus Performance: An Integrative Review](https://doi.org/10.1177/1745691615569000), Nicholas Soderstrom and Robert Bjork distinguish observable performance during or shortly after practice from durable learning that supports later retention and transfer to new situations.

Their review draws on motor and verbal learning research. It shows that improvements during practice may not translate into durable learning, and that some conditions that make practice easier can reduce later retention or transfer.

Applied to AI-assisted engineering:

> The performance of an engineer using AI is not the same as the engineer's own competence.

A more capable model can improve the combined performance of the engineer and agent without increasing the engineer's understanding. That is not inherently a problem. Tools exist to extend human capabilities. It becomes a problem when the organization depends on human judgment but no longer develops the expertise required to exercise it.

There is also a difference between learning an underlying mechanism and learning how to use an agent effectively. Both can be legitimate learning goals, but success at prompting an agent to produce a working solution is not proof of mastery of the domain.

## What research on AI-assisted learning tells us

### Coding skill formation

Anthropic's [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills), published on January 29, 2026, describes a randomized controlled experiment involving 52 developers, mostly junior engineers. Participants were familiar with Python but unfamiliar with Trio, an asynchronous programming library.

Developers completed coding tasks with or without access to an AI assistant. Afterwards, both groups completed a quiz without AI.

| Measure | Without AI | With AI |
|---|---:|---:|
| Average quiz score | 67% | 50% |
| Task completion time | Approximately 25 minutes | Approximately 23 minutes |

The 17-percentage-point difference in quiz scores was statistically significant (p = 0.01). The approximately two-minute difference in completion time was not statistically significant. The largest quiz-score gap appeared in debugging questions.

The researchers also identified different patterns of AI use from recordings of the participants' work:

- **AI delegation:** the participant largely delegated implementation.
- **Progressive reliance:** the participant gradually moved from questions to delegation.
- **AI-led debugging:** the participant asked the AI to diagnose or resolve problems.
- **Generation followed by comprehension:** the participant generated code and then actively investigated its meaning.
- **Combined generation and explanation:** the participant requested and studied explanations alongside implementation.
- **Conceptual inquiry:** the participant asked questions about concepts while developing the solution independently.

The first three patterns were associated with lower quiz scores; the last three were associated with higher scores. In particular, generating code did not necessarily prevent learning if the developer actively developed their own understanding afterwards.

These observations are associations, not causal findings about the six individual patterns. The subgroups were small. The randomized comparison supports an effect of access to AI in that specific experiment, but it does not establish that every form of AI assistance impairs learning.

The wider limitations matter: predominantly junior participants, one unfamiliar Python library, a small sample, a short task and an immediate post-task assessment. The study does not demonstrate long-term skill loss in senior developers, measure the effect of modern coding agents across entire projects, or establish that all delegation is harmful.

### Independent evidence from education

In [Generative AI without guardrails can harm learning: Evidence from high school mathematics](https://doi.org/10.1073/pnas.2422633122), published in PNAS on June 25, 2025, Bastani and colleagues compared ordinary GPT-based assistance with an AI tutor designed to preserve active learning, alongside a control group.

Both AI-assisted groups performed better during assisted practice. After AI access was removed, the group using ordinary assistance performed worse than the control group. The negative effect was largely mitigated in the tutor condition, where the system was designed to provide guided help instead of simply supplying answers.

The study concerns school mathematics, not professional software engineering. It is supporting evidence for the broader distinction between assisted performance and skill acquisition, not an estimate of the effect of coding agents on experienced engineers.

Together with the Anthropic study, it provides a reason to consider the design of AI interactions when the objective is learning. It does not establish a universal learning-to-delivery ratio or prove that a particular organizational policy is optimal.

## Cognitive offloading and meaningful oversight

**Cognitive offloading** means using an external tool to perform part of a mental task. It is a normal and often useful part of engineering. We delegate remembering syntax to documentation, mechanical transformations to tools, and repetitive implementation to agents.

The important question is not whether we offload work, but which work we offload and what knowledge we still need.

Consider four illustrative levels:

| Level | Examples |
|---|---|
| Mechanical work | DTO boilerplate, formatting, conventional scaffolding |
| Implementation | Implementing a known API contract or component behavior |
| Diagnosis and design | Finding root causes, comparing transaction or architecture strategies |
| Decision and evaluation | Judging correctness, acceptable risk and readiness for release |

These are not a formal maturity model. They illustrate that delegating the production of an answer is different from delegating the ability to evaluate it.

If you understand how a Symfony API is designed, delegating another conventional endpoint need not be a meaningful learning opportunity. You already have the mental model required to review the implementation and can spend your time elsewhere.

If you are unfamiliar with transaction boundaries, locking, retries and idempotency, repeatedly delegating these decisions may leave you unable to recognize the failure scenarios that matter. An agent might create an apparently plausible design and tests that share its assumptions.

A practical rule of thumb is:

> Delegate execution of familiar work. Deliberately learn the areas in which you will need to evaluate unfamiliar work.

This is a recommendation, not an absolute requirement that every developer personally master every implementation detail. Reliable contracts, independent tests, specialist review and other verification mechanisms can make delegation reasonable beyond an individual's expertise. The organization still needs a credible basis for accepting the result.

Nor is avoiding AI sufficient for learning. Repeating familiar implementation work manually may teach little. The objective is to engage with the decisions, explanations and failure modes that develop useful competence.

## Choosing and switching modes

The mode should follow the intended outcome, existing competence and the importance of independent judgment.

| Situation | Reasonable approach |
|---|---|
| Adding a routine Symfony endpoint under established conventions | Delivery: delegate implementation and verify the contract |
| Understanding a previously unfamiliar concurrency mechanism | Learning: predict behavior, investigate examples and validate understanding |
| Releasing an urgent bug fix | Delivery: prioritize safe resolution; revisit any critical knowledge gap afterwards |
| Adopting a new AI workflow across the team | Learning and experimentation first, then bounded delivery using the validated approach |
| Maintaining a poorly understood high-risk subsystem | Investigate the important gaps and obtain appropriate expertise before relying on delegation |
| Routine component-library adjustments with clear acceptance criteria | Delivery, unless there is a specific learning objective |

It is possible to switch modes within one task. In the optimistic-update example, a short learning phase could focus on mutation ordering and rollback behavior. Once the engineer knows enough to specify the constraints and assess the solution, the task can move into delivery mode.

The reverse switch is also legitimate. During delivery, an unexpected failure may reveal that the engineer or team lacks a meaningful model of the underlying behavior. Pause delegated implementation where necessary, investigate the missing knowledge, and then resume delivery with clearer requirements.

This need not involve two tickets, two worktrees or two separate agent conversations. Those boundaries can be useful when experiments should not affect production code, but the minimal technique is simply to make the current objective explicit.

The threshold for switching should be proportionate. Do not turn every routine task into a tutorial. Conversely, do not treat a deadline as a reason to accept a change that nobody is equipped to verify.

## Instructing coding agents

The following prompts are illustrative and were not executed as experiments during the learning session.

### Learning mode

```text
We are working in learning mode.

My goal is to understand concurrency and cache consistency
in optimistic updates, not simply implement the feature.

Use the current codebase as context.

Explain the relevant mechanisms and failure scenarios.
Challenge my assumptions and let me reason about important
design decisions before providing the solution.

Generate examples when useful, but do not modify
production code without my approval.
```

This request gives the agent a learning objective and a boundary. The agent can help uncover relevant repository context, explain concepts, propose examples and review the engineer's hypotheses, but it should not silently replace the reasoning that the engineer needs to practice.

Useful follow-up instructions include asking the agent to withhold the full solution until you have proposed an approach, to identify important misconceptions, or to change the example so you can test whether your understanding transfers.

A generated explanation is still an agent output, not proof of correctness. Verify important claims using the project's actual behavior, authoritative documentation and focused tests.

### Delivery mode

```text
We are working in delivery mode.

Implement the specified optimistic update behavior according
to the existing project conventions and acceptance criteria.

Resolve routine implementation decisions independently.
Escalate ambiguities that affect data correctness
or public contracts.

Run the relevant checks and report the evidence,
remaining risks, and unresolved issues.
```

This request prioritizes a verified outcome, gives the agent autonomy over routine decisions, and preserves human control over consequential ambiguities.

It does not require the agent to explain every trivial implementation choice. It does require enough evidence for the engineer to judge acceptance.

### Tool support in Claude Code and Codex

Claude Code provides built-in output styles that can support different forms of collaboration. According to the [official output styles documentation](https://code.claude.com/docs/en/output-styles), checked on December 16, 2026:

- **Default** supports ordinary engineering work.
- **Explanatory** supplements implementation with short explanations of engineering choices.
- **Learning** adds explanations and leaves small implementation decisions for the human, using `TODO(human)` markers.

The documentation specifies that the standalone output-style command is available from Claude Code v2.1.269:

```text
/output-style learning
```

Or:

```text
/output-style explanatory
```

The configured style can also be selected through supported settings interfaces. Consult the current documentation if the installed version or interface differs.

An output style influences agent behavior; it is not an organizational policy, a security boundary or a guarantee of learning. In particular, learning style can still involve file modifications. If that is inappropriate for the exercise, specify and enforce the relevant permission or workspace boundaries separately.

In Codex, the conceptual approach can be implemented with ordinary task instructions, as illustrated above. No special CLI mode, flag or additional infrastructure is required for the technique itself.

## Evaluating the two kinds of outcome

The evidence needed to establish learning is different from the evidence needed to accept software.

For learning, useful lightweight evidence includes the ability to:

- explain why an approach works and where it fails;
- predict the effect of a changed assumption;
- diagnose an unfamiliar variation of the original problem;
- compare alternatives and justify a choice;
- identify when an AI-generated answer is incomplete or incorrect.

A short transfer exercise can be more informative than asking whether someone understood a generated explanation. For example, after investigating optimistic updates with AI, predict what should happen when two requests finish in the opposite order from the order in which they started, then check the prediction. This is an optional practical check, not a mandatory laboratory.

For delivery, the evidence instead concerns the product change:

- requirements and acceptance criteria are satisfied;
- relevant automated and manual checks pass;
- important failure scenarios and compatibility concerns are addressed;
- residual risks are understood and accepted by the responsible people.

| Outcome | Learning success? | Delivery success? |
|---|---|---|
| Agent completes a task but the engineer gains no new understanding | No, if learning was the goal | Possibly |
| Engineer develops understanding but creates no production-ready code | Possibly | No, if a change was required |
| Engineer develops understanding and ships a correct, verified change | Yes, if the competence is demonstrated | Yes |
| Agent produces code but nobody establishes its correctness | Not established | No |

Avoid inferring learning from the number of AI conversations, the amount of code manually typed or the number of hours spent studying. Avoid inferring delivery quality from generation speed, token volume or the number of pull requests alone.

## Why this is an organizational adoption problem

An individual can choose healthier patterns of collaboration, but organizations also determine which kinds of work receive time, recognition and resources.

James March's foundational paper, [Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71), published in February 1991, distinguishes:

- **Exploration:** discovering possibilities, experimenting and developing new approaches.
- **Exploitation:** refining and efficiently applying established knowledge and practices.

The two compete for limited resources, and exploration often has less immediate and less predictable returns. An organization that optimizes for short-term exploitation can underinvest in the activities that sustain its longer-term effectiveness. An organization that only explores may fail to realize the benefits of what it discovers.

These concepts are related to learning and delivery modes but not identical. Learning can include mastering already established practices, and delivery can require exploration when requirements or technical behavior are uncertain.

Now imagine an engineering team that evaluates AI adoption mainly through the speed of task completion. Developers have rational incentives to delegate as much as possible and avoid study or experimentation that does not immediately result in a merged change.

Short-term performance might improve while the team becomes less able to diagnose unfamiliar failures, evaluate agent-written changes or improve the agent workflows it depends on.

This is an illustrative organizational risk, not an observed outcome from a particular company.

A sensible adoption policy treats purposeful learning as legitimate engineering work. It also distinguishes learning investments from the ongoing cost of delivering changes. If a team spends time validating a new agent configuration, that work should not be mistaken for the normal recurring cost of using the validated configuration.

The same applies to shared engineering competence. It is not necessary for everyone to master every subject equally. The team can distribute expertise, document validated practices, capture failure cases in regression checks and obtain independent specialist review when needed.

However, artifacts and automated checks cannot simply be presumed to replace all human understanding. Someone must be able to maintain the checks, interpret surprising outcomes and decide when they no longer cover the relevant risks.

### Lightweight team practice

A team can start without adopting a new methodology or infrastructure:

- Agree on the primary purpose of unusual or exploratory tasks.
- Protect reasonable time to address strategically important knowledge gaps.
- Allow routine, well-understood work to proceed through a delivery-oriented agent workflow.
- Capture useful findings from investigations in existing documentation, tests, project instructions or review practices when appropriate.
- Review whether newly established practices work for someone other than their author before relying on them broadly.

There is no research-backed universal percentage of working time that should be assigned to learning mode. The appropriate balance depends on the team's existing expertise, rate of technical change, verification capabilities and delivery obligations.

Related handbook topics include verifying practice transfer without its author, turning expert feedback into regression checks, representative configuration regression suites, bounded rollout and the total cost of accepted changes.

## Common mistakes and limits

**Treating successful delivery as proof of learning.** A passing test and a merged pull request establish something about an artifact, not necessarily what its author can do in a different context.

**Treating learning as passive consumption.** Reading an excellent generated explanation can help, but later application, diagnosis or explanation is stronger evidence that the underlying knowledge was acquired.

**Forcing engineers to write familiar boilerplate manually.** This adds cost without necessarily developing useful capability. Focus practice on consequential knowledge gaps.

**Delegating every difficult decision because an agent can attempt it.** If the engineer cannot evaluate the result and there is no adequate independent verification, faster generation does not remove that gap.

**Measuring learning by delivery metrics.** A useful investigation may have no mergeable output. Equally, a learning label must not substitute for evidence that competence or organizational understanding actually improved.

**Turning the distinction into bureaucracy.** Separate repositories, mandatory training checkpoints and elaborate mode-selection systems are unnecessary for many teams. Explicit intent and a proportional check are often sufficient.

**Assuming learning and delivery can never coexist.** Real delivery tasks can be excellent opportunities for learning, and a learning exercise can yield useful code. The goal is to distinguish acceptance criteria, not prohibit overlap.

## Key takeaway

AI-assisted engineering separates the capability to produce software from the human capability to understand and supervise its production.

A mature engineering organization must develop both reliable delivery capacity and the competence needed to direct, evaluate and improve that capacity.

Learning mode is not an immature form of delivery mode. It is a different kind of engineering work.

Use delivery mode when you have a sufficiently understood objective and a credible way to verify the result. Use learning mode when developing the knowledge or practice is itself the result that matters.

## Sources and further reading

- Nicholas C. Soderstrom and Robert A. Bjork, [Learning Versus Performance: An Integrative Review](https://doi.org/10.1177/1745691615569000). *Perspectives on Psychological Science*, March 2015, 10(2), 176–199. [Author-hosted full text](https://bjorklab.psych.ucla.edu/wp-content/uploads/sites/13/2016/11/soderstorm_ra_learningvsperformance.pdf).
- Anthropic, [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills), January 29, 2026. Research report with the randomized comparison and observational interaction-pattern analysis.
- Hamsa Bastani et al., [Generative AI without guardrails can harm learning: Evidence from high school mathematics](https://doi.org/10.1073/pnas.2422633122). *PNAS*, June 25, 2025. Supporting evidence from education, not direct evidence about software engineering.
- James G. March, [Exploration and Exploitation in Organizational Learning](https://doi.org/10.1287/orsc.2.1.71). *Organization Science*, February 1991, 2(1), 71–87.
- Anthropic, [Claude Code — Output styles](https://code.claude.com/docs/en/output-styles). Official product documentation checked December 16, 2026.

The technical examples, proposed prompts, mode-selection guidance and team practices in this note are illustrative engineering recommendations. They were not executed or experimentally validated during the session.
