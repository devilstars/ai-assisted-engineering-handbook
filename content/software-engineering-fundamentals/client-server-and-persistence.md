---
title: "Client, Server and Persistence"
tags:
  - ai-engineering
  - architecture
  - persistence
  - testing
  - coding-agents
---

# Client, Server and Persistence

[Learning roadmap](../../ROADMAP.md)

Client, server and persistence describe three different responsibilities in an application: presenting and interacting with state, enforcing application rules, and retaining data beyond the lifetime of the process or component that created it.

For an engineer working with AI coding agents, the important point is that a feature can appear to work while storing data in the wrong place, bypassing the real backend, or failing to preserve state for as long as the user expects. An agent can produce clean code and passing tests without satisfying the intended architecture. Making these boundaries explicit helps prevent that failure without micromanaging implementation.

## A feature that works — but not in the intended way

Consider a Nuxt frontend, a Symfony API and a MySQL database. We want authenticated users to bookmark articles in a content library.

A straightforward instruction to an agent might be:

> Add the ability for users to bookmark articles in the content library.

The agent could add a button, update its appearance when clicked, persist article IDs in `localStorage`, and write passing frontend tests. Bookmarks would even survive a page reload. However, opening the application on another device would reveal that the bookmarks are missing.

The agent has implemented a plausible feature, but it has also made an implicit architectural decision: bookmarks belong to a particular browser rather than to a user account.

Compare the two possible designs:

| Client-side persistence | Server-side persistence |
|---|---|
| Nuxt UI → `localStorage` | Nuxt UI → Symfony API → MySQL |
| State belongs to the browser's origin and storage context | State belongs to the authenticated account |
| No inherent cross-device synchronization | Available across devices through the API |
| Suitable for some local preferences | Suitable for shared account-level business data |

Both designs can be valid. The correct choice depends on the product requirements. The problem is not necessarily poor code generation; it is an architectural decision that was left implicit.

This is an illustrative scenario, not an experiment performed against a real application.

## The three responsibilities

The **client** presents data, accepts user input and maintains interaction state. It can also cache server data or persist device-specific preferences.

The **server** provides an application boundary through which clients read and modify shared state. In a typical Symfony application, it enforces authentication, authorization, validation and business rules. Client-side validation can improve usability but does not replace these server-side responsibilities.

**Persistence** retains data beyond a relevant lifecycle boundary. A database is one mechanism, but browser storage, files and other durable stores can also provide persistence.

These are logical responsibilities, not necessarily three separate machines. Nuxt, for example, can execute code on the server as well as in the browser. A server can hold temporary state, and a client can hold persistent state. The useful distinction is what each part owns and what guarantees it provides.

## Persistence is relative to a lifecycle

Instead of asking whether a value is persistent, ask what it must survive. A page reload, closing a browser tab, restarting a process, signing out and switching devices are different boundaries.

| Storage mechanism | Page reload | Browser restart | Another device |
|---|---|---|---|
| Vue `ref` | No | No | No |
| Nuxt `useState` | Normally no | No | No |
| `sessionStorage` | Yes, in the same page session | Normally no | No |
| `localStorage` | Yes | Normally yes | No inherent sync |
| IndexedDB | Yes | Normally yes | No inherent sync |
| Server-side MySQL | Yes | Yes | Yes, through an authorized API |

This comparison assumes ordinary configurations, without extra synchronization, persistence plugins or restoration mechanisms. Browser data can be cleared or evicted; browser session restoration can also affect the lifetime of session storage. Server-side durability depends on successful writes, storage configuration and operations. Cross-device availability requires the application to expose the data appropriately.

