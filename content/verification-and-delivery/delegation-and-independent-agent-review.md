---
title: "Delegation and independent agent review"
tags:
  - ai-engineering
  - coding-agents
  - delegation
  - multi-agent
  - code-review
last_verified: 2026-11-29
---

# Delegation and independent agent review

[Learning roadmap](../../ROADMAP.md)

**Delegation** means assigning part of an engineering task to another AI agent that works toward a defined goal and returns a result. **Independent agent review** means having another agent evaluate an implementation using its own interpretation of the requirements and evidence.

Both techniques can help when a coding agent overlooks something, becomes stuck in a particular approach, or needs to investigate several parts of a large repository. They solve different problems: delegation distributes work, parallelization reduces elapsed time when tasks can run independently, and independent review reduces the risk of overlooking defects. None automatically guarantees a correct result.

## The mental model: implementation and verification

Imagine adding a Content Library endpoint to a Symfony API. It requires authorization, filtering, pagination, tenant isolation, and integration tests.

With a single agent, the instruction might be:

> Implement the endpoint according to the specification, add integration tests, review your implementation, and fix any issues.

The agent reads the requirements, writes the implementation and tests, runs them, and reviews its changes. Suppose it mistakenly interprets authorization as checking that the caller is authenticated, rather than restricting results to the caller's organization. Its tests may encode the same incorrect assumption. The tests pass, and its self-review may fail to notice the missing tenant filter.

The problem is not that self-review is inherently useless. It is that the implementation, tests, and review can all inherit the same misunderstanding.

With an independent reviewer, the workflow changes:

```text
Original specification
    |                    |
    v                    v
Implementer          Independent reviewer
    |                    ^
    +-- code and tests --+
                         |
                         v
                  Findings + evidence
                         |
                         v
                  Developer decision
```

The reviewer reads the original specification and inspects the changes without first receiving the implementer's explanation of why they are correct. It may discover the missing tenant filter and reproduce the defect with an integration test: a user from organization A requests materials and receives a record belonging to organization B.

This is an illustrative scenario, not an executed experiment. Its point is that an independently derived, reproducible finding is stronger evidence than another agent simply expressing confidence in the code.

## What independence actually means

Independence has several dimensions. They can be combined, but they are not interchangeable.

| Dimension | Mechanism | Benefit |
|---|---|---|
| Role separation | Assign a distinct review task | Changes the objective and criteria |
| Context isolation | Start a fresh agent context | Reduces influence from the implementation conversation |
| Model diversity | Use a different model or provider | May introduce different strengths and blind spots |
| Workspace isolation | Use a separate Git worktree | Prevents overlapping working-tree edits |
| Evidence independence | Derive checks from requirements and execute them | Produces independently assessable evidence |

Two sessions using the same model can provide useful context independence. Conversely, two different models given the same misleading implementation summary can reproduce the same error. Shared training patterns, repository instructions, requirements, and tools also create correlated failures.

Anchoring is a useful way to think about this: giving a reviewer a persuasive implementation narrative before it reads the requirements can bias its evaluation. A fresh context helps reduce this risk, but does not eliminate it. Do not withhold genuine requirements, known constraints, or relevant repository history just to make a review blind.

Workspace isolation is a separate concern. A Git worktree does not create an independent reasoning context, and a fresh session does not automatically create a separate checkout. A worktree also does not automatically contain uncommitted changes from another checkout. Make sure the reviewer sees the intended revision.

## A practical independent review workflow

The simplest setup requires no orchestration infrastructure. Let one agent implement the change and perform its normal self-checks. Start another session in Codex or Claude Code, give it the original specification and the precise change to inspect, and ask for findings without changing production code.

```text
Independently review the current changes against the specification
in docs/content-library-spec.md.

Read the specification before inspecting the implementation.

Focus on:
- Functional correctness and requirement conformance.
- Authorization and tenant isolation.
- Edge cases and missing test coverage.
- Regressions in existing functionality.

Do not modify the implementation.

For each finding, provide the file location, expected behavior,
actual behavior, impact, and supporting evidence.

Distinguish confirmed defects from suspected risks. If you find
no actionable defects, say so explicitly and explain what you verified.
```

