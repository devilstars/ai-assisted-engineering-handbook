---
title: "Negotiating shared dependencies through agents"
tags:
  - ai-engineering
  - organizational-adoption
  - multi-agent
  - coordination
  - engineering-contracts
last_verified: 2026-12-21
---

# Negotiating shared dependencies through agents

[Learning roadmap](../../ROADMAP.md)

Negotiating shared dependencies through agents means delegating part of the coordination between developers or teams to their AI agents. The agents discover shared dependencies, reconcile requirements and constraints, propose agreements, and verify that the separately produced implementations work together.

The reason this matters is simple: AI can accelerate the implementation of individual tasks without removing the dependencies between them. Two agents can each deliver apparently correct code that becomes incorrect when combined. As local implementation gets faster, coordination and integration can become the bottleneck.

The goal is not to make agents talk to each other for its own sake. It is to preserve compatibility across independently initiated changes without requiring a human to relay every technical detail between teams.

## The mental model: locally correct, jointly wrong

Imagine a Symfony API used by a Nuxt application, a mobile application, and a shared TypeScript SDK.

Two developers independently assign tasks to their agents:

- Agent A needs to display weight in pounds in the web application.
- Agent B needs to implement measurement history in the mobile application.

The existing API returns:

```json
{
  "weight": 71.5
}
```

Agent A decides that the API should return weight in the user's preferred unit. Agent B assumes that the API always returns kilograms so that the mobile application can draw a consistent history chart.

Either interpretation might appear reasonable when examined in isolation. Together they are incompatible. The same number can now mean different things to different consumers.

This is a **semantic conflict**. Neither TypeScript nor Git necessarily detects it. The field is still a number, the agents may have edited different files, and both sets of unit tests may pass against mocks based on their own assumptions.

Without coordination, the developers might discover the discrepancy during integration, review, or after deployment.

With coordination, the agents first identify the conflicting assumptions and agree on the semantics of the shared contract. One illustrative solution is:

```json
{
  "weight": 71.5,
  "unit": "kg"
}
```

The API consistently returns kilograms. Consumers display the user's preferred unit through a shared conversion function, perhaps in the SDK. Before adopting this solution, the teams would need to check the existing contract and consumers, including whether adding the field is compatible with them.

The specific choice of kilograms is not the lesson. The lesson is that the meaning of the field must be established jointly instead of being independently invented by each agent.

These scenarios are illustrative; no real codebase was changed or tested during the learning session.

## What counts as a shared dependency?

A shared dependency is a resource, interface, decision, constraint, or result of work on which multiple activities depend. This is broader than a package dependency in Composer or npm.

