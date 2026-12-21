---
title: "GitHub and Review Workflows"
tags:
  - ai-engineering
  - github
  - git
  - code-review
  - coding-agents
last_verified: 2026-11-29
---

# GitHub and Review Workflows

[Learning roadmap](../../ROADMAP.md)

A pull request (PR) is a proposal to integrate a set of changes into a shared codebase. A review workflow is the process by which those changes are examined, tested, discussed, revised and accepted. In AI-assisted engineering, this matters because an agent can produce code much faster than a team can necessarily understand or validate it.

Think of development as two related processes: **code production** and **code acceptance**. Codex or Claude Code can perform much of the first process. The second requires evidence, engineering judgment and an explicit decision about whether the changes belong in the product.

The useful unit of productivity is therefore not generated code, but a **verified and accepted change**.

## The pull request as a boundary

Imagine a Symfony API and a Nuxt application. We ask an agent to add content archiving. Without an organized workflow, the agent implements the feature, reports success and the changes are integrated with little independent scrutiny.

With a review workflow, the same task follows a different path:

```text
Task / specification
        |
        v
Agent implements changes on a feature branch
        |
        v
Pull request
        |
        +-- CI checks
        +-- AI review (optional)
        +-- Human review
        |
        v
Requirements satisfied? -- No --> Fix, push, review again
        |
       Yes
        |
        v
Merge into main
```

The checks need not run sequentially. What matters is that creating the change and accepting it are separate activities. The agent can prepare the implementation and evidence without being authorized to merge it.

Git stores commits, branches and their history. GitHub adds a collaboration and policy layer around those objects.

| Git | GitHub pull request |
| --- | --- |
| What changed between commits or branches? | What change is being proposed and why? |
| What is the commit history? | What feedback and decisions were recorded? |
| Can the branches be merged technically? | Have the requirements for merging been met? |
| What files changed? | What checks ran and who reviewed the changes? |

