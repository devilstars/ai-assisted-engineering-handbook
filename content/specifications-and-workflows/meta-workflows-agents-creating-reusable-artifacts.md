---
title: "Specification-based delivery — Meta-workflows: agents creating reusable artifacts"
tags:
  - ai-engineering
  - specification-based-delivery
  - meta-workflows
  - agent-skills
  - context-engineering
  - evaluation
last_verified: 2026-12-03
---

# Meta-workflows: agents creating reusable artifacts

[Learning roadmap](../../ROADMAP.md)

A **meta-workflow** is a process in which an AI agent helps create or improve the reusable engineering artifacts that guide future work, rather than only completing the immediate engineering task. Its value is that the effort spent correcting, guiding and reviewing an agent can become a lasting investment in the team's delivery process.

Imagine using Claude Code to implement a Symfony API endpoint. You explain how to agree on the API contract, enforce authorization, update OpenAPI, regenerate the TypeScript SDK and verify the Nuxt integration. The agent completes the feature, but the next session may require the same explanations. A meta-workflow turns the useful parts of that experience into reusable instructions, scripts, checks or templates that future agents can use.

The distinction is between improving the product and improving the process that produces the product.

```text
Delivery loop:
Specification → Implementation → Verification → Product change

Improvement loop:
Experience → Extraction → Generalization → Artifact
                                         ↓
                          Evaluation → Review → Reuse
                                         ↑        │
                                         └────────┘
```

These loops complement each other. A meta-workflow does not replace specification, implementation, testing or code review.

## Terminology and scope

Meta-workflow is used here as an umbrella term, not a standardized methodology with universally agreed stages. The approach below is an engineering synthesis based on independently documented mechanisms.

There are concrete implementations of the idea: Anthropic's Skill Creator creates and improves skills, Codex's Skill Creator helps author skills and supporting resources, and research systems such as AFlow automate the search for effective agent workflows. These are related approaches, not interchangeable implementations of a single standard.

## From completing a task to retaining engineering knowledge

Consider an illustrative monorepo containing a Symfony backend, a TypeScript SDK, a Nuxt frontend and a shared UI component library. An agent is asked to add a new API resource.

During implementation, the developer makes several corrections:

| Agent's initial action | Developer's correction |
|---|---|
| Implements the endpoint immediately | Agree on the API contract first. |
| Writes TypeScript interfaces manually | Use the existing SDK generation process. |
| Starts frontend integration immediately | Verify the relevant behavior with mocks where appropriate. |
| Writes only happy-path tests | Test access to resources owned by another user. |
| Reports completion after local tests | Verify compatibility across affected consumers. |

The final implementation may be correct. The corrections, however, reveal knowledge that was missing, overlooked or insufficiently enforced during execution.

There are three ways to handle this experience:

1. Do nothing. Future agents may repeat the mistakes, and the developer remains the external feedback mechanism.
2. Manually write or update reusable instructions. This works and is often appropriate for a small, well-understood change.
3. Delegate extraction and artifact authoring to an agent, then review and evaluate the proposed improvements.

The third approach is a meta-workflow. It does not have to be an autonomous system or a scheduled process. A deliberate request at the end of a useful coding session can be sufficient.

The key is not to preserve the entire conversation. Preserve the knowledge that will change future behavior for the better.

## Choose the artifact according to the kind of knowledge

An agent should not automatically put every lesson into `AGENTS.md`. Different kinds of knowledge belong in different mechanisms.

| Knowledge | Example | Appropriate artifact |
|---|---|---|
| Project invariants | Access to protected resources must be authorized. | Project rule, automated security check or regression test. |
| Procedural knowledge | Coordinate contract, backend, SDK and frontend changes. | Reusable skill or workflow. |
| Deterministic operations | Regenerate the SDK and detect contract drift. | Script, existing build command or CI check. |
| Output structure | A feature specification or release verification report. | Template. |
| Failure knowledge | Agents repeatedly overlook backward compatibility. | Regression test, agent eval or improvement to an existing skill. |
| Stable system facts | Which package owns the API contract. | Maintained project documentation. |
| Task-specific decisions | Field names chosen for this particular resource. | Feature specification or decision record; usually not a global instruction. |

These categories can overlap. A skill can reference documentation, invoke scripts and require tests. A project rule may express an invariant while a CI check enforces part of it. The distinction is about responsibility, not file extension.

A useful rule of thumb is to put deterministic work into executable mechanisms, contextual procedures into skills, persistent constraints into project rules, and measurable failure conditions into tests or evals. Avoid asking a model to repeatedly reason through an operation that reliable tooling can perform directly.

### Documentation, specifications, skills and meta-workflows

