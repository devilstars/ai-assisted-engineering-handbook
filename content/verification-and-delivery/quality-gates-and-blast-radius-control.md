---
title: "Quality Gates and Blast-Radius Control"
tags:
  - ai-engineering
  - agent-teams
  - quality-gates
  - blast-radius
  - verification
  - software-delivery
last_verified: 2026-12-08
---

# Quality Gates and Blast-Radius Control

[Learning roadmap](../../ROADMAP.md)

A **quality gate** is an enforced condition that must be satisfied before an engineering artifact or action can progress to the next stage. **Blast-radius control** limits the resources, users, and parts of a system that can be affected by a mistake.

These mechanisms complement each other. Quality gates reduce the chance that a defective change advances; blast-radius control reduces the consequences when prevention fails. Both are particularly important when several AI coding agents work concurrently: generating changes becomes cheaper, but coordinating, validating, integrating and recovering from those changes remains engineering work.

The goal is not to find a model that never makes mistakes. It is to design a process in which an agent can make a mistake without threatening the entire system.

These are established engineering ideas applied to agentic development, not a standardized new AI methodology.

## A concrete multi-agent example

Imagine a Symfony API, a TypeScript SDK, a Nuxt frontend and a shared component library in a monorepo. The feature is displaying user weight in metric and imperial units.

Three agents work on the feature:

- Backend agent: persistence and API.
- SDK agent: client contracts and unit conversion.
- Frontend agent: presentation and input.

### Without gates or meaningful boundaries

The backend agent changes the existing response format. The SDK agent assumes a different response structure. The frontend agent modifies a shared number input to support fractional values.

Each implementation may look reasonable in isolation, and each agent may write passing tests that reflect its own interpretation. The integrated result can still display incorrect values or introduce regressions in unrelated forms.

The issue is not merely the quality of the individual models. It is the absence of an agreed contract and reliable integration control.

### With gates and boundaries

Agree on a small set of invariants before implementation:

- The stored base unit is kilograms.
- Changing the display unit does not change the stored physical quantity.
- Existing API consumers remain compatible.
- Shared UI component contracts do not change without separate agreement.

Give each agent its own working tree and clearly defined ownership. Use the approved contract as a common reference.

| Responsibility | Boundary | Verification |
|---|---|---|
| Backend | Metrics module | API compatibility and integration tests |
| SDK | SDK package | Type checking, known conversion cases and contract tests |
| Frontend | Feature-specific UI | Component and end-to-end tests |
| Integration | Protected main branch | Required CI and review of combined behavior |
| Release | Limited exposure | Runtime metrics and controlled rollout |

```mermaid
flowchart TD
    S[Approved specification] --> A[Backend worktree]
    S --> B[SDK worktree]
    S --> C[Frontend worktree]
    A --> G[Integration gate]
    B --> G
    C --> G
    G -->|Pass| M[Merge]
    G -->|Fail| R[Repair]
    M --> D[Controlled rollout]
```

The result is not guaranteed to be correct. However, failures become easier to discover, attribute, contain and reverse. The developer manages the environment in which agents operate instead of monitoring every action.

This is an illustrative scenario, not an experiment performed on a real project.

## A test is not necessarily a quality gate

A test produces evidence. A quality gate uses evidence to enforce a decision.

Consider this instruction in AGENTS.md:

```markdown
Always run tests before completing a task.
```

This is useful guidance, but the agent can forget, choose an incomplete test suite, misinterpret failures or change assertions to accept incorrect behavior.

A real gate exists when a failed check prevents the next state transition. For example, PHPUnit detects a regression; a required GitHub CI check prevents merging the affected pull request.

| Concept | Purpose |
|---|---|
| Test | Checks behavior |
| Quality signal | Provides information about quality |
| Quality gate | Prevents progression if defined conditions are not satisfied |
| Guardrail | Restricts possible actions |
| Human approval | Requires a decision from an authorized person |

The distinction is about enforcement, not about whether the mechanism is implemented using AI. An automated test can be a gate if its result is enforced. A human or AI review is only advisory if nothing depends on its outcome.

GitHub provides established enforcement mechanisms through [protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches), including required checks and reviews.

### Designing a gate

A useful gate definition answers five questions:

1. **Condition:** What must be true?
2. **Evidence:** What demonstrates that it is true?
3. **Enforcement:** What prevents progression otherwise?
4. **Failure handling:** Does the work return for repair, stop, or escalate?
5. **Authority:** Who may accept an exception?

