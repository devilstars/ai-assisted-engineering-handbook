---
title: "Application boundaries and dependencies"
tags:
  - ai-engineering
  - software-architecture
  - modularity
  - dependencies
  - coding-agents
last_verified: 2026-11-30
---

# Application boundaries and dependencies

[Learning roadmap](../../ROADMAP.md)

An **application boundary** defines what a part of a system is responsible for, what other parts may know about it, and how they are allowed to interact with it. Boundaries make changes more predictable: implementing a feature should not require understanding or modifying unrelated parts of the application.

For AI-assisted engineering, the practical benefit is that an agent can investigate a large repository while implementing a change within a well-defined architectural scope. A solution can compile, pass its tests and still be architecturally wrong if it introduces dependencies that make future changes harder.

This is an established software engineering concern, not a new architectural pattern invented for AI. Martin Fowler's [Refactoring Module Dependencies](https://martinfowler.com/articles/refactoring-dependencies.html) (2015) explores how separating responsibilities and controlling dependencies allows developers to reason about parts of a system independently. Applying the same principle to coding agents is an engineering recommendation.

## A concrete example: publishing content

Imagine a Symfony application with three modules:

- **Library** owns content, categories and publication rules.
- **Users** owns user profiles and subscription preferences.
- **Notifications** owns notification delivery, channels and templates.

All three may live in one repository, one PHP process and one MySQL database. These are illustrative examples, not code from an existing employer or an executed experiment.

The feature request is simple: when an administrator publishes a material, notify users who have subscribed to relevant updates.

### Without clear boundaries

An agent might search for existing services and create a handler with these dependencies:

```php
class PublishContentHandler
{
    public function __construct(
        private UserRepository $users,
        private EmailSender $emailSender,
        private ContentRepository $content,
    ) {}

    // Publication, recipient lookup and email delivery.
}
```

The handler publishes the material, selects users, checks their preferences, builds the message and sends the email. This can satisfy the immediate requirement. But Library now knows how Users stores information and how Notifications delivers messages.

Later, adding push notifications, changing the subscription model, moving email delivery to a queue or centralizing notification preferences may require changes to Library. Those concerns do not belong to content publication itself.

### With clear boundaries

Library publishes content and announces the fact through an agreed event contract:

```php
$this->eventDispatcher->dispatch(
    new ContentPublished($content->getId())
);
```

Notifications subscribes to the event, resolves the recipients through an approved Users interface and handles delivery.

```text
Library -- publishes --> ContentPublished
                              |
                              v
                        Notifications
                              |
                              v
                        Users public API
```

The arrows here describe runtime interactions, not source-code imports. Library does not need to know which notification channels exist or whether any subscriber handles the event. Notifications still depends on the event contract and the meaning of its data; the dependency has not disappeared.

Events are only one option. If publication explicitly requires a synchronous notification operation with a meaningful result, a call to an appropriate public service may be simpler. An application-level orchestrator can also coordinate separate modules without moving all the logic into one of them.

The important decision is who owns each responsibility, not whether the interaction uses an event or a method call.

The example omits production delivery concerns. Dispatching an event does not automatically make it asynchronous, durable or transactional. If notification delivery must survive crashes or follow a committed database change, transaction timing, retries, idempotency and potentially a transactional outbox need separate consideration.

## A directory is not necessarily a boundary

Consider the following structure:

```text
src/
├── Library/
├── Users/
└── Notifications/
```

If every module freely imports every other module's classes and modifies its data, this is primarily a file organization convention. A meaningful architectural boundary defines more than where code is located.

| Property | Question it answers |
|---|---|
| Responsibility | What behavior belongs here? |
| Ownership | Which data and business rules does this part control? |
| Public interface | How may other parts interact with it? |
| Internal implementation | What details should remain private? |
| Dependency rules | Which other parts may this code depend on? |

One possible module structure is:

```text
Library/
├── PublicApi/
│   ├── ContentPublished.php
│   └── ContentQueryInterface.php
└── Internal/
    ├── ContentRepository.php
    ├── ContentEntity.php
    └── PublishContentHandler.php
```

Other modules may consume the supported public contracts rather than directly importing internal repositories or persistence entities. This is an illustrative convention, not a required Symfony directory layout. PHP does not enforce module privacy simply because a namespace contains `Internal`.

A public interface is not necessarily an HTTP API or a PHP `interface`. It can be an exported function, a service, an event schema, a package entry point or another explicitly supported contract. What matters is that callers depend on intentional behavior rather than incidental implementation details.

