---
title: "Feedback loops before model selection"
tags:
  - ai-engineering
  - feedback-loops
  - coding-agents
  - harness-engineering
  - model-selection
last_verified: 2026-11-30
---

# Feedback loops before model selection

[Learning roadmap](../../ROADMAP.md)

A feedback loop is a process in which an agent performs an action, observes its actual result, compares that result with the intended outcome, and uses the difference to decide what to do next.

In AI-assisted software engineering, feedback loops matter because an agent does not need to produce a perfect implementation on its first attempt. If it can detect mistakes and correct them independently, it can deliver more reliable changes with less human intervention.

**Before upgrading to a more powerful model because an agent performs poorly, check whether the agent has a reliable way to discover and correct its mistakes.** This is an engineering principle, not a universal rule that cheaper models outperform more capable ones.

## The mental model: a model is not the whole agent

A useful simplification is:

```text
Agent = Model + Harness
```

The model provides reasoning and chooses actions. The harness is the surrounding system: tools, execution environment, accessible context, instructions, permissions, verification mechanisms and constraints.

The quality of an agent's work therefore depends on more than the model's intelligence. A capable model cannot directly observe an application it cannot run, and a passing test cannot establish a requirement that the test never checks.

Improving a model improves the capabilities of a particular executor. Improving a reusable feedback mechanism can improve the workflow for multiple models, developers and future sessions.

Feedback loops are not a new replacement for testing or continuous integration. They are a way of making existing engineering practices actively steer an agent's work, rather than merely checking its output after the work is declared finished.

## The same task with and without a feedback loop

Consider an illustrative Symfony API bug: a user can retrieve a collection owned by another user by supplying its ID. Assume that authenticated but unauthorized requests should receive HTTP 403. This is an example policy, not a universal API requirement.

### Without an explicit verification loop

The engineer asks:

```text
Fix the authorization issue. Users must not be able to
access collections belonging to other users.
```

The agent reads the code, changes an authorization service or controller, and reports that the bug is fixed. The engineer runs the application and discovers that another endpoint still allows access. The engineer returns the issue to the agent, receives another patch, and checks it again.

```text
Task -> Agent -> Patch -> Human verification
             ^                    |
             |------ Feedback ----|
```

This is still a feedback loop, but the human is responsible for closing it. Without independent verification, the agent may stop when its solution looks plausible rather than when the intended behavior has been established.

A more expensive model might find the missing endpoint immediately. But the underlying workflow still relies on the engineer to catch anything the model misses.

### With an agent-accessible verification loop

A better task description establishes what success means and how to check it:

```text
Fix the authorization issue.

First, reproduce the issue with a functional test.
Verify that the test fails because unauthorized access
is currently allowed.

Implement the fix and rerun the test. Verify that users
who are entitled to access the collection retain access.
Check other relevant entry points for the same exposure.

Run relevant regression tests before reporting completion.
Report any behavior you could not verify.
```

The agent might receive a result such as:

```text
FAIL: CollectionAuthorizationTest
Expected HTTP status: 403
Actual HTTP status:   200
```

This is illustrative output, not the result of an executed test. It gives the agent a concrete discrepancy to investigate.

```text
Task + acceptance criteria
            |
            v
      Agent changes code <----------+
            |                       |
            v                       |
      Run relevant checks           |
            |                       |
            v                       |
      Evaluate results -- Failure --+
            |
          Pass
            |
            v
      Ready for human review
```

The agent can now make several attempts within one task instead of requiring the engineer to initiate every repair. The initial failing test is particularly useful: it establishes that the test detects the original defect, provided it fails for the intended reason.

| Aspect | Human-driven loop | Agent-accessible loop |
| --- | --- | --- |
| Finding defects | Engineer checks each patch | Agent runs available checks |
| Repair | Another human request | Agent iterates within the task |
| First-attempt correctness | More important | Less important for detectable defects |
| Completion evidence | Often the agent's report | Actual verification results |
| Human role | Frequent manual intervention | Define intent, review evidence and judge residual risk |

