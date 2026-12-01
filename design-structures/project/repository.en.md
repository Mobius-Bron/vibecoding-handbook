# Repository

<!-- id: design-repository | tags: design-pattern, project, data -->

[简体中文](repository.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when domain objects need business-level queries and persistence behind a storage boundary.

## Example

A booking repository exposes a query for pending bookings on a date, and application services read through it.

## Trade-offs

Define queries around actual use cases. A generic CRUD wrapper per table often only forwards calls and can hide query costs.

Related patterns include [Unit of Work](unit-of-work.en.md).

Reference [Martin Fowler, Repository](https://martinfowler.com/eaaCatalog/repository.html).
