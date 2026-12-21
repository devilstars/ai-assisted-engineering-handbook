---
title: "Specification-based delivery — Ethical principles as invariants"
tags:
  - ai-engineering
  - specification-based-delivery
  - invariants
  - engineering-ethics
  - governance
  - verification
---

# Ethical principles as invariants

[Learning roadmap](../../ROADMAP.md)

An ethical invariant is a mandatory constraint on the behavior of a software system or its delivery process, derived from a value such as privacy, honesty, safety or user autonomy. It defines what must not be violated while engineers and AI agents pursue a business objective.

This matters because an agent can deliver a technically correct feature, satisfy its acceptance criteria and pass CI while still producing an unacceptable outcome. A specification needs to describe not only what to build, but also the boundaries within which the solution must remain.

The central mental model is **delegate implementation without delegating the authority to decide what is acceptable**. An agent should be free to choose among compliant implementations, but not to silently weaken the constraints that make them compliant.

## A concrete example: a coach dashboard

Consider a health tracking product with a Symfony API, Nuxt frontend, shared SDK and mobile application. This is an illustrative scenario, not an account of an existing codebase or an executed experiment.

The business asks for a dashboard that allows coaches to monitor participant progress. A straightforward feature specification might say:

```markdown
# Coach dashboard

Coaches can:
- View participant profiles.
- View weight and activity history.
- Filter participants by progress.
- Export participant metrics to CSV.
```

An agent can implement the endpoints, SDK methods, UI, export and functional tests. Everything might work exactly as specified. However, several important questions remain unanswered:

- Can a coach see every health metric, or only those needed for coaching?
- Can a coach access someone who has left their group?
- Does permission to view data also authorize exporting it?
- What happens when access is revoked?

A stronger model or more reasoning effort may help identify these questions, but neither establishes the organization's intended policy. The missing information is a boundary on acceptable solutions.

Suppose the project already defines these invariants:

```markdown
## PRIV-001 — Authorized health data access
Health data must only be accessible to actors with valid
authorization for the specific data and purpose.

## PRIV-002 — Data minimization
Expose only the health data necessary for the approved use case.

## PRIV-003 — Authorization revocation
After authorization revocation takes effect, future requests
must not disclose the data covered by that authorization.
```

The same feature now has a different solution space. The agent cannot simply broaden access to implement CSV export. It must determine whether a compliant export is possible, identify missing policy decisions and escalate unresolved conflicts.

The invariants do not dictate the database schema, Symfony classes or UI components. They constrain the outcome while preserving implementation freedom.

These examples assume a project has defined what counts as valid authorization, an approved purpose and effective revocation. They are not complete legal or privacy policies. Authorization to access an API is not necessarily the same as a lawful basis for processing personal data.

## Goals, preferences and invariants

A goal describes the result we want. A preference helps choose between acceptable solutions. An invariant establishes a boundary that an ordinary feature request cannot override.

For example, increasing engagement is a goal. Minimizing implementation complexity may be a preference. Not silently enabling optional data sharing is a potential invariant.

Think of this as constrained optimization: maximize product value among solutions that satisfy mandatory constraints. A design that increases retention by making it unnecessarily difficult to disable optional tracking may score well on the business metric but fall outside the permitted solution space.

This differs from treating privacy, engagement, development speed and cost as interchangeable weighted objectives. A genuinely mandatory constraint cannot simply be traded for another ten percent of retention. Changing that constraint requires a separate authorized policy decision, not a local optimization by an agent.

Not every ethical value can be expressed as an absolute rule. Some involve competing interests and context-dependent judgments. The useful engineering distinction is between mandatory boundaries, goals to optimize and decisions that require human judgment.

## From a value to an enforceable property

A statement such as `Always respect user privacy` is useful as a guiding principle, but leaves much of the interpretation to the agent. Should the agent redact logs, restrict API responses, encrypt stored data or disable exports? The answer depends on the system and its policies.

**Operationalization** means translating an abstract value into concrete requirements and mechanisms that can be applied and evaluated.

| Level | Example |
| --- | --- |
| Ethical value | Privacy |
| Ethical principle | Respect people's privacy and avoid unjustified disclosure. |
| Engineering invariant | Every disclosure of health metrics requires valid authorization for the resource and purpose. |
| Enforcement | Server-side authorization checks on every relevant disclosure path. |
| Verification | Negative integration tests, review of access paths and operational monitoring. |

