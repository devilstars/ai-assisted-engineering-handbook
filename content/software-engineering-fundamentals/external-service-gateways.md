---
title: "External Service Gateways"
tags:
  - ai-engineering
  - software-architecture
  - external-integrations
  - testing
  - reliability
last_verified: 2026-11-30
---

# External Service Gateways

[Learning roadmap](../../ROADMAP.md)

An external service gateway is a boundary between an application and an external system. It gives the application a way to use external functionality in its own terms, without spreading the provider's API, authentication, data formats and error conventions throughout the codebase.

For example, a reminder service should know that it needs to send an SMS, not how a particular SMS provider authenticates HTTP requests or represents message status. If the provider changes its API, the integration should change without requiring unrelated changes to reminder logic, controllers or frontend code.

This is especially useful in AI-assisted engineering. A well-defined gateway gives Codex or Claude Code a discoverable integration point, a limited area to modify, and a contract against which to test its work. It also reduces the chance that separate agent sessions introduce incompatible ways of calling the same external service.

The pattern predates coding agents. Martin Fowler described Gateway in *Patterns of Enterprise Application Architecture* (2002) and elaborated on it in his [2021 Gateway article](https://martinfowler.com/articles/gateway-pattern.html). The name is not universal; the architectural principle matters more than the naming convention.

## The mental model: isolate the external dependency

Imagine a health-program application that sends SMS messages for invitations, reminders, registration confirmations and activity notifications. These are illustrative examples, not descriptions of an existing production system.

Without a gateway, each application service might interact directly with the provider. A reminder service could contain code like this:

```php
$response = $httpClient->request(
    'POST',
    'https://sms-provider.example/v1/messages',
    [
        'headers' => [
            'Authorization' => 'Bearer ' . $apiKey,
        ],
        'json' => [
            'recipient' => $user->getPhoneNumber(),
            'body' => $message,
            'sender_id' => 'MyApp',
        ],
    ],
);
```

The endpoint and payload are fictional. The important point is that the reminder service now knows details of an external API. If invitation and registration services do the same thing, provider-specific assumptions spread across the application: authentication, request shapes, response fields, error codes, SDK types and retry behaviour.

This is more than duplication. Changing the provider requires finding every consumer and checking which assumptions each one makes. Separate coding-agent sessions may make the problem worse by independently implementing authentication, error handling or retries in slightly different ways.

With a gateway, all these services instead depend on a common application-facing contract:

```php
interface SmsGateway
{
    public function send(
        string $phoneNumber,
        string $message,
    ): SmsReceipt;
}
```

A provider-specific implementation handles the external interaction:

```php
final class ProviderSmsGateway implements SmsGateway
{
    // Implement send() using an HTTP client or provider SDK.
    // Handle authentication and request/response mapping here.
}
```

This class is an implementation sketch, not a complete executable class. The calling application service becomes:

```php
$this->smsGateway->send(
    $user->getPhoneNumber(),
    $message,
);
```

The dependency structure changes from several independent external integrations to one shared boundary:

```text
InvitationService ──┐
ReminderService ────┤
RegistrationService ├──> SmsGateway
ActivityService ────┘         |
                              v
                     ProviderSmsGateway
                              |
                              v
                       External SMS API
```

The application decides **what** needs to happen. The gateway implementation knows **how** to interact with the external system.

## Gateway, API client, port and adapter

These terms overlap, but they describe different responsibilities rather than mandatory layers.

| Concept | Responsibility |
|---|---|
| HTTP client | Executes HTTP requests and handles transport concerns. |
| API client or SDK | Provides access to a particular provider's API, usually using its terminology and types. |
| Gateway | Presents external functionality in terms useful to the consuming application. |
| Outbound port | Defines what the application needs from an external dependency. |
| Adapter | Implements that interaction for a particular external technology or service. |

In a hexagonal architecture, `SmsGateway` can serve as an outbound port and `TwilioSmsGateway` as its adapter:

```text
ReminderService
    -> SmsGateway (outbound port)
    -> TwilioSmsGateway (adapter)
    -> Twilio SDK (optional provider client)
    -> Twilio API
```

This is consistent with Alistair Cockburn's original [Hexagonal Architecture / Ports and Adapters (2005)](https://alistair.cockburn.us/hexagonal-architecture): application behaviour remains independent of the technologies outside its boundary.

A gateway may call Symfony HttpClient directly. There is no requirement to create a separate API client, adapter and gateway class when one implementation provides the necessary isolation. Likewise, this pattern is not the same thing as an infrastructure API gateway or reverse proxy, which typically manages traffic to services rather than expressing an application's outbound integration contract.

## Design contracts around application needs

Naming a class `Gateway` does not automatically create a useful architectural boundary. Consider this interface:

```php
interface SmsGateway
{
    public function request(
        string $endpoint,
        array $payload,
    ): array;
}
```

It hides some transport mechanics, but consumers still need to know provider endpoints, request formats and response structures. This is closer to an HTTP wrapper than an application-oriented gateway.

The `send()` interface from the earlier example is more useful because it describes an operation the application needs. The implementation translates between the internal contract and the provider's API.

### Data mapping and semantic accuracy

Suppose an illustrative provider response looks like this:

```json
{
    "message_sid": "SM123456",
    "status": "queued",
    "price": "-0.0079",
    "price_unit": "USD",
    "error_code": null
}
```

The application may need only a message identifier and an internal status:

```php
enum SmsStatus
{
    case Accepted;
    case Delivered;
}

final readonly class SmsReceipt
{
    public function __construct(
        public string $externalId,
        public SmsStatus $status,
    ) {}
}
```

This is a minimal illustrative model, not a complete SMS lifecycle. The gateway maps `message_sid` to `externalId` and translates provider statuses into internal statuses. The rest of the application does not need to know the provider's field names or pricing representation.

Mapping is not simply renaming fields. It must preserve meaning. A provider's `queued` status must not become `Delivered`: accepting an SMS for processing is not evidence that the recipient received it. The `Accepted` status in this example represents acceptance for processing, not delivery.

Avoid both extremes: exposing the entire provider response when consumers need only a few fields, and hiding meaningful distinctions that business decisions depend on. If provider-specific capabilities genuinely matter, expose them deliberately rather than pretending every provider behaves identically.

Fowler's [Gateway article](https://martinfowler.com/articles/gateway-pattern.html) discusses this translation between the application's concepts and those of the external system.

## Separate integration mechanics from business decisions

A gateway should contain external interaction details, not every decision that happens to involve an external service.

| Gateway implementation | Application layer |
|---|---|
| External authentication and request construction | Who should receive a notification and when |
| Mapping provider responses and errors | Whether the user has consented to receive it |
| Transport timeouts and safe technical retries | Choosing SMS, email or another channel |
| Integration diagnostics and correlation information | Business retry and fallback policy |
| Returning meaningful results or integration failures | Updating business state |

For example, the gateway might translate a provider outage into `SmsProviderUnavailableException`. Whether the application should send an email instead belongs to application logic. A provider-specific error should not force every calling service to learn the provider's error codes.

The exact error contract is an engineering decision: typed exceptions or explicit result types can both work. The important point is that the application receives the distinctions it needs to make correct decisions, including uncertainty about whether an external operation succeeded.

Keep credentials in appropriate server-side configuration or secret storage. Do not expose provider credentials through frontend bundles, logs, fixtures or agent prompts. Diagnostic logging should avoid unnecessary sensitive payloads, especially in applications handling personal or health-related data.

## Reliability: a timeout is not necessarily a failed operation

A gateway is also a natural place to handle transport-level reliability. However, retries are not universally safe.

Consider creating a payment:

```text
Application gateway                 Payment provider
        |                                  |
        |------- Create payment ---------->|
        |                                  | Payment created
        |<------ Response lost ------------X
        |                                  |
     Timeout                               |
```

The payment was created, but the application did not receive confirmation. A timeout establishes that the caller did not obtain a response in time; it does not establish that the provider performed no side effect.

If the gateway blindly sends another request, it may create a duplicate payment. This is why an instruction such as `implement error handling and retries` is insufficient for an agent working on operations with side effects.

The appropriate behaviour depends on the external contract:

- Use bounded timeouts so an external dependency cannot hold application resources indefinitely.
- Retry only failures and operations for which retry safety is established; use bounded backoff and jitter where appropriate.
- Where the provider supports idempotency keys, reuse the same key for retries of the same logical operation. A new key for every attempt defeats the purpose.
- Where supported, reconcile uncertain outcomes using a status lookup or another reliable provider mechanism. Do not assume that an immediate missing result proves the operation never happened.
- If success cannot be established, preserve the uncertain outcome rather than reporting a definitive failure or success that the application cannot justify.

An idempotency key identifies a logical operation so the provider can recognise repeated submissions. Its actual guarantees, retention period and restrictions depend on the provider. It is not a universal exactly-once guarantee.

The gateway may implement safe transport retries, but the business layer may need to retain the logical operation identity and decide when reconciliation, fallback or a new attempt is appropriate. This distinction matters particularly when queued jobs or separate processes may retry the same work.

See the AWS Builders' Library article [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) for the reliability reasoning, and [Stripe's idempotent request documentation](https://docs.stripe.com/api/idempotent_requests) for a concrete provider mechanism. The payment example here is illustrative; no payment request was executed.

## Testing the boundary

Separating application behaviour from external integration makes it possible to test each at the appropriate level.

### Test application behaviour with a fake

A fake gateway can record messages and return a controlled result without calling the provider:

```php
final class FakeSmsGateway implements SmsGateway
{
    public array $messages = [];

    public function send(
        string $phoneNumber,
        string $message,
    ): SmsReceipt {
        $this->messages[] = [
            $phoneNumber,
            $message,
        ];

        return new SmsReceipt(
            'test-id',
            SmsStatus::Accepted,
        );
    }
}
```

This allows a reminder-service test to check whether the correct recipient and message were selected. No real SMS, credentials, paid operations or network availability are required. The fake can be extended to represent failures when testing application-level fallback behaviour.

### Test the real gateway with controlled transport responses

The fake does not prove that the real integration sends a valid HTTP request or correctly interprets provider responses. Test the gateway implementation separately.

Symfony 7.4's [HTTP Client documentation](https://symfony.com/doc/7.4/http_client.html) describes `MockHttpClient` and `MockResponse`, which support controlled HTTP responses without actual network calls. Scoped clients can also help centralise provider-specific HTTP configuration.

Gateway tests should cover the important request shape, response mapping, meaningful provider errors and retry behaviour where relevant. For a side-effecting operation, a particularly valuable test is an uncertain response followed by a retry: check that the logical operation identity remains the same and that the code does not incorrectly claim success or failure.

Mocks cannot demonstrate that the live provider still honours the assumed contract. If the integration warrants it, use provider sandbox or contract checks with deliberate permissions and isolation. Keep production calls out of ordinary automated tests. Not every integration needs a live contract-test suite; choose based on risk, provider stability and available test facilities.

The fake and transport tests discussed here are illustrative designs. No tests were executed during the learning session.

## Working with AI coding agents

### Discoverability and change locality

When an agent implements a new notification, it can discover the existing `SmsGateway`, inspect its contract and follow established usage rather than researching the provider from scratch.

When a provider changes authentication, the agent can focus on the gateway implementation, configuration and integration tests. If the internal contract remains stable, controllers, other application services and the Nuxt frontend should normally remain unchanged.

These benefits are architectural inferences, not measured performance improvements for any particular coding model. Agents can still misunderstand or bypass a boundary. Clear contracts make that less necessary and easier to detect in review.

### Put stable integration rules in repository instructions

For example, a project could include the following in `AGENTS.md` or in the relevant repository instructions used by its coding agent:

```markdown
## External service integrations

- Use existing gateways when interacting with external services.
- Keep provider-specific SDKs, request formats and response types
  inside the integration layer.
- Do not introduce direct external API calls into application services.
- Keep business decisions outside gateway implementations.
- Test application behaviour using fakes and gateway behaviour
  using mocked transport responses.
- Do not contact production services during automated tests.
- Do not introduce retries for operations with side effects unless
  retry safety is established.
```

The rules are agent-independent; the mechanism for making them visible to a particular tool can differ. Instructions alone are not enforcement. In a mature codebase, automated architecture or dependency checks can detect imports of provider SDKs from inappropriate layers.

### Delegate changes, not unresolved business semantics

A focused implementation request might be:

```text
Update the existing SMS gateway for the provider's new authentication
mechanism. Inspect the current contract, configuration and tests first.
Preserve application-facing behaviour and avoid unrelated refactoring.
Update the relevant integration tests using mocked HTTP responses.
Do not call the production provider. Report any changed assumptions,
contract limitations or verification gaps.
```

For payment creation or another side-effecting operation, explicitly require the agent to establish the provider's retry and idempotency semantics before implementing automatic retries. If the semantics are undocumented, ask the agent to report that limitation rather than inventing guarantees.

The engineer remains responsible for deciding the internal contract, acceptable failure semantics, business fallback policy, data exposure, and whether a real external call is authorised. Mapping, implementation, tests and targeted refactoring can often be delegated once those decisions are clear.

In a Symfony/Nuxt system, the external provider gateway would normally live in the server-side integration layer when it needs privileged credentials or protected data. The Nuxt application and its SDK consume the application's own API contract. A shared UI library should not need to know about the server's SMS or payment provider. A monorepo can make these boundaries explicit through its package and dependency structure, but does not automatically enforce them.

### Review the result, not just the class name

A useful code review asks whether application consumers still use the intended contract, whether provider-specific types or fields leak across the boundary, whether mappings preserve meaning, and whether failures and retries are safe. Check that tests demonstrate the claimed behaviour and that no production credentials or real external side effects were introduced during verification.

Also look for unnecessary changes to unrelated application modules or frontend code. A stable gateway contract makes such changes easier to question, although a genuine change in business requirements may still require broader work.

## When a gateway is excessive

A gateway is not a requirement to wrap every dependency in a new interface. For example:

```php
final class LoggerGateway
{
    public function info(string $message): void
    {
        $this->logger->info($message);
    }
}
```

If this merely forwards to an existing PSR-3 `LoggerInterface` without providing meaningful translation or policy, it adds little value. An existing stable abstraction may already satisfy the application's needs.

Nor does a gateway need to be a class. A TypeScript function can be a sufficient integration boundary:

```typescript
export async function getWeather(
  city: string,
): Promise<Weather> {
  const response = await weatherApi.forecast({
    q: city,
    units: 'metric',
  })

  return mapWeather(response)
}
```

Here `weatherApi`, `Weather` and `mapWeather` stand for the project's existing client, internal type and mapping function. The example demonstrates the boundary rather than a runnable weather integration.

Prefer the smallest abstraction that keeps the external dependency under control. A dedicated gateway becomes more valuable when multiple features use the integration, provider semantics differ from internal concepts, failures have meaningful business consequences, or isolated testing is important. It can still be useful for a single consumer when the integration is risky or complex.

The cost of a gateway is additional code, mapping, maintenance and potentially an abstraction that hides useful provider capabilities. Do not build a generic multi-provider framework merely because a second provider might someday exist. Start with the actual application needs and expand deliberately when a concrete requirement appears.

## Key takeaway

A gateway is not primarily a wrapper around HTTP. It protects the application's contracts from external-system details and concentrates integration decisions in a predictable place. For AI-assisted engineering, that creates a useful unit of delegation and verification: the agent can work on the integration while the engineer retains control over the meaning, safety and scope of the operation.

## Sources / Further reading

Sources inspected in the learning session on 2026-11-30:

- Martin Fowler, [Gateway](https://martinfowler.com/articles/gateway-pattern.html) (2021). Application-facing gateways, translation and separation of integration logic.
- Alistair Cockburn, [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture) (2005). Original Ports and Adapters architectural model.
- Symfony, [HTTP Client documentation, version 7.4](https://symfony.com/doc/7.4/http_client.html). HTTP client configuration and mocked transport testing. Version-specific reference, not a claim about the latest Symfony release.
- AWS Builders' Library, [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/). Distributed failure semantics and safe retry design.
- Stripe, [Idempotent requests](https://docs.stripe.com/api/idempotent_requests). A concrete example of provider-supported idempotency; consult current provider documentation before implementing its guarantees.

Reliability, security and contract testing were introduced at the conceptual level; no live integration experiment or provider-specific implementation was completed. Source verification dates refer to the original session, not a fresh check during note preparation.
