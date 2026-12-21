---
title: "Scaling to agent teams — Branch-and-merge orchestration"
tags:
  - ai-engineering
  - agent-teams
  - git
  - continuous-integration
  - orchestration
last_verified: 2026-12-08
---

# Branch-and-merge orchestration

[Learning roadmap](../../ROADMAP.md)

Branch-and-merge orchestration is a way to organize multiple coding agents so that each implements a bounded part of a change in an isolated branch, and their results are integrated in a controlled order with appropriate compatibility checks. It matters because several agents can produce individually correct changes that form an incorrect application when combined. The goal is not simply parallel code generation, but a coherent, verified system delivered with less elapsed time and manageable risk.

Git supplies the mechanics of merging. Orchestration determines what to merge, when, in which order, on what baseline, and with what evidence of correctness. This is a working engineering definition rather than a formal industry standard.

## Mental model: from individual tasks to an integrated feature

Consider an illustrative Content Library feature in a monorepo containing a Symfony API, a TypeScript SDK, a shared UI component library and a Nuxt frontend. This is a hypothetical example, not an experiment performed against a real project.

With one agent, implementation may proceed from API to SDK, UI components, frontend and integration tests. The agent can observe its own previous decisions and edits. There is relatively little coordination overhead, but work may be sequential, context grows and the resulting diff can become difficult to review.

With four agents working independently, each might declare its own task complete. Yet the API returns `nextCursor`, the SDK expects `nextPage`, the frontend independently implements pagination and UI components consume another data shape. Git might merge all four branches without a textual conflict. The team has nevertheless failed to deliver the feature.

With orchestration, establish the feature specification and API contract first. Then run API, SDK and UI work in parallel where their dependencies permit it. Integrate these results and implement or finish the frontend against the agreed contracts. Verify the assembled feature before acceptance.

```mermaid
flowchart TD
    S[Approved spec and API contract] --> A[Symfony API]
    S --> B[TypeScript SDK]
    S --> C[UI components]
    A --> I[Integration]
    B --> I
    C --> I
    I --> F[Nuxt frontend]
    F --> V[Integrated verification]
    V --> M[Merge to main]
```

This is one possible schedule, not a required sequence. If the SDK interface is stable and mocks faithfully implement the contract, frontend work can start earlier. If SDK generation requires an actual backend artifact, that dependency must be resolved first. The correct scheduling decision comes from the work's dependencies, not the number of available agents.

## Four different mechanisms

| Mechanism | What it provides | What it does not provide |
|---|---|---|
| Git branch | Separate line of committed history | Separate working files by itself |
| Git worktree | Separate checkout of files for concurrent work | Isolation of shared services or architectural dependencies |
| Agent session | Separate conversation and task context | Agreement on assumptions or contracts |
| Branch-and-merge orchestration | Coordination of tasks, dependencies, verification and integration | A guarantee of correctness without effective checks |