Passing tests are not proof of complete authorization coverage. Human security review and appropriately designed tests remain necessary, especially when shared services or multiple entry points are involved.

## What makes a loop work?

A useful feedback loop contains five elements:

1. **Goal:** the desired behavior or acceptance criteria.
2. **Action:** a change to code, configuration or another part of the system.
3. **Observation:** evidence of what actually happened, such as an HTTP response, test failure, log or screenshot.
4. **Evaluation:** a comparison between the observation and the goal.
5. **Correction:** a response to the discrepancy, followed by another check.

The presence of a test suite alone does not establish an autonomous loop. If the agent cannot execute it, read its results or act on failures, the loop remains open from the agent's perspective.

A useful check should be relevant to the intended behavior, accessible in the working environment, reasonably reproducible, and sufficiently informative to guide a repair. Fast checks are particularly valuable because agents can run them frequently. A slow or flaky check may still provide evidence, but it is a poor primary steering mechanism.

### Inner and outer loops

An inner loop operates during implementation: edit a file, run a focused test or typecheck, inspect the result, and repair. An outer loop operates at a broader level, such as integration tests in CI, pull request review, or human acceptance of a feature.

CI that runs only after an agent's session ends is a verification gate, not an autonomous inner loop. If the agent can retrieve CI failures, address them and trigger another run, that outer loop can also become agent-driven.

Use both levels where appropriate. A focused test gives fast feedback, while broader regression checks and review detect interactions outside the immediate change. Neither needs to replace the other.

## Feedback is not limited to tests

Different checks answer different questions. Choose the source of evidence according to the property you need to establish.

| Feedback source | What it can reveal |
| --- | --- |
| PHPUnit | Violations of tested business rules and API behavior |
| PHPStan | Statically detectable PHP defects and type mismatches |
| TypeScript typecheck | Type and contract incompatibilities |
| ESLint | Violations of configured rules |
| Playwright | Failures in tested browser workflows |
| Storybook with visual testing | Unexpected component rendering changes |
| HTTP responses | Actual API behavior for particular requests |
| Application logs | Observed runtime errors and execution details |
| AI code review | Potential semantic or architectural defects |
| Human review | Incorrect requirements, unsuitable designs and risks not captured by checks |

A screenshot is an observation, for example. It becomes useful feedback when compared against a reference or a defined visual expectation. An HTTP 200 response is not a success signal unless HTTP 200 is the expected response for that scenario.

### Computational and inferential feedback

Birgitta Böckeler's [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html) (2 April 2026) distinguishes computational and inferential controls.

**Computational feedback** comes from a programmatic check: a test, typechecker, linter or structural rule. The check can usually produce a concrete outcome without asking a language model to judge the result. It is often relatively fast and repeatable, although test flakiness and environmental variation can undermine that reliability.

**Inferential feedback** requires judgment. Examples include semantic AI review, architectural critique and a human's assessment of whether a change is appropriate. Such feedback may identify important issues that cannot easily be encoded as assertions, but it can be uncertain or mistaken.

For example, a reviewer agent might report:

```text
Authorization is enforced in the controller, but the
underlying service may be called through other entry
points without an equivalent authorization check.
```

This is a useful hypothesis, not proof of a vulnerability. Investigate the actual callers, applicable policies and runtime behavior. Where possible, turn the finding into a reproducible check.

The two forms complement each other. Use programmatic checks for properties that can be expressed precisely, and judgment for questions that need interpretation.

### Feedforward versus feedback

The same article distinguishes guidance provided before an action from evidence obtained afterwards.

- **Feedforward:** a specification, repository instructions, API contracts, architectural guidance or examples that steer the agent before it acts.
- **Feedback:** test results, review findings or runtime observations that steer the agent after it acts.

A good specification makes the goal clear; a good feedback mechanism helps establish whether the goal was met. One cannot fully substitute for the other.

## Why improve feedback before switching models?

Imagine a Nuxt bug fix. An agent reports completion, but the original problem is still visible in the browser.

The failure does not tell us, on its own, whether the model lacked reasoning ability. Diagnose the missing capability first.

