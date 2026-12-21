---
title: "Organizational adoption — Adaptively restoring operator participation"
tags:
  - ai-engineering
  - organizational-adoption
  - human-oversight
  - adaptive-automation
  - context-engineering
last_verified: 2026-12-21
---

# Adaptively restoring operator participation

[Learning roadmap](../../ROADMAP.md)

Adaptive restoration of operator participation** is the practice of bringing a human back into an automated workflow at the appropriate time, with enough current context and the right degree of involvement to make a meaningful decision or perform useful work.

It matters because an engineer can delegate several hours of work to coding agents while remaining responsible for its outcome. When a decision becomes necessary, the engineer may no longer know what the agents have discovered, what has changed, or why the decision matters. Asking for an approval is easy; making that approval informed is much harder.

The goal is not to keep the engineer in every agent conversation. It is to let the engineer leave the workflow and return effectively when their participation is needed.

This note draws on research on human factors, interrupted programming tasks, and AI-assisted engineering.

## A concrete example

Imagine a Content Library feature in a monorepo. Agents are working on a Symfony API, a TypeScript SDK, a Nuxt application, and shared UI components. You are handling other work while they make progress.

An agent investigates pagination and discovers that the existing offset-based API can produce duplicate results when records are inserted or removed between requests.

Without context restoration, the agent sends:

> Should we switch to cursor-based pagination?

The agent has respected the human decision boundary, but you still have to reconstruct the entire situation. Which endpoint is affected? What changed? Is the current behavior a real bug? Which clients depend on the existing contract? Is changing that contract authorized?

With context restoration, the agent sends something like this:

> **Decision required:** May the Content Library list endpoint change its pagination contract?
>
> **Original goal:** Provide a paginated list of materials without breaking supported clients.
>
> **New finding:** In the integration scenario where a new record is inserted between page requests, offset-based pagination can return a duplicate record.
>
> **Options:**
> - Keep the existing contract. This preserves current SDK compatibility, but the identified limitation remains unless addressed another way.
> - Introduce cursor-based pagination. This can improve traversal consistency under suitable ordering and cursor semantics, but requires coordinated API and SDK changes.
>
> **Evidence:** Link to the reproduction test, relevant OpenAPI definition, and existing client usages.
>
> **Current state:** Changes to the public contract are paused. Independent UI work can continue.
>
> **Decision needed:** Is a contract change permitted, or must we preserve compatibility?

This is an illustrative scenario, not an experiment performed on an existing repository. Cursor pagination does not guarantee snapshot consistency in all circumstances; the exact ordering, mutations, and semantics still need verification.

The second message restores enough understanding for you to participate immediately. It also distinguishes a technical recommendation from a decision about compatibility and scope that the agent is not authorized to make.

## Why people fall out of the loop

The underlying problem predates AI coding agents.