In their foundational 1994 paper, [The Interdisciplinary Study of Coordination](https://ccs.mit.edu/papers/CCSWP157.html), Thomas Malone and Kevin Crowston describe coordination in terms of managing dependencies among activities. Their framework considers shared resources, producer–consumer relationships, synchronization requirements, and relationships between tasks and subtasks.

The following is a practical adaptation of that perspective to software engineering, not the paper's original taxonomy.

| Dependency | Example |
|---|---|
| Shared resource | A UI component library used by several applications |
| Producer–consumer | A Symfony endpoint and the SDK that consumes it |
| Interface | HTTP request and response structure or component props |
| Semantic | What a numeric field means, or which timezone a timestamp represents |
| Temporal | A database migration must complete before a dependent release |
| Organizational | A change requires a commitment from the platform team |
| Policy | Authorization or data access rules must remain consistent across services |

These dependencies can exist even when agents are working in different repositories. File overlap is only one possible signal of a conflict.

Human developers often carry informal context: an old mobile app still relies on an endpoint, another team is migrating a shared component, or an architectural decision was agreed last week. Agents have no guaranteed access to that knowledge. A codebase can reveal how a dependency is used today, but not necessarily what another team is planning or what commitments it has made.

This is why a repository-wide search, although useful, cannot always establish the complete impact of a shared change. Missing visibility must be treated as uncertainty rather than evidence that there are no other consumers.

## Negotiation versus orchestration

Centralized orchestration and negotiation address related but distinct coordination problems.

In a conventional subagent workflow, one developer gives a lead agent a goal. The lead agent decomposes it into backend, frontend and testing tasks, assigns responsibility, and integrates the results. The subagents work toward the same original intent, even if they have different local contexts.

In an organization, a different situation arises naturally. Several developers or teams initiate work independently. Each has its own goals, timelines, constraints and responsibilities, but their work intersects at shared dependencies.

A **principal** is the person or organizational party whose intent an agent represents. A multi-principal environment contains agents acting on behalf of different principals. The agents may have different legitimate priorities, and one agent cannot assume the authority to change another team's requirements.

| | Centralized orchestration | Negotiation across principals |
|---|---|---|
| Goals | Derived from a common objective | Independently specified; potentially conflicting |
| Planning | A lead assigns and adjusts work | Participants reconcile their respective plans |
| Conflicts | A lead resolves them within its mandate | Participants agree or escalate |
| Core problem | Completing a shared plan | Making independent plans compatible |

These are tendencies, not mutually exclusive architectures. A centralized agent team can negotiate internally, and an organization can have a central owner who arbitrates a distributed conflict.

The important distinction is whether an agent can legitimately resolve the issue by adjusting a common plan, or whether the decision requires agreement between separate owners.

## How negotiation works

Consider a Nuxt application that needs cursor-based pagination for infinite scrolling. The existing Symfony API uses offset-based pagination.

A possible negotiation is:

1. **Request:** The frontend agent explains why it needs stable cursor pagination and proposes adding it.
2. **Constraint:** The backend agent points out that existing clients depend on the current `page` and `limit` parameters. Removing them would break compatibility.
3. **Counterproposal:** The frontend agent proposes preserving offset pagination and adding an optional `cursor` parameter instead.
4. **Conditional acceptance:** The backend agent considers the extension feasible, but asks to define the sort order, cursor semantics, and what happens if both `page` and `cursor` are supplied.
5. **Agreement:** The agents prepare a shared proposal, including the updated API contract, responsibilities and verification criteria. The API owner authorizes the change if the agents do not already have delegated authority for it.

The agents are not merely exchanging status updates. They are converting incompatible or incomplete assumptions into a common decision.

A practical negotiation should resolve the real dependency rather than optimize for how quickly the agents reach apparent agreement. If pagination stability is the underlying requirement, for example, the agents should be free to explore alternatives instead of treating cursor pagination as non-negotiable from the outset.

Once the interface is known, implementation can often proceed independently. This is one of the ways a relatively small amount of coordination enables useful parallelism.

## Make the agreement an engineering artifact

A message saying “Agreed” is not a reliable contract. Another agent may not see the message, may start from stale context, or may simply fail to carry out the promise.

A useful agreement answers five questions:

- **What:** What exactly is being agreed?
- **Who:** Which owner supplies the dependency, and which consumers rely on it?
- **Constraints:** Which existing behavior and guarantees must remain intact?
- **Verification:** What evidence will demonstrate that the implementations are compatible?
- **Authority:** Who can accept the proposal and authorize the change?

A small issue, specification, or change proposal can be sufficient. For example:

```yaml
dependency: records-api-pagination
status: proposed

provider: backend
consumers:
  - web
  - mobile

agreement:
  - Preserve existing page-based pagination.
  - Add optional cursor-based pagination.
  - Reject simultaneous page and cursor usage.

verification:
  - OpenAPI contract validation
  - Existing pagination regression tests
  - New cursor pagination tests

approval:
  required_from: api-owner
```

This YAML is an illustrative agreement record, not a standardized protocol or a configuration file for Codex or Claude Code. The real specification still needs details such as the cursor lifecycle and deterministic ordering before implementation can depend on it.

Keep the agreement close to an authoritative source, such as a version-controlled OpenAPI file, an issue linked to the implementation PRs, or a maintained architectural decision. The format is less important than having a discoverable and inspectable decision.

If the agreement changes, affected consumers must be notified and re-evaluate their dependent work. An outdated approval or passing result cannot automatically establish compatibility with a revised contract. This follows from the same distinction between intent, implementation, and evidence.

## Authority: preparing a decision is not making it

Delegating coordination does not grant an agent unlimited authority to bind other people or teams.

An agent can safely be tasked with discovering dependencies, gathering constraints, comparing compatible alternatives, drafting a shared contract, and preparing verification evidence within its authorized access. It can also make decisions that fall within an explicitly delegated mandate.

An agent should not silently change a published contract, relax an organizational invariant, commit another team's delivery capacity, or assume approval from an owner who has not authorized it.

In the pagination example, the frontend agent can propose an additive API extension. That proposal is not permission to implement it in the backend. The appropriate owner must accept it, unless a documented policy already delegates that category of decision to the agents.

If the parties cannot reconcile their requirements within those boundaries, the useful output is an explicit escalation: the conflicting requirements, affected consumers, viable alternatives, and the decision required from the responsible human. A forced consensus that hides a real conflict is worse than a visible blocker.

## Verify the joint result

The complete loop is:

```text
Discover dependency
        |
Negotiate requirements and constraints
        |
Record and authorize the agreement
        |
Implement the respective obligations
        |
Verify joint compatibility
```

A successful negotiation establishes the intended solution; verification establishes whether participants actually delivered it.

This difference matters because passing unit tests in separate branches may only show that each agent implemented its own understanding correctly. A conflict-free Git merge establishes textual compatibility, not behavioral compatibility.

For an API, combine appropriate forms of evidence:

- OpenAPI and schema conformance checks.
- Provider tests that establish the agreed behavior.
- Regression tests for existing consumers.
- Consumer or integration contract tests that exercise the shared boundary.
- Verification against the intended provider and consumer versions.

[Consumer-driven contract testing with Pact](https://docs.pact.io/) is a concrete implementation of part of this idea. A consumer expresses its expectations using executable interactions; the provider verifies those interactions against its implementation. Pact also supports publishing verification results and checking compatibility among known versions through its deployment workflow. See [Verifying Pacts](https://docs.pact.io/provider).

OpenAPI conformance and consumer-driven contract testing are complementary. A provider might conform to a documented schema while still violating a consumer's expectations concerning behavior. Conversely, tests for known consumer interactions do not establish that all schema states or business requirements are correct. Neither replaces a sound agreement about semantics, compatibility and ownership.

Pact is optional. A monorepo with a small number of consumers may already have sufficient cross-package integration tests. The objective is verifiable compatibility, not another mandatory tool.

## What research says about agent coordination

Recent experiments support the need to distinguish communication from reliable coordination.

### CooperBench (January 2026)

[CooperBench: Why Coding Agents Cannot be Your Teammates Yet](https://arxiv.org/abs/2601.13295) presents more than 600 collaborative coding tasks drawn from open-source libraries. Agents receive different features and must produce jointly compatible changes. The authors report an average success rate about 30% lower for collaborative agents than for a single agent implementing both features.

The authors identify three recurring problems: weak communication, failure to honor commitments, and incorrect expectations about another agent's behavior. They also observe occasional successful negotiation and division of responsibilities.

The benchmark therefore challenges the assumption that an independently capable coding agent will automatically become a dependable teammate when given a messaging channel.

### ParallACT (October 2026)

[Decentralized Multi-Agent Coordination and Communication in Shared Codebases](https://arxiv.org/html/2611.00314v1) studies agents acting on separately specified requests.

The paper distinguishes **complementary tasks**, which need a shared interface to combine successfully, from **contradictory tasks**, whose independent implementations conflict.

For the contradictory tasks in the reported Claude Code / Claude Opus 4.8 experiment, the joint success rates were:

| Experimental configuration | Joint success |
|---|---:|
| One agent with both requirements (oracle baseline) | 62% |
| Two agents working independently | 16% |
| Parallel agents exchanging messages | 20% |
| Sequential handoff | 54% |

The authors report that awareness and communication generally provide limited improvements at additional token cost. Sequential handoffs and explicit edit ownership recover more of the performance gap in several configurations. They also find that retrospective reconciliation does not consistently solve the coordination problem.

These are results of the paper's specific experimental conditions, not production measurements or universal performance guarantees. Its benchmark focuses on two agents and tasks selected for coordination difficulty. It does not estimate how frequently these conflicts occur in actual organizations or establish that all parallel workflows are less effective than single-agent work.

The transferable engineering implication is to make commitments explicit, use clear ownership, and test the combined result. Adding a chat channel is not sufficient.

## Applying the pattern with Codex and Claude Code

Start with dependency-aware engineering instructions rather than building a negotiation platform.

For example, add rules like these to the applicable project instructions, such as `AGENTS.md`:

```markdown
## Shared dependencies

Before modifying a shared API, SDK, database schema,
or public component interface:

- Identify affected consumers and dependency owners.
- Check existing contracts and compatibility guarantees.
- Evaluate whether the change requires coordination.
- If necessary, prepare a change proposal for the owner.
- Do not interpret a proposal as an approved agreement.
- Do not introduce unapproved breaking changes.
- Verify compatibility with affected consumers.
- Report missing access or visibility rather than
  assuming that no other consumers exist.
```

A natural-language task for a coding agent could be:

> Analyze the requested change and identify any shared dependencies affected by it. Investigate how other applications consume these dependencies. If requirements conflict, propose compatible alternatives and identify decisions that require human approval. Do not implement changes to shared contracts until they are agreed.

In a small team, agents can prepare their proposals independently, using the existing issue tracker and repository as shared artifacts. A human contract owner can consolidate the findings and approve the change. Direct agent-to-agent messaging becomes useful only when the benefit of asynchronous coordination justifies its cost.

As checked on December 21, 2026:

- [Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams) supports direct messaging, a shared task list, and a team lead. The documentation identifies the feature as experimental and warns about coordination overhead and additional token usage, especially for tightly dependent tasks and overlapping edits.
- [Codex subagent workflows](https://learn.chatgpt.com/docs/agent-configuration/subagents) support parallel delegation and aggregation in a main session. This is useful for independent dependency analysis, impact assessment and review. It does not by itself establish an organizational negotiation protocol or confer authority on agents from different teams.

These are tool capabilities verified during the session, not claims that either tool automatically provides reliable cross-team agreements.

## Failure modes and alternatives

| Failure mode | Better approach |
|---|---|
| Both agents pass their own tests using different assumptions | Verify the common semantics and combined result |
| An agent promises to follow a contract but implements something different | Use a shared authoritative artifact and executable checks |
| Agents assume nobody else consumes an API because their own checkout has no callers | Check consumer inventories or owners; report incomplete visibility |
| A new proposal is treated as an approved decision | Separate negotiation, acceptance and authorization |
| Changes proceed against an outdated agreement | Identify its revision and revisit affected work when it changes |
| Agents repeatedly exchange messages without resolving ownership | Establish an owner, use a handoff, or escalate |
| Coordination costs exceed the implementation cost | Prefer a single agent, an established contract or a simpler sequence |

Not every dependency requires negotiation.

| Situation | Appropriate default |
|---|---|
| Existing contract is sufficient and unchanged | Follow the contract |
| All work belongs to one objective and owner | Centralized orchestration |
| One task needs the completed output of another | Sequential handoff |
| Multiple agents would edit the same small component | One implementation owner |
| Independent teams need changes to a shared contract | Negotiation |
| Requirements cannot be reconciled within delegated authority | Escalation |

For an optional low-cost trial, take one real proposed SDK or API change, ask agents to independently identify affected consumers and constraints, and consolidate their findings into one owner-approved proposal. Evaluate the result by the quality of the discovered dependencies, the clarity of the agreement, and the evidence of compatibility, not by the number of messages exchanged. No separate multi-agent infrastructure is needed.

## Connection to organizational adoption

This pattern connects several broader AI engineering concerns:

- **Shared artifacts:** decisions must survive individual sessions and be discoverable by other agents.
- **Corporate context and source contracts:** agents need trustworthy information about dependency ownership, consumers, and existing guarantees.
- **Multi-agent orchestration:** parallel execution is valuable only where task dependencies can be managed.
- **Verification debt:** independently generated changes can increase the burden of integration and review.
- **Human oversight and responsibility boundaries:** agents can reduce the human coordination burden without assuming the authority to resolve all organizational conflicts.
- **Delivery economics:** assess coordination overhead, rework and verification cost against accepted, compatible changes rather than raw implementation speed.

The essential takeaway is that an AI-native organization needs to manage dependencies between independently initiated tasks, not merely schedule more agents. A negotiated agreement is useful when it converts distributed intentions into explicit commitments whose joint implementation can be checked.

## Sources and further reading

- Thomas W. Malone and Kevin Crowston, [The Interdisciplinary Study of Coordination](https://ccs.mit.edu/papers/CCSWP157.html), working paper November 1993, published in ACM Computing Surveys 26(1), March 1994, pp. 87–119. Foundational coordination theory.
- Arpandeep Khatua et al., [CooperBench: Why Coding Agents Cannot be Your Teammates Yet](https://arxiv.org/abs/2601.13295), January 2026. See also the [paper PDF](https://cooperbench.com/static/pdfs/main.pdf) for methodology and failure analysis.
- Rishabh Mediratta et al., [Decentralized Multi-Agent Coordination and Communication in Shared Codebases](https://arxiv.org/html/2611.00314v1), October 30, 2026. ParallACT benchmark, especially Section 4 (results) and the limitations section.
- Pact, [Introduction](https://docs.pact.io/) and [Verifying Pacts](https://docs.pact.io/provider), official documentation checked December 21, 2026.
- Anthropic, [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams), official documentation checked December 21, 2026.
- OpenAI, [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), official documentation checked December 21, 2026.

The research findings above are from the cited papers, not experiments performed as part of this learning session. The examples, agreement format, and adoption recommendations are explanatory engineering guidance. The session covered the central mental model and practical application, but did not separately explore a formal negotiation protocol, automated agreement lifecycle, or detailed multi-team governance design.
