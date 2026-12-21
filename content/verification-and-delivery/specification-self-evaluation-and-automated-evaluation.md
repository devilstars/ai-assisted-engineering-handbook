---
title: "Specification-based delivery — Specification self-evaluation and automated evaluation"
tags:
  - ai-engineering
  - specification-driven-development
  - requirements-engineering
  - evaluation
  - coding-agents
last_verified: 2026-12-02
---

[Learning roadmap](../../ROADMAP.md)

# Specification-based delivery — Specification self-evaluation and automated evaluation

Specification evaluation is the process of checking the quality of a specification before using it as the basis for implementation. It matters because an AI coding agent can faithfully implement an incorrect or incomplete specification, write tests that confirm its interpretation, and still deliver the wrong business behavior.

Code review asks whether the implementation is correct. Specification evaluation asks whether we have adequately described what a correct implementation should do. Both are necessary; neither substitutes for the other.

The central idea is not new. Requirements engineering has long emphasized completeness, consistency, clarity, feasibility and verifiability. What AI-assisted engineering changes is the cost and speed at which we can perform semantic reviews, generate targeted questions and revise specifications. It also introduces the risk that the same model will generate and approve its own mistaken assumptions.

## 1. Find defects before writing code

Consider an illustrative feature for a content library backed by a Symfony API and a Nuxt application. This is a hypothetical scenario, not an experiment or a description of an existing production system.

An initial specification might read:

```markdown
# Archive library items

- Administrators can archive library items.
- Archived items are hidden from users.
- Administrators can restore archived items.
- Archiving must not delete existing data.
```

This sounds reasonable, but it leaves several consequential decisions unresolved.

| Evaluation question | Assessment |
|---|---|
| Which administrators may archive an item? | Partially defined |
| Can administrators see archived items? | Undefined |
| Can users access an archived item through a direct link? | Undefined |
| What happens to existing assignments? | Undefined |
| Can an archived item receive new assignments? | Undefined |
| What happens when archive is requested twice? | Undefined |
| Are archived items returned by search? | Undefined |
| What exactly changes on restoration? | Partially defined |
| Is existing data deleted? | Explicitly prohibited |

Without evaluation, an implementation agent might hide archived items from the main listing, leave direct links working, preserve assignments, exclude items from search and return an error on repeated archive requests. All of these choices are plausible. None follows unambiguously from the original specification.

With evaluation, the agent identifies these gaps before implementation. The developer or product owner resolves material business questions, and the specification records the resulting decisions.

For example, after hypothetical stakeholder clarification:

```markdown
# Archive library items

## Authorization

FR-01: Only administrators of the owning organization
can archive or restore an item.

## Visibility

FR-02: Archived items are excluded from regular library
listings and search results.

FR-03: Archived items remain visible in the administrator's
archive view.

FR-04: Users with an existing assignment retain access
to the archived item.

## Lifecycle

FR-05: Archiving preserves content, metadata and existing
assignments.

FR-06: Archived items cannot receive new assignments.

FR-07: Repeated archive requests succeed without changing
the original archive timestamp.

FR-08: Restoring an item makes it available for listing,
search and new assignments again.
```

This version is better not because it is longer, but because it removes specific uncertainties that could produce incorrect behavior. The chosen behavior is illustrative, not universally correct. It also does not necessarily constitute a complete API contract: direct access without an assignment, cross-organization errors and repeated restoration may still need clarification, depending on scope.

The objective is to reduce consequential uncertainty, not to maximize document size.

## 2. What makes a specification good?

