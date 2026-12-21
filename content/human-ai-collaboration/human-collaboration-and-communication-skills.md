---
title: "Human Collaboration and Communication Skills"
tags:
  - ai-engineering
  - agent-teams
  - collaboration
  - communication
  - software-engineering
last_verified: 2026-12-07
---

# Human Collaboration and Communication Skills

[Learning roadmap](../../ROADMAP.md)

Human collaboration and communication in AI-assisted engineering is the ability to coordinate people and their agents so that more implementation capacity produces coherent, verified software rather than incompatible changes, duplicated effort and additional integration work.

The key reason this matters is that agents can generate changes faster than a team can necessarily agree on requirements, evaluate decisions or integrate results. Scaling execution without scaling coordination can simply move the bottleneck.

This topic builds on multi-agent development, metrics and bottlenecks, and verification debt. Here the focus is the human layer: how engineers maintain common understanding and exercise responsibility while delegating execution.

## Implementation capacity versus coordination capacity

Imagine three engineers developing a Content Library: a Symfony backend developer, a Nuxt frontend developer and a shared UI component library developer.

Traditionally, each engineer analyzes requirements, writes code and discusses decisions with colleagues. With AI coding agents, each might run three separate tasks simultaneously. The team now has three people and nine agents, but still shares one product, a set of contracts and a limited amount of human attention.

| Implementation capacity | Coordination capacity |
|---|---|
| Writing and refactoring code | Aligning requirements |
| Producing tests | Making cross-boundary decisions |
| Generating documentation | Resolving disagreement |
| Executing tasks | Reviewing and integrating results |

AI can help with both columns, but increased implementation capacity does not guarantee a matching increase in coordination capacity. Agents can research alternatives, summarize evidence and suggest solutions; humans still need to establish decision rights and take responsibility for consequential decisions.

The [DORA 2025 State of AI-assisted Software Development Report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) describes AI as an amplifier of organizational strengths and weaknesses. Its research draws on surveys of nearly 5,000 professionals and over 100 hours of qualitative data. This supports the importance of organizational practices, not a universal claim that a particular agent team structure will succeed.

## Three successful tasks, one unsuccessful product

Consider the following illustrative scenario, not an executed experiment.

The team delegates three tasks:

- Backend: add pagination, sorting and filtering to the Content Library API.
- Frontend: build a paginated list using the SDK.
- UI library: create a reusable pagination component.

All three agents report passing tests, but they have interpreted the requirements differently.

| Layer | Independent decision | Resulting expectation |
|---|---|---|
| Backend | Cursor pagination | `nextCursor`, `hasMore` |
| Frontend | Offset pagination | `page`, `pageSize`, `total` |
| UI library | Numbered pages | `totalPages` and arbitrary page navigation |

Each implementation might be locally reasonable, but the product cannot be integrated as intended. The problem originated before code generation: nobody agreed on the required user interaction, pagination model, contract or decision owner.

A stronger model may produce better code while still making incompatible assumptions. Local correctness is not the same as system correctness.

### Agree before delegating

A small shared specification could prevent this mismatch:

```markdown
## Content Library pagination

Goal:
Allow users to browse large content collections.

Decisions:
- Use cursor-based pagination.
- Use a "Load more" interaction.
- Do not support arbitrary page navigation.

Contract:
- The API returns items and nextCursor.
- nextCursor is null when no more items exist.
- Changing filters resets pagination.

Ownership:
- Backend owns the API implementation.
- Frontend owns the loading and filtering flow.
- UI library owns the reusable presentation.
```

The engineers first align on the product behavior, then delegate the implementation independently. An integration test should verify loading subsequent results and resetting pagination on filter changes, rather than relying exclusively on local tests.

A shared specification is therefore not merely a prompt for an agent. It is also a coordination artifact between humans. It reduces the need for constant agent-to-agent communication by removing avoidable ambiguity upfront.

## Coordinate around dependencies, not headcount

Socio-Technical Congruence (STC) is the degree to which actual coordination matches the coordination required by technical and work dependencies.