[MDN's documentation on localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) explains that it persists across browser sessions and is scoped to an origin. [MDN's sessionStorage documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) describes its page-session lifetime. [Nuxt's useState documentation](https://nuxt.com/docs/4.x/api/composables/use-state) describes SSR-friendly shared reactive state; hydration is not the same as durable storage across independent page loads.

The practical distinction is often simple:

- Whether a modal or sidebar is open may only matter during the current interaction.
- A color theme may be a local preference, unless the product requires account-wide synchronization.
- Progress through a medical program is account-level business data and should not depend on a particular browser.
- An unfinished form draft may be local or server-side depending on recovery and cross-device requirements. Sensitive drafts also require appropriate security and privacy decisions.

More persistence is not automatically better. It introduces retention, cleanup, synchronization and sometimes security obligations that temporary state does not have.

## Source of truth

A **source of truth** is the authoritative representation of a particular piece of state: the representation the system trusts when copies disagree.

In the bookmark example, the persisted account-level bookmark relationship is authoritative. Symfony controls access and modification through its application rules, while the frontend maintains representations of that state.

A simplified read path looks like this:

```text
MySQL (authoritative persisted bookmark state)
  ↓
Symfony API (authorized representation)
  ↓
TypeScript SDK (API access and types)
  ↓
Pinia / Nuxt state (client-side representation)
  ↓
Vue component (rendered UI)
```

The SDK is a communication layer rather than necessarily a store of its own. The diagram describes logical data flow, not a requirement that every application have all five layers.

Changes travel in the other direction through the API and server-side rules. The database is authoritative for the bookmark relationship in this example, not necessarily for every kind of state in the system. A component can be authoritative for whether its own popover is open. In other architectures, an event log or an external service may be authoritative for particular business data.

### Optimistic updates and failed writes

An optimistic update changes the UI before the server confirms the operation. For example, the bookmark icon becomes filled immediately after a click, while an API request runs in the background.

Suppose the API returns an HTTP 500 error. A filled icon alone is not evidence that the bookmark was saved. The frontend needs to reconcile the outcome: roll back when the failure is known, or indicate that the state is uncertain or unsynchronized and re-fetch it when appropriate.

An HTTP failure does not always prove that a write did not commit: a response can fail after the server has persisted the change. This is another reason to distinguish the displayed state from confirmed authoritative state.

Optimistic updates are useful for responsiveness. The failure mode is treating a provisional client-side value as a confirmed business fact.

## Giving agents architectural intent instead of implementation details

A coding agent can often infer existing repository conventions, but it cannot reliably infer product requirements that have never been stated. The engineer should decide which architectural constraints are essential and which implementation choices can be delegated.

### Before

> Add the ability for users to bookmark articles in the content library.

### After

> Add the ability for authenticated users to bookmark and unbookmark articles in the content library.
>
> Bookmarks belong to the user's account and must be available across devices. The backend is the source of truth; the frontend should not maintain an independent authoritative persistent copy.
>
> Follow the existing backend, SDK and frontend conventions.
>
> If saving a bookmark fails, the UI must not silently indicate that the operation succeeded.
>
> Verify the complete flow against the real backend using a test environment. Mocked frontend tests alone are not sufficient.
>
> Keep unrelated functionality unchanged.

This instruction works as a task for Codex or Claude Code without prescribing table names, API endpoint paths, classes, files or component implementation. It describes what must be true of the completed system.

An agent can investigate the repository and propose the appropriate schema, API changes, SDK updates and UI behavior. The human retains control over account ownership, durability, authorization expectations and acceptable verification.

A client-side cache is not inherently forbidden by this instruction. What is forbidden is an independent authoritative copy that silently diverges from the backend.

For recurring architectural conventions, a repository instruction file such as `AGENTS.md` or `CLAUDE.md` can document the general rule. Feature-specific lifecycle requirements belong in the task or specification rather than being turned into universal rules for every feature.

## Cross-layer verification: what passing tests actually prove

Consider this illustrative Playwright test:

```typescript
await page.route('**/api/bookmarks', route =>
  route.fulfill({
    status: 200,
    json: { bookmarked: true },
  }),
)

await page.getByTestId('bookmark-button').click()

await expect(
  page.getByTestId('bookmark-button'),
).toHaveAttribute('aria-pressed', 'true')
```

It demonstrates that the UI responds as expected to a simulated successful API response. It does not demonstrate that Symfony received the request, that authorization worked, that the database stored the bookmark, or that another client can read it.

The [Playwright API mocking documentation](https://playwright.dev/docs/mock) explicitly demonstrates fulfilling intercepted requests without calling the real API.

| Test scope | What it can establish | What it does not establish on its own |
|---|---|---|
| Component test | Rendering and interaction behavior | Real API and persistence behavior |
| Frontend test with mocked API | Client behavior for chosen responses and failures | Real backend contract and database writes |
| Backend integration test | Application rules and persistence, if a real test database is used | Actual frontend integration |
| Full-stack E2E test with real persistence | A selected user journey through the real stack | Every edge case or production durability guarantee |

The exact coverage depends on the test configuration, fixtures and assertions, not on the test's label.

Mocks remain valuable. They make independent frontend development possible, enable deterministic error scenarios and can cover client behavior quickly. The problem is substituting mocked verification for real integration verification and reporting both as equivalent.

### Verify the property, not just the appearance

For account-wide bookmarks, a useful integration check would save a bookmark through the real application and read it again through an independent authenticated client session. The test should not rely on the first client's in-memory state or local storage.

A complementary backend test can check the stored relationship and authorization. An error-path frontend test can check that the UI does not silently claim success when a write fails. There is no need to test every failure through a slow full-stack E2E suite.

In a workflow such as `Backend → SDK → Mocks → Frontend`, each stage can pass independently while the complete chain remains broken. The final integration check closes that gap.

If an agent cannot start the backend or use a real test database in its environment, it should explicitly report that limitation. It may still provide useful component or contract tests, but it should not claim that durable end-to-end behavior has been verified.

None of the example tests in this note were executed during the learning session.

## A lightweight persistence-boundary checklist

Use this as an engineering heuristic, not a formal methodology. Before delegating a feature that modifies state, determine the following:

| Question | Bookmark example |
|---|---|
| Who owns the data? | The authenticated user account |
| What is authoritative? | Persisted server-side bookmark state |
| Who may modify it? | Authorized users through the API |
| What must it survive? | Reload, logout and subsequent login, device changes |
| How can we verify that? | Write through the real application and read again independently |

These questions are also useful in code review. Review whether the agent introduced an unexpected local store, a second source of truth, a mock in a supposed integration test, or a UI state that incorrectly claims a write succeeded.

Use the checklist selectively. A CSS adjustment, a small presentational component change or a behavior-preserving refactor normally does not require a separate persistence specification. It is most valuable when ownership, lifetime, storage or synchronization changes.

## Related but distinct: the architecture of the coding agent

The learning session also identified a second meaning of client, server and persistence: the architecture of the agent itself. This was introduced as a future part of the discussion, rather than explored in depth.

The important distinction is between the interface used to control an agent, the agent runtime or harness that coordinates model calls and tools, the model service, the environment where commands execute, and the stored state of a session. These are not necessarily located on the same machine.

A saved conversation is not automatically a snapshot of the execution environment. Similarly, a remote interface does not by itself establish that commands execute in the cloud. Session restoration, context windows, memory, process lifetime and workspace persistence are distinct questions.

The session identified the official [Codex App Server](https://developers.openai.com/codex/app-server/), [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) and [Claude Code Remote Control](https://code.claude.com/docs/en/remote-control) documentation as starting points. Product-specific behavior when closing an IDE, stopping a local process, resuming a session or switching environments was not worked through. This note therefore does not present a capability matrix or claim particular recovery guarantees for either product.

## Key engineering takeaway

When delegating a stateful feature, specify ownership, authoritative state, required lifetime and evidence of successful persistence. Let the agent choose implementation details within the existing architecture. Judge the result by the actual guarantees it provides, not merely the appearance of the UI or the number of passing tests.

## Sources / Further reading

The following sources were cited or identified in the learning session. The session took place on November 28, 2026; the exact retrieved page contents and individual verification timestamps are not available in the retained discussion. No product version or fresh verification date is asserted here.

- [MDN — Window: localStorage property](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) — origin-scoped browser persistence.
- [MDN — Window: sessionStorage property](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) — page-session lifetime (supplementary reference).
- [Nuxt — useState](https://nuxt.com/docs/4.x/api/composables/use-state) — SSR-friendly shared state.
- [Playwright — Mock APIs](https://playwright.dev/docs/mock) — network interception and simulated API responses.
- [OpenAI — Codex App Server](https://developers.openai.com/codex/app-server/) — further reading on agent architecture.
- [Anthropic — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) — further reading on the agent runtime.
- [Anthropic — Claude Code Remote Control](https://code.claude.com/docs/en/remote-control) — further reading on remote interaction with agent sessions.