For example:

```yaml
# Illustrative policy, not executable GitHub Actions configuration.
gate: api-compatibility

condition:
  - No unapproved breaking API changes
  - Existing consumers remain compatible

evidence:
  - OpenAPI compatibility check
  - Integration tests

enforcement: required-ci-check
on_failure: block-merge
exception_authority: api-owner
```

A gate must require evidence, not merely an agent's assertion that it has completed the work. The evidence should correspond to the actual revision being considered.

## Gates at different stages

There is no need to wait until the end of implementation to discover that work cannot proceed. A practical model distinguishes four levels.

| Gate | Question | Example evidence |
|---|---|---|
| Planning | Are we solving the right problem within acceptable boundaries? | Approved requirements, contracts, scope and invariants |
| Task completion | Did the agent implement its assigned work correctly? | Acceptance checks, tests and actual execution results |
| Integration | Does the work function together with the rest of the system? | Compatibility checks, integration tests, review |
| Release | Is it acceptable to expose the change to users or increase exposure? | Staging verification, runtime metrics and recovery readiness |

The levels are not interchangeable. Passing unit tests is insufficient to establish integration compatibility. Passing CI does not establish that a deployment will be safe on real data.

A failed gate should return actionable feedback to the appropriate agent. Repeated failures or the need to change an approved contract are reasons to escalate rather than silently relax the condition.

### Claude Code lifecycle hooks

