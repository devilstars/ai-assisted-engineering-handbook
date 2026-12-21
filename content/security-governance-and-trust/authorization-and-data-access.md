---
title: "Authorization and Data Access"
tags:
  - ai-engineering
  - authorization
  - data-access
  - security
  - multi-tenancy
---

# Authorization and Data Access

[Learning roadmap](../../ROADMAP.md)

Authorization determines who is allowed to perform which actions on which resources, and under what conditions. Data access is how those restrictions are enforced when retrieving, modifying or transmitting data.

This matters in AI-assisted software engineering because a coding agent can implement a working API, SDK, frontend and test suite without preserving the application's security boundaries. Functional correctness does not imply authorization correctness. An endpoint can return exactly the expected data for an authorized user while also returning another organization's private data to an unauthorized user.

## A working feature can still be insecure

Consider an illustrative multi-tenant Content Library module. Organization A owns items 101 and 102; organization B owns items 201 and 202. Alice is an editor in A and Bob is an editor in B.

Suppose we ask Codex or Claude Code to implement item retrieval and editing, integrate the endpoints into Nuxt, and write functional tests. The agent implements `GET /api/library/items/{id}`, `PATCH /api/library/items/{id}`, SDK methods, an editing page and validation. All the tests pass.

But Alice can send `GET /api/library/items/201` and receive `200 OK` with organization B's data. The API correctly identifies Alice and may even verify that she is an editor. It never checks whether she may access that particular item.

OWASP calls this [Broken Object Level Authorization (BOLA)](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) in its 2023 API Security Top 10. Replacing numeric IDs with UUIDs does not fix the missing authorization check: unpredictable identifiers are not permissions.

The lesson is that requirements must describe both what the application should do and what it must prevent. These examples are illustrative, not results of an executed security experiment.

## The mental model: identity, permission and data scope

| Concept | Question | Example |
|---|---|---|
| Authentication | Who is making the request? | Alice, user 42 |
| Authorization | What is this subject allowed to do? | Edit items belonging to organizations where Alice is an active editor |
| Data access | Which records and fields can actually be retrieved or modified? | Items within Alice's authorized organization scope |

Authentication is necessary for many private operations, but it does not establish permission to access every resource. Similarly, a role such as `ROLE_EDITOR` does not necessarily grant permission to edit every `LibraryItem`.

A useful mental model is:

```ts
authorize(subject, action, resource, context): boolean
```

- **Subject:** a user, service account or other actor.
- **Action:** read, create, edit, delete, export or another business operation.
- **Resource:** the object or collection being accessed.
- **Context:** relevant conditions such as active organization membership or resource state.

For example, Alice requests permission to edit item 201 while acting within organization A. The policy should deny this operation because she lacks the required membership in the item's organization.

