# Layered Architecture

<!-- id: design-layered-architecture | tags: design-pattern, project, boundaries -->

[简体中文](layered-architecture.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a project needs separate concerns for interaction, use cases, business rules, and storage.

## Example

An inventory page calls an application operation, domain logic validates the quantity, and data access persists the change.

## Trade-offs

Enforce dependency direction and prevent business rules from leaking. Keep simple read paths short when layers would only forward calls.

Related patterns include [Ports and Adapters](ports-and-adapters.en.md).

Reference [Martin Fowler, Patterns of Enterprise Application Architecture](https://martinfowler.com/eaaCatalog/).
