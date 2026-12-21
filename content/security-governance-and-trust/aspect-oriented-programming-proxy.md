---
title: "Aspect-Oriented Programming Proxy"
tags:
  - ai-engineering
  - multi-agent
  - aop
  - agent-harness
  - guardrails
  - governance
last_verified: 2026-12-09
---

# Aspect-Oriented Programming Proxy

[Learning roadmap](../../ROADMAP.md)

An aspect-oriented programming (AOP) proxy is an intermediary that applies cross-cutting behavior to selected operations without requiring the caller or the underlying implementation to manage that behavior themselves.

In AI-assisted software engineering, the same architectural idea can be applied to agent execution: intercept an agent's proposed actions, apply shared policies, execute permitted operations, and capture their outcomes. This matters because coordinating several agents requires more than giving each of them good instructions. Some rules need to be enforced independently of the model's decisions.

Imagine five coding agents working on a Symfony API, a TypeScript SDK, a Nuxt application, a shared component library, and code review. Each has a different task, but all may need scope checks, audit logging, resource limits, approval rules, and verification requirements. Rather than implementing these concerns separately inside every agent, we can place them in a shared execution layer.

**Scope of the terminology:** This note uses established AOP concepts and documented agent interception mechanisms. Applying AOP terminology to an agent runtime is an architectural analogy, not a standardized agent framework.

## The original problem: cross-cutting concerns

