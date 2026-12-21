---
title: "Shared Data and Persistence"
tags:
  - ai-engineering
  - architecture
  - state-management
  - persistence
  - coding-agents
last_verified: 2026-11-30
---

# Shared Data and Persistence

[Learning roadmap](../../ROADMAP.md)

Shared data** is data that multiple components, processes, users, services or agents need to access. **Persistence** is the ability of data to survive beyond the lifetime of the component, process or session that created it.

These concepts matter in AI-assisted software engineering because an agent can implement a feature that looks completely correct during a demonstration but loses data after a reload, behaves differently on another device, or silently overwrites another user's changes. The implementation may be technically sound while providing the wrong data guarantees.

The engineering task is to define those guarantees before delegating implementation, and then verify that the resulting system actually provides them.

## Shared and persistent are independent properties

Data can be shared without being persistent, and persistent without being shared. Neither property tells us the other.

| | Ephemeral | Persistent |
|---|---|---|
| Private within the chosen boundary | Component state, local variable | Local configuration file, browser storage relative to other devices |
| Shared within the chosen boundary | Pinia store, Nuxt `useState`, shared process memory | Server database, shared object storage, remote Git repository |

The boundary matters. A Pinia store can be shared among components of one application instance without being shared among users. Browser `localStorage` can be shared by tabs of the same origin and storage partition, but is not inherently shared across devices or tied to an application account.

Nuxt's [`useState`](https://nuxt.com/docs/4.x/getting-started/state-management) provides reactive shared state and transfers its value from server rendering to client hydration. Hydration is not long-term persistence: a full reload creates a new application instance unless the state is reconstructed from another source.

The [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API), by contrast, supports storage beyond the lifetime of a JavaScript variable. It does not automatically synchronize account data between devices.

Always ask two questions:

- Shared between whom?
- Persistent across what events?

## Example: favorites in a Symfony and Nuxt application

Consider an illustrative content library where users can mark materials as favorites. No application was built or experiment executed during this learning session.

A task given to Codex or Claude Code might initially read:

> Implement the ability to add library items to favorites. Display favorite items on a separate page.

There are at least three reasonable interpretations:

| Implementation | What the user gets |
|---|---|
| Pinia store | Favorites work within the current application instance but disappear on a full reload unless restored. |
| Browser `localStorage` | Favorites survive normal reloads and browser sessions but remain local to the browser's storage boundary. |
| Symfony API and database | Favorites can belong to an authenticated account and be available across devices and application restarts. |

All three can pass a quick manual demonstration: click a star, navigate to favorites, see the item. The differences appear only when the state crosses a lifecycle or access boundary.

The original instruction did not define the intended behavior of the data. It left a product-level decision to the agent without making that delegation explicit.

A better instruction for account-level favorites is:

> Implement favorites for library items.
>
> Favorites belong to the authenticated user and must persist across browser sessions, devices and application restarts. The backend is authoritative; the frontend should reflect server state.
>
> Users must not be able to read or modify another user's favorites. Reuse existing persistence and API patterns.

This specifies the important architectural constraints without prescribing filenames, class names, table names or composables. The agent can inspect the repository and choose an implementation consistent with existing conventions.

If favorites are intentionally device-local, browser storage may be the right solution instead. The database-backed option is not automatically superior; it satisfies a different requirement.

## Data lifetime and storage boundaries

Persistence is relative to a failure or lifecycle boundary. Surviving a route change is different from surviving a browser reload, process restart, deployment, machine failure or deletion of the underlying storage.

| Storage | Typical lifetime | Access boundary |
|---|---|---|
| Component state | Component instance | Component |
| Pinia / Nuxt `useState` | Application instance, unless restored | Components in that instance |
| `sessionStorage` | Page session, including reloads | Tab and origin |
| `localStorage` | Normally across browser sessions | Browser storage partition and origin |
| Backend process memory | Process lifetime | Code running in that process |
| Redis | Depends on TTL, eviction, persistence and storage configuration | Authorized connected clients |
| MySQL / PostgreSQL | Beyond application restarts, given durable storage and appropriate configuration | Authorized database clients or application services |
| Git repository | While the repository and relevant history remain available | Readers with access to the relevant revision |

Browser storage can be cleared, blocked or affected by private browsing and storage policies. It is not a guaranteed backup. Redis is not necessarily ephemeral: it supports snapshot-based persistence and append-only logging, with different recovery trade-offs. See [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/).

A database running in a container is not automatically durable across container replacement. The actual storage configuration matters. Persistence also does not replace backups or recovery planning.

