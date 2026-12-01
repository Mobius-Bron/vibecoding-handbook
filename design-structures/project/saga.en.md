# Saga

<!-- id: design-saga | tags: design-pattern, project, integration -->

[简体中文](saga.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a business operation crosses data owners that can commit only their own local transactions.

## Example

A booking flow reserves a slot and grants an entitlement. If the grant ultimately fails, a separate operation releases the slot. An orchestrator or event handlers advance the steps.

## Trade-offs

Compensation can be asymmetric and can fail. Record intermediate state and provide retryable compensation and a manual recovery path.

Reference [Microsoft Azure, Saga](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga).
