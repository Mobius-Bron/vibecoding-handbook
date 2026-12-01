# Retry

<!-- id: design-retry | tags: design-pattern, project, reliability -->

[简体中文](retry.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use for transient failures when repeating the operation has controlled effects.

## Example

After a temporary timeout, retry a bounded number of times within a deadline using backoff with jitter. Fail invalid inputs immediately.

## Trade-offs

Avoid stacking retries across layers. Establish idempotency for writes and test attempt limits and total timeout.

Related patterns include [Circuit Breaker](circuit-breaker.en.md), [Idempotency Key](idempotency-key.en.md).

Reference [Microsoft Azure, Retry](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry).
