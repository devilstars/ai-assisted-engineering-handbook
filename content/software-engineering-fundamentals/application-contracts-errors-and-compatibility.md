---
title: "Application Contracts, Errors and Compatibility"
tags:
  - ai-engineering
  - application-contracts
  - api-design
  - compatibility
  - contract-testing
last_verified: 2026-11-30
---

# Application Contracts, Errors and Compatibility

[Learning roadmap](../../ROADMAP.md)

An **application contract** is the set of commitments one part of a system makes to another. It describes what inputs are accepted, what outputs and errors are returned, and what behavior consumers can rely on.

Contracts matter particularly when working with AI coding agents because an agent can change an API, its SDK, its consumers and its tests in a single task. Everything in the repository may still compile and pass its tests, while an already deployed client stops working. A successful implementation is not necessarily a compatible implementation.

The central principle is to give agents freedom to change implementation details while treating changes to existing contracts as separate engineering decisions.

## An interface is not the entire contract

Imagine a Nuxt application consuming a Symfony API through a TypeScript SDK:

```text
Nuxt application (consumer)
        |
        SDK
        |
   API contract
        |
Symfony API (provider)
```

The API exposes an endpoint:

```http
GET /api/articles/42
```

A successful response looks like this:

```json
{
  "id": 42,
  "title": "Healthy eating",
  "status": "published",
  "publishedAt": "2026-11-30T10:00:00Z"
}
```

The SDK describes the response:

```typescript
interface Article {
  id: number
  title: string
  status: 'draft' | 'published'
  publishedAt: string | null
}
```

The type captures part of the contract, but consumers might also rely on the following guarantees:

- A missing article produces HTTP `404`.
- An unpublished article has `publishedAt: null`.
- Non-null publication dates use UTC.
- Missing or invalid authentication produces `401`.
- Insufficient permissions produce `403`, where that is the API's documented policy. Some APIs deliberately use `404` to conceal resource existence instead.
- Reading an article does not request a change to its business state.

These are example commitments, not universal requirements for every API. The point is that a consumer needs more than the shape of a successful JSON response to interact reliably with a provider.

An interface describes how to interact with a component. A contract also describes what can be expected from that interaction. The terms overlap in practice; this distinction is a useful engineering mental model rather than a universal formal definition.

## How an agent can break a contract while passing every test

Suppose we ask Codex or Claude Code:

```text
Refactor the article API. Simplify serialization and improve naming consistency.
```

The agent decides that `publicationDate` is a better name than `publishedAt`.

Before:

```json
{
  "id": 42,
  "publishedAt": "2026-11-30T10:00:00Z"
}
```

After:

```json
{
  "id": 42,
  "publicationDate": "2026-11-30T10:00:00Z"
}
```

It updates the Symfony serializer, DTO, OpenAPI description, SDK, Nuxt application and test expectations. PHP tests, TypeScript checking, frontend tests, builds and schema validation could all pass.

However, an existing mobile application still reads `publishedAt`. An older Nuxt SPA may also remain loaded in a user's browser after the backend is deployed. Both can break even though the repository is internally consistent.

The agent has verified the new implementation against new expectations, not necessarily against the commitments made to existing consumers.

This is an illustrative scenario, not an executed experiment or a claim that a particular coding agent always behaves this way. The underlying risk exists with human developers too; agents make coordinated changes faster and easier, so controlling their scope becomes especially valuable.

A safer refactoring could rename the internal PHP property while preserving the serialized field name. If the public rename is genuinely desirable, it needs an explicit compatibility and migration decision.

## Three dimensions of compatibility

