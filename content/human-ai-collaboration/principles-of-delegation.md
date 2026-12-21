---
title: "Principles of Delegation"
tags:
  - ai-engineering
  - delegation
  - coding-agents
  - autonomy
  - engineering-workflow
---

# Principles of Delegation

[Learning roadmap](../../ROADMAP.md)

Delegation is the transfer of work and the authority to make certain decisions needed to achieve a defined result. In AI-assisted software engineering, it means moving from directing each action of a coding agent to defining its goal, decision boundaries and acceptance criteria.

This matters because generating code faster does not necessarily free an engineer's time. If you must continuously tell an agent what to do next, you remain responsible for nearly every implementation decision. Effective delegation reduces that involvement while preserving engineering quality and control. The objective is not maximum agent autonomy, but the appropriate degree of autonomy for each task.

## From directing actions to delegating outcomes

Suppose we need category filtering in a content library backed by a Symfony API, consumed through a TypeScript SDK and displayed in a Nuxt application. This is an illustrative scenario, not an experiment performed on an actual project.

With action-oriented instructions, the engineer might tell the agent to add a `categoryId` parameter, modify the QueryBuilder, validate the parameter, update OpenAPI, update the SDK, add a Select component and write tests. The agent performs the implementation, but the engineer determines the sequence and much of the design. This is useful AI assistance with relatively little delegation.

An outcome-oriented instruction looks different:

```text
Implement category filtering for the content library across the API,
SDK and frontend.

Users must be able to filter content by category and reset the filter.
Follow existing architectural patterns and preserve backward compatibility.
Verify the implementation with appropriate tests.

Ask before introducing breaking API changes or modifying the shared data model.
```

The agent can now inspect the repository, determine which components need changes, choose an implementation and verify the result. The engineer still defines the required behavior and important constraints, but does not prescribe every step.

No new model, framework, skill or subagent is necessary to make this change. What changes is the distribution of decisions.

Conceptually, the two workflows are:

- **Directing actions:** engineer chooses a step → agent executes → engineer chooses the next step.
- **Delegating outcomes:** engineer defines the goal and boundaries → agent investigates, decides, implements and verifies → engineer evaluates the result.

The second workflow is not inherently better. For an already agreed architectural change, closely prescribed implementation may be exactly what is needed.

## What is actually delegated?

It is useful to distinguish four dimensions. These are working engineering definitions, not a standardized taxonomy that every source uses identically.

| Dimension | Meaning | Example |
|---|---|---|
| Task | The work assigned to the executor | Implement category filtering |
| Authority | The decisions the executor is allowed to make | Choose the internal implementation |
| Responsibility | The obligation to deliver the expected result | Produce working code and relevant tests |
| Accountability | Who ultimately answers for the outcome | The engineer and organization accepting and releasing the change |

A coding agent can be assigned responsibility for running tests and collecting evidence. That does not make it organizationally or professionally accountable for a production incident. The people and organization responsible for the system retain their obligations.

An agent's statement that everything works is not sufficient evidence for accepting a high-risk change. Delegating verification work does not eliminate the need for an appropriate acceptance process.