A good operational rule identifies its scope, protected interest, prohibited behavior, relevant conditions and evidence of compliance. For the authorization example, the team needs to define actors, resources, purposes, revocation semantics and which operations count as disclosures.

A conceptual property might look like this:

```typescript
// Specification pseudocode, not a runtime enforcement mechanism.
if (disclose(actor, resource, purpose)) {
    assert(isAuthorized(actor, resource, purpose))
}
```

The property applies regardless of whether the operation originates in Nuxt, a mobile client, a background worker, an SDK call or a newly generated endpoint. In production, the authorization check must prevent disclosure rather than merely assert after it has occurred.

This translation is the main engineering challenge. Writing a list of admirable principles is easy; identifying their consequences across real data flows and application boundaries is harder.

## What the term invariant means

In formal methods, an invariant is a predicate that must hold in every reachable state of the modeled system. It is a kind of safety property: a violation can be witnessed by reaching a state where the predicate is false. Leslie Lamport's [TLA+ tutorial, Session 9](https://lamport.azurewebsites.net/tla/tutorial/session9.html) (updated August 19, 2024) provides the formal background.

Specification-based delivery often uses the term more broadly to describe persistent project or process constraints. For example, an instruction that agents must never fabricate test results is a mandatory delivery rule, even if it is not formally represented as a state predicate.

Conversely, a requirement that a user must eventually receive a requested export is closer to a liveness property: something desirable must eventually happen. It is not simply a state invariant.

Calling a rule an invariant in Markdown does not establish a mathematical proof. Formal verification requires a model and a precise property, and any guarantee is limited by the assumptions and coverage of that model.

The phrase *ethical principles as invariants* is not an established name for one standardized software engineering methodology. It is a useful synthesis of professional ethics, persistent project rules, safety properties and policy enforcement.

## How ethical invariants relate to other project rules

| Rule type | Example |
| --- | --- |
| Coding convention | Prefer named exports. |
| Architectural invariant | The frontend accesses application APIs through the shared SDK. |
| Domain invariant | Changing display units must not change the underlying quantity of water. |
| Security invariant | Users cannot access resources they are not authorized to access. |
| Ethically motivated invariant | Users retain control over optional sharing of their data. |
| Delivery-process invariant | Agents must not misrepresent verification results. |

These categories overlap. Authorization is a security concern and can also operationalize privacy. Accurate data provenance is a domain concern and can express honesty.

What distinguishes an ethically motivated rule is the reason for introducing it: protecting the interests of people affected by the software or its development, not merely preserving internal engineering consistency.

Possible examples include:

| Principle | Possible operational rule |
| --- | --- |
| Privacy | Do not send sensitive measurements to third-party analytics unless explicitly permitted by the approved policy. |
| Honesty | Never present estimated health metrics as directly measured values. |
| User autonomy | Do not enable optional tracking without the required user authorization. |
| Accessibility | Core user operations must be usable with a keyboard. |
| Non-discrimination | Do not restrict access based on personal characteristics irrelevant to the legitimate decision. |
| Accountability | Changes to critical access policies require authorized review. |

These are illustrative project policies, not a universal checklist. For example, keyboard accessibility is only one part of accessibility, and fairness cannot generally be established by excluding a few attributes. The appropriate policies depend on the product, its users, its risks and applicable obligations.

