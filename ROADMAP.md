# Learning Roadmap

[Handbook home](README.md)

Use this checklist to plan your learning around engineering problems rather than a fixed progression through tools or levels of autonomy. Start where your current work needs improvement. Experienced engineers may skip the first two sections and return to them when needed. The sequence is a suggestion, not a prerequisite chain.

Set up verification early, apply security constraints before granting agents access, and consult tool-specific articles whenever you need to choose or evaluate an implementation. Each article appears once in this checklist; the section indexes provide alphabetical reference navigation.

## Set up your working environment (optional)

[Browse Getting Started](content/getting-started/README.md)

- [ ] [Agent selection, subscriptions and costs](content/getting-started/agent-selection-subscriptions-and-costs.md)
- [ ] [Installation, first run and safe permissions](content/getting-started/installation-first-run-and-safe-permissions.md)
- [ ] [Working directories, editors and terminals](content/getting-started/working-directories-editors-and-terminals.md)
- [ ] [Running and inspecting a local application](content/getting-started/running-and-inspecting-a-local-application.md)
- [ ] [Git snapshots and diffs](content/getting-started/git-snapshots-and-diffs.md)
- [ ] [Requesting, checking and repairing changes](content/getting-started/requesting-checking-and-repairing-changes.md)
- [ ] [GitHub and review workflows](content/getting-started/github-and-review-workflows.md)
- [ ] [Cloud-based agent execution](content/getting-started/cloud-based-agent-execution.md)

## Understand what the agent is changing (optional refresher)

[Browse Software Engineering Fundamentals](content/software-engineering-fundamentals/README.md)

- [ ] [Understanding programs and agent-generated changes](content/software-engineering-fundamentals/understanding-programs-and-agent-generated-changes.md)
- [ ] [Client, server and persistence](content/software-engineering-fundamentals/client-server-and-persistence.md)
- [ ] [Application boundaries and dependencies](content/software-engineering-fundamentals/application-boundaries-and-dependencies.md)
- [ ] [Application contracts, errors and compatibility](content/software-engineering-fundamentals/application-contracts-errors-and-compatibility.md)
- [ ] [Shared data and persistence](content/software-engineering-fundamentals/shared-data-and-persistence.md)
- [ ] [Shared application operation across interfaces](content/software-engineering-fundamentals/shared-application-operation-across-interfaces.md)
- [ ] [External service gateways](content/software-engineering-fundamentals/external-service-gateways.md)
- [ ] [Data format changes and compatibility](content/software-engineering-fundamentals/data-format-changes-and-compatibility.md)
- [ ] [Narrow API surfaces](content/software-engineering-fundamentals/narrow-api-surfaces.md)

## Define the human–agent working relationship

[Browse Human–AI Collaboration](content/human-ai-collaboration/README.md)

- [ ] [Principles of delegation](content/human-ai-collaboration/principles-of-delegation.md)
- [ ] [Three modes of AI collaboration](content/human-ai-collaboration/three-modes-of-ai-collaboration.md)
- [ ] [Prompt contracts](content/human-ai-collaboration/prompt-contracts.md)
- [ ] [Ask-before-writing clarification](content/human-ai-collaboration/ask-before-writing-clarification.md)
- [ ] [Human collaboration and communication skills](content/human-ai-collaboration/human-collaboration-and-communication-skills.md)
- [ ] [Human-in-the-loop responsibility boundaries](content/human-ai-collaboration/human-in-the-loop-responsibility-boundaries.md)
- [ ] [Capacity for meaningful human oversight](content/human-ai-collaboration/capacity-for-meaningful-human-oversight.md)
- [ ] [Adaptively restoring operator participation](content/human-ai-collaboration/adaptively-restoring-operator-participation.md)
- [ ] [Separating learning and delivery modes](content/human-ai-collaboration/separating-learning-and-delivery-modes.md)

## Establish feedback and evidence of correctness

[Browse Verification & Software Delivery](content/verification-and-delivery/README.md)