| Possible cause | Appropriate first response |
| --- | --- |
| Requirements were ambiguous | Clarify the intended behavior and acceptance criteria |
| The agent misunderstood the architecture | Provide relevant context or consider a more capable model |
| The agent never ran the application | Provide a usable launch and verification procedure |
| Browser access was unavailable | Make the relevant behavior observable through an appropriate tool |
| Required test data was missing | Provide safe fixtures or a reproducible scenario |
| The check encoded the wrong expectation | Correct the check with human agreement on the requirement |
| The agent saw a meaningful failure but could not solve it | Consider stronger reasoning, a narrower task or human guidance |

A model upgrade does not, by itself, supply missing runtime access or test data. A stronger model might compensate for poor instructions by independently constructing a test or finding another way to inspect the application, but making that capability reusable is usually more valuable when the problem recurs.

Conversely, if requirements are clear, the environment is usable, and the agent repeatedly fails to reason its way to a solution despite informative feedback, continuing to improve the harness may be the wrong investment. Escalating to a stronger model is then a reasonable choice.

This is a diagnostic order, not an obligation to start every task with the cheapest model. Difficult architectural work or high-risk changes can justify stronger reasoning from the beginning.

### Evaluate the whole workflow, not just the model price

A cheaper model that needs many retries and repeated human correction may be more expensive in practice than a stronger model that reaches an acceptable outcome sooner. Likewise, an expensive model repeatedly working around an inaccessible test environment wastes resources.

When comparing models on recurring tasks, consider the quality of the verified result, elapsed time, model usage, failed attempts, human interventions and remaining defects. Keep the task, acceptance criteria and available checks comparable when possible. Do not treat a single successful run as evidence of general superiority.

This is practical evaluation guidance, not a measured cost comparison from this learning session. No model benchmark was executed here.

## Applying the principle in a real project

Start with the checks the project already has. There is no need to introduce a multi-agent framework, a large collection of MCP servers or a custom execution system simply to create a feedback loop.

