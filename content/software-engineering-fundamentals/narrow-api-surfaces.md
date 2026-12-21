---
title: "Specification-based delivery — Narrow API surfaces"
tags:
  - ai-engineering
  - specification-based-delivery
  - api-design
  - software-architecture
  - agent-context
last_verified: 2026-12-03
---

# Narrow API surfaces

[Learning roadmap](../../ROADMAP.md)

A **narrow API surface** exposes the capabilities a consumer actually needs while hiding internal decisions and avoiding unnecessary behavioral commitments. It matters because every exposed operation, option, data field and guarantee creates something consumers can depend on and maintainers must preserve.

In AI-assisted software engineering, the same boundary also limits how many architectural decisions an agent must make to complete a task. A frontend agent should be able to mark a library item as read without understanding the backend's persistence model or reconstructing its business rules.

The central idea is to be **strict at the boundary and flexible inside it**. The engineer defines the supported capabilities, contracts and invariants; the implementation agent chooses how to deliver them within the existing architecture.

## A concrete example: Content Library

Consider an illustrative Symfony backend, Nuxt frontend and TypeScript SDK. Users can browse materials, open an item and mark it as read. These examples are conceptual, not excerpts from a real project or executed experiments.

### A wide interface

An implementation agent might expose a flexible service like this (PHP signatures shown as an interface for clarity):

```php
interface ContentService
{
    public function getRepository(): ContentRepository;
    public function getEntity(string $id): Content;
    public function save(Content $content): void;
    public function updateFields(string $id, array $fields): void;
    public function setStatus(string $id, string $status): void;
    public function updateProgress(string $id, array $data): void;
    public function flush(): void;
}
```

This looks reusable, but it transfers responsibility to the caller. The caller must know which fields can change, which transitions are valid, how reading state relates to a user, where authorization happens, when to persist changes and which side effects are required.

An agent asked to implement marking an item as read could choose `setStatus()`, `updateFields()`, `updateProgress()` or direct entity mutation. Several approaches might compile, yet violate the intended behavior. For instance, reading state might accidentally become global rather than per-user.

### A narrow interface

Instead, expose supported operations around consumer intent:

```php
interface ContentLibrary
{
    public function listItems(UserId $userId): LibraryItemList;

    public function getItem(
        UserId $userId,
        ContentId $contentId
    ): LibraryItemView;

    public function markAsRead(
        UserId $userId,
        ContentId $contentId
    ): void;
}
```

The types stand for application-specific identifiers and read models. The authenticated identity must come from a trusted source; accepting a user ID in an internal method does not itself enforce authorization.

The consumer expresses an intention. The owning module decides how to validate the operation, maintain invariants, store data and handle side effects. An invariant is a condition that must remain true across valid operations, such as a user's reading state never modifying another user's state.

```text
Wide boundary:
Consumer -> entities / repositories / setters / persistence

Narrow boundary:
Consumer -> markAsRead(userId, contentId)
                        |
                        v
            authorization, business rules,
            persistence and side effects
            (owned by the module)
```

The complexity has not disappeared. It has moved to the place responsible for it. The agent implementing `markAsRead()` still needs the relevant backend context; the agent consuming it does not need the same context.

## What makes a surface narrow?

Counting methods is not enough. Consider an interface with just one method:

```php
interface ContentService
{
    public function execute(array $operation): mixed;
}
```

```php
$service->execute([
    'action' => 'update',
    'entity' => 'content',
    'id' => $id,
    'fields' => ['status' => 'read'],
]);
```

Its effective surface may be enormous. Consumers must understand the action vocabulary, entity names, field names, valid combinations and result types. Reducing the number of methods has merely hidden the complexity in an unstructured protocol.

The following five dimensions are a practical review heuristic, not a standardized taxonomy.

| Dimension | Wide surface | Narrow surface |
| --- | --- | --- |
| Operations | Overlapping ways to do the same thing | Distinct capabilities with clear purposes |
| Inputs | Arbitrary fields and combinations | Defined, meaningful inputs |
| Outputs | Internal entities and unnecessary data | Consumer-relevant results |
| Behavior | Caller orchestrates business rules | Module owns valid execution |
| Dependencies | Caller knows internal components | Caller depends on the contract |

A small API can still be difficult to understand. Conversely, an API with many well-separated operations can be appropriately narrow for each consumer. The goal is the smallest **sufficient** surface, not the smallest possible method count.