- [ ] [Feedback loops before model selection](content/verification-and-delivery/feedback-loops-before-model-selection.md)
- [ ] [Delegation and independent agent review](content/verification-and-delivery/delegation-and-independent-agent-review.md)
- [ ] [Specification self-evaluation and automated evaluation](content/verification-and-delivery/specification-self-evaluation-and-automated-evaluation.md)
- [ ] [Architectural tests](content/verification-and-delivery/architectural-tests.md)
- [ ] [Formal verification and AI-generated code](content/verification-and-delivery/formal-verification-and-ai-generated-code.md)
- [ ] [CI/CD as a loss function](content/verification-and-delivery/ci-cd-as-a-loss-function.md)
- [ ] [Verification debt](content/verification-and-delivery/verification-debt.md)
- [ ] [Quality gates and blast-radius control](content/verification-and-delivery/quality-gates-and-blast-radius-control.md)
- [ ] [Release, verification and recovery](content/verification-and-delivery/release-verification-and-recovery.md)
- [ ] [Bounded rollout and rollback criteria](content/verification-and-delivery/bounded-rollout-and-rollback-criteria.md)
- [ ] [Evaluating and updating agent configuration](content/verification-and-delivery/evaluating-and-updating-agent-configuration.md)
- [ ] [Representative configuration regression suites](content/verification-and-delivery/representative-configuration-regression-suites.md)
- [ ] [Turning expert feedback into regression checks](content/verification-and-delivery/turning-expert-feedback-into-regression-checks.md)

## Make agent behavior and context manageable

[Browse Agent Internals & Context Engineering](content/agent-internals-and-context/README.md)

- [ ] [Agent visibility and context limits](content/agent-internals-and-context/agent-visibility-and-context-limits.md)
- [ ] [Prompting versus context](content/agent-internals-and-context/prompting-versus-context.md)
- [ ] [Model choice and reasoning effort](content/agent-internals-and-context/model-choice-and-reasoning-effort.md)
- [ ] [Long sessions, compaction and continuation](content/agent-internals-and-context/long-sessions-compaction-and-continuation.md)
- [ ] [Context engineering and progressive disclosure](content/agent-internals-and-context/context-engineering-and-progressive-disclosure.md)
- [ ] [Storing reusable instructions in a repository](content/agent-internals-and-context/storing-reusable-instructions-in-a-repository.md)
- [ ] [Four-layer steering architecture](content/agent-internals-and-context/four-layer-steering-architecture.md)
- [ ] [Two-pass AGENTS.md](content/agent-internals-and-context/two-pass-agents-md.md)
- [ ] [Deferred context disclosure](content/agent-internals-and-context/deferred-context-disclosure.md)
- [ ] [Agent lifecycle hooks versus Git hooks](content/agent-internals-and-context/agent-lifecycle-hooks-versus-git-hooks.md)
- [ ] [Plugins and bundles](content/agent-internals-and-context/plugins-and-bundles.md)
- [ ] [Stable prefixes and cache economics](content/agent-internals-and-context/stable-prefixes-and-cache-economics.md)
- [ ] [Model routing by validated task class](content/agent-internals-and-context/model-routing-by-validated-task-class.md)

## Design repeatable engineering workflows

[Browse Specifications & Engineering Workflows](content/specifications-and-workflows/README.md)

- [ ] [AI readiness and its three-variable framework](content/specifications-and-workflows/ai-readiness-and-its-three-variable-framework.md)
- [ ] [Invariants as project rules](content/specifications-and-workflows/invariants-as-project-rules.md)
- [ ] [Spec-anchored development](content/specifications-and-workflows/spec-anchored-development.md)
- [ ] [Specification-driven development and three maturity levels](content/specifications-and-workflows/specification-driven-development-and-three-maturity-levels.md)
- [ ] [Clarification before writing specifications](content/specifications-and-workflows/clarification-before-writing-specifications.md)
- [ ] [Deterministic stages of specification artifacts](content/specifications-and-workflows/deterministic-stages-of-specification-artifacts.md)
- [ ] [Agent loops and harness engineering](content/specifications-and-workflows/agent-loops-and-harness-engineering.md)
- [ ] [Shared engineering artifacts](content/specifications-and-workflows/shared-engineering-artifacts.md)
- [ ] [Reusable workflows](content/specifications-and-workflows/reusable-workflows.md)
- [ ] [Meta-workflows - agents creating reusable artifacts](content/specifications-and-workflows/meta-workflows-agents-creating-reusable-artifacts.md)
- [ ] [Recurring work, heartbeats and scheduling](content/specifications-and-workflows/recurring-work-heartbeats-and-scheduling.md)

## Constrain execution and protect assets

[Browse Security, Governance & Trust](content/security-governance-and-trust/README.md)