For a real branch, identify its base and target revision, or explicitly state that the review includes staged, unstaged, and relevant untracked files. A diff alone is not always enough: the reviewer may need callers, repository conventions, authorization policies, tests, and adjacent code to understand the impact.

A useful review report explains what failed, why it matters, and how the claim was established. For a suspected cross-tenant disclosure, a reproducing test is preferable to a speculative warning. If the reviewer cannot run the application, it should report that limitation instead of claiming runtime verification.

The reviewer should be free to return no findings. Requiring a fixed number of defects encourages unnecessary changes and false positives. Conversely, a clean report is not proof of correctness.

Return validated findings to the implementer, inspect the resulting patch, and rerun the relevant checks. For high-risk fixes, ask the reviewer to verify the new revision. The developer remains responsible for resolving conflicting interpretations and accepting the change.

## The delegation contract

A delegation contract is the information a worker needs to act without guessing the coordinator's intent. It need not be a formal document. A short prompt can specify the goal, authoritative inputs, scope, permissions, deliverable, and completion criteria.

For example, when investigating a Nuxt monorepo:

```text
Investigate how authentication failures propagate from the shared SDK
into the Nuxt application. Read the relevant SDK and app code.
Do not edit files. Return the call chain, relevant file locations,
confirmed failure modes, and unresolved questions. Distinguish
observed behavior from hypotheses.
```

This delegates investigation without prescribing every class, file, or intermediate step. The worker has room to discover the relevant implementation. For a writing task, add explicit ownership boundaries and shared interface requirements.

Stable project-wide rules belong in repository instructions such as AGENTS.md or the project's Claude Code instructions. Task-specific requirements belong in the spec or delegation prompt. Avoid forwarding a large implementation transcript when a small authoritative handoff would suffice.

## Tool mechanisms: Codex and Claude Code

Native subagents are a convenience, not a prerequisite. Separate sessions are often sufficient, especially when review independence matters more than automated coordination.

### Codex subagents

