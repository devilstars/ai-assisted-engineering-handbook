---
title: "Organizational adoption — Shadow AI and governed tool inventories"
tags:
  - ai-engineering
  - organizational-adoption
  - ai-governance
  - security
  - coding-agents
last_verified: 2026-12-09
---

# Shadow AI and governed tool inventories

[Learning roadmap](../../ROADMAP.md)

Shadow AI** is the use of AI tools, models, agents or integrations for work outside an organization's approved processes and oversight. A **governed tool inventory** is a maintained record of those tools and their usage profiles, with ownership, approval decisions, permitted data and capabilities, and review requirements.

The practical reason this matters is that an AI coding agent can become both a new channel for disclosing proprietary information and an actor capable of changing systems. A team can adopt agents successfully at the individual level while losing organizational visibility into where its code goes, who can access it, and which actions are authorized.

The objective is not to stop experimentation. It is to make safe experimentation easy and keep consequential risks visible and controllable.

## From individual productivity to organizational risk

Imagine six engineers working on a private Symfony API, Nuxt frontend, SDK and shared UI library. The company provides Claude Code through corporate accounts. Over time, engineers independently adopt additional tools:

- A personal Cursor subscription for a preferred editor experience.
- A personal ChatGPT account for troubleshooting Symfony exceptions.
- A third-party MCP server connected to a production database.
- An AI pull request review workflow in GitHub Actions using a personal API key.
- An external architecture-review plugin.

All five decisions may be motivated by productivity rather than malicious intent. But the organization now has additional data paths, identities and execution capabilities which may not have been assessed.

With governed adoption, the same developers can use approved coding agents for private repositories, an approved documentation MCP server for research, and a dedicated CI identity for automated review. New integrations enter a lightweight review process before receiving access to sensitive systems. Unapproved tools can be evaluated against synthetic data in isolation.

The difference is not whether AI is used. It is whether its use has been made visible, assessed and bounded.

Shadow AI extends the older concept of Shadow IT. It is a property of **how a tool is used in a particular organization**, not an inherent property of a product. Claude Code, Codex or Cursor can be governed in one context and ungoverned in another. Even personal accounts can be explicitly permitted for narrowly defined, low-risk uses.

## Evidence that the problem exists

