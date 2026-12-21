---
title: "Prompt Contracts"
tags:
  - ai-engineering
  - prompt-contracts
  - prompt-engineering
  - delegation
  - coding-agents
  - verification
last_verified: 2026-12-01
---

# Prompt Contracts

[Learning roadmap](../../ROADMAP.md)

A **prompt contract** is an explicit agreement about what work an AI agent should perform, the boundaries within which it may act, the conditions that make the result acceptable, and the evidence it should return.

The reason this matters is that a coding agent can produce technically sound code while solving the wrong problem. When you delegate a feature to Codex or Claude Code, you are delegating not only typing but also investigation, implementation decisions, and verification. A contract makes clear which decisions remain yours and which the agent may make independently.

The shift is from asking, “Can the agent implement this?” to asking, “Under what conditions am I prepared to accept its work?”

## From a request to a contract

Imagine a monorepo containing a Symfony API, a TypeScript SDK, a Nuxt application, and shared UI components. You want to add search to a content library. This is an illustrative scenario, not an experiment performed during this session.

A conventional prompt might be:

```text
Add search functionality to the content library.
Follow existing project conventions and add tests.
```

This may be sufficient if the repository and existing specification already establish the expected behavior. Otherwise, several decisions remain implicit: whether search is client-side or server-side, which fields it matches, how it interacts with pagination and filters, whether the public API may change, and whether shared components may be modified.

An agent might implement an excellent client-side filter that searches only the currently loaded page. If you intended search across the entire dataset, the result is still wrong. The problem is not necessarily the agent's coding ability; it is an unresolved requirement.

Compare that request with an explicit contract:

```text
Objective:
Add server-side search to the content library.

Context:
Inspect the existing library API, SDK and frontend.
Reuse established search and pagination patterns.

Scope:
Library API, shared SDK integration, library page and related tests.

Constraints:
Preserve backward compatibility and existing authorization checks.
Do not introduce new dependencies or modify unrelated shared components.

Acceptance criteria:
- Search matches content titles case-insensitively.
- Search covers the entire authorized dataset, not just the loaded page.
- Clearing the query restores the list without the search filter.
- Existing filters continue to work in combination with search.

Verification:
Add regression coverage and run relevant backend tests,
frontend tests and type checks.

Deliverable:
Return the implementation, a concise summary, verification results,
and any unresolved issues.
```

The second prompt does not dictate class names, methods, Vue component internals, or SQL queries. It specifies the intended outcome and preserves the agent's freedom to find an appropriate implementation.

This distinction is important: **a contract should constrain decisions that matter, not unnecessarily prescribe every implementation step.**

## Mental model: an interface for delegation

A software interface allows a caller to use a component without controlling every detail of its implementation. A prompt contract plays a similar role between an engineer and an agent.

```text
Human engineer
    | defines intent, authority and acceptance conditions
    v
Prompt contract
    | delegates implementation decisions
    v
Coding agent: explore -> implement -> verify -> repair
    | returns code, evidence and limitations
    v
Human review: accept, request revision, or reject
```

The analogy has a limit. A PHP interface or TypeScript type has language-level checking. A natural-language contract is interpreted by a probabilistic model. It communicates obligations but does not itself enforce them.

A prompt contract is therefore a coordination mechanism, not a security boundary or proof of correctness. Tests, permissions, CI and review provide additional guarantees.

## The seven-element reference structure

The four-to-seven-element framing is a practical heuristic, not a universal standard.

The following seven elements are a practical synthesis of the session, consistent with vendor guidance and research on software delegation. They are not an official taxonomy from any one source.

| Element | Question it answers |
| --- | --- |
| Objective | What outcome do we want? |
| Context | What does the agent need to know? |
| Scope | Where may the agent work? |
| Constraints | What must remain true, and what is prohibited? |
| Acceptance criteria | What properties must the result satisfy? |
| Verification | How will we establish that those properties hold? |
| Deliverable | What must the agent return for review? |

### Objective

Describe the desired change rather than prematurely choosing its implementation.

Less useful:

```text
Modify LibraryController and add a search method to the repository.
```

More useful:

```text
Enable users to search the content library by title across all paginated results.
```

The first instruction assumes a particular solution. The second establishes the outcome. Specify the implementation when it represents a deliberate architectural decision, not simply because you feel obliged to tell the agent how to write code.

### Context

Supply the information that helps the agent understand the task correctly, especially decisions it cannot reliably infer from the code.

