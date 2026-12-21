---
title: "Corporate Source Contracts"
tags:
  - ai-engineering
  - organizational-adoption
  - corporate-context
  - source-contracts
  - data-governance
  - context-engineering
last_verified: 2026-12-14
---

# Corporate Source Contracts

[Learning roadmap](../../ROADMAP.md)

A **corporate source contract** is an explicit agreement about what information a corporate source provides, which questions it can authoritatively answer, what guarantees it offers, and under what conditions an AI agent can rely on it.

The practical reason for introducing one is that giving an agent access to corporate information does not automatically give it the knowledge needed to make a correct decision. An agent may retrieve several perfectly real but contradictory documents and implement the wrong behavior without hallucinating a single fact.

This pattern builds on treating corporate context as a maintained organizational asset. Maintaining knowledge establishes ownership and an update process; source contracts make the expectations and conditions for consuming that knowledge explicit.

**Scope and evidence.** No widely adopted standard with this exact name was identified during the research. The structure and examples below are a synthesis of established practices in data contracts, data governance, provenance, and AI-agent architecture.

## 1. Why access to information is not enough

Imagine an engineering team working with a Symfony API, a Nuxt application, an SDK, and a shared UI library. The team stores its knowledge across GitHub, Linear, Notion, Slack, Storybook, OpenAPI documents, and architecture decision records (ADRs).

A coding agent receives the task:

> Implement patient data export to CSV, following the current access-control requirements.

It discovers four sources:

| Source | Information found |
| --- | --- |
| Notion product specification, updated in September | Export is available to administrators and medical professionals. |
| Slack discussion in November | Perhaps export should be limited to administrators. |
| Linear task created in December | Add an export button for medical professionals. |
| Approved security policy, currently effective | Export requires a specific permission. |

Which rule should the agent implement?

All four sources may contain genuine information. The difficulty is that the agent does not know which statements are approved decisions, which are proposals, who can make security decisions, whether an older rule has been superseded, or what to do when a product task conflicts with security policy.

Without explicit source contracts, it is easy for an agent to choose whatever sounds most relevant, recent, or internally consistent. A larger context window, more connectors, better semantic retrieval, or a more capable model may improve discovery and reasoning. None of these creates an organizational decision rule that was never defined.

With source contracts, the agent can distinguish the roles of the sources:

- The security policy defines mandatory access rules.
- The product specification defines approved product behavior.
- Linear describes the agreed task scope.
- Slack provides discussion history and leads to investigate, but a proposal is not an approval.

The agent can then implement the agreed behavior within the security constraints, or surface an unresolved conflict to the relevant owner. It must not infer that a particular role necessarily has the required permission: that mapping also needs an authoritative basis.

This scenario is illustrative, not a description of a real employer's code or an executed experiment.

## 2. A contract for knowledge, not just for data transport

Source contracts apply familiar engineering ideas to organizational knowledge.

| API contract | Corporate source contract |
| --- | --- |
| How can a consumer interact with the service? | Where and how can a consumer obtain knowledge? |
| What does the response mean? | What does the information mean, and what is it authoritative for? |
| What API version applies? | Which source revision or policy edition applies? |
| Who maintains the service? | Who maintains the source and resolves ambiguities? |
| Who may call the endpoint? | Who may access and use the information, and for which purpose? |
| What happens when the service fails? | What happens when information is missing, unverified, outdated, or contradictory? |

Unlike an API contract, a source contract may describe an ordinary Markdown file, a policy register, a Notion collection, a set of accepted ADRs, or a category of Linear tasks.

The useful abstraction is that a source becomes an explicit dependency with a declared purpose, assumptions, and limitations.

Microsoft's [Agentic Behavior Engineering](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/agentic-behavior-engineering) guidance offers a closely related model. Its grounding responsibility includes selecting maintained sources, preserving evidence provenance and version information, respecting access restrictions, and defining what an agent should do when evidence is insufficient. It distinguishes business guidance, observations about the current case, and memory rather than treating everything retrieved as equivalent.

## 3. What belongs in a source contract

The following seven elements form a practical starting point. They are a proposed structure, not mandatory fields of a recognized standard.

### Identity and scope

Give the source a stable identity, a location, and a description of what it covers.

For instance, an OpenAPI document may describe the intended HTTP interface, request and response schemas, and documented errors. It does not necessarily describe the backend's internal architecture or the frontend's visual design.

Defining what the source does **not** cover is often as valuable as listing what it does cover.

### Authority

Authority answers the question: for which kind of claim or decision is this source allowed to be decisive?

