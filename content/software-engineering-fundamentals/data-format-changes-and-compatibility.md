---
title: "Data Format Changes and Compatibility"
tags:
  - ai-engineering
  - data-compatibility
  - schema-evolution
  - api-design
  - coding-agents
---

# Data Format Changes and Compatibility

[Learning roadmap](../../ROADMAP.md)

Data format compatibility is the ability of different versions of software to exchange data and work with previously stored data correctly, despite changes to its structure, representation or meaning. It matters because code can be changed in one commit, but deployed applications and existing data cannot necessarily be updated together.

This distinction becomes particularly important when using AI coding agents such as Codex or Claude Code. An agent can update a Symfony API, TypeScript SDK, Nuxt frontend, fixtures and tests in a single task. Every test may pass while an older client or a historical database record becomes incompatible with the new implementation.

**Internal consistency of the new code does not guarantee compatibility of the running system over time.**

## The mental model: data outlives code

Consider an illustrative Symfony API that returns content metadata:

```json
{
  "id": 42,
  "title": "Introduction to meditation",
  "duration": 15
}
```

The `duration` field represents minutes. A new requirement introduces second-level precision. A seemingly reasonable instruction to an agent is:

> Change content duration from minutes to seconds. Update the backend, SDK, frontend and tests accordingly.

The agent changes the response to:

```json
{
  "id": 42,
  "title": "Introduction to meditation",
  "duration": 900
}
```

The new client correctly interprets this as 15 minutes. An old client interprets it as 900 minutes. Both clients can deserialize the JSON, and the OpenAPI and TypeScript types can remain unchanged.

This is a **semantic breaking change**: the representation is structurally valid, but its meaning has changed. Google's [AIP-180: Backwards compatibility](https://google.aip.dev/180) explicitly discusses compatibility of existing API behavior and value formats.

A monorepo makes coordinated source changes easier, but it does not guarantee coordinated deployment. Different versions may coexist in:

- Open browser tabs and cached frontend bundles.
- Installed mobile applications and independently deployed API consumers.
- Backend instances during a rolling deployment.
- Messages waiting in queues or available for replay.
- Database records, caches and browser local storage.

Think of these as dependencies between versions across time, not just dependencies between packages in the current Git checkout. Whenever a producer writes data that another version may consume, there is a compatibility boundary.

## Directions of compatibility

A producer creates data; a consumer reads or processes it. In schema evolution, the direction of compatibility is defined relative to these roles.

| Compatibility | Writer | Reader | Guarantee |
| --- | --- | --- | --- |
| Backward | Old | New | New readers can handle old data. |
| Forward | New | Old | Old readers can handle new data within their supported semantics. |
| Full | Either | Either | Both directions are supported. |

