---
title: "Scaling to agent teams — Human-in-the-loop responsibility boundaries"
tags:
  - ai-engineering
  - agent-teams
  - human-in-the-loop
  - governance
  - software-quality
last_verified: 2026-12-09
---

# Human-in-the-loop responsibility boundaries

[Learning roadmap](../../ROADMAP.md)

Human-in-the-loop responsibility boundaries define which decisions an AI agent may make independently, which require human authorization, and who remains accountable for the consequences. They matter because scaling coding agents increases not only the amount of code produced but also the number of decisions made without direct human involvement.

An agent may be capable of designing an authorization system, implementing it, testing it, reviewing it and deploying it. That capability does not automatically give it the authority to change who may access customer data.

The goal is to **scale autonomous execution without losing control over consequential decisions**. Human oversight does not mean manually reviewing every line of generated code.

## A concrete example: implementing a content library

Imagine five agents working on a new Symfony and Nuxt module: a backend agent, a TypeScript SDK agent, a frontend agent, a testing agent and a review agent.

The backend agent discovers that an approved feature conflicts with the existing access rules.

Without explicit responsibility boundaries:

1. The backend agent changes the access rules to make the feature possible.
2. The SDK and frontend agents adapt to the resulting API contract.
3. The testing agent writes tests for the new behavior.
4. The review agent approves the implementation and CI passes.
5. The change is merged.

Each agent may have performed its assigned work competently. Yet the team has changed a business and security policy without an authorized decision. The tests demonstrate consistency with the new implementation, not legitimacy of the policy change.

With explicit boundaries, the backend agent instead identifies the conflict, explains the affected requirements, proposes alternatives and escalates the decision to the person responsible for access policy. Unrelated work can continue. Once a decision is recorded and the relevant specification updated, agents implement and verify it.

The human need not design the solution from scratch. Agents can investigate, recommend an approach and explain trade-offs. The human decides which outcome is acceptable.

This is an illustrative scenario, not an experiment or a description of a particular employer's codebase.

## Execution, authority and accountability

These three concepts should be separated:

| Concept | Question | Example |
|---|---|---|
| Execution | Who performs the work? | An agent implements a Symfony endpoint. |
| Authority | Who may make or authorize a decision? | A technical owner authorizes a public API change. |
| Accountability | Who is answerable for the outcome? | The responsible engineering or product owner manages the consequences. |

Execution can be delegated extensively. Authority can also be delegated within a predefined scope: for example, an agent can choose an internal implementation that satisfies approved requirements. Organizational accountability remains with the responsible people and organization; a language model cannot assume it as a human employee would.

The [NIST AI Risk Management Framework 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) (2023), especially GOVERN 2 and GOVERN 3.2, supports clearly documented responsibilities, empowered risk owners and policies distinguishing humans' and AI systems' roles. It is a general risk-management framework, not a coding-agent-specific workflow or a rule that every action requires human approval.

Accountability should not mean that one technical lead personally approves every decision or guarantees an absence of defects. Responsibility should match authority, relevant expertise and the ability to intervene.

## Three modes of human oversight

The following is a useful working classification. Terminology varies across fields; these are not universally standardized levels of coding-agent autonomy.

| Mode | How it works | Engineering example |
|---|---|---|
| Human-in-the-loop (HITL) | A particular action waits for a human decision. | Approving a change to tenant isolation rules. |
| Human-on-the-loop (HOTL) | Execution continues autonomously while a human can monitor and intervene. | An observable, bounded refactoring with a stop mechanism. |
| Human-out-of-the-loop (HOOTL) | A particular operation executes under pre-approved policy without case-by-case human involvement. | Running tests or regenerating a derived SDK in an isolated branch. |

The distinction is about the specific action, not the agent as a whole. A backend agent may independently implement a feature, run tests automatically, escalate a contract change and participate in a monitored deployment workflow.

HOTL only provides meaningful protection when the human has sufficient visibility and can intervene before unacceptable consequences occur. An audit log inspected tomorrow is not preventive control over an irreversible action happening now.

Autonomous execution also does not mean absence of governance. Humans can authorize a whole class of routine operations in advance rather than approve each instance.

## Choosing what to delegate

A useful engineering decision considers five dimensions:

- **Impact:** How serious would an incorrect decision be?
- **Reversibility:** Can the effects be undone, including external side effects?
- **Verifiability:** Can correctness be established independently and objectively?
- **Ambiguity:** Are the requirements and constraints sufficiently clear?
- **Authority:** Is the decision within the agent's delegated scope?

These dimensions are a practical heuristic, not a validated numerical risk model. Authority is a separate constraint: an easily reversible change can still require authorization.

| Action | Suggested default |
|---|---|
| Choose a private method name or add routine unit tests | Autonomous within scope |
| Generate SDK types from an approved OpenAPI contract | Autonomous, with consistency checks |
| Refactor a shared Nuxt component without changing its public behavior | Autonomous or monitored, with regression checks |
| Change a published API contract used by mobile clients | Escalate to the relevant owner |
| Modify authorization or tenant isolation | Require explicit authorization |
| Weaken security controls or quality gates | Require an authorized exception decision |
| Delete production data | Use a separately authorized, controlled procedure |

These defaults depend on the project. Changing an API during early prototyping is different from changing a contract supporting deployed mobile applications. Shared component changes may have a wide blast radius despite a small diff.

### Verification is not authorization

Automated tests answer whether specified behavior holds under tested conditions. They do not necessarily establish whether the behavior is desirable, whether the specification is complete, or whether the agent was entitled to change it.

A testing agent that rewrites acceptance tests to accommodate an unauthorized implementation can make a pipeline green while concealing the underlying problem.

An agent should not redefine its own success criteria outside its delegated authority. Legitimate changes to requirements and acceptance criteria should follow an explicit decision process.

This connects directly with specification-driven development, architectural tests, quality gates and verification debt.

## Expressing boundaries in repository instructions

A small team can start with ordinary repository instructions. For example, an AGENTS.md policy might say:

```markdown
## Decision authority

Agents may independently:
- Implement approved requirements.
- Choose internal implementation details.
- Refactor within the agreed scope.
- Add tests and fix implementation defects.

Human approval is required before:
- Changing approved acceptance criteria.
- Modifying public API contracts.
- Changing authorization or tenant isolation rules.
- Introducing new architectural dependencies.
- Weakening quality gates or security controls.

When a boundary is reached:
- Pause the affected work.
- Explain the conflict and provide evidence.
- Present viable options and trade-offs.
- Recommend an approach and identify remaining uncertainty.
- Wait for a decision from the responsible owner.

Continue unrelated work where possible.

These boundaries also apply to delegated agents.
```

This is a sample policy, not a universally appropriate set of restrictions. Adapt it to existing project conventions and provide the relevant instructions to each agent, whether using Codex, Claude Code or another harness.

It matters particularly in hierarchical agent teams. An orchestrator that lacks authority to change a security policy should not bypass that boundary by asking a security subagent to approve the change. Delegation transfers a task, not unlimited decision rights. The coordinator must propagate restrictions, and the execution environment must enforce them where possible.

### What a useful escalation looks like

Avoid a vague question such as "Can I change permissions?" The person receiving an escalation should understand what has to be decided without reconstructing the entire agent session.

A useful escalation could read:

> The specification requires editors to publish shared content, but the existing policy reserves publication for administrators. Implementing the requirement as written would expand privileges.
>
> Options: retain administrator-only publication and adjust the feature; or introduce a narrowly scoped publication permission. I recommend the second option if the product owner intends editors to publish.
>
> Decision needed: which roles should be permitted to publish? I have paused the authorization change. Other SDK and UI work that does not depend on this decision can continue.

A decision should be recorded in an appropriate durable artifact, such as a specification revision, issue or architectural decision record. This allows other agents to work from the same authorized state rather than from conflicting chat histories.

## Instructions versus enforced boundaries

An instruction boundary tells an agent what it should not do. An enforced boundary prevents the action unless the necessary conditions and permissions are satisfied.

Both are valuable. Instructions express semantic constraints, such as preserving a business rule. Technical enforcement limits the consequences if instructions are misunderstood or ignored.

| Layer | Example |
|---|---|
| Repository instructions | Escalate changes to authorization policy. |
| Specification | Define approved roles and acceptance criteria. |
| Execution environment | Restrict filesystem, network and production access. |
| Repository permissions | Prevent unauthorized pushes and merges. |
| CI/CD | Require verification and appropriate approvals before promotion. |
| Monitoring | Record actions and detect unexpected behavior. |

