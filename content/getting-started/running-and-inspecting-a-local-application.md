---
title: "Running and inspecting a local application"
tags:
  - ai-engineering
  - coding-agents
  - runtime-verification
  - browser-automation
  - testing
---

# Running and inspecting a local application

[Learning roadmap](../../ROADMAP.md)

Running and inspecting a local application means giving an AI coding agent access to the actual behavior of the software it is changing. Instead of relying exclusively on source code, static analysis and automated tests, the agent can start or reuse the application, interact with it, observe the results and correct its implementation.

This matters because correct-looking code and passing tests do not necessarily mean that a feature works when all the application layers are connected. An agent can complete a substantial implementation without ever seeing the resulting user interface or making a real request to the backend.

## Runtime feedback: closing the loop

Consider a Nuxt frontend backed by a Symfony API. The task is to add a search field to a content library and update the results when the user enters a query.

The agent implements the field, adds debounce, connects it to the SDK and writes tests. TypeScript checks and tests pass. However, when a developer opens the application and types `exercise`, the list does not update. The browser's Network panel reveals:

```http
GET /api/library?search=undefined
```

The expected request was:

```http
GET /api/library?search=exercise
```

Perhaps the component test verified that a change event was emitted, but the SDK was mocked. The test never exercised the integration between the component, frontend and API.

This is an illustrative scenario, not an executed experiment or a claim about an existing project.

Without runtime feedback, the workflow looks like this:

1. Read the source code and implement changes.
2. Run static checks and tests.
3. Report completion.

With runtime feedback, the agent also starts or reuses the application, performs the relevant interaction, observes the actual result and compares it with the expected behavior. If they differ, it investigates, changes the implementation and repeats the check.

This is a **feedback loop**: the outcome of an action becomes evidence for the next action. The important change is not that the agent has a browser; it is that the agent can independently observe the consequences of its work.

Passing checks remains valuable. Runtime verification adds another kind of evidence rather than replacing those checks.

## Choose the observation method that fits the change

A browser is not necessary for every task. Different application layers expose different kinds of evidence.

| Observation method | What it helps establish |
| --- | --- |
| HTTP requests and responses | Whether an endpoint responds with the expected status and payload |
| Application logs and exceptions | Why a backend request or operation failed |
| DOM inspection | Which elements and text are actually rendered |
| Screenshots | How the interface looks, including layout and visual defects |
| Browser console | JavaScript runtime errors and relevant warnings |
| Network inspection | Which requests the frontend makes and what responses it receives |
| Database or queue inspection | Whether expected state changes or background operations occurred |

For a Symfony endpoint, a simple HTTP request may be sufficient:

```bash
curl -i 'http://localhost:8000/api/library?search=exercise'
```

This is an illustrative command; the URL, port and authentication requirements depend on the project. It assumes that the API is already running.

For the search-field example, however, calling the endpoint directly cannot establish that the frontend sends the right query. The agent needs to interact with the UI and inspect the resulting request and displayed results.

For a CSS layout defect, a correct network response says almost nothing about the visual outcome. Screenshots and, where necessary, inspection of the rendered elements and layout are more appropriate.

For shared UI components, Storybook can provide a focused environment for inspecting individual states without launching the entire product. It does not, by itself, establish that those components integrate correctly with a real application.

Use the simplest inspection method that can establish the behavior you care about. More tooling does not automatically produce better evidence.

## Tooling for coding agents

There are several ways to expose runtime observations to Codex or Claude Code. These approaches overlap, but are not interchangeable in every environment.

| Approach | Typical use |
| --- | --- |
| Shell tools | Start services, issue HTTP requests, read logs and run existing checks |
| Built-in browser integration | Interact with a running web application and inspect its appearance or behavior |
| Playwright MCP or CLI | Programmatically navigate pages, locate elements, fill forms and inspect browser state |
| Chrome DevTools MCP | Browser diagnostics, including network investigation and performance traces |
| Existing Playwright tests and traces | Reproduce known scenarios and investigate recorded failures |

### Shell tools

A coding agent with terminal access can often verify backend behavior without additional integrations. For example, it can run the project's existing startup commands, inspect service logs and use `curl` to examine a response. See the [Codex CLI documentation](https://developers.openai.com/codex/cli).

