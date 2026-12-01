# Service Layer

<!-- id: design-service-layer | tags: design-pattern, project, boundaries -->

[简体中文](service-layer.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a screen, API, and background job may all trigger the same use case.

## Example

A confirm-booking service coordinates authorization, domain rules, persistence, and the transaction result. Entry points adapt their inputs.

## Trade-offs

Organize services by use case. Services coordinate transactions while rich domain rules can stay on the domain objects that own them.

Related patterns include [Unit of Work](unit-of-work.en.md), [Repository](repository.en.md).

Reference [Martin Fowler, Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html).
