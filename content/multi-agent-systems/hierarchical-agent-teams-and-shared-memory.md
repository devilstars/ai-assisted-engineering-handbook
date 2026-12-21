---
title: "Scaling to agent teams — Hierarchical agent teams and shared memory"
tags:
  - ai-engineering
  - multi-agent-systems
  - agent-orchestration
  - shared-memory
  - context-engineering
last_verified: "2026-12-08"
---

# Hierarchical agent teams and shared memory

[Learning roadmap](../../ROADMAP.md)

A **hierarchical agent team** distributes responsibility through layers of delegation: a lead agent coordinates workers or subordinate coordinators, which may themselves delegate focused tasks. **Shared memory** is an external information space through which those agents retrieve and publish relevant knowledge, decisions, state and evidence while retaining separate context windows.

Together, these mechanisms help scale AI-assisted engineering beyond individual coding sessions. Hierarchy answers *who owns the work and makes decisions?* Shared memory answers *where do participants obtain consistent information?*

This builds on Git worktrees, branch and merge orchestration, quality gates, versioning and verification debt. Those techniques organize and protect changes; hierarchy and memory organize the intellectual work behind them.

## From one agent to a hierarchy

Consider an illustrative Content Library feature in a monorepo with a Symfony API, Nuxt frontend, TypeScript SDK, shared UI components, integration tests and authorization requirements.

With a single agent, discovery, implementation and verification take place largely within one reasoning process. This is often the simplest and cheapest choice. As work grows, however, independent tasks compete for context and attention, earlier decisions may be lost or compressed, and verification may inherit the assumptions of implementation.

A flat team delegates backend, frontend, SDK, UI and review work to separate agents. This increases independent execution capacity but potentially moves the bottleneck to the lead, which must coordinate dependencies, resolve conflicts, validate reports and integrate changes.

A deeper hierarchy delegates not just individual tasks but areas of responsibility:

~~~mermaid
flowchart TD
    H[Human engineer] --> O[Orchestrator]
    O --> B[Backend lead]
    O --> F[Frontend lead]
    O --> Q[Quality lead]
    B --> A[API worker]
    B --> D[Database worker]
    F --> N[Nuxt worker]
    F --> U[UI worker]
    Q --> T[Test worker]
    Q --> S[Security worker]
~~~

The backend lead can decompose its portion of the specification, coordinate implementation and report verified outcomes rather than exposing every tool call and intermediate detail to the orchestrator. Frontend and quality leads do likewise.

This is an illustrative design, not an experiment performed on a real repository. A two-level lead-and-workers design is already a simple hierarchy; a deeper hierarchy adds intermediate coordinators. Neither requires copying a human company's management structure. Creating artificial CTO, Scrum Master and Engineering Manager agents adds overhead unless each solves a real coordination problem.

## Delegating ownership rather than instructions

Compare an ordinary delegation:

> Implement the API endpoints and return the result.

With ownership-oriented delegation:

> Take ownership of backend delivery. Decompose the approved specification into implementation tasks, delegate independent work where useful, verify the results and report unresolved issues. Do not change the public API contract without approval.

The second instruction gives the agent limited authority to organize work and responsibility for validating the outcome. It also defines a decision boundary.

A practical responsibility model is:

| Responsibility | Human engineer | Orchestrator | Domain lead | Worker |
| --- | --- | --- | --- | --- |
| Product requirements | Owns and approves | Coordinates interpretation | Applies | Applies |
| Architecture | Approves consequential decisions | Coordinates cross-domain design | Details within boundaries | Implements |
| Decomposition | Oversees scope | Between domains | Within domain | Within assigned task |
| Verification | Judges residual risk | Integration and acceptance | Domain-level checks | Local checks |
| Escalation | Resolves consequential questions | Resolves or escalates | Resolves or escalates | Raises blockers |

This is a recommendation, not a specification of any particular agent runtime.

The human remains accountable for risk acceptance, significant scope changes, product trade-offs and protected actions. An agent's position in the hierarchy does not grant it permissions that the execution environment or human has not authorized.

For the lead, a useful handoff includes the objective, applicable specification revision, ownership boundaries, expected deliverables, verification requirements and escalation conditions. Avoid prescribing every class or variable name when the worker can make those decisions responsibly.

## Shared memory: why hierarchy alone does not solve coordination

Imagine the backend implements:

~~~json
{
  "duration": 120
}
~~~

It interprets duration in seconds. The frontend interprets the same value in milliseconds. Both agents may produce clean code, pass local tests and report success, yet the integrated behavior is wrong.

