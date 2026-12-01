# Command Query Responsibility Segregation

<!-- id: design-cqrs | tags: design-pattern, project, data -->

[简体中文](cqrs.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when writes enforce complex rules while reads need a different shape or performance profile.

## Example

An enrollment command validates capacity before writing. A listing query reads a projection. Both models can still share a database.

## Trade-offs

Separate models increase implementation and diagnosis costs. With asynchronous projections, define freshness and read-your-writes behavior.

Related patterns include [Cache-Aside](cache-aside.en.md).

Reference [Microsoft Azure, Command Query Responsibility Segregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs).
