---
title: "Version Every Thing (VET)"
tags:
  - ai-engineering
  - agent-teams
  - version-control
  - harness-engineering
  - reproducibility
last_verified: 2026-12-07
---

# Version Every Thing (VET)

[Learning roadmap](../../ROADMAP.md)

Version Every Thing (VET) is the practice of versioning the artifacts that materially influence an agent's output, not just the application code it produces.** It matters because several coding agents can independently produce plausible, well-tested changes while working from incompatible requirements, instructions or environments.

Traditional version control helps answer what changed in the product. VET extends that question to the development process: what changed in the conditions under which the product was created?

VET was not established in our research as a standardized industry term. The interpretation here is grounded in continuous delivery, configuration as code, software provenance and harness engineering.

## A concrete example: three agents, one feature

Imagine a monorepo containing a Symfony API, a TypeScript SDK, a Nuxt frontend and a shared UI component library. Three agents are asked to implement support for different weight measurement units in a tracker.

Without a shared versioned baseline:

- The backend agent reads an older specification from a project-management ticket and implements an endpoint that accepts kilograms only.
- The SDK agent reads a newer OpenAPI contract and expects a value plus a unit.
- The frontend agent follows a recent clarification in a chat and plans to send pounds directly.

Each agent might write good code and pass its local tests. The system can still fail at integration because the agents started with different assumptions.

With VET, the team establishes a common baseline, such as an illustrative Git commit `a7f32c1`, containing the approved specification, API contract, project instructions and relevant verification rules. All three agents start from that revision and work within their own task scopes.

If requirements change during implementation, the specification becomes a new revision. The team explicitly decides whether to finish against the existing baseline or migrate the affected work to the new one.

| Without VET | With VET |
|---|---|
| Agents consult independently changing sources | Agents start from identifiable, agreed revisions |
| Clarifications may remain in private chats | Material decisions are recorded in shared artifacts |
| Integration failures are harder to explain | Reviewers can compare expectations and actual changes |
| Every agent needs additional human coordination | Shared context reduces repeated coordination |

This does not eliminate merge conflicts or the need for contract tests. Nor does it guarantee that agents interpret the same specification correctly. It removes one avoidable source of inconsistency.

This and the other application scenarios in this note are illustrative, not experiments executed during the learning session.

## The development process has inputs too

A simplified traditional build can be expressed as:

`Artifact = Build(Source, Dependencies, Config)`

An agent-driven development task has additional inputs:

`Result = Agent(Code, Spec, Context, Harness, Model, State)`

| Input | Examples |
|---|---|
| Code | Source revision, dependency lockfiles |
| Spec | Requirements, acceptance criteria, API contracts |
| Context | Architecture, decisions, documentation, project rules |
| Harness | Skills, hooks, tools, permissions, verification mechanisms |
| Model | Model identifier, reasoning configuration where available |
| State | Session history, runtime environment, external service responses |

The formula is a mental model, not a claim that agent behavior is a deterministic function of these recorded inputs. It helps explain why changing a review skill can change outcomes even when not a single line of application code has changed.

Suppose a new version of an API review skill requires checking backward compatibility of every public SDK method. Review agents subsequently report more defects. Was the difference caused by the skill, a model update, different tasks, or changes in the code? A version history makes that question easier to investigate, although it does not establish causality.

This extends familiar engineering practices: Composer and pnpm lockfiles identify resolved packages, Dockerfiles describe environments, OpenAPI defines interfaces, and CI workflows describe verification. Agent instructions and context deserve similar treatment when they have comparable engineering impact.

## Evidence from established engineering practices