Codex offers sandbox and approval mechanisms; Claude Code documents its [permission system](https://code.claude.com/docs/en/permissions). These mechanisms control operations available to agents. They do not themselves establish whether a business decision is correct or approved.

For example, permission to edit an authorization class is not the same as authority to change the organization's authorization policy. Conversely, an approved policy change still requires the appropriate technical access to implement it.

### Enforcing review boundaries in GitHub

GitHub documents [protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) and [code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners). Relevant capabilities include required pull request reviews, status checks, code-owner reviews and invalidation of stale approvals.

Example policy:

- Agents work in isolated branches and open pull requests.
- Changes to security-sensitive paths require an authorized human review.
- Changes to approved PR contents require renewed review where appropriate.
- Agents cannot bypass protected-branch rules or weaken the policy that governs them.
- Protect the policy files and CODEOWNERS themselves.

CODEOWNERS is path-based, not a complete semantic risk detector. A security-sensitive behavior change could occur outside an obviously sensitive directory. Also, listing several owners for a path does not automatically require approval from all of them. GitHub documents that one eligible code-owner approval can satisfy that requirement. Configure additional controls if independent approvals are necessary.

These mechanisms were inspected in the documentation, not configured or tested in a live repository during this session.

## Applying the idea to an AI code-review pipeline

Consider a Claude-based GitHub review pipeline that assigns a risk score and determines whether a PR is eligible for merge.

There are two materially different designs:

**Design A:** Claude estimates risk and decides for itself whether the change may be merged.

**Design B:** Humans define eligible change classes, hard restrictions and evidence requirements. Claude assesses the PR within that policy.

Design B separates risk assessment from the authority to accept risk.

A possible workflow is:

1. Run automated tests and other mandatory quality gates.
2. Reject or return changes that fail those checks.
3. Evaluate the change against explicit hard restrictions.
4. Use AI review to identify risks and assess eligibility for automated merge.
5. If the policy permits autonomous merge and sufficient evidence exists, merge through an authorized mechanism.
6. Otherwise, escalate to the appropriate human owner.

A low AI-generated risk score should not override a mandatory review for tenant isolation. An AI reviewer can flag an additional risk, but it should not waive a non-negotiable restriction merely because it considers the change safe.

Risk scores are model outputs, not inherently calibrated probabilities of defects. A pipeline should be evaluated against actual outcomes, independently reviewed samples and missed defects, rather than only its own approval rate. AI review and AI implementation can share blind spots.

The appropriate balance depends on the evidence available, the cost of review and the consequences of failure. No universal threshold for automatic merge was established in this session.

## Meaningful oversight and the scaling problem

If five agents produce twenty PRs per day but one human must independently reconstruct every implementation decision, code generation has scaled while decision-making capacity has not.

The alternative is not unrestricted autonomy. It is selective intervention supported by clear policies and useful evidence.

A meaningful approval requires a reviewer who:

- understands the decision being requested and its consequences;
- has relevant expertise, authority and enough time;
- can examine the underlying evidence rather than only an AI summary;
- can reject, defer or request changes;
- can intervene before the relevant harm occurs where prevention is required.

A human who presses Approve solely because an AI reviewer says the PR is safe may add little independent assurance. Likewise, repeated approval requests for trivial actions can consume attention needed for consequential decisions.

The problem predates AI agents. In [Ironies of Automation](https://gwern.net/doc/sociology/technology/1983-bainbridge.pdf) (1983), Lisanne Bainbridge argued that automation can leave operators with the most demanding abnormal situations while reducing opportunities to maintain skills and situational knowledge. This is a useful analogy for software engineering, not direct empirical proof about LLM-assisted development.

An engineer who loses understanding of a system may become unable to intervene effectively even while formally remaining responsible for it. Preserve practical knowledge through focused reviews, incident investigations, design discussions and direct inspection of representative changes.

### Monitoring and escalation at scale

[Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents) (Anthropic, December 2024) recommends autonomous execution loops grounded in environmental feedback, with checkpoints, stopping conditions and opportunities for human intervention.

A later [Anthropic engineering and research monitoring report](https://www.anthropic.com/institute/measuring-pace-of-ai-development), describing internal operations as of August 2026, distinguishes preventive online monitoring from retrospective offline monitoring and reports three useful dimensions:

- Coverage: how much agent activity is monitored.
- Review latency: how quickly a flagged action is assessed.
- Escalation rate: how often activity is blocked or referred for further review.

These are operational metrics, not sufficient measurements of safety. Low escalation could indicate effective controls or missed problems. High coverage does not demonstrate high detection accuracy. Retrospective review is useful for detecting patterns and improving policies but cannot undo every harmful action.

For a software team, useful complementary indicators include human review queue time, sampled false negatives, incidents following automatic merges and the frequency of policy exceptions. Treat these as suggested measures, not validated acceptance thresholds.

The Anthropic report describes one company's internal environment; its experience does not establish that the same approach will achieve the same results in another team.

## Common failure modes and trade-offs

| Failure mode | Better approach |
|---|---|
| Require approval for every minor action | Pre-authorize routine, reversible, verifiable operations. |
| Trust an AI risk score as final authority | Apply human-defined policy and independent evidence. |
| Assign responsibility without intervention rights | Give the responsible owner visibility and real decision authority. |
| Let agents approve their own changes to rules | Protect policy and acceptance criteria separately. |
| Rely only on AGENTS.md | Combine instructions with permissions and repository controls. |
| Delegate to a subagent to bypass restrictions | Propagate authority limits through the agent hierarchy. |
| Keep approvals after substantial changes | Bind approvals to the reviewed state and renew when needed. |
| Treat all monitoring as preventive | Distinguish blocking controls from retrospective detection. |
| Make the lead approve every PR | Route decisions to relevant owners and automate eligible classes. |

More autonomy can improve throughput and reduce repetitive work, but also increases the importance of verification, isolation and escalation. More human checkpoints can reduce certain risks but can increase latency, create approval fatigue and undermine the value of automation.

For a small, isolated, reversible task with explicit requirements, a complex escalation workflow is excessive. A clear task scope, automated tests and ordinary review may suffice. Where requirements are ambiguous, effects irreversible or access boundaries sensitive, a stronger gate is justified even if the implementation itself is trivial.

## A lightweight way to apply this

Start with a short decision-authority policy and a few categories of changes that require escalation. Check that the corresponding repository and execution permissions actually support the policy.

For an existing review pipeline, an optional exercise is to examine a small sample of merged PRs and ask:

- Which decisions were routine implementation choices?
- Which changed product behavior, contracts or security assumptions?
- Which had independent evidence of correctness?
- Which needed an authorized decision but received only an AI assessment?
- Could the responsible person have intervened effectively?

Use findings to refine the policy rather than immediately introducing a large orchestration framework.

The central principle is to delegate work and bounded decisions freely when justified, but make exceptions visible and reserve consequential risk acceptance for the people authorized to make it.

## Related topics

- Specification-driven development and engineering invariants
- Multi-agent development and hierarchical agent teams
- Quality gates and blast-radius control
- Architectural tests
- Verification debt
- Metrics and identifying bottlenecks
- Human collaboration and communication skills

## Sources / Further reading

Sources inspected during the learning session on 2026-12-09:

- NIST, [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf), January 2023. GOVERN 2 and GOVERN 3.2.
- Anthropic, [Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents), December 2024. Autonomous loops, feedback and checkpoints.
- Anthropic, [Measurements for understanding the pace of AI development inside frontier labs](https://www.anthropic.com/institute/measuring-pace-of-ai-development). Internal monitoring measurements referencing August 2026.
- Lisanne Bainbridge, [Ironies of Automation](https://doi.org/10.1016/0005-1098(83)90046-8), Automatica 19(6), November 1983, pp. 775–779. [Full paper inspected](https://gwern.net/doc/sociology/technology/1983-bainbridge.pdf).
- GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) and [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners), checked 2026-12-09.
- Anthropic, [Configure permissions — Claude Code](https://code.claude.com/docs/en/permissions), checked 2026-12-09.
- OpenAI, [Codex security documentation](https://developers.openai.com/codex/security/), checked 2026-12-09; redirected to the general ChatGPT security documentation during inspection. No version-specific Codex configuration is asserted here.

### Scope and evidence limitations

The scenarios, decision matrix, repository policy and review workflow are illustrative recommendations. No live agent-team deployment, PR audit or controlled experiment was performed. The session introduced all major concepts but did not separately explore detailed tool-specific enforcement configurations or experimentally validate oversight effectiveness.