The [Netskope AI Report 2026](https://threatlabs.netskope.com/reports/2026/netskope-ai-report-2026) reported the following account-usage distribution among the AI users it observed:

| Usage pattern | Share |
| --- | ---: |
| Organization-managed applications only | 56% |
| Both organization-managed and personal applications | 14% |
| Personal applications only | 30% |

The report also discusses the expansion of discovery concerns from chat applications to agents, MCP servers and local AI infrastructure. The [Verizon 2026 Data Breach Investigations Report](https://www.verizon.com/business/resources/T20b/reports/2026-dbir-data-breach-investigations-report.pdf), in its key findings, independently describes extensive use of noncorporate GenAI accounts on corporate devices.

These are observations from particular datasets, not estimates guaranteed to represent every organization. Account type is a proxy for governance, not proof of unauthorized activity or a data breach. The underlying populations and measurement methods differ, so the percentages should not be combined. Netskope also sells security controls, which is relevant when evaluating its recommendations. The evidence supports taking the visibility problem seriously, not assuming every personal account causes harm.

## Why coding agents change the risk profile

A conventional local PHP formatter usually needs access to a limited set of files and performs a predictable operation. A networked autonomous coding agent may receive broader context, communicate externally and perform a sequence of actions chosen at runtime.

| Capability | Typical local formatter | Typical agentic development workflow |
| --- | --- | --- |
| Source access | Files being formatted | Potentially the entire workspace |
| External data transfer | Usually unnecessary | Context may be sent to a model provider |
| Execution | Specific formatting operation | Shell commands, tests and other tools |
| Writes | Formatting changes | Code, configuration and dependencies |
| Integrations | Usually limited | MCP, GitHub, issue trackers and cloud APIs |
| Credentials | Usually unnecessary | May use accessible credentials |

This is a comparison of typical operating modes, not a claim that IDE extensions or local tools are intrinsically safe. Malicious conventional software can also acquire wide access.

Two dimensions deserve separate assessment:

- **Data exposure:** what the agent can read, transfer, retain or disclose (source code, customer records, logs, internal documents, secrets).
- **Execution authority:** what it can do (run commands, modify repositories, call APIs, change database contents, install dependencies, deploy software or delegate work).

A provider's no-training policy is relevant to the first dimension, but it is not equivalent to zero retention or permission to transmit every class of data. It says nothing about whether an agent can accidentally execute a dangerous database operation.

Local models can reduce external inference-related exposure but still need execution controls, dependency review and visibility into their own integrations.

## An approved product does not imply approved behavior

Suppose Claude Code is approved for development using a corporate account. The developer connects these resources:

| Resource | Illustrative decision |
| --- | --- |
| Local development repository | Approved |
| Official documentation MCP | Approved |
| Unreviewed external MCP server | Pending review |
| Production database | Unauthorized |

The agent itself remains an approved product, yet its unapproved integration or use case can fall outside organizational governance.

A product allowlist saying “Claude Code, Codex and GitHub Copilot are allowed” therefore leaves important questions unanswered:

- Which subscription, tenant, account and model provider may be used?
- Which repositories and data classifications can enter the agent's context?
- Are external MCP servers, skills, hooks and plugins allowed?
- What changes in a cloud execution environment?
- Can the agent use credentials, disable sandboxing or deploy?
- Are third-party inference proxies permitted?

The [Microsoft Zero Trust guidance on AI development tools](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/devsecops/DS_120) specifically recommends inventorying actual use, assessing license tiers, data practices and integrations, and provisioning approved tools through organizational arrangements. This is vendor guidance, not a universal mandatory standard.

## Inventory, approval catalog and enforcement

The [NIST AI Risk Management Framework 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf), published in January 2023, includes AI system inventory in GOVERN 1.6. Its [Govern Playbook](https://airc.nist.gov/airmf-resources/playbook/govern/) expands on ownership, scope, documentation and maintenance. These principles apply broadly to AI systems; adapting them to development tools is an engineering choice.

Three distinct artifacts help avoid confusing governance decisions with actual behavior.

| Artifact | Question it answers |
| --- | --- |
| Tool inventory | What tools and integrations are actually present or observed? |
| Approved tool catalog | Which usage profiles are authorized, and under what conditions? |
| Enforcement policy | How are those decisions implemented and verified? |

For example, Cursor installed on a developer's laptop may be recorded in the inventory while its use with private code is pending approval. Network and endpoint restrictions may implement the interim decision. Recording the installation does not approve it; adding a tool to a catalog does not prove that its restrictions are enforced.

These artifacts can be separate documents or views of a single registry. A small team does not need three independent systems.

### What is the unit of inventory?

A useful mental model is:

**Governed usage = tool + identity + data + permissions + use case**

This is a practical framework developed in the discussion, not a formal NIST definition or a mathematical risk formula.

Consider four uses of the same coding agent:

- Local refactoring with development code.
- Automated pull request review in CI.
- AWS infrastructure operations.
- Production database access.

They share a product name but have different identities, execution environments, data and blast radii. They may deserve separate approval records or distinct profiles under a single product record.

Group equivalent configurations to avoid registering every individual execution. Separate profiles when the provider, data handling, authority, ownership or risk materially changes.

### Example catalog

The following decisions are hypothetical, not vendor security ratings.

| Tool or integration | Status | Authorized scope |
| --- | --- | --- |
| Claude Code, corporate account | Approved | Development repositories |
| Codex, corporate account | Approved | Development repositories |
| Cursor, personal account | Prohibited | No private source code |
| Linear MCP | Restricted | Read-only issue access |
| GitHub review agent | Approved | PR review without merge permission |
| Production database MCP | Prohibited | No direct production access |
| New architecture plugin | Under review | Isolated test environment |

### A lightweight registry in version control

A Markdown table, YAML document or existing internal knowledge base is enough to start. For example, an illustrative `ai-tool-inventory.yaml`:

```yaml
tools:
  - id: claude-code
    status: approved
    owner: engineering-platform
    account_type: corporate
    allowed_use_cases:
      - code_generation
      - debugging
      - refactoring
      - test_generation
    allowed_data:
      - public_documentation
      - internal_source_code
      - synthetic_test_data
    prohibited_data:
      - production_customer_data
      - credentials
      - production_database_exports
    integrations:
      - github-read
      - linear-read
    restrictions:
      - no_production_access
      - no_autonomous_deployment
    review_interval: quarterly
```

This is organizational metadata, **not an executable Claude Code configuration**. It does not create permissions or prevent actions. The integration names are illustrative identifiers, not actual MCP server names.

Other useful fields as the inventory grows include subscription tier, provider and endpoint, execution environment, data retention and processing terms, evidence of security review, last review date, approved configuration reference, and a revocation procedure. Do not copy secret values into the inventory.

Quarterly review is an example cadence, consistent with the Microsoft guidance; changes in providers, permissions, terms or security incidents may require review sooner.

## Governance as part of the engineering harness

The inventory is a source of policy decisions. The agent harness translates those decisions into operational constraints.

1. Discover the tools actually in use.
2. Assess their usage profiles and approve, restrict or reject them.
3. Translate approval conditions into developer instructions and technical controls.
4. Execute agent work inside those constraints.
5. Collect appropriate evidence of compliance and revisit the inventory when usage changes.

This connects to steering architecture, agent harnesses, invariants, hooks, quality gates and human responsibility boundaries.

Example standing instruction in `AGENTS.md` or `CLAUDE.md`:

```markdown
## Organizational AI policy

Use only approved external tools and MCP servers.

Do not send source code, credentials or customer data
to unapproved external services.

Do not access production systems.

If a task requires a new integration or additional
permissions, stop and request human approval.
```

This helps the agent navigate organizational expectations, but it is not a security boundary. An instruction not to access production does not remove production credentials from the environment.

| Layer | Responsibility |
| --- | --- |
| Inventory and catalog | Document decisions, ownership and acceptable use |
| Agent instructions | Communicate rules and escalation behavior |
| Tool configuration | Expose only allowed capabilities |
| Sandbox, identity and access management | Limit what execution can actually reach or do |
| CI quality gates | Verify changes and protect integration or release |
| Audit and monitoring | Detect deviations and support investigation |

For example, a CI reviewer should run as a dedicated identity with only the permissions needed to read the changes and publish its findings. A passing AI review must not itself grant merge or deployment authority. Likewise, keeping production credentials outside development sessions is stronger than asking an agent not to use them.

### Product-specific controls

The [Claude Code settings documentation](https://code.claude.com/docs/en/settings), checked on 2026-12-09, describes organizational managed settings, user and project settings, and differences between local and cloud execution. It documents organization-delivered policies and how the applicable settings source can be inspected with `/status`. Device-delivered settings do not automatically reach every cloud session.

For Codex, consult the [configuration reference](https://developers.openai.com/codex/config-reference) and [administrative rollout guidance](https://developers.openai.com/codex/enterprise/admin-setup). These pages were inspected during the session, but exact Codex enforcement keys and plan-specific coverage were not established. Do not assume one product's managed settings syntax or precedence applies to another.

An example of a narrowly scoped integration is the [OpenAI documentation MCP server](https://developers.openai.com/learn/docs-mcp), documented as providing read-only developer documentation rather than executing model API calls. Even such an integration should be evaluated in its actual environment, including what search arguments or other data can leave the workspace.

A product's administrative controls do not automatically govern alternative clients, personal devices, direct provider API calls or unmanaged cloud runners. Test which controls apply to each execution surface before relying on them.

## Discovering Shadow AI without equating visibility with control

Microsoft's guidance suggests combining developer surveys with endpoint and network telemetry. These sources complement one another:

| Discovery method | What it can reveal | Limitation |
| --- | --- | --- |
| Developer self-reporting | Use cases, motivations and locally installed integrations | May be incomplete |
| Endpoint inventory | Installed IDE extensions, CLI tools and applications | Presence does not establish actual usage |
| Proxy or SaaS telemetry | External service connections | May not identify tenant, content or local activity |
| Repository and CI configuration review | Shared workflows, plugins, MCP declarations and automation identities | Misses personal configuration and unmanaged devices |
| Provider administration | Managed accounts and available activity records | Does not reveal all alternative providers or clients |

Discovery should use authorized, proportionate monitoring. An inventory should record enough information to make decisions, not automatically retain the full content of every developer prompt. Monitoring itself creates sensitive records that need appropriate access and retention.

The important distinction is between observed use, declared use and approved use. Differences are a starting point for investigation rather than automatic proof of wrongdoing.

## Risk-based governance and organizational adoption

A complete ban may be easy to describe, but it can create incentives to conceal useful experiments. Unrestricted adoption makes it difficult to control data and execution risk. A single mandated product reduces operational complexity but might not satisfy every use case.

A practical compromise is to make governance proportional to risk.

| Usage | Illustrative governance approach |
| --- | --- |
| Public code and synthetic data in an isolated environment | Lightweight experimentation rules |
| Private source code in a managed development account | Pre-approved provider and usage profile |
| New integrations with internal systems | Review data flows, permissions and provenance |
| Production access or sensitive customer data | Separate explicit authorization and stronger technical controls |

These are recommended categories, not an externally validated scoring model. The same use case may have very different risk depending on the organization.

A new-tool request can be brief: what problem does it solve, why are current approved tools insufficient, what data does it need, what privileges does it require, who owns it, and how can it be disabled? A human accepts the residual risk and sets the conditions. An agent can help gather documentation, compare the proposed configuration against policy and draft findings, but should not approve its own expanded authority.

When an approval expires or a tool is retired, revoke unnecessary accounts, service credentials and integrations, and deal with retained data according to policy. GOVERN 1.7 in the NIST framework provides the broader lifecycle rationale.

### How granular should the inventory be?

The discussion ended with an illustrative boundary case: a developer installs an open-source architecture-review skill consisting only of Markdown instructions.

It is not automatically equivalent to a new executable plugin. However, instructions can influence an agent that already has powerful tools. A skill might request external transfers, inappropriate shell actions or changes outside the task's scope. Its lack of executable code is therefore not sufficient proof of low risk.

A proportionate recommendation is to govern the provenance and distribution of shared skills, review substantive changes through the normal repository process, and escalate external or high-impact artifacts when they alter the effective trust boundary. A separately approved entry for every harmless internal Markdown edit would usually add little value. An external skill with broad influence over sensitive workflows is a stronger candidate for individual review.

This is a reasoned extension of the session's risk model, not an experimentally tested conclusion or a specific NIST requirement.

## Common failure modes and a small-team starting point

- **Brand-only allowlists:** approve the product but ignore identity, integration and execution context.
- **Stale inventory:** record purchase decisions once but never observe changes in actual usage.
- **Prompt-only security:** communicate rules without enforcing them where consequences are serious.
- **Trusting subscription labels:** assume a corporate account automatically settles data retention, permitted data and authority.
- **Over-inventorying:** require a security committee for every low-risk prompt or internal skill edit.
- **Under-inventorying:** treat CI agents, MCP servers and cloud runners as mere features of an approved client.
- **Punitive discovery:** make engineers reluctant to disclose experiments, reducing the visibility governance was intended to improve.
- **False assurance:** treat logs, certifications or a green CI check as evidence that all possible access paths are governed.

For a small engineering team, start with a short inventory, clear approved usage profiles, a named owner and a simple way to propose new tools. Reuse existing Git review, identity management and CI controls rather than introducing a dedicated governance platform prematurely.

An optional practical exercise is to inventory one local coding agent and one CI review workflow using sanitized metadata. Compare actual identities, enabled integrations and accessible resources against the proposed approval conditions. Verify restrictions using harmless synthetic data and nonproduction resources, and note the gaps. No proprietary code or production access is necessary.

The test of a useful inventory is whether it supports a real decision: can the team identify the owner, permitted usage, actual access, evidence of enforcement and revocation path when a tool changes or a vulnerability is disclosed?

## Key takeaways

- Shadow AI is an organizational governance gap, not a product category.
- Discover actual usage separately from approving intended usage.
- Govern usage profiles, not just tool names.
- Assess both information exposure and execution authority.
- Treat instructions as steering, not as hard security boundaries.
- Make the approved route practical enough that engineers can adopt new capabilities without hiding their work.
- Match the level of review and control to the actual risk.

## Sources / Further reading

Sources inspected during the learning session on 2026-12-09:

- NIST, [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf), January 2023. See GOVERN 1.5–1.7 and GOVERN 2.
- NIST, [AI RMF Playbook — Govern](https://airc.nist.gov/airmf-resources/playbook/govern/). See GOVERN 1.6 for inventory scope, maintenance and ownership.
- Microsoft, [Establish AI development tool governance and allowlisting](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/devsecops/DS_120). Vendor implementation guidance for development-tool governance.
- Netskope Threat Labs, [Netskope AI Report: 2026](https://threatlabs.netskope.com/reports/2026/netskope-ai-report-2026). Observational account and agent adoption data, with the limitations described above.
- Verizon, [2026 Data Breach Investigations Report](https://www.verizon.com/business/resources/T20b/reports/2026-dbir-data-breach-investigations-report.pdf), 2026. Key findings concerning noncorporate GenAI accounts.
- Anthropic, [Claude Code — Settings files and precedence](https://code.claude.com/docs/en/settings). Managed settings and local/cloud scope distinctions.
- OpenAI, [Configuration Reference](https://developers.openai.com/codex/config-reference), [Admin rollout guide](https://developers.openai.com/codex/enterprise/admin-setup), and [Docs MCP](https://developers.openai.com/learn/docs-mcp). Configuration and integration references; verify the installed version and deployment surface before implementing a policy.

The scenarios, registry and policy snippets are illustrative; no live enforcement experiment was conducted. Detailed product-specific enforcement configurations and a formal risk-scoring methodology were not explored in the session.
