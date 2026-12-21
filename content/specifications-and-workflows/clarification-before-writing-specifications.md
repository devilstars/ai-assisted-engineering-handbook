---
title: "Specification-based delivery — Clarification before writing specifications"
tags:
  - ai-engineering
  - specification-driven-development
  - requirements-engineering
  - clarification
  - coding-agents
last_verified: 2026-12-02
---

# Clarification before writing specifications

[Learning roadmap](../../ROADMAP.md)

Clarification before writing specifications is the process of discovering and resolving consequential uncertainty in requirements before those requirements become an authoritative input to delivery. It matters because an AI agent can turn an unconfirmed assumption into a polished specification, and subsequent agents can implement, test and review that specification correctly while building the wrong product.

This extends the **Ask before writing** pattern from code to the requirements that govern code. Asking before implementing prevents unauthorized implementation decisions. Clarifying before approving a specification prevents unauthorized product decisions from becoming the basis of implementation in the first place.

## The mental model: correctness against the wrong specification

Consider a Content Library feature in a system with a Symfony API, a TypeScript SDK and a Nuxt frontend. The initial request is simple:

> Administrators should be able to delete content from the library.

Without clarification, an agent might produce the following functional specification:

```markdown
## Delete library content

- Administrators can permanently delete content.
- Deleted content is removed from all collections.
- Associated files are removed from storage.
- The API returns 204 on successful deletion.
- Users can no longer access deleted content.
```

This looks coherent and implementable. But permanent deletion, cascading removal, file deletion and the response contract were not established by the original request. The word “delete” could mean archiving, removing an item from a collection, or physically destroying it.

Suppose a backend agent implements hard deletion, a frontend agent adds the delete action, a testing agent verifies the data disappears, and a reviewer confirms compliance with the specification. All tests may pass even though the business expected existing programs to retain access to their assigned content.

```text
Product intent
    ↓
Unconfirmed assumption: deletion is permanent
    ↓
Specification treats assumption as a requirement
    ↓
Backend / API / SDK / frontend / tests
    ↓
Review confirms compliance with the specification
    ↓
Correct implementation of the wrong requirement
```

**Implementation correctness and requirements correctness are different things.** More reasoning effort, more tests and additional code review can improve the first without fixing the second. A review that only checks against the specification cannot reliably detect a mistaken specification.

### The same feature with clarification

Instead of immediately writing the specification, the agent investigates the relevant context and asks the requirement owner about unresolved behavior.

| Question | Illustrative stakeholder decision |
|---|---|
| Is deletion irreversible? | No. Archive the material instead. |
| What happens to material assigned to active programs? | Participants retain access. |
| Can archived material be assigned to new programs? | No. |
| Can archived material be restored? | Yes, by an administrator. |
| Should associated files be deleted from storage? | No. |

The resulting specification is materially different:

```markdown
## Archive library content

FR-01: Administrators can archive active content.

FR-02: Archived content is unavailable for inclusion
in new programs.

FR-03: Existing programs retain access to archived
content already assigned to them.

FR-04: Administrators can restore archived content.

FR-05: Archiving preserves associated files.
```

These are observable behaviors and constraints, not prescriptions for Doctrine entities, Symfony services, SQL schemas or Vue components. They give technical planning a much more reliable starting point. The example is illustrative, not an actual project specification or an executed experiment. It is also deliberately incomplete: a real specification might still need to define authorization scope, repeated archive requests and restoration behavior.

## Relationship to established requirements engineering