In [Ironies of Automation (1983)](https://doi.org/10.1016/0005-1098%2883%2990046-8), Lisanne Bainbridge described a contradiction in industrial automation: machines take over ordinary operations, but people remain responsible for diagnosing failures and recovering the system. Less active involvement can weaken the very skills and knowledge needed during abnormal conditions.

This is related to the **out-of-the-loop performance problem**. In [Endsley and Kiris (1995)](https://doi.org/10.1518/001872095779064555), reduced situation awareness was associated with worse decision performance after an automated navigation system failed. A shift from actively processing information to passively monitoring it was a likely contributor.

For software engineering, distinguish three problems:

| Problem | Example | Appropriate response |
|---|---|---|
| Context loss | You no longer remember why an API contract was selected. | Restore relevant goals, decisions, and artifacts. |
| Loss of situation awareness | You remember yesterday's design but do not know that the agent has found a new dependency today. | Reconstruct the present state and explain the changes. |
| Skill degradation or insufficient skill development | You cannot independently diagnose a class of errors that agents routinely resolve for you. | Restore active practice, investigation, or learning opportunities. |

They can reinforce each other, but they are not interchangeable. A good summary may restore the context of a task. It cannot replace missing technical expertise.

A possible reinforcing cycle is:

    More autonomy
        -> less active human involvement
        -> weaker understanding or skills
        -> less effective intervention
        -> greater dependence on automation

This is a risk, not an inevitable consequence of every delegated task. Automation can still improve overall performance when it is designed around the capabilities of both humans and machines.

### Evidence for temporary reallocation of work

In [Effects of adaptive task allocation on monitoring of automated systems (1996)](https://doi.org/10.1518/001872096778827279), Parasuraman, Mouloua, and Molloy studied participants monitoring automated engine-status tasks in a flight simulation.

After an initial period of automation, two experimental groups temporarily performed the task manually: one group according to a fixed schedule, the other only when monitoring performance failed to meet a criterion. Both groups subsequently detected more automation failures than the groups that remained under automation throughout.

The experiment supports the possibility that temporary active involvement can improve later monitoring. Related experiments also suggest that switching too frequently or too infrequently can reduce benefits ([Hilburn et al., 1993](https://ntrs.nasa.gov/citations/19950063460)).

These findings are not a prescription for coding agents. In particular, the experiment's 40-minute automated period and 10-minute manual period do not establish an appropriate schedule for software development. The transferable lesson is that the division of work can change over time instead of being permanently assigned to either the person or the automated system.

## Restoring a programmer's working context

Research on interrupted programming tasks provides a more direct foundation for developer workflows.

In [Resumption strategies for interrupted programming tasks](https://doi.org/10.1007/s11219-010-9104-9) (2011; published online in 2010), Chris Parnin and Spencer Rugaber examined approximately 10,000 recorded sessions of 86 programmers and surveyed 414 programmers. They distinguished four components of working state:

- **Artifacts:** the relevant code and other materials.
- **Plans:** the actions intended to complete the task.
- **Goals:** the outcomes being pursued.
- **Representations:** the mental model of the task and the relevant domain knowledge.

They observed that resuming work often required navigation and reconstruction rather than an immediate return to editing. Only around 10% of recorded sessions resumed coding activity within a minute; around 7% required no navigation elsewhere before editing. These observations describe the studied sessions, not universal estimates of interruption costs.

In [Evaluating Cues for Resuming Interrupted Programming Tasks (2010)](https://www.microsoft.com/en-us/research/publication/evaluating-cues-for-resuming-interrupted-programming-tasks/), Parnin and Rob DeLine also compared automated resumption cues with developer notes. In their controlled lab study, participants who received either of the automated cues completed tasks successfully about twice as often as the participants relying on notes alone.

The implication for agent workflows is that preserving a useful trace of work can help a person regain their mental model. A chronological record, focused code snippets, and links to the relevant artifacts may be more helpful than an isolated reminder.

### From remembering context to recovering current context

In an ordinary interrupted task, you may return to essentially the same state you left. Collaborative development can already violate this assumption, and autonomous agents make continuing changes during your absence much more routine.

When returning to an agent-driven task, you need both:

- The context of the task as you last understood it.
- The difference between that understanding and the present state.

Call this difference the **context delta**. It is a useful descriptive term here, not a standardized measurement.

A useful context delta explains:

- What has changed since your last involvement.
- Which decisions are still valid, which are new, and which previous assumptions are no longer supported.
- Which new test results or discoveries affect the decision.
- Which dependencies or other work are affected.
- Whether the question is still open and requires your intervention.

A transcript of everything the agent did is not a context delta. Neither is a polished summary created yesterday if the work has changed since then.

The agent should reconstruct the decision-relevant state from current artifacts and make evidence accessible. It should distinguish confirmed observations from assumptions and avoid presenting obsolete recommendations as current facts.

## What makes participation adaptive?

Adaptation means adjusting the timing, amount of context, or kind of human involvement according to the situation.

A useful starting distinction is the four types of automation identified by Parasuraman, Sheridan, and Wickens in [A Model for Types and Levels of Human Interaction with Automation (2000)](https://doi.org/10.1109/3468.844354):

1. Information acquisition.
2. Information analysis.
3. Decision and action selection.
4. Action implementation.

Each function can be automated to a different degree. Automation is not a single switch between fully manual and fully autonomous work.

For example, an agent can collect evidence from Symfony controllers, the OpenAPI specification, SDK consumers, and integration tests; analyze alternatives; and later implement and verify the chosen option. The engineer can retain authority over whether the public API contract may change without manually carrying out all those other activities.

### Choosing the level of involvement

| Situation | Suitable involvement |
|---|---|
| Routine component implementation with established behavior and checks | Autonomous delivery, with a concise result and verification evidence. |
| An ambiguous product rule | A specific question with the relevant constraints and alternatives. |
| A decision that changes a shared API or compatibility guarantee | A decision brief with impact analysis and explicit approval from the responsible owner. |
| Conflicting architectural assumptions across multiple agents | Joint investigation, clarification of authoritative requirements, and possible revision of plans. |
| An engineer cannot independently verify a critical subsystem | Active code reading, debugging, investigation or supervised practice. |

These are examples, not mandatory automation levels. The right allocation depends on the risk, reversibility, available evidence, authority, and competence of the human and the agent.

There are three important adaptation dimensions:

- **Timing:** whether to notify immediately, batch a non-urgent decision for later, or wait for relevant new evidence.
- **Context depth:** whether a short delta is sufficient or a more complete decision brief is needed.
- **Participation depth:** whether the person only needs to acknowledge a result, decide among options, independently investigate, or take control of a portion of the work.

Deeper participation is not automatically safer. An overloaded, underinformed engineer can make poor decisions even when consulted frequently.

## A practical restoration mechanism

The following five-stage model is an engineering synthesis, not a formal standard.

### 1. Detect

Identify a reason to restore participation: a new ambiguity, a material change to an unresolved question, an action outside the agent's authority, insufficient evidence, an approaching decision deadline, or a need for hands-on practice.

A human may also initiate the return. The agent need not be the only mechanism for changing participation levels.

### 2. Reconstruct

Read the current authoritative sources. Recover the goal, constraints, relevant previous decisions, new findings, remaining uncertainty, and state of affected work.

Recheck whether the question is still unresolved before notifying anybody. Another engineer or agent may already have answered it, or a requirement change may have made it obsolete.

### 3. Engage

Provide the information the responsible person needs to act. Ask a specific question with a clear decision boundary. Include options, consequences, evidence, and a recommendation when justified.

Choose a delivery time and level of detail proportional to the situation. Avoid repeatedly reopening an unchanged, non-urgent question.

### 4. Resolve

Capture the decision and its rationale in the appropriate authoritative artifact. If ownership, assumptions, or compatibility requirements changed, record those too.

The decision is not merely a message in an agent's chat history. Other humans and agents must be able to find it.

### 5. Resume

Allow affected agents to continue under the new constraints. Check whether stale plans, generated clients, tests, or other dependent artifacts need updating.

Only pause work that depends on the decision. Independent work may continue within existing authorization. Do not silently let blocked work proceed under an assumption the agent was required to have approved.

## Deferred questions and scheduled agents

An especially useful application is reopening a deferred decision.

Suppose you postpone a decision about metric-value storage while waiting for mobile application requirements. The following day, an agent finds a revised specification.

An ordinary reminder says:

> Don't forget to decide how to store metric values.

A restoration-aware workflow instead checks whether the question is still open, compares the new information with the previous discussion, and reconstructs the decision. If the new specification settles the question within existing authority, the agent can record that finding and avoid unnecessary interruption. If a human choice remains necessary, it can present the changed constraints and the exact decision needed.

This connects directly with recurring work and scheduled runs. A heartbeat or scheduled run determines when to check the state of work; restoration determines how to bring a person back into the process when the check reveals a meaningful reason.

A reminder, escalation, and restoration are distinct responsibilities:

| Mechanism | Function |
|---|---|
| Reminder | Brings an existing task or commitment back to attention. |
| Status update | Reports what is currently happening. |
| Escalation | Routes a problem to someone with the necessary authority or expertise. |
| Handoff | Transfers work state to another participant. |
| Context restoration | Rebuilds the participant's understanding of the present situation. |
| Adaptive participation | Selects and restores the appropriate degree of human involvement. |

One workflow can combine all of them. A scheduled agent can find an unresolved issue, verify new evidence, reconstruct context, route a decision to its owner, and then update the related artifacts after the decision.

## Applying the practice with Codex or Claude Code

Start with the collaboration contract rather than a new orchestration platform.

An instruction for an agent, reusable workflow, or repository guidance such as an AGENTS.md file can be as simple as:

```markdown
## Restoring human participation

When a human decision is required, do not ask
an isolated question without context.

Provide:
- The decision that needs to be made.
- The original goal and relevant constraints.
- What has changed since the previous discussion.
- Available options and their consequences.
- Evidence supporting your findings.
- Your recommendation, if justified.
- What work is blocked by this decision.

Before reopening a previously deferred question,
verify whether it is still relevant.

Continue independent, authorized work where possible.

Record the human decision and update affected artifacts
before resuming dependent work.
```

This is an illustrative instruction, not a tested built-in agent feature. A prompt alone cannot enforce permission boundaries or guarantee that decisions are persisted correctly. Adapt placement and enforcement to the actual agent harness and repository conventions.

### Where to preserve state

Useful sources of truth may already exist:

- A Linear issue or equivalent work item, for the goal and outstanding questions.
- A functional specification, for requirements.
- An ADR, for durable architectural decisions.
- OpenAPI and client contract artifacts, for interface definitions.
- Git history and diffs, for code changes.
- Test results and CI output, for evidence of behavior.

There is no need to introduce an additional decision database if these artifacts already provide usable state. A persistent record should reference authoritative material rather than replicate it in a second, potentially stale source.

For a long-running task, a compact decision record might contain:

```markdown
## Open decision: Content Library pagination

Status: Awaiting API owner
Goal: Paginated list compatible with supported clients
Last verified state: Relevant API and SDK revisions checked

New evidence:
- Reproduction demonstrates duplicates after an insertion.

Decision:
- Preserve the existing contract, or permit a coordinated change?

Blocked:
- Public API and SDK pagination changes.

Can continue:
- Independent UI work.

Evidence:
- Current API specification, reproduction test, SDK usage.
```

In real work, replace the descriptive evidence entries with actual links, revisions and test results. Refresh the record before presenting it; a timestamp by itself does not prove that the linked evidence is still current.

An adjacent example comes from Anthropic's [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) (November 26, 2025). Its experimental harness used structured progress records and Git history to carry state across agent sessions.

That report concerns agent-to-agent continuity rather than a controlled evaluation of human re-entry. Nevertheless, the underlying practice of leaving accurate, durable work state is applicable to human-agent handoffs too.

## Why a summary may not be enough

A person who receives a clear explanation can still accept an erroneous recommendation without examining it.

A **cognitive forcing function** is an interaction design intended to induce more independent thought before a person accepts automated advice. One practical example is presenting evidence and constraints first, allowing the engineer to develop a preliminary assessment, and only then displaying the agent's recommendation.

In [To Trust or to Think (2021)](https://doi.org/10.1145/3449287), Buçinca, Malaya, and Gajos tested such interventions in an AI-assisted decision task with 199 participants. The interventions reduced inappropriate reliance when the simulated AI was wrong, compared with simpler explainable-AI approaches. They did not significantly improve overall performance relative to those approaches, and participants perceived the interaction as more complex. Benefits also differed between participants.

For a significant API compatibility decision, an independent first assessment may be useful. For every minor component change, the same requirement would be disproportionate.

Use stronger forms of participation when the engineer must evaluate a decision rather than merely acknowledge that it happened. The point is to improve the capacity to discover and correct errors, not to manufacture friction.

### Restoring skills rather than just context

Anthropic's [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills) (January 29, 2026) studied 52 mostly junior developers learning the unfamiliar Python library Trio.

| Measurement | AI assistance | No AI assistance |
|---|---:|---:|
| Average immediate comprehension score | 50% | 67% |

The difference was 17 percentage points. The AI-assisted participants completed the work roughly two minutes faster on average, but this difference was not statistically significant. The largest quiz-score gap concerned debugging.

The researchers also identified different usage patterns: participants who engaged with explanations or conceptual questions tended to demonstrate better understanding than those who largely delegated code generation or debugging. This qualitative grouping is associative, not proof that changing interaction style alone causes better outcomes.

The study provides a reason to preserve learning and diagnostic opportunities. It does **not** demonstrate long-term skill atrophy in senior engineers, establish the effects of autonomous coding agents, or imply that AI should be avoided for routine implementation. The sample was small, the evaluation was immediate, and the task involved learning a new library with a sidebar assistant.

For an engineering team, this suggests treating two needs separately:

- A person who understands the technology but has lost the context of a particular task needs an effective re-entry brief.
- A person who lacks the ability to evaluate the technology needs learning, active investigation, or independent practice, not merely a longer brief.

This is related to separating learning and delivery modes. You need not require manual coding across every production workflow in order to preserve essential human competence.

## Organizational adoption: avoiding a new bottleneck

A team lead coordinating ten partially automated tasks cannot sustainably rely on remembering the full state of all ten. Durable decision records, current evidence, and tailored handoffs reduce the cost of switching between them.

However, increasing agent throughput can create more human decisions than the organization can handle. Restoring participation must therefore respect limited human attention. The aim is meaningful oversight, not a larger queue of approvals.

### Common failure modes and alternatives

| Failure mode | Better approach |
|---|---|
| An isolated approval request has no context. | Attach the relevant decision brief and evidence. |
| The agent summarizes old findings as though they are current. | Refresh from authoritative sources and mark uncertainty. |
| Every small change interrupts the engineer. | Use delegated authority for routine, low-risk work; batch non-urgent updates. |
| A long activity report hides the actual question. | Lead with the decision and context delta; link optional detail. |
| A recommendation anchors the human's thinking. | For important cases, present evidence before the recommendation or use independent review. |
| The engineer has no time or authority to act. | Route to the right owner and account for oversight capacity; keep dependent work safely paused. |
| The question is decided in chat, but other agents follow old plans. | Persist the decision and reconcile affected artifacts. |
| The engineer has lost diagnostic competence. | Use targeted active investigation or learning instead of more summaries. |

### When the approach is excessive

For short, deterministic, reversible tasks where the agent has appropriate authority and reliable checks, a final result may be enough. If you have been working with the agent continuously and understand its current state, a separate reconstruction brief may simply duplicate the context.

For a genuinely urgent situation, prompt escalation should not wait for an elaborate report; provide the minimum verified context required to act and follow up with supporting information. For very low-risk questions, a simple reminder or a batched update can be appropriate.

Do not turn every question into a formal ADR, every task into a scheduled run, or every approval into a mandatory independent study exercise. Use the existing workflow where it already works.

### Evaluate the practice

A small optional experiment is to compare normal agent questions with decision briefs on a few real tasks, without introducing new infrastructure. The team can observe:

- Time from opening a decision brief to reaching an informed decision, separating this from waiting for the owner's availability.
- How often the owner must request missing context or re-investigate evidence.
- Whether reopened questions were still relevant.
- Whether decisions propagate correctly to affected tasks and artifacts.
- The number and urgency of interruptions, and the cost of maintaining the briefs.
- For critical work, whether engineers can explain the change, challenge an incorrect assumption, and intervene when verification fails.

These are proposed evaluation criteria, not established industry benchmarks. Do not optimize the speed of approval or the approval rate in isolation: a rubber stamp can look efficient while concealing poor oversight. Compare decision quality and downstream rework as well as time.

## Key takeaways

- Returning a human to work is not the same as sending them a notification.
- Returning to an agent-driven task requires current context, not simply remembering its original state.
- Adapt the timing, amount of context, and depth of participation independently.
- Preserve human decision authority without necessarily returning routine implementation work to the human.
- Record decisions in authoritative shared artifacts and ensure dependent agents receive the updated state.
- Summaries can restore situational understanding, but skill gaps may require active practice.
- Judge the workflow by the quality and cost of informed oversight, not by the number of human approvals.

The central principle is to design not only the path from human work to automation, but also the path back from automation to effective human participation.

## Sources / Further reading

Sources inspected during the learning session on December 21, 2026. Some classic studies were available through abstracts or accessible author copies rather than the publisher's full text. Their findings should be understood within their studied conditions.

- Lisanne Bainbridge. [Ironies of Automation](https://doi.org/10.1016/0005-1098%2883%2990046-8). *Automatica*, 1983. [Accessible paper copy](https://gwern.net/doc/sociology/technology/1983-bainbridge.pdf).
- Mica R. Endsley and Esin O. Kiris. [The Out-of-the-Loop Performance Problem and Level of Control in Automation](https://doi.org/10.1518/001872095779064555). *Human Factors*, 1995.
- Raja Parasuraman, Mustapha Mouloua, and Robert Molloy. [Effects of adaptive task allocation on monitoring of automated systems](https://pubmed.ncbi.nlm.nih.gov/11536753/). *Human Factors*, December 1996.
- Brian Hilburn, Robert Molloy, Dick Wong, and Raja Parasuraman. [Operator versus computer control of adaptive automation](https://ntrs.nasa.gov/citations/19950063460). NASA Technical Reports Server, conference paper, April 1993.
- Raja Parasuraman and Victor Riley. [Humans and Automation: Use, Misuse, Disuse, Abuse](https://web.mit.edu/16.459/www/parasuraman.pdf). *Human Factors*, June 1997. Broader discussion of automation reliance, monitoring, and adaptive allocation.
- Raja Parasuraman, Thomas B. Sheridan, and Christopher D. Wickens. [A Model for Types and Levels of Human Interaction with Automation](https://doi.org/10.1109/3468.844354). *IEEE Transactions on Systems, Man, and Cybernetics, Part A*, May 2000.
- Chris Parnin and Spencer Rugaber. [Resumption strategies for interrupted programming tasks](https://doi.org/10.1007/s11219-010-9104-9). *Software Quality Journal*, 2011; online August 2010. [Author-hosted full text](https://chrisparnin.me/pdf/parnin-sqj11.pdf).
- Chris Parnin and Robert DeLine. [Evaluating Cues for Resuming Interrupted Programming Tasks](https://www.microsoft.com/en-us/research/publication/evaluating-cues-for-resuming-interrupted-programming-tasks/). CHI, April 2010.
- Zana Buçinca, Maja Barbara Malaya, and Krzysztof Z. Gajos. [To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-assisted Decision-making](https://arxiv.org/abs/2102.09692). *Proceedings of the ACM on Human-Computer Interaction*, 2021.
- Anthropic Engineering. [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents). November 26, 2025.
- Judy Hanwen Shen and Alex Tamkin. [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills). Anthropic, January 29, 2026. [Research paper](https://arxiv.org/abs/2601.20245).