Git linked worktrees share repository data while maintaining their own working directories, indexes and HEADs. See [git-worktree documentation](https://git-scm.com/docs/git-worktree). Claude Code supports concurrent sessions in separate worktrees, as described in [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works). OpenAI's [Codex engineering workflow guide](https://developers.openai.com/blog/mastering-codex-remote-for-engineering) (June 23, 2026) likewise describes starting work from a chosen branch in an isolated worktree.

These capabilities provide the foundation for orchestration. They do not automatically decide the correct decomposition, merge order or integration tests. Separate checkouts also do not isolate a shared database, external service, port or credential. If tasks interact through those resources, use appropriate environment isolation or serialize the affected operations.

## The orchestration lifecycle

1. **Decompose:** identify bounded outcomes that can be implemented and verified independently.
2. **Establish a baseline:** record the starting commit, approved specification, contracts and invariants.
3. **Branch:** assign each implementation task an isolated working branch and checkout.
4. **Execute:** agents implement changes and run relevant local checks.
5. **Review:** inspect the diff, verify scope and evaluate the evidence supplied by each agent.
6. **Integrate:** combine accepted changes according to their dependencies and the current target state.
7. **Verify:** run checks against the combined state, not only the original individual branches.
8. **Accept or repair:** accept the integrated feature or return a concrete failure to the appropriate owner for correction and re-verification.

The two levels of verification are essential. Individual verification establishes evidence that a task meets its own requirements; integrated verification establishes evidence that interacting changes still satisfy the system's requirements. Neither is a proof of correctness.

A useful handoff includes the branch or commit, what changed, checks actually run and their results, assumptions, unresolved issues, and any changed shared contract. An agent's statement that it is done is not equivalent to evidence that the change is ready to merge.

## The difficult conflicts are semantic

Martin Fowler's [Semantic Conflict](https://www.martinfowler.com/bliki/SemanticConflict.html) (August 4, 2011) explains why successful textual integration does not establish behavioral compatibility. Better version-control algorithms cannot resolve all disagreements about what code is supposed to do.

Imagine this initial Symfony service method:

```php
public function getItems(): array
{
    return $this->repository->findAll();
}
```

Agent A introduces pagination:

```php
public function getItems(): array
{
    return $this->repository->findBy([], limit: 20);
}
```

Agent B independently implements an export:

```php
public function export(): CsvResponse
{
    $items = $this->library->getItems();

    return $this->csvExporter->export($items);
}
```

Assume each agent's tests pass on its own branch. The merged PHP code can be valid, PHPStan can pass, and Git may report no conflicts. But the export now silently contains only the first twenty items. The public return type did not change; the meaning of the operation did.

| Check | Illustrative result |
|---|---|
| Agent A's local tests | Pass |
| Agent B's local tests | Pass |
| Git merge | Successful |
| PHPStan | Pass |
| Export all items | Regression |

This example is illustrative, not an executed test. A suitable repair would preserve the existing all-items contract or introduce a separate paginated operation, according to the approved requirements. An integration test that exports more than twenty records would expose this particular regression. The agent must not simply rewrite the export expectation to match the accidental behavior.

Textual conflicts concern competing edits to source text; semantic conflicts concern incompatible behavior or assumptions. Architectural conflicts arise when independently reasonable changes violate shared design decisions, for example diverging authorization boundaries or competing sources of truth. They may overlap. Ownership of different directories reduces textual collisions but does not eliminate these deeper conflicts.

Frequent integration and meaningful tests help reduce the time agents spend building on obsolete assumptions. Fowler's [Continuous Integration](https://www.martinfowler.com/articles/continuousIntegration.html) makes the important distinction between frequently updating a private branch and actually integrating changes into the mainline.

## Decomposition and integration order

Start with dependencies rather than arbitrary file lists. For the Content Library feature, the API contract is a shared prerequisite; SDK and implementation may proceed in parallel against it, whereas frontend integration depends on a compatible SDK and UI interface. A task that changes the contract itself needs coordination with all consumers.

Separate execution order from acceptance order. Independent tasks may run at the same time; their results can still be accepted in a controlled sequence. A dependent task may start using mocks or a preliminary branch, but readiness for merge must be assessed against its actual prerequisites.

| Situation | Reasonable strategy |
|---|---|
| Independently deployable changes | Separate short-lived PRs targeting main |
| A change needs an earlier unmerged change | Dependent or stacked branches, reviewed and integrated bottom-up |
| Several changes are not independently acceptable | Temporary integration branch, followed by a feature-level check and protected merge |
| Different agents explore competing solutions | Compare alternatives and select one; do not merge every experiment |
| Shared contract is unsettled | Resolve the contract first or use one agent for the tightly coupled work |

These are engineering recommendations, not mandatory product features. A temporary integration branch can make cross-component verification possible, but it can also delay feedback and accumulate a large final diff. Prefer small, compatible increments when they are practical. Rebase or merge the target branch into a working branch according to repository policy; neither technique substitutes for testing the actual integrated candidate. Avoid rewriting shared history without coordination.

## Parallel execution, controlled integration

Suppose API, SDK and UI branches all start from the same baseline. Once the API PR lands, the SDK's earlier green checks no longer establish compatibility with the current target. The relevant state for the next acceptance decision is now baseline plus API plus SDK, not merely baseline plus SDK.

```mermaid
gitGraph
    commit id: "Baseline"
    branch api
    commit id: "API changes"
    checkout main
    branch sdk
    commit id: "SDK changes"
    checkout main
    branch ui
    commit id: "UI changes"
    checkout main
    merge api id: "Merge API"
    merge sdk id: "Merge SDK"
    merge ui id: "Merge UI"
```

This diagram shows a conceptual merge-commit history, not a requirement to use merge commits instead of squash or rebase. In practice, candidate combinations can be tested concurrently; controlled acceptance does not mean all CI work must run sequentially.

## GitHub Merge Queue and AI code review

[GitHub's merge queue documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) describes how the queue constructs temporary merge groups containing the latest target branch and relevant earlier queued changes. Required checks run on these candidates before they land. A failing candidate can be removed and subsequent candidates rebuilt without it.

For required GitHub Actions checks used with a merge queue, the workflow must also listen to the `merge_group` event:

```yaml
on:
  pull_request:
  merge_group:
```

See [Troubleshooting required status checks](https://docs.github.com/en/enterprise-cloud%40latest/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks). GitHub documents queue availability for organization-owned public repositories and organization-owned private repositories on Enterprise Cloud; verify current entitlement before adopting it.

For an AI review pipeline that assigns a risk score to each PR, remember that the score represents an assessment of a particular diff in a particular context. Two low-risk PRs may interact in a high-risk way. Their scores cannot simply be combined or interpreted as a probability of system correctness without calibration and evidence. Merge queues address stale integration candidates, but do not independently assess semantic correctness or architecture.

A sensible approach is to require per-PR review and relevant deterministic checks, then verify combined behavior through appropriate contract, integration, architecture and acceptance tests. If a material contract or diff changes after review, reassess the affected risk. Do not confuse a passing queue, green tests or an AI approval with proof that production behavior is safe.

## Evidence from real agent systems

### Anthropic's parallel C compiler experiment (February 5, 2026)

In [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler), Anthropic describes multiple Claude Code instances operating in separate containers against a common Git repository. Agents claimed tasks through shared task-lock files, incorporated upstream changes, pushed their results and released the claim. Conflicts occurred frequently and agents handled their resolution.

This is an example of distributed coordination without a mandatory central integration agent. Task reservation reduces duplicate implementation, but does not establish behavioral compatibility. The report demonstrates a particular experimental harness; it does not show that autonomous conflict resolution is universally safe in production repositories.

### Anthropic source control redesign (October 13, 2026)

[Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control), updated October 15, reports that daily merged changes grew from roughly 2,500 in May to over 30,000 in September 2026. Infrastructure for source control, builds and CI became a bottleneck. At that scale the company describes investing in post-merge and pre-deployment testing rather than relying on a traditional globally serialized merge queue.

The reports illustrate two different scales of coordination. At normal product-team scale, protecting the main branch and verifying candidates before merge is a reasonable default. At very high concurrency, optimistic integration, rapid detection and recovery may be attractive if infrastructure and risk tolerance support them. Post-merge testing does not necessarily mean unverified deployment: release gates still matter.

These are self-reported engineering experiences, not controlled comparisons or independently validated proof that a given strategy is superior for all teams. Do not discard pre-merge gates merely because a frontier AI company has a different operating model.

## The orchestrator and human responsibility

An orchestrator is a role, not necessarily a separate software product or persistent agent. A human engineer, parent agent or workflow automation can perform different parts of it. A separate integration agent can be useful when multiple branches need coordinated assembly and debugging, but introduces another handoff and may lack domain context.

Example instructions for Codex or Claude Code (adapt to the permissions and capabilities of the selected harness):

```text
Analyze the approved feature specification and divide the implementation
into independently verifiable tasks.

Identify dependencies, shared contracts and likely conflicts before
starting parallel implementation. Assign implementation tasks to isolated
branches and define the expected outcome of each task.

Determine the integration order from dependencies, not from which agent
finishes first. Review each result and verify the combined state after
integration. Report the exact checks run and any remaining gaps.

Do not silently resolve conflicting requirements or change approved
architectural contracts. Escalate decisions that affect public APIs,
data models, security boundaries or backward compatibility.

Do not weaken checks to make a merge pass. Follow repository policy
for publishing branches, approving PRs and merging to main.
```

The instruction defines responsibilities and constraints rather than dictating every class, variable and file name. The orchestrator should discover the appropriate implementation boundaries from the project.

| Decision or action | Recommended ownership |
|---|---|
| Discover dependencies and propose task boundaries | Agent, reviewed where consequential |
| Set up local isolated branches and run checks | Agent or automation |
| Resolve straightforward textual conflicts | Agent, subject to verification |
| Diagnose semantic conflicts and propose repairs | Agent, using approved contracts |
| Change a public contract or security invariant | Authorized engineer or explicit approved policy |
| Weaken quality gates or accept residual risk | Authorized human or approved policy, not an ad hoc agent decision |
| Merge protected branches | Repository rules and authorized actors |

Reusable rules can live in AGENTS.md or CLAUDE.md; feature-specific decisions belong in the approved specification or task plan. A project does not need an elaborate orchestration framework to benefit from these principles.

## Trade-offs and when not to use it

Parallel execution saves time only when its benefit exceeds decomposition, coordination, verification, integration and repair costs. More agents can increase total token and CI consumption even if elapsed implementation time decreases. Review capacity may become the bottleneck. Large, late integration batches make it harder to identify which change caused a failure.

Common mistakes include dividing work by directory while ignoring dependencies; starting consumers against an unstable contract; treating a clean merge as evidence of correctness; accepting stale tests; running shared mutable test environments concurrently; allowing agents to change tests or requirements to make failures disappear; and measuring speed by individual task completion rather than accepted system changes.

For a small bug or a single component, one agent is usually simpler. For tightly coupled business logic, one agent or sequential stages can be preferable. For genuinely independent changes, separate PRs may be sufficient without a dedicated coordinator. For larger multi-component work with clear contracts, explicit orchestration becomes more useful. Start with the smallest workflow that controls the actual risk.

A lightweight optional experiment is to compare two independent changes delivered sequentially versus in isolated branches, using the same acceptance checks. Observe elapsed time to verified integration, review effort and repair work rather than just generation speed. No such experiment was executed in this session.

## Key takeaway

Worktrees isolate working files, branches preserve reviewable changes, and orchestration coordinates the dependencies and acceptance of those changes. The most important unit of success is the verified integrated result, not the number of completed agent tasks. Parallelize where dependencies permit; integrate frequently; verify the actual candidate; and keep architectural decisions and risk acceptance within explicit authority boundaries.

The session established the mental model, lifecycle, semantic conflict example, merge queue behavior and real-world case studies. Detailed dependency-graph scheduling and stacked-PR mechanics were identified as possible follow-up topics rather than explored or experimentally validated in depth.

## Sources / Further reading

Public sources inspected during the session, checked December 8, 2026 unless otherwise dated:

- [Git — git-worktree documentation](https://git-scm.com/docs/git-worktree) — linked checkout mechanics.
- [Git — git-merge documentation](https://git-scm.com/docs/git-merge) — merge mechanics.
- [Claude Code — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) — sessions and worktrees.
- [OpenAI Developers — Mastering remote engineering work from your phone](https://developers.openai.com/blog/mastering-codex-remote-for-engineering) — June 23, 2026; Codex branch and worktree selection.
- [Martin Fowler — Semantic Conflict](https://www.martinfowler.com/bliki/SemanticConflict.html) — August 4, 2011.
- [Martin Fowler — Continuous Integration](https://www.martinfowler.com/articles/continuousIntegration.html) — frequent mainline integration and behavioral conflicts.
- [GitHub — Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue?apiVersion=2022-11-28) — candidate construction, checks and failure handling.
- [GitHub — Merging a pull request with a merge queue](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request-with-a-merge-queue) — availability and operation.
- [GitHub — Troubleshooting required status checks](https://docs.github.com/en/enterprise-cloud%40latest/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks) — merge_group event.
- [GitHub — Merging stacked pull requests](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-stacked-pull-requests) — further reading for dependent PRs.
- [Anthropic — Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler) — February 5, 2026.
- [Anthropic — Redesigning source control at Anthropic](https://www.anthropic.com/research/redesigning-source-control) — October 13, 2026, updated October 15.