Clarification is not an invention of AI-assisted engineering. It combines familiar activities from Requirements Engineering (RE), described in the [IREB CPRE glossary](https://cpre.ireb.org/en/downloads-and-resources/glossary).

| Activity | Purpose |
|---|---|
| Requirements elicitation | Discover stakeholder needs and constraints. |
| Requirements analysis | Examine implications, gaps, dependencies and conflicts. |
| Requirements negotiation | Resolve competing needs with the appropriate stakeholders. |
| Requirements validation | Establish that the documented requirements represent the intended needs. |
| Requirements specification | Express the requirements in a usable artifact. |

Clarification is a practical workflow combining these activities, rather than a universally standardized, separate phase. It does not imply a waterfall process: discovering, documenting and validating requirements can be iterative.

AI changes the economics and the risk. An agent can generate a convincing specification quickly and spread its assumptions across several packages before a human has reviewed the original decision. Conversely, an agent can cheaply investigate existing contracts, identify overlooked scenarios and prepare focused questions. The useful delegation is analysis and preparation, not unrestricted authority to define product behavior.

## Classify uncertainty before asking questions

The goal is not to maximize the number of questions. It is to minimize consequential unresolved decisions without making the human repeat information the agent could obtain independently.

| Category | Example | Appropriate action |
|---|---|---|
| Missing requirement | Can archived content be restored? | Ask the requirement owner. |
| Ambiguity | Does delete mean archive or destroy? | Clarify the intended meaning. |
| Contradiction | Archived content is inaccessible to everyone, but existing participants retain access. | Expose the conflict and negotiate a consistent rule. |
| Missing context | How does this project enforce tenant authorization? | Investigate existing documentation, contracts, code and tests. |
| Delegated decision | What should the internal PHP class be called? | Let the agent decide within project conventions. |
| Deferred decision | Which SQL optimization should be used? | Leave it to technical planning unless it changes a requirement. |

The distinction between missing context and missing requirements is especially important. If twenty existing Symfony endpoints demonstrate the established authorization mechanism, the agent should investigate those endpoints before asking how authorization works. However, whether an administrator may archive another organization's content is a business and security policy question unless authoritative project rules already settle it.

Existing code is evidence of current behavior, not necessarily proof of intended future behavior. A legacy bug, inconsistency or obsolete test must not silently become a requirement. If authoritative documentation and implementation disagree, report the discrepancy rather than selecting whichever source is easiest to follow.

### A practical decision model

```text
Uncertainty discovered
    |
    +-- Can an authoritative project source answer it?
    |       Yes → investigate and record evidence
    |       No  → assess consequences
    |
    +-- Would the decision materially change behavior,
    |   scope, contracts, security or acceptance criteria?
    |       Yes → ask the appropriate decision owner
    |       No  → delegate within constraints or defer
    |
    +-- Record the resulting decision or open question
```

This is a recommended engineering heuristic, not a formal standard. A technical detail may become a requirement if it affects compatibility, operational commitments, legal obligations or a mandated architecture. Conversely, a product owner can explicitly delegate a low-risk product decision when the acceptable bounds are clear.

## Conducting a useful clarification dialogue

Start with the feature goal and inspect only the relevant project context: existing specifications, domain rules, API contracts, authorization policies, tests, component conventions and related flows. Then distinguish what is known from what is merely inferred.

For significant uncertainties, present the question together with its consequences and a small set of realistic alternatives. Recommend an option where the evidence supports one, but do not present the recommendation as an approved decision.

A weak question is “How should delete work?” A better question is “Should archiving preserve access for users already enrolled in a program, or revoke access immediately? Preserving access avoids disrupting active programs; revocation may be necessary for policy violations. Which behavior is intended for this feature?” The latter gives the decision owner enough context to make a meaningful choice.

Keep questions focused on decisions that affect observable behavior or important constraints. Avoid an exhaustive questionnaire about every possible implementation choice. Ask in small batches when answers depend on earlier decisions; revisit the questions after new information arrives.

### Look for missing behavior, not just vague wording

The session established a classification and decision model. The following lightweight review lens is a practical extension of that model, not an independently tested checklist:

- Actors and authorization: who can perform the operation, and on whose data?
- Lifecycle and state transitions: what happens before, during and after the operation?
- Related records and interfaces: what happens to existing associations, API clients and other screens?
- Exceptional cases: invalid inputs, repeated requests, conflicts and failures.
- Constraints: compatibility, retention, privacy, performance and other relevant quality requirements.
- Scope and acceptance: what is excluded, and what observable evidence would establish success?

Use the lens selectively. For example, an archive operation warrants lifecycle and retention questions; a typo correction does not require the entire checklist.

## Decision ownership and the clarification output

The agent can discover uncertainty, inspect evidence, compare alternatives and draft precise requirements. The appropriate human stakeholder retains responsibility for consequential decisions unless that authority has been explicitly delegated. In a team this might be a product owner, domain expert, security owner or engineering lead, not necessarily the developer operating the agent.

A short decision record is often sufficient:

```markdown
## Clarification summary

### Confirmed decisions
- Archiving preserves files and existing program access.
- Archived content cannot be assigned to new programs.

### Proposed assumptions — not yet approved
- Repeated archive requests are treated as successful no-ops.

### Delegated decisions
- Internal naming follows repository conventions.

### Deferred to technical planning
- Database representation of archive state.

### Open questions
- Which administrator roles may restore content?
```

This example demonstrates why recording provenance and status matters. A proposed assumption is not the same as a confirmed decision. An open question may block approval, while a deferred implementation choice need not.

A specification is ready for its intended next stage when the goal and scope are clear, consequential behavior and constraints are agreed, material conflicts are resolved, acceptance criteria can be derived, and remaining uncertainties are explicitly classified. It need not predict every implementation detail. A nonblocking assumption can remain if its owner, risk and provisional status are clear; a blocking assumption should not be disguised as an approved requirement.

Readiness is relative to the next stage. A draft can be ready for stakeholder review before it is ready for technical planning. If an important new ambiguity appears during planning or implementation, return to the requirement rather than quietly resolving it in code.

## Clarification first or draft first?

There are two legitimate workflows. The important boundary is when the specification becomes authoritative, not when a Markdown file is first created.

### Clarification first

```text
Feature request → context investigation → clarification
→ agreed requirements → specification → technical plan
```

This is useful for underspecified features, cross-system changes, destructive operations or major decisions where a premature document could anchor the conversation around the wrong solution.

### Draft first, clarify second

```text
Feature request → draft specification → clarification
→ revised specification → approval → technical plan
```

A draft can make omissions more visible and give stakeholders something concrete to react to. It should distinguish confirmed facts from proposals and unresolved questions. The risk is that people or agents mistake the polished draft for an approved contract.

### GitHub Spec Kit and Kiro

[GitHub Spec Kit's Agentic SDD reference](https://github.github.com/spec-kit/reference/agentic-sdd.html), checked on 2 December 2026, documents the draft-first approach. In its slash-command notation, the relevant sequence is:

```text
/speckit.specify
/speckit.clarify
/speckit.plan
```

The clarification step is optional and can be repeated before planning. Each pass asks up to five focused questions and records answers in `spec.md`. The workflow also allows returning to requirements when later analysis reveals gaps. The five-question limit is a tool design choice, not a universal engineering rule.

These are Spec Kit integration commands, not built-in commands in every coding agent. The documentation notes that some skills-mode integrations use different invocation syntax; Codex is one example using `$speckit-*`. Check the installed integration before copying commands.

Kiro's engineering article, [Requirements analysis: catching requirement bugs before they become code](https://kiro.dev/blog/deep-spec-analysis/) (12 May 2026), describes requirements analysis in a spec workflow. It identifies inappropriate abstraction level, ambiguity, inconsistency and incomplete behavior as distinct defects. This illustrates the value of reviewing requirements before design, without implying that one vendor's workflow is necessary for the technique.

Neither tool eliminates the need for stakeholder judgment. A generated question, checklist or analysis finding is assistance, not proof that the requirements are correct.

## Using the technique with Codex or Claude Code

A framework, MCP server, separate reviewer agent or new session is not required. Begin with two ordinary requests in the same coding-agent session. The first separates discovery and decision-making from specification writing; the second produces the artifact from agreed decisions.

### Prompt 1: Clarification

```text
We are preparing a functional specification for the following feature:

[FEATURE DESCRIPTION]

Do not write the specification, implementation plan, or code yet.

Inspect the relevant repository documentation, existing behavior,
contracts, tests, and project rules.

Identify missing requirements, ambiguities, contradictions,
and consequential assumptions.

Resolve questions from existing authoritative sources where possible.
Ask me only about decisions that materially affect observable behavior,
scope, security, compatibility, or acceptance criteria.

For each question, explain why it matters, present reasonable
alternatives, and recommend an option when justified.

Separate confirmed requirements, proposed assumptions,
delegated decisions, and open questions.

Do not silently turn assumptions into requirements.
Defer implementation details to technical planning.

When no blocking questions remain, summarize the agreed requirements
and stop before writing the specification.
```

Review the summary, especially its distinction between existing behavior, approved future behavior and assumptions. Correct any misunderstanding before proceeding. The stop instruction creates a deliberate review boundary; it is not a technical permission control or a guarantee of agent compliance.

### Prompt 2: Specification

```text
Write the functional specification based on our agreed requirements.

Preserve all confirmed decisions and existing project constraints.
Clearly distinguish requirements, assumptions, out-of-scope items,
and intentionally deferred decisions.

Do not introduce new product behavior without clarification.

Make requirements testable and include acceptance scenarios
for important behaviors and edge cases.

If a new blocking ambiguity emerges, stop and ask before resolving it.

Do not implement the feature.
```

For recurring use, the durable policy can live in repository agent instructions, while feature-specific decisions belong with the feature specification. Keep the policy short: investigate first, escalate material uncertainty, record assumptions and do not implement against unresolved requirements. A specialized skill is optional if the workflow becomes repetitive enough to justify one.

### Evaluate the agent's work

Check whether the agent found existing evidence instead of asking redundant questions; whether its questions expose real differences in behavior; whether answers were faithfully preserved; and whether the specification introduced any new, unapproved decisions. For the archive example, review scenarios involving existing participants, new assignments, restoration and file retention. A separate requirements review can help on high-risk changes, but reviewers must compare against stakeholder intent and confirmed decisions, not merely check internal document consistency.

## Evidence and limits

Two studies discussed in the learning session provide empirical motivation, not a measured productivity guarantee for this workflow.

[When Prompts Go Wrong](https://arxiv.org/abs/2507.20439), Larbi et al. (27 July 2025), introduced flawed task descriptions into HumanEval and MBPP coding benchmarks. Ambiguity, omissions and contradictions reduced functional correctness; larger models generally handled these problems better but were not immune. These controlled coding benchmarks are not equivalent to a large Symfony/Nuxt project.

[What Prompts Don't Say](https://arxiv.org/abs/2505.13360v3), Yang et al. (first submitted 19 May 2025; revision 24 April 2026), reported that models inferred unspecified requirements by default in 41.1% of the studied cases. Underspecified prompts exhibited twice the regression likelihood when prompts or models changed. The authors also found that explicitly adding every requirement was not consistently beneficial, and investigated requirements-aware optimization. These figures describe their experimental setting, not a universal probability of agent success or an estimate of clarification's benefit in production.

Together with established requirements engineering, the studies support treating hidden assumptions as a real reliability risk. They do not prove that a mandatory clarification phase is optimal for every task. The workflow recommendations in this note are engineering judgments informed by that evidence. No experiment was executed during the learning session.

## When to use it — and when not to

Clarification consumes developer attention, tokens and iteration time. Its depth should scale with the cost of a wrong assumption and the difficulty of reversing it.

| Work | Proportionate approach |
|---|---|
| Typo or cosmetic correction | Implement directly if intent is clear. |
| Bug with established expected behavior | Investigate and fix against the existing contract. |
| Standard table filtering | Ask a targeted question only if needed. |
| New public API | Clarify behavior, permissions and compatibility. |
| New feature module across backend, SDK and frontend | Use a deliberate clarification and specification review. |
| Multi-tenant authorization changes | Carefully confirm policy and review the requirements. |
| Uncertain technical feasibility | Use a bounded spike; revisit requirements when evidence is available. |

A spike is a limited investigation to reduce technical uncertainty, not a substitute for agreeing on product behavior. A lightweight clarification dialogue may also be enough without a separate specification document for small work.

Common failure modes include asking the human to repeat repository knowledge, accepting every legacy behavior as intentional, treating all unknowns as blockers, prematurely prescribing architecture, and continuing to implement after discovering a material requirements gap. The opposite failure is specification theater: a detailed document that hides unapproved decisions behind confident language.

**Rule of thumb:** the more expensive it would be to correct a mistaken assumption downstream, the earlier it should be exposed and resolved. Do not spend the same effort on reversible internal naming as on irreversible data deletion.

## Optional reasoning exercise: CSV export

Consider the request “Allow administrators to export user activity as CSV.” How should an agent handle each uncertainty?

| Uncertainty | Recommended action | Reason |
|---|---|---|
| Which users should appear in the export? | Ask | Scope and data access. |
| What should the CSV-generating PHP class be called? | Delegate | Internal implementation convention. |
| May personal data be exported? | Ask | Privacy, security and policy; consult established rules first. |
| How are dates formatted in existing CSV exports? | Research | Existing contracts may already settle this. |
| Use Symfony Messenger or synchronous processing? | Defer | A planning decision if response-time and operational constraints are already known. |
| Should the export honor current table filters? | Ask | Changes observable user-facing behavior. |

These answers assume that the repository does not already establish the relevant policies. In an actual project, existing rules or additional constraints could change the classification. The exercise is conceptual and requires no training application.

## Key takeaway

Delegating discovery of decisions is not the same as delegating authority to make them. An agent should help uncover missing requirements, investigate relevant context, offer alternatives and explain consequences. The specification should preserve approved intent rather than transform plausible guesses into commitments. Keep that boundary explicit whether clarification happens before the first draft or during its review.

## Sources / Further reading

Sources and tool documentation rechecked on 2 December 2026.

- IREB, [CPRE Online Glossary](https://cpre.ireb.org/en/downloads-and-resources/glossary) — established requirements engineering terminology; living reference.
- IREB, [Requirements Elicitation](https://cpre.ireb.org/en/concept/requirements-elicitation) — discovery and stakeholder validation.
- Larbi et al., [When Prompts Go Wrong: Evaluating Code Model Robustness to Ambiguous, Contradictory, and Incomplete Task Descriptions](https://arxiv.org/abs/2507.20439), 27 July 2025.
- Yang et al., [What Prompts Don't Say: Understanding and Managing Underspecification in LLM Prompts](https://arxiv.org/abs/2505.13360v3), revision 24 April 2026.
- GitHub, [Spec Kit — Agentic SDD](https://github.github.com/spec-kit/reference/agentic-sdd.html) — current command sequence, clarification and requirements-quality checks; living documentation.
- Kiro, [Requirements analysis: catching requirement bugs before they become code](https://kiro.dev/blog/deep-spec-analysis/), 12 May 2026 — vendor engineering account of requirements analysis.