Data ownership matters even when modules share a database. If Users owns subscription preferences, other modules should not bypass its rules by updating those tables directly. Read-only projections or cross-module queries may be reasonable when deliberately designed and documented; sharing storage does not automatically give every module unrestricted ownership of every record.

## Boundaries exist at several levels

A Symfony and Nuxt system may have several overlapping architectural boundaries.

| Boundary | Example | Purpose |
|---|---|---|
| Application | Nuxt frontend and Symfony API | Separate application responsibilities and communication contracts |
| Package | Frontend, SDK, UI component library | Control imports and reuse |
| Business module | Library and Users | Separate business capabilities and ownership |
| Layer | Domain, Application, Infrastructure | Control dependencies between policies and implementation details |
| Data ownership | Users and subscription settings | Preserve business rules and consistency |
| External integration | Application and AWS SES | Isolate external technology and service contracts |
| Trust | Browser and authenticated backend | Validate input and enforce authorization |

These boundaries serve different purposes. A package boundary is not automatically a security boundary. A backend must enforce authorization even if the frontend hides restricted actions. A domain boundary is also not necessarily a deployment boundary.

A modular monolith can maintain clear internal boundaries without introducing network calls or separate databases. Fowler's [Microservice Trade-Offs](https://martinfowler.com/articles/microservice-trade-offs.html) (2015) discusses how service separation can reinforce boundaries but adds distributed-system costs. Do not introduce microservices merely to make a repository easier for an agent to understand.

## Understanding dependencies

A dependency exists when one part of the system relies on another part's existence, behavior, data or contract. An import is a particularly visible source-code dependency, but it is not the only kind.

For example, a handler might depend on an interface, a package might rely on another package's exported types, and a consumer might rely on an event schema. A database query against another module's table creates a dependency even without importing that module's classes.

Two important concepts are **control flow** and **source-code dependency**:

- Control flow describes which component calls another at runtime.
- Source-code dependency describes which component must know about another component's declarations or types.

These directions can differ.

### Dependency inversion

Suppose an application handler must store content. A direct dependency on the infrastructure implementation looks like this:

```php
class PublishContentHandler
{
    public function __construct(
        private DoctrineContentRepository $repository,
    ) {}
}
```

The application handler now explicitly knows about the Doctrine repository. Constructor injection makes that dependency visible, but does not by itself invert its architectural direction.

Instead, the application can define the persistence contract it needs:

```php
interface ContentRepositoryInterface
{
    public function save(Content $content): void;
}

class PublishContentHandler
{
    public function __construct(
        private ContentRepositoryInterface $repository,
    ) {}
}
```

The infrastructure implementation implements that interface, and Symfony's dependency injection configuration connects the contract to the implementation.

```text
Source-code dependencies:

Application handler --> Application repository interface
                                   ^
                                   |
                        Doctrine implementation

Runtime invocation:

Application handler --> Doctrine implementation
                        (through the interface)
```

The handler still invokes the Doctrine implementation at runtime. But it no longer imports the concrete infrastructure class. The infrastructure implementation depends on the inner contract instead.