### The SDK boundary

A generic HTTP transport might expose:

```typescript
interface HttpTransport {
  request<T>(
    method: string,
    path: string,
    data?: unknown
  ): Promise<T>
}
```

A feature-facing SDK can instead expose:

```typescript
interface LibraryClient {
  listItems(): Promise<LibraryItem[]>
  getItem(id: string): Promise<LibraryItem>
  markAsRead(id: string): Promise<void>
}
```

Both abstractions can coexist. The transport is useful internally; the feature client prevents every Nuxt component or agent from choosing its own paths, request shapes and response assumptions. TypeScript types alone do not validate arbitrary runtime responses, so the contract still needs appropriate verification.

## The architectural foundation

Narrow API surfaces are not an invention of AI-assisted engineering. They draw on information hiding, encapsulation, interface segregation, low coupling and design by contract.

### Information hiding

David Parnas's [On the Criteria to Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623) (December 1972) argues for decomposition around design decisions that should be hidden from other modules rather than simply around processing steps.

A particularly instructive example in the paper concerns an unnecessary ordering guarantee. Requiring a specific order for generated circular shifts constrained future implementations even though consumers did not need that ordering. The lesson extends beyond private fields: even observable behavior can reveal too much or impose unnecessary obligations.

Suppose reading progress moves from a relational table to an event-based implementation. If consumers depend only on `markAsRead()` and the documented reading-state behavior, the change may remain local. If they depend on database-shaped payloads, repository access or internal status transitions, it can propagate through the SDK, frontend, mocks and tests.

This is a reduction in potential *blast radius*: the extent of the system affected by a change. It is not a guarantee of zero downstream changes. A different persistence strategy might change consistency, latency or failure behavior, which would matter if those properties are part of the contract.

### Public is not always published

Martin Fowler's [Published Interface](https://martinfowler.com/bliki/PublishedInterface.html) (26 December 2003) distinguishes language-level public access from interfaces used by consumers outside the defining codebase. Published contracts are harder to change when the maintainer cannot update every caller.

A monorepo may allow coordinated refactoring, but a package consumed by independently released applications has stronger compatibility obligations. Do not treat every PHP `public` method as a permanent external API. Conversely, an internal module boundary can still deserve protection even when all packages share a repository.

## Specify the boundary before implementation

A functional requirement alone may leave important integration decisions unresolved:

```markdown
Implement reading progress for library items.

- Users can mark items as read.
- Persist reading progress.
- Display reading status in the UI.
- Add appropriate tests.
```

A backend agent and a frontend agent could both implement reasonable solutions that disagree about the endpoint, request payload, response shape or SDK method. The specification describes the destination but not the agreement between the implementations.

A boundary-focused specification might instead say:

```markdown
## Public API

PUT /library/items/{id}/read

No request body.
The current user is identified by authentication.

Responses:
- 204: item successfully marked as read
- 401: unauthenticated
- 404: item does not exist or is inaccessible

## SDK

markAsRead(id: string): Promise<void>

## Behavioral guarantees

- Repeated requests are safe and leave the item marked as read.
- Users can modify only their own reading state.
- The item must be accessible to the current user.
- Existing item responses expose `isRead`.

## Implementation freedom

Persistence, repository structure and internal services
are implementation decisions.
```

These are illustrative contract choices, not universal HTTP rules. The 404 policy is a deliberate choice to avoid distinguishing missing and inaccessible items. A real contract should also define relevant error handling, consistency and side-effect semantics. For example, a retry must not duplicate a business effect that is required to occur only once.

Notice what is absent: controller names, Doctrine mappings, table names, file paths and internal service methods. The agent remains free to follow existing project conventions. It is not free to silently change the approved public boundary.