The [current OpenAI subagents documentation](https://developers.openai.com/codex/subagents), checked November 29, 2026, describes delegation initiated by direct requests or applicable project/skill instructions in local Codex. Codex coordinates child agents and collects their results. Custom agents can have separate model and reasoning settings; otherwise relevant settings are inherited from the parent according to the documented configuration rules.

For a branch review, a natural request is:

```text
Review this branch against main using separate subagents for
security, requirement conformance, and missing tests.
Keep the review read-only. Wait for their findings, deduplicate
them, and return actionable issues with evidence and file locations.
```

This is useful when the review dimensions are large enough to justify parallel work. It does not require three workers for every pull request. Verify what context each worker receives; for strict context independence, a manually started fresh session gives you direct control over the handoff.

### Claude Code subagents and forks

The [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents), checked November 29, 2026, distinguishes ordinary subagents with fresh conversation context from forks that inherit the parent conversation. Custom subagents can have their own instructions, model selection, and tool configuration.

A fork is useful when exploring alternative approaches using the same background, but it is not a clean-context independent reviewer. Current Claude Code behavior can select forks automatically, so explicitly request a fresh-context reviewer when that property matters, or start a separate session.

The documentation also warns that removing Edit and Write tools does not prevent modifications through Bash. A prompt asking for a read-only review is a behavioral instruction, not a security boundary. Enforce the appropriate sandbox and permissions when actual write prevention matters.

[Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams) provide separate sessions with team coordination and communication. They remain experimental in the documentation checked on November 29, 2026. Use them when workers need to coordinate ongoing interdependent work; a single implementer and independent reviewer usually do not require a team.

## Choosing models and reasoning effort

As of November 29, 2026, [OpenAI's model selection guide](https://developers.openai.com/api/docs/guides/model-selection) recommends GPT-6.2 Sol as a starting point for routine Codex work and GPT-6.2 Astra for harder engineering tasks. [Anthropic's current Fable page](https://www.anthropic.com/claude/fable) describes Claude Fable 5.2 and compares it with Claude Opus 5.5 and earlier models.

A reasonable starting configuration is Sol for routine implementation and a fresh Sol reviewer for ordinary changes. For difficult or high-impact review, consider a stronger model such as Astra, or cross-provider review with Opus 5.5 or Fable 5.2 where available. These are engineering suggestions, not experimentally established best pairings. Model availability and effort options depend on the client and plan.

Use lighter models for bounded scans, locating references, and collecting evidence. Avoid making a weak model the sole judge of subtle security or architectural correctness just to save tokens. Equally, do not pay for the strongest model at the highest effort for every mechanical task. Model diversity is useful only when the resulting review adds value.

## What current research actually shows

### Parallel coding subagents: November 2026 evidence

The November 2026 preprint [When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction](https://arxiv.org/abs/2611.33893) directly compares single-agent and delegated workflows on NL2Repo and ProgramBench repository-construction tasks. Its evaluation includes GPT-5.6 Sol and GPT-6.1 Sol, with a smaller replication using Claude Code and Opus 5.5.

On randomly selected tasks, parallel delegation improved hidden-test success rates by approximately **1–5 percentage points**, with costs reaching **3.8 times** those of a single agent. Benefits were more pronounced on difficult tasks. The authors also found that instructing GPT-5.6 Sol to investigate the reference program before implementation recovered much of the benefit more cheaply. The advantage narrowed with GPT-6.1 Sol as its individual verification behavior improved. Fresh sessions and modular task decomposition were other promising mechanisms.

This is more relevant to coding than the older research-agent benchmark. However, it is a preprint, covers repository construction rather than independent pull-request review, and does not establish the same numerical gains for GPT-6.2 Astra, GPT-6.2 Sol, or Fable 5.2. The abstract was inspected; detailed experimental tables were not available in the retrieved page.

### Coordination can be a bottleneck

[AsynCodeBench](https://arxiv.org/abs/2609.32662), September 26, 2026, evaluates 19 real-repository tasks containing 52 explicit dependencies between workers. Its results suggest that stronger individual programming ability does not necessarily translate into stronger coordination.

[Decentralized Multi-Agent Coordination and Communication in Shared Codebases](https://arxiv.org/abs/2611.00314), October 30, 2026, studies agents implementing separate requirements in a shared repository. An agent given both requirements performed better than the decentralized agents. In one contradictory-task configuration using Claude Code and Opus 4.8, the reported success rate fell from 62% to 16%. Communication recovered only part of the loss. This is a particular experimental setting with an older model, not a current-model performance forecast.

The practical implication is that assigning two workers to related files is not necessarily faster or safer than having one agent reason about the entire change. Shared contracts and integration checks matter.

### Independent evidence and reviewer mistakes

Kamoi et al.'s 2024 survey, [When Can LLMs Actually Correct Their Own Mistakes?](https://aclanthology.org/2024.tacl-1.78/), distinguishes unsupported self-correction from correction supported by external feedback. It remains useful as conceptual background, not as a benchmark of current models. In engineering, external feedback includes test execution, static analysis, observed runtime behavior, and explicit specifications.

Jin and Chen's June 26, 2026 study, [Are LLMs reliable code reviewers? Systematic overcorrection in requirement conformance judgement](https://link.springer.com/article/10.1007/s10515-026-00638-5), investigates false judgments against natural-language requirements and behavior-based verification. Reviewers can incorrectly reject valid implementations. Treat review findings as hypotheses until sufficiently supported, rather than blindly accepting every proposed fix.

### Why the 2025 Anthropic result is historical context only

[How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), June 13, 2025, described a substantial improvement on an internal research benchmark using the Claude 4 generation, with significant additional token consumption. Its widely quoted 90.2% improvement is not an estimate of coding productivity, independent review effectiveness, or the benefit of current models. The report itself recognizes that coding involves tighter dependencies than many research tasks.

No verified controlled study was identified in this source check that directly measures the incremental benefit of independent code review using the exact latest GPT-6.2 and Claude Fable 5.2 models. Current model capability benchmarks do not answer that question by themselves. Prefer the recent coding-specific evidence above and measure the workflow on your own representative changes if the cost matters.

## Orchestration patterns and engineering trade-offs

An orchestrator is the agent or developer responsible for splitting work, collecting outcomes, resolving disagreements, and integrating the result.

- **Orchestrator–worker:** divide a large investigation into independent areas and have the lead synthesize evidence.
- **Parallel exploration:** ask different workers to investigate competing hypotheses for a difficult bug without modifying shared code.
- **Evaluator–optimizer:** implement, evaluate against explicit criteria, repair validated defects, and verify again. This can use separate agents or one agent with external checks.
- **Sequential handoff:** finish an API contract or implementation before delegating SDK or frontend work that depends on it.

These are practical workflow patterns, not guarantees of increased performance. More workers increase duplicated context, tool calls, coordination, and integration effort. Parallel work may reduce elapsed time while increasing total cost. A stronger single agent with good tests and a fresh-session review can be simpler than a persistent multi-agent team.

In a Symfony/Nuxt monorepo, for example, one worker can investigate backend authorization while another investigates SDK error handling. If both need to change the same shared API contract, settle the contract first. Worktrees avoid overlapping file writes, but do not resolve semantic conflicts between implementations. Run integration checks after merging changes.

| Task | Reasonable starting workflow |
|---|---|
| Typo or small mechanical change | One agent and existing checks |
| Simple UI component | One agent and self-review |
| Public API or shared SDK change | Independent review focused on compatibility |
| Authorization change | Independent review plus negative integration tests |
| Large repository investigation | Parallel read-only research workers |
| Bug with several plausible causes | Separate hypothesis-driven investigations |
| Architectural migration | Explicit interfaces, staged work, and targeted delegation |

Common failure modes include forwarding the implementer's conclusions as authoritative context, delegating ambiguous requirements to multiple agents, concurrent edits to tightly coupled files, accepting unsupported reviewer claims, and repeatedly looping between agents without new evidence.

Human decisions remain central: interpret unclear product requirements, determine acceptable risk, decide whether a breaking change is justified, authorize sensitive actions, and approve the final result. Agents can gather evidence and propose solutions, but agreement between agents does not replace these decisions.

An optional lightweight evaluation is to compare self-review with a fresh-session reviewer on a few representative changes. Record confirmed additional defects, false positives, time, token usage, and rework. Compare against a stronger single-agent baseline, not just against a weak implementation. Keep the simplest workflow that meets the project's quality bar.

## Sources and further reading

Current tool documentation and model information, checked November 29, 2026:

- [OpenAI — Subagents](https://developers.openai.com/codex/subagents)
- [OpenAI — Model selection](https://developers.openai.com/api/docs/guides/model-selection)
- [Claude Code — Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Claude Code — Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams)
- [Anthropic — Claude Fable](https://www.anthropic.com/claude/fable)

Research and historical context:

- [When Are Parallel Subagents Effective for Coding?](https://arxiv.org/abs/2611.33893), November 2026, preprint.
- [AsynCodeBench](https://arxiv.org/abs/2609.32662), September 26, 2026, preprint.
- [Decentralized Multi-Agent Coordination and Communication in Shared Codebases](https://arxiv.org/abs/2611.00314), October 30, 2026, preprint.
- [Are LLMs reliable code reviewers?](https://link.springer.com/article/10.1007/s10515-026-00638-5), June 26, 2026.
- [When Can LLMs Actually Correct Their Own Mistakes?](https://aclanthology.org/2024.tacl-1.78/), 2024.
- [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), June 13, 2025, historical vendor engineering report.

No practical experiment was executed during the session. The delegation contract and orchestration patterns are concise extensions of the initial discussion, not a record of completed hands-on lessons.