A PR brings together the description, commits, diff, comments, reviews, check results and merge status. See [GitHub: Pull requests](https://docs.github.com/en/pull-requests/reference/pull-requests).

An agent's chat message saying that implementation is complete and all tests pass is not a substitute for this shared record. Other engineers need access to the actual changes, relevant context and verifiable evidence.

## What a PR diff actually shows

GitHub PRs use a three-dot comparison, which focuses on the changes introduced by the feature branch relative to a common ancestor rather than simply subtracting one branch's current file tree from the other.

```text
A --- B --- C --- D   main
       \
        E --- F      feature/archive
```

Here the merge base is B. The conceptual PR diff is B to F. C and D were introduced on main and are not part of the agent's proposed change.

A similar comparison locally is:

```bash
git fetch origin
git diff origin/main...HEAD
```

This assumes the feature branch is checked out and `origin/main` is the intended base. GitHub's PR and Compare views can use different merge-base snapshots, so the command is not guaranteed to reproduce the displayed PR exactly after the base branch moves. Use the actual PR diff when that distinction matters. See [GitHub: Branches](https://docs.github.com/en/pull-requests/reference/branches) and [Pull requests](https://docs.github.com/en/pull-requests/reference/pull-requests).

The important consequence is that reviewing the proposed change and verifying its integration are different tasks. A feature may look correct relative to B but interact incorrectly with changes C and D. CI can test a simulated merge result when configured to do so; a successful test on the feature branch alone does not establish compatibility with the latest base.

## Reviewable changes

A reviewable change is one that another engineer can understand, evaluate and accept without disproportionate effort. It is a quality of the proposed change, not a GitHub feature or a fixed number of lines.

Agents weaken the natural limit that implementation time used to place on the volume of code arriving for review. This can move the bottleneck from writing code to understanding and validating it.

Consider these invented numbers, intended only to illustrate the mechanism:

| Workflow | Implementation | Review | Total |
| --- | ---: | ---: | ---: |
| Traditional | 120 min | 30 min | 150 min |
| AI-assisted | 15 min | 90 min | 105 min |

Implementation becomes eight times faster, but the overall process is only about 1.43 times faster. This is not a measured productivity result or a prediction that AI necessarily increases review time. It illustrates why optimizing generation time alone is insufficient.

### Example: one large module versus focused changes

Suppose the agent receives this task:

```text
Implement the content library module, including the backend API,
SDK, frontend, shared components and tests.
```

It might return a PR with 2,840 added lines, 420 deleted lines, 47 changed files and passing CI. These are illustrative numbers, not an actual PR.

The reviewer now has to assess API behavior, SDK contracts, UI logic, component reuse, architecture and tests at the same time. A mistaken API design can invalidate work across all the other layers.

A possible alternative is to organize the same work into focused changes:

| PR | Purpose | Review focus |
| --- | --- | --- |
| 142 | Define the content library API contract | OpenAPI, data model and permissions |
| 143 | Implement the API | Symfony endpoints and integration tests |
| 144 | Add SDK support | Types, client methods and contract compatibility |
| 145 | Implement the UI | Nuxt pages and shared components |

The main benefit is that the contract can be reviewed before the agent builds the rest of the implementation around it. Each change has a more understandable purpose. If merged independently, each must leave the system in a valid, compatible state.

This is not a rule that all work must be split by technical layer. A small vertical slice spanning the API, SDK and UI may be easier to understand because it demonstrates a complete user-visible behavior. Choose boundaries based on dependencies, risk and what the reviewer needs to understand, not an arbitrary line limit.

Google's [Small CLs](https://github.com/google/eng-practices/blob/master/review/developer/small-cls.md) guidance favors conceptually focused changes, keeping related tests with the behavior they verify, separating substantial unrelated refactoring, and avoiding intermediate changes that break the build. A CL (changelist) is the unit of proposed change in Google's terminology.

Splitting is excessive when it creates more coordination and repeated review than it saves, or when a change cannot be understood without its associated tests or closely coupled behavior. A large mechanical change may also be easier to review than a small but subtle authorization change.

## The PR as a package of engineering evidence

A useful PR should answer four questions. This is a practical framework for working with agents, not an official GitHub taxonomy.

| Element | Question |
| --- | --- |
| Intent | What problem are we solving? |
| Implementation | How did we solve it, and what decisions matter? |
| Evidence | How do we know the result works? |
| Risk | What could break, and what remains uncertain? |

A weak agent-generated description might say:

```markdown
## Summary
Implemented archive functionality, updated the API, added tests
and improved error handling.

## Testing
All tests passed.
```

This mostly repeats information that is visible in the diff. It tells the reviewer little about expected behavior or the scope of verification.

A more useful description of the same hypothetical change is:

```markdown
## Purpose
Allow providers to archive content without permanently deleting it.

## Changes
- Add an archive API endpoint.
- Exclude archived content from the default listing.
- Preserve existing content assignments.

## Verification
- Archive endpoint integration tests: passed.
- Cross-organization access tests: passed.
- Existing listing tests: passed.
- Manual frontend verification: not performed.

## Review focus
Check whether existing assignments should remain accessible
once their content has been archived.

## Out of scope
Restore functionality and frontend changes.
```

The reported results above are hypothetical. In real work, the agent should identify the commands and outcomes it actually observed, distinguish failures or skipped checks from successes, and avoid claiming verification it did not perform.

A PR description is still a claim, even if it is well written. The actual diff, check logs and reproducible tests provide stronger evidence. Tests themselves need review: they can encode an incorrect requirement, fail to exercise an edge case or be weakened by the implementation agent.

If a business decision such as access to archived content is unresolved, an agent should surface it rather than silently decide that passing tests make its interpretation correct.

## Asking an agent to prepare a PR

The instruction should describe the required outcome and handoff, not unnecessarily prescribe variable names, classes or implementation files.

```text
Implement the archive functionality described in the specification.

Keep the changes focused on this task. Avoid unrelated refactoring
and unnecessary changes to shared components.

Before opening a pull request:
- Review your complete diff.
- Run the relevant tests and static analysis.
- Remove temporary debugging code.
- Identify unresolved risks or assumptions.

Create a draft pull request explaining the purpose, implementation
decisions, verification results and areas requiring reviewer attention.

Distinguish verified behavior from assumptions. Do not claim that
checks passed unless you actually ran them.

Do not merge the pull request.
```

This preserves implementation flexibility while defining the expected quality of the handoff. Recurring expectations can live in repository instructions or a PR template rather than being repeated for every task.

### GitHub CLI, API and MCP

A coding agent with an installed, authenticated GitHub CLI and appropriate execution and repository permissions can use ordinary `gh` commands. MCP is not a prerequisite.

```bash
# Open a draft PR from the feature branch
# Requires a suitable branch and remote; may prompt for details or a push
gh pr create --draft

# Inspect the changes and metadata of a particular PR
gh pr diff 142
gh pr view 142
```

See the official CLI references for [create](https://cli.github.com/manual/gh_pr_create), [diff](https://cli.github.com/manual/gh_pr_diff) and [view](https://cli.github.com/manual/gh_pr_view).

GitHub APIs, MCP integrations and native agent integrations offer alternative interfaces. Choose the simplest one that provides the necessary access. Reading PRs, creating branches, posting comments and merging changes are distinct capabilities and should not automatically receive the same permissions.

A draft PR cannot be merged while it remains a draft. It is useful for sharing unfinished work without automatically requesting code-owner review. It is not a durable security boundary: an authorized actor can mark it ready. Enforce merge restrictions through repository permissions and rulesets, and avoid granting an agent bypass access merely for convenience.

## Three complementary types of review

| Type | Examples | Main purpose |
| --- | --- | --- |
| Automated checks | PHPUnit, PHPStan, ESLint, TypeScript, Vitest, builds | Validate explicit, repeatable requirements |
| AI review | Codex or Claude Code reviewing a diff and repository context | Identify possible defects and project-specific violations that are difficult to formalize |
| Human review | Developer, code owner, tech lead | Evaluate correctness, design, business meaning, risk and maintainability |

These categories overlap. An authorization regression may be detected by a test, an agent or a human. None of them proves correctness on its own.

Use deterministic tooling for formatting, types and other rules that can be checked reliably by machines. There is little value in repeatedly paying for AI to check PHP formatting when PHP-CS-Fixer already enforces it. AI review is more useful for questions such as whether a new Symfony endpoint omits an existing authorization requirement, or whether a change violates a contract across packages.

### Why human review still matters

Bacchelli and Bird's 2013 study, [Expectations, Outcomes, and Challenges of Modern Code Review](https://www.microsoft.com/en-us/research/publication/expectations-outcomes-and-challenges-of-modern-code-review/), examined modern review practices at Microsoft. It found benefits beyond defect detection, including knowledge sharing, team awareness and finding alternative solutions. Understanding the change was central to the process.

This study predates modern coding agents. It does not measure AI review accuracy or establish a specific human-versus-AI productivity effect. Its findings explain why defect detection alone is an incomplete definition of code review.

In the archive example, tests and AI can help examine tenant isolation, API contract compliance and regressions. Whether archived objects should remain accessible, whether the design solves the intended product problem, and whether the maintenance cost is acceptable require accountable engineering or product decisions.

The implementation agent may share assumptions with its own self-review. A separate review session can reduce this coupling but does not guarantee independent reasoning or comprehensive coverage. Treat AI findings as hypotheses to investigate, and absence of findings as absence of detected problems, not proof that none exist.

## Codex and Claude Code as GitHub reviewers

The following integration details were checked against vendor documentation on 29 November 2026. They describe documented capabilities, not integrations executed during this session.

| Capability | Codex Code Review | Claude Code Review (managed service) |
| --- | --- | --- |
| Request review in a PR | `@codex review` | `@claude review` |
| Automatic review | Supported with configuration | Supported with configuration |
| Review context | Repository and proposed changes | Repository and proposed changes |
| Review guidance | `AGENTS.md` | `REVIEW.md` in repository root; also consult the service documentation for `CLAUDE.md` context |
| GitHub feedback | PR review findings | PR review findings |

See [OpenAI: Review GitHub pull requests with Codex](https://learn.chatgpt.com/docs/third-party/github), [Custom Code Review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex), and [Anthropic: Set up Code Review for Claude Code](https://support.claude.com/en/articles/14233555-set-up-code-review-for-claude-code).

Both require appropriate integration setup and repository access. GitHub Actions-based agent automation is a separate deployment approach, not the same thing as enabling a managed PR review service. Do not assume a local agent subscription automatically covers hosted reviews, or that a mention works in every repository.

Anthropic's managed service documentation currently describes Team and Enterprise setup, separate usage-credit billing, no review on draft PRs, and manual or automatic triggers. Its manual trigger can enable subsequent reviews on new pushes to the same PR. This matters when estimating review cost. Check the current plan, trigger behavior and pricing before enabling the service widely.

For Codex, OpenAI recommends keeping review guidance concise and focused on repository-specific problems. Start with a few rules that address recurring meaningful mistakes rather than duplicating a linter configuration.

An illustrative rule might be:

```markdown
## Code review guidelines
- Flag new or modified provider-facing endpoints that fail to enforce
  the existing organization-level authorization boundary.
- Do not report formatting issues already enforced by CI.
- Explain the affected behavior and why the finding matters.
```

The syntax here is ordinary Markdown guidance, not executable configuration. Test such a rule against a known violation and a safe counterexample to see whether it produces useful findings without unnecessary noise.

## Quality gates and the feedback loop

A quality gate is an enforceable condition for accepting changes. GitHub rulesets and branch protection can require PR reviews, particular status checks and other merge conditions. `CODEOWNERS` identifies responsible reviewers for paths; requiring their approval needs an appropriate repository rule. Policies and bypass permissions must be configured deliberately. See [GitHub: Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets).

A reasonable starting workflow is to let the agent implement and self-check the change, open a PR, run CI, use AI review when helpful, and obtain accountable human approval before merging. If review finds a problem, the agent can investigate and repair it, rerun relevant checks and update the PR. The reviewer then assesses the new diff and verifies that the original issue was actually resolved. A resolved comment or old green check is not necessarily evidence about the latest revision.

Configure required checks and approval freshness to match the risks of subsequent pushes. Keep the ability to change enforcement rules or bypass them separate from ordinary agent permissions. A written instruction such as “do not merge” guides behavior but is not an access-control mechanism.

Avoid unnecessary process for a low-risk personal experiment. For a shared production repository, especially one handling sensitive data, authentication or shared infrastructure, stronger controls are justified. Start with reliable checks and human approval; add automated AI reviews selectively based on recurring review problems, cost and the quality of findings.

## Blast radius matters more than diff size alone

Suppose an agent fixes a bug in a Nuxt application by modifying a shared UI component used by several applications. The PR changes eight files, the initial bug is fixed, all tests pass, and the AI reviewer reports no problems.

Is it ready to merge? Not on that evidence alone. The **blast radius** is the set of potentially affected consumers and behaviors. The agent changed a shared abstraction rather than an isolated feature, expanding that radius.

A reviewer should determine which consumers rely on the previous behavior, whether the shared contract changed, and whether representative consumer tests or manual verification cover the relevant scenarios. The shared change may be the right solution, but it needs evidence proportionate to its impact. The same reasoning applies to common Symfony services, SDK methods, authorization helpers and monorepo configuration.

## Practical takeaway

Optimize for the cost of obtaining a trustworthy, accepted result rather than the amount of code an agent produces. Keep proposed changes focused, attach meaningful verification, make uncertainties visible, and use different kinds of review for the problems they are suited to detect. Let agents handle implementation, preliminary inspection and routine repairs while retaining explicit control over acceptance.

This note covers the foundation studied in the session. Detailed human-review techniques, automation configuration, review-comment repair strategies, merge policies and organization-wide workflow design were identified as follow-up topics, not explored or tested comprehensively.

## Sources / Further reading

Official documentation and engineering guidance checked on 29 November 2026 unless otherwise indicated:

- GitHub Docs — [Pull requests](https://docs.github.com/en/pull-requests/reference/pull-requests), [Branches](https://docs.github.com/en/pull-requests/reference/branches), [Reviewing proposed changes in a pull request](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request), and [Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets).
- GitHub CLI — [`gh pr create`](https://cli.github.com/manual/gh_pr_create), [`gh pr diff`](https://cli.github.com/manual/gh_pr_diff), [`gh pr view`](https://cli.github.com/manual/gh_pr_view).
- Google Engineering Practices — [Small CLs](https://github.com/google/eng-practices/blob/master/review/developer/small-cls.md).
- Alberto Bacchelli and Christian Bird — [Expectations, Outcomes, and Challenges of Modern Code Review](https://www.microsoft.com/en-us/research/publication/expectations-outcomes-and-challenges-of-modern-code-review/), ICSE, May 2013.
- OpenAI — [Review GitHub pull requests with Codex](https://learn.chatgpt.com/docs/third-party/github) and [Custom Code Review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex).
- Anthropic — [Set up Code Review for Claude Code](https://support.claude.com/en/articles/14233555-set-up-code-review-for-claude-code).

The examples and timing estimates are illustrative; no repository experiment or live agent review was performed.