The problem is not insufficient coding ability; it is inconsistent assumptions about a shared contract. An approved OpenAPI schema that explicitly defines the unit, accessible to both agents, is a simple form of shared memory. A contract test can verify compliance instead of relying on the agents' recollection.

### Shared memory is not a shared context window

Each agent retains its own working context: instructions, conversation, selected files, tool outputs and intermediate observations. Shared memory provides an external source from which relevant information can be loaded into that context.

~~~mermaid
flowchart TD
    B[Backend agent] <--> M[Shared artifacts]
    F[Frontend agent] <--> M
    Q[QA agent] <--> M
    M --- C[Contracts and decisions]
    M --- E[Task state and evidence]
~~~

Access to an artifact does not mean an agent has read it, keeps it in context, or automatically receives updates. The harness and instructions must define how retrieval and synchronization happen. Selective disclosure is often preferable to injecting the entire history into every worker.

Shared memory does not require a vector database, embeddings, or a dedicated memory server. Versioned files, issue trackers and build artifacts can provide it. The term is used here in an architectural sense; an authoritative contract is not necessarily an agent product's built-in memory feature.

## What belongs in memory?

The following practical classification separates information by purpose and lifecycle.

| Category | Examples | Appropriate source |
| --- | --- | --- |
| Institutional knowledge | Project invariants, architectural decisions, conventions | AGENTS.md, CLAUDE.md, ADRs |
| Specification knowledge | API semantics, acceptance criteria, approved feature behavior | Versioned OpenAPI and feature specifications |
| Working state | Task assignments, blockers, proposed changes, dependencies | Task tracker, runtime task list, coordination service |
| Verification evidence | Test outcomes, review findings, CI results | Build artifacts, PR checks, evidence reports |

Knowledge, state and evidence have different meanings. The statement that duration is measured in seconds is a contract. The statement that backend work is finished describes current task state. A passing test result tied to a commit is evidence of a particular check, not proof of universal correctness.

A minimal repository structure might look like:

~~~text
repository/
├── AGENTS.md
├── docs/
│   ├── architecture/
│   ├── adr/
│   └── openapi.yaml
└── specs/
    └── content-library/
        ├── spec.md
        ├── tasks.md
        └── decisions.md
~~~

There is no need to duplicate all existing sources into a giant memory.md. Git can hold approved knowledge, Linear can hold live task state, GitHub PRs can carry review findings and CI can produce verification evidence. Give each kind of information a clear source of truth.

### Working across worktrees and sessions

A separate Git worktree gives an agent its own checkout. An uncommitted update in one worktree is not automatically visible in another. Versioned common contracts should be pinned to an agreed revision or explicitly synchronized. Live coordination data that must be visible across environments needs an accessible shared location rather than an assumption that local file paths refer to the same storage.

For a small team, a shared tracker plus versioned specifications may be sufficient. If agents need to publish new findings during execution, a designated artifact store or coordinator can mediate updates. Keep approved snapshots stable during implementation; propose revisions explicitly and notify affected agents when a revision becomes authoritative.

These are design recommendations, not a requirement to deploy new infrastructure.

## Coordination and consistency

Hierarchy and communication topology are separate choices. A centralized team routes results and decisions through a coordinator. A decentralized team lets peers communicate directly. A hybrid can retain hierarchical ownership while allowing backend and frontend agents to clarify dependencies directly.

A related pattern is the *blackboard*: participants publish observations or requests to a common workspace and retrieve information relevant to their roles. Unlike point-to-point messages alone, a blackboard can expose shared findings to multiple participants. It is not necessarily the authoritative source of approved decisions.

For engineering work, distinguish:

- Immutable or revisioned knowledge, such as an approved specification snapshot.
- Mutable coordination state, such as which task is currently claimed.
- Append-only or revision-specific evidence, such as checks performed on a particular commit.
- Proposals and hypotheses that have not yet been accepted.

Define an owner for each shared artifact. Avoid concurrent unrestricted writes to a single Markdown file; use separate per-task reports, a single writer, or a coordination service with conflict handling if needed. Re-read relevant state before acting on an earlier observation. Escalate conflicting contracts rather than letting agents silently choose different interpretations.

