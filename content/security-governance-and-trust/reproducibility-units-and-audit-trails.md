---
title: "Reproducibility Units and Audit Trails"
tags:
  - ai-engineering
  - multi-agent
  - reproducibility
  - audit-trails
  - provenance
  - verification
last_verified: 2026-12-09
---

# Reproducibility Units and Audit Trails

[Learning roadmap](../../ROADMAP.md)

A **reproducibility unit** is a bounded piece of engineering work for which enough information is preserved to reconstruct its relevant starting state, repeat the necessary operations and independently verify its result.

An **audit trail** is a record of actions, decisions and state changes that lets someone establish what happened, who or what did it, when, and on what evidence.

Together, these practices make AI-assisted engineering less dependent on an agent's memory or a particular conversation. If a defect appears two weeks after a merge, an engineer should be able to investigate the change without asking the original agent to remember what it did.

This note uses a practical working definition, drawing on reproducible builds, software provenance, audit logging and distributed tracing. It is not a formal industry standard.

## Why ordinary Git history is not always enough

Imagine an illustrative Content Library feature in a monorepo. It adds a filter to a Symfony API, a TypeScript SDK and a Nuxt application. A backend agent implements the API, an SDK agent consumes the resulting contract, a frontend agent implements the UI, and a review agent assigns a risk score.

Without additional evidence, the final pull request might say:

- Implementation complete.
- CI passed.
- AI review: low risk.
- Merged.

A week later, someone discovers that the filter ignores a user's authorization restrictions. Git tells us what changed, but several questions remain:

- Which revision of the specification did the backend agent receive? Did it include the authorization requirement?
- Which OpenAPI contract did the SDK and frontend agents consume?
- Which exact code revision was tested?
- What instructions and policy did the reviewer use?
- Was the reviewed revision the one ultimately merged?
- Did the review identify an issue that was subsequently fixed, or did it miss the issue entirely?

With reproducibility units, each meaningful stage produces an identifiable result tied to its inputs and verification evidence. With an audit trail, the team can reconstruct the sequence of attempts, corrections, reviews and approvals.

This turns an investigation from a search for lost conversational context into a comparison of concrete engineering records.

## What should actually be reproducible?