The [Claude Code Agent Teams documentation](https://code.claude.com/docs/en/agent-teams), inspected on 2026-12-08, describes hooks for agent-team task lifecycle events:

| Hook | Event | Effect of exit code 2 |
|---|---|---|
| `TaskCreated` | A task is being created | Prevents creation and supplies feedback |
| `TaskCompleted` | A task is being marked complete | Prevents completion and supplies feedback |
| `TeammateIdle` | A teammate is about to become idle | Supplies feedback and keeps the teammate working |

Agent Teams were documented as experimental and disabled by default at the time of inspection. These are agent workflow controls, not substitutes for independent repository or deployment protections.

A sensible completion hook could run a short deterministic acceptance check and return its failure details to the agent. A long integration suite is usually better placed in CI.

```mermaid
flowchart TD
    A[Implement task] --> B[Request completion]
    B --> C{Gate passes?}
    C -->|Yes| D[Task complete]
    C -->|No| E[Actionable feedback]
    E --> A
```

Avoid treating hook completion as a proof of correctness. The hook only enforces the conditions actually implemented, and its implementation and configuration must themselves be trusted.

### Integration and concurrent changes

Consider two individually green pull requests that change different parts of a shared contract. Each can pass against the same older base while their combination fails.

GitHub's strict required checks and merge queues address this integration problem by checking changes against the current target state or the proposed queued combination. The [required-check troubleshooting documentation](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks) also explains that GitHub Actions workflows used by a merge queue must respond to the merge_group event.

A merge queue is useful when many agents or developers create concurrent pull requests. It may be excessive for a low-volume repository with few simultaneous changes.

Be careful with CI configuration: skipped jobs can satisfy required status checks in some circumstances, status checks may be accepted from unexpected origins, and branch protection can permit authorized bypasses. Inspect the actual enforcement settings, not merely the presence of a green badge.

## Blast radius is not the size of the diff

Blast radius describes the potential scope of harm.

| Change | Typical potential impact |
|---|---|
| Feature-specific CSS correction | Local |
| Shared BaseInput behavior | Multiple features and applications |
| SDK or public API change | Multiple consumers |
| Authorization middleware | Many users or tenants |
| Destructive production migration | Potentially irreversible data loss |

A one-line change can be far more dangerous than a large isolated feature. Dependencies, privileges, shared state, reversibility and the sensitivity of affected data matter more than the number of changed lines.

Consider these dimensions:

| Dimension | Question |
|---|---|
| Code | Which modules and contracts can be changed? |
| Filesystem | Which files can be read or written? |
| Git | Which branches and repositories can be modified? |
| Dependencies | Which consumers depend on the affected code? |
| Data | Which databases, records and secrets are accessible? |
| Infrastructure | Which external resources can be changed? |
| Production | Which users can be affected? |
| Cost | How much compute, money or time can be consumed? |

Ten agents in ten independent worktrees with credentials to the same production database have not achieved meaningful data isolation.

## Scope, isolation and permissions

These are separate mechanisms, and all three matter.

### Scope: what the agent is assigned to do

A task should state the intended boundary without dictating every implementation detail.

```markdown
Implement metric conversion in the SDK.

Do not modify the backend API or shared UI components.
If implementation requires changes outside the SDK,
report the dependency instead of implementing it.
```

Scope is a logical boundary. An instruction guides the agent, but does not technically prevent it from stepping outside the boundary.

### Isolation: where the work takes place

Separate Git worktrees give agents independent working directories, reducing accidental interference with each other's uncommitted changes.

[Codex managed worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees) provide this separation for local desktop sessions. The documented managed worktree can start in detached HEAD state; it should not automatically be assumed to be a separate branch. Git worktrees also share underlying repository information.

A worktree is **not a security sandbox**. It does not by itself block neighboring directories, network access, shared databases or external service calls. Worktree isolation also does not prevent incompatible changes from conflicting during integration.

For parallel agents that use a database or run local services, separate test databases, service ports or disposable environments may be necessary. Use separate credentials where isolation requires them.

### Permissions: what the agent can actually do

A reviewer may need read-only access. An implementation agent needs write access to its workspace. Neither normally needs production credentials. Deployment can be performed by a separately controlled CI workflow.

[Codex approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) distinguishes sandbox boundaries from approval policies: the former restrict resource access; the latter determine when actions require additional authorization. Use these controls according to the installed tool version and workspace policies.

| Mechanism | Provides | Does not provide |
|---|---|---|
| Scope | Focus and clear ownership | Mandatory enforcement |
| Worktree | Separate working files | Security or service isolation |
| Permissions | Enforced access restrictions | Correct implementation |
| CI gate | Controlled integration | Complete correctness or production safety |

The practical objective is least privilege: grant the access required for the task, rather than all the access the human developer possesses.

## Production containment

Even after a successful merge, defects may appear only on real data or under actual traffic.

In a **canary deployment**, a release is initially exposed to a limited production population and compared with a stable version. Decisions about continuing or stopping the rollout depend on observations. This is an established release technique described in Google's [Canarying Releases](https://sre.google/workbook/canarying-releases/) (2018).

Suppose 100 users are eligible for a feature. A full rollout exposes all 100 to a defective version. A 5% canary initially exposes five. If failures are local to those requests, the exposure is much smaller.

However, a 5% rollout does not guarantee a maximum of 5% harm. The canary can corrupt a database shared by all users, exhaust a shared service, or produce irreversible external side effects. Rollback of code also does not automatically undo data mutations.

Choose meaningful signals, such as error rates, latency and domain-specific correctness indicators, and define when rollout should pause. In addition to feature flags and progressive exposure, consider reversible migrations, data recovery plans and isolated resources where the risk requires them.

AWS's [cell design guidance](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/cell-design.html) illustrates stronger fault containment: independent units with minimal shared state or dependencies. Its [discussion of when to use cells](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/when-to-use-a-cell-based-architecture.html) explains the additional implementation and operating costs.

Do not introduce cell-based infrastructure merely because coding agents are used. For many ordinary Symfony/Nuxt applications, feature flags, small changes, isolated test environments, appropriate credentials and reversible releases provide a more proportionate starting point.

## Scaling risk and verification debt

Suppose each agent independently has a hypothetical 5% probability of making a significant error in one task. With n independent tasks and equal per-task probability p:

$$
P(\text{at least one error}) = 1-(1-p)^n
$$

| Tasks | Probability of at least one error |
|---:|---:|
| 1 | 5.0% |
| 5 | 22.6% |
| 10 | 40.1% |
| 20 | 64.2% |
| 50 | 92.3% |

This is a mathematical illustration, not observed Codex or Claude Code reliability. It assumes a constant error probability and independence, and says nothing about how many errors would reach production.

Real agent failures are often correlated. Multiple agents may misunderstand the same specification, share an incorrect assumption, or rely on the same weak test oracle. Adding another reviewer using an AI model does not establish independent verification by itself.

Use multiple evidence sources:

- An approved specification and examples with independently known answers.
- Deterministic tests, contract checks and static analysis.
- Review with a different perspective from the implementation.
- Integrated system behavior and runtime observations.

Avoid letting the implementation agent redefine the acceptance criteria or weaken a failed check merely to achieve a green result. A legitimate test correction is possible, but it should be justified and reviewed separately when it affects the verification boundary.

This connects to verification debt: more rapid generation can accumulate work that has not been adequately checked. Gates prevent unchecked work progressing across key boundaries. Containment reduces the impact of defects that escape those boundaries.

## Risk-based control rather than bureaucracy

Not every change warrants the same ceremony.

| Risk | Example | Suggested controls |
|---|---|---|
| Low | Local CSS or wording | Proportionate lint/build and diff review |
| Medium | Isolated new behavior | Relevant tests, CI and ordinary review |
| High | Shared UI, SDK, API contracts | Compatibility and integration tests; owner review |
| Critical | Authorization, destructive migrations, production infrastructure | Explicit authorization, independent verification and recovery plan |

This is a recommended classification, not a universal standard. A small change to wording in a regulated product could be high-risk; context decides.

Excessive gates create bottlenecks and encourage superficial approvals or bypasses. An hour-long suite for every trivial edit or a mandatory team of reviewers for a simple bug can cost more than it protects.

Prefer fast checks close to the agent feedback loop and more expensive checks at appropriate integration boundaries. Use sequential implementation instead of parallel agents when the work is tightly coupled or the contract is not stable. More autonomy should be earned through reliable feedback and containment, not granted because a model is impressive.

Human owners should decide important product invariants, compatible contract changes, acceptable risk and exception policies. Agents can carry out routine checks, implement within constraints, investigate failures and prepare evidence. Human review should be concentrated where judgment and authorization matter, not used as a substitute for automated repeatable checks.

## Practical starting point

For a small team incorporating Codex and Claude Code into its workflow:

1. Give concurrent implementation agents separate working trees.
2. Define ownership and scope; require escalation when shared contracts must change.
3. Apply stronger checks to shared components, SDKs, API contracts, authorization and persistence.
4. Protect main with required CI and reviews; evaluate combined changes when concurrency warrants it.
5. Keep production credentials and deployment authority separate from ordinary coding sessions.

An example repository instruction:

```markdown
## Change boundaries and verification

Keep changes within the assigned scope.

If implementation requires modifying a public API,
shared component contract, authorization rule,
or database schema outside the agreed scope,
stop and explain the dependency.

Do not weaken existing tests or CI requirements
to make a change pass.

Before reporting completion, provide:
- Verification commands actually executed.
- Their results.
- Unverified acceptance criteria.
- Compatibility risks.
- Changes outside the original scope, if any.

Do not access production systems or credentials.
```

This is guidance, not an enforcement mechanism. Pair important boundaries with sandbox permissions, infrastructure access controls and protected repository settings.

A small optional experiment is to pick one existing shared-component or API change and identify its maximum plausible impact, necessary verification evidence, enforcement point and recovery path. Compare it with a local styling fix. You do not need a special training repository or custom orchestration system.

## The core mental model

Three questions guide scalable agent-assisted engineering:

- How do we help the agent make the right change? Specifications, context, steering and clear ownership.
- How do we detect an incorrect result? Reliable evidence and enforced quality gates.
- How do we limit harm if verification misses a defect? Scope, least privilege, isolation and controlled rollout.

Scaling becomes manageable when safety no longer depends exclusively on the correctness of every individual agent decision.

## Sources and further reading

All evolving documentation below was checked during the session on 2026-12-08. No specific installed tool version was tested, and no practical experiment was executed.

- Google SRE, [The Site Reliability Workbook: Canarying Releases](https://sre.google/workbook/canarying-releases/) (2018). Release containment, monitoring and error budgets.
- AWS Well-Architected, [Reducing the Scope of Impact with Cell-Based Architecture](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/). Fault isolation and architectural trade-offs.
- GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). Required reviews, status checks, bypass settings and merge queues.
- GitHub Docs, [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks). Revision-specific checks, skipped workflows and merge queue triggers.
- Anthropic, [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams). Agent-team lifecycle events and enforcement hooks; experimental feature at verification date.
- OpenAI, [Agent approvals and security](https://learn.chatgpt.com/docs/agent-approvals-security) and [Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees). Permissions and local working-directory isolation.

These sources establish individual mechanisms, not a universal optimal agent-team workflow. The four-stage gate model, risk tiers and combined recommendations are an engineering synthesis.