[Google AIP-180: Backwards compatibility](https://google.aip.dev/180) distinguishes three dimensions. Its guidance targets Google-style APIs and assumes independently updated consumers, but the distinction transfers well to typical full-stack systems.

| Dimension | Question | Example |
|---|---|---|
| Source compatibility | Can existing consumer code build and run against an updated library? | An unchanged Nuxt application upgrades its SDK. |
| Wire compatibility | Can existing clients still exchange data correctly with an updated server? | An installed mobile client receives JSON from a newer Symfony API. |
| Semantic compatibility | Does the interaction still mean and do what consumers reasonably expect? | A list endpoint still includes the same categories of articles. |

These dimensions overlap, but passing one does not establish the others. A TypeScript source break can happen without any HTTP change; an API behavior change can happen without any type change.

### Semantic changes are particularly easy to miss

Consider:

```http
GET /api/articles
```

Historically, the endpoint returns all articles accessible to the current user, including drafts. During an optimization task, an agent adds a query condition:

```php
$qb->andWhere('a.status = :status')
   ->setParameter('status', 'published');
```

The endpoint now returns only published articles. Its URL, response schema, status code and SDK types remain unchanged. Nevertheless, an administrative screen that displays drafts stops working.

This is a semantic breaking change. An API schema comparison alone cannot reliably detect it. Tests need to cover the actual guarantee, such as an authorized administrator being able to retrieve drafts.

**Preserving types is not the same as preserving behavior.**

## Contracts exist throughout an application

HTTP APIs are only one example. A contract exists wherever a consumer relies on a provider's interface or behavior.

| Boundary | Typical contractual commitments |
|---|---|
| Symfony API → SDK | Endpoints, payloads, status codes, errors, authentication |
| SDK → Nuxt application | Methods, return values, types, failure behavior |
| Shared UI library → application | Props, slots, events, exposed methods and event timing |
| Message producer → worker | Message format, delivery and processing assumptions |
| Application → database | Schema, constraints, data invariants and migration assumptions |
| Application → external service | Authentication, request format, failure and retry semantics |
| Application → user | Observable behavior and outcomes |

### Shared Vue component example

A common input component exposes the following interface:

```typescript
defineProps<{
  modelValue: string | null
  disabled?: boolean
}>()

defineEmits<{
  'update:modelValue': [value: string | null]
}>()
```

Renaming `update:modelValue` to `change` is an obvious interface break if the original event is removed.

A subtler change is keeping the event name and payload while changing when it fires. Previously, the component emitted immediately when the user selected a value. After a refactoring, it emits only when the dropdown closes.

TypeScript may detect nothing wrong, but automatic saving, dependent form fields and reactive validation can behave differently. Event timing is a behavioral commitment when consumers rely on it.

When reviewing an agent-generated component refactoring, inspect observable interactions as well as props and emitted event declarations.

## Explicit and implicit contracts

An **explicit contract** is documented or otherwise deliberately specified. It might be represented by an OpenAPI description, a TypeScript interface, acceptance criteria, written behavioral guarantees or tests.

An **implicit contract** is an expectation that consumers have developed around existing behavior even though it was never formally documented.

Suppose the article list has historically been sorted newest first. A frontend uses its first element as the latest article. OpenAPI describes an array but says nothing about ordering. An agent removes the `ORDER BY` clause because the explicit schema does not require it.

The schema remains valid, but the frontend's assumption is no longer guaranteed. The resulting order may vary.

This is related to the observation commonly called Hyrum's Law: as usage grows, consumers are increasingly likely to depend on observable implementation behavior. It is a warning about discovering dependencies, not a requirement to support every accidental behavior forever.

A useful distinction is between an actual dependency and an officially supported guarantee. An accidental dependency can be worth removing, but its removal should be deliberate, with an appropriate migration or communication strategy.

For coding agents, missing documentation must not automatically be interpreted as permission to change behavior. Inspect callers, existing tests, historical specifications and deployment boundaries before making uncertain changes. An agent may not be able to discover consumers outside its accessible repositories, so the engineer must account for them.

## Errors are part of the contract

A consumer relies on predictable failure behavior just as much as successful responses. An error contract includes which situations produce which status codes, the shape and meaning of error data, and any SDK-level error representation that callers depend on.

For example, changing a missing article from `404` to `200` with a `null` body can break a consumer that routes to a not-found screen only when it receives a `404`. The HTTP client's success/failure path may also change. The new behavior could be a valid design for another API, but it is not automatically compatible with the old design.

[RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html), published in July 2023 and replacing RFC 7807, defines a standard representation for machine-readable HTTP error details. It is useful when designing a consistent error interface, rather than returning arbitrary exception messages from each endpoint.

At the application boundary, preserve established status codes, error shapes and stable identifiers that consumers use for decisions. Changing an internal exception class can be harmless if its externally observable mapping remains unchanged. Changing that mapping is a separate concern.

This session established why errors belong to the contract. Detailed exception-to-HTTP mapping in Symfony, Problem Details design, SDK error types, Nuxt error handling and retry policies were not explored in depth; they remain follow-up topics.

## Reasoning about breaking changes

Consider the `Article` type introduced earlier. The important question is not simply whether the new schema is valid, but whether existing consumers still work with the changed provider or library.

| Proposed change | Compatibility assessment | Reason |
|---|---|---|
| Add an optional `description` response field | Usually compatible | Old clients may ignore extra fields; strict validators may reject them. |
| Change `id` from number to string | Breaking for the stated contract | Existing code expects numeric values. |
| Add `archived` as a possible returned status | Potentially breaking | Old clients may use exhaustive switches or reject unknown enum values. |
| Return an empty string instead of `null` for an unpublished date | Breaking for the stated behavior | The representation and meaning of an absent date change. |
| Change the default list order | Potentially breaking | Consumers may depend on the previous ordering. |
| Replace `404` with `200` and `null` | Breaking for the stated error contract | Consumers may branch on the original status code. |

Compatibility is directional. For example, adding an optional request field may allow old clients to keep calling a new server, but that does not mean a new client can send that field to every old server. Similarly, widening a set of accepted inputs differs from widening the set of possible outputs. Consider which side sends and which side receives the changed data.

Google's [AIP-180](https://google.aip.dev/180) provides more detailed examples and emphasizes that its rules are not an exhaustive test for compatibility. The real consumers and their assumptions matter.

## Making contracts visible to agents

A monorepo might contain the following illustrative structure:

```text
repository/
  backend/
  frontend/
  sdk/
  ui-components/
  docs/
    openapi.yaml
    api-behavior.md
  AGENTS.md
```

Each artifact can serve a different purpose:

| Artifact | Role |
|---|---|
| OpenAPI | Machine-readable HTTP interface description |
| TypeScript types | Static consumer-facing expectations |
| Behavioral specification | Business meaning, guarantees and important edge cases |
| Tests | Executable evidence that selected commitments hold |
| AGENTS.md or equivalent agent instructions | Policy governing how agents may change the contracts |

[OpenAPI](https://spec.openapis.org/oas/v3.2.1.html) is a language-independent description format for HTTP APIs. Version 3.2.1 was published on September 10, 2026. The version actually adopted by a project should depend on its tooling support; upgrading the specification version is not a prerequisite for good contract management.

OpenAPI can describe requests, responses and errors, and can include textual explanations of semantics. Not every behavioral guarantee is automatically enforceable from the schema, however. TypeScript types likewise do not validate incoming network data at runtime merely by existing.

### Decide what is authoritative

A contract can be represented in several places, but independently editable representations can drift apart.

For example, a project might treat a reviewed OpenAPI document as authoritative for the HTTP interface and generate SDK types from it. Another project might generate OpenAPI from annotated backend code and verify the result against an approved baseline. Either approach can work if the team defines which artifact is authoritative and how the others are derived or checked.

Do not assume that a freshly generated schema proves compatibility. It may simply describe the new implementation accurately, including its unintended breaking changes.

An agent should follow the project's chosen workflow rather than silently editing each representation until they all agree with its implementation.

## Instructing coding agents

A vague request leaves room for the agent to change commitments it considers inconvenient.

```text
Refactor the article API.
Simplify serialization and improve naming consistency.
Run the tests.
```

A contract-aware request sets the boundaries while leaving implementation decisions open:

```text
Refactor the article API without changing its existing external behavior.

Before making changes, identify the relevant API contracts and their consumers.
Preserve request and response formats, status codes, error responses and
behavioral guarantees.

If you identify a potentially breaking change, report it and propose
alternatives instead of silently introducing it.

Verify the implementation against the existing contract, not only against
updated tests. Report any consumers or assumptions you could not verify.
```

This is not a detailed implementation prescription. It does not tell the agent which classes or variables to create. It defines the permitted scope of the change and the evidence expected at the end.

A repository-wide policy can capture the same rules so that they need not be repeated in every task:

```markdown
## Application contracts

- Preserve existing public contracts unless the task explicitly authorizes
  a contract change.
- Treat API schemas, SDK interfaces, component props, emitted events and
  error formats as contract surfaces.
- Check structural and behavioral compatibility.
- Do not update existing test expectations merely to accommodate unintended
  behavior changes.
- Report intentional breaking changes and their affected consumers before
  implementation.
```

Place this in the instruction artifact appropriate to the agent and repository, such as `AGENTS.md` or the project's Claude Code instructions. The example is an engineering policy, not a claim that every agent reads the same file or that instruction text enforces compliance automatically.

### Reviewing the result

The agent can be delegated discovery of callers within accessible code, comparison of interfaces, implementation, test creation and reporting of compatibility risks. The engineer remains responsible for deciding which commitments are supported, whether breaking changes are justified, and how independently deployed consumers will migrate.

A review should ask whether the agent changed an externally visible interface, altered semantics without changing types, removed an existing expectation from a test, or assumed that all consumers deploy together. Pay particular attention to changes that update both provider and consumer in the same pull request.

Ask for evidence against the previous commitments, not merely a report that the current test suite passes. This does not prohibit legitimate test changes; when behavior is intentionally changed, test updates should reflect an explicitly approved decision.

## Verification: different checks answer different questions

The session did not include a contract-testing lab or a detailed comparison of tooling. The following is the practical boundary established by our discussion and the inspected sources.

| Check | What it can help establish | Important limitation |
|---|---|---|
| Type checking | Source-level consistency | Does not establish runtime behavior. |
| Schema validation | Whether data matches the specified shape | Does not prove the schema preserves the old interface. |
| API schema diff | Structural differences relative to a baseline | Cannot generally prove semantic compatibility. |
| Consumer/provider contract tests | Whether specified interactions remain mutually understood | Cover only the interactions and expectations expressed. |
| Functional or integration tests | Whether selected operations produce the intended behavior and side effects | Can miss unsupported assumptions or untested consumers. |

[Pact's documentation on contract and functional tests](https://docs.pact.io/consumer/contract_tests_not_functional_tests) distinguishes testing the messages exchanged across a boundary from testing the full effects of a provider operation. For example, agreeing on an order-creation request and response does not itself establish that an order was correctly saved to the database.

The appropriate verification strategy depends on the boundary. A high-value API might benefit from an approved schema baseline, tests for established error cases, and behavioral tests for sorting and access rules. A small private helper may only need normal unit tests.

An optional review exercise is to take an existing API refactoring and identify which tests would fail if the old field were renamed, an enum member were added or sorting were changed. No separate training application is necessary.

## Evolution, deployment and versioning

**A monorepo enables coordinated source changes; it does not guarantee coordinated production updates.**

An API may be deployed while older mobile clients remain installed or older frontend bundles are still running. Workers can also be upgraded independently of message producers. Compatibility decisions should reflect actual deployment behavior rather than repository layout.

If a public rename is needed, a possible migration is to preserve the old field while introducing the new field, migrate consumers, then remove the old field under an agreed policy. Even the additive phase needs to account for strict consumers. If simultaneous support is impractical, a versioned interface or a deliberately coordinated breaking release may be appropriate.

[Semantic Versioning 2.0.0](https://semver.org/) connects changes to a declared public API with version increments: incompatible changes require a major increment, compatible additions a minor increment, and compatible bug fixes a patch increment. It is particularly useful for versioned SDKs and libraries. A version bump communicates a compatibility decision; it does not by itself protect old clients or implement a migration.

Detailed deprecation schedules, compatibility matrices, versioned APIs and deployment sequencing were not studied during this session. They deserve further treatment when a project needs to evolve a contract across independently released systems.

## How much formalization is worthwhile?

Not every internal interface requires its own specification, schema-diff tooling or consumer-driven contract testing. Match the amount of control to the cost of breaking the boundary and how independently its consumers evolve.

| Boundary | Typical level of contract discipline |
|---|---|
| Private helper within one class | Low; ordinary code review and relevant tests |
| Internal service | Depends on callers, ownership and release independence |
| Shared UI component | Moderate to high, especially for behavior used by many screens |
| SDK consumed by multiple applications | High |
| API serving independently updated mobile clients | High |
| Public API for external developers | Very high |

A small internal service with a single coordinated consumer may not need a separate contract-testing platform. An API with unknown external consumers should generally make fewer assumptions about their ability to update. Choose the simplest mechanism that gives sufficient evidence for the risk involved.

## Key takeaways

- A contract covers observable behavior, not just data structures and method signatures.
- Source, wire and semantic compatibility answer different questions.
- Errors, event timing, default ordering and null semantics can all be contractual.
- Internally consistent agent-generated changes may still break deployed consumers.
- Explicit documentation is useful, but existing implicit dependencies also need investigation.
- Give the agent implementation freedom within approved boundaries; reserve contract changes for deliberate engineering decisions.
- Combine structural checks with appropriate behavioral evidence rather than relying on a green build alone.

## Sources / Further reading

The following primary sources were revisited on November 30, 2026. They support the concepts above; no executed agent experiments are represented in this note.

- Google, [AIP-180: Backwards compatibility](https://google.aip.dev/180), originally created July 23, 2019. Compatibility dimensions and API evolution guidance.
- OpenAPI Initiative, [OpenAPI Specification 3.2.1](https://spec.openapis.org/oas/v3.2.1.html), September 10, 2026. HTTP API description standard.
- IETF, [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html), July 2023. Standardized HTTP error representation.
- Pact, [Contract Tests vs Functional Tests](https://docs.pact.io/consumer/contract_tests_not_functional_tests), documentation checked November 30, 2026. Scope and limitations of interaction-based contract testing.
- [Semantic Versioning 2.0.0](https://semver.org/), specification checked November 30, 2026. Public API declarations and compatibility-related release numbering.

The note focuses on application contracts and compatibility; detailed error design, contract-testing tooling and migration strategies remain related follow-up topics.
