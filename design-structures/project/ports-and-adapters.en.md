# Ports and Adapters

<!-- id: design-ports-and-adapters | tags: design-pattern, project, boundaries -->

[简体中文](ports-and-adapters.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when business logic must evolve independently of UI, storage, or vendor APIs.

## Example

The core defines booking operations and a slot lookup port. HTTP calls the operation, a database adapter looks up slots, and tests use an in-memory implementation.

## Trade-offs

Base ports on real test boundaries or variation. Creating one for every simple function increases wiring and navigation costs.

Related patterns include [Layered Architecture](layered-architecture.en.md), [Adapter](../software/adapter.en.md), [Dependency Injection](dependency-injection.en.md).

Reference [Alistair Cockburn, Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/).
