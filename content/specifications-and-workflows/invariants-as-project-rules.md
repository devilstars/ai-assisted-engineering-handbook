---
title: "Invariants as Project Rules"
tags:
  - ai-engineering
  - invariants
  - architecture
  - coding-agents
  - verification
last_verified: 2026-12-01
---

# Invariants as Project Rules

[Learning roadmap](../../ROADMAP.md)

An invariant is a property of a system that must remain true across all allowed changes, within a defined scope. In AI-assisted software engineering, invariants let us delegate implementation decisions without delegating the decision about which properties of the system may be broken.

This matters because a coding agent can implement a feature correctly in isolation while damaging the architecture, weakening authorization, or breaking an existing API consumer. A successful build and passing feature tests do not necessarily mean the system remains sound.

Instead of specifying every implementation detail, define what must remain true after the work. The agent can then choose among acceptable implementations, while the engineer retains control over the boundaries.

## A concrete example: a reusable UI component

Imagine a monorepo with a Nuxt application, a shared UI library, a typed SDK, and a Symfony API. The application consumes both the UI library and the SDK. The SDK communicates with the API. The shared UI library is deliberately independent of application-specific data access.

Ask an agent to implement a searchable `UserSelect` component.

Without an explicit architectural rule, the agent might write the following inside the shared UI package:

```vue
<script setup lang="ts">
import { usersApi } from '@project/sdk'

const users = await usersApi.getUsers()
</script>
```

This is a plausible local solution. It may compile, display users and satisfy the feature tests. But it couples the reusable component to a particular application API. Repeated decisions like this cause architectural drift: the codebase gradually moves away from its intended structure.

Now give the agent this invariant:

```markdown
The shared UI package must not depend on the SDK or perform
application-specific API requests. Application data must be
provided through the component's public interface.
```

The agent might instead design the component around props and events:

```vue
<script setup lang="ts">
type UserOption = { id: string; label: string }

defineProps<{
  users: UserOption[]
  loading: boolean
}>()

defineEmits<{
  search: [query: string]
  select: [id: string]
}>()
</script>
```

The Nuxt application now handles data fetching through the SDK and passes results to the component. The component remains reusable in different contexts, including Storybook and applications with different data sources.

We have not dictated variable names, debounce behavior, file structure or composables. We have excluded an unacceptable dependency while leaving implementation freedom.

These are illustrative code fragments, not complete components or executed experiments. The architectural boundary is an example of a deliberate project decision, not a universal rule that every UI library must follow.

## What counts as an invariant?