The [NASA Systems Engineering Handbook, Appendix C (Rev. 2, 2016)](https://www.nasa.gov/reference/system-engineering-handbook-appendix/) provides established guidance for writing and evaluating requirements. The following is an engineering-oriented synthesis of those principles.

| Quality dimension | Evaluation question |
|---|---|
| Completeness | Does the specification cover the behavior necessary within its agreed scope? |
| Clarity | Can the intended reader understand it? |
| Unambiguity | Can reasonable readers interpret it in materially different ways? |
| Consistency | Do requirements conflict with each other or governing contracts? |
| Verifiability | Can we objectively establish whether the implementation satisfies it? |
| Correctness | Does it represent the actual stakeholder need? |
| Feasibility | Can it be implemented within the relevant constraints? |
| Traceability | Can we identify where requirements came from and what they relate to? |

### Completeness is relative to scope

“The user can upload a file” leaves open file size, permitted formats, authorization and failure behavior. Whether each gap matters depends on the agreed feature scope and existing contracts.

An evaluator should not treat every imaginable scenario as a missing requirement. Otherwise review becomes uncontrolled scope expansion. Requirements already governed by an authoritative project-wide rule may be referenced rather than duplicated.

### Clarity and unambiguity are related but different

“Archived items are hidden from users” is easy to read, but ambiguous. Does users include administrators? Does hidden mean absent from listings or inaccessible through every interface? What about previously assigned content?

Two engineers, or two coding agents, could implement different behaviors while believing they followed the same sentence.

### Consistency includes relationships between artifacts

```markdown
FR-01: Archived items are inaccessible to all users.
FR-02: Users retain access to previously assigned archived items.
```

These requirements are individually understandable but conflict unless an exception is explicitly defined.

In a monorepo, consistency also concerns functional specifications, OpenAPI contracts, SDK contracts, frontend requirements and project invariants. Each document may be internally coherent while the documents disagree with one another.

### Verifiability makes acceptance possible

A vague requirement:

```markdown
Search must be fast.
```

A more verifiable requirement:

```markdown
Search API p95 response time must not exceed 300 ms
under 50 requests per second with 10,000 library items
in the test dataset.
```

The second version supplies a measurable threshold and conditions. Those numbers are illustrative: an agent must not invent performance targets and present them as agreed requirements. A real benchmark may also need a defined environment and workload.

Verifiability does not require numerical metrics everywhere. A rule prohibiting cross-organization access can be objectively tested without a performance threshold.

### Correctness requires a source of truth

A specification can be complete, clear, internally consistent and easy to test while describing the wrong behavior. Automatically deleting assignments on archive could be specified perfectly and still violate the product owner's intent.

Correctness requires comparison against something external to the document: stakeholder decisions, original requirements, authoritative contracts or project invariants. An evaluator cannot reliably infer an unstated business decision from the fluency of a specification.

**A well-written specification is not necessarily a correct specification.**

## 3. Specification evaluation is not acceptance testing

These two activities operate at different levels.

| Specification evaluation | Acceptance testing |
|---|---|
| Are authorization rules defined? | Does the API enforce the agreed rules? |
| Is repeated-request behavior specified? | Is archiving idempotent as required? |
| Are existing assignments addressed? | Are assignments preserved in persistence? |
| Is search visibility defined? | Does search exclude archived items? |
| Are error conditions and responses specified? | Does the endpoint return the agreed errors? |

Specification evaluation can happen before any implementation exists. Acceptance testing requires an implementation or executable behavior to evaluate.

GitHub Spec Kit uses the metaphor “Unit tests for your requirements” in its [checklist command template](https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md). The point is to evaluate the quality of the requirements rather than test whether the implemented feature works.

A feature-specific specification checklist might be:

```markdown
# Specification quality checklist

- [ ] Authorization rules are explicitly defined.
- [ ] Cross-organization access is addressed.
- [ ] Relevant lifecycle transitions are defined.
- [ ] Repeated requests have defined behavior.
- [ ] Existing assignments are addressed.
- [ ] Search and listing visibility are defined.
- [ ] Error behavior is specified where relevant.
- [ ] Requirements do not contradict each other.
```

This is not yet a suite of executable tests. It is a collection of review criteria that a human or model can apply to the specification.

## 4. Self-evaluation: the first review pass

Self-evaluation means that the agent responsible for generating an artifact also evaluates that artifact against explicit criteria.

A basic loop is:

```text
Generate specification
        |
Evaluate against criteria
        |
        +-- Pass -> proceed to the next authorized stage
        |
        +-- Defect -> revise using available evidence -> evaluate again
        |
        +-- Missing business decision -> request clarification
```

The simplest implementation is an instruction in a Codex or Claude Code session. No additional API, service or orchestration framework is required.

A weak instruction is:

```text
Write a specification for the archive functionality.
Make sure the specification is high quality.
```

This does not define quality or what the agent should do when evidence is missing.

A more useful instruction is:

```text
Write the functional specification within the agreed scope.

Before presenting the final result, evaluate it against:
- completeness within scope;
- clarity and unambiguity;
- internal consistency;
- verifiable acceptance criteria;
- authorization and data access;
- relevant edge cases;
- alignment with project invariants and source requirements.

For each finding, identify the affected requirement,
explain the missing or conflicting behavior, and describe
the implementation risk.

Resolve issues supported by authoritative project context.
Do not invent missing business decisions. Report them as
clarification questions.

Re-evaluate the revised specification and report remaining
findings. Do not proceed to implementation without approval
if material questions remain.
```

This introduces a feedback loop rather than a generic request to work harder. The criteria focus attention, and the resolution rules prevent the model from turning uncertainty into fabricated certainty.

### Prefer actionable findings over general scores

An illustrative structured finding:

```yaml
status: needs_clarification
findings:
  - criterion: completeness
    requirement: "Visibility / existing assignments"
    severity: blocking
    issue: >
      Access to archived items through existing
      assignments is not defined.
    risk: >
      Implementation may unintentionally revoke
      access to previously assigned content.
    resolution: human_decision_required
```

This is more useful than “Specification quality: 8/10.” It identifies the gap, the consequence and who must resolve it. A requirement reference can point to an existing ID or section; a missing requirement should not receive a fabricated ID merely to make the report look structured.

An evaluation rubric is the set of criteria and rules used to produce such judgments. A simple checklist is a lightweight rubric. More elaborate scoring, calibration and quality-gate design are related deeper topics; the learning session established their role but did not develop a full scoring framework.

## 5. Why self-evaluation is not independent verification

A model may repeat the assumption that caused its original mistake. If it generated the specification while assuming archived content is inaccessible to everyone, it may use that same assumption during review and fail to notice that existing assignments were never discussed.

This is a correlated error: the generation and evaluation failures share a cause. Asking the same agent to reconsider repeatedly does not guarantee new evidence or a different interpretation.

[Large Language Models Cannot Self-Correct Reasoning Yet (ICLR 2024)](https://arxiv.org/abs/2310.01798) found that the models and reasoning tasks studied often did not benefit from intrinsic self-correction without external feedback; some results deteriorated. This is evidence of a relevant failure mode, not a measured failure rate for modern coding agents reviewing specifications. The paper does not establish that all self-evaluation is useless.

Different review approaches introduce different sources of information:

| Approach | What it adds |
|---|---|
| “Check your work” | Another attempt, but little explicit new information |
| Review against a checklist | Defined quality criteria |
| Review against project invariants | External engineering constraints |
| Compare with original requirements | Evidence of intended behavior |
| Independent reviewer session | A fresh interpretation with less generation-history bias |
| Human stakeholder review | Knowledge of business intent and authority to decide |

Self-evaluation is a useful first filter, not an independent confirmation of correctness.

### Independent agent review

A fresh agent session can evaluate the specification without inheriting the author's conversational assumptions. Give it the specification, original requirements, authoritative project context and evaluation criteria. Avoid giving it the author's self-assessment before its own initial review if that would bias its judgment.

The reviewer can use the same model as the author. A different model or provider may add diversity, but neither a new session nor a different model guarantees independent errors. Start with the simplest arrangement that produces useful findings.

An illustrative reviewer instruction:

```text
Review spec.md against the original requirements and
applicable project invariants. Treat the specification
as a candidate, not as the source of truth for business intent.

Identify consequential omissions, ambiguities, contradictions
and unverifiable requirements. Cite the relevant section or
source for each finding. Distinguish evidence from assumptions.

Return findings and a verdict. Do not edit the specification,
make missing product decisions or approve your own fixes.
```

Separating review from revision makes findings visible and avoids silently changing the requirements during evaluation.

## 6. Automated evaluation: two complementary mechanisms

Self-evaluation describes **who evaluates** an artifact. Automated evaluation describes **how the evaluation is performed**. These are separate dimensions. A self-review can happen in a normal chat, and an automated evaluation can be run by an independent reviewer.

### Deterministic evaluation

Use ordinary code, parsers, schema validators and linters when a criterion can be formally expressed.

Examples include unique requirement IDs, required sections in a defined document structure, unresolved `TBD` markers, valid cross-references and OpenAPI schema validation.

For example, assuming requirements have already been parsed into structured objects:

```typescript
const ids = requirements.map(r => r.id)

if (new Set(ids).size !== ids.length) {
  throw new Error('Duplicate requirement IDs')
}
```

This is an illustrative fragment, not a complete Markdown parser or executed test. A deterministic check is generally preferable to an LLM for uniqueness because it directly establishes the property being checked, without subjective interpretation.

However, a document can pass every structural check and still omit an important business rule. The existence of an authorization section does not demonstrate that its authorization rules are correct. A valid OpenAPI document does not establish that the API contract meets stakeholder needs.

### LLM-based evaluation (LLM-as-a-judge)

An LLM judge is a model used to assess a candidate artifact rather than generate it. For specification evaluation, its useful inputs are:

- The candidate specification.
- The evaluation rubric.
- Original requirements and agreed stakeholder decisions.
- Applicable project invariants and authoritative contracts.

The output should contain findings, evidence, severity, unresolved questions and a verdict. Ideally, a separate revision stage acts on those findings.

[OpenAI's Evaluation Best Practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) recommends task-specific criteria, automation where appropriate and calibration against human judgments. These are general evaluation principles, not a ready-made validator for functional specifications.

LLM evaluation is not equivalent to a deterministic assertion. [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (NeurIPS 2023)](https://arxiv.org/abs/2306.05685) investigates biases including position and verbosity preferences and possible self-enhancement bias. The latter was not conclusively established in the experiment discussed during the session. These findings motivate caution about model judgments, especially when presentation quality can be mistaken for semantic quality. They do not measure the accuracy of present-day specification reviewers.

Use a judge as a defect-finding mechanism, not a proof that no defects exist. A structured output format makes findings easier to process but does not make the underlying judgment correct.

### Combine checks according to the property being evaluated

| Property | Suitable mechanism |
|---|---|
| Duplicate requirement IDs | Deterministic script |
| Invalid schema or broken references | Parser or validator |
| Missing lifecycle behavior | Semantic review informed by scope |
| Contradictory natural-language requirements | Semantic review, with formal checks where possible |
| Alignment with known project invariants | Review against authoritative context; executable checks where available |
| Unknown stakeholder intent | Human clarification |

A hybrid approach avoids paying a model to perform simple checks while still using it for language-dependent reasoning.

## 7. A practical example from GitHub Spec Kit

GitHub Spec Kit is an existing implementation of specification-driven workflows. The session inspected the official documentation and command templates on the `main` branch on 2 December 2026. These are observations of that branch at the time, not guarantees about every installed version or future release.

| Command | Role in the workflow |
|---|---|
| `/speckit.specify` | Generate a specification and perform an initial quality review. |
| `/speckit.clarify` | Resolve material ambiguities through clarification. |
| `/speckit.checklist` | Generate additional requirement-quality review criteria. |
| `/speckit.analyze` | Examine consistency across specification, plan and tasks. |
| `/speckit.implement` | Implement while taking checklist status into account. |

The inspected [specify template](https://github.com/github/spec-kit/blob/main/templates/commands/specify.md) included a bounded self-evaluation and revision process with up to three iterations and escalation of unresolved questions. This is a workflow policy, not an experimentally established optimal iteration count.

The [checklist template](https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md) distinguishes specification-quality questions from implementation tests. The inspected [Agentic SDD documentation](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md) also described reviewer ownership of additional checklists: implementation should not simply mark its own review gates as passed.

The transferable principle is more important than the tool: separate creation, evaluation, revision and approval. You do not need to adopt Spec Kit to apply it.

## 8. Applying evaluation in an existing engineering workflow

Start with lightweight artifacts rather than building an evaluation platform:

```text
specs/
  archive-library-items/
    spec.md
    review.md
```

`spec.md` contains the candidate or approved requirements. `review.md` records findings, decisions and remaining uncertainties. Existing `AGENTS.md` instructions and project invariants provide relevant context. This directory structure is illustrative, not required.

A practical workflow:

1. The author agent drafts a specification and performs self-evaluation against explicit criteria.
2. A fresh reviewer session examines the candidate against the original requirements and project context.
3. The author resolves findings for which evidence exists. The developer or product owner resolves missing business decisions and approves the result.
4. Re-evaluate the revised specification as needed. Do not silently dismiss unresolved material findings.
5. The implementation agent works from the approved specification. Acceptance testing and code review still happen afterwards.

For a Symfony API and Nuxt application, authorization, persistence, lifecycle behavior and cross-interface consistency are good candidates for focused review. In a shared UI library, the relevant questions may instead concern component contracts, supported states, accessibility expectations and compatibility with consumers. The same method applies, but the checklist changes with the risk and scope.

This approach can be performed with existing coding-agent subscriptions and ordinary repository files. Separate sessions are sufficient for an initial independent review; paid evaluation APIs and CI integrations are optional later investments, not prerequisites.

## 9. Limits, trade-offs and when to keep it lightweight

The effort should match the consequences of getting the requirements wrong. A small visual adjustment with an obvious acceptance criterion may need only a short self-check. A new module affecting authorization, persistent data, API contracts and SDK consumers benefits from a more explicit evaluation stage and independent review.

Common failure modes include:

- **Vague evaluation instructions:** asking whether the specification is good without defining quality.
- **Checklist theater:** treating the presence of a heading or checked box as evidence of correct requirements.
- **Scope expansion:** treating every conceivable edge case as mandatory.
- **Invented resolutions:** filling gaps with plausible but unauthorized business decisions.
- **Correlated errors:** relying solely on the author agent to discover its own misunderstandings.
- **Misleading aggregate scores:** allowing a high overall rating to conceal an unresolved authorization or data-loss issue.
- **Unbounded revision loops:** repeatedly asking the model to improve a document without new information or a stopping condition.
- **Premature automation:** investing in an evaluation service before establishing useful criteria and reviewing the quality of its findings.

A sensible starting policy is to resolve evidence-backed defects automatically, escalate consequential unknowns and stop when further iterations are not adding useful information. This is an engineering recommendation, not a universally validated threshold. A passing evaluation is a decision to proceed based on available evidence, not proof of completeness or correctness.

## 10. Mental model to retain

Specification evaluation moves defect detection upstream. Self-evaluation catches some issues cheaply; independent review reduces dependence on the author's assumptions; deterministic checks establish formal properties; semantic judges identify potential meaning-level defects; humans remain responsible for unresolved business intent and approval.

The important distinction is between improving the specification and inventing requirements. A good evaluator makes uncertainty visible. It does not conceal it behind a polished document or a high score.

Related topics for deeper study include evaluation rubric design, severity classification, judge calibration, bounded evaluation loops and automated quality gates. The session introduced these concepts but did not establish a comprehensive framework for them. No coding-agent evaluation benchmark or practical implementation experiment was conducted.

## Sources / Further reading

The sources below were inspected during the learning session on 2 December 2026. Publication dates identify the historical research; repository and product documentation are evolving references. The note preserves the session's findings rather than claiming a new independent source check during conversion.

- [NASA Systems Engineering Handbook — Appendices](https://www.nasa.gov/reference/system-engineering-handbook-appendix/), Rev. 2 (2016). Appendix C: established guidance on good requirements.
- [GitHub Spec Kit — Specify command template](https://github.com/github/spec-kit/blob/main/templates/commands/specify.md), `main`, inspected 2026-12-02. Specification generation and bounded quality review.
- [GitHub Spec Kit — Checklist command template](https://github.com/github/spec-kit/blob/main/templates/commands/checklist.md), `main`, inspected 2026-12-02. Requirement-quality checklists rather than implementation tests.
- [GitHub Spec Kit — Agentic SDD](https://github.com/github/spec-kit/blob/main/docs/reference/agentic-sdd.md), `main`, inspected 2026-12-02. Workflow stages and reviewer ownership.
- [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798), ICLR 2024. Limitations of intrinsic self-correction in the studied reasoning tasks.
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685), NeurIPS 2023. Model-based evaluation and judge biases.
- [OpenAI — Evaluation Best Practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices), inspected 2026-12-02. Task-specific evaluations, automation and human calibration.
