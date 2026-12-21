---
title: "Understanding Programs and Agent-Generated Changes"
tags:
  - ai-engineering
  - program-comprehension
  - code-review
  - coding-agents
  - cognitive-debt
last_verified: 2026-11-30
---

# Understanding Programs and Agent-Generated Changes

[Learning roadmap](../../ROADMAP.md)

Program comprehension is the process of building a mental model of a program that allows you to explain its behavior, predict the consequences of changes, and make informed engineering decisions.

With AI coding agents, writing code and understanding it are increasingly separate activities. Codex or Claude Code can implement a feature, resolve errors, and produce passing tests without you participating in the decisions that led to the implementation. You still need enough understanding to maintain the system, diagnose failures, and decide whether the change should be accepted.

**Delegating implementation does not mean delegating understanding.** The goal is not to memorize every line, but to retain the ability to reason about the system independently.

## What it means to understand a program

Consider an illustrative Symfony API that returns the courses available to a user. An agent introduces caching:

```php
return $cache->get(
    'courses_' . $user->getId(),
    fn () => $repository->findAvailableFor($user)
);
```

The implementation is easy to read. On a cache miss, the callback retrieves the courses; on a hit, the stored result is returned. But understanding this snippet is not the same as understanding the feature.

What happens when an administrator revokes access to a course? What if the user changes organizations, a course is deleted, or the application runs on multiple instances? Does the cached result expire, and how is it invalidated? Are permissions checked elsewhere on every request?

These questions require knowledge of the surrounding system, not just PHP syntax.

### Five useful levels of understanding

The following is a practical teaching framework, not a standardized academic taxonomy.

| Level | What you understand | Caching example |
| --- | --- | --- |
| Syntactic | What the code expresses | A callback is passed to a cache operation. |
| Local | How the function behaves | A cache hit avoids calling the repository. |
| System | How the function interacts with other components | Course availability depends on membership, permissions, and course state. |
| Intent | Why the implementation exists and what it must preserve | Reduce database load without violating access rules. |
| Predictive | What will happen under changed conditions | Revoking access may leave stale results if there is no appropriate invalidation or independent filtering. |

Predictive understanding is particularly valuable when working with agents. You do not need to remember every method, but you should be able to reason about the behavior that matters.

