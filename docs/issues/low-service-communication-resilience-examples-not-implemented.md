# Service-communication resilience examples describe code that does not exist

- **Severity:** Low (documentation accuracy, outside the security scope)
- **Owner:** orchestration (`docs/architecture/service-communication.md`)
- **Status:** Open. Re-verified on 2026-11-18. Fix soon: documentation
  accuracy is the current top project priority, and this section shows agents
  a pattern to copy that does not exist.
- **Source:** closeout open findings; 2026-11-18 issue triage

## Problem

The "Resilience Patterns" section of
`docs/architecture/service-communication.md` (`:248-292`) presents a FRED
`@CircuitBreaker(name = "fred-api", fallbackMethod = "fallbackRates")`
example (`:250-264`) and `resilience4j` `retry` and `timelimiter`
configuration (`:266-292`) as the implementation. currency-service has no
`@CircuitBreaker` and no resilience4j dependency or configuration.

Other parts of the same doc repeat the claim:

- The external-provider "Characteristics" list (`:127`) names "Resilience
  patterns (retry, circuit breaker)".
- The "Key Metrics to Monitor" list (`:314`) names circuit-breaker state.

The documented values also differ from the real ones:

| Doc claim | currency-service `application.yml` (`:138-157`) |
| --- | --- |
| `timelimiter` timeout `10s` | `currency-service.exchange-rate-import.fred.timeout-seconds: 30`, applied per request by `FredClient` |
| `retry` with `maxAttempts: 3`, `waitDuration: 1s`, exponential backoff | `currency-service.exchange-rate-import.retry`: `max-attempts: 3` (including the first attempt), fixed `delay-minutes: 1`, applied to the scheduled import |
| Fallback to cached data or an empty list | No fallback |

## Impact

Readers and agents take the example as the existing pattern and may expect a
fallback or circuit-breaker metrics that do not exist.

## Proposed fix

Describe the implemented timeout and scheduled-import retry, and link to the
currency-service configuration docs. Either remove the circuit-breaker example
or label it clearly as a pattern that is not implemented. Fix the
Characteristics bullet at `:127`. Drop circuit-breaker state from the metrics
list unless one is added.

## Acceptance

- `docs/architecture/service-communication.md` claims no resilience mechanism
  that currency-service lacks.
- Any timeout or retry values the doc cites match currency-service
  `application.yml`, or the doc links to it instead of repeating them.