The classical concept predates AI. In [Design by Contract](https://www.eiffel.com/values/design-by-contract/introduction/), a class invariant expresses consistency conditions that characterize valid instances of a class. Preconditions and postconditions describe individual operations; class invariants describe properties those operations must preserve at the relevant boundaries.

For example, a collection's count should remain between zero and its capacity. An operation may change its contents and count, but must preserve that relationship.

Project-level invariants extend this mental model to the repository, architecture, public interfaces and system behavior. This is a practical extension of an established concept, not a new formal theory specific to LLMs.

Imagine a valid repository state A. An agent applies a change and produces state B. The change is acceptable only if it meets the task requirements and preserves all applicable invariants. A state C that violates an invariant is unacceptable, even if the requested feature works.

The scope matters. An invariant may apply to committed database states, public method boundaries, a package's dependency graph, or every externally accessible operation. It does not necessarily need to hold during every intermediate implementation step. For example, some transaction constraints can be deferred until commit, depending on the database and constraint type.

### Invariants versus other project rules

| Concept | Example |
|---|---|
| Goal | Implement user search. |
| Requirement | Search supports pagination. |
| Preference | Prefer Composition API. |
| Procedure | Run tests before completing a task. |
| Implementation constraint | Use the existing SDK for this feature. |
| Invariant | The shared UI package does not depend on the SDK. |

Not every instruction containing `must` or `never` is an invariant. Running tests is a procedure; preventing unauthorized access to another tenant's data is a security invariant. A requirement can also express an invariant if it describes a property that must be preserved across operations or future changes.

An implementation constraint can become an architectural invariant if it is deliberately made a persistent, scoped property of the system. The important distinction is what the rule protects, not its wording or the file it lives in.

## Common categories

The following classification is a practical way to discover project invariants, not a universal standard.

| Category | Example |
|---|---|
| Business | A completed challenge cannot be edited through ordinary user operations. |
| Data | Available capacity cannot become negative. |
| Security | Actors can access only resources permitted by the authorization policy. |
| Architecture | The Domain layer does not depend on Infrastructure. |
| API contract | Existing consumers remain compatible within the supported API version. |
| UI / design system | Shared components do not depend on application-specific business modules. |
| Reliability | Reprocessing the same message does not duplicate its business effect. |
| Privacy | Application logs never contain access tokens. |

A bug fix on one endpoint is local. A tenant-isolation invariant protects a class of behavior across endpoints, background jobs, exports and future features, subject to the actual authorization policy. It is not enough to fix the endpoint and assume other entry points are safe.

## Delegating implementation without losing control

A prescriptive task describes the implementation:

```markdown
Create UserService, inject UserRepository, add getUsers(),
call it from UserController and create UserResponse DTO.
```

An invariant-oriented task instead describes the required result and its boundaries:

```markdown
Implement the user listing endpoint according to the specification.

Preserve these invariants:
- Tenant isolation is enforced server-side.
- Responses follow the existing API contract.
- Business logic does not depend on HTTP.
- Existing API consumers remain compatible.

Choose an implementation consistent with the surrounding code.
```

The first approach makes the engineer responsible for most design decisions. The second delegates local design choices while retaining the important system constraints. Neither approach eliminates the need for a functional specification: invariants exclude bad solutions but do not define everything the feature must do.

Prescriptive instructions are still appropriate when a specific implementation is itself an architectural decision, when a migration must follow a particular sequence, or when the cost of a wrong choice is high. The goal is not maximum agent autonomy; it is appropriate delegation.

OpenAI's February 11, 2026 engineering report, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), describes this approach in practice. Its team constrained architectural dependencies and required data validation at boundaries while leaving details such as the validation library to the agent. Custom linters and structural tests checked the rules, with diagnostic messages that helped the agent repair violations.

This is a documented experience from one engineering team, not controlled evidence that every project benefits from the same amount of architectural enforcement.

## Declaration, verification and enforcement

Writing a rule in `AGENTS.md` declares an invariant. It does not guarantee that the property holds.

Three distinct activities are involved:

1. **Declaration:** explain the property and its scope in project documentation or agent instructions.
2. **Verification:** obtain evidence that the property still holds, using tests, static analysis, architecture checks or review.
3. **Enforcement:** prevent an unacceptable change or operation from being accepted, for example through required CI checks, runtime authorization or database constraints.

A linter run locally is verification. Making that check mandatory before merging provides enforcement at the merge boundary, to the extent that the check is correct and cannot be bypassed. A database constraint can reject an invalid write directly at runtime.

Anthropic's [Claude Code memory documentation](https://code.claude.com/docs/en/memory) explicitly distinguishes model instructions from enforced configuration. Even a perfectly written instruction file is not a security boundary.

### Match the mechanism to the property

| Invariant | Possible protection |
|---|---|
| Domain does not depend on Infrastructure | Deptrac dependency rules and required CI checks. |
| UI package does not import the SDK | ESLint import restrictions and dependency-graph checks in CI. |
| A business identifier is unique | Database `UNIQUE` constraint, with appropriate nullability. |
| Tenant isolation | Server-side authorization, scoped data access and negative integration tests. |
| API compatibility | OpenAPI compatibility checks, contract tests and review of behavioral changes. |
| Reprocessing is safe | Idempotency design and tests exercising retries. |
| Tokens never appear in logs | Centralized redaction, tests and scanning. |

[Deptrac](https://deptrac.github.io/deptrac/concepts/) allows PHP teams to define layers and allowed dependencies. It can detect forbidden dependencies in a Symfony project according to its configured analysis scope. It is not proof of all runtime relationships, and exclusions or incomplete layer definitions can weaken coverage.

Database constraints are another established technique. The [PostgreSQL constraints documentation](https://www.postgresql.org/docs/current/ddl-constraints.html) illustrates how uniqueness, referential integrity and row-level conditions can be enforced independently of the application issuing the write. The exact semantics depend on the database. For example, a PostgreSQL `CHECK` condition alone does not reject null values, and cross-row rules require appropriate mechanisms rather than arbitrary cross-row checks.

No single verification technique covers every property. Static checks can miss dynamic dependencies; integration tests exercise selected cases; schema comparison cannot detect every behavioral compatibility break. Important invariants often need complementary protections.

## Making invariants available to coding agents

Keep persistent project decisions in version control rather than relying on a chat session or a developer's memory. A small project may need only a short section in `AGENTS.md`:

```markdown
## Project invariants

### Architecture
- Shared UI components must not depend on application-specific
  services or the SDK.
- Application API requests go through the SDK.

### Security
- Authorization is enforced on the server.
- Tenant boundaries must be preserved.

### Compatibility
- Existing public API contracts remain backward-compatible
  within the supported version.

### Changing invariants
- Do not introduce exceptions, weaken checks, or change these
  invariants without explicit human approval.
- If a task conflicts with an invariant, report the conflict
  before proceeding.
```

These are sample policies for the illustrative architecture, not rules to copy indiscriminately. In a larger monorepo, keep repository-wide properties near the root and package-specific ones close to the packages. Detailed rationale and examples can live in architecture documentation or a dedicated invariants document referenced from the instruction file. Make sure agents actually load or read the applicable rules; a link alone does not guarantee that they do.

### Codex and Claude Code: current behavior

As verified on December 1, 2026, Codex supports hierarchical `AGENTS.md` instructions. See the [official AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md). More specific directory instructions can affect the applicable guidance, so check the scope and avoid contradictory rules.

Claude Code supports reading `AGENTS.md` directly starting with version **2.1.277**. According to the [official documentation](https://code.claude.com/docs/en/memory#when-claude-code-reads-agents-md), the default is to use project `CLAUDE.md` instructions when present in the working directory or its ancestors, and otherwise load `AGENTS.md`. Local instruction files, configuration, session type and version can change that behavior. Some sessions before version 2.1.281 could not load `AGENTS.md` directly.

For a shared source of instructions when native loading is unavailable or not configured, Claude Code supports importing the adjacent file from `CLAUDE.md`:

```markdown
@AGENTS.md
```

This is preferable to maintaining two independent copies. Check the current documentation and installed tool version before choosing a setup. Loading rules successfully is still different from enforcing them.

## Applying invariants during work and review

A useful task instruction can be short:

```markdown
Read the applicable project invariants before implementing the task.
Preserve them while choosing your own implementation.
Run the relevant existing checks and report the evidence.
If a rule conflicts with the task, or cannot be verified,
explain the issue instead of silently bypassing it.
Do not weaken checks or introduce exceptions to make CI pass.
```

During review, ask not only whether the feature works, but whether any protected property changed. For the UserSelect example, inspect the package dependency graph rather than relying only on a component test. For a Symfony endpoint, inspect authorization and add tests for forbidden access, not just successful requests.

An agent can discover applicable rules, propose an implementation, execute checks and repair violations. The engineer or team should decide which properties are non-negotiable, authorize changes to those properties and assess whether the verification is adequate. Independent review can provide additional evidence, but an agent's assertion that all rules are satisfied is not itself proof.

Protect the checks as well as the implementation. If an agent can edit the CI configuration, remove a failing test, add an unapproved baseline exception or change the invariant itself, a green result may no longer demonstrate the original property. Review such changes explicitly and use appropriate repository permissions or required checks where the risk justifies them.

## Choosing useful invariants without overengineering

Start with the question: **What substantial risk arises if this property stops holding?**

Security violations, data corruption, incompatible clients and broken architectural boundaries are strong candidates. Ordinary preferences such as naming style or a favored implementation pattern may need only a convention.

Rules such as every service needing an interface, every component staying below 100 lines, or every method having a unit test can encourage unnecessary abstractions and low-value tests. They may be justified in a particular codebase, but should not automatically become hard constraints. Even file-size limits, which OpenAI's report describes using in its own project, are contextual engineering choices rather than universal invariants.

A useful lightweight approach is to identify a small number of high-value properties, make their scope clear, and attach existing verification mechanisms where practical. Add stronger enforcement when violations are recurrent or expensive. Do not introduce custom infrastructure merely because an agent is involved.

Invariants are not immutable forever. A deliberate architecture migration or API version transition may change them. The distinction is between an authorized change to the rule and an accidental violation while implementing an unrelated feature. Legacy violations may also require an explicit, reviewed migration strategy rather than pretending the entire repository is already compliant.

The session established these principles but did not explore a full formal method for exception governance, invariant lifecycle management or designing comprehensive verification coverage. Those remain natural extensions of the topic.

## Key mental model

| Engineering control | Question it answers |
|---|---|
| Implementation | How will the code work? |
| Specification | What must the feature do? |
| Invariants | What must remain true despite the change? |
| Verification | What evidence shows that the result satisfies the requirements and rules? |
| Enforcement | What prevents an unacceptable result from being accepted or executed? |

Invariants do not replace requirements, architecture decisions, testing or review. They make important engineering knowledge explicit and reusable, so humans and agents can work on different parts of a system without inadvertently undermining its foundations.

The transferable lesson is to delegate the choice of implementation while retaining control over the properties that matter, and to support those properties with evidence rather than relying solely on instructions.

## Sources / Further reading

All online sources below were checked on December 1, 2026.

- Eiffel Software, [Building bug-free O-O software: An Introduction to Design by Contract](https://www.eiffel.com/values/design-by-contract/introduction/) — section 5 explains class invariants and their relationship to contracts and evolution.
- Ryan Lopopolo, OpenAI, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), February 11, 2026 — particularly the section on enforcing architecture and engineering conventions.
- OpenAI, [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md) — current agent instruction guidance; live documentation.
- Anthropic, [How Claude remembers your project](https://code.claude.com/docs/en/memory) — instruction loading, direct AGENTS.md support and limitations; live documentation.
- Deptrac, [Concepts](https://deptrac.github.io/deptrac/concepts/) — layers, dependency rules and violations; live documentation.
- PostgreSQL, [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — database-level integrity mechanisms and their limits; live documentation.