```text
The frontend consumes the API through the shared SDK.
Use the existing OpenAPI specification as the source of truth
for API contracts, updating it for approved API changes.
Inspect existing list endpoints for filtering and pagination patterns.
```

An agent can discover many file locations, call sites and conventions independently. Business intent, compatibility commitments and architectural rationale are harder to infer. Prefer supplying those facts and pointing to authoritative artifacts instead of copying entire modules into the prompt.

This matches [Anthropic's Claude Code best practices](https://code.claude.com/docs/en/best-practices), which emphasize supplying knowledge the agent cannot discover on its own.

### Scope

Scope describes the permitted area of work. It prevents a local task from turning into an unrelated redesign.

```text
In scope:
- Library API
- Shared SDK integration
- Library frontend page
- Relevant tests and API specification updates

Out of scope:
- Other content modules
- Database schema changes
- Unrelated refactoring
```

An agent might notice that the pagination architecture could be improved. That does not automatically authorize rewriting pagination throughout the application.

At the same time, a file-by-file allowlist can be too restrictive. If the correct solution requires changes across an API, SDK and frontend, restricting the agent to one controller may lead to a workaround rather than a proper fix. Use component or responsibility boundaries unless precise file restrictions are genuinely necessary.

### Constraints

Constraints describe rules and invariants that must be respected while the agent works.

```text
Preserve backward compatibility.
Do not introduce new dependencies.
Do not weaken authorization checks.
Follow established architectural conventions.
```

Scope and constraints overlap in practice but serve different purposes. Scope identifies where the work is allowed; constraints identify what rules apply within that area.

A constraint can also govern authority: do not deploy, do not access production data, or do not make an irreversible change without approval. Critical restrictions need technical enforcement rather than relying solely on prose.

### Acceptance criteria

Acceptance criteria describe observable properties of the completed work.

```text
Search matches titles case-insensitively.
Search respects existing category filters.
Clearing the query removes only the search filter.
Search operates across the authorized dataset, not just one page.
```

“Search works correctly” is too ambiguous. Good criteria describe behavior sufficiently precisely that another engineer can assess the result independently of the chosen implementation.

Not every criterion must be automated. Visual quality, usability and architectural fit sometimes require human judgment. But the standard should be clear enough to review.

### Verification

Verification specifies how the agent should obtain evidence that the acceptance criteria hold.

```text
Add integration tests for search, pagination and filter combinations.
Cover tenant isolation in the search endpoint.
Run relevant regression tests and type checks.
Report any checks that could not be executed.
```

Acceptance criteria and verification are related but not identical:

| Acceptance criterion | Verification method |
| --- | --- |
| Search never exposes another tenant's content. | Run an integration test that attempts to find content owned by another tenant and confirms it is excluded. |
| Search covers results beyond the current page. | Test with matching records outside the first page. |
| Existing filters remain functional. | Exercise search and category filtering together. |

The criterion is a requirement. The test is evidence about that requirement. A passing test is only as meaningful as the behavior it actually exercises.

This connects prompt contracts to feedback loops. The contract supplies a target; test failures provide feedback that the agent can use to repair its implementation. A contract without meaningful feedback leaves the agent largely dependent on its own assessment.

[OpenAI's Codex prompting guide](https://learn.chatgpt.com/docs/prompting) illustrates this with bug reproduction, regression checks and reporting the commands executed. [Anthropic's guidance](https://code.claude.com/docs/en/best-practices) likewise emphasizes providing a check the agent can run.

### Deliverable

The deliverable identifies what the agent should hand back, not just the code it should produce.

```text
Return:
- Implementation and associated tests.
- A concise explanation of the changes.
- Verification commands and actual results.
- Known limitations, failures and unresolved issues.
```

A message saying “Implemented successfully; all tests pass” may be inadequate when you were not supervising the work. You need a reviewable package: a diff, relevant checks, and enough context to assess remaining risk.

For a small fix, a diff and one regression test result may be enough. For a cross-module change, the report may need to explain compatibility, affected interfaces and evidence for each important acceptance criterion.

## Four elements are often enough

Seven elements are useful for thinking about the task, not a requirement to write seven headings every time. A compact version combines scope with constraints, and acceptance, verification and deliverables into a definition of done.

| Compact contract | Expanded equivalent |
| --- | --- |
| Objective | Objective |
| Context | Context |
| Boundaries | Scope and constraints |
| Definition of done | Acceptance criteria, verification and deliverable |

For example, a bug in a shared Vue component might need only this:

```text
Objective:
Fix keyboard navigation in the shared Select component.

Context:
Pressing Enter after navigating with the arrow keys fails to select
the highlighted option.

Boundaries:
Preserve the public component API and existing mouse behavior.

Definition of done:
Keyboard selection works, a regression test covers the issue,
and the existing component tests pass. Report the checks run.
```

The same contract can be expressed naturally, without headings:

```text
Fix keyboard navigation in the shared Select component. Pressing Enter
after navigating with the arrow keys should select the highlighted option.
Preserve the public API and existing mouse behavior.
Add a regression test and run the component test suite.
Report any failing or unavailable checks.
```

**A prompt contract is a semantic structure, not a formatting convention.** Markdown, YAML or XML can improve readability, but none makes an ambiguous request precise simply by being structured.

## Authority, autonomy and stopping conditions

The engineer should retain decisions about product intent, compatibility commitments, acceptable risks and the authority granted to the agent. The agent can normally discover call sites, choose internal names, adapt established patterns, implement changes and run appropriate checks.

If a material requirement is unresolved, decide whether the agent may choose a sensible default or must report the ambiguity. For longer autonomous tasks, make the stopping policy explicit:

```text
If the solution requires a breaking API change, a new dependency,
or a database migration, stop and explain why before proceeding.
If a required check cannot run, report the blocker and distinguish
verified behavior from unverified behavior.
Do not weaken tests or expand scope merely to make checks pass.
```

This is particularly relevant to persistent agent goals. [OpenAI's Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex) describes six aspects of an ongoing task contract: intended outcome, evidence, invariants, authorized resources, iteration strategy and conditions for stopping when blocked. That is a related but distinct framework: it is designed for sustained work, rather than a universal list of ordinary prompt sections.

A useful implication is that an agent must distinguish successful completion from inability to continue. Exhausting a budget or encountering a missing test environment does not establish that the objective has been reached.

## A contract is not an enforcement mechanism

There are three different levels of protection:

| Level | Example | Guarantee |
| --- | --- | --- |
| Instruction | Tell the agent not to change migration files. | Communicates intent; the agent may still violate it. |
| Detection | Configure CI to reject diffs that change migration files. | Detects the violation at the configured gate. |
| Prevention | Deny write access to the migration directory in the execution environment. | Prevents that write through the restricted access path, assuming the controls are correctly configured. |

A model-followed instruction in a prompt, `CLAUDE.md` or a skill is not equivalent to a harness-enforced restriction. The [Claude Code best-practices documentation](https://code.claude.com/docs/en/best-practices) explicitly distinguishes the two, including permission rules, sandbox restrictions, hooks and external review gates.

Use prose for decisions that require judgment. Use technical controls for restrictions that cannot tolerate exceptions. Use review and independent evidence to assess whether the delivered behavior is acceptable.

## Where should the contract live?

The entire contract need not be repeated in every prompt. In a mature repository, many obligations already have authoritative homes.

| Artifact | Appropriate responsibility |
| --- | --- |
| `AGENTS.md` or `CLAUDE.md` | Stable repository-specific guidance and conventions for the relevant agent. |
| Feature specification or issue | Product behavior, task objective and acceptance criteria. |
| OpenAPI specification | API interface and compatibility expectations. |
| Skill | Reusable procedures, such as a standard verification or review workflow. |
| Tests and CI | Executable checks and acceptance gates. |
| Task prompt | Current objective, references, task-specific boundaries and any exceptional requirements. |

For example:

```text
Implement the approved content-library search specification.
Follow repository instructions and the existing OpenAPI conventions.
Limit changes to the library API, SDK, frontend and relevant tests.
Run the project's standard verification workflow.
Report deviations from the specification and any unverified criteria.
```

This works only if those artifacts are accessible, current, clear and applicable to the task. Referencing an incomplete specification does not resolve its ambiguity. Avoid duplicating stable requirements in multiple places where they can drift apart.

This section is a practical implication of the session rather than a separately researched treatment of instruction loading, skills or specification-driven development. Those topics belong to their own studies in Context Engineering and Specification-Driven Development.

## What empirical evidence exists?

Vincent Schmalbach's preprint [Software Delegation Contracts: Measuring Reviewability in AI Coding-Agent Work](https://arxiv.org/abs/2606.17099), submitted on 14 June 2026, compares issue-style prompts, explicit delegation contracts and contracts requiring evidence bundles.

The study used ten tasks in a small TypeScript API environment, with 64 agent executions across two model tiers and 192 model-based reviews. Every execution passed the hidden acceptance checks. The contracts therefore showed no correctness improvement on those tasks, but did make results easier to review.

| Reported measure | Result |
| --- | --- |
| Hidden acceptance checks | All 64 executions passed |
| Evidence sufficiency | +0.83 on a five-point scale |
| Paired evidence comparisons | 22 improved, 8 unchanged, none worsened |
| Agent token consumption | +13% |
| Wall-clock duration | +38% |

The useful lesson is that clearer delegation can improve the quality of the handoff even when implementation correctness is already high. Better evidence can reduce uncertainty at review time.

This is a pilot study, not a universal estimate of contract effectiveness or overhead. Its small task environment, limited model selection, model-based reviewers and ceiling effect on correctness restrict generalization. The session did not independently reproduce the study or run its own experiments.

## Choosing the right amount of structure

| Situation | Suggested starting point |
| --- | --- |
| Explain an existing method or fix a typo | Ordinary conversational request |
| Local reproducible bug | Compact contract with reproduction and regression verification |
| Feature within a module | Compact or expanded contract, depending on ambiguity |
| Change spanning API, SDK and frontend | Expanded contract with explicit compatibility and integration checks |
| Architecture refactor | Approved specification plus task contract and behavior-preservation checks |
| Long autonomous execution | Explicit evidence, authority, iteration and stopping conditions; external controls where needed |

The cost of a contract is not just additional tokens. It takes human time to formulate requirements, may increase execution time, and can restrict otherwise reasonable implementation choices. For simple interactive work, conversation itself is often a cheaper way to resolve uncertainty.

Conversely, contracts become more valuable when a mistake is expensive, the agent has greater autonomy, the task crosses system boundaries, or another engineer must review the result without having observed the agent's work.

## Common failure modes

- **Vague success conditions:** “Make it robust” leaves the actual standard unresolved. Identify observable outcomes instead.
- **Overprescription:** requiring specific classes, methods and intermediate steps without an architectural reason limits the agent's ability to adapt to the actual repository.
- **Scope creep:** allowing unrestricted cleanup makes the diff harder to review and introduces unrelated risk.
- **Confusing verification with acceptance:** a green suite does not establish behavior that the suite never tests.
- **Unenforced safety rules:** natural-language restrictions are not substitutes for permissions and isolation.
- **Duplicated or contradictory instructions:** copying stable project rules into every task can produce conflicting versions of the same requirement.
- **Unreviewable completion:** a success claim without relevant evidence transfers the verification burden back to the human reviewer.
- **Excessive ceremony:** seven headings and a lengthy report for a trivial change can cost more than they save.

An optional practical exercise is to take your next real bug or feature and express it first as an ordinary request, then as a compact four-element contract. Compare which decisions remain implicit and which checks would make the result reviewable. No separate project or laboratory is needed.

## Core takeaway

Prompt engineering asks how to communicate with a model to obtain a useful result. Prompt contracts emphasize the conditions of delegation and acceptance. They overlap; a prompt contract is one way of applying prompt engineering to agentic work, not an unrelated discipline.

The goal is not to maximize prompt length. It is to make the intended outcome, authority, boundaries and evidence sufficiently explicit for the level of autonomy and risk involved. Leave implementation decisions to the agent where appropriate, keep meaningful product and architectural decisions under human control, and enforce critical boundaries outside the model.

## Sources / Further reading

Public sources rechecked on 1 December 2026. Vendor documentation is evolving; the principles here do not depend on specific CLI versions or flags.

- OpenAI, [Prompting — ChatGPT Learn](https://learn.chatgpt.com/docs/prompting). Rechecked 1 December 2026. Practical Codex workflows for bug fixes, implementation and verification.
- OpenAI, [Using Goals in Codex](https://developers.openai.com/cookbook/examples/codex/using_goals_in_codex). Rechecked 1 December 2026. A six-part framework for sustained goal-oriented work, including evidence and blocked stopping conditions.
- Anthropic, [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices). Rechecked 1 December 2026. Context, verification, reusable instructions and harness-enforced controls.
- Vincent Schmalbach, [Software Delegation Contracts: Measuring Reviewability in AI Coding-Agent Work](https://arxiv.org/abs/2606.17099), arXiv:2606.17099, 14 June 2026. Pilot empirical evidence on reviewability; abstract and reported results rechecked 1 December 2026.