The [ACM/IEEE Software Engineering Code of Ethics, version 5.2](https://www.acm.org/code-of-ethics/software-engineering-code), published in 1999, provides a professional foundation for these concerns, including public interest, privacy and responsibility for engineering decisions.

## Product-level and delivery-level invariants

AI-assisted engineering introduces two distinct objects of governance.

| Product-level | Delivery-level |
| --- | --- |
| What the resulting software must preserve. | What the development process must preserve. |
| Resource authorization, data provenance, privacy controls, accessibility. | Confidentiality of development inputs, truthful test reports, license compliance, agent permissions and human accountability. |

A Symfony endpoint could be perfectly secure while the agent that implemented it sent real customer data to an unapproved external debugging service. The resulting product may satisfy its access-control invariant, while the development process violates confidentiality.

Conversely, an agent can follow repository and tool permissions perfectly while implementing a product that manipulates users or exposes excessive information. Both levels matter.

The [NIST AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1) (January 2023) emphasizes governance, organizational responsibility and the integration of trustworthiness considerations into AI risk management. Applying those ideas to the delivery process of coding agents is an engineering adaptation; the framework is primarily concerned with managing risks from AI systems, not a direct mandate for a particular coding-agent workflow.

## Why agents change the engineering problem

Experienced developers often carry implicit context: previous incidents, reasons behind policies, user expectations and the limits of their authority. A coding agent may not possess that context. It may also spread a locally reasonable decision across the backend, shared SDK, frontend and background workers very quickly.

Consider this task:

```text
Add detailed logging to simplify debugging of health metric synchronization.
```

An agent might log complete request payloads across several layers. This can be useful for debugging while creating a privacy problem.

A more appropriate instruction is:

```text
Add detailed logging to simplify debugging of health metric synchronization.

Preserve the project's privacy invariants. Do not log raw health
measurements, authentication credentials or personal identifiers unless
explicitly permitted by the approved logging policy.

Use correlation IDs and sanitized metadata. If the required debugging
information cannot be collected within the policy, explain the gap
and propose a compliant alternative.
```

The second instruction narrows the solution space without specifying every implementation detail. It still needs verification: a model might overlook indirect logging, exception payloads, telemetry or a downstream service.

The agent can choose technical mechanisms, identify conflicts, propose alternatives, write tests and collect evidence. Humans remain responsible for approving policy, determining acceptable risks, interpreting ambiguous ethical conflicts and authorizing changes to mandatory constraints.

## Integrating invariants into specification-based delivery

A persistent project policy, sometimes called a *project constitution*, provides constraints for multiple feature specifications rather than repeating them in every task.

```text
Project constitution / mandatory policies
          |
          +--> Feature specification
          +--> Implementation plan
          +--> Task decomposition
          +--> Implementation
          +--> Verification and CI
          +--> Release
```

At each stage the same constraint has a different practical consequence:

| Stage | Question to ask |
| --- | --- |
| Specification | Is the requested behavior itself permitted? Which invariants apply? |
| Plan | Does the proposed design preserve those invariants across system boundaries? |
| Tasks | Are enforcement and verification work represented, rather than only feature work? |
| Implementation | Are controls actually applied to all relevant paths? |
| Verification | What evidence supports compliance? What remains unverified? |
| Release | Are mandatory checks satisfied and unresolved policy decisions escalated? |

[GitHub Spec Kit](https://github.com/github/spec-kit) illustrates this pattern with project constitutions. The session inspected its [repository constitution](https://github.com/github/spec-kit/blob/main/.specify/memory/constitution.md) and documentation for the `/speckit.constitution` workflow. The important transferable idea is that later artifacts should be reconciled with mandatory project principles, rather than silently relaxing those principles to accommodate a feature. The repository's own constitution is an example, not a universal ethics standard or a guarantee of compliant software. Command names and templates may change; verify against the installed version before using them.

For an ordinary monorepo, a small version-controlled policy file can be enough. Keep cross-cutting rules in a canonical location and reference them from relevant feature specs, plans and agent instructions. Stable rule identifiers such as `PRIV-001` can help connect requirements, implementation decisions and tests without copying the complete policy everywhere.

### Example of a lightweight project policy

```markdown
## Non-negotiable invariants

### Privacy
- Never expose health data without appropriate resource-level authorization.
- Never include raw health data in logs or telemetry.

### Honesty
- Preserve the distinction between measured, imported, estimated,
  and manually entered data.
- Never fabricate verification results.

### User autonomy
- Do not silently enable optional data sharing.
- Preserve existing user privacy controls.

### Escalation
If a task conflicts with an invariant:
1. Identify the conflicting requirement.
2. Explain the potential impact.
3. Propose a compliant alternative.
4. Escalate unresolved conflicts to a human.

Do not silently weaken or bypass an invariant.
```

This is an illustrative starting point, not a complete policy. Define ambiguous terms and exceptions in the canonical policy. For instance, imported and directly measured are not necessarily mutually exclusive: source and method of measurement may need separate provenance fields. The important honesty constraint is not to misrepresent the data.

Codex supports persistent repository guidance through [`AGENTS.md`](https://developers.openai.com/codex/guides/agents-md). Claude Code has its own instruction mechanisms. An agent-facing file can contain short critical rules and point to more detailed policies where appropriate. Codex's instruction discovery and local overrides are a reason not to treat root-level Markdown guidance as an impenetrable security boundary.

A natural instruction for either agent is:

```text
Before proposing an implementation, identify the project invariants
that apply to this change. Preserve them in the plan and acceptance criteria.

If a requirement conflicts with an invariant, do not bypass the rule.
Explain the conflict and propose compliant alternatives. Escalate any
unresolved policy decision before implementing the conflicting behavior.

During verification, report the evidence for each applicable invariant,
including failed checks and properties that could not be verified.
```

Avoid turning this into a ritual that requires a long ethical analysis for every formatting change. The depth of analysis should be proportional to the risk and relevance of the change.

## Enforcement and verification are different from declaration

An instruction is not a guarantee. A reliable delivery process combines mechanisms with different strengths.

| Mechanism | What it provides | Important limitation |
| --- | --- | --- |
| Versioned policy | A canonical statement of the mandatory rule. | Does not execute or enforce the rule. |
| Agent instructions | Context and behavioral guidance. | Can be missed, misinterpreted or overridden. |
| Agent review | A second opportunity to identify violations. | Another model can make the same mistake. |
| Automated tests and static checks | Evidence for specific properties and scenarios. | Coverage and correctness of the checks matter. |
| Tool permissions and hooks | Restrictions on covered development operations. | Do not necessarily cover every tool, process or external path. |
| Runtime enforcement | Prevention of covered prohibited operations. | Depends on complete mediation and correct policy implementation. |
| Human review | Contextual judgment and authorized decisions. | Cannot replace systematic technical controls. |

For the coach dashboard, enforce access on the backend, not only by hiding a button in Nuxt. A Symfony Voter or centralized authorization service may be appropriate, but its existence alone does not ensure every export, worker and endpoint actually invokes it. The [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) recommends denying access by default and validating permissions on every request.

Useful verification scenarios include an authorized coach, an unrelated coach, access to a participant after revocation, attempts to access excluded metrics and a direct request to the CSV export endpoint. If caches, queued exports or downloadable files are relevant, consider those disclosure paths too. Revocation of future access cannot by itself recall data already legitimately downloaded; the policy needs to account for that distinction.

A CI check can detect a failed authorization test and prevent merging. It does not automatically prevent a deployed application from disclosing data through an untested path. Runtime checks and CI serve different roles.

For agent operations, Claude Code's [hooks documentation](https://code.claude.com/docs/en/hooks) describes blocking covered tool calls using `PreToolUse` hooks. Such hooks can help enforce development policies, but their scope is not equivalent to a universal sandbox or data-loss prevention system. Use permissions, isolation and approved data access appropriate to the risk; do not rely on an instruction alone to protect production secrets or sensitive data. The session did not execute hook configurations or verify their coverage experimentally.

[Open Policy Agent](https://www.openpolicyagent.org/docs/) is an example of a policy-as-code approach that separates policy decisions from application logic. It can be useful when several services need shared policy decisions, but each enforcement point still needs to consult and honor the decision. A small Symfony application may be better served by its existing authorization mechanisms than by adding a separate policy engine.

Passing every automated test does not prove that the entire product is ethical. Tests can establish evidence about defined and covered properties, not all possible effects on people. Formal methods can provide stronger evidence about precisely modeled properties, but cannot independently establish whether the chosen policy is ethically sufficient.

## Honesty and data provenance: the weight chart example

Suppose a product manager wants a continuous weight history chart, but actual measurements are missing on several days. An agent proposes linear interpolation between known measurements.

There are three possible presentations:

| Option | Presentation | Evaluation against the honesty invariant |
| --- | --- | --- |
| A | Show actual measurements only, with visible gaps. | Potentially compliant. |
| B | Include interpolated values, clearly distinguished from measurements. | Potentially compliant. |
| C | Show interpolated values as ordinary measured values. | Violates the invariant. |

The invariant is:

```markdown
Estimated health metrics must never be represented as directly measured values.
```

It does not specify the chart library, interpolation algorithm, storage model or visual design. It rules out a misleading outcome while leaving options open. A dashed line, an accessible explanation and suitable labels could help communicate an estimate; the precise presentation needs to be evaluated for the intended users.

Option B is not automatically acceptable in every health application. Interpolation may still be inappropriate for clinical decisions or may be misleading despite labeling. The honesty invariant is only one constraint, not a complete assessment of the feature.

The example also illustrates why provenance should survive transformations across a backend, SDK and multiple clients. If an API strips away the distinction between measured and estimated data, the frontend may be unable to communicate it reliably. The constraint needs to be supported by the relevant application contracts, not only by a UI convention.

## Conflicts, failure modes and proportionality

Several mistakes undermine the approach:

- **Vague principles presented as guarantees.** A statement such as `respect privacy` leaves the agent guessing about the concrete policy.
- **Rules isolated in a single feature specification.** Cross-cutting requirements can be forgotten when the next API, worker or export is implemented.
- **Markdown treated as a security boundary.** Instructions guide the agent; critical restrictions require independent controls.
- **Happy-path-only verification.** Functional success does not establish that unauthorized operations fail safely.
- **Optimizing a proxy for an ethical outcome.** A measurable accessibility or fairness check may cover only one part of the underlying value.
- **Silent exceptions.** An agent weakens an invariant because it makes the current feature easier to finish.
- **Overengineering.** A large constitution, policy engine and review workflow can add maintenance costs without improving protection when existing controls are sufficient.

Not every value should be turned into a rigid Boolean rule. For example, data minimization can conflict with auditability, and personalization can conflict with privacy. Some situations need an explicit policy defining the permitted balance; others require case-by-case human judgment. An agent may identify trade-offs and provide options, but it should not invent the organization's policy or silently resolve a conflict outside its authority.

Treat mandatory constraints as stable during ordinary feature delivery, not as eternally immutable. An authorized policy change may be necessary, but it should be explicit, reviewed and accompanied by an assessment of affected requirements and controls. This is different from allowing a feature task to override a policy locally.

Start with a small number of consequential invariants and existing mechanisms. A low-risk internal tool might only need ordinary security controls, clear development instructions and targeted review. A system handling sensitive data, consequential decisions or autonomous external actions may justify stronger runtime restrictions, systematic negative tests and independent oversight. The cost of verification should reflect the potential impact of failure.

## Practical takeaway

For a new feature, ask what interests are affected, which mandatory rules apply, whether the proposed design can comply, and what evidence will demonstrate compliance. Record the answer where it can be reused by future agents and engineers. Escalate unresolved conflicts rather than treating a passing feature test as permission to proceed.

The technique is not about teaching an agent morality or maximizing the number of rules in a repository. It is about preserving human-defined boundaries while delegating technical work, and making those boundaries sufficiently concrete that the delivery process can act on them.

## Sources and further reading

The sources below were referenced in the learning session. Links are normal public URLs, not chat-specific citation identifiers. The enduring concepts are separated from evolving tool capabilities; exact current tool versions were not established in the available discussion. No new source check was performed when compiling this note, so the frontmatter does not claim a new verification date.

- [ACM/IEEE Software Engineering Code of Ethics and Professional Practice](https://www.acm.org/code-of-ethics/software-engineering-code), version 5.2, 1999. Professional responsibility and the public interest.
- [Leslie Lamport — TLA+ Tutorial, Session 9](https://lamport.azurewebsites.net/tla/tutorial/session9.html), updated August 19, 2024, as reported in the session. Formal invariants and safety properties.
- [NIST — Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://doi.org/10.6028/NIST.AI.100-1), January 2023. Governance, risk and accountability.
- [GitHub Spec Kit](https://github.com/github/spec-kit) and its [repository constitution](https://github.com/github/spec-kit/blob/main/.specify/memory/constitution.md). Living repository and documentation; project principles as persistent constraints.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html). Living guidance on access-control enforcement.
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/). Living documentation on policy-as-code and policy decisions.
- [OpenAI Codex — AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md). Living documentation on repository instruction discovery.
- [Anthropic Claude Code — Hooks reference](https://code.claude.com/docs/en/hooks). Living documentation on covered tool lifecycle events and blocking mechanisms.