The actual capabilities depend on the execution environment, permissions and network access. Running a command in an agent's isolated environment is not necessarily equivalent to running it on the developer's machine.

### Browser integrations

[Claude Code with Chrome](https://code.claude.com/docs/en/chrome) provides a way for Claude Code to work with a browser, including local web applications. OpenAI also documents a [browser in the Codex app](https://developers.openai.com/codex/app/browser).

Do not assume that a browser capability documented for a desktop application is automatically available in its CLI, or that a remote agent can reach a server running on your laptop. Check the documentation for the specific product surface and environment you use.

### Playwright and Chrome DevTools

[Playwright MCP](https://playwright.dev/mcp/introduction) exposes browser interaction capabilities to agents. It is useful when an agent needs to navigate a page, interact with elements and investigate application behavior. Playwright also offers CLI-based and test-code approaches; MCP is not a prerequisite for browser automation.

[Chrome DevTools for agents](https://developer.chrome.com/docs/devtools/agents/get-started) provides another route to browser inspection, with particular value for debugging and performance analysis. The choice depends on the task and existing tooling, not on a requirement to install every available integration.

The session discussed these tools at the capability level. It did not establish a specific installation procedure, version matrix or benchmark comparing them. Product availability and configuration can change.

## Application lifecycle and environment readiness

Runtime inspection depends on having a suitable application to inspect. At a minimum, the agent needs to know how to start or reuse the relevant services, where to reach them and what constitutes a ready environment.

A repository with clear development commands, documented local URLs and an accessible test environment is easier for an agent to verify independently. In a monorepo, the relevant environment may include the frontend, API, SDK or component library, depending on the change.

A running process alone does not prove the application is ready or that it serves the agent's current changes. Reusing a server can save time, but it raises questions about which checkout it serves and whether the necessary dependencies and data are available. Parallel agents can also interfere with one another through shared ports or state.

These lifecycle concerns were identified in the session as the next area for deeper study, rather than fully explored. The [Playwright web server documentation](https://playwright.dev/docs/test-webserver) is a useful starting point for automated test-server lifecycle management. No particular process manager, readiness-check implementation or parallel-agent isolation strategy was established in this session.

## Describe the verification outcome, not the tool sequence

A typical implementation instruction might be:

> Implement search functionality in the content library. Add appropriate tests and make sure they pass.

This is a reasonable instruction, but it leaves the agent to decide what constitutes sufficient verification.

A more explicit version is:

> Implement search functionality in the content library and add appropriate tests.
>
> After implementation, verify the feature in the running local application.
>
> Enter a search query, confirm that the expected API request is sent, and verify that the displayed results match the response. Also check what happens when the query is cleared or no results are found.
>
> Inspect relevant browser console errors and failed network requests.
>
> Fix any issues you discover and repeat the verification. Report what you actually verified and explicitly mention anything you could not verify.

This instruction defines the behavior and the evidence needed to establish it. It does not prescribe filenames, variables, implementation details or individual browser-tool calls. The agent can choose suitable tools and adapt its investigation to what it discovers.

The human still decides what behavior is expected, which edge cases matter, what environment is safe to use and what level of evidence is sufficient for the change. The agent can handle the routine execution, inspection and correction within those boundaries.

## Runtime exploration versus automated regression tests

An agent that opens an application and checks a feature is performing testing, but that does not automatically create a durable regression test.

| Dimension | Agent-driven runtime exploration | Automated end-to-end test |
| --- | --- | --- |
| Who chooses actions | The agent, based on observations | A predefined test scenario |
| Sequence | Can change during investigation | Defined by the test code |
| Investigating unknown failures | Well suited to exploratory diagnosis | Limited to the scenario and its recorded evidence |
| Repeatability | Depends on the agent and environment | Designed to be repeatable |
| CI integration | Not inherent | Commonly supported |
| Regression protection | Limited unless checks are preserved | Stronger for the scenarios covered |

Consider a bug report:

> The Save button sometimes stops responding after switching between tabs. Investigate the running application and identify the root cause.

The agent can try different interaction sequences, inspect the UI state, observe network requests and examine the browser console. Once it identifies a reproducible failure, it can preserve that scenario in an automated regression test where appropriate.

This is a useful combination: exploration helps discover what went wrong, and a regression test protects against the known failure recurring.

Automated tests can also supply rich feedback. The [Playwright Trace Viewer](https://playwright.dev/docs/trace-viewer) allows a developer or suitably equipped agent to examine recorded test actions, DOM snapshots, screenshots, network activity and other diagnostic information. An agent may be able to diagnose a failing test from its trace without starting another exploratory browser session.

Neither exploration nor an end-to-end test proves that every possible behavior works. Evidence is limited to the environment, scenarios and observations actually examined.

## When runtime verification is worth the effort

Requiring a browser session after every change would add unnecessary overhead. Match verification to the risk and observable effects of the task.

| Change | Suitable runtime verification |
| --- | --- |
| Rename an internal class | Usually unnecessary if existing checks cover the change |
| Refactor a pure function | Usually unit tests are sufficient |
| Modify a Symfony endpoint | HTTP or integration verification is useful |
| Change a shared UI component | Inspect representative states in Storybook or the application |
| Implement a new Nuxt page | Verify the relevant user flow in a browser |
| Fix CSS layout | Inspect the visual result |
| Change authentication behavior | Exercise the relevant authentication flow in a safe test environment |
| Fix an intermittent UI race condition | Reproduce and inspect the behavior, then preserve a regression test if feasible |

Runtime inspection is especially useful when a task crosses boundaries between components, when mocked tests hide integration behavior, or when the requested change is inherently visual or interactive.

It may be excessive when the relevant behavior is already established by suitable automated tests and the change has no meaningful runtime or visual impact. If starting a full stack is expensive, prefer a narrower environment or an existing integration test when it can establish the same result.

## Make verification a repository convention

Rather than repeating the same instruction in every task, a team can put a lightweight policy into `AGENTS.md` or `CLAUDE.md`, depending on the agent's instruction mechanism.

```markdown
## Runtime verification

When changes affect observable application behavior,
verify the relevant user flow or API endpoint in the
running local application whenever feasible.

Use the simplest suitable inspection method.

Do not treat passing static checks or mocked tests
as proof that the complete user flow works.

Report actual observations and explicitly identify
any behavior that could not be verified.

Use local development environments and test data only.
```

This is a proposed project convention, not a built-in agent setting. It describes expectations while allowing the agent to choose its implementation and verification strategy.

A useful completion report should distinguish what was actually exercised from what was inferred from code. For the search example, the report could identify the query entered, the observed request, whether displayed results matched the response, the edge cases checked and any remaining limitations. If the API could not be started or authentication prevented inspection, that should be reported instead of claiming the complete flow was verified.

## Safety and common mistakes

Browser integrations may expose authenticated sessions and data beyond the local application. Prefer a dedicated development browser context and test accounts over unrestricted access to a personal browser. Chrome's [agent tooling documentation](https://developer.chrome.com/docs/devtools/agents/get-started) discusses browser access and related considerations.

Runtime verification can also involve writes to databases, API calls or background jobs. Keep these operations within approved local or test environments. Do not assume that a locally running frontend necessarily uses a local backend or safe test data.

Common mistakes include treating a successful server startup as proof of correct behavior, treating a screenshot as proof of backend correctness, assuming a passing mocked test verifies the complete flow, and presenting an unperformed browser check as an observed result. Another mistake is adding several browser integrations before identifying what evidence is actually missing.

The guiding principle is to give agents enough access to observe and correct the behavior relevant to their task, without granting unnecessary access or imposing unnecessary verification work.

## Sources / Further reading

The following official documentation links were provided in the learning session. The session dated its research to November 28, 2026, but the original retrieval records are not available in the retained discussion, so independent verification of that source check is not established here. No new product-version or installation claims have been added.

- OpenAI — [Codex CLI](https://developers.openai.com/codex/cli).
- OpenAI — [Browser in the Codex app](https://developers.openai.com/codex/app/browser).
- Anthropic — [Use Claude Code with Chrome](https://code.claude.com/docs/en/chrome).
- Microsoft — [Playwright MCP](https://playwright.dev/mcp/introduction).
- Microsoft — [Playwright Trace Viewer](https://playwright.dev/docs/trace-viewer).
- Microsoft — [Playwright Web Server](https://playwright.dev/docs/test-webserver).
- Google — [Chrome DevTools for agents](https://developer.chrome.com/docs/devtools/agents/get-started).

This note describes general engineering concepts and illustrative workflows rather than experimentally measured agent performance.