The research paper [Intelligent AI Delegation](https://arxiv.org/abs/2602.11865) (2026) provides a broader conceptual treatment of delegation, including authority, responsibility, role boundaries, trust and verification. It considers delegation between humans and agents as well as between agents. It is a proposed research framework, not proof that all its mechanisms improve real-world coding workflows.

## Delegation boundaries

A delegation boundary separates decisions the agent may make independently from those requiring human involvement or another approval process.

For the category-filtering example, a reasonable boundary could be:

| Decision | Who decides? |
|---|---|
| Naming a private method | Agent |
| Choosing an internal QueryBuilder implementation | Agent |
| Selecting relevant regression test cases | Agent, within agreed acceptance criteria |
| Reusing an existing UI component | Agent |
| Breaking a public API contract | Human approval required |
| Changing access-control rules | Human defines or approves the policy |
| Deploying to production | Established release process |

These boundaries depend on the task, project maturity, agent reliability and available verification mechanisms. They are not universal rules. For example, generating a database migration may be routine delegated work, while applying that migration to production requires separate authorization.

### Essential constraints versus implementation preferences

A common mistake is to write a task as a detailed implementation recipe:

```text
Create CategoryFilterService.php.
Add a public applyFilter() method.
Inject the repository into the constructor.
Create a private normalizeCategoryId() method.
```

If none of those design choices is mandatory, the engineer has unnecessarily performed much of the design work. The agent has little room to discover a simpler or more consistent implementation.

A better instruction when the implementation is genuinely open is:

```text
Implement category filtering in the content API.
Follow existing repository and filtering conventions.
Preserve authorization rules and backward compatibility.
Choose the implementation that best fits the existing architecture.
Add regression tests.
```

Preserving tenant isolation is an essential constraint. Naming a private method is usually an implementation preference. A required interface or an agreed architecture is also a legitimate constraint; outcome-oriented delegation does not mean ignoring existing design decisions.

The goal is **complete requirements without unnecessary implementation prescription**. Too much detail removes useful autonomy; too little detail forces the agent to invent requirements. If product behavior is ambiguous, ask the agent to identify the ambiguity rather than silently choose a product policy.

## Choosing how much autonomy to grant

Four practical dimensions help assess a task:

| Dimension | Question |
|---|---|
| Clarity | Can the desired outcome and success conditions be described unambiguously? |
| Verifiability | Can correctness be checked independently through tests, contracts, inspection or other evidence? |
| Reversibility | How easily can an incorrect change be undone? |
| Blast radius | How many applications, users, contracts or data sets could be affected by an error? |

These are engineering heuristics, not an empirically validated scoring model. They are useful because implementation complexity and delegation risk are different things. A large isolated UI component may be safer to delegate than a one-line authorization change.

### Examples in a full-stack monorepo

| Task | Verifiability | Potential impact | Suggested autonomy |
|---|---|---|---|
| Add Storybook stories | Usually high | Low | High |
| Fix an isolated UI bug | Usually high | Low | High |
| Implement an agreed API endpoint | High with appropriate tests | Medium | High within the contract |
| Change a shared Select component's public API | Moderate | High | Limited; review compatibility first |
| Redesign authorization | Difficult | High | Collaborative decisions and strict verification |
| Execute a destructive production migration | Difficult | Very high | Strict operational control |

A useful decision matrix combines verifiability with risk:

| | Lower risk | Higher risk |
|---|---|---|
| **High verifiability** | Delegate independently within scope | Delegate with explicit approval gates or checkpoints |
| **Low verifiability** | Explore collaboratively; clarify the result | Retain control of critical decisions; delegate bounded work |

Clarity and reversibility still matter within each quadrant. For example, a poorly specified UI feature can benefit from a prototype and feedback before full implementation. A security-sensitive feature can be implemented by an agent once humans establish security invariants — properties that must remain true, such as tenant isolation — and define how to verify them.

Keeping control over a decision does not mean writing all associated code manually. You can delegate investigation, implementation and test preparation while retaining authority over architectural or security policy.

## The economics of delegation

A task that an agent can perform is not necessarily a task worth delegating. The relevant comparison includes the entire workflow, not just code generation speed.

A simple approximation of active human effort is:

`Delegated human effort = context preparation + review + correction + coordination`

Suppose a task would take an engineer 60 minutes to implement and verify manually. Delegating it requires 10 minutes of preparation, 15 minutes of review, 10 minutes of corrections and 5 minutes of coordination. The delegated workflow consumes 40 minutes of human effort, saving 20 minutes, or about one-third.

This is an illustrative calculation, not measured experimental data. Agent runtime, waiting time, token costs and the possibility of overlapping work are separate considerations. Later maintenance and defects may also affect the true cost. Compare workflows at a comparable quality level, including verification in both.

Delegation is particularly attractive when the agent can obtain context from the repository, the expected result is clear, and verification is inexpensive. It may be excessive for a trivial change, a highly context-dependent task whose explanation takes longer than implementation, or an exploratory decision where the engineer needs to develop personal understanding.

### What the available research tells us

[How AI is transforming work at Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) (December 2025) describes engineers' experiences with AI-assisted work, including preferences for tasks with manageable context requirements and results that can be checked. These are useful practitioner observations, but interviews and self-reported experiences should not be treated as controlled evidence of universal productivity gains.

METR's [early-2025 developer productivity experiment](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) reported that experienced open-source developers using the AI tools studied took 19% longer on their assigned tasks. Its [February 2026 update](https://metr.org/blog/2026-02-24-uplift-update/) discusses newer evidence and difficulties in obtaining representative measurements as tool capabilities and developer adoption change.

The 2025 figure is not a forecast for current Codex or Claude Code users. The transferable lesson is to measure the whole engineering workflow and its quality rather than assume that either AI acceleration or AI slowdown is universal.

## Semantic boundaries versus technical permissions

A delegation boundary in a prompt is not the same thing as a technical permission boundary.

Consider this instruction in a monorepo:

```text
Implement the feature in the frontend application.
Do not modify the shared component library.
If changes to shared components are required,
report the proposed changes before implementing them.
```

The instruction communicates the scope of the task. However, if the agent has unrestricted write access to the repository, it may still be technically capable of editing the shared library. A prompt does not enforce filesystem isolation.

Different mechanisms address different layers of control:

| Layer | Mechanism | Purpose |
|---|---|---|
| Intent | Task prompt or specification | Define the desired result and task boundaries |
| Project rules | `AGENTS.md`, `CLAUDE.md` | Communicate recurring project conventions and decision policies |
| Permissions | Tool permissions and approval policies | Restrict or require approval for supported actions |
| Isolation | Sandboxes, containers, restricted environments | Limit what the executor can access or affect |
| Acceptance | CI, tests, code review, branch protection | Control which changes are accepted or released |

Codex documents project instructions through [AGENTS.md](https://developers.openai.com/codex/guides/agents-md). Claude Code documents its [permissions system](https://code.claude.com/docs/en/permissions). These mechanisms complement each other conceptually, but their exact configuration and guarantees depend on the tool and environment. Project instructions should not be treated as a security boundary. CI and branch protection also do not prevent arbitrary local actions; they govern acceptance or integration when properly configured.

### Example of a recurring project policy

A team might place the following in `AGENTS.md` or adapt it to its equivalent Claude Code project instructions:

```markdown
## Decision boundaries

Agents may independently:
- Implement changes within the requested scope.
- Choose internal implementation details.
- Add and update relevant tests.
- Follow existing architectural patterns.

Ask before:
- Introducing new production dependencies.
- Changing public API contracts.
- Modifying authorization or tenant isolation.
- Introducing database schema changes.
- Expanding the scope beyond the requested task.

Do not deploy to production.
```

This is an illustrative team policy, not a universal configuration or an enforcement mechanism. Adapt it to the actual project and complement consequential restrictions with appropriate technical controls.

A well-designed boundary also reduces unnecessary interruptions: the agent knows which routine choices it may make and which decisions must be escalated.

## Putting the principles together

For ordinary implementation work, define the outcome, the relevant scope and mandatory constraints. Leave internal design decisions open unless a specific implementation is required. Establish what evidence is needed for acceptance and when the agent must stop and escalate.

In the filtering scenario, useful evidence might include API regression tests, compatibility of the updated SDK with the agreed contract, and checks that filtering and resetting work in the frontend without changing access-control behavior. Test results are evidence, not proof of every possible property; the strength of acceptance should match the risk.

Common failure modes follow directly from the preceding principles:

- **Micromanagement:** prescribing every class and method when the agent could choose them independently.
- **Unbounded delegation:** describing a vague goal without constraints, allowing the agent to invent requirements or expand scope.
- **Permission confusion:** assuming a written prohibition prevents a technically permitted action.
- **Unverified acceptance:** treating the agent's self-reported success as sufficient evidence.
- **Autonomy mismatch:** giving the same freedom to isolated UI changes and consequential security or data changes.
- **False economy:** saving typing time while increasing review, rework and coordination costs.

For a small optional exercise, choose a real upcoming task and rewrite its description around the outcome instead of the implementation sequence. Identify which decisions are safe to delegate, which require approval and which evidence will establish completion. Compare the human effort involved with your normal workflow. No separate training project is necessary.

## Relationship to other AI engineering practices

Delegation is about distributing work and decision authority. It is related to, but distinct from, the following practices:

| Practice | Main concern |
|---|---|
| Specification-driven development | Describing the required outcome |
| Context engineering | Providing the information needed to make decisions |
| Feedback loops | Detecting errors and guiding correction |
| Harness engineering | Providing execution, isolation and verification mechanisms |
| Agent orchestration | Coordinating multiple executors |

A precise specification can still leave authority unclear. A well-defined delegation boundary can still fail if the agent lacks necessary context. These mechanisms complement one another.

[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) (Anthropic, December 2024) offers related guidance on choosing simple workflows or more autonomous agents according to the problem. Its enduring architectural principles are more useful here than assuming historical implementation examples describe current tool capabilities.

The same conceptual questions apply when an agent delegates to subagents: what outcome is assigned, what authority is transferred and how is the result verified? However, recursive delegation, orchestration, formal delegation contracts and detailed autonomy-level models were identified as follow-up topics rather than studied in depth in this session. They are not prerequisites for applying the principles in a single-agent workflow.

## Sources / Further reading

- Google DeepMind researchers, [Intelligent AI Delegation](https://arxiv.org/html/2602.11865v1), February 2026. Conceptual framework for delegation, authority and verification.
- Anthropic, [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents), 19 December 2024. Workflow and agent architecture patterns; historical tooling details may have changed.
- Anthropic, [How AI is transforming work at Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic), December 2025. Practitioner observations and self-reported experiences.
- METR, [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), 10 July 2025. Controlled productivity study under specific historical conditions.
- METR, [Developer Productivity Experiment Update](https://metr.org/blog/2026-02-24-uplift-update/), 24 February 2026. Follow-up evidence and measurement limitations.
- OpenAI, [Codex: AGENTS.md](https://developers.openai.com/codex/guides/agents-md). Living product documentation.
- Anthropic, [Claude Code: Permissions](https://code.claude.com/docs/en/permissions). Living product documentation.

### Source and coverage note

This note synthesizes the available learning discussion. The session reported consulting the sources above, but the underlying browsing records are not available in the retained conversation, so the exact passages and claimed verification date cannot be independently confirmed from those records. The illustrative decision matrix and examples are engineering recommendations, not validated experimental results. No practical experiment was executed during the session.
