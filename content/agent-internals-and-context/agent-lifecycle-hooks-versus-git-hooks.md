---
title: "Specification-based delivery — Agent lifecycle hooks versus Git hooks"
tags:
  - ai-engineering
  - specification-based-delivery
  - agent-hooks
  - git
  - verification
last_verified: 2026-12-02
---

# Agent lifecycle hooks versus Git hooks

[Learning roadmap](../../ROADMAP.md)

Agent lifecycle hooks are callbacks triggered by events in an AI coding agent's execution. Git hooks are callbacks triggered by Git operations. The distinction matters because an agent can produce substantial changes, skip verification and return a final answer without ever creating a commit. A Git hook alone cannot catch that behavior at the point where it happens.

In specification-based delivery, hooks help turn selected project requirements into automatically invoked checks rather than relying entirely on the model to remember instructions. They complement ordinary tests, repository policies and human review; they do not replace them.

## 1. The mental model: instructions, execution and enforcement

Consider three different boundaries:

| Boundary | Mechanism | What it controls |
|---|---|---|
| Agent execution | Agent lifecycle hooks | Actions and feedback during an agent's work |
| Repository operations | Git hooks | Commits, pushes and other Git operations |
| Shared delivery | CI and branch protection | Whether changes satisfy requirements for integration |

An `AGENTS.md` instruction tells an agent what it should do. A hook arranges for a check to run when a particular event occurs. A protected branch can require independent verification before accepting changes.

These are complementary layers. An instruction provides meaning and context; a hook provides an execution mechanism; an appropriately protected delivery gate provides enforcement outside the agent's immediate control.

## 2. A concrete example: implementing a Symfony endpoint

Suppose a feature specification contains the following acceptance criteria:

```markdown
## Acceptance criteria

- The endpoint requires authentication.
- Users can access only their own resources.
- The response matches the OpenAPI contract.
- Functional tests cover unauthorized access.
```

Without agent hooks, you might add the following instructions to `AGENTS.md`:

```markdown
Before completing an implementation task:

- Run the relevant functional tests.
- Validate the OpenAPI contract.
- Review all acceptance criteria.
- Report verification results.
```

This is a useful starting point. However, the agent might run only a subset of the tests, overlook a contract change, misunderstand a failure or finish without running verification. If you have asked it to leave changes uncommitted for review, a `pre-commit` hook never fires.

With a lifecycle hook, the runtime can invoke a verification script when the agent attempts to finish its response. If the check fails, the hook can return actionable feedback and request another agent pass.

```text
Specification
    ↓
Agent implements changes
    ↓
Stop event → verification script
    ├── Pass → allow response to finish
    └── Fail → feedback → agent investigates → verify again
```

The improvement is not that the hook understands the business requirements better than the agent. It is that the decision to invoke a defined check has moved from model behavior into an explicit execution mechanism.

The hook still needs a meaningful verifier. OpenAPI syntax validation alone does not prove that the endpoint matches the contract, and passing authentication tests does not establish that every ownership rule is correct. The tests and contract checks need to encode the relevant behavior.

This is an illustrative scenario, not an experiment executed against a real Symfony application.

## 3. Where each mechanism operates

A simplified sequence looks like this:

```text
Agent session begins       → SessionStart
User submits a request     → UserPromptSubmit
Agent requests a tool      → PreToolUse
Tool finishes              → PostToolUse
Agent attempts to finish   → Stop

Git commit                 → pre-commit
Git push                   → pre-push
Pull request / merge       → CI and branch protection
```

Tool execution may repeat many times within a turn. Git operations may occur inside an agent turn, before it, or afterwards. These are separate event systems, not a mandatory chronological pipeline.

| Question | Agent hooks | Git hooks | CI and branch protection |
|---|---|---|---|
| What triggers them? | Agent runtime events | Git events | Configured platform events and integration rules |
| Can they inspect uncommitted work? | Yes, if accessible | Yes, when a relevant Git operation runs | Typically checks submitted revisions |
| Can they prevent an agent action before it happens? | Some events can | Only relevant Git operations | Not arbitrary local actions |
| Can they directly request another agent pass? | Supported by certain events | No native agent continuation protocol | No native agent continuation protocol |
| Do they work for human-only development? | Not outside the agent runtime | Yes | Yes |
| Are they portable across agent products? | Adapters are product-specific | Generally yes | Independent of the coding agent |