Traditional reproducible builds have a strict meaning: independent builders using equivalent source, environment and build instructions should produce byte-identical specified artifacts. The [Reproducible Builds definition](https://reproducible-builds.org/docs/definition/) also emphasizes explicitly defining which environment attributes and output artifacts matter.

For an AI coding agent, replaying the same prompt against the same repository and model does not guarantee the same diff. Model generation, tool outputs, context construction, external services and execution order can affect the outcome.

Rather than requiring identical generation, distinguish four goals:

| Goal | Meaning |
|---|---|
| State reconstruction | Recover the code, requirements, dependencies and relevant environment used at the time. |
| Verification reproducibility | Repeat the relevant checks against the preserved result and examine their outcomes. |
| Behavioral reproducibility | Produce a functionally equivalent implementation satisfying the same specification. |
| Exact execution replay | Recreate the original sequence of agent actions and identical outputs. |

This is a practical classification, not a standardized taxonomy.

The first two goals are usually the most valuable for ordinary delivery. The third is useful when comparing models or alternative implementations, although passing the same finite test suite does not prove complete behavioral equivalence. The fourth is a substantially stronger requirement and is generally not guaranteed by saving a transcript or pinning a model name.

**Reproducing the verification of generated code does not require regenerating that code.** If Claude Code implemented a Symfony endpoint, the team can preserve the implementation, restore the relevant environment, rerun tests and independently inspect the business logic. Asking Claude to write exactly the same PHP again is unnecessary.

Even rerunning verification requires care: flaky tests, changing dependencies, time-sensitive fixtures or external API responses can produce different results.

## Anatomy of a reproducibility unit

Think of the unit as a package of engineering work represented by references, artifacts and evidence rather than necessarily a physical archive.

| Part | Typical contents |
|---|---|
| Identity | Task ID, unit ID, run or attempt ID, parent workflow ID. |
| Inputs | Base commit, specification revision, acceptance criteria, project instructions, upstream contracts. |
| Environment | Relevant runtime and dependency versions, lockfiles, container image digest, configuration and fixtures. |
| Execution | Agent and model identifiers where available, tool version, effective instructions, permissions and significant decisions. |
| Outputs | Result commit, patch, generated contract, build artifact or report. |
| Verification | Tested revision, commands and configuration, CI run and attempt IDs, exit status, reports and findings. |
| Limitations | Skipped checks, assumptions, unavailable dependencies and unresolved risks. |

The appropriate detail depends on what must be verified. For a documentation-only change, most of this is unnecessary. For a migration or authorization change, more environmental and verification details matter.

### An illustrative manifest

Suppose a backend agent works from a clean Git checkout containing the relevant specification and repository instructions. A small machine-readable record could look like this:

```yaml
unit_id: LIB-247-backend
run_id: run-003

inputs:
  base_commit: a82f9c1
  specification: specs/library-filter.md
  specification_revision: a82f9c1
  instructions_revision: a82f9c1

execution:
  agent: claude-code
  model: "<recorded-model-id>"
  environment: backend-test

outputs:
  commit: b91e2d4

verification:
  commit: b91e2d4
  ci_run_id: "183421"
  status: passed

limitations:
  - Performance testing was not performed.
```

All identifiers and results here are illustrative; no agent run or CI experiment was executed. This is not a Claude Code configuration format or a standard.

In production, use complete commit identifiers and resolve the environment label to a sufficiently stable definition, such as a versioned container configuration or image digest. The CI reference should identify the repository, workflow run and attempt when necessary. Capture any additional instructions not covered by the repository revision, and record actual tested state if it differs from the committed state.

A manifest does not need to duplicate Git-tracked documents. A durable reference to their precise versions is often better. However, a mutable branch name or issue URL alone is insufficient if the underlying content can change without retaining history.

This is the connection to Version Every Thing (VET):

- VET preserves versions of relevant artifacts.
- A reproducibility unit associates those versions with a particular piece of work.
- An audit trail records how the work progressed.

The manifest is an index to evidence, not proof by itself.

## Choosing the right unit boundary

A useful boundary is one at which a significant engineering result can be independently verified.

| Boundary | Useful for |
|---|---|
| Task or feature | Tracking work against requirements. |
| Agent run | Investigating one attempt or comparing models. |
| Pull request | Normal delivery and review. |
| Workflow stage | Backend, SDK, frontend, integration or review handoffs. |
| Release | Build and deployment provenance. |

For a multi-agent feature, units can be nested. A feature groups backend, SDK and frontend work; their outputs feed an integration unit, which feeds a review and merge decision.

For the Content Library example:

1. Backend unit produces an implementation and a versioned API contract.
2. SDK unit consumes that contract and produces updated SDK code.
3. Frontend unit consumes the relevant SDK revision.
4. Integration unit verifies the combined changes.
5. Review unit examines an explicitly identified integration revision and records findings.
6. Merge decision references the revision and the evidence required by policy.

Work can overlap where contracts permit it, but dependencies must be explicit. Passing separate backend and frontend tests does not establish that the components agree at runtime. Integration is itself a meaningful verification boundary.

Retries should normally have distinct run IDs while sharing the same logical unit ID. The unit identifies the work; the run identifies an attempt to perform it.

Treating every tool invocation or file edit as a separate unit usually introduces unnecessary overhead. That level of detail belongs in an execution trace when it is useful.

## Audit trails: preserving what happened

Where a unit manifest describes the relevant inputs and outputs, an audit trail records the sequence that produced them.

An illustrative record for the library feature:

| Time | Actor | Event | Evidence |
|---|---|---|---|
| 09:00 | Human | Specification approved | Revision 3 |
| 09:02 | Orchestrator | Backend run started | run-001; base a82f9c1 |
| 09:14 | CI | Integration test failed | Authorization violation report |
| 09:19 | Backend agent | Authorization logic corrected | Commit b91e2d4 |
| 09:22 | CI | Integration tests passed | Test report for b91e2d4 |
| 09:25 | Review agent | Review completed | Findings for b91e2d4 |
| 09:30 | Human | Merge approved | Approval and reviewed revision |

In a real system, records should contain timestamps, stable actor identities, event types, correlation IDs, affected revisions and references to evidence as appropriate. For parallel execution, timestamps alone do not establish causal order; parent run IDs and explicit dependency links help distinguish overlapping operations.

An audit trail is not an immutable record simply because it is called an audit trail. Important records should be protected from unauthorized modification and deletion. Corrections can be recorded as new events rather than silently overwriting history. Retention and access rules should reflect risk and confidentiality.

### Why failed attempts matter

Consider an AI review pipeline that assigns a risk score and decides whether a pull request is eligible for merge.

The first revision receives a high-risk score. After fixes, a second revision receives a low-risk score. If analytics retain only the final successful review, the feature looks safe from the start. The team loses evidence about the initial generation failure and the effectiveness of the review gate.

Preserving attempts makes it possible to distinguish:

- First-pass implementation quality.
- The defect detection and correction behavior of the review system.
- Repeated findings and unsuccessful fixes.
- Human overrides and changes in review policy.
- Defects discovered after merge.

A low risk score, even with excellent audit coverage, is not a measured probability of correctness unless the score has been validated and calibrated. Likewise, analyzing merged PRs alone can hide rejected work and cannot establish the review system's false-negative rate without independent defect evidence.

## Audit trail, logs, traces and provenance

These concepts overlap, but answer different questions.

| Mechanism | Main question |
|---|---|
| Operational logs | What events and errors did the system report? |
| Execution trace | How did the operations in a particular run relate to each other? |
| Audit trail | Which significant actions, decisions and approvals occurred, and who performed them? |
| Provenance | Which inputs, activities and actors produced this artifact? |
| Reproducibility unit | What must be preserved to reconstruct and verify this piece of work? |

The [W3C PROV Overview](https://www.w3.org/TR/prov-overview/) (30 April 2013) provides a general foundation for describing entities, activities and responsible actors involved in producing something. In agent engineering, an entity might be an OpenAPI contract, an activity an SDK generation run, and an actor the agent or service performing it.

[SLSA v1.2 Build Provenance](https://slsa.dev/spec/v1.2/build-provenance) provides a more specific model for software builds, including build parameters, resolved dependencies, builder identity, invocation details and output subjects. This is a useful design precedent for linking agent inputs, execution and outputs, but borrowing its structure does not make an agent workflow SLSA-compliant.

An attestation is a claim about an identified artifact, which can be cryptographically authenticated. [GitHub artifact attestations](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations) support build provenance for binaries and container images. They are relevant for higher-assurance delivery, not a substitute for testing the source code or evaluating the reviewer's findings.

A signed claim may still be incomplete or incorrect. Its value depends on the identity and trustworthiness of its producer, what it attests to and whether the consumer actually verifies it.

## Tooling: start with the existing engineering workflow

| Tool | Useful evidence |
|---|---|
| Git | Versioned code, policies, specifications and contracts. |
| GitHub pull requests | Reviews, discussion, revisions and merge decisions. |
| GitHub Actions | Test executions, workflow attempts and reports. |
| Codex | Structured events from agent runs. |
| Claude Code | Execution telemetry and recorded tool interactions, subject to settings. |
| OpenTelemetry | Correlation and export of telemetry from supported components. |
| Artifact storage | Retention of manifests, test reports and build artifacts. |

### Git and CI

GitHub documents that [workflow reruns](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs?tool=webui) reuse the triggering event's original commit SHA and ref. This is useful, but it does not freeze all external actions, dependency registries, runner images or service responses.

Record the revision actually checked out and tested, especially for PR merge commits or workflows that perform additional checkouts. A passing check against a previous revision should not silently authorize a new, unverified revision. Merge queues, rebases and squash merges may change commit identity; preserve the relationship between the tested candidate and the final delivered state and verify integration where necessary.

Keep evidence references accessible for the intended retention period. A CI link is not enough if its report expires or its repository is removed.

### Codex CLI

The [Codex CLI reference](https://developers.openai.com/codex/cli/reference/) inspected on 9 December 2026 documents the JSONL event stream for non-interactive execution:

```bash
codex exec --json \
  "Review the implementation against the specification" \
  > events.jsonl
```

This is an illustrative invocation, not an executed experiment. It captures the structured stdout stream, not necessarily every internal action or every input needed for replay. A real wrapper should also preserve the process exit status, required diagnostics, exact revision and relevant effective configuration. The command should run in an appropriately restricted environment.

For a new installation, check the installed CLI's help rather than relying on flags from a different version.

### Claude Code and agent tracing

The [Claude Code monitoring documentation](https://code.claude.com/docs/en/monitoring-usage), inspected on the same date, describes OpenTelemetry metrics, events and beta tracing, including tool decisions and requests. Detailed prompt and tool content logging is separately controlled by settings such as `OTEL_LOG_USER_PROMPTS`, `OTEL_LOG_TOOL_CONTENT` and `OTEL_LOG_TOOL_DETAILS`. Do not assume that default telemetry contains full prompts or tool results.

The [OpenAI Agents API tracing guide](https://developers.openai.com/api/docs/guides/agents-api/tracing) describes session and turn traces with model, tool and subagent spans. A span represents a recorded operation within a larger trace. This is an example of a managed tracing mechanism, not a claim that the Agents API and Codex CLI have identical tracing capabilities.

Tooling captures observable activity; it does not provide complete access to hidden model reasoning. An agent's explanation is a reported rationale, not necessarily a faithful account of every factor that influenced its generation.

## Applying the technique without overengineering

A reasonable starting point for an existing PR workflow is to preserve the requirement revision, code revision, CI evidence and review report, and associate them with the same task and candidate commit. Extend the record only when investigations expose missing information.

A natural project instruction for Codex or Claude Code could be:

```markdown
## Evidence and handoffs

Before implementation, identify the starting revision and the
specification and project instructions that apply to this task.

When handing off work, report the exact resulting revision,
the upstream contracts used or changed, and the verification
performed. Reference actual test reports where available.

Distinguish passed, failed, skipped and not-run checks.
Record unresolved assumptions and limitations explicitly.

Do not claim that a revision was tested or reviewed unless the
evidence applies to that revision. Do not copy secrets or
unnecessary sensitive data into reports.
```

This instruction is a useful reporting convention, not an enforcement mechanism. Critical data such as process exit status, tested commit, timestamps and CI artifacts should be captured by the runner or orchestrator rather than solely asserted by the agent. Humans decide which evidence is required for acceptance, who can approve exceptions and how much residual risk is acceptable.

For multi-agent work, the orchestrator can assign unit and run IDs and ensure handoffs reference immutable artifacts. An independent reviewer should receive the relevant specification and actual candidate revision, not just the implementation agent's summary.

### Failure modes and trade-offs

| Failure mode | Better approach |
|---|---|
| Saving only an agent's final answer | Preserve actual outputs and independent verification evidence. |
| Saving all transcripts but no version references | Capture stable identifiers and relevant inputs. |
| Using mutable branch names or issue links | Preserve the exact revision or a versioned snapshot. |
| Retaining only successful runs | Keep significant failures, retries and overrides. |
| Treating tests as proof of all requirements | Trace acceptance criteria to checks and acknowledge coverage gaps. |
| Assuming a signed manifest proves quality | Verify the issuer, artifact identity and scope of the claim separately. |
| Logging everything indefinitely | Minimize sensitive data, restrict access and set proportionate retention. |
| Requiring a manifest for every trivial action | Choose meaningful verification boundaries. |

More detail improves some investigations but increases storage, processing, privacy and maintenance costs. Full prompt and tool logs can contain credentials, private source code or sensitive records. They should not automatically be committed to Git or attached to broadly accessible PRs.

For a small low-risk change, normal Git and CI records may already provide enough evidence. For an authorization-sensitive change, a database migration, external side effect or high-impact release, stronger provenance and audit controls may be appropriate. Exact model replay is rarely necessary for normal delivery and may be impossible when the original model version or external state is unavailable.

An optional small exercise is to select an existing PR and ask whether another engineer could reconstruct the requirements and rerun its relevant checks without contacting the author or original agent. Note the first missing reference. That is a more useful starting point for improving reproducibility than building a general-purpose audit system up front.

## The essential distinction

| Property | Question |
|---|---|
| Auditability | Can we establish what happened? |
| Reproducibility | Can we reconstruct the relevant state and repeat verification? |
| Correctness | Does the actual result satisfy the requirements? |
| Integrity | Can we detect unauthorized alteration of the evidence? |

A reproducible implementation can contain a serious defect. A detailed audit trail can faithfully record a bad decision. A cryptographically signed artifact can contain vulnerable code.

The goal is not to make agents infallible. It is to preserve enough trustworthy evidence that their work can be inspected, challenged, verified and improved independently of the original session. This enables scaling agent teams without making the human engineer the only place where the history and rationale of the project are retained.

## Sources and further reading

The following public sources were inspected during the learning session on 9 December 2026. Examples and recommended unit boundaries are explanatory engineering designs, not empirical results.

- [Reproducible Builds — Definitions](https://reproducible-builds.org/docs/definition/) — strict definition and relevant inputs for reproducible artifacts.
- [W3C — PROV Overview](https://www.w3.org/TR/prov-overview/) — Working Group Note, 30 April 2013.
- [SLSA v1.2 — Build Provenance](https://slsa.dev/spec/v1.2/build-provenance) — approved specification for recording build provenance.
- [GitHub Docs — Using artifact attestations to establish provenance for builds](https://docs.github.com/en/actions/how-tos/secure-your-work/use-artifact-attestations/use-artifact-attestations) — build and artifact identity verification.
- [GitHub Docs — Re-running workflows and jobs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs?tool=webui) — workflow rerun semantics.
- [Claude Code — Monitoring](https://code.claude.com/docs/en/monitoring-usage) — OpenTelemetry telemetry and content controls.
- [Codex CLI — Reference](https://developers.openai.com/codex/cli/reference/) — machine-readable execution events.
- [OpenAI — Agents API Tracing](https://developers.openai.com/api/docs/guides/agents-api/tracing) — session, turn and span structure.

The more detailed design of tamper-resistant audit stores, retention policies and distributed trace correlation was identified as a possible follow-up topic rather than explored through a separate experiment in this session.
