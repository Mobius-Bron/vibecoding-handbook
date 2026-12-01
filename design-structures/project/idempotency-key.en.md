# Idempotency Key

<!-- id: design-idempotency-key | tags: design-pattern, project, reliability -->

[简体中文](idempotency-key.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when clients may retry a side-effecting request after losing the response.

## Example

A report creation request records an operation key and result atomically. A repeated key returns the prior result, and a mismatched payload is rejected.

## Trade-offs

Define key scope and retention, and handle concurrent duplicates. External effects also need recovery or deduplication.

Related patterns include [Retry](retry.en.md), [Transactional Outbox](transactional-outbox.en.md).

Reference [Stripe, Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency).
