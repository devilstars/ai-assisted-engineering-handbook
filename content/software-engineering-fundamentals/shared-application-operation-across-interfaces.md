---
title: Shared Application Operation Across Interfaces
tags:
  - ai-engineering
  - architecture
  - application-services
  - ports-and-adapters
  - coding-agents
last_verified: 2026-11-30
---

# Shared Application Operation Across Interfaces

[Learning roadmap](../../ROADMAP.md)

Shared application operation across interfaces means that an application has an authoritative implementation of a business operation, regardless of whether it is initiated through a web UI, mobile app, API, CLI, background worker, or AI agent.

The practical reason is simple: adding a new way to interact with an application should not require implementing its business behavior again. If a coding agent adds a CLI command by copying the logic from an HTTP controller, a future change to the controller may leave the command enforcing outdated rules. The application now behaves differently depending on how it is accessed.

Separate **what the application can do** from **how a caller interacts with it**.

## One operation, multiple entry points

Consider a content library backed by Symfony and accessed through a Nuxt application. Publishing a piece of content requires the application to:

- Check whether the actor has permission to publish it.
- Check whether the content is ready for publication.
- Change its status to `published`.
- Record the publication date.
- Produce a `ContentPublished` event.

Initially, publishing is only available through the web interface. Later, a mobile app, an administrative CLI command, and an AI assistant need the same capability.

### Before: independent implementations

Suppose the REST controller implements the entire publication workflow. An agent tasked with adding a CLI command copies the relevant code into the command. An MCP tool subsequently implements another version.

```text
Web / Mobile --> REST controller --> Publication logic A --+
CLI -----------> Console command --> Publication logic B --+--> Database
AI assistant --> MCP tool ---------> Publication logic C --+
```

Everything might work initially, and the tests for each interface might pass. A month later, the product introduces a requirement that content must be approved by an editor before publication. The HTTP implementation is updated, but the CLI implementation is not.

The CLI can now publish unapproved content even though the web application rejects it. This is **behavioral drift**: independent implementations of the same business operation evolve differently. The problem is more serious than duplicated code because it can affect permissions, data integrity, and business guarantees.

### After: one authoritative operation

```text
Web / Mobile --> REST API ---------+
CLI -----------> Console command --+--> PublishContent --> Persistence
AI assistant --> MCP tool ---------+         |
                                             +--> Domain events
```

The REST controller, command, and tool expose publication rather than implementing it independently. The approval rule is enforced in the shared operation or its underlying domain model. Every supported path must respect it.

The interfaces can still differ in their input formats, output formats, authentication mechanisms, and user experience. A CLI command can print a summary, while the web application displays a notification. Sharing business behavior does not mean sharing presentation.

These are illustrative scenarios, not results from an executed experiment or a particular employer's codebase.

## Established architectural foundations

This is not a new pattern invented for AI. It is a practical application of established architectural principles.