Git hooks remain valuable. For example, `pre-commit` can reject a commit that fails a local check; `pre-push` can run a broader verification step. Server-side Git hooks also exist, so Git hooks are not exclusively local. See the [Git hooks manual](https://git-scm.com/docs/githooks).

Local checks should not be confused with an independent security boundary. Git explicitly allows bypassing `pre-commit` using `--no-verify`. GitHub branch protection can require successful status checks and reviews before merging, but the actual strength depends on permissions, bypass settings and the integrity of the checks themselves. See [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).

## 4. How agent lifecycle hooks work

A typical hook registration has three parts:

- **Event:** the runtime event at which the callback is invoked.
- **Matcher:** an optional filter for relevant occurrences of that event, where supported.
- **Handler:** the operation to execute, such as a script that checks a policy.

For an engineer familiar with Symfony's Event Dispatcher, the analogy is an event listener. The important difference is that the events describe agent execution, and some handlers can influence what the runtime does next.

An illustrative registration might read:

```text
Event: PreToolUse
Matcher: Edit | Write
Handler: check-edit-permission
```

This is conceptual notation, not portable configuration. Tool names, matcher syntax and the coverage of editing through shell commands or other tools must be checked for each agent.

### Relevant lifecycle events

The [Claude Code hooks reference](https://code.claude.com/docs/en/hooks) and [Codex hooks documentation](https://learn.chatgpt.com/docs/hooks) describe the following useful events. This is a selected list, not an exhaustive compatibility matrix.

| Event | Potential use in specification-based delivery |
|---|---|
| `SessionStart` | Supply the active specification or session context |
| `UserPromptSubmit` | Examine the request or attach relevant task context |
| `PreToolUse` | Reject a covered operation that violates a policy |
| `PostToolUse` | Inspect an action's result and provide feedback |
| `SubagentStop` | Request further verification from a delegated agent |
| `PreCompact` | Preserve important task context before compaction |
| `Stop` | Check whether implementation verification is complete |
| `SessionEnd` | Perform cleanup or save session information |

Identical event names do not guarantee identical behavior. Matchers, tool coverage, available input fields, execution environments and error handling differ. In particular, session-end cleanup is not a reliable implementation approval gate.

### Input and output

A command handler can receive event information as JSON on standard input. For example, the following is a deliberately abbreviated payload rather than a complete schema:

```json
{
  "session_id": "abc123",
  "cwd": "/workspace/project",
  "hook_event_name": "Stop",
  "stop_hook_active": false
}
```

The handler can use the current directory and task state to decide which independent checks to invoke. The result is communicated using the runtime's documented output protocol.

For example, both current Codex and Claude Code documentation describe a blocking `Stop` response with this shape:

```json
{
  "decision": "block",
  "reason": "The authorization tests are failing. Fix the failures before completing the implementation."
}
```

In this context, blocking means requesting continued work rather than permanently rejecting the task. Codex turns the reason into a continuation prompt. Claude Code also documents a feedback-oriented `additionalContext` mechanism for ordinary guidance at `Stop`. See the respective `Stop` sections in the official references.

Do not assume that a nonzero exit code from an existing test script automatically has the desired runtime effect. A hook adapter should translate verification results into the specific event's supported response.

### Feedback loops and termination

A hook can close the feedback loop between an agent's action and its consequences. Instead of asking the engineer to notice a failed test and send another prompt, a runtime can deliver the failure directly to the agent.

A useful response distinguishes an actual implementation failure from an unavailable prerequisite. For example, a failing ownership assertion may justify a repair attempt; an inaccessible test database may require a blocker report rather than repeated code changes.

`stop_hook_active` helps identify an already-continued turn. It is not proof of completion or a complete retry counter. Use bounded retries, meaningful diagnostics and an explicit exit condition. If verification remains incomplete, the agent should report that fact instead of claiming success.

## 5. Hooks as gates between specification artifacts

Specification-based delivery separates decisions about what to build from the implementation and verification of those decisions. Hooks can support that separation by checking conditions at appropriate points.

The following is an illustrative engineering workflow, not a built-in Codex or Claude Code state machine:

| Stage | Example gate |
|---|---|
| Specification | Required artifact and sections exist |
| Clarification | Critical open questions have been resolved |
| Implementation plan | Plan references the agreed specification |
| Implementation | Covered modifications stay within permitted scope |
| Verification | Relevant acceptance and contract checks pass |
| Delivery | Required independent integration checks pass |

A lifecycle event is not itself a delivery stage. For example, `Stop` can happen while the agent is asking a clarification question, and `PreToolUse` can happen during exploratory research. A gate needs task context to distinguish these situations.

If a team actually needs explicit workflow state, a small state record might look like this:

```yaml
specification: docs/specs/content-library.md
status: approved
implementation_allowed: true
```

A pre-action check could consult such a record before allowing production-code edits. But the record has evidentiary value only if the authorization behind it is trustworthy. If the agent can simply write `status: approved`, the gate does not enforce human approval.

**Checking an approval and possessing the authority to grant approval are different things.** Keep approval in an appropriately protected workflow or human-controlled system when it matters. Also account for the possibility that the specification changes after approval; approval should refer to the relevant revision.

Not every task needs machine-readable workflow state. For a small change, explicit instructions and a normal review may be sufficient.

## 6. What deterministic verification does and does not mean

Hooks can make invocation of a check predictable within their documented event coverage. That does not make the entire agent workflow deterministic.

| Check | Nature of the check |
|---|---|
| Required specification file exists | Mechanical |
| JSON conforms to a schema | Mechanical |
| TypeScript typecheck passes | Programmatic |
| Functional tests pass | Programmatic, dependent on test environment and coverage |
| Specification is logically consistent | Semantic judgment |
| Implementation meets all business expectations | Broader semantic and behavioral evaluation |

A deterministic predicate can be evaluated consistently given the same relevant inputs and environment. Real test suites may still have flaky tests, changing dependencies or nondeterministic infrastructure. The agent's subsequent repair decisions remain model-dependent.

Claude Code also supports model-based hook handlers. Such a handler may be useful for evaluating whether a response addresses the specification, but invoking an LLM automatically does not turn its judgment into a deterministic assertion. See the [Claude Code hooks reference](https://code.claude.com/docs/en/hooks).

Prefer executable assertions for hard invariants. Use semantic review for questions that cannot be reduced to trustworthy mechanical rules. Retain human judgment for ambiguous requirements, business trade-offs and approval.

## 7. A portable architecture for a monorepo

Avoid implementing your business verification logic separately for Codex, Claude Code and Git. Put the checks behind shared, independently runnable scripts and keep the integrations thin.

For example, a Symfony API, Nuxt frontend, SDK and shared component library might use this structure:

```text
repository/
├── AGENTS.md
├── docs/
│   ├── specs/
│   └── openapi.yaml
├── scripts/
│   ├── validate-spec.sh
│   ├── verify-contract.sh
│   └── verify-changes.sh
├── .claude/
│   └── settings.json
├── .codex/
│   └── hooks.json
├── .githooks/
└── .github/
    └── workflows/
```

These filenames are proposed architecture, not a claim that the scripts already exist or are built-in commands. The `.githooks` directory also requires Git configuration or another installation mechanism; its presence alone does not activate hooks.

The runtime-specific adapter decides when to call the script, supplies the appropriate context and translates the outcome into the expected protocol. Git and CI can use the same underlying checks while applying different scope and trust requirements. A staged-change check, a working-tree check and a CI check of a submitted revision should be explicit about what they inspect.

For local Codex, the documented project hook location is `.codex/hooks.json` in trusted project layers. New or modified non-managed hook definitions require review and trust before they run. The current CLI exposes `/hooks` for this purpose. Claude Code documents project-level configuration in `.claude/settings.json`, among other configuration scopes. Consult the current product references before writing adapters; configuration and trust behavior evolve.

The benefit is portability: the team retains the verification logic even if an agent product changes its event names or a developer does not use an agent at all.

### Example task instruction

A natural instruction to either agent could be:

```text
Implement the approved specification. Use the existing repository
verification scripts rather than creating duplicate checks.

Run the relevant checks before reporting completion. Treat a failing
check as feedback, not permission to weaken the acceptance criteria.
If a prerequisite is unavailable, report the blocker and which checks
could not run. Do not mark the specification approved yourself.
```

This instruction complements hooks. It explains the intent behind the checks, which the handler's pass/fail protocol alone cannot communicate.

## 8. Failure modes and trade-offs

**Confusing a response boundary with task completion.** A `Stop` event can occur during clarification or analysis. Expensive verification should be conditional on the actual task and changed state.

**Treating post-action validation as prevention.** A `PostToolUse` callback cannot retroactively prevent a file modification. If the action must be prevented, enforce the constraint before it occurs or at a stronger permission boundary.

**Assuming complete coverage.** Blocking a named editing tool does not necessarily block shell commands, other tools or external processes that write files. Hooks are not substitutes for sandboxing and permissions.

**Assuming every hook failure blocks.** Runtime behavior varies by event and response protocol. Test the adapter's success, rejection, timeout and unexpected-error cases. An advisory callback may not enforce anything.

**Creating endless repair loops.** Bound retries and distinguish test failures from infrastructure problems. Never silently convert a failed verification into a passing delivery result.

**Allowing the agent to weaken its verifier.** If the same agent can rewrite the tests, hook policy or approval record to avoid failure, a passing check is weaker evidence. Protect important policies independently and review changes to tests and verification scripts.

**Running too much verification too often.** A full test suite or model-based review after every edit can add substantial latency and cost. Prefer cheap targeted feedback during implementation, broader verification at a meaningful stopping point and authoritative checks in CI.

**Trusting arbitrary hook code.** Hooks can execute code in the surrounding environment. Review repository-provided hooks and their referenced scripts before enabling them, and limit their privileges. Do not treat hook output containing untrusted content as authoritative instructions.

## 9. Choosing the appropriate mechanism

| Desired outcome | Starting mechanism |
|---|---|
| Agent understands project architecture and invariants | `AGENTS.md` |
| Agent knows a reusable methodology | Skill or documented workflow |
| Agent receives immediate feedback on a prohibited action | `PreToolUse` where coverage permits |
| Agent verifies relevant work before finishing | Conditional `Stop` hook |
| Commits satisfy fast local quality checks | `pre-commit` |
| Shared branch accepts only independently verified changes | Required CI checks and branch protection |
| A business or architectural decision is approved | Authorized human review |

Start with reliable, manually runnable tests and verification commands. Keep existing Git and CI controls. Add agent hooks where a recurring problem occurs specifically during agent execution: premature completion, omitted verification or unauthorized stage transitions.

For example, if agents already run the correct tests consistently and CI catches the remaining failures, a custom `Stop` hook may offer little benefit. If they repeatedly return unverified changes for human review, a focused completion check may save repeated prompting and review time.

An optional small evaluation is to run the same implementation task with and without a single completion hook. Observe whether it runs on the intended event, provides usable feedback on an intentional failure, allows normal clarification responses, and terminates correctly when a prerequisite is unavailable. Also inspect whether the expected independent delivery checks still run. This is a suggested evaluation, not a completed experiment.

The goal is not to automate every decision. It is to place reliable feedback and enforcement at the earliest useful boundary while preserving independent delivery controls.

## Sources / Further reading

Official documentation rechecked on 2026-12-02:

- Anthropic, [Claude Code — Hooks reference](https://code.claude.com/docs/en/hooks). Lifecycle events, configuration, handler protocols and continuation behavior.
- OpenAI, [Codex — Hooks](https://learn.chatgpt.com/docs/hooks). Local hook discovery, trust, matching, event inputs and outputs, and continuation behavior.
- Git, [githooks manual](https://git-scm.com/docs/githooks). Client-side and server-side hooks, exit behavior and bypass rules. The manual identifies its last substantive update as Git 2.54.0 (2026-04-20).
- GitHub, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). Required checks, review requirements and bypass settings.

The stage model and architectural recommendations in this note are independent illustrations.

The examples were not executed against a particular CLI release. The product documentation is a dated reference for the capabilities described, not evidence that every installed version or execution surface supports them identically.