Use the simplest mechanism that meets the required lifetime. An open dropdown in a shared component library usually needs only local component state. A device-specific display preference might belong in browser storage. Account-level favorites need a mechanism that crosses the device boundary.

## Source of truth and data ownership

A **source of truth** is the authority used to decide which state is correct. **Data ownership** identifies who is responsible for that data and who is allowed to change it. These are related but distinct questions.

In the favorites example, the same information can exist in the database, API responses, a Nuxt store and individual components:

```text
Database (authoritative state)
          ↕
Symfony API (authorization and business rules)
          ↕
Nuxt store (client-side representation)
          |
          +-- Item card
          +-- Favorites page
          +-- Header badge
```

The existence of multiple copies is not itself an architecture problem. The problem arises when those copies become independent authorities without an explicit reconciliation policy.

Suppose a user adds a favorite from a phone while their desktop application still has older state. The server is authoritative in this design. The desktop should eventually refresh its representation according to the agreed product requirements. That does not necessarily require real-time updates or a network request on every render.

Caching and optimistic UI updates are reasonable when they have clear rules for refresh, invalidation and failed writes. For example, a star can change immediately when clicked, while a failed API request should trigger reconciliation or rollback rather than leave a permanently misleading UI.

Ownership also matters: the account owns its favorites in the business sense, while the backend controls authorized mutations. The client must not be trusted to select an arbitrary user identity and bypass access checks.

### Authority is not always a database

| Data | Possible authoritative source |
|---|---|
| Account favorites | Backend database |
| Unsaved form text | Form state |
| Current shareable tab selection | URL |
| Device-local theme preference | Browser storage |
| REST contract in a contract-first workflow | OpenAPI specification |
| Repository-specific agent instructions | Version-controlled instructions |

An application can have different authorities for different kinds of information. A shared UI component does not need to own the persistence of everything it displays; its caller or application service can provide state and handle mutations.

A useful agent instruction is to ask it to identify the authoritative state and existing mutation paths before introducing another store, cache or persistence mechanism. This reduces accidental duplication across a monorepo without requiring a new architectural layer.

## Shared data requires coordination

Making data durable and accessible does not guarantee correct behavior when multiple writers act concurrently.

Imagine two administrators editing the status of the same content item:

1. Administrator A reads `draft`.
2. Administrator B reads `draft`.
3. A saves `published`.
4. B saves `archived` based on the earlier state.

The final value is `archived`. A's update has been overwritten. If this is not the intended business policy, it is a **lost update** problem.

Both operations may have completed successfully in separate database transactions. A transaction can protect an individual operation without protecting the entire period between a user's initial read and later submission. Isolation levels and update strategies matter; see [PostgreSQL 16: Transaction Isolation](https://www.postgresql.org/docs/16/transaction-iso.html) for a concrete database-specific explanation.

### Optimistic locking

One approach is to attach a version to the editable entity. Both administrators initially receive version 7. A saves successfully, advancing the version to 8. B submits the version originally read:

```json
{
  "id": 42,
  "status": "archived",
  "version": 7
}
```

The server detects that version 7 is no longer current and rejects the stale change rather than silently overwriting it. The application can then ask the user to reload, resolve the conflict, or retry when that is semantically safe.

