# Data Transfer Object

<!-- id: design-data-transfer-object | tags: design-pattern, project, data -->

[简体中文](data-transfer-object.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a process or API boundary needs a stable data shape.

## Example

An order-list endpoint returns a DTO with ID and status. The internal model can evolve while the response retains its public shape.

## Trade-offs

Define compatibility when fields change. DTOs require mapping and tests, so avoid duplicate copies at simple boundaries with an already suitable payload.

Reference [Martin Fowler, Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html).