The March 2026 position paper [Multi-Agent Memory from a Computer Architecture Perspective](https://arxiv.org/html/2603.10062v2) distinguishes shared and distributed memory and identifies consistency and access control as important open problems. It offers a useful architectural analogy, not experimental proof that its proposed hierarchy is best for coding agents.

## Memory integrity and independent verification

Shared memory can amplify mistakes. Suppose a security reviewer records:

~~~yaml
authorization:
  status: verified
  finding: All endpoints enforce tenant isolation.
~~~

Other agents may stop investigating authorization on the assumption that it was already verified. The assertion could be incorrect, overly broad or stale. Accidental error propagation is distinct from deliberate memory poisoning, though both can corrupt collective decisions.

A more useful evidence record would be:

~~~yaml
finding: Tenant isolation is enforced for the reviewed read endpoints.
status: verified
scope:
  - GET /api/content
  - GET /api/content/{id}
verified_at_commit: a83f921
evidence:
  - ContentAuthorizationTest
  - CrossTenantAccessTest
limitations:
  - Write endpoints were not reviewed.
~~~

This is a hypothetical example; the commit and test names are illustrative, not actual verification results. A real report should link to the specific checks and their outcomes.

Provenance, scope and code revision let consumers judge the evidence. Revalidate when the relevant code or assumptions change. A test result is not proof that every possible path has been considered.

Do not automatically promote every agent finding into institutional knowledge. Keep uncertainty explicit, distinguish observations from hypotheses, and require appropriate approval for durable changes to project rules or specifications. Restrict write access to authoritative sources and avoid storing secrets or unnecessary sensitive information. Treat agent-generated memory as potentially untrusted input, not as authority to bypass permissions.

Independent reviewers should receive the approved requirements and relevant diff, not simply the implementer's conclusion that everything works. Excessive sharing can undermine independence and create correlated errors.

## What research actually shows

Anthropic's [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), published June 13, 2025, describes a production orchestrator-and-worker research architecture. Its internal evaluation reported a 90.2% improvement for a lead using Opus 4 with Sonnet 4 workers compared with a single Opus 4 agent on the company's research evaluation. The authors also report substantially higher token consumption and caution that tightly dependent coding work is less amenable to parallelism. This is evidence for the value of decomposition in research, not a predicted improvement for software delivery.

Google Research's [Towards a science of scaling agent systems](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/), January 28, 2026, reports experiments across 180 configurations. The results vary sharply by task: the centralized approach improved Finance-Agent performance by 80.9% relative to a single-agent baseline, while tested multi-agent approaches reduced PlanCraft performance by 39–70%. The study also reports that central coordination reduced error amplification compared with independent parallel agents.

These findings support choosing an architecture based on dependencies, task structure and coordination overhead. They do not establish that deeper hierarchies outperform flat teams, or that the same numerical gains apply to Symfony, Nuxt or any particular coding agent.

## Current tooling: Claude Code and Codex

The following describes public documentation inspected on December 8, 2026. Capabilities may differ by installed version and client, so consult the linked documentation before relying on a specific configuration.

### Claude Code nested subagents

The [subagent documentation](https://code.claude.com/docs/en/sub-agents) describes nested delegation with a default maximum of three subagent layers below the main conversation. The following example configures a maximum of two:

~~~json
{
  "env": {
    "CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "2"
  }
}
~~~

Setting the value to 1 disables further nested delegation. A coordinator can delegate specialized verification tasks to its children and consolidate results. The documentation also distinguishes interactive-session behavior from headless and SDK behavior: background nested work may outlive the spawning subagent in some modes. Do not assume a parent report always implies every child has finished.

For example, a review lead can arrange security, architecture and test reviews. Keep worker tools and permissions appropriately scoped. Model choice and delegation depth should reflect task complexity rather than organizational prestige.

### Claude Code Agent Teams

[Agent Teams](https://code.claude.com/docs/en/agent-teams) is a different, experimental feature, disabled by default. It provides separate teammate sessions, a shared task list, messages and centralized team management. The documented environment setting to enable it is CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1.

Teammates load relevant project context, including CLAUDE.md, skills and MCP configuration, and receive a task-specific spawn instruction. They do not automatically receive the lead's conversation history. Only the team lead manages teammates; nested Agent Teams are not supported. This does not contradict support for nested ordinary subagents.

Choose ordinary subagents when the main agent only needs focused results; choose Agent Teams when peer communication and live task coordination justify additional complexity. Shared task lists coordinate assignments but are not a complete shared knowledge system.

### Claude Code persistent subagent memory

A custom subagent can declare persistent memory in its Markdown definition:

~~~yaml
---
name: architecture-reviewer
description: Reviews architectural boundaries
memory: project
---
~~~

The project scope uses a named directory such as:

~~~text
.claude/agent-memory/architecture-reviewer/
~~~

The [persistent memory section of the documentation](https://code.claude.com/docs/en/sub-agents) distinguishes user, project and local scopes. Project memory can be version-controlled, while local memory is intended to remain local. The option depends on auto memory being enabled.

The key distinction is between a named agent's cross-session memory and a team's shared authoritative knowledge. Different named subagents have distinct memory directories. Sharing or promoting their findings requires an explicit workflow; there is no automatic guarantee that all agents see or agree on saved findings.

### Codex subagents

The [Codex subagent documentation](https://developers.openai.com/codex/subagents) describes spawning specialized agents, routing follow-up instructions, waiting for results and consolidating responses. Custom definitions in .codex/agents/ support dedicated instructions, model and reasoning settings. The documentation inspected describes concurrency control but does not establish an unambiguous nesting-depth contract analogous to Claude Code. Do not assume feature parity, and verify the behavior of the installed client before designing a workflow around recursive delegation.

Both tools can use versioned specifications, repository instructions and shared artifacts even when their native coordination features differ. A portable collaboration protocol is more valuable than relying on an undocumented implementation detail.

## A practical agent instruction

The following is an illustrative instruction for a larger feature that already has an approved contract:

> Coordinate delivery of the Content Library feature against the approved specification and OpenAPI revision.
>
> Delegate backend and frontend responsibilities only where the work can proceed independently. Use subordinate coordinators only if their area genuinely requires multiple independent tasks. Assign clear change ownership and prevent overlapping edits.
>
> Use the approved contracts and architectural decisions as authoritative. Record proposals and blockers separately. If a shared contract needs to change, stop dependent work, identify affected consumers, and request approval rather than silently changing assumptions.
>
> Require each worker to report changes, checks performed, evidence tied to the relevant revision, and remaining limitations. Have a separate reviewer examine tenant isolation and API compatibility. Integrate and verify the complete feature before claiming completion. Escalate unresolved architectural, security or product decisions.

The purpose is not to force maximal parallelism. It gives the lead enough authority to coordinate while protecting shared decisions and preserving evidence.

## Choosing the minimum sufficient architecture

| Situation | Recommended starting point |
| --- | --- |
| Local bug or one endpoint | One agent |
| Complex PR review | Lead with independent reviewers |
| Backend and frontend work under a stable contract | Flat team with shared artifacts |
| Large feature with autonomous domains | Hierarchical team if coordination warrants it |
| Persistent cross-session collaboration | Managed shared knowledge and live state as needed |

A deeper hierarchy introduces latency, token consumption, summary information loss, duplicated work, and the possibility that a mistaken coordinator propagates a bad decision to an entire subtree. A flat team can be easier to monitor and cheaper. Sequential work or changes concentrated in the same files may benefit more from one agent than from additional orchestration.

Measure end-to-end delivery time, integration defects, rework, verification coverage, human review effort and cost rather than counting active agents. The real success criterion is reliable delivery, not agent utilization.

An optional small experiment is to compare a single-agent PR review with a lead plus independent architecture and security reviewers on the same fixed diff. Use known findings or independently validated results as the reference, compare missed issues and false positives, and include the cost of synthesizing reports. No experiment was executed in this learning session.

## Key takeaways

- Hierarchy scales delegation and responsibility; shared memory scales access to relevant information.
- Separate agent context windows can coexist with consistent project knowledge.
- Shared artifacts are useful only if agents can retrieve the right revision and know its authority.
- Separate approved knowledge, mutable state, unverified proposals and evidence.
- A persisted assertion does not become true merely because other agents can read it.
- Use the smallest team structure that fits the natural boundaries of the work.
- Keep human decision authority and independent verification intact.

## Sources / Further reading

- Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system), June 13, 2025. Production research architecture and internal evaluation.
- Google Research, [Towards a science of scaling agent systems: When and why agent systems work](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/), January 28, 2026. Comparative experiments and task-dependent scaling.
- Yu et al., [Multi-Agent Memory from a Computer Architecture Perspective: Visions and Challenges Ahead](https://arxiv.org/html/2603.10062v2), version 2, March 30, 2026. Position paper on shared and distributed memory.
- Anthropic, [Claude Code — Create custom subagents](https://code.claude.com/docs/en/sub-agents), checked December 8, 2026.
- Anthropic, [Claude Code — Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams), checked December 8, 2026.
- OpenAI, [Codex — Subagents](https://developers.openai.com/codex/subagents), checked December 8, 2026; the URL redirected to current agent configuration documentation.

The discussion covered the mental model, initial shared-memory architecture and tool distinctions. Detailed distributed synchronization protocols and production implementations were not separately studied or experimentally validated. The engineering patterns in this note are recommendations.