[OpenAPI](https://spec.openapis.org/oas/v3.2.1.html) can express the structural HTTP contract, including paths, schemas and documented responses. Version 3.2.1 was published on 10 September 2026 and was the latest published version at verification. There is no need to upgrade an existing OpenAPI toolchain merely to adopt this design principle. Behavioral requirements such as authorization and idempotency need implementation and tests, not just a schema.

| Specification style | Consequence |
| --- | --- |
| Only broad requirements | Agent must invent important integration decisions |
| Detailed implementation recipe | Human unnecessarily constrains internal design |
| Explicit, sufficient public contract | Integration decisions are controlled while implementation remains flexible |

## What changes when agents do the work?

A broad boundary creates more plausible implementation paths and requires more context to choose among them. This matters when agents work in separate sessions, receive partial repository context or independently implement adjacent layers.

With the example above, a backend agent owns the route and its behavior, an SDK agent consumes the approved HTTP contract, and a frontend agent consumes the approved SDK. Mocks can support frontend work before the backend is available. The integration contract, rather than one agent's conversational history, coordinates their work.

Potential benefits include:

- **Context isolation:** consumers need fewer internal implementation details.
- **Reduced ambiguity:** fewer competing ways to express a supported intent.
- **Independent implementation:** agents can work on opposite sides of an agreed boundary.
- **Predictable verification:** a stable contract gives reviewers and tests an explicit target.
- **Reduced blast radius:** internal changes are less likely to affect consumers.

These are engineering expectations, not measured guarantees for a particular model. Agents can still misunderstand a contract or bypass an interface. Parallel execution also requires coordination over shared artifacts and integration testing; a narrow API does not provide either automatically.

The human should approve changes to business capabilities, authorization, compatibility and published behavior. An agent can propose the contract, identify redundant operations and implement its internals. Escalate a required boundary change instead of letting an implementation agent make it silently.

## Practical instructions and review

Before implementation, ask Codex or Claude Code to review the proposed boundary:

```text
Review the proposed public API before implementation.

For each operation:
- Identify the consumer requirement it satisfies.
- Check whether an existing operation is sufficient.
- Avoid exposing implementation details.
- Keep business invariants inside the owning module.

Propose the smallest sufficient public contract.
Identify unnecessary methods, fields and configuration
options. Explain the trade-offs of removing them.

Do not implement anything yet.
```

A reusable repository instruction, for example in `AGENTS.md` where supported by the agent, can establish the policy:

```markdown
## Public API boundaries

Expose only capabilities required by consumers.

Keep persistence models, repositories and internal
orchestration behind module boundaries.

Do not expand an existing public API unless required
by the specification.

If the task requires a contract change, identify it
and obtain approval before implementation.
```

This is sample guidance, not a claim that every tool loads the same instruction file. More importantly, instructions are not enforcement. An agent may overlook them or interpret them differently.

For a review, inspect public API and SDK diffs, new exports, dependency changes and the actual consumer usage. In the example, verify that repeated requests preserve the required reading state, inaccessible items cannot be modified, one user's action does not change another user's state, and the frontend uses the agreed SDK operation.

Possible enforcement mechanisms include package exports, dependency rules, architecture tests, OpenAPI compatibility checks and contract tests. These mechanisms were identified in the session but not explored in depth or executed. Select them according to the existing repository rather than introducing a new harness merely to enforce one boundary.

## The same principle in a shared UI library

Consider a modal component that exposes numerous behavioral and visual settings:

```typescript
interface ModalProps {
  open: boolean
  title: string
  closeOnEscape: boolean
  closeOnBackdrop: boolean
  trapFocus: boolean
  restoreFocus: boolean
  lockScroll: boolean
  zIndex: number
  transitionDuration: number
}
```

The consumer is now responsible for many decisions that could belong to the design system. An agent adding a dialog might choose inconsistent focus management, scrolling or animation behavior.

If the product's modal requirements are consistent, a feature-facing component could have a smaller prop surface:

```typescript
interface ModalProps {
  open: boolean
  title: string
  dismissible?: boolean
}
```

The component owns the remaining behavior. This is only an illustrative props interface, not a complete Vue component contract: real usage also requires content, close events and other appropriate accessibility semantics. Define exactly what `dismissible` controls; it should not accidentally remove an essential accessible way to exit a dialog.

Accessibility requirements should normally be built into the component rather than delegated to every caller. If distinct consumers genuinely need independent escape and backdrop behavior, expose the necessary options or provide a lower-level primitive. A smaller API must not erase legitimate requirements.

## Agent-facing tools: related evidence, different boundary

An application's API and an agent-computer interface are not the same thing. The first coordinates software components; the second controls how an agent accesses information and acts on an environment. The research below is directly about the latter, but informs the design intuition for both.

### SWE-agent (2024)

[Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793), first submitted 6 May 2024 and revised 11 November 2024, studies a specialized interface for repository navigation, editing and execution. It provides evidence that interface design affects coding-agent performance. Compact interactions and useful feedback can improve the agent's ability to operate compared with less tailored tooling.

### Anthropic's engineering guidance (2025)

[Writing effective tools for agents — with agents](https://www.anthropic.com/research/writing-tools-for-agents), published 11 September 2025, recommends choosing tools deliberately, defining clear boundaries between capabilities, returning relevant context and evaluating tool designs against realistic tasks. Task-oriented tools may be preferable to exposing many overlapping low-level operations that the agent must coordinate.

### Tool architecture experiments (2026)

[The Devil Is in the Interface: Evaluating How Tool Architecture Shapes Coding Agent Behavior](https://arxiv.org/abs/2608.11386), submitted 11 August 2026, compares six tool architectures across three actors and 11,700 trajectories. The authors report up to 4.7 times greater consistency with some structured low-level interfaces relative to a bash-only baseline. Python CodeAct-style interfaces achieved similar task performance with 41.6% fewer steps and 56.3% lower token usage in their experiments.

This is a preprint, and the reported effects are specific to its experimental setup. It also shows why the lesson is not simply to remove flexibility: a composable programming interface can be effective when it organizes complex operations well.

**Evidence boundary:** none of these studies establishes a universal percentage improvement from narrowing Symfony endpoints or SDK methods. Applying the same design intuition to application boundaries is a recommendation supported by classical software engineering principles, not a direct experimental result.

## Trade-offs and when not to narrow further

A narrow API is useful when requirements are understood and the owning module can enforce coherent business behavior. It is excessive when it removes necessary flexibility, makes clients perform awkward sequences of calls or produces a separate wrapper for every trivial variation.

A query builder, general HTTP client, GraphQL schema or low-level UI primitive may intentionally support many combinations. Flexibility is part of its job. A feature-oriented facade can coexist with that general-purpose layer; restrict who needs to depend on which layer rather than eliminating useful primitives.

Likewise, CRUD is not inherently wrong. Google's [AIP-121: Resource-oriented design](https://google.aip.dev/121) (26 January 2019) favors standard resource methods where suitable and permits custom methods where needed. It also cautions against making a public API mirror its database schema. Use a standard resource operation when it captures the intended semantics; use a business operation when a generic update would transfer important responsibility to the caller.

Common failure modes include:

- Hiding a broad protocol behind one generic `execute()` method.
- Returning internal entities from otherwise task-oriented operations.
- Exposing switches for business or accessibility invariants that should remain fixed.
- Omitting errors or consistency guarantees in an attempt to keep the spec short.
- Creating excessive specialized methods or network round trips for legitimate variations.
- Treating a documented boundary as enforced without checking imports, behavior or integration.

An API can be narrow but incomplete. Required behavior, error semantics and compatibility promises still belong in the contract. Narrowness is not a substitute for authorization, testing or sound domain modeling.

## A practical decision rule

For each proposed public operation or field, ask which consumer requirement justifies it, whether an existing capability suffices, what knowledge it forces the consumer to acquire, and what future implementation choices it prevents. Keep what is necessary for supported use cases and hide everything else that the owning module can safely decide.

An optional small exercise is to review one existing SDK client or UI component and identify an exposed option that no consumer actually needs. Check usage and compatibility before removing it. No separate training application or mandatory lab is needed.

The transferable lesson is to give agents a clear contract that describes **what must be true**, not a recipe for every internal step. This makes specification-based delivery more composable without confusing implementation freedom with freedom to change the agreement.

## Sources and further reading

- David L. Parnas, [On the Criteria to Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), December 1972. [Accessible transcription](https://www.12000.org/my_notes/old_unix_notes/ACM_classics/may_96_criteria_to_be_used_in_decomposing_programms/index.html).
- Martin Fowler, [Published Interface](https://martinfowler.com/bliki/PublishedInterface.html), 26 December 2003.
- Google, [AIP-121: Resource-oriented design](https://google.aip.dev/121), 26 January 2019.
- OpenAPI Initiative, [OpenAPI Specification v3.2.1](https://spec.openapis.org/oas/v3.2.1.html), 10 September 2026.
- Yang et al., [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793), May 2024, revised November 2024.
- Anthropic Engineering, [Writing effective tools for agents — with agents](https://www.anthropic.com/research/writing-tools-for-agents), 11 September 2025.
- Xu et al., [The Devil Is in the Interface: Evaluating How Tool Architecture Shapes Coding Agent Behavior](https://arxiv.org/abs/2608.11386), 11 August 2026, preprint.