AOP predates AI agents. In their [1997 paper on aspect-oriented programming](https://homepages.cwi.nl/~storm/teaching/reader/KiczalesEtAl97.pdf), Gregor Kiczales and colleagues described how important design concerns can cut across many components, making their implementations scattered and tangled.

Consider three backend services: UserService, ContentService, and NotificationService. Each has its own business logic, yet all might need logging, authorization, and metrics.

Without separation, each service must explicitly implement or invoke these concerns. With separation, we can implement the common behavior once and attach it to the relevant operations.

This reduces duplication and the chance that one component forgets a required check. It also makes policy changes easier to propagate. However, centralization does not automatically make the rules correct or ensure that every relevant operation is covered.

## What the proxy actually does

AOP is a way of organizing cross-cutting behavior. A proxy is one mechanism for applying it.

Instead of invoking a target directly, a caller invokes an intermediary. The intermediary may validate arguments, check permissions, record timing, call the target, inspect the result, handle exceptions, or reject the operation without invoking the target at all.

A useful mental model is an ordinary Symfony service decorator:

```php
#[AsDecorator(decorates: ContentServiceInterface::class)]
final class AuditedContentService implements ContentServiceInterface
{
    public function __construct(
        private ContentServiceInterface $inner,
        private AuditLogger $audit,
    ) {}

    public function publish(Content $content): void
    {
        $this->inner->publish($content);

        $this->audit->record('content.published');
    }
}
```

Assume that the interface and original implementation are registered appropriately in the container. This is an illustrative fragment, not a complete application or an executed test.

The original service can focus on publishing content. Callers need not explicitly invoke the audit logger. Symfony's container provides the decorated service while retaining the original as an inner service. See [Symfony Service Decoration](https://symfony.com/doc/current/service_container/decoration.html).

Service decoration is not itself a full AOP framework. It demonstrates the same separation of concerns using an explicit wrapper. AOP systems may select many operations declaratively and apply aspects across otherwise unrelated types.

Also, this simple decorator records successful returns only. It does not record failed attempts, and an audit failure after publication does not undo publication. Reliable business auditing may require a different design. The example illustrates interception, not transactional audit guarantees.

### Essential terminology

The following terms are established in classical AOP; the agent examples are analogous applications. See [Spring Framework 7.0 — AOP Concepts](https://docs.spring.io/spring-framework/reference/7.0/core/aop/introduction-defn.html).

| Term | Classical meaning | Agent-system analogy |
|---|---|---|
| Aspect | A modular cross-cutting concern | Audit logging |
| Join point | A point in execution where additional behavior can apply | A tool invocation |
| Pointcut | A predicate selecting relevant join points | All file-writing operations |
| Advice | Behavior applied at a selected point | Checking the allowed write scope |
| Proxy | An intermediary applying the aspects | A tool execution wrapper |
| Weaving | Connecting aspects to the execution structure | Connecting interceptors to the runtime |

Advice can run before execution, after successful execution, after an exception, or regardless of how the operation ends. Around advice wraps the operation and can choose whether to invoke it at all.

AOP need not use proxies. Compile-time and load-time weaving are other mechanisms. What distinguishes full AOP from ordinary interception is the explicit ability to select execution points and associate separately defined behavior with them.

## Applying the idea to coding agents

Consider an illustrative monorepo:

```text
packages/
  frontend/
  ui-components/
  sdk/
  backend/
```

A frontend agent is asked to implement a Content Library page. Its instructions might say:

```markdown
- Modify only packages/frontend/.
- Read neighboring packages as needed to understand existing contracts.
- Do not modify the SDK.
- Do not install dependencies without approval.
- Run relevant tests before completing the task.
- If the SDK lacks a required capability, report the contract gap.
```

These instructions belong in an appropriate project or task context, such as AGENTS.md or a task specification. They help the agent plan correctly, but their enforcement depends on agent behavior. A model may misunderstand a boundary, forget it during a long session, or decide that changing the SDK is necessary.

Now suppose tool calls pass through a shared execution layer. Before a write is performed, the layer checks the agent's assigned scope. If the operation is not allowed, it returns an informative rejection. The agent can reconsider its approach or request an exception.

| Proposed action | Illustrative decision | Reason |
|---|---|---|
| Write packages/frontend/pages/library.vue | Allow | Within the assigned write scope |
| Write packages/sdk/client.ts | Deny | Outside the frontend agent's scope |
| Read packages/sdk/client.ts | Allow | Reading the existing contract is permitted |
| Install a new dependency | Require approval | Changes shared dependencies or lockfiles |

The decision table is an illustrative policy, not the result of a running agent experiment.

The distinction is fundamental:

- Instructions steer the agent toward the right decision.
- Interception checks whether the proposed operation is permitted at execution time.
- Actual isolation limits what can happen even if a check is bypassed.

All three can be useful together. A rejection should be understandable: for instance, explain that the SDK is protected and that the agent must report the missing API capability rather than attempt alternative ways to modify it.

## Execution mechanism and interceptor chains

In a custom agent runtime, a simple execution wrapper might look like this:

```typescript
async function executeTool(call: ToolCall, ctx: AgentContext) {
    policy.assertAllowed(call, ctx);

    audit.started(call, ctx);

    try {
        const result = await tools.execute(call);
        audit.succeeded(call, ctx);
        return result;
    } catch (error) {
        audit.failed(call, ctx, error);
        throw error;
    }
}
```

This pseudocode assumes existing policy, audit, and tool execution services. It is not a production-ready security implementation.

The main operation is tool execution. Policy checks, auditing, and error handling are additional concerns. As their number grows, an interceptor chain can keep responsibilities separate, much like an HTTP middleware pipeline.

For example, an outer audit interceptor records an attempt, an authorization interceptor checks its scope, a budget interceptor checks available resources, and the final executor runs the tool. As execution unwinds, the interceptors can observe the outcome.

Ordering matters. The example above checks policy before starting the audit, so denied requests will not be recorded by those audit calls. If recording denied attempts is a requirement, the audit layer should surround the policy evaluation and distinguish policy denials from execution failures. Auditing should also avoid storing secrets or unnecessary tool arguments.

Similarly, if a tool has already performed an irreversible side effect, reporting a later validation or logging failure does not reverse that effect. Automatic retries must account for idempotency.

A good design makes the ordering, failure behavior, applicable operations, and ownership of each interceptor explicit.

## Existing implementations: hooks and gateways

You do not need to develop a custom runtime to begin using this approach.

Lifecycle hooks allow behavior to be attached to particular execution events. They are AOP-like interception mechanisms: an event is a potential interception point, a matcher selects relevant events, and the hook handler provides additional behavior. They are not necessarily full proxies or implementations of classical AOP.

### Claude Code

The [Claude Code hooks reference](https://code.claude.com/docs/en/hooks), inspected December 9, 2026, documents events including:

| Hook | Possible purpose |
|---|---|
| PreToolUse | Inspect and potentially reject a supported tool call before execution |
| PostToolUse | Inspect outcomes, record activity, or run checks |
| SubagentStop | Check subagent results at the relevant lifecycle boundary |
| TaskCompleted | Check completion criteria when a task is marked complete |

PreToolUse receives structured information such as the tool name and parameters. Its decision mechanism can control supported calls. The documentation identifies coverage limitations: for example, certain injected shell commands require a separate event, and files inserted into the prompt without a tool call do not trigger a Read hook.

A hook on file-writing tools is not equivalent to a filesystem permission. A shell command may perform the same write through a different route.

### Codex

The [official Codex hooks documentation](https://developers.openai.com/codex/hooks), inspected on the same date, describes PreToolUse and PostToolUse coverage for shell commands, apply_patch, MCP tools, and many local function tools. Hosted tools and some specialized paths are excluded, and input sent to an existing unified-exec session does not repeat the original PreToolUse check.

Earlier OpenAI [migration guidance](https://github.com/openai/skills/blob/main/skills/.curated/migrate-to-codex/references/differences.md) describes narrower hook coverage. This is a reminder that capabilities change and documentation may describe different generations of the runtime. Do not assume that the current documented behavior is available in every installed Codex release.

Check the installed version and verify actual event coverage before relying on hooks for a specific operation. The session did not execute either product's hooks or verify a particular local version.

### Other implementation options

A shared tool dispatcher or gateway can apply policy to requests made by several agent runtimes. An MCP gateway could be one such intermediary for MCP operations, provided agents actually use that intermediary and cannot bypass its intended restrictions.

A model API proxy is a different interception point: it sees model requests and responses, but it does not automatically control local filesystem changes, shell commands, or direct service access.

Prefer the narrowest mechanism that provides the coverage you need. A custom gateway introduces maintenance, operational dependencies, and a new trust boundary. It is useful when existing runtimes cannot express or share the required policies, not simply because the team has several agents.

## The proxy bypass problem

A well-known limitation of proxy-based AOP is that the proxy can intercept only calls that reach it. In Spring, for example, a method invoking another method on itself can bypass proxy-based advice. Compile-time or load-time weaving does not have that particular self-invocation limitation. See [Spring Framework — Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html).

The analogous agent problem is more important than the choice of terminology.

Suppose a hook blocks writes to packages/sdk/ through the Write tool. An agent still has a shell tool that can run a program which writes to the same directory. The operation has been restricted at one interface, not at the resource boundary.

Even matching shell commands is not necessarily sufficient: a command can launch another process, invoke a script, or perform indirect writes. Broad command-string checks are often fragile. Filesystem isolation and access permissions should provide the underlying security boundary where preventing writes is essential.

Other important failure modes include:

- A policy file that the controlled agent can modify.
- Missing tool coverage or newly introduced tools.
- An interceptor timing out and allowing an operation by default.
- Policy decisions using an agent's self-reported identity rather than trusted runtime context.
- Competing interceptors with inconsistent decisions.
- Path checks that do not account for aliases, symlinks, or normalization.
- Audit data containing sensitive information.
- A shared policy defect affecting every agent.
- Overly strict rules that prevent legitimate work and create excessive escalation.

For hard restrictions, design the system so that a failure does not silently grant additional access. For advisory or observational checks, the appropriate behavior may be different. Decide explicitly, test both successful and denied paths, and verify the actual effects of operations.

## How this relates to other engineering controls

These concepts are complementary rather than competing patterns.

| Mechanism | Main question |
|---|---|
| AGENTS.md / task instructions | What should the agent do? |
| Lifecycle hook | At which runtime event can additional behavior execute? |
| AOP-style proxy / interceptor chain | How can cross-cutting behavior be organized and applied consistently? |
| Policy engine | Given this identity, action, resource and context, is the operation allowed? |
| Sandbox / permissions | What can the process actually access or change? |
| CI quality gate | Does the resulting change meet acceptance requirements? |
| Human approval | Who can authorize an exception or accept residual risk? |

A hook is a concrete extension mechanism. AOP is an organizing principle. Guardrails are controls intended to limit undesirable behavior. A quality gate generally evaluates evidence at a transition such as task completion or merge.

For instance, a frontend write restriction may be checked before execution, enforced by the filesystem, and checked again against the final Git diff in CI. The same invariant receives complementary protections at different stages.

A green hook or a passing policy check is not evidence that the generated code is correct. It only provides evidence about the particular condition checked, within the coverage of the mechanism.

## Why this matters when scaling agent teams

The key pressure is not simply agent count. It is the number of repeated cross-cutting requirements, multiplied by the number of execution paths and roles that need to respect them.

Consider a shared policy for development agents:

| Role | Write scope | Additional concern |
|---|---|---|
| Backend | Symfony API | Database schema changes require review |
| SDK | SDK package | API compatibility |
| Frontend | Nuxt application | Existing SDK contracts |
| UI | Shared components | Design system contracts |
| Reviewer | None | Read-only access |

Rather than constructing separate enforcement implementations for all five roles, a common policy engine can evaluate trusted role and task context against different rules.

Adding another role can then mean assigning a scope and choosing applicable policies instead of building another execution system. Centralization also makes it easier to correlate events, investigate rejected operations, and version shared rules.

The disadvantage is that a central control component becomes a shared dependency. A faulty policy or runtime integration can increase the blast radius of mistakes. Keep policies narrow, test changes independently, and avoid giving the policy-controlled agent unrestricted authority over its own enforcement configuration.

This relates directly to [Quality gates and blast-radius control](../verification-and-delivery/quality-gates-and-blast-radius-control.md), [Architectural tests](../verification-and-delivery/architectural-tests.md), and [Human-in-the-loop responsibility boundaries](../human-ai-collaboration/human-in-the-loop-responsibility-boundaries.md).

### Human and agent responsibilities

Humans establish the intended rules, the acceptable level of risk, approval requirements, exception authority, and failure behavior.

Agents can implement the policy checks, propose improvements, create positive and negative tests, inspect logs, and investigate unexpected denials. But an agent should not silently redefine its own permissions when a task becomes inconvenient.

For example, if the frontend agent discovers a missing SDK method, the appropriate outcome may be a new SDK task or a scoped exception approved by an authorized person. The proxy should not resolve that product or architectural decision implicitly.

## When to adopt the pattern

A useful progression for a small engineering team is:

1. Start with clear task instructions and repository invariants.
2. Isolate work areas and configure appropriately narrow permissions.
3. Add a few deterministic hooks for recurring checks that benefit from early feedback.
4. Verify the resulting changes in CI.
5. Introduce a reusable policy engine or gateway if policies become duplicated across agents, tools, or execution environments.

This is an engineering recommendation, not an experimentally established maturity threshold.

Use a dedicated execution layer when the same rules must be applied consistently across many actions, when early denial materially reduces risk or rework, or when auditability requires a shared interface.

Do not build a universal AOP proxy just to enforce a naming convention or a rule that a simple linter can check reliably. Nor should a proxy substitute for tests, code review, least-privilege access, or architecture decisions.

An optional small experiment would be to select one low-risk repository rule, implement a hook in the installed agent version, and test permitted and forbidden operations through each available write path. Compare actual file changes with reported decisions. This is a proposed experiment, not one executed during the learning session.

The main lesson is that an AOP-style proxy does not make an agent smarter. It moves some responsibility for applying formalized rules from probabilistic model behavior into a programmatically controlled execution layer. Its value depends on correct policies, complete enough interception coverage, independent resource protection, and meaningful verification.

## Sources / Further reading

The following sources were inspected during the session. Current documentation was checked on December 9, 2026.

- Gregor Kiczales et al., [Aspect-Oriented Programming](https://homepages.cwi.nl/~storm/teaching/reader/KiczalesEtAl97.pdf), ECOOP 1997 — original motivation and cross-cutting concerns.
- Gregor Kiczales and Erik Hilsdale, [Aspect-oriented programming](https://doi.org/10.1145/503209.503260), September 2001 — overview of separation of cross-cutting concerns.
- [Spring Framework 7.0 — AOP Concepts](https://docs.spring.io/spring-framework/reference/7.0/core/aop/introduction-defn.html) — terminology, advice and weaving.
- [Spring Framework — Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html) — proxy types and self-invocation limitations.
- [Symfony — Service Decoration](https://symfony.com/doc/current/service_container/decoration.html) — explicit wrapping of existing services.
- [Claude Code — Hooks reference](https://code.claude.com/docs/en/hooks) — lifecycle events, matching, decision control and exceptions.
- [Codex — Hooks](https://developers.openai.com/codex/hooks) — current hook coverage and limitations.
- [OpenAI Skills — migration differences](https://github.com/openai/skills/blob/main/skills/.curated/migrate-to-codex/references/differences.md) — earlier, narrower Codex hook coverage; consult current runtime documentation rather than treating this as definitive.

The classical AOP mechanism and documented hook capabilities are supported by these sources. The team architecture, policies, and code examples above are illustrative engineering applications. No proprietary codebase or executed benchmark was used to establish them.
