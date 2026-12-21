---
title: "Requesting, Checking and Repairing Changes"
tags:
  - ai-engineering
  - coding-agents
  - verification
  - code-review
  - feedback-loops
last_verified: 2026-11-28
---

# Requesting, Checking and Repairing Changes

[Learning roadmap](../../ROADMAP.md)

Requesting, checking and repairing changes is the cycle of directing a coding agent to change a codebase, verifying the result against the intended behaviour, and correcting problems until the change is suitable for acceptance.

When working with Codex or Claude Code, you are not necessarily the author of the implementation, but you remain responsible for deciding whether it is appropriate. The important shift is from controlling how every line of code is written to controlling the transition from the current state of the codebase to the desired state.

This is not a new software development methodology. It applies familiar engineering practices to a workflow in which an agent can inspect code, implement changes, run checks and respond to feedback. Both [Claude Code best practices](https://code.claude.com/docs/en/best-practices) and the [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) emphasize verification as part of agent work rather than treating code generation as the end of a task.

## The feedback loop

The basic workflow is:

```text
Current codebase
       |
       v
Request a change
       |
       v
Implement the change <---------+
       |                       |
       v                       |
Check the result ---- fail --> Repair
       |
      pass
       |
       v
Review and decide whether to accept
```

The agent can perform much of the implementation, checking and repair loop independently. The engineer defines the intended outcome, chooses meaningful constraints and decides whether the available evidence is sufficient to accept the result.

Passing a check does not prove that the entire change is correct. It only provides evidence about the properties that the check actually examines.

## Requesting changes

### Describe the desired behaviour, not just the symptom

Consider an illustrative Symfony API consumed by a Nuxt frontend. Users can add articles to their favourites. Adding the same article twice produces an HTTP 500 response.

A reasonable initial request is:

> Fix the error when adding an article to favourites twice.

An agent might solve this by catching a database exception, checking whether the record already exists, returning `409 Conflict`, returning success or preventing repeated requests in the frontend.

These approaches can all remove the visible error, but they do not have the same business meaning. The request leaves the agent free to decide how the system should behave, rather than merely how to implement that behaviour.

A more useful request would be:

> Make adding an article to favourites idempotent.
>
> Repeated requests must return a successful response without creating duplicate records. Concurrent requests must not create duplicates either.
>
> Preserve the existing API response structure and authorization behaviour.
>
> Add appropriate regression tests and run the relevant test suite.

Idempotency here means that repeating the operation does not create additional favourite records. Returning a successful response on repetition is a separate, explicit API requirement; idempotency by itself does not require identical HTTP responses.

The second request specifies observable behaviour, compatibility constraints and verification. It leaves the agent free to discover the relevant files and choose an implementation consistent with the project.

### Four useful aspects of a request

| Aspect | What it establishes | Example |
|---|---|---|
| Intent | Why the change matters | Repeated requests should not cause an error. |
| Expected behaviour | What the system should do afterwards | Return success and keep one favourite record. |
| Constraints | What must remain true | Preserve the API contract and authorization. |
| Verification | How to establish that the change works | Add regression tests and check the relevant API scenarios. |

These are considerations, not a mandatory prompt template. A simple task may need only one sentence. A risky change may need explicit requirements for all four.

### A task is not an implementation plan

Compare these two instructions:

> Prevent duplicate favourite records and preserve the existing API contract.

> Open FavouriteService.php, inject FavouriteRepository, introduce a findExistingFavourite() method and call it before persist().

The first describes a problem to solve. The second prescribes a specific implementation, including speculative file and method names. It also risks imposing an incorrect solution: checking for an existing record before inserting does not by itself prevent concurrent requests from racing.

A useful default is to let the agent investigate and choose local implementation details. Prescribe a particular design when there is an actual architectural reason to do so, not merely because it makes the task sound more precise.

| Decision | Typical responsibility |
|---|---|
| Business behaviour and compatibility requirements | Engineer |
| Architectural constraints | Engineer, possibly with agent assistance |
| Finding affected code and choosing local implementation | Agent, within agreed constraints |
| Writing tests and running checks | Agent, with meaningful criteria |
| Final acceptance | Engineer |

These boundaries are flexible. Delegating a design decision deliberately is different from leaving an important requirement accidentally ambiguous.

## Design verification before implementation

Whenever practical, establish how the intended result can be checked before the agent starts writing code. Otherwise, the tests may simply reflect the implementation that the agent happened to choose.

Suppose the agent implements the favourites change using this simplified PHP code:

```php
if ($repository->exists($user, $article)) {
    return;
}

$repository->add($user, $article);
```

A sequential regression test may pass: the first request adds the record and the second finds it. But two concurrent requests can interleave differently:

```text
Request A                   Request B
---------                   ---------
exists() -> false
                            exists() -> false
INSERT
                            INSERT
```

Both requests observe the same initial state. Without an appropriate database constraint or another effective concurrency mechanism, duplicate records may be created. With a unique constraint, the second insert may instead fail unless the implementation handles that conflict appropriately.

The code can be readable, the sequential tests can pass, and the original requirement can still be unmet. The point is not to prescribe a particular database solution, but to show why verification must follow the requirements rather than merely confirm the chosen implementation.

[Google's engineering guidance on code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) treats concurrency and the quality of tests themselves as review concerns. These remain important when an agent writes both the implementation and its tests.

### Acceptance criteria for the example

| Scenario | Expected result |
|---|---|
| First addition | Successful response; one record exists. |
| Repeated addition | Successful response; still one record. |
| Concurrent additions | Successful responses; still one record. |
| Unauthorized request | Existing authorization behaviour is preserved. |
| Nonexistent article | Existing API behaviour is preserved. |

This matrix gives the agent a clearer target without prescribing test classes, methods or fixtures. The engineer does not need to write every test personally, but should understand what the tests are intended to demonstrate.

A concurrency test must actually exercise the relevant concurrent behaviour to provide evidence about it. A test that sends two sequential requests cannot establish concurrency safety. Conversely, even a passing concurrent test is not a proof of correctness for every possible interleaving; implementation review and database invariants still matter.

All examples in this note are illustrative. No application was built, no tests were executed, and no specific agent outcome was measured during the learning session.

## Let the agent close the feedback loop

Without delegated verification, the workflow often looks like this: the engineer requests a change, the agent writes code, the engineer runs checks, finds a failure and sends another request. The engineer becomes the intermediary for every iteration.

A more autonomous workflow lets the agent implement the change, run relevant checks, inspect failures, repair the implementation and rerun the checks before presenting the result. The engineer then reviews the outcome and its evidence.

Useful feedback can come from PHPUnit, PHPStan, TypeScript checks, Vitest, build output, HTTP responses or the state of a running application in a browser. Which checks matter depends on the change and the tools available in the environment.

For example, a natural instruction to an agent is:

> Implement the requested behaviour and run the relevant regression tests. If a check fails, investigate the cause, correct the implementation and rerun the affected checks. Report the changes, the checks actually performed and any remaining limitations.

The [Claude Code best practices](https://code.claude.com/docs/en/best-practices) recommend giving the agent a way to verify its work, such as tests or other observable evidence. The benefit is that the agent can use feedback from the environment instead of relying entirely on its own judgment of the generated code.

The important limitation is that an agent can only react to the feedback it receives. A successful typecheck does not demonstrate that a Nuxt component works correctly in a browser. A passing PHPUnit suite does not establish that an API is free of race conditions. The quality and coverage of the verification signal matter more than the number of iterations.

## Checking changes at different levels

The following is a practical extension of the feedback-loop model, not a separate review procedure tested during the session.

| Check | What it helps establish | What it cannot establish on its own |
|---|---|---|
| Diff inspection | Which tracked code changed and whether the scope looks appropriate | Correct runtime behaviour |
| Code review | Design, correctness, maintainability, security and missing edge cases | That the code actually runs successfully |
| Automated tests and static checks | Specific tested behaviours and enforced rules | Untested requirements or all runtime conditions |
| Running application | Observable behaviour in a particular environment | Correctness across all inputs and environments |

These checks complement one another. A small copy change may need only a diff inspection. A shared component change may require checking affected consumers. An authorization change deserves closer review of allowed and denied cases.

An agent's completion summary is useful for navigating the result, but it should not replace the underlying evidence. Distinguish checks actually executed from checks merely suggested or blocked by missing dependencies, credentials or environment setup.

## Repairing changes without losing the original intent

Repair is another iteration of the same feedback loop. The goal is not simply to make a failing check green, but to resolve the discrepancy between the actual behaviour and the intended behaviour.

For the favourites example, suppose review finds that the implementation handles sequential duplicates but leaves a race condition. A focused repair request could be:

> The implementation handles repeated sequential requests, but the existence check and insertion can race. Revisit the solution so concurrent requests satisfy the original requirements. Preserve the API contract and authorization behaviour. Add or improve the relevant verification and rerun the affected checks.

This identifies the problem without unnecessarily prescribing the fix. It also preserves the original constraints, which might otherwise be lost during subsequent iterations.

Avoid weakening assertions, removing inconvenient tests or changing requirements merely to obtain a passing result. Tests can themselves be incorrect, of course, but changing a test should be justified by the intended behaviour rather than by the need to make a check pass.

If the agent repeatedly fails, reconsider whether the requirement, available feedback or chosen implementation is the problem. A focused investigation, a different approach, a separate review or reverting the unsuitable change may be more useful than another broad request to fix everything.

A separate reviewer agent may provide a fresh perspective, but its output is another source of review findings, not a guarantee of independent correctness. Final acceptance still depends on the engineer's judgment and the available evidence.

## Put recurring expectations in project instructions

There is no need to repeat every engineering convention in every prompt. Codex supports project instructions through `AGENTS.md`; Claude Code uses `CLAUDE.md`. Common expectations can live in the project's persistent instructions while task-specific requirements remain in the task itself.

For example:

```markdown
## Implementation rules

- Preserve public API contracts unless explicitly requested.
- Follow existing architectural conventions.
- Avoid unrelated refactoring.
- Add regression tests for bug fixes.

## Verification

- Run relevant tests after behavioural changes.
- Do not weaken existing assertions to make tests pass.
- Report checks that could not be executed.
```

These instructions communicate expectations. They are not technical enforcement. Where a rule must be enforced, use appropriate mechanisms such as required CI checks, hooks or branch protection. The exact strength of enforcement depends on the configuration and whether checks can be bypassed.

Keep the instructions relevant and avoid turning them into a large collection of rules that have little bearing on ordinary tasks.

## Match the effort to the risk

The same process does not require the same amount of ceremony for every task.

| Change | Reasonable starting approach |
|---|---|
| Typo or small copy change | Short request and diff inspection. |
| Filters unexpectedly reset during Nuxt navigation | Reproduction steps, expected behaviour and focused verification. |
| Symfony API behaviour change | Explicit contract, regression cases and review of affected code. |
| Shared UI library change | Verify relevant consumers, compatibility and actual UI behaviour. |
| Authorization change | Clear security requirements, positive and negative scenarios, and careful review. |

For small changes, a separate reviewer agent, a detailed implementation plan and a full local test run may add more cost than value. For high-risk changes, a short ambiguous request followed by an unexamined success message is not enough.

In a monorepo, the scope of verification should account for dependencies between packages and applications, not just the directory where the agent edited files. This does not mean every task must rebuild everything; choose checks based on the likely impact and the project's required CI policy.

## Key takeaways

- Specify the desired outcome and meaningful constraints rather than unnecessarily dictating implementation details.
- Decide what evidence would demonstrate success before implementation where practical.
- Let the agent perform relevant checks and repairs when the environment supports them.
- Review the evidence, including the quality of the tests, rather than relying on a successful completion message.
- Scale verification and review effort with the risk and reach of the change.
- Retain human responsibility for requirements, trade-offs and acceptance.

## Sources / Further reading

The following public sources were referenced in the learning session on 28 November 2026. The verification date in the frontmatter reflects that session's reported source check, not a new verification during note creation. Vendor documentation may change over time.

- Anthropic, [Claude Code — Best practices](https://code.claude.com/docs/en/best-practices). Verification criteria, feedback loops and project instructions.
- OpenAI, [Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide). Agent autonomy, implementation and verification. This is model-specific guidance, not a guarantee of identical behaviour across all Codex versions.
- Google Engineering Practices, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html). Established review principles, concurrency and test quality.

The session explored requesting changes, designing verification and delegating feedback loops in detail. Checking, repairing, independent review and acceptance were introduced but not studied through separate follow-up lessons. The brief guidance on those subjects above is a synthesis of the discussed principles, not a claim of experimentally demonstrated results.