This is dependency inversion. Robert C. Martin explains the inward dependency rule in [The Clean Architecture Dependency Rule](https://www.informit.com/articles/article.aspx?p=2832399) (2017). Alistair Cockburn's original [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/) paper (2005) describes a related approach: applications communicate through ports, with adapters translating between those ports and external technologies.

Dependency inversion is useful when a core business policy should remain independent of implementation details. It is not a requirement to create an interface for every class. In a simple CRUD module, directly using an established persistence service may be a sensible trade-off.

### Coupling, cohesion and dependency graphs

Coupling is the degree to which parts of a system rely on one another. Cohesion describes how closely related the responsibilities within a part are. Good boundaries generally aim for cohesive modules with limited, deliberate coupling between them.

A dependency graph represents components as nodes and their dependencies as directed edges. If A depends on B and B depends on C, A may be indirectly affected by changes to C. If A depends on B and B depends on A, there is a cycle that can make independent evolution harder.

A graph without cycles is not proof of good architecture: an acyclic graph may still contain inappropriate dependencies or data ownership violations. Conversely, not every dependency is harmful; collaboration requires some shared contracts.

These are orientation concepts. Detailed graph analysis, transitive dependency management and techniques for breaking cycles were identified as follow-up topics rather than fully explored in this session.

## Example: a Nuxt monorepo and shared components

Imagine these packages:

```text
packages/
├── frontend/
├── sdk/
└── ui-components/
```

The frontend consumes the SDK and shared UI components. The SDK provides API communication. The UI package is intended to be reusable independently of application-specific stores and workflows.

A task for a coding agent might be: add a reusable content card that displays the title, status and author.

### A working but inappropriate solution

The agent creates the card inside the UI package and imports the application's store:

```ts
import { useContentStore } from '@app/frontend/stores/content'
```

Or it fetches data directly from the backend:

```ts
const { data } = await useFetch('/api/content')
```

These snippets could work in a particular Nuxt application, but the component now relies on application-specific state or networking. Using it in Storybook or another application may require recreating that environment. If the frontend already imports the UI package, the reverse import can also introduce a package-level cycle.

### A boundary-preserving solution

A presentational card receives its data from the caller:

```vue
<script setup lang="ts">
defineProps<{
  title: string
  status: 'draft' | 'published'
  author: string
}>()
</script>
```

Here the status union is illustrative. In a real project, decide whether the component owns a presentation-specific type or consumes an explicitly approved shared contract. Importing an SDK type without considering the dependency policy could undermine the same boundary.

The frontend retrieves the data, maps it to the card's props and handles application behavior. The card handles rendering.

```text
Allowed source dependencies:

Frontend --> UI components
    |
    +------> SDK

Not allowed in this design:

UI components --> Frontend
SDK           --> Frontend
UI components --> SDK
```

This is a design choice for an independent UI package, not a universal rule. A separate application-component package might deliberately depend on the SDK. If so, that is a different responsibility with a different dependency policy. Distinguish a design-system component from a feature component that intentionally owns application behavior.

## What changes when an agent does the work?

An agent can search broadly, find a convenient existing class, create an import and make the tests pass. None of those steps guarantees that the chosen dependency is appropriate.

The agent's filesystem permissions answer whether it is technically permitted to edit a file. Architecture answers whether that file should participate in the solution. Task scope answers whether changing it is authorized for the current feature. These are separate concerns.

A useful working model is to give agents enough visibility to understand surrounding modules, but clearly specify which architectural relationships they may create or alter. Overly narrow read access can hide essential integration context; unrestricted write scope without architectural rules can lead to unnecessary coupling.

There is no requirement to specify every class, method or file in a task. Express the desired behavior and the constraints within which the implementation must fit. Let the agent choose implementation details where those decisions are reversible and local.

## Record architectural rules in the repository

Codex recognizes `AGENTS.md` as repository guidance, as documented in OpenAI's [Iterating Development Workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex). Claude Code supports persistent project instructions through `CLAUDE.md`; see [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works). Both documentation pages were checked on 2026-11-30.

A concise architecture section can be more useful than repeating the same rules in every feature prompt:

```markdown
## Architecture boundaries

- Frontend may depend on SDK and UI components.
- SDK must not depend on frontend or UI components.
- UI components must remain independent of application
  stores, API clients and business workflows.
- Backend modules communicate through supported public
  interfaces or explicitly approved integration events.
- A module must not directly modify data owned by another module.

If a task requires changing an existing boundary or introducing
an unapproved cross-module dependency, explain the reason and
request approval before making that change.
```

This describes an example architecture rather than imposing these rules on every repository. Adopt rules that reflect the actual intended design. Maintain a short architecture document with rationale if the rules cannot be understood in isolation. Keep agent instructions consistent with it.

### Does repository guidance actually help?

OpenAI's [Custom Code Review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex) reports an internal evaluation with known violations and safe counterexamples. Rule-guided variants detected 98% of required custom findings in the primary suite, compared with 58.3% in the baseline control.

This is evidence for the value of explicit project rules in that code-review evaluation, not proof that arbitrary coding agents always obey instructions or that these percentages apply to architecture violations in another repository. It is vendor-reported evidence, not an independent replication. Repository instructions influence model behavior; they are not deterministic enforcement.

## A practical agent workflow

For changes where boundaries might be involved, ask the agent to identify the existing ownership and contracts before editing. A lightweight instruction is enough:

```text
Implement the content publication notification feature.

First identify the modules that own publication, recipient
preferences and notification delivery. Inspect the existing
public interfaces, events and architecture rules.

Keep the implementation within the existing boundaries. Do not
introduce direct access to another module's internal repositories
or change data ownership without approval.

If an additional cross-module contract is necessary, explain
why the existing contracts are insufficient before creating it.

Run the relevant functional and architecture checks. In your
summary, identify any new cross-module dependencies and explain
why they are allowed. Report checks that could not be run.
```

For a UI-only task, the same idea can be much shorter: implement the reusable card without importing application stores or initiating network requests inside the UI package.

During review, inspect the actual diff and verify any new imports, package dependencies, service wiring, event contracts and cross-module data access. Ask whether tests cover the expected behavior and whether the architecture checks cover the changed dependency. Do not accept a statement that no boundaries were violated without supporting evidence.

The developer should approve changes to business ownership, new architectural relationships and significant cross-module contracts. Agents can investigate alternatives, propose designs and implement approved changes. This allocation of authority is a recommendation for managing long-term consequences, not a claim that agents cannot perform architectural reasoning.

## Enforcing boundaries beyond instructions

Different mechanisms address different kinds of failure.

| Mechanism | Role |
|---|---|
| Architecture documentation | Records intended relationships and why they exist |
| `AGENTS.md` / `CLAUDE.md` | Provides durable guidance to coding agents |
| Public interfaces and package entry points | Expose supported interaction contracts |
| Static analysis | Detects configured forbidden source dependencies |
| Integration and contract tests | Verify interactions and expected behavior |
| CI | Rejects changes when mandatory checks fail |
| Human review | Evaluates architectural trade-offs and exceptions |

For PHP, [Deptrac configuration](https://deptrac.github.io/deptrac/configuration/) documents how to define architecture layers and a ruleset governing permitted dependencies. For example, a project may configure a controller layer to depend on services, and services to depend on repositories. A module-based design could instead distinguish each module's internal and public code.

Deptrac works on the dependencies its configured analysis can detect. It cannot prove that a module respects ownership at runtime or that a SQL query preserves another module's business invariants. Tests and review cover different risks. Likewise, a functional test passing is not evidence that the architecture is correct.

For TypeScript packages, package exports, import restrictions and dependency analysis can play similar roles. Select mechanisms appropriate to the existing build and repository structure rather than assuming all imports are automatically restricted by directory names.

When a rule is important and mechanically checkable, prefer a deterministic check alongside agent guidance. In CI, make the check mandatory if violations should block merging. Review the checks themselves: an agent should not silently weaken the rule or add broad exceptions merely to make the pipeline pass.

No analyzer was installed or executed in this session. The discussion established the mechanism and its role, not a tested configuration for a particular project.

## Trade-offs and common mistakes

Strong boundaries are useful when separate responsibilities change independently, when a package must be reused, when several teams work in one repository or when agents make frequent changes in different areas. Their cost is additional contracts, mapping, configuration and coordination.

Avoid treating architecture as a requirement to maximize the number of abstractions. Creating an interface around every class, publishing events for straightforward synchronous operations, or splitting a small module into many packages can create complexity without meaningful independence.

Other common mistakes include confusing a directory with an enforced boundary, assuming dependency injection automatically means dependency inversion, treating all cross-module calls as violations, hiding application-specific logic in shared packages, and bypassing data ownership through direct database access.

In legacy applications, first discover the real dependencies and distinguish existing exceptions from newly introduced violations. It may be more practical to prevent new violations and improve one boundary at a time than to demand a full rewrite. If a legitimate feature requires crossing a boundary, revisit the design deliberately instead of teaching agents to work around it.

## Quick reference

Before accepting an agent-generated change, ask:

1. Which part of the system owns this behavior and the data it modifies?
2. Is the change using a supported public contract or relying on internal implementation details?
3. Are any new source dependencies introduced, and are they allowed in that direction?
4. Does the change introduce hidden runtime, data or configuration dependencies?
5. Do the relevant architecture and behavior checks pass, and what do they actually establish?
6. Is a new architectural decision necessary, or can the agent work within the existing design?

The central idea is not to minimize the number of files an agent sees or edits. It is to control the responsibilities and dependencies created by each change. Broad understanding of the system and disciplined implementation scope are compatible.

## Sources / Further reading

All links below were rechecked on 2026-11-30. The note is based on public sources and the illustrative scenarios from the learning session. The session concentrated on boundary design, dependency direction and agent guidance; advanced dependency graph analysis and detailed enforcement configuration remain follow-up subjects.

- Martin Fowler, [Refactoring Module Dependencies](https://martinfowler.com/articles/refactoring-dependencies.html), 13 October 2015.
- Martin Fowler, [Microservice Trade-Offs](https://martinfowler.com/articles/microservice-trade-offs.html), 1 July 2015.
- Alistair Cockburn, [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/), original paper, 4 September 2005.
- Robert C. Martin, [The Clean Architecture Dependency Rule](https://www.informit.com/articles/article.aspx?p=2832399), 18 November 2017.
- OpenAI, [Custom Code Review rules for Codex](https://developers.openai.com/blog/custom-code-review-rules-for-codex), vendor engineering report, verified 30 November 2026.
- OpenAI, [Iterating Development Workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex), documentation example, verified 30 November 2026.
- Anthropic, [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works), documentation, verified 30 November 2026.
- Deptrac, [Configuration](https://deptrac.github.io/deptrac/configuration/), documentation, verified 30 November 2026.