These definitions follow [Confluent's schema evolution documentation](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html). It also distinguishes ordinary compatibility with the preceding schema version from **transitive compatibility**, which checks against all earlier registered schema versions.

### Why API terminology can be confusing

In API design, *backward compatibility* usually means that an upgraded server continues to support existing clients. In schema evolution, the old client reading a new response is an example of *forward compatibility* of the data format. These terms are not contradictory: the API convention describes the upgraded service's relationship to existing clients, while the schema convention describes reader and writer versions.

An API can also have different producers and consumers for requests and responses. For requests, the client writes and the server reads. For responses, the roles are reversed.

For this reason, avoid giving an agent only the instruction `Ensure backward compatibility`. State the actual version combinations that must work:

> Existing clients must continue to work with the new API. The new client must also handle responses from the previous API version.

The second requirement is useful during independent releases and rollback, but it should only be imposed where those mixed-version combinations are genuinely supported.

## Evolving the format without breaking existing consumers

Instead of changing the meaning of `duration`, introduce a new field and preserve the old one:

```json
{
  "id": 42,
  "title": "Introduction to meditation",
  "duration": 15,
  "durationSeconds": 900
}
```

Old consumers continue to read minutes. New consumers prefer seconds. To support new clients talking to an old API, normalize the two representations in the SDK:

```typescript
interface ContentResponse {
  id: number
  title: string
  duration: number
  durationSeconds?: number
}

function getDurationSeconds(content: ContentResponse): number {
  return content.durationSeconds ?? content.duration * 60
}
```

This keeps the compatibility logic at a shared boundary rather than distributing it across Nuxt components. The nullish coalescing operator also preserves a valid duration of zero. The type describes the transition period; it is not a promise that both fields must exist forever.

### Compatibility matrix

| | API v1 (minutes only) | API v2 (minutes and seconds) |
| --- | --- | --- |
| Client v1 | Reads `duration`. | Reads `duration` as before. |
| Client v2 | Converts `duration` to seconds. | Reads `durationSeconds`. |

All four combinations can work, provided old clients tolerate unknown fields and the legacy representation remains meaningful. This is an illustrative design, not an executed experiment.

There is a product decision hidden in the example. If the new duration is 95 seconds, what should the old integer-minutes field contain: one minute or two? The old representation cannot express every new value exactly. The team must specify rounding or another acceptable policy. Compatibility can preserve the old contract without providing all new functionality to old clients.

If the same field is accepted in write requests, the migration also needs a policy for old writers, conflicting values when both fields are supplied, and the authoritative internal representation. The read-side example alone does not solve those problems.

## Expand and Contract

The preceding example is an application of **Expand and Contract**, also called Parallel Change. [Danilo Sato's Parallel Change article](https://martinfowler.com/bliki/ParallelChange.html), published on 13 May 2014, describes the three stages:

1. **Expand:** Introduce the new format while keeping the old format operational.
2. **Migrate:** Move consumers and, where necessary, persisted data to the new representation.
3. **Contract:** Remove the legacy format when it is no longer needed and the supported contract permits removal.

For the duration example, expansion adds `durationSeconds`; migration updates the SDK and consumers; contraction eventually removes legacy support, potentially through a new API version if the existing public contract cannot change.

Do not assume that merging the new frontend proves that contraction is safe. Older browser sessions, mobile apps and independent consumers may remain active. A removal decision should reflect the supported versions, deployment state and data retention requirements.

This pattern is useful because it turns a coordinated breaking change into a sequence of smaller compatible changes. Its cost is temporary complexity: adapters, duplicate representations, additional tests and cleanup work.

## Recognizing breaking changes

A breaking change violates an existing consumer's supported contract or expected behavior. It is not limited to changes that cause a parser or compiler error.

| Change | Typical risk or condition |
| --- | --- |
| Add an optional response field | Usually low if old readers tolerate unknown fields. |
| Add a required request field | Existing clients may not send it. |
| Remove a response field | Existing consumers may depend on it. |
| Rename a field | Effectively removes one field and adds another. |
| Change a number to a string | May break validation, generated types or calculations. |
| Change units from minutes to seconds | Can silently produce incorrect results. |
| Add an enum value | May break exhaustive switches or strict validators. |
| Change a default value | Can change behavior without changing the wire type. |
| Replace an absent field with `null` | Depends on the distinction between absence and nullability in the contract. |
| Change a date format | Consumers may reject or misinterpret it. |
| Change array ordering | Breaking if consumers rely on the existing order. |

These are risk indicators, not universal rules. The direction of data flow, serialization format, validation behavior and documented semantics determine actual compatibility.

### Even additive changes can break consumers

Consider an old consumer that validates its input using this simplified JSON Schema for a duration-only object:

```json
{
  "type": "object",
  "properties": {
    "duration": {
      "type": "integer"
    }
  },
  "required": ["duration"],
  "additionalProperties": false
}
```

The object `{"duration": 15}` is valid, but `{"duration": 15, "durationSeconds": 900}` is rejected. The [JSON Schema object documentation](https://json-schema.org/understanding-json-schema/reference/object) explains the behavior of required and additional properties.

Do not generalize the permissive behavior of an ordinary JavaScript object to every runtime validator or serialization library. Similarly, a missing property and a property explicitly set to `null` are different JSON representations and may have different contractual meanings.

Format-specific rules also matter. For example, binary Protocol Buffers and ProtoJSON differ in their treatment of unknown fields and schema evolution. The [ProtoJSON specification](https://protobuf.dev/programming-guides/json/) documents those differences. A change that is safe for a binary representation need not be safe for its JSON representation.

## Three layers of compatibility

[Google AIP-180](https://google.aip.dev/180) separates compatibility into three useful dimensions:

| Layer | Question |
| --- | --- |
| Source compatibility | Can existing source code still compile and work with the updated library or SDK? |
| Wire compatibility | Can the relevant versions exchange and deserialize data correctly? |
| Semantic compatibility | Does the exchanged data retain its expected meaning and behavior? |

In the original minutes-to-seconds example, the unchanged field type means the existing code may still compile. JSON parsing still works. Semantic compatibility fails because the same number is interpreted using different units.

This classification is particularly useful in code review. A generated SDK that compiles and a successful API response do not establish semantic compatibility. Units, defaults, ordering, nullability and behavioral guarantees need explicit attention.

## Persisted data and deployment boundaries

The same mental model applies beyond HTTP APIs. A newly deployed application may need to read records, events or local state written long before its release. During a rolling deployment, old and new processes may also write to the same storage.

For example, updating a Symfony serializer and an SDK does not automatically convert existing database rows or queued messages. A database column containing minutes cannot safely be reinterpreted as seconds merely because the new entity or DTO uses seconds.

Before choosing a migration strategy, establish which historical formats remain readable, which versions may still write data, how long legacy data survives, and what a rollback would encounter after new data has been written.

Depending on the boundary, appropriate options include compatibility adapters, explicit format versions, data migration, temporary dual representations or invalidation of disposable state. There is no requirement to preserve every cache indefinitely: rebuilding derived data may be cheaper and safer than maintaining readers for obsolete cache formats. Durable user data generally deserves stronger guarantees.

Detailed database backfill, concurrent writes, dual-write consistency and rollback sequencing are related topics that were identified but not explored in depth during this session. The principles here should not be mistaken for a complete production database migration procedure.

## Testing compatibility rather than just functionality

A normal test suite often validates the current producer against the current consumer. That is necessary, but it proves only one cell of the compatibility matrix.

For the duration change, retain a fixture from the previous contract and test the new reader against both old and new responses. Test that a new producer still supplies the legacy value with the expected meaning. Where practical, check that an unchanged old consumer or its frozen contract accepts the new response.

Useful cases include:

- Old response containing only `duration: 15` produces 900 seconds in the new SDK.
- New response containing both fields preserves the old minutes value.
- A new response with `durationSeconds: 95` follows the explicitly chosen legacy rounding policy.
- Zero duration is not accidentally replaced by a fallback.
- Historical persisted fixtures remain readable wherever that is a supported requirement.

These are proposed tests, not reported test results. Compatibility tests should retain evidence of the old contract rather than derive their expectations entirely from the newly modified implementation.

### Automated contract comparison

For OpenAPI-based services, [oasdiff](https://github.com/oasdiff/oasdiff) can compare old and new specifications for known categories of breaking changes. For example, with the CLI installed:

```bash
oasdiff breaking old-openapi.yaml new-openapi.yaml
```

The comparison can also be integrated into CI. Its [breaking changes documentation](https://github.com/oasdiff/oasdiff/blob/main/docs/BREAKING-CHANGES.md) describes the supported checks.

Use a genuine baseline, such as the released specification, rather than two files generated from the same new implementation. The command is an illustrative usage example; it was not executed against a project during this session.

A structural diff is not a semantic proof. If both OpenAPI specifications describe `duration` as an integer, changing the meaning from minutes to seconds may go undetected. Complement schema checks with behavioral tests and human review of contract changes.

## Working with AI coding agents

AI agents do not introduce a fundamentally new type of compatibility failure. They increase the speed and scope at which an existing class of failure can occur.

An agent can update the backend DTO, serialization, OpenAPI schema, generated SDK, frontend components and tests in one coherent patch. If it also replaces the old fixtures, the resulting test suite may no longer check the legacy contract at all. A passing suite then demonstrates consistency of the new system, not continuity with the previous one.

### Give the agent compatibility requirements, not just a refactoring instruction

A more useful task description for Codex or Claude Code is:

> Add support for content duration with second-level precision.
>
> Compatibility requirements:
>
> - Existing API consumers must continue to work without modification.
> - Preserve the existing duration field and its meaning in minutes.
> - New clients must support responses from both the previous and updated API versions.
> - Existing persisted data must remain readable.
> - Preserve legacy test fixtures and add compatibility tests for mixed-version scenarios.
>
> Before implementation, identify affected producers, consumers, persisted data formats and deployment risks.
>
> Propose a compatible migration strategy. Highlight any decisions involving data loss, rounding or changes to existing public contracts.
>
> Do not remove legacy format support as part of this task.

This specifies the engineering outcome without dictating class names, file paths or an unnecessarily detailed implementation. The agent can inspect the repository, propose the relevant changes, implement normalization logic, update documentation and write tests.

The engineer remains responsible for deciding which versions must interoperate, what semantic compromises are acceptable, whether a breaking release is justified, and when legacy support may be removed. An agent cannot infer the real deployment population or the acceptability of data loss from a green test suite.

### Record recurring expectations in repository instructions

If compatibility is a recurring project requirement, a concise section in `AGENTS.md`, or the appropriate repository instructions for the chosen agent, can make it explicit:

```markdown
## Data compatibility

Changes to public or persisted data formats must consider:

- Existing consumers and historical data.
- Mixed application versions during deployment.
- Rollback compatibility.
- Field semantics, units, defaults and nullability.
- Migration and legacy format removal.

Do not silently change the meaning of existing fields.

Preserve legacy fixtures when adding compatibility tests.

Breaking format changes require explicit approval.
```

Repository instructions are guidance, not enforcement. They complement contract checks, compatibility fixtures, deployment controls and code review. This example is an engineering recommendation, not evidence of a measured improvement in a particular coding agent.

### Review the result across boundaries

When reviewing an agent's patch, check whether it:

- Identified the actual producers, consumers and persisted representations, rather than only the files it needed to modify.
- Preserved existing field meanings or explicitly surfaced a breaking change for approval.
- Accounted for supported mixed-version combinations and rollback assumptions.
- Retained old fixtures and tested the new behavior against them.
- Distinguished verified compatibility from assumptions, such as old consumers tolerating extra fields.
- Kept legacy cleanup separate from expansion unless removal was explicitly authorized.

This is a more meaningful review than simply asking whether the agent ran all tests.

## When compatibility work is excessive

Maintaining multiple formats has a real cost: additional code paths, adapters, more test combinations, possible temporary data duplication and cleanup obligations. Do not introduce format versions or migration machinery for every private refactoring.

A private in-memory structure that never leaves one process and is never persisted can usually change directly. If all relevant producers and consumers truly update atomically and no historical data survives, a coordinated change may be sufficient. Disposable derived state can sometimes simply be invalidated. For genuinely incompatible public changes, a versioned contract and a deliberate migration or deprecation policy may be preferable to indefinite adapters.

The central question is:

**Can this data outlive the version of code that created it, or reach a component running a different version of code?**

If yes, decide explicitly which compatibility guarantees are required. If no, ordinary refactoring may be enough. Compatibility is an engineering decision driven by actual boundaries and release constraints, not an obligation to support every historical version forever.

## Sources and further reading

The following sources were referenced in the learning session. Publication dates are included where established; live documentation may change. No fresh source inspection was performed while assembling this note, so a `last_verified` date is not asserted.

- [Google AIP-180 — Backwards compatibility](https://google.aip.dev/180). API source, wire and semantic compatibility; the session referenced amendments dated 21 October 2025.
- [Confluent — Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html). Reader/writer compatibility directions and transitive compatibility.
- [Danilo Sato — Parallel Change](https://martinfowler.com/bliki/ParallelChange.html), 13 May 2014. Expand, migrate and contract.
- [Understanding JSON Schema — Object](https://json-schema.org/understanding-json-schema/reference/object). Required fields and additional properties.
- [Protocol Buffers — ProtoJSON Format](https://protobuf.dev/programming-guides/json/). Format-specific schema evolution and wire safety.
- [oasdiff — Project repository](https://github.com/oasdiff/oasdiff) and [breaking changes documentation](https://github.com/oasdiff/oasdiff/blob/main/docs/BREAKING-CHANGES.md). OpenAPI comparison and automated compatibility checks.

This note uses independently documented concepts and illustrative engineering scenarios. No production deployment, migration or compatibility experiment was executed during the discussion.