Classic research such as [Mental models and software maintenance (1987)](https://www.sciencedirect.com/science/article/pii/0164121287900331) and [Cognitive processes in program comprehension (1987)](https://www.sciencedirect.com/science/article/pii/016412128790032X) established program understanding as an important part of maintenance long before LLMs. The practical implication is that reading individual functions is not enough when the task depends on interactions between them. Only abstracts and bibliographic information were accessible for these classic papers during the session; their detailed experimental findings are not asserted here.

### Updating your mental model

A mental model is your internal representation of how a system works. Before the caching change, a simplified model might be:

```text
Request → Controller → Repository (access filtering) → Response
```

After the change, the relevant operation has two paths:

```text
Request → Controller → Cache lookup
                        ├─ Hit  → Cached result → Response
                        └─ Miss → Repository (access filtering)
                                 → Store result → Response
```

If the repository is where course eligibility is evaluated, the hit path no longer evaluates that eligibility. This does not necessarily mean authorization is bypassed: other checks may exist, and the cache may be correctly invalidated. The snippet alone cannot establish either conclusion.

The important change to understand is that the answer can now depend on earlier requests and on changes to external state. A successful request is no longer sufficient evidence that future requests reflect current eligibility.

## Why AI changes the way understanding is acquired

In conventional development, engineers often learn about a system while implementing a feature. They explore existing code, compare possible designs, encounter failures, read documentation, and debug the result. Understanding is partly a by-product of that work.

When an agent performs those activities, the engineer may only see the initial task and the completed patch. The learning that previously happened during implementation needs to happen more deliberately.

This is not an unavoidable consequence of AI use. Engineers can misunderstand their own code, and agent-assisted development can involve substantial human exploration and design. The distinction is that agent workflows make it much easier to skip the activities through which understanding is normally acquired.

### Cognitive debt

Cognitive debt is the gap between the knowledge required to work safely on a system and the knowledge its maintainers actually possess. It is a useful way to describe the future cost of having to reconstruct missing understanding before making another change or diagnosing a failure.

Technical debt concerns design and implementation choices that can make future work more expensive. Cognitive debt concerns missing knowledge. They can reinforce each other, but they are not the same: a clean, well-tested implementation can still be poorly understood by the team responsible for it.

For example, an agent might introduce a reliable retry mechanism into a shared SDK. If no one understands which operations can be retried, what happens after cancellation, and how timeouts are enforced, maintaining that mechanism may be difficult even if its original implementation is sound.

The concept is discussed in [Echoes of AI (2026)](https://doi.org/10.1007/s10664-026-10889-1). It is a useful engineering lens rather than a standardized metric that can be calculated from the size of an AI-generated diff.

## What research tells us

The evidence does not justify a blanket claim that AI makes developers worse. Different studies measure different outcomes: learning, comprehension, maintainability, and observable engineering activity are not interchangeable.

### Learning while using AI

Anthropic's [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills) (29 January 2026) reports a randomized experiment with 52 developers learning the unfamiliar Python library Trio. The AI-assisted group averaged approximately 50% on the subsequent quiz, compared with 67% for the control group — a difference of 17 percentage points. Debugging questions showed a particularly substantial gap.

Interaction patterns mattered. Participants who asked conceptual questions, requested explanations, or actively checked their understanding performed better than those who mainly delegated. These qualitative observations are not proof that a particular prompting technique causes improved learning.

The study was small, involved predominantly junior developers, and measured immediate learning rather than long-term senior-engineer performance in production repositories.

### Understanding generated code

[The Comprehension Gap in LLM-Assisted Software Development: An Experiment](https://arxiv.org/abs/2611.24216) (18 November 2026) compared comprehension of self-written, LLM-assisted, and previously unseen code in a crossover experiment. The main analysis included 35 participants. They attempted to identify deliberately introduced changes to program logic. Participants were faster and found more mutations in their self-written code than in LLM-assisted code; heavy reliance on the LLM combined with low engagement was associated with poorer comprehension.

The experiment used small Java tasks and Qwen3-32B through a chat interface. It is a preprint and does not establish the magnitude of a comprehension gap for current autonomous coding agents or large production systems.

### Maintainability and developer behavior

[Echoes of AI: Investigating the downstream effects of AI assistants on software maintainability](https://doi.org/10.1007/s10664-026-10889-1) (9 June 2026) did not find systematic deterioration in downstream maintainability under the conditions studied. The authors nevertheless identify cognitive debt as a concern worth investigating. The maintainability of an artifact and the original author's understanding of it are distinct questions.

[Does Working with AI Agents Change How Developers Code, Test, and Review?](https://doi.org/10.4230/LIPIcs.ESEM.2026.67) (ESEM 2026) analyzed 669 developers across 103 repositories, with a comparison group of 228 developers. Agent adoption was associated with increased documentation and testing activity, without evidence of reduced productive effort on the measured indicators. Changes in review behavior also appeared in the comparison repositories. The observational study does not directly measure individual comprehension.

The transferable conclusion is that a comprehension gap is a credible risk, not an inevitable outcome. Maintain active engagement where understanding matters; do not infer understanding from productivity or test counts alone.

## Understanding an agent-generated change

Suppose an agent adds a feature to a Nuxt application, modifies 12 files, writes 400 lines, and reports that the tests pass. These numbers are illustrative, not results of an executed experiment.

A conventional instruction might be:

```text
Summarize the changes you made.
```

The response may list a new composable, an updated API client, loading and error states, and unit tests. That tells you what artifacts changed. It does not necessarily tell you how the application now behaves.

Ask for a behavioral explanation instead:

```text
Explain how the application's behavior has changed.
Trace the execution flow before and after the change.
Explain important design decisions, dependencies,
assumptions, and potential side effects.
Reference the relevant source code.
Do not modify anything.
```

The agent can navigate the repository and identify the code needed to understand the feature. Use its explanation as a map, not as independent proof that its claims are true.

### Textual diff versus semantic change

A textual diff shows which lines changed. A semantic analysis asks what observable behavior, contracts, and assumptions changed as a result. Here, semantic diff is used in the broad engineering sense, not as a reference to a particular diff tool or a guarantee of formal semantic equivalence.

Consider this illustrative Nuxt change:

```diff
- const cacheKey = `library-${userId}`
+ const cacheKey = 'library'
```

| Aspect | Before | After |
| --- | --- | --- |
| Key | User-specific | Constant |
| Switching user | Produces a different key | Produces the same key |
| Isolation | The key contributes to isolation | Depends on other isolation mechanisms |
| Potential failure | Stale data within a user's cache | Reuse of data across user contexts |

This is a one-line patch with potentially important consequences. Whether it actually exposes data depends on cache scope, lifetime, server/client execution, invalidation, and other boundaries. A request-local cache is not equivalent to a process-wide shared cache.

The correct response is to inspect those conditions, not automatically declare a vulnerability or assume the change is harmless.

### Impact analysis and invariants

Impact analysis asks what else may be affected by a change, including code outside the diff. An invariant is a property or rule that must remain true across valid operations, even when implementation details change.

In a Symfony API, invariants might include tenant isolation and stable response contracts. In a Nuxt application they could include correct state reset on account changes. In a shared component library, they could include keyboard interaction and accessibility behavior. In a monorepo SDK, public types and retry behavior may affect multiple applications.

Ask the agent to identify consumers, affected contracts, and state transitions. Follow the relevant execution paths rather than relying solely on file counts or import relationships. Dynamic configuration, framework conventions, runtime services, and external consumers may not be fully visible in the repository. Treat those gaps as unknowns.

## Evidence-based understanding

Reading an explanation, understanding behavior, and establishing correctness are different activities.

A useful way to check your own mental model is to make a prediction before consulting the agent. For example, suppose it has added retries to a shared HTTP client. Can you answer these questions?

- Is HTTP 401 retried, or is authentication refreshed through a separate path?
- Does HTTP 503 cause a retry? What limits the number of attempts?
- Can retrying a POST create duplicate records if the first request succeeded but its response was lost?
- What happens when the calling component is destroyed or the operation is canceled?
- Does the timeout apply to each attempt or to the entire operation?

Then ask the agent to trace the implementation, check your predictions, and identify tests that support the conclusions. A component being destroyed does not automatically cancel an SDK request; the actual cancellation mechanism matters. Retrying a POST is not necessarily unsafe if the operation provides appropriate idempotency guarantees.

Use different forms of evidence for different questions:

| Evidence | What it helps establish |
| --- | --- |
| Source code and configuration | Intended execution paths, conditions, and dependencies |
| Unit tests | Local behavior under specified inputs |
| Integration tests | Interactions across real component boundaries |
| Runtime traces and logs | Which path actually ran in a particular environment |
| Manual reproduction | Observable behavior, including UI details |

Tests are evidence for the cases they cover, not proof that every relevant case has been considered. A test written by the implementing agent can encode the same incorrect assumption as the implementation. The engineer should validate expected behavior against the requirements, particularly for critical contracts.

Google's [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) emphasizes design, functionality, edge cases, concurrency, complexity, and the quality of tests themselves. These concerns remain applicable when the author is an agent.

## How much understanding is enough?

The objective is not exhaustive comprehension of every implementation detail. That would remove much of the value of delegation. Choose the depth of investigation according to the consequence of failure, breadth of impact, reversibility, and available independent evidence.

| Change | Typical depth of understanding |
| --- | --- |
| Isolated visual or CSS correction | Low; inspect the result and relevant accessibility behavior |
| Isolated UI component | Low to medium; understand public behavior and states |
| Stateful composable | Medium; trace lifecycle and state transitions |
| Shared SDK or component library | High; understand contracts and consumers |
| Database migration | High; examine data changes and deployment compatibility |
| Authentication, authorization, personal data | Very high; verify boundaries and failure behavior |
| Queues and concurrent operations | Very high; reason about ordering, duplication, retries, and failures |

This is a risk-based heuristic, not a universal standard. A one-line access-control change can require more scrutiny than thousands of generated type declarations. A CSS change can also be critical if it hides an essential control or breaks keyboard navigation.

You can delegate discovery, code navigation, test generation, and much of the mechanical investigation. Keep ownership of the expected behavior, architectural trade-offs, evidence requirements, acceptable risk, and acceptance decision. AI review can assist with all of these decisions, but it does not transfer accountability.

## A practical workflow with Codex or Claude Code

For a substantial change, use the existing development workflow rather than building a separate comprehension infrastructure.

1. Before implementation, establish the intended behavior and important constraints. For unfamiliar or risky areas, ask the agent to explain the current flow before changing it.
2. After implementation, inspect the actual diff and request a focused before/after behavioral explanation.
3. Identify the most consequential decisions, affected consumers, invariants, and assumptions. Inspect the relevant source references yourself.
4. Predict behavior in a few important failure or edge cases. Verify those predictions with suitable evidence, adding tests when necessary.
5. Accept the change only when the remaining uncertainty is appropriate for its risk. Preserve non-obvious decisions or contracts in durable project documentation when future maintainers will need them.

For a small, reversible UI fix, the full sequence may be excessive. A quick diff, a visual check, and existing automated checks may suffice. For a shared authentication mechanism, deeper independent review is appropriate. A separate agent or fresh review context may help expose assumptions, but is not mandatory and does not guarantee independence or correctness.

### Reusable comprehension prompt

Use this after a meaningful implementation task. It applies to both Codex and Claude Code without relying on product-specific commands.

```text
Help me understand the implemented change so I can maintain it independently.

Inspect the actual diff and relevant surrounding code.

Explain:
- How the affected functionality worked before.
- How it works now.
- The important execution and data flows.
- The design decisions and their trade-offs.
- Which existing behaviors and contracts must remain unchanged.
- Potential side effects and failure scenarios.
- What the tests actually verify and what remains unverified.

Reference relevant files and symbols.
Distinguish verified facts from assumptions.
Focus on behavior and engineering decisions rather than listing every modified file.
Do not modify the code.
```

If the agent explains what it originally intended rather than what is actually implemented, ask it to substantiate the explanation using the current source and diff. If a claim relies on runtime configuration or an external service it cannot inspect, ask it to state that limitation.

### Repository instructions and team practices

Repeatedly important invariants can be documented alongside the code, rather than re-explained in every task. For example, repository guidance could require preservation of existing API response fields and forbid reusing user-specific data across tenant boundaries.

OpenAI's [Custom Code Review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex) (20 July 2026) documents support for scoped `AGENTS.md` review rules in Codex Code Review. The guidance recommends focusing on durable, consequential constraints and leaving mechanical checks to CI. This is a specific Codex capability; the generic comprehension prompt above does not depend on it or imply that Claude Code uses the same review configuration.

Repository rules can help an agent notice missing context, but they are not enforcement mechanisms. Keep tests, required approvals, and other relevant controls in place. Avoid mandating verbose explanations for every routine patch.

## Key takeaways

- Reading code is not the same as understanding its behavior.
- Understanding behavior is not the same as verifying correctness.
- Passing tests is not the same as understanding the system.
- A short diff can have a large semantic impact; a large diff can be mechanically straightforward.
- Delegate implementation and investigation, but retain the ability to predict behavior and make acceptance decisions.
- Scale the depth of comprehension to risk rather than applying a fixed amount of review to every change.

This note covers the mental-model and agent-generated-change foundations discussed in the learning session. Systematic exploration of large unfamiliar repositories, deeper impact-analysis techniques, and team-wide comprehension practices are natural follow-on topics, not subjects exhaustively covered in this session.

## Sources / Further reading

- [Mental models and software maintenance](https://www.sciencedirect.com/science/article/pii/0164121287900331), Journal of Systems and Software, December 1987. Abstract-level coverage; full text unavailable.
- [Cognitive processes in program comprehension](https://www.sciencedirect.com/science/article/pii/016412128790032X), Journal of Systems and Software, December 1987. Abstract-level coverage.
- [How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills), Anthropic, 29 January 2026.
- [The Comprehension Gap in LLM-Assisted Software Development: An Experiment](https://arxiv.org/abs/2611.24216), Oertel, Klünder and Hebig, 18 November 2026, arXiv preprint.
- [Echoes of AI: Investigating the downstream effects of AI assistants on software maintainability](https://doi.org/10.1007/s10664-026-10889-1), Empirical Software Engineering, 9 June 2026.
- [Does Working with AI Agents Change How Developers Code, Test, and Review?](https://doi.org/10.4230/LIPIcs.ESEM.2026.67), Hamza, Siemon and Awan, ESEM 2026.
- [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html), Google Engineering Practices, checked 30 November 2026.
- [Custom Code Review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex), OpenAI, 20 July 2026.

The teaching framework and code examples are independent illustrations.