[DORA's version control capability](https://dora.dev/capabilities/version-control/) recommends controlling source, tests, deployment scripts, infrastructure, application configuration and dependencies. The underlying goals include reconstructing environments, tracing changes and recovering from failures. This is a traditional delivery practice, not something invented for AI.

OpenAI's 2026 engineering report, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), describes maintaining project knowledge in the repository, including designs, specifications, execution plans and technical debt. A small instruction file helps agents locate deeper documentation rather than placing everything in their initial context. The team also describes automated documentation checks and maintenance.

Anthropic's 2025 report, [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), describes using commits, progress records and a structured feature list to support continuity across agent sessions. Verification before continuing work helps prevent a new session from building on a broken state.

These sources have different evidential weight: DORA synthesizes delivery research; the two agent reports describe particular engineering approaches. They support the general principle of durable shared state, but do not prove that one repository layout or configuration strategy works optimally for every team.

## What should be versioned?

A useful working classification is below. It is a practical framework for this handbook.

| Category | Artifacts | Purpose |
|---|---|---|
| Product | Code, migrations, schemas, lockfiles | What is being built |
| Intent | Specifications, ADRs, acceptance criteria | What should be built and why |
| Steering | Project instructions, reusable prompts, skills, agent definitions | How agents should work |
| Verification | Tests, evals, fixtures, CI, review rules, hooks | How results are judged |
| Execution | Tool versions, environment definitions, model identifiers | Conditions under which work happened |

Intent and steering need different treatment from application code. A change to a common instruction may affect many future tasks without producing any immediate functional change. Verification artifacts also require particular care: an agent that changes the success criteria to make its own work pass may create a misleadingly green result.

A possible structure, adapted to the illustrative monorepo:

```text
monorepo/
├── AGENTS.md
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   └── skills/
│       └── api-review/
│           └── SKILL.md
├── docs/
│   ├── architecture.md
│   ├── adr/
│   ├── specs/
│   └── openapi.yaml
├── apps/
│   ├── backend/
│   └── frontend/
├── packages/
│   ├── sdk/
│   └── ui-components/
├── evals/
│   └── api-review/
├── .github/
│   └── workflows/
├── composer.lock
└── pnpm-lock.yaml
```

Do not create directories just to imitate this layout. An existing repository can adopt VET through a few files and normal pull requests. Documentation should also have a clear authoritative source rather than multiple competing copies.

## Treat instructions as engineering artifacts

Consider this initial project instruction:

```markdown
When changing an API endpoint, update the OpenAPI documentation.
```

A later version makes the expected workflow more explicit:

```markdown
When changing a public API endpoint:

- Update the OpenAPI contract.
- Verify backward compatibility.
- Regenerate the TypeScript SDK.
- Run the affected contract tests.
- Report any intentional breaking changes.
```

The application has not changed, but the instructions given to future agents have. This is a change to shared engineering behavior and deserves a review. The exact instructions should reflect the actual project's generation and testing workflow.

| Ad hoc prompt | Versioned reusable prompt or skill |
|---|---|
| Useful for a particular conversation | Useful across repeated tasks |
| May be known only to its author | Discoverable by teammates and agents |
| Difficult to compare over time | Changes visible through diffs |
| Often evaluated informally | Can be evaluated on representative tasks |

Capture patterns that have lasting value, not every prompt ever written. Important one-off decisions belong in the task specification, issue, ADR or another authoritative record.

### Codex and Claude Code

As verified on 7 December 2026:

| Artifact | Role |
|---|---|
| `AGENTS.md` | Codex project instructions |
| `AGENTS.override.md` | Codex instruction override within an applicable directory |
| `CLAUDE.md` | Claude Code project guidance |
| `.claude/settings.json` | Shared Claude Code project settings |
| `.claude/skills/<name>/SKILL.md` | Project-level Claude Code skill |
| `.claude/settings.local.json` | Local project-specific settings, normally not committed |

[Codex's instruction guide](https://developers.openai.com/codex/guides/agents-md) describes collecting instructions along the directory path from the project root to the working directory, with an override file taking priority over the ordinary instruction file in the same directory.

[Claude Code's settings documentation](https://code.claude.com/docs/en/settings) distinguishes shared, local, user and managed settings. Its [skill documentation](https://code.claude.com/docs/en/skills) describes project skill discovery, including directory and execution-environment considerations.

A versioned project configuration is not necessarily the effective configuration. Personal overrides, managed policies, plugin sources, working directories and cloud execution modes can alter what gets loaded. The documentation specifically describes differences in how settings are applied in cloud sessions. Verify actual loading and applicable protections rather than treating a committed file as proof that they are active.

For teams using both agents, keep common product and architectural rules in authoritative shared documents and have each agent's supported instruction mechanism refer to them. Avoid maintaining two independent, divergent versions of the same policy.

### Evolving the harness

A practical approach is to review meaningful changes to shared skills, prompts, hooks and permissions as normal code changes. For a small team, a Git revision is usually enough to identify a local instruction version; independently distributed bundles may justify named releases and compatibility policies. This is a recommendation, not a tool requirement.

Before promoting a material review-skill change, try it against representative existing tasks or known defects. Compare findings, false positives, verification effort and cost with the previous version. If the new behavior is worse, reverting the instruction change is possible using the existing version control workflow. Reverting instructions does not undo application changes already generated using them.

The detailed lifecycle of harness releases and cross-repository distribution was identified as a follow-up topic rather than studied exhaustively in this session.

## Versioning is not determinism

Two runs with the same visible code, specification, model and instructions can produce different implementations. For example, one agent might implement unit conversion through a service while another introduces a value object. Both may satisfy the same contract.

Distinguish the following:

| Concept | Meaning |
|---|---|
| Versioning | Identifying an exact revision of an artifact |
| Traceability | Linking an outcome to its relevant inputs and history |
| Reproducibility | Repeating a process under sufficiently similar conditions |
| Determinism | The same inputs always produce the same output |

VET provides identifiable revisions. It supports traceability and reproducibility only if the revisions are correctly associated with the actual execution. It does not make a probabilistic model deterministic, guarantee future access to a model snapshot, or capture hidden provider-side state.

For ordinary feature work, the goal is often behavioral reproducibility: another run should be able to produce a result that satisfies the same contract, even when the generated code differs. For investigating a particular bug, preserving the original patch and test evidence matters more than hoping the agent will generate the identical patch again.

### Provenance

Software provenance describes the origin and production conditions of an artifact. [SLSA Build Provenance v1.1](https://slsa.dev/spec/v1.1/provenance) provides a formal build-oriented example, connecting outputs to input parameters, resolved dependencies and the build platform.

The analogous agent-engineering practice is to associate meaningful results with the source revision, specification revision where separate, relevant tool and configuration identifiers, resulting patch or commit, and verification evidence. A lightweight PR description or CI record may be sufficient.

This is an analogy, not a claim that ordinary agent run metadata is a SLSA attestation. SLSA has its own requirements, including trust and verification properties.

## Why this matters for agent teams

When working with one agent, the engineer can personally clarify ambiguous requirements, remember previous decisions and correct outdated assumptions. With several agents, repeatedly transferring the same knowledge becomes expensive.

A shared versioned context allows agents to operate with more autonomy without requiring the engineer to repeat every decision. It also makes human collaboration less dependent on individual memory.

VET connects directly to other scaling concerns:

- **Human collaboration and communication:** a decision made in a meeting or chat becomes available to other engineers and agents when recorded in its authoritative artifact. Not all communication needs to be archived.
- **Verification debt:** knowing which revision of a review policy was used can help identify changes that deserve another review after a significant flaw in the policy is discovered.
- **Metrics and bottlenecks:** versioned workflow changes make comparisons of rework, review time and defects more meaningful. Task complexity and concurrent model changes still confound comparisons.
- **Multi-agent development:** shared baselines make independent task execution easier, but agents still need ownership boundaries, contract coordination and integration checks.

A common baseline is not always a single monorepo commit. Separate repositories can identify compatible contract, SDK and harness revisions individually. The important property is that collaborators can discover the agreed set of inputs.

## Practical adoption without unnecessary machinery

Start with five rules:

1. Commit shared guidance and reusable skills to their appropriate repositories.
2. Record material requirements and architecture decisions in authoritative artifacts, not only in chats.
3. Establish an identifiable requirements and contract baseline for each coordinated task.
4. Review changes to shared instructions and verification rules.
5. Link results to the implementation revision and actual verification evidence.

A possible addition to project guidance:

```markdown
## Versioned engineering artifacts

Keep shared project instructions, specifications,
architecture decisions, and verification rules
under version control.

Do not rely on previous chat sessions as the only
source of important project decisions.

When a task changes an established requirement or
shared contract, identify the affected artifacts.

Do not silently modify shared agent instructions,
skills, or validation rules as part of a feature task.

Propose such changes separately for review.
```

This instruction establishes a boundary, not an enforcement mechanism. For high-impact repositories, reinforce it with appropriate permissions, ownership rules or approval requirements. Tests may legitimately need to change during feature development; the important distinction is whether the change is authorized and consistent with the approved behavior, rather than an unreported attempt to bypass failure.

An illustrative delegation instruction for a backend agent:

```text
Use the agreed baseline commit and approved OpenAPI contract.
Implement the backend portion of the unit-handling feature.

If the contract conflicts with the specification, report the
conflict before changing either. Do not independently redefine
the shared API.

Report the resulting commit, the checks actually run, their
results, and any remaining integration concerns.
```

The SDK and frontend agents can receive the same baseline and appropriate task boundaries. A reviewer can then inspect the combined patch against the agreed requirements and run cross-component checks.

Humans retain responsibility for accepting requirements, resolving conflicts, approving security-sensitive configuration and deciding when a shared workflow should change. Agents can help draft, compare and test those changes, subject to those boundaries.

## What not to put in Git

Versioning everything literally would create noise, expense and security risks. Select the mechanism according to the artifact and the consequence of losing its history.

| Artifact | Recommended handling |
|---|---|
| Shared project rules, skills, specifications, ADRs | Git or equivalent versioned source |
| Tests, fixtures and eval definitions | Versioned source; use safe test data |
| Shared hooks and tool configuration | Versioned source with review |
| Tool and model identifiers | Record when material to behavior |
| CI results and execution evidence | CI artifacts or an appropriate evidence store, linked to revisions |
| Docker images | Registry, reference immutable digests when needed |
| Large datasets | Appropriate versioned data storage |
| Chat transcripts and raw tool logs | Selectively retain, with access controls and redaction |
| Temporary plans, scratch files and caches | Usually discard |
| Credentials, tokens and secrets | Secret manager; never commit secret values |

Durability does not require storing all artifacts in the same system. A referenced external specification is a valid alternative if its exact revision remains accessible to the relevant agents and humans.

For a small, reversible change with low impact, recording every execution detail is unnecessary. For changes affecting public contracts, shared libraries, permissions or a team's verification harness, more detailed traceability is valuable. If an external or proprietary input cannot be preserved, acknowledge the resulting reproducibility limit rather than pretending it was captured.

## Common failure modes

| Failure mode | Practical response |
|---|---|
| A ticket or chat silently supersedes the checked-in spec | Identify the conflict and agree on a new baseline |
| Agents use different personal settings or tool versions | Inspect effective configuration; record material differences |
| A vast instruction file becomes stale and hard to navigate | Keep concise entry points and linked, maintained documents |
| A feature agent relaxes verification to make its own result pass | Require visibility and appropriate independent review |
| A shared skill changes and introduces bad behavior | Keep the previous revision, evaluate representative cases and revert if needed |
| The team treats version history as proof that a result is correct | Require tests, integration verification and review |
| Logs contain sensitive data | Minimize retention, redact and restrict access |
| VET creates more administrative work than engineering value | Retain only material inputs and proportionate evidence |

## Decision rule and takeaway

For any artifact, ask:

- Could changing it materially alter agent output or the criteria used to accept that output?
- Will another engineer or agent need to know which revision applied?
- Would losing its history make a meaningful failure harder to investigate or recover from?

If yes, make its revision identifiable and ensure the relevant people and agents can access it. If the artifact is sensitive, use an appropriate protected system rather than putting it in Git.

**VET makes the process that produces software a managed engineering asset alongside the software itself.** It reduces dependence on private context and makes agent work easier to coordinate, investigate and improve. It supports reliable scaling, but does not replace specifications, quality gates, contract tests or human judgment.

## Sources / further reading

All sources below were inspected during the learning session on 7 December 2026. The tool-specific claims reflect documentation at that date, not a guarantee about later releases.

- DORA, [Capabilities: Version control](https://dora.dev/capabilities/version-control/). Version control, reproducibility, traceability and recovery.
- OpenAI, [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/), 2026. Repository-local knowledge and versioned engineering plans.
- Anthropic, [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), 2025. Durable progress records and continuity across sessions.
- OpenAI, [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md). Instruction discovery and overrides.
- Anthropic, [Claude Code — Settings files and precedence](https://code.claude.com/docs/en/settings). Shared and local configuration, precedence and cloud execution differences.
- Anthropic, [Claude Code — Extend Claude with skills](https://code.claude.com/docs/en/skills). Project skills and discovery.
- SLSA, [Provenance, specification v1.1](https://slsa.dev/spec/v1.1/provenance). Build inputs, dependencies and artifact origins.