For Codex, reusable expectations can live in `AGENTS.md`; for Claude Code, in `CLAUDE.md`. Both are documented mechanisms for persistent project guidance. See [Codex custom instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [Claude Code best practices](https://code.claude.com/docs/en/best-practices).

An illustrative verification section:

```markdown
## Verification

- For bug fixes, reproduce the issue before changing the
  implementation whenever practical.
- Run tests relevant to the changed behavior.
- Run appropriate static analysis and type checks.
- Do not weaken assertions merely to make tests pass.
- If verification fails, investigate and correct the
  implementation, then rerun the relevant checks.
- Report the checks run, their outcomes, and anything
  that could not be verified.
```

In a real repository, include the actual commands or point to the existing documented workflow. Do not invent commands or assume every package has the same test setup.

For a monorepo, keep common expectations at the repository level and make package-specific verification discoverable. A change to a shared UI library might require a component-level test or visual check plus a typecheck in affected consumers. A Symfony API change might require a focused functional test plus contract or SDK compatibility checks if the public interface changes.

For a Nuxt UI bug, provide a reproducible route and safe test data, the expected interaction, and a browser-accessible check where available. For a shared component, establish the states that must remain correct rather than merely asking the agent whether the component looks good.

Instructions guide behavior but do not guarantee compliance. For checks that must never be skipped, use appropriate mechanical enforcement, such as CI gates or hooks, where the cost is justified. The official Claude Code [verification guidance](https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run) explicitly discusses giving the agent executable checks and enforcing required checks.

### What remains a human decision?

Humans should establish the intended behavior, determine acceptable risk, resolve product or architectural ambiguity and decide what evidence is sufficient for release. Agents can be delegated routine reproduction, execution of checks, investigation of failures, implementation repairs and evidence collection, within appropriate permissions.

A useful completion report explains what was checked, what passed or failed, and what remains unverified. It should not imply that inaccessible checks passed or that the absence of known failures proves complete correctness.

## Failure modes and proportionality

Feedback loops can fail even when all visible checks are green.

- **Wrong oracle:** the mechanism used to determine correctness encodes an incorrect requirement. A test can pass while the product behaves incorrectly.
- **Incomplete coverage:** the check covers one endpoint, component state or consumer but misses another.
- **Circular verification:** an agent writes both the implementation and the test using the same mistaken assumption. Reproduction, independently established expectations and review help reduce this risk.
- **Optimizing for green checks:** an agent weakens assertions, skips tests or changes expected behavior to hide a defect. Inspect test changes and protect important invariants.
- **Uninformative or flaky checks:** failures provide little guidance, or repeatedly change without a relevant code change.
- **Unbounded repair:** an agent repeatedly attempts the same ineffective solution. Stop when the loop is no longer producing useful progress, and reassess the task, evidence or model.
- **Unmeasured quality:** a change passes functional tests but introduces unnecessary complexity, poor boundaries or a security concern. Use appropriate review and structural checks as well.

A loop should match the risk and scope of the task. A spelling correction generally does not need a new regression test, an independent reviewer agent and a complete end-to-end suite. Existing checks and inspection of the diff may be sufficient. Authorization changes, shared contracts and changes with a large blast radius justify stronger evidence.

The objective is not to maximize the number of checks. It is to obtain enough trustworthy feedback, early enough, to make the next engineering decision reliably.

## Evidence behind the principle

### SWE-agent: changing the interface while keeping the model fixed

The paper [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/html/2405.15793) (NeurIPS 2024; arXiv v3, 11 November 2024) investigates how tools designed for coding agents affect performance.

Table 3 reports the following editor ablations with GPT-4 Turbo on the 300-task SWE-bench Lite benchmark:

| Editor configuration | Tasks resolved |
| --- | ---: |
| Specialized edit action with linting | 18.0% |
| Specialized edit action without linting | 15.0% |
| No specialized edit action | 10.3% |

These are published experimental results, not results from our Symfony or Nuxt examples. They show that changing the agent's editing interface and its immediate error feedback can change task success even without upgrading the model. They do not establish that a particular weaker model will outperform a stronger one or that the same percentage improvement will occur on a modern repository.

### Claude Code: executable checks as a practical recommendation

Anthropic's [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) recommends giving the agent a way to determine whether its work is complete through executable verification and addressing failures before stopping. It also distinguishes instructions from enforceable requirements.

This is current product guidance, not an independent controlled model comparison.

### OpenAI: harness engineering in practice

Ryan Lopopolo's [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) (11 February 2026) describes an internal project in which engineers improved the environment when agents struggled. They exposed application behavior and diagnostic information to agents and progressively encoded verification and review into the workflow.

The report illustrates how investment in the surrounding system can increase autonomy. It is a practitioner account of a particular project, not a controlled experiment proving universal productivity gains or a required architecture for other teams.

## Key takeaways

- A plausible patch and a verified outcome are different things.
- An agent needs observable evidence, an expected result and the ability to correct discrepancies to close a feedback loop.
- Fast computational checks and judgment-based review serve different purposes; combine them where appropriate.
- Diagnose missing context, access, criteria and verification before attributing every failure to model capability.
- Escalate to stronger reasoning when the task warrants it or useful feedback is available but the agent cannot resolve the problem.
- Keep humans responsible for intent, important trade-offs and the adequacy of the evidence.

## Sources / Further reading

Sources rechecked on 30 November 2026:

- John Yang et al., [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/html/2405.15793), NeurIPS 2024, arXiv v3 dated 11 November 2024. See Section 5 and Table 3 for the interface ablations.
- Anthropic, [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices), living documentation. See the sections on executable checks and enforcement.
- Ryan Lopopolo, OpenAI, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), 11 February 2026.
- Birgitta Böckeler, [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html), 2 April 2026. See the discussion of feedforward, feedback, and computational versus inferential controls.
- OpenAI, [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), living documentation. The original Codex documentation URL now redirects to this page.

Scope: this note teaches the independently supported engineering principle. The learning session did not execute a practical experiment or benchmark current model prices and performance. The diagnostic and cost-evaluation guidance is qualitative.