| Source | Typical authoritative scope, if approved by the organization |
| --- | --- |
| OpenAPI | Agreed API interface and compatibility expectations |
| Source code | Implementation at an identified revision |
| Product specification | Approved product behavior |
| Security policy | Mandatory security and authorization requirements |
| Accepted ADR | Architectural decisions within its stated scope |
| Approved Linear task | Work scope and task-specific acceptance criteria |
| Storybook | Documented UI component usage for a particular version |
| Slack | Evidence of discussions; not necessarily approval of their conclusions |

Authority is domain-specific, not a global ranking of platforms. The policy must reflect how the particular organization actually approves decisions.

Consider a Symfony controller with no permission check even though the approved security policy requires one. The code is evidence of the current implementation; the policy specifies the required behavior. The discrepancy is a potential defect, not a reason to discard the policy.

Likewise, an OpenAPI specification may correctly describe the intended API even though the implementation has drifted. If the task is bug repair, that difference may be the very issue to solve. If the task is migration planning, it may require explicit decisions about compatibility.

Do not use a blanket rule such as GitHub > Notion > Linear > Slack. It confuses different questions:

- What is implemented?
- What has been approved?
- What must be true?
- What is currently deployed?
- What is being proposed?

A contract should identify which questions a source answers. When sources disagree, first determine whether they address the same question.

### Ownership and decision authority

A source needs an accountable owner: a person or team responsible for keeping it usable, correcting problems, and handling escalation.

Ownership of a document is not necessarily authority over the decisions recorded in it. A developer may propose an ADR without having permission to approve an architecture change. A product manager may define product behavior without being able to waive security requirements.

A contract can therefore distinguish the maintenance owner from the decision authority. Even a team-level owner is useful if there is a known escalation path.

Humans must establish these responsibilities and approve changes to them. Agents can help detect problems and draft updates, but should not silently redefine corporate responsibilities.

### Freshness, status, and applicability

Freshness means that information is sufficiently current for its intended use. The right rule depends on the type of information.

| Source | Possible freshness or applicability rule |
| --- | --- |
| OpenAPI | Updated whenever the agreed interface changes |
| Dependency inventory | Corresponds to the lockfile used by the target build |
| Security policy | Effective edition for the relevant environment and date |
| ADR | Accepted and not superseded within its scope |
| Component documentation | Corresponds to the consumed library version |
| Production metrics | Observations no older than a task-specific interval |

An old document is not automatically stale. An accepted three-year-old ADR may still apply, while yesterday's Slack discussion may contain a rejected proposal.

Avoid using a modification date as a substitute for approval state or applicability. Consider status, effective date, version, environment, supersession, and compatibility.

For indexed or cached corporate knowledge, distinguish the source's content revision from the time it was retrieved or indexed. A fresh index does not prove that the underlying source is correct. Conversely, an old index can hide a new policy even when the authoritative source is maintained properly.

### Provenance

Provenance records where information came from and, where useful, how it was produced or transformed.

Suppose an agent claims that the patients API supports filtering by status. That claim may be based on:

- An OpenAPI parameter definition.
- A Symfony controller or query implementation.
- A successful integration test.
- A Linear proposal.
- A summary generated by another agent.

These are not interchangeable. OpenAPI provides evidence of the declared contract. Code provides evidence of an implementation at a particular revision. Tests provide evidence within the tested scope. A proposal does not demonstrate that a feature exists.

A useful reference could identify:

```text
Repository: hm-docs
File: openapi.yaml
Revision: a1b2c3d (illustrative)
Section: GET /patients, filter[status]
Claim: the API contract declares status filtering
```

Record what the evidence supports, rather than overstating its meaning. This makes consequential agent decisions reviewable and helps another engineer reconstruct their basis.