**Service Layer** defines the application's available operations and coordinates business logic and transactional work for different clients. Randy Stafford's [Service Layer pattern](https://martinfowler.com/eaaCatalog/serviceLayer.html), published in the online catalog on March 5, 2003, explicitly addresses the duplication that occurs when different interfaces implement the same interactions independently. The pattern belongs to *Patterns of Enterprise Application Architecture* (2002).

**Hexagonal Architecture**, also called Ports and Adapters, separates the application from the technologies through which it communicates. Alistair Cockburn's [original 2005 article](https://alistair.cockburn.us/hexagonal-architecture) describes an application that can be driven by people, other programs, automated tests, or batch scripts without depending on a particular input technology.

A port represents an application-facing interaction boundary. An adapter translates a technology-specific interaction into that boundary. An HTTP controller, console command, or MCP tool can act as an inbound adapter. Persistence and messaging integrations can be outbound adapters.

A headless architecture is a related idea: the application's capabilities are accessible independently of a particular visual frontend. However, exposing a headless API does not by itself guarantee that other entry points reuse the same business rules.

You do not need to adopt a complete Hexagonal Architecture to benefit from shared operations. A well-defined application service in an ordinary Symfony project can be enough.

## Implementing the operation in Symfony

An application service coordinates a use case. A domain entity or policy can contain the rules that determine whether a state transition is valid.

```php
final class PublishContent
{
    public function __construct(
        private ContentRepository $repository,
        private PublicationPermissions $permissions,
    ) {}

    public function execute(ContentId $id, Actor $actor): void
    {
        $content = $this->repository->get($id);

        $this->permissions->assertCanPublish($actor, $content);

        $content->publish();

        $this->repository->save($content);
    }
}
```

The entity's `publish()` method can enforce approval requirements and establish the new publication state. The application service coordinates loading the entity, authorization, and persistence.

Both an HTTP controller and a CLI command can invoke the operation:

```php
$this->publishContent->execute($id, $actor);
```

This is a schematic PHP example, not a complete runnable implementation. It omits the supporting types, transaction handling, event delivery, and trusted actor resolution. The repository's `save()` method is not assumed to provide all those guarantees.

Symfony's [Console documentation](https://symfony.com/doc/current/console.html#calling-commands-from-controllers) recommends extracting common functionality into a service rather than calling a console command from a controller just to reuse its logic. Console-specific output and execution behavior belong at the interface boundary.

In API Platform, a custom [State Processor](https://api-platform.com/docs/core/state-processors/) can handle an API operation or add behavior around persistence. If the same operation is needed by a CLI or worker, the processor can delegate to a framework-independent application service rather than requiring those callers to construct API Platform operation metadata. For straightforward CRUD that has no other consumer, an existing processor may already be a sufficient boundary.

### What belongs where?

| Shared operation or domain policy | Interface-specific adapter |
| --- | --- |
| Business invariants and state transitions | Input parsing and serialization |
| Domain validation | Form validation for immediate UX feedback |
| Authorization policy | Authentication mechanism and identity resolution |
| Transactional coordination | HTTP status codes or CLI exit codes |
| Required business side effects | Rendering, progress output, toast notifications |

The actor must be derived from a trusted identity or execution context. Passing an `Actor` argument is not itself an authorization mechanism. A CLI may legitimately have a different permission policy from a public API, but that difference should be intentional rather than an accidental bypass.

## Shared operations versus shared data

Shared Application Data concerns where authoritative application state lives. Shared Application Operation concerns how that state can be read or changed through supported capabilities.

Two applications can use the same MySQL table while implementing different rules for updating it. Sharing the database does not make the publication workflow shared.

Similarly, a shared TypeScript SDK in a monorepo can make API calls consistent across Nuxt and React Native, but it is not a substitute for server-side business rules. A shared UI component library improves presentation consistency, not the authority of state transitions. Frontend checks may mirror backend rules for usability, but the backend must still enforce the relevant invariants.

The two principles complement each other: identify the authoritative state and the supported operations that govern it.

## AI agents as developers

When Codex or Claude Code adds a new interface, it may choose the shortest implementation path. If the existing controller contains the entire workflow, copying it can appear reasonable. Passing interface tests alone may not reveal that the new path duplicates or bypasses important rules.

Compare a minimal request:

> Add a CLI command for publishing library content.

With an architecture-aware request:

> Add a CLI command for publishing library content. Reuse the existing application operation and preserve its authorization rules, validation and side effects. Do not create a separate publication workflow. If publication logic is currently coupled to the HTTP interface, identify the smallest appropriate extraction and verify the existing API behavior is preserved.

The second request describes the desired architectural outcome without prescribing every file, class, or variable. It gives the agent room to investigate the existing implementation.

### Persistent repository instructions

A project-level instruction file such as `AGENTS.md` for Codex, or the project's corresponding Claude Code instructions, can record an enduring convention:

```markdown
## Application operations

Business operations must have an authoritative implementation.

HTTP controllers, CLI commands, message handlers and MCP tools
should reuse existing application operations.

Do not duplicate business rules or bypass application operations
by writing directly to the database.

Preserve authorization, validation and required side effects when
adding a new entry point. Report any intentional policy differences.
```

This is an example of repository guidance, not a security boundary or a guarantee that an agent will follow it. Code structure, permissions, and tests are still necessary. The engineer decides which business operations exist, what their guarantees are, and which callers may invoke them. The agent can inspect existing flows, implement adapters, propose focused refactoring, and add tests against those decisions.

## AI agents as users of applications

An AI assistant might receive the request:

> Publish the approved article about healthy sleep.

There are several ways it could interact with the application.

| Interface | How the operation is invoked | Main consideration |
| --- | --- | --- |
| Browser automation | Open the content page and click Publish | Exercises the actual UI; depends on the visual workflow. |
| REST API | Send an authenticated request to the publication endpoint | Reuses an existing network boundary and API contract. |
| CLI | Invoke a supported console command | Useful for local development and administration; requires an appropriate runtime and identity. |
| MCP | Invoke a semantic tool such as `publish_content` | Gives a compatible agent a structured operation; introduces another exposed surface. |
| Direct SQL | Update the publication fields | May bypass application rules, permissions, and side effects. Not an ordinary supported publication path. |

The first four can reach the same authoritative business operation. They are not automatically equivalent: the browser may enforce some rules only in the frontend, or a command may accidentally bypass API middleware. Review the actual call path rather than assuming equivalence from the interface name.

Machine-readable interfaces often make agent interaction easier because the agent can invoke an explicit capability instead of reconstructing a workflow from screen elements. Browser automation remains useful when validating the user experience or when no supported programmatic interface exists.

MCP (Model Context Protocol) can expose operations as discoverable tools. It does not replace the underlying application architecture. A tool can delegate to an application service in the same trusted runtime or call an existing API across a deployment boundary. Avoid granting it unrestricted database access just because that is convenient.

The MCP project's March 16, 2026 article [Tool Annotations as Risk Vocabulary: What Hints Can and Can't Do](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/) distinguishes descriptive hints from enforceable guarantees. For example, `readOnlyHint` and `idempotentHint` describe expected behavior; they cannot enforce it. Authorization and runtime controls must provide the actual protection.

An instruction such as `Only publish approved content` helps guide an agent, but the application must reject unapproved content even if the agent ignores that instruction.

## Choosing the boundary without overengineering

The choice of interface depends on where the caller runs and which contract already exists. The session established the main architectural principle; the following are practical decision guidelines rather than experimentally evaluated results.

| Situation | Reasonable starting point |
| --- | --- |
| Nuxt and React Native already use the same Symfony API | Reuse the API. No additional interface is required merely for architectural consistency. |
| An internal Symfony console command needs an existing operation | Call the shared application service, preserving policies and transaction handling. |
| An external tool runs outside the backend runtime | Prefer the supported authenticated API rather than importing backend internals or connecting to the database. |
| Agents need a discoverable collection of application capabilities | Consider a narrow MCP adapter over existing operations if there is a real consumer. |
| A small CRUD endpoint has no alternative caller | Keep the existing implementation if it is clear and enforces its rules correctly. |

Calling a service in-process can reduce indirection, but it must not silently skip protections previously supplied by HTTP middleware. Calling an existing API preserves a deployed boundary, but introduces network failures, latency, and authentication requirements. A CLI or MCP server adds a contract that needs maintenance and testing.

Do not create a command bus, a separate microservice, a CLI, and an MCP server simply to claim AI readiness. A shared operation is a design property, not a count of exposed interfaces.

## Evaluating an agent's implementation

For a publication operation, review the complete execution path. Check that the new adapter reaches the authoritative operation, does not introduce direct persistence shortcuts, and resolves an appropriate actor. Verify that errors and successful results are represented correctly for that interface.

Useful behavioral checks include:

- Approved content can be published by an authorized actor.
- Unapproved content cannot be published through either the existing API or the new interface.
- Unauthorized callers cannot publish content.
- Successful publication establishes the required state, date, and side effects.
- A rejected operation does not leave an unintended partial update.

Test shared business behavior at the operation or domain level, then use focused adapter tests to verify that each supported interface reaches it and handles identity, input, and errors correctly. An end-to-end UI test serves a different purpose: it verifies that a person can actually complete the workflow.

For operations that can be retried, decide whether repeated requests should succeed harmlessly, return a conflict, or require deduplication. Sharing a service does not automatically provide idempotency, transaction atomicity, concurrency protection, reliable event delivery, or audit records. Those guarantees need separate design and verification when relevant.

These verification guidelines are an extension of the session's example, not a report of tests that were executed. Detailed transaction, retry, audit, and cross-interface testing mechanisms were not explored in the session.

## Key engineering takeaway

A new interface should expose an existing business capability rather than silently create another version of it. Preserve the application contract and its guarantees, regardless of whether a person, a program, or an AI agent initiates the operation.

The most useful architectural question is: **Can we provide a new way to interact with this application without implementing its business behavior again?**

If the answer is yes, agents can extend and operate the system with less duplication and a clearer verification boundary. If the answer is no, investigate where the behavior is coupled to an existing interface before adding unnecessary infrastructure.

## Sources / Further reading

- Randy Stafford, [Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html), *Patterns of Enterprise Application Architecture* catalog, March 5, 2003.
- Alistair Cockburn, [Hexagonal Architecture — the original article](https://alistair.cockburn.us/hexagonal-architecture), September 4, 2005, version 0.9.
- Symfony documentation, [Console Commands — Calling Commands from Controllers](https://symfony.com/doc/current/console.html#calling-commands-from-controllers), verified November 30, 2026.
- API Platform documentation, [State Processors](https://api-platform.com/docs/core/state-processors/), verified November 30, 2026.
- Model Context Protocol Blog, [Tool Annotations as Risk Vocabulary: What Hints Can and Can't Do](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/), March 16, 2026.

All linked sources were rechecked on November 30, 2026. The topic identifier was not established, so it is omitted from the frontmatter.