This is a conceptual interface, not a required software abstraction. Symfony Voters, application policies and dedicated authorization engines can all express such decisions. The subject/action/resource/context model is closely related to the attribute-based approach described in [NIST SP 800-162](https://csrc.nist.gov/pubs/sp/800/162/upd2/final).

## Policy and enforcement are different things

A policy states the business rule:

> An editor may edit a library item if they have an active editor membership in the organization that owns the item.

Enforcement is the mechanism that makes this rule hold. The same policy can be implemented using a Voter, an application service, a scoped query or a combination of these mechanisms. The policy itself does not depend on Symfony, Doctrine or Nuxt.

### Role checks

Consider a controller that checks a role and loads an item:

```php
$this->denyAccessUnlessGranted('ROLE_EDITOR');
$item = $repository->find($id);
```

This checks access to a category of operations, but it does not establish permission to access the specific item. It is insufficient for the policy above unless another trusted mechanism already enforces the missing constraints.

### Object-level authorization

A controller can instead pass the resource to an authorization check:

```php
$item = $repository->find($id);

if (!$item) {
    throw $this->createNotFoundException();
}

$this->denyAccessUnlessGranted('EDIT', $item);
```

A Voter could delegate the relevant membership check to a service:

```php
return $membershipService->hasRole(
    $user,
    $item->getOrganization(),
    'EDITOR'
);
```

These are illustrative snippets, not complete implementations. The membership service must enforce active membership and the intended role hierarchy; for example, administrators may also be allowed to edit. The Voter must receive the authenticated subject and evaluate the actual policy.

[Symfony Voters](https://symfony.com/doc/current/security/voters.html) provide a mechanism for reusable object-level authorization decisions.

Loading an object before checking permissions is not inherently a security violation, provided unauthorized data is never exposed and no forbidden side effects occur. However, error behavior may disclose that an object exists. Decide whether to return a forbidden response or conceal inaccessible resources with a not-found response, according to the application's security policy.

### Scoped data access

Another approach is to restrict the query itself:

```php
$item = $repository->findOneBy([
    'id' => $id,
    'organization' => $authorizedOrganization,
]);
```

Here, `$authorizedOrganization` is an organization that the backend has already established the subject is allowed to access. It must not simply be an unvalidated organization ID supplied by the client.

The repository cannot return an item from a different organization through this query. But the scope does not necessarily grant permission to edit: a viewer and an editor may have access to the same organization while having different action permissions.

| Mechanism | What it establishes |
|---|---|
| Role check | Access to a type of operation |
| Object-level check | Permission to perform an action on a particular resource |
| Scoped query | Which records can be retrieved through that query |

These mechanisms are complementary. Use the combination needed to enforce the actual policy rather than mechanically adding every mechanism everywhere.

## Collections, search and other data access paths

Protecting an individual endpoint does not automatically protect its collection endpoint. Suppose the agent adds a Voter to `GET /api/library/items/{id}` but implements `GET /api/library/items?page=1` using:

```php
$repository->findAll();
```

The collection may expose every organization's items. Filtering the results in PHP after retrieval is often a poor solution: it can produce incorrect pagination, misleading total counts, unnecessary processing and additional opportunities for disclosure.

For a collection restricted to one authorized organization, the query might instead be:

```sql
SELECT *
FROM library_items
WHERE organization_id = :authorizedOrganizationId
ORDER BY created_at DESC
LIMIT 20;
```

Real applications may need a scope covering several authorized organizations or more complex visibility conditions. The key principle is that pagination and counts should operate on the authorized dataset, not the unrestricted dataset.

[API Platform security documentation](https://api-platform.com/docs/symfony/security/) describes filtering collections at the state-provider level, including Doctrine query extensions where applicable.

Think about resources rather than only the endpoint currently being implemented. The same item might be accessible through individual retrieval, collection retrieval, search, CSV exports, downloads, integrations and background jobs. Each path needs the relevant access constraints. This does not mean every path must call one physical authorization service; it means that the security guarantees must remain consistent across entry points.

For example, a worker generating an export needs an explicitly defined authorization context. A background job does not become authorized merely because it runs inside trusted infrastructure. Whether to evaluate permissions at submission, execution, or both depends on the business requirements, including how permission revocation should affect pending jobs.

## Where authorization belongs in a full-stack application

| Layer | Responsibility |
|---|---|
| Nuxt UI | Present available actions and hide or disable unavailable controls for usability |
| Shared SDK | Provide a convenient, consistent client interface to the API |
| Backend API | Enforce access rules at the trusted boundary |
| Application service | Protect shared business operations when multiple entry points can invoke them |
| Repository / state provider | Restrict the retrieved dataset to the permitted scope |
| Database | Provide additional isolation where the architecture calls for it |

A frontend might hide the Edit button:

```vue
<UButton v-if="permissions.canEdit" @click="editItem">
  Edit
</UButton>
```

This is good UX, not a security boundary. A user can bypass both Nuxt and the SDK and invoke the API directly. Shared client components should reflect permissions but cannot be responsible for enforcing backend authorization.

Similarly, putting a check in a controller is sufficient only if every relevant invocation crosses that protected boundary. If another controller or worker calls the same application operation directly, consider enforcing the invariant closer to the shared operation. Avoid duplicating the same policy independently at several layers, since the implementations can drift.

### Database-level isolation

PostgreSQL supports [Row-Level Security (RLS)](https://www.postgresql.org/docs/current/ddl-rowsecurity.html), which can restrict access to table rows using database policies. It can provide an additional layer of isolation, but it does not remove the need to design application-level business permissions. Database owners, superusers and roles with bypass privileges require particular attention.

A conventional Symfony application does not automatically need RLS or a separate authorization engine. Start with the simplest mechanism that reliably protects every relevant entry point. Consider stronger or more centralized mechanisms when the number of independent access paths, complexity of relationships or isolation requirements makes local enforcement difficult to maintain.

## Make authorization requirements explicit for coding agents

Human engineers often know unwritten project rules: for example, an organization administrator is not a platform-wide administrator. An agent implementing an isolated task in a monorepo may not know them. It may infer the wrong scope from existing code or implement a plausible but incorrect policy.

A vague task illustrates the problem:

> Implement CRUD operations for library items. Only authorized users should have access. Add tests.

“Authorized users” is not a usable business definition. It delegates decisions about ownership, roles, tenant scope and permitted operations that the engineer or product owner should make.

A better instruction is:

```text
Implement CRUD operations for library items.

Authorization requirements:
- Users can only access items belonging to organizations in which
  they have an active membership.
- Viewers can read items but cannot modify them.
- Editors can create and update items within their organization.
- Organization administrators can additionally delete items.
- Collection queries, search and individual item endpoints must
  enforce organization isolation.
- Clients must not be able to change an item's organization through
  an update request.

Reuse existing authorization and data-scoping mechanisms. Do not
introduce a parallel permission system.

Add integration tests covering allowed operations, cross-organization
access and insufficient permissions. Report unresolved authorization
decisions instead of making assumptions.
```

For creation, the backend must establish the authorized destination organization before persisting the item. For modification, protecting the item itself is not enough if the client can change ownership or another security-sensitive field in the payload.

This specification describes required behavior rather than dictating class names, file paths or implementation details. The agent can inspect the codebase, discover existing Voters and query scopes, and choose an appropriate implementation. The human retains responsibility for deciding the policy.

In a monorepo, give the agent enough context to inspect the API, shared SDK and frontend where relevant. A frontend-only change should not be mistaken for enforcement of a new security policy.

## Use an authorization matrix to define and verify behavior

An authorization matrix makes expected permissions explicit and reviewable before implementation. For the illustrative Content Library policy:

| Subject relative to the target organization | Read | Create | Edit | Delete |
|---|---|---|---|---|
| Active viewer | Allow | Deny | Deny | Deny |
| Active editor | Allow | Allow | Allow | Deny |
| Active administrator | Allow | Allow | Allow | Allow |
| Administrator of another organization only | Deny | Deny | Deny | Deny |
| Inactive member | Deny | Deny | Deny | Deny |
| Anonymous user | Deny | Deny | Deny | Deny |

For Create, the target is the destination organization rather than an existing item. This matrix is a proposed business policy for the example, not a universal permission hierarchy.

The matrix can live in a functional specification and serve as an independent source of truth for parameterized integration tests. It is especially useful when several agents work on backend, SDK and frontend changes.

Positive tests show that permitted functionality works. Negative tests establish that prohibited functionality is rejected. Useful cases include:

- A viewer cannot edit or delete an item in their own organization.
- An administrator of organization B cannot access items in organization A without a separate qualifying membership there.
- An inactive member cannot access private items.
- A collection, search result, pagination count or export does not reveal unauthorized items.
- An update request cannot move an item into another organization by changing its ownership field.

For rejected writes, verify that the persisted state remains unchanged, not only that the response contains an error. For rejected reads, verify that unauthorized data is absent from the response.

A passing test suite is not independent evidence of business correctness if the same agent invented the policy, implemented it and wrote tests that merely confirm its assumptions. Review the policy first, then evaluate the implementation and tests against it. A second agent can help audit the diff and identify omitted access paths, but it should use the approved specification rather than invent a new policy.

The [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) supports least privilege, deny by default, checking permissions on requests and testing authorization logic.

## Application authorization versus agent authorization

There are two independent security boundaries in AI-assisted engineering.

| Application authorization | Agent authorization |
|---|---|
| What users and services may do in the application | What the coding agent may do in the development environment |
| API permissions and business policies | Shell, filesystem and network permissions |
| Organization isolation and data visibility | Database credentials and MCP tool access |

An agent writing tenant-isolation tests may need access to a local test database. It does not follow that it needs access to production data.

A repository instruction file, such as `AGENTS.md`, can communicate rules:

```markdown
- Never access production databases.
- Use synthetic fixtures for authorization tests.
- Do not include credentials or personal data in logs.
```

These are behavioral instructions, not technical enforcement. An agent with production credentials and unrestricted network access may still have the technical ability to violate them. Real boundaries are established through scoped credentials, IAM, network policies, sandboxing and tool permissions.

[Codex sandboxing documentation](https://learn.chatgpt.com/docs/sandboxing?surface=cli) and [Claude Code permissions documentation](https://code.claude.com/docs/en/permissions) describe product-specific controls. Conceptually, approval to execute an action and the technical capability to access a resource are distinct. Exact settings vary by product and environment; consult the relevant current documentation before configuring them.

The transferable lesson is to provide only the access required for the task and treat agent instructions as a complement to, not a replacement for, enforced permissions.

## Practical engineering decisions

Use deny by default: access must be explicitly justified. Apply least privilege to both application subjects and coding agents. Keep business policies clear, enforce them at trusted boundaries, and scope data retrieval before pagination or aggregation where appropriate.

When implementing or reviewing a feature with an agent, ask three questions: What is the expected permission for this subject and resource? Which entry points and queries can access the data? What evidence establishes that forbidden operations fail without leaking data or changing state?

A simple role check may be enough for a genuinely global operation with no resource-specific restrictions. Object-level policies and scoped queries become important when permissions depend on ownership, organization membership or other resource relationships. Do not introduce a complex policy engine simply because an agent can generate one.

## Scope and further study

The learning session covered the authorization mental model, object-level checks, scoped data access, multi-tenant isolation, trusted boundaries, explicit agent specifications, negative tests and the distinction between application and agent permissions.

RBAC (role-based access control), ABAC (attribute-based access control), ReBAC (relationship-based access control), advanced multi-tenant architecture, detailed RLS design and product-specific agent permission configuration were identified as follow-up topics, not studied in depth. This note does not present them as completed lessons.

## Sources / Further reading

The following sources were referenced in the learning discussion. Stable documentation links are used where possible rather than asserting specific evolving product versions. The original discussion reported source inspection on 30 November 2026, but the underlying retrieval results are not available in the retained conversation, so that verification date cannot be independently established here.

- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — authorization principles and verification guidance; living documentation.
- [OWASP API1:2023 — Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — 2023 API Security Top 10.
- [NIST SP 800-162 — Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — originally published in 2014, updated in 2019.
- [Symfony — Security Voters](https://symfony.com/doc/current/security/voters.html) — reusable authorization decisions; current documentation link.
- [API Platform — Security](https://api-platform.com/docs/symfony/security/) — API authorization and collection filtering; living documentation.
- [PostgreSQL — Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — database-level row isolation and bypass considerations; current documentation link.
- [Codex — Sandboxing](https://learn.chatgpt.com/docs/sandboxing?surface=cli) — agent execution boundaries; living documentation.
- [Claude Code — Permissions](https://code.claude.com/docs/en/permissions) — agent permission mechanisms; living documentation.