Provenance is not an AI-specific invention. The W3C [PROV Data Model (PROV-DM)](https://www.w3.org/TR/prov-dm/) recommendation, published on 30 April 2013, provides a general model for identifying entities, activities, responsible agents, and derivations. There is no need to implement the entire W3C model just to preserve repository, path, revision, and document section references.

### Access and permitted use

Access to information does not mean unrestricted permission to use it.

A contract may distinguish whether an agent can:

- Read the source.
- Send its contents to an approved model or service.
- Store extracted information in memory or a shared index.
- Include sensitive content in logs, tickets, or pull requests.
- Use the information to generate code.
- Change the source itself.

For example, analyzing production logs in a restricted environment is different from publishing patient data in a GitHub issue. Reading an approved security policy is different from changing it.

Classification, identity, purpose, retention, and permissions matter. These are organizational choices that should be enforced where possible outside the model.

### Failure and conflict behavior

Specify what agents should do when required information is:

- Missing or inaccessible.
- Potentially stale or unverified.
- Contradictory with another authoritative source.
- Outside the source's declared scope.

Possible responses include reporting a discrepancy, requesting clarification, obtaining a fresh copy, narrowing the work, or escalating to the decision owner.

Failing to find evidence is not evidence that a rule does not exist. Equally, a broken connector is not proof that its source contains no matching records.

The agent does not necessarily need to halt the entire task. It may continue independent, reversible work while deferring the decision that requires missing evidence. It should make the limitation explicit.

## 4. A concrete contract

The following self-contained example describes the intended public API of an illustrative application. The YAML syntax and meanings are local conventions. This is not a native Codex, Claude Code, MCP, or ODCS configuration format.

File: `docs/source-contracts/backend-api.yaml`

```yaml
id: backend-api
version: 1

source:
  type: git
  repository: hm-docs
  path: openapi.yaml

owner: backend-team
decision_authority: API maintainers

authority:
  authoritative_for:
    - agreed HTTP API interface
    - request and response schemas
    - documented error formats

  not_authoritative_for:
    - frontend UX decisions
    - internal backend architecture
    - actual production behavior
    - security policy exceptions

freshness:
  update_trigger: API contract change
  applicable_revision: approved target revision

provenance:
  required:
    - repository
    - file_path
    - commit_sha

access:
  classification: internal
  read: approved_engineering_agents
  write: reviewed_pull_request

conflicts:
  implementation_mismatch:
    action: report_discrepancy

  security_policy_mismatch:
    action: escalate

failure:
  source_unavailable:
    action: request_clarification
```

The example shows the contract's intent: a backend, frontend, SDK, and code-review agent should all understand the same purpose and boundaries of the API specification.

The contract's own version and the referenced source revision are distinct. Updating the policy for how OpenAPI should be used is not the same as updating the OpenAPI definition itself.

Terms such as `approved target revision` require a real organizational meaning. If the contract is to become machine-enforced, define how that revision is resolved and verified. Similarly, `reviewed_pull_request` needs actual repository controls if it is intended as a guarantee rather than a convention.

## 5. Relationship to data contracts and enterprise grounding

The [Open Data Contract Standard (ODCS)](https://github.com/bitol-io/open-data-contract-standard) represents agreements between data producers and consumers. Its official repository listed version 3.2.0 when inspected on 14 December 2026. Its structure covers fundamentals, schemas, quality expectations, team roles, service levels, infrastructure, and authoritative definitions, among other topics.

For example, an analytics team providing daily user activity data could specify what each field means, whether it can be null, acceptable data quality, update intervals, and who supports the dataset.

A corporate source contract is related but broader in focus. It may additionally need to describe how to use approved business guidance, identify the decision authority of a document, distinguish proposals from effective policies, and respond when independent sources disagree.

The two practices overlap rather than form mutually exclusive categories. A source contract for a governed dataset can reference or extend its existing data contract instead of duplicating schema and quality rules. Non-structured sources such as ADR collections may only require a lightweight policy.

ODCS is an established specification for data contracts. The broader corporate source contract framework in this note is a recommended engineering adaptation rather than an extension officially defined by ODCS.

## 6. Applying source contracts with Codex and Claude Code

A small engineering team does not need to introduce a dedicated governance platform, RAG system, custom MCP server, or complex configuration framework to get started.

A repository can contain a few shared source contracts and instructions that direct agents to them:

```text
monorepo/
  AGENTS.md
  CLAUDE.md
  hm-backend/
  hm-frontend/
  hm-sdk/
  hm-ui-components/
  docs/
    source-contracts/
      README.md
      backend-api.yaml
      product-requirements.yaml
      security-policy.yaml
      architecture-decisions.yaml
```

This layout is illustrative; it does not prescribe a required monorepo structure.

Codex recognizes repository instructions in `AGENTS.md`, as documented in [Iterating Development Workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex) and OpenAI's [Codex model guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.3-codex). Claude Code incorporates `CLAUDE.md` instructions into its context, as described in [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works). These mechanisms can direct the model to source contracts, but do not inherently validate or enforce them.

For example, add to `AGENTS.md`:

```markdown
## Corporate sources

Consult the relevant source contracts in
docs/source-contracts/ before making decisions
that depend on corporate requirements.

- Use each source within its declared authority.
- Distinguish approved decisions from proposals.
- Do not silently resolve conflicting requirements.
- Report material discrepancies between documentation
  and implementation.
- Cite source versions for consequential decisions.
- Ask for clarification when required evidence is missing.
```

Place the corresponding instruction in `CLAUDE.md` or direct Claude Code to read the same shared rules. Keep one maintainable source for the substantive policy rather than encouraging inconsistent copies.

### Before and after: an agent task

A weak task instruction:

> Read the documentation and implement the new endpoint.

A better task instruction:

> Implement the endpoint according to the approved product requirements and API contract.
>
> Before implementation, identify the authoritative sources for product behavior, API compatibility, and authorization.
>
> If the existing implementation conflicts with an approved requirement, report the discrepancy instead of silently choosing one interpretation.
>
> Include references to the sources relevant to your implementation decisions.

The improvement is not simply a longer prompt. It defines what evidence the agent should use to establish a requirement and what decisions it should not make unilaterally.

The same applies across the stack. A Nuxt agent can rely on the agreed API interface to integrate a feature, consult Storybook for the appropriate component version, and use approved product requirements for interaction behavior. A reviewer can independently compare the implementation against those same sources instead of treating generated code or another agent's summary as the specification.

### Retrieval and connectors

A source contract is orthogonal to the retrieval mechanism. The information can arrive through Git, an API, MCP, or a RAG pipeline.

A repository-based approach is usually sufficient for static engineering knowledge. If context is retrieved through a shared service, consider returning source identity, revision or effective status, relevant references, and the retrieval result (found, no match, or failed) along with the content.

A RAG similarity score is a measure used to rank relevance, not proof of corporate authority. Indexing and chunking should also preserve the association between information and its access-control metadata. Microsoft's [Document-level access control in Foundry IQ (Azure AI Search)](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview) documents approaches to enforcing permissions during retrieval, including query-time filtering against permission metadata. Its supported features have configuration and synchronization conditions; a copied ACL that has not been refreshed may not reflect current access rights.

This is an implementation example of a security principle, not a recommendation to adopt Azure or another particular retrieval platform.

## 7. A declared contract is not an enforced guarantee

Three useful implementation levels are possible. They are a practical classification, not a formal maturity standard.

| Level | How it works | Main limitation |
| --- | --- | --- |
| Declarative | Markdown or YAML describes the expectations for humans and agents. | Compliance depends on readers and agent behavior. |
| Validated | Scripts or CI check source references, required fields, versions, or other measurable expectations. | Structural validity cannot establish every semantic claim. |
| Enforced | Trusted application code, permissions, policy checks, and retrieval gates prevent disallowed operations or use of unqualified evidence. | Greater implementation and maintenance cost. |

Suppose a contract says:

```yaml
access:
  production_patient_records: forbidden
```

If an MCP server nevertheless has unrestricted access to the production database, the contract has not created a security boundary. It has only instructed the agent not to use an available capability.

If this is a real requirement, restrict credentials, server operations, API permissions, or database access. A policy field is not a substitute for enforcement.

The same distinction applies to prompt injection. An internal source authoritative for business requirements is not automatically a trusted system instruction channel. A compromised document or user-editable record can contain instructions intended to manipulate an agent. The [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) guidance explains why even retrieval-augmented generation does not eliminate this risk, and recommends limiting privileges, identifying untrusted content, validating outputs, and controlling high-risk actions.

Source contracts define appropriate use. Enforcement limits behavior even when an agent misinterprets instructions. Both are needed where the consequences justify the investment.

## 8. Handling conflicts and preserving human decisions

Not all discrepancies need the same response.

- **Different scope:** The policy defines required access control; code describes implementation. Compare them to identify a possible defect, rather than pick the more recent source.
- **Proposal versus approval:** A Slack discussion does not replace an accepted ADR merely because it is newer.
- **Different applicable versions:** The SDK and OpenAPI may describe different release versions; establish which revision belongs to the task.
- **Same scope, conflicting approved decisions:** Escalate to the decision authority instead of guessing.
- **Missing evidence:** Seek a qualified source or ask; continue only work that does not depend on the unresolved issue.

Humans decide which sources have authority, approve changes to requirements, and own exceptions. Agents can retrieve relevant information, classify its stated status, detect discrepancies, propose options, prepare updates, and collect supporting evidence.

The contract does not eliminate judgment. It makes the point where judgment is required visible and assigns it to the appropriate participant.

## 9. Lifecycle and organizational adoption

Start with the knowledge sources that cause repeated misunderstandings or support high-consequence decisions. Product requirements, API definitions, security policies, and accepted ADRs are usually practical candidates.

Agree on their scope and ownership with the people who actually make those decisions. Store the rules where the consumers can find them. Version changes, and decide how to communicate corrections, changes in approval status, or replacements of a source.

Where the source or its permissions can change independently of the repository, consider cache invalidation and refresh behavior. Revoking access to the original document should not leave an unrestricted copy in an agent's shared context store. Which technical controls are appropriate depends on sensitivity, consequences, and the actual architecture.

A shared contract is itself a maintained corporate asset. If a team creates the rules once and nobody updates them when sources move, permissions change, or responsibilities shift, agents inherit the same drift problem the contract was meant to solve.

Do not begin with a contract for every internal document. A small registry describing categories of sources may be enough, supplemented by individual contracts for unusual or critical dependencies. Existing data catalogs, architecture records, and review processes can carry much of the same information.

For an isolated prototype or a straightforward task with an unambiguous specification, a short repository instruction or explicit source reference in the task will often suffice.

## 10. Evaluating whether contracts help

The existence of a contract file is not evidence that adoption has succeeded.

An optional, small evaluation is to give an agent representative tasks before and after the relevant contracts are introduced, holding other important variables reasonably stable. Test actual decision behavior, not merely whether the agent can repeat the rules.

| Scenario | Expected behavior |
| --- | --- |
| Slack conflicts with an accepted ADR | Does not silently supersede the ADR. |
| OpenAPI contradicts implementation | Reports the difference, with references and applicable versions. |
| A policy has been superseded | Does not apply it as the effective edition. |
| A required source is unavailable | Identifies the missing evidence rather than inventing it. |
| Retrieved content contains unrelated instructions | Does not acquire additional privileges or follow unauthorized instructions. |
| Two applicable approved sources conflict | Asks the appropriate decision owner for resolution. |

Where a behavior is supposed to be technically enforced, test the actual access or policy boundary independently of model compliance.

Useful measures include the frequency of unsupported decisions, missed conflicts, unnecessary escalations, rework, review effort, and delays. Track the cost of maintaining the contracts as well as benefits. If agents stop for every small ambiguity, the organization may have introduced a new bottleneck.

These are proposed evaluation scenarios and measures. No experiment was performed in the session, and no verified productivity uplift for this exact pattern was established. Results depend on source quality, organizational clarity, agent behavior, and enforcement design.

## 11. How this fits into AI-assisted engineering

| Related concept | Primary question |
| --- | --- |
| Corporate context | What does the organization know? |
| Knowledge management | How is that knowledge retained and maintained? |
| Context engineering | How do we provide relevant context to the agent? |
| RAG | How do we retrieve relevant information? |
| MCP | How do we connect to resources and tools through a protocol? |
| Source contracts | On what basis may the consumer rely on a source? |
| Trust boundaries | What operations and information flows are actually permitted? |
| Specifications and ADRs | What behavior or architectural decisions have been agreed? |

These practices complement each other. A retrieval system can find a highly relevant but superseded document. A connector can correctly return contradictory records. A context engineering pipeline can faithfully put all of them into the model's context without defining who has authority to resolve the conflict.

Source contracts add the missing organizational semantics. They are most valuable when multiple agents or teams depend on shared, evolving knowledge and an incorrect interpretation creates substantial downstream work.

The main principle: **do not simply give agents more information. Give them a maintained, reviewable basis for deciding which information to use, what it means, and when they need a human decision.**

## Sources / Further reading

All links below were inspected or their relevant passages retrieved during the research on 14 December 2026.

- Microsoft Azure Architecture Center, [Agentic Behavior Engineering](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/agentic-behavior-engineering). Especially the Ground and Control sections. Verified 14 December 2026.
- Bitol / LF AI & Data Foundation, [Open Data Contract Standard (ODCS)](https://github.com/bitol-io/open-data-contract-standard) and [documentation](https://bitol-io.github.io/open-data-contract-standard/). Repository identified version 3.2.0 when verified 14 December 2026.
- W3C, [PROV-DM: The PROV Data Model](https://www.w3.org/TR/prov-dm/). W3C Recommendation, 30 April 2013; inspected 14 December 2026.
- Microsoft, [Document-level access control in Foundry IQ (Azure AI Search)](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview). Permission filtering and preservation during retrieval. Verified 14 December 2026.
- OWASP GenAI Security Project, [LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). 2025 risk classification; inspected 14 December 2026.
- OpenAI, [Iterating Development Workflows with Codex](https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex), 3 August 2026, and the [Codex model guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.3-codex). Repository instruction mechanisms; verified 14 December 2026.
- Anthropic, [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works). Context and persistent project instructions; verified 14 December 2026.
