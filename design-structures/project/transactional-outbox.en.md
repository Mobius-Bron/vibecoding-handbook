# Transactional Outbox

<!-- id: design-transactional-outbox | tags: design-pattern, project, integration -->

[简体中文](transactional-outbox.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a database write must produce an event and the broker cannot share the database transaction.

## Example

Persist the booking and an outbox record in one transaction. A relay publishes the record and marks it sent.

## Trade-offs

A crash after publish can cause redelivery. Give events stable IDs, deduplicate at consumers, and monitor the backlog.

Related patterns include [Idempotency Key](idempotency-key.en.md), [Publish–Subscribe](publish-subscribe.en.md).

Reference [Microsoft Azure, Transactional Outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos).
