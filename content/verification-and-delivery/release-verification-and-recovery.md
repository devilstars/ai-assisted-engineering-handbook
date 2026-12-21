---
title: "Release, verification and recovery"
tags:
  - ai-engineering
  - release-engineering
  - verification
  - deployment
  - recovery
last_verified: 2026-11-30
---

# Release, verification and recovery

[Learning roadmap](../../ROADMAP.md)

Release, verification and recovery is the process of delivering a change to a running system, establishing that it works as intended, and restoring acceptable operation if something goes wrong. It matters in AI-assisted engineering because an agent can produce correct code, pass every test and create a mergeable pull request without establishing that the change is safe to deploy.

The central distinction is between **the correctness of the new state and the safety of the transition to that state**. Production is not a clean checkout of a repository. It contains running processes, previously deployed clients, persistent data, queued messages, configuration and external dependencies. These do not necessarily change together.

Release engineering is an established discipline, not an AI-specific technique. [Google SRE: Release Engineering](https://sre.google/sre-book/release-engineering/) describes the engineering work involved in building and delivering software. Coding agents increase the speed at which changes can be prepared, but they do not remove the need to manage their operational consequences.

## From a completed implementation to a verified release

Consider an illustrative Content Library feature spanning a Symfony API, a TypeScript SDK and a Nuxt frontend. An agent implements the endpoints, database changes, SDK methods, components and tests. The pull request passes review and is merged.

Suppose the agent also replaces an API response field named `imageUrl` with `thumbnailUrl`. The new frontend and backend agree on the new contract, so integration and end-to-end tests pass.

| Combination | Result |
|---|---|
| Frontend v1 + backend v1 | Works: both use `imageUrl` |
| Frontend v2 + backend v2 | Works: both use `thumbnailUrl` |
| Frontend v1 + backend v2 | Breaks: the expected `imageUrl` is missing |
| Frontend v2 + backend v1 | May break: `thumbnailUrl` is missing |

A user with an older browser bundle can therefore lose access to images after a successful backend deployment. Independently deployed mobile apps make this kind of compatibility problem particularly important.

The solution is not necessarily more tests of the final version. It is to preserve the existing contract during the transition, test the relevant version combinations and explicitly determine when the old contract can be removed. For example, a transitional API response could expose both fields while clients migrate. The two fields must retain consistent meaning; simply duplicating them is not sufficient if their semantics differ.

The same reasoning applies to monorepos: a coordinated source change does not guarantee a coordinated production deployment. Shared libraries, SDKs, workers and applications can still have different release lifecycles.

[AWS: Ensuring rollback safety during deployments](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/) (2019) explains why individually working versions can fail during upgrades and downgrades.

A useful lifecycle model is:

```text
Implementation
    -> Pre-release verification
    -> Deployment / release
    -> Production verification
         -> Continue or declare success
         -> Stop rollout, recover and verify again
```

A merged PR, a successful deployment and a verified user-facing release are different milestones.

## Build, deployment, release and rollout

These terms are not used identically by every organization. The following distinction is useful for reasoning about risk.

| Term | Meaning | Example |
|---|---|---|
| Build | Produce an executable or distributable artifact | Docker image, Nuxt bundle |
| Deployment | Install or run a version in an environment | Update API containers |
| Release | Make functionality available to its intended users | Enable Content Library |
| Rollout | Spread a change across instances or users | Gradually increase exposure |
| Verification | Collect evidence that specific expectations hold | Smoke tests and production metrics |
| Recovery | Restore acceptable system behavior | Disable a feature, roll back or repair data |

In a package publishing workflow, release may instead mean publishing a version. Agree on terminology within the team rather than treating these definitions as universal.

### Separate deployment from feature exposure

A feature flag can allow a new feature to be present in production without being available to users. For example, version 2.4.0 includes Content Library, but `content_library_enabled` is initially false. The team can deploy the version, check existing behavior and enable the feature later without rebuilding the application.

This separates the risk of deploying new code from the risk of exposing new functionality. If the problem is isolated to the feature, turning it off may be the quickest recovery option.

A flag is not a general rollback mechanism. It does not undo database migrations, messages already sent, data already modified or changes to shared infrastructure. Disabled features may still affect application initialization, dependencies or shared paths. A frontend visibility flag is also not an authorization control; access restrictions must be enforced by the backend where appropriate.

### Build once, deploy many

Where the architecture permits it, build an artifact once and promote that exact artifact through testing, staging and production. Identify it using an immutable version or digest.

```text
Artifact A
    -> Test environment: A
    -> Staging: A
    -> Production: A
```

Building from the same Git commit three times does not necessarily produce the same artifact. Dependencies, tooling and build-time configuration can differ. Promoting one artifact reduces this source of uncertainty, although it does not make the environments themselves identical.

The [AWS Deployment Pipeline Reference Architecture](https://aws-samples.github.io/aws-deployment-pipeline-reference-architecture/application-pipeline/) describes a pipeline that builds artifacts and tests deployments; [Google SRE: Release Engineering](https://sre.google/sre-book/release-engineering/) discusses packaging and release identification.

For Nuxt, some configuration may be embedded in the client bundle at build time. Runtime configuration can help where supported, but do not assume that every static frontend can use the same artifact in every environment. If separate builds are necessary, verify and identify the actual production artifact rather than treating a staging build as identical.

## Verification: evidence rather than confidence

Verification means establishing that a specific claim about the system is true. Passing tests is valuable evidence, but the scope of the evidence matters.

| Verification layer | Question answered |
|---|---|
| Unit tests | Does the isolated logic behave correctly? |
| Integration tests | Do connected components interact as expected? |
| End-to-end tests | Does the workflow work in the tested environment? |
| Compatibility tests | Can relevant old and new versions coexist? |
| Deployment verification | Is the intended version actually running? |
| Production verification | Is the live system behaving acceptably after the change? |

Suppose an agent reports: “All 142 tests passed. The feature is ready for production.” The test count is an illustrative example, not an executed result. The first sentence could be backed by a test report; the second requires a broader judgment. Tests may not cover deployed clients, production permissions, configuration, migration behavior or recovery.

Ask the agent to distinguish observed results from conclusions and unverified assumptions. A useful handoff identifies what was run, the result, the environment, relevant evidence and what could not be checked. A test that was not run is not a passing test.

### Before deployment

For a runtime change, consider the affected consumers, schema and message compatibility, deployment order, required configuration, artifact identity and recovery options. Turn critical checks into CI gates where possible, rather than relying on a model to remember them.

### After deployment

Deployment success is not proof that the feature works. A healthy container can still return incorrect data. A quiet error log can hide a broken workflow that returns HTTP 200 with the wrong response.

For the Content Library example, relevant checks might include the deployed version, API response compatibility, authorized access, the ability to load content in a representative client, and changes in request failures or latency. Use safe test accounts and approved non-destructive checks. Define what counts as a failure before deployment, not after observing ambiguous results.

Production monitoring and selection of detailed thresholds were identified as a follow-up topic in the learning session, not explored in depth. There is no universal observation period or error-rate threshold that establishes success for every application.

## Limit exposure with progressive delivery

Progressive delivery reduces how much of the system is exposed before a change has been evaluated. The main approaches serve different purposes:

| Approach | Mechanism | Limitation |
|---|---|---|
| Rolling deployment | Replace instances in batches | Old and new versions may coexist |
| Canary | Expose a limited portion to the new version and evaluate it | Needs meaningful signals and representative traffic |
| Blue-green | Prepare a second environment, then switch traffic | Shared data and side effects can still prevent safe rollback |
| Feature flag | Control access to a particular feature independently of deployment | Does not isolate every code path or reverse persistent effects |

[Google SRE Workbook: Canarying Releases](https://sre.google/workbook/canarying-releases/) (2018) describes canarying as limited production exposure followed by evaluation to decide whether rollout should proceed. A canary is more than deploying to a small number of instances: the evaluation is essential.

These techniques may be combined. A rolling deployment can include a canary stage, and feature flags can control exposure within either deployment strategy. The choice should depend on the application, traffic, failure impact and operational cost. These are overview distinctions; the session did not design or execute a progressive delivery pipeline.

## Recovery must be designed before release

A rollback is only safe if the previous version can operate with the state left behind by the new version. Consider this illustrative migration:

```sql
ALTER TABLE content DROP COLUMN image_url;
```

The new application uses `thumbnail_url`. Tests pass and deployment succeeds. A critical bug appears ten minutes later, so the team restores the previous Docker image. But the old application still needs `image_url`, which no longer exists. The application rollback fails.

The issue is not that rolling back is difficult mechanically. The issue is that the old application is incompatible with the new persistent state.

### Different types of recovery

| Action | What it restores or changes |
|---|---|
| Git revert | Source changes through a new commit |
| Application rollback | A previously deployed executable version |
| Configuration rollback | Previous configuration values |
| Feature disable | Exposure or execution of a feature |
| Roll-forward | A new version that fixes the problem |
| Data recovery | Correctness or availability of affected data |

A Git revert does not automatically restore the running application or database. A database backup does not automatically make restoring data safe: subsequent valid writes may be lost or need reconciliation. External side effects, such as emails already sent, may be impossible to undo.

Choose the recovery action based on the failure and current state. Rolling forward can be safer than rollback after an incompatible state change, but it depends on being able to produce and verify a fix promptly. Disabling a feature can stabilize the system while a permanent fix is prepared. In every case, verify the recovery itself.

## Expand and contract: preserve compatibility during migration

Instead of deleting the old column in the same release that introduces its replacement, separate the transition into compatible stages.

| Stage | Action |
|---|---|
| Expand | Add `thumbnail_url` while retaining `image_url` |
| Transition | Backfill existing records and maintain compatible reads and writes |
| Switch | Move consumers to the new representation and verify the result |
| Contract | Remove the old representation only when no supported consumers or rollback targets require it |

Backfilling means populating the new representation from existing data. During the transition, decide which field is authoritative and how concurrent updates stay consistent. Dual writes, if used, introduce their own failure and synchronization risks. Do not assume that adding a column alone guarantees a safe migration.

AWS's [rollback safety article](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/) illustrates a related two-phase technique, Prepare and Activate, using a change in stored serialization format. First, readers learn to understand both formats while writers retain the original format. Only after the preparation has reached all relevant readers do writers switch. The safe rollback target after activation is the prepared version, not necessarily the original one.

The transferable rule is to make readers compatible before writers produce a representation those readers cannot handle. It applies to SQS messages, API contracts and stored data as well as database schemas. Test both the upgrade and the downgrade path when compatibility is critical. Cleanup should wait until the relevant rollback window and consumer migration are complete.

Multi-stage migrations have a cost: temporary compatibility code, coordination and cleanup. They are worthwhile for persistent or distributed changes that cannot safely switch atomically, but unnecessary for many isolated internal refactorings.

## Working with coding agents

A coding agent often sees a coherent repository snapshot. Production has multiple versions, asynchronous work and external state that the agent may not know about. Its ability to edit the whole monorepo can make it especially easy to introduce a breaking change that looks consistent locally.

The goal is not to prescribe every class or filename. Give the agent the operational requirements, the relevant boundaries and the evidence expected from its work.

### Before: implementation-focused instruction

```text
Implement the Content Library module according to the specification.
Update the API, SDK and frontend.
Add tests and ensure they pass.
```

This is reasonable for implementation, but leaves release safety implicit.

### After: include operational requirements

```text
Implement the Content Library module according to the specification.

Preserve compatibility with existing API consumers.
Identify deployment ordering requirements, database migration risks
and changes that would make rollback unsafe.
Add tests for relevant compatibility scenarios.
Provide a release verification and recovery plan.
Report any checks that could not be performed.

Do not deploy to production or modify remote data.
```

The second instruction gives the agent room to choose a design while requiring it to account for the transition. If it cannot determine which client versions are deployed or what recovery facilities exist, it should identify that missing information rather than assume everything upgrades together.

### Persistent project instructions

For recurring work, put the relevant policy into the project's agent instructions, such as `AGENTS.md` for Codex or `CLAUDE.md` for Claude Code. A possible excerpt is:

```markdown
## Release safety

For changes affecting runtime behavior:

- Preserve compatibility with deployed consumers.
- Identify deployment ordering constraints.
- Identify irreversible operations and side effects.
- Assess whether rollback remains safe.
- Describe relevant post-deployment checks.
- Report checks that could not be performed.

Do not execute production deployments, production migrations
or remote data modifications without explicit authorization.
```

This is guidance, not a security boundary. Enforce critical restrictions through permissions, credentials, protected environments and CI/CD policy.

### Permissions and checkpoints are not recovery mechanisms

[Codex agent approvals and security documentation](https://learn.chatgpt.com/docs/agent-approvals-security) describes sandbox restrictions and approval policies that control agent actions. These can limit filesystem changes, network access and command execution, depending on configuration.

[How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) distinguishes permission controls from checkpoints that capture supported file edits. Its documentation explicitly excludes remote systems such as databases, APIs and deployments from checkpoint recovery.

Both documentation pages were rechecked on 2026-11-30. Exact modes and defaults can change between releases and environments, so the stable lesson is not to rely on a particular default permission mode. An agent that can rewind local edits cannot necessarily undo a production command. Avoid giving it production write credentials merely because local file recovery is available.

### Divide responsibilities by mechanism

| Responsibility | Recommended owner |
|---|---|
| Analyze changes, dependencies and release risks | Agent with engineering review |
| Prepare compatibility tests and a recovery proposal | Agent with review as appropriate |
| Execute mandatory repeatable checks | CI/CD |
| Deploy approved artifacts | Authorized deployment pipeline |
| Collect operational signals | Monitoring and automated checks |
| Interpret unexpected evidence | Engineer, optionally assisted by an agent |
| Execute predefined recovery rules | Authorized automation |
| Determine acceptable risk and handle exceptions | Engineering team |

This is a recommended division, not a rule that every deployment requires a human click. A team can authorize continuous delivery and automatic recovery through established policy. The important boundary is that an agent should not grant itself additional authority or silently redefine the release criteria.

## A risk-based definition of done

Not every pull request needs a formal release document. A Storybook typo does not require a database recovery plan. A change to authentication middleware, a shared API contract, persistent schema or queue message format deserves considerably more attention.

For a meaningful runtime change, review the following questions before considering the release ready:

- Which users, processes, clients and stored representations are affected?
- Can the old and new versions coexist during rollout and recovery?
- Are migrations, configuration changes and deployment order understood?
- Which artifact and environment were actually verified?
- What production evidence will establish success, and what will stop the rollout?
- What is the safe recovery target, and which effects cannot be reversed?
- Which checks remain unperformed, and who has authority to proceed?

The answers can be a few sentences in a PR for a moderate change or a dedicated runbook for a high-risk deployment. Prefer existing CI checks and operational procedures over new manual paperwork. A runbook is a documented operational procedure that helps an authorized operator carry out verification or recovery consistently.

The most important transferable lesson is to evaluate the transition, not just the final diff. Ask agents to prepare evidence and identify operational risk, use deterministic controls to enforce known requirements, and keep recovery possible before exposing a change to production.

## Sources / Further reading

The following public sources were rechecked on 2026-11-30. The examples in this note are illustrative; no application, deployment, migration or recovery experiment was executed during the session.

- Google, [Site Reliability Engineering — Release Engineering](https://sre.google/sre-book/release-engineering/) (2016). Release processes, packaging, testing and automation.
- Google, [The Site Reliability Workbook — Canarying Releases](https://sre.google/workbook/canarying-releases/) (2018). Limited rollout, evaluation and production signals.
- Sandeep Pokkunuri, AWS, [Ensuring rollback safety during deployments](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/) (5 December 2019). Version transitions, prepare/activate phases and rollback safety.
- AWS, [Deployment Pipeline Reference Architecture — Application Pipeline](https://aws-samples.github.io/aws-deployment-pipeline-reference-architecture/application-pipeline/) (living documentation, checked 2026-11-30).
- OpenAI, [Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security) (living documentation, checked 2026-11-30).
- Anthropic, [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) (living documentation, checked 2026-11-30).

Scope: the session established the release lifecycle, verification layers, compatibility, rollback planning and agent responsibilities. Detailed monitoring thresholds, incident response, disaster recovery and rollout infrastructure were not studied in depth. The note uses independently documented engineering concepts.