| Mechanism | Main question it answers |
|---|---|
| Documentation | How does the system work? |
| Specification | What behavior must be delivered? |
| Project rule | What constraints must always be respected? |
| Skill | How should this class of tasks be performed? |
| Script | How is this specific operation executed? |
| Eval | How do we assess the agent's behavior? |
| Meta-workflow | How do we create, evaluate and improve these reusable mechanisms? |

Documentation can also guide agents, so the boundary is not absolute. A meta-workflow is distinguished primarily by its purpose: improving future engineering execution.

## A practical two-pass meta-workflow

The following example is illustrative, not an executed experiment. It requires no additional infrastructure. Use it after an implementation has been reviewed and verified, especially when the session exposed repeated mistakes or useful new procedures.

### Pass 1: extract knowledge and propose changes

Ask the agent to analyze the task before authoring anything. Useful evidence includes the original specification, conversation corrections, failed attempts, final diff, existing project instructions and verification results. Only use evidence that the agent actually has access to; session compaction or a new conversation may have removed important context.

Example instruction for Codex or Claude Code:

```text
Review our completed implementation, including the original
specification, your actions, my corrections, failed attempts,
final changes, and verification results.

Identify engineering knowledge that would be useful for future
tasks of the same class.

Distinguish between:
- Project-wide invariants.
- Reusable procedures.
- Deterministic operations that could become scripts.
- Useful templates.
- Recurring failure modes and potential regression checks.
- Decisions specific to this task that should not be generalized.

Check whether existing project artifacts already cover these findings.
Propose only artifacts that would meaningfully improve future work.
Explain the evidence and expected benefit for each proposal.
Identify missing evidence rather than guessing.
Do not create or modify any artifacts yet.
```

A reasonable illustrative result might be:

| Observation | Proposal |
|---|---|
| The agent repeatedly missed the cross-layer delivery sequence. | Create or improve an `api-resource-delivery` skill. |
| SDK generation is already standardized. | Reference the existing generation script rather than creating another. |
| Authorization is already covered by project rules. | Do not duplicate those rules. Investigate why they were not followed. |
| A negative authorization test was missing. | Add a regression test for the affected behavior; consider a reusable check if the problem recurs. |
| Field names were negotiated for this resource. | Keep these decisions in the feature-specific artifacts. |

The analysis may conclude that no artifact changes are necessary. That is a valid outcome.

The separation between analysis and modification is deliberate: agents can identify candidate improvements, but they should not silently turn local decisions into project-wide policy.

### Pass 2: author the approved artifact

After reviewing the proposals, authorize a specific change.

```text
Create the proposed api-resource-delivery skill.

Use the completed implementation as evidence, but generalize
the workflow to other API resources.
Preserve established project conventions and reference existing
documentation and scripts instead of duplicating them.

Describe when the skill should and should not be used, its
required inputs, workflow, verification steps, and completion
criteria.

Do not introduce new architectural decisions or modify unrelated
project rules.
Include realistic evaluation scenarios for the resulting skill.
```

A simplified `SKILL.md` might look like this:

```markdown
---
name: api-resource-delivery
description: >-
  Deliver cross-layer API resource changes involving backend
  contracts, SDK generation and frontend integration.
---

## Preconditions

- An approved feature specification exists.
- The intended API contract is defined.
- Relevant project rules have been identified.

## Workflow

1. Inspect the specification and affected contracts.
2. Implement and verify backend behavior.
3. Verify authorization and error responses.
4. Update the API contract to reflect the approved behavior.
5. Regenerate the SDK using existing project tooling.
6. Implement and verify frontend integration.
7. Run affected cross-layer verification checks.

## Completion criteria

- Acceptance criteria are satisfied.
- Relevant authorization tests pass.
- SDK matches the API contract.
- Affected consumers remain compatible with the intended change.

## Boundaries

- Do not change unrelated API resources.
- Do not invent missing product requirements.
- Do not introduce new architectural conventions.
- Do not use this full workflow for unrelated UI-only changes.
```

The intended contract should be agreed before implementation. Updating the contract artifact later means bringing it into alignment with the approved behavior, not allowing the implementation to silently redefine requirements. A contract-first project may instead require updating the canonical OpenAPI document before backend implementation; the skill should reflect that project's actual source of truth.

Notice that this example does not prescribe class names, variable names or exact file locations. It captures the transferable procedure and allows the agent to inspect the actual repository. It is not a universal Symfony workflow or a ready-to-install skill for every project.

## Evaluating the created artifact

A plausible-looking skill is not evidence that it improves delivery. The session introduced evaluation as an essential safeguard, although no comparative experiment was run.

For the API skill, a small optional evaluation could use representative tasks that were not used to write the skill:

| Evaluation scenario | Expected behavior |
|---|---|
| New protected API resource | Respect the agreed contract, check authorization and verify affected consumers. |
| Change to an existing API field | Identify compatibility implications and verify SDK synchronization. |
| Purely visual Nuxt component change | Do not invoke the full cross-layer API workflow unnecessarily. |
| Specification with unresolved authorization requirements | Request clarification rather than inventing policy. |

Compare agent behavior with and without the candidate skill, or compare the existing and proposed versions. Keep the model, available tools, task inputs and execution conditions as comparable as practical. Use fresh sessions to reduce contamination from the authoring conversation.

Evaluate observable outcomes: acceptance criteria, test results, compatibility, unnecessary changes, correct activation and developer intervention. Where useful, consider token usage or execution time as secondary measures. Do not equate shorter output or greater compliance with the wording of a skill with better engineering results.

An independent reviewer or automated checks can help detect problems that the authoring agent misses. For nondeterministic agents, a single successful run is only weak evidence; repeat important scenarios when the cost and risk justify it.

The [OpenAI article on systematic skill evaluations](https://developers.openai.com/blog/eval-skills) and [Anthropic's Skill Creator guidance](https://claude.com/resources/articles/improving-skill-creator-test-measure-and-refine-agent-skills) provide practical approaches to this kind of testing.

## Tool support: Claude Code and Codex

### Claude Code — Skill Creator

Anthropic publishes a [Skill Creator implementation](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/skill-creator/skills/skill-creator/SKILL.md) that is itself a skill for creating and improving other skills. It includes guidance on extracting intent from an existing interaction and testing the resulting skill.

Anthropic's [March 3, 2026 article](https://claude.com/resources/articles/improving-skill-creator-test-measure-and-refine-agent-skills) describes evaluation and refinement capabilities, including comparative runs, benchmarking and improving skill activation descriptions.

A natural request, when the skill is available in the current environment, is:

```text
Use skill-creator to turn our completed workflow into a reusable skill.
Preserve the corrections and decisions we made, but exclude
task-specific implementation details.
```

### Codex — Skill Creator

OpenAI's [Codex Skill Creator source](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md) describes authoring `SKILL.md`, organizing supporting resources and scripts, and using progressive disclosure: keeping the core instructions focused while making additional context available when needed.

An illustrative invocation, when the skill is installed and available, is:

```text
$skill-creator

Analyze our completed API implementation workflow and create
a reusable skill for similar tasks.
```

These are specialized meta-workflows supplied by the tool ecosystems. They reduce the work required to author artifacts, but do not decide whether a new project rule is correct or whether a procedure should become team policy.

The public source files and documentation were inspected during the learning session on December 3, 2026. No local CLI execution or specific installed-version compatibility test was performed. Repository paths, installation mechanisms and available features may change; verify against the environment before relying on an invocation.

## Self-improvement without model training

When an agent creates a skill from a completed task, it is not necessarily learning in the machine-learning sense. In the workflow discussed here, model weights remain unchanged. The external environment changes: instructions, reusable procedures, scripts, checks and accessible knowledge improve.

```text
                   Model (unchanged)
                         │
Artifact library ────────┼──→ Task execution
       ↑                         │
       │                         ↓
       └── Reviewed update ← Meta-workflow
```

This makes improvements inspectable and reversible. A team can version artifacts in Git, review changes, compare alternatives, roll back regressions and share approved mechanisms across developers or agents. Portability still depends on tool-specific formats, permissions and execution behavior.

Related research demonstrates the broader idea in different settings:

- [Voyager](https://arxiv.org/abs/2305.16291) (preprint May 2023; published in TMLR in 2024) accumulated a library of executable skills while exploring Minecraft. It illustrates how a fixed model can benefit from externally retained procedural knowledge.
- [AFlow: Automating Agentic Workflow Generation](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5492ecbce4439401798dcd2c90be94cd-Abstract-Conference.html) (ICLR 2025) uses execution feedback to search for and improve workflows represented as code. The authors report an average 5.7% improvement over their chosen baselines on six benchmark datasets.

These studies support the feasibility of external skill accumulation and workflow optimization. They do not establish that automatically authored skills will improve Symfony or Nuxt production delivery by a particular amount. That requires evaluation in the relevant engineering environment.

## Failure modes and governance

The most important risk is preserving the wrong experience.

Suppose an agent temporarily disables authorization middleware to make an integration test pass. The workaround is mistakenly accepted, and a subsequent meta-workflow converts it into a reusable instruction to disable authorization whenever tests fail.

The original mistake affected one implementation. The reusable instruction can affect many future implementations. The correct lesson would instead be to investigate authorization failures, preserve security invariants, use appropriate test fixtures and verify unauthorized access is rejected.

Successful task completion alone is not sufficient proof that the procedure used was correct.

| Failure mode | Mitigation |
|---|---|
| Generalizing an accidental workaround | Require evidence of correctness and human review before promotion. |
| Turning local decisions into global policy | Separate feature-specific decisions from stable invariants. |
| Duplicating existing instructions | Inspect current rules, skills and scripts before adding artifacts. |
| Encoding transient architecture | Defer generalization or keep a narrowly scoped, explicitly provisional artifact. |
| Growing context with low-value instructions | Prefer focused skills and references; remove redundant guidance. |
| Optimizing for the authoring examples | Evaluate on additional representative tasks and negative activation cases. |
| Propagating unsafe executable operations | Review scripts, permissions and side effects before allowing reuse. |
| Preserving secrets or sensitive session material | Extract only necessary knowledge; exclude credentials, private payloads and unrelated conversation content. |

Some of these mitigations are engineering recommendations rather than documented guarantees of any particular Skill Creator.

Keep shared artifacts under the same change-control discipline as other engineering assets. The agent can propose, draft and test improvements. Humans remain responsible for approving architecture, security policy, acceptable risk and shared process changes. Automated checks can enforce objectively verifiable properties; they cannot establish every policy decision on their own.

A useful improvement loop is:

1. Observe friction or a verified failure in a real delivery task.
2. Identify the cause and determine whether existing artifacts already address it.
3. Propose the smallest reusable improvement.
4. Review the intended scope and authority of the change.
5. Author or update the artifact.
6. Evaluate it against representative tasks.
7. Merge, monitor and refine it, or reject it if it adds no value.

This is a recommended lightweight lifecycle, not a mandatory automation pipeline. A manual trigger at the end of a meaningful session or during code review may be entirely sufficient.

## When to use a meta-workflow — and when not to

| Situation | Appropriate response |
|---|---|
| One-off, simple task | Complete it without generating an artifact. |
| Agent repeatedly forgets a contextual step | Improve the relevant skill or its activation conditions. |
| Identical operation is performed repeatedly | Reuse or create a deterministic script. |
| Critical security mistake | Fix the implementation and add a suitable enforceable check; clarify rules if needed. |
| Team members use inconsistent procedures for similar work | Consider a shared workflow. |
| Architecture is changing rapidly | Avoid prematurely standardizing unstable practices. |
| Existing artifact already covers the lesson | Diagnose why it was not used rather than automatically adding another. |

Consider the frequency of the problem, cost of repeated explanation, consequences of mistakes, and maintenance and evaluation costs. A rare but high-impact security failure can justify action after a single occurrence. A frequent but harmless inconvenience may not justify a complex framework.

Manual editing is often cheaper for a clear, one-line correction. A conventional script or CI check is preferable when the behavior can be specified deterministically. Meta-workflows are most useful when discovering, generalizing or maintaining reusable knowledge itself requires meaningful engineering work.

## Key takeaways

- Delivery workflows improve the product; meta-workflows improve the ability to deliver the product.
- Retain verified, transferable knowledge rather than entire conversations or incidental implementation details.
- Choose the artifact according to its purpose: rule, skill, script, template, documentation, test or eval.
- Separate proposing improvements from authorizing changes to shared engineering policy.
- Evaluate reusable artifacts on future-like tasks, not merely on how persuasive they look or how well they reproduce their originating session.
- External artifact improvement is not the same as model training.
- The best improvement may be an update to an existing artifact, an automated check, or no change at all.

## Sources / Further reading

Sources below were used in the learning session; public source verification date: December 3, 2026. Mutable repository links point to the main branch rather than pinned commits.

- [Anthropic — Skill Creator, official repository](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/skill-creator/skills/skill-creator/SKILL.md). Skill creation, intent extraction and iterative improvement.
- [Anthropic — Improving skill-creator: Test, measure, and refine Agent Skills](https://claude.com/resources/articles/improving-skill-creator-test-measure-and-refine-agent-skills), March 3, 2026. Comparative evaluation, benchmarking and activation refinement.
- [OpenAI — Codex Skill Creator, official repository](https://github.com/openai/codex/blob/main/codex-rs/skills/src/assets/samples/skill-creator/SKILL.md). Skill authoring and organization of supporting resources.
- [OpenAI — Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills), 2026. Practical evaluation of skills.
- [Wang et al. — Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291), May 2023 preprint; TMLR 2024. External executable skill accumulation.
- [Zhang et al. — AFlow: Automating Agentic Workflow Generation](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5492ecbce4439401798dcd2c90be94cd-Abstract-Conference.html), ICLR 2025. Workflow search and optimization using execution feedback.