- [ ] [Authorization and data access](content/security-governance-and-trust/authorization-and-data-access.md)
- [ ] [Trust boundaries between models, harnesses and tools](content/security-governance-and-trust/trust-boundaries-between-models-harnesses-and-tools.md)
- [ ] [Dedicated execution environment per task](content/security-governance-and-trust/dedicated-execution-environment-per-task.md)
- [ ] [Ethical principles as invariants](content/security-governance-and-trust/ethical-principles-as-invariants.md)
- [ ] [Aspect-oriented programming proxy](content/security-governance-and-trust/aspect-oriented-programming-proxy.md)
- [ ] [Reproducibility units and audit trails](content/security-governance-and-trust/reproducibility-units-and-audit-trails.md)
- [ ] [Version Every Thing (VET)](content/security-governance-and-trust/version-every-thing-vet.md)
- [ ] [Shadow AI and governed tool inventories](content/security-governance-and-trust/shadow-ai-and-governed-tool-inventories.md)
- [ ] [Corporate source contracts](content/security-governance-and-trust/corporate-source-contracts.md)

## Coordinate concurrent work

[Browse Multi-Agent Systems & Orchestration](content/multi-agent-systems/README.md)

- [ ] [Multi-agent development](content/multi-agent-systems/multi-agent-development.md)
- [ ] [Git worktrees and parallel subagents](content/multi-agent-systems/git-worktrees-and-parallel-subagents.md)
- [ ] [Branch-and-merge orchestration](content/multi-agent-systems/branch-and-merge-orchestration.md)
- [ ] [Hierarchical agent teams and shared memory](content/multi-agent-systems/hierarchical-agent-teams-and-shared-memory.md)
- [ ] [Swarms and orchestration](content/multi-agent-systems/swarms-and-orchestration.md)
- [ ] [Task, team and organizational orchestration](content/multi-agent-systems/task-team-and-organizational-orchestration.md)
- [ ] [Interaction between agents in AI-native organizations](content/multi-agent-systems/interaction-between-agents-in-ai-native-organizations.md)
- [ ] [Negotiating shared dependencies through agents](content/multi-agent-systems/negotiating-shared-dependencies-through-agents.md)

## Measure and sustain organizational adoption

[Browse AI Adoption & Organizational Engineering](content/organizational-engineering/README.md)

- [ ] [Maturity of AI-assisted work](content/organizational-engineering/maturity-of-ai-assisted-work.md)
- [ ] [Adoption authority, responsibility and incentives](content/organizational-engineering/adoption-authority-responsibility-and-incentives.md)
- [ ] [Metrics and identifying bottlenecks](content/organizational-engineering/metrics-and-identifying-bottlenecks.md)
- [ ] [Total cost of accepted changes](content/organizational-engineering/total-cost-of-accepted-changes.md)
- [ ] [Economics of completed work - cost, capacity and cash](content/organizational-engineering/economics-of-completed-work-cost-capacity-and-cash.md)
- [ ] [Adoption ladders](content/organizational-engineering/adoption-ladders.md)
- [ ] [AI champions](content/organizational-engineering/ai-champions.md)
- [ ] [Maintaining corporate context](content/organizational-engineering/maintaining-corporate-context.md)
- [ ] [Verifying practice transfer without its author](content/organizational-engineering/verifying-practice-transfer-without-its-author.md)
- [ ] [Agent platforms as internal products](content/organizational-engineering/agent-platforms-as-internal-products.md)

## Compare concrete approaches and tools

[Browse Methods, Frameworks & Tools](content/methods-frameworks-and-tools/README.md)

- [ ] [How to study engineering methodologies](content/methods-frameworks-and-tools/how-to-study-engineering-methodologies.md)
- [ ] [Comparing methodologies](content/methods-frameworks-and-tools/comparing-methodologies.md)
- [ ] [Spec-anchored workflow - comparative study](content/methods-frameworks-and-tools/spec-anchored-workflow-comparative-study.md)
- [ ] [superpowers](content/methods-frameworks-and-tools/superpowers.md)
- [ ] [GitHub Spec Kit](content/methods-frameworks-and-tools/github-spec-kit.md)
- [ ] [OpenSpec](content/methods-frameworks-and-tools/openspec.md)
- [ ] [AWS Kiro](content/methods-frameworks-and-tools/aws-kiro.md)
- [ ] [specs.md](content/methods-frameworks-and-tools/specs-md.md)
- [ ] [Tessl](content/methods-frameworks-and-tools/tessl.md)
- [ ] [BMAD-METHOD](content/methods-frameworks-and-tools/bmad-method.md)
- [ ] [AI-DLC](content/methods-frameworks-and-tools/ai-dlc.md)
- [ ] [Augment Cosmos](content/methods-frameworks-and-tools/augment-cosmos.md)
- [ ] [Gas Town on Gas City](content/methods-frameworks-and-tools/gas-town-on-gas-city.md)
- [ ] [Anthropic Rattle](content/methods-frameworks-and-tools/anthropic-rattle.md)