[Doctrine ORM's Transactions and Concurrency documentation](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/transactions-and-concurrency.html) describes built-in optimistic locking with a version field. Crucially, the check must use the version from the original read, not a fresh version obtained immediately before saving. Reading the latest version and blindly applying stale input defeats the purpose.

Optimistic locking is not necessary for every record. Last-write-wins may be an acceptable deliberate policy for a low-impact preference. Atomic database operations, uniqueness constraints and short pessimistic locks can solve other problems. The choice depends on the business invariant and the cost of conflicts. Do not keep a database transaction open while a human edits a form.

For favorites, duplicate prevention is often more relevant than entity-wide optimistic locking. An explicit add operation that can be repeated without creating duplicates, backed by an appropriate uniqueness constraint, is a reasonable design. This is an illustrative recommendation, not a tested implementation from this session.

## Verifying an agent's persistence implementation

A green test suite is only evidence for the behavior it actually exercises. A frontend test with mocked API responses cannot establish that the backend persists data. A test that reads a value from the same in-memory object cannot establish that a new process can recover it.

For the account-level favorites example, useful checks include:

- Add a favorite and navigate to the favorites page.
- Fully reload the application and confirm the favorite is restored.
- Sign out and sign in again with the same account.
- Open the same account in another browser and check the result after fetching server state.
- Sign in as another user and verify isolation, including attempted unauthorized API access.
- Restart the backend while keeping its persistent storage intact and confirm the data remains available.
- Repeat the add request and verify that it does not create duplicates.

These are candidate checks, not a universal mandatory suite. Use integration tests with actual persistence for backend guarantees and end-to-end tests for relevant cross-layer behavior. For concurrency-sensitive features, add a test involving two independent reads followed by conflicting writes.

A restart with the same storage proves a narrower guarantee than recovery after storage loss. Also ensure tests do not accidentally share fixtures or a previously populated browser state that hides missing persistence.

### A focused agent review prompt

```text
Review this implementation specifically for data persistence,
ownership and isolation.

Identify where authoritative state lives, how it is restored,
and what happens across requests, browser reloads, user sessions
and backend restarts.

Check whether tests verify actual persisted data rather than
only mocked responses or frontend state.

Report missing guarantees and provide evidence from the
implementation. Do not modify the code yet.
```

This review can be delegated independently of the implementation. Ask for concrete code references, test coverage and observed results, with a distinction between checks executed and checks merely proposed. The human engineer decides whether the guarantees match the product requirements and whether any remaining risk is acceptable.

## Shared data and persistence between coding agents

The same mental model applies to engineering artifacts created by agents. Imagine Codex performs an architectural analysis, Claude Code implements a change, and another agent reviews it. The analysis must be available in a form the next agent can actually access.

| Location | What to watch for |
|---|---|
| Conversation history | Another agent or session may not have access. |
| Context window | Relevant information may no longer be in context. |
| Local file | Available only to environments that can read that file. |
| Uncommitted changes | Not automatically present in independent checkouts or worktrees. |
| Git repository | Available when the relevant commit or branch is actually fetched and accessible. |
| External task tracker | Depends on integration, permissions and the exact task being retrieved. |

Persistence does not imply discoverability, and discoverability does not imply authority. A saved note that the next agent never reads is not an effective handoff. A stale architecture note is not necessarily authoritative merely because it is version-controlled.

As verified on 2026-11-30, OpenAI's [Cloud environments documentation](https://learn.chatgpt.com/docs/environments/cloud-environments) distinguishes reusable published environment setup from task-specific working state. Republishing setup affects new tasks; existing tasks retain their own working state. A saved task filesystem should therefore not be treated as a shared project-wide handoff mechanism. These are product-specific details that may change; the underlying distinction between task state and shared artifacts is transferable.

For durable handoffs, use existing team artifacts where appropriate: specifications, architecture decisions, OpenAPI contracts, commits, pull requests, task descriptions and repository instructions such as `AGENTS.md` or `CLAUDE.md`. Keep temporary exploration in the task context unless another worker needs it. Avoid adding a second knowledge system just to persist every agent message.

A useful handoff identifies the relevant revision, artifact, unresolved decisions and verification evidence. Ensure access is granted intentionally; shared does not mean public, and secrets or sensitive application data should not be copied into handoff documents.

## A practical decision model

Before delegating a task involving shared or persistent data, clarify five dimensions:

| Dimension | Engineering question |
|---|---|
| Lifetime | Which lifecycle events must the data survive? |
| Scope | Which components, accounts, devices, services or agents need access? |
| Authority | Which source determines the correct state? |
| Ownership | Who may create, read, update or delete it, and who enforces those rules? |
| Consistency | How fresh must copies be, and how should concurrent changes or failed writes be handled? |

This is a practical checklist synthesized during the session, not a standardized framework.

Define the required behavior rather than prematurely specifying the mechanism. Delegate repository inspection, implementation details and evidence gathering. Keep product semantics, security boundaries, acceptable data loss and conflict policy under explicit engineering control.

The goal is not maximum persistence or maximum sharing. It is the minimum architecture that provides the correct guarantees, with evidence that those guarantees hold beyond the first successful demonstration.

## Sources / Further reading

The following public documentation was checked on 2026-11-30. This note uses independently documented concepts. Detailed distributed consistency, migration and recovery strategies, and multi-agent coordination protocols were not explored in depth and are separate areas for further study.

- [Nuxt 4.x — State Management](https://nuxt.com/docs/4.x/getting-started/state-management): shared reactive state and SSR hydration.
- [MDN — Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API): browser storage scope and lifetime.
- [Redis — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/): snapshot and append-only persistence mechanisms and recovery considerations.
- [Doctrine ORM — Transactions and Concurrency](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/transactions-and-concurrency.html): transaction boundaries, optimistic and pessimistic locking.
- [PostgreSQL 16 — Transaction Isolation](https://www.postgresql.org/docs/16/transaction-iso.html): database-specific concurrency guarantees.
- [OpenAI — Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments): published environment setup and task-specific state, verified 2026-11-30.