In [Coordination Breakdowns and Their Impact on Development Productivity and Software Failures](https://herbsleb.org/web-pubs/pdfs/Cataldo-Coordination-2013.pdf), Cataldo and Herbsleb (IEEE Transactions on Software Engineering, 2013) found associations between greater congruence, improved productivity and fewer software failures, including replication of productivity-related findings in another large project. The work concerns human software teams; applying it to agent teams is a reasoned extension, not a directly demonstrated result.

The practical lesson is that communication must follow meaningful dependencies. A frontend engineer need not understand every backend implementation detail, but must know about changes to the API on which the frontend depends. Technical modularity reduces some coordination needs, but dependencies evolve, especially for cross-cutting features.

### Communication cost

For n participants, the maximum number of undirected pairwise communication links is:

`n × (n − 1) / 2`

| Participants | Potential pairwise links |
|---:|---:|
| 3 | 3 |
| 5 | 10 |
| 12 | 66 |
| 30 | 435 |

Five participants could instead communicate along four links if their work genuinely forms a dependency chain. This is not inherently better: dropping a required link can cause a failure.

The formula counts possible links, not actual messages, time or measured coordination overhead. Adding nine agents to three people does not necessarily create 66 active channels. An architected workflow, with scoped tasks, explicit contracts and clear owners, can avoid unnecessary all-to-all communication.

The goal is not maximum communication or minimum communication. It is sufficient communication at the right boundaries.

## Shared understanding

Shared understanding means participants know enough about the work to make compatible decisions independently. It does not require identical context or complete knowledge of every subsystem.

A useful working model has five elements. This is a practical teaching framework, not a formal standard.

| Element | Question |
|---|---|
| Shared goal | What outcome are we trying to achieve? |
| Shared constraints | What must not be violated? |
| Shared contracts | How do the parts interact? |
| Shared decisions | What has already been agreed? |
| Shared state | What is done, changed or blocked? |

A backend developer does not need to know every Vue component's internal structure; a frontend developer does not need to understand every Symfony repository. Both need compatible assumptions about externally visible behavior.

A versioned contract or specification is particularly valuable when agents operate in separate sessions or worktrees. It gives each agent an accessible reference rather than relying on conversation history that may not be shared or may have become stale.

## Make important implicit knowledge explicit

Tacit knowledge is knowledge people hold without necessarily documenting it. Examples include an informal agreement not to break public APIs, a preference for backward compatibility over architectural cleanliness, or a decision to postpone refactoring until after a release.

Agents may not have that knowledge. Even humans can miss a decision discussed in a private conversation.

Suppose one developer and a product owner agree in Slack to change the pagination requirements. Another developer's agent continues implementing against the previous specification. Faster execution means that the second implementation can become substantially more expensive to correct before the mismatch is discovered.

Discussing a decision and distributing the accepted decision are distinct operations.

| Channel or artifact | Primary purpose |
|---|---|
| Slack, meetings, direct conversation | Explore problems and reach agreement |
| Functional specification, ADR, OpenAPI | Record agreed behavior, design decisions and contracts |
| Issue tracker | Track status, dependencies and ownership |
| AGENTS.md or equivalent project instructions | Communicate durable agent operating rules |
| PR and CI | Review changes and record verification evidence |

An ADR is an architecture decision record: a lightweight account of a decision, its context and rationale.

Do not document every conversation. Record decisions that affect other people's work, future maintenance or consequential behavior. Update the authoritative artifact when a decision changes, notify affected owners, and make sure dependent agents use the current version.

## Decision rights and ownership

A scalable team delegates not only execution but also appropriate decision-making authority. A team lead who must approve every helper method becomes a bottleneck.

The relevant distinction is between local implementation decisions and cross-boundary decisions. Consider the blast radius: the scope and severity of the consequences if a decision is wrong.

| Usually safe to delegate locally | Requires alignment with responsible owners |
|---|---|
| Private helper implementation | Public API change |
| Implementing an approved algorithm | Change to business behavior |
| Adding unit tests | Changing acceptance requirements |
| Local simplification within scope | Shared architecture changes |
| Fixing a defect within the existing contract | Breaking backward compatibility |
| Internal component structure | Changing public component props |

The distinction depends on actual consequences and previously delegated authority, not simply on technical complexity. A complex internal algorithm can sometimes be delegated safely; a one-line change to a shared API may require coordination.

An agent can investigate a proposed contract change and gather evidence. The authorized owner can decide within established boundaries. When a decision affects another team's commitments, involve those owners rather than automatically routing everything to the team lead.

### Example agent instruction

A small policy for Codex, placed in an appropriate AGENTS.md, or adapted to Claude Code's project instructions:

```markdown
## Cross-boundary changes

Make local implementation decisions independently.

Do not silently change shared API contracts,
public component interfaces or business requirements.

If a change crosses an ownership boundary:

- Explain why the change is needed.
- Identify affected consumers.
- Propose compatible alternatives.
- Surface the decision for the responsible owner.

Continue with independent work where possible.

Do not resolve contract inconsistencies by introducing
undocumented workarounds.
```

This is a sample policy, not a technical enforcement mechanism. A model may fail to follow it. Contract checks, permissions, protected branches and review remain important where the risk warrants them.

If a frontend agent discovers that the API returns a cursor while the SDK expects an offset, it should not silently add a misleading adapter that hides the inconsistency. It should expose the discrepancy, identify consumers and suggest a compatible solution. An adapter can be legitimate if it is explicitly designed, approved where needed and tested.

### Three ways to handle a contract conflict

Imagine separate engineers managing agents for the Symfony API, TypeScript SDK and Nuxt application in one monorepo. The backend agent finds the existing API contract insufficient for a new requirement.

- **Unilateral change:** the backend agent changes the contract and expects downstream consumers to adapt. This may cause uncontrolled rework.
- **Global pause:** everyone stops until the next meeting. This avoids immediate conflict but wastes independent capacity.
- **Targeted coordination:** the agent explains the problem, alternatives and affected consumers. The responsible engineers agree on the change while unaffected tasks continue.

Targeted coordination is usually preferable. A pre-authorized compatible extension might need only an asynchronous notification, while a breaking change or ambiguous business requirement warrants explicit agreement.

## Engineering communication in practice

The first part of this learning session concentrated on shared understanding and coordination. The following practical patterns summarize their implications; deeper study of interpersonal communication, feedback and team operating models was identified as a continuation, not completed as a separate lesson.

Choose the lightest communication channel that reliably resolves the dependency.

| Situation | Appropriate format |
|---|---|
| Local reversible change | Independent agent execution |
| Clarification of existing contract | Short asynchronous exchange |
| Ambiguous requirements | Joint discussion |
| Shared architecture decision | Design review and recorded outcome |
| Conflicting implementations | Direct conversation between owners |
| Completed work passed to another person | Structured handoff |
| Critical production incident | Synchronous coordination |

A useful engineering message distinguishes what is known, what is assumed, the impact, and the decision needed. For example, instead of posting "The SDK is broken," explain that the API now returns a cursor but the SDK expects a page number, cite the relevant contract, identify the affected frontend flow, and ask the API and SDK owners to agree on the model.

An agent can prepare this message or a handoff using actual diffs and test results. The engineer should verify its accuracy rather than sending polished but unsupported claims. A handoff should distinguish completed work from unverified behavior and unresolved decisions.

Useful adjacent guidance comes from [Google's engineering practices for code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html): focus criticism on the code, explain reasons, and balance direct guidance with opportunities for the author to find a solution. [Edmondson's 1999 study of psychological safety](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Leadership/Edmondson_1999_Psychological_safety.pdf) found an association with learning behavior in 51 manufacturing work teams. It supports the importance of being able to raise concerns without interpersonal punishment; it does not directly establish outcomes for AI-assisted software teams. These sources were inspected but not explored in a dedicated follow-up lesson.

## Why agents do not automatically form an effective team

Anthropic's 2026 research report [Patterns and problems in multiagent systems](https://www.anthropic.com/research/multiagent-systems) investigates trust, information sharing and incompatible goals. In experimental hidden-profile tasks, different agents received different evidence. Some groups converged on incorrect consensus or failed to surface distinctive information. Other experiments examined over-trusting unreliable reports.

These results concern specific experimental environments, not ordinary production coding teams. Nonetheless, they illustrate why agreement between agents is not automatically independent verification, and why stronger individual models do not guarantee successful group coordination.

Practical implications:

- Define compatible goals and clear boundaries.
- Ask agents to report contradictory evidence rather than merely produce consensus.
- Preserve references to original evidence rather than relying only on second-hand summaries.
- Provide an escalation path when goals or contracts conflict.
- Verify integrated behavior rather than treating multiple affirmative agent reports as proof.

## What the current empirical evidence says

The July 5, 2026 paper [When Code Authors Are Agents: A Large-Scale Study of Human–Agent Collaboration in Pull Requests](https://doi.org/10.1145/3805760.3814909) analyzes 40,214 pull requests across 2,807 GitHub repositories. Its published abstract reports faster integration for agent-authored PRs alongside lower overall merge rates, differences by task type, and different review communication patterns.

Only the abstract and [conference description](https://2026.aiwareconf.org/details/aiware-2026-papers/24/When-Code-Authors-Are-Agents-A-Large-Scale-Study-of-Human-Agent-Collaboration-in-Pul) were accessible during the session. The findings are not enough to infer that agent-generated code is universally worse or that authorship alone causes review outcomes.

DORA's [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/) guidance recommends independently verifiable, small work increments. With agents, a huge change can be easy to generate but costly to understand, review and integrate. Small batches provide earlier feedback and make coordination failures easier to detect. Avoid reassembling small tasks into one giant unreviewable PR.

## Failure modes and when to avoid extra process

Watch for these signs that coordination is failing:

- Agents implement incompatible interpretations of the same requirement.
- Contract changes are discovered only during code review.
- Completed tasks accumulate, but integration slows.
- Engineers repeatedly explain decisions that should already be available.
- PRs are rejected because of misunderstood requirements rather than implementation defects.
- Agents silently exceed their ownership boundaries.
- Every minor disagreement requires a team lead.

The opposite failure is excessive coordination: requiring meetings, detailed specs and human approval for trivial, reversible changes. It consumes the attention that agents were intended to save.

For isolated bug fixes and clearly bounded changes, one agent with ordinary review and tests may be sufficient. Use additional shared artifacts and coordination when dependencies, uncertainty, irreversibility or multiple owners justify the cost. Do not use an agent team merely because parallel execution is available.

## Key takeaways

- Scale coordination and integration capacity alongside implementation capacity.
- Align people on product intent before delegating interdependent work.
- Organize communication around actual dependencies rather than participant count.
- Make consequential decisions accessible in shared artifacts.
- Delegate local decisions and distribute authority among responsible human owners.
- Escalate cross-boundary conflicts without unnecessarily stopping independent work.
- Verify the product as a whole, not only individual implementations.
- Treat agent agreement as a claim to investigate rather than evidence of correctness.

## Sources / Further reading

Sources inspected on December 7, 2026:

- Cataldo, M. and Herbsleb, J. D. (2013). [Coordination Breakdowns and Their Impact on Development Productivity and Software Failures](https://herbsleb.org/web-pubs/pdfs/Cataldo-Coordination-2013.pdf). IEEE Transactions on Software Engineering, 39(3). Foundational empirical work on coordination and dependencies.
- Cataldo, M., Herbsleb, J. D. and Carley, K. M. (2008). [Socio-Technical Congruence: A Framework for Assessing the Impact of Technical and Work Dependencies on Software Development Productivity](https://herbsleb.org/web-pubs/pdfs/cataldo-socio-2008.pdf). Original framework; the 2013 paper supplied the detailed evidence used here.
- DORA (2025). [State of AI-assisted Software Development Report](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/). Organizational effects of AI adoption.
- DORA (2025; companion report updated November 25, 2025). [AI Capabilities Model](https://dora.dev/ai/capabilities-model/report/) and [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/).
- Njoku, A. O., Sharafi, Z. and Khomh, F. (July 5, 2026). [When Code Authors Are Agents](https://doi.org/10.1145/3805760.3814909). AIware 2026; abstract and conference description only.
- Anthropic (2026). [Patterns and problems in multiagent systems](https://www.anthropic.com/research/multiagent-systems). Experimental evidence about coordination and information sharing.
- Google Engineering Practices. [How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html). Practical guidance, verified December 7, 2026.
- Edmondson, A. (1999). [Psychological Safety and Learning Behavior in Work Teams](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Leadership/Edmondson_1999_Psychological_safety.pdf). Foundational study, not specific to software or AI.

The session covered the mental model, shared understanding, dependency-based coordination and ownership in depth. Detailed interpersonal feedback, psychological safety, trust and team operating models remain related areas for further study.
