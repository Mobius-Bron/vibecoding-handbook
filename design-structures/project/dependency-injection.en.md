# Dependency Injection

<!-- id: design-dependency-injection | tags: design-pattern, project, boundaries -->

[简体中文](dependency-injection.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a component needs a dependency whose implementation varies by environment.

## Example

A notification service accepts a sender in its constructor. Startup wires the real sender and tests wire one that records calls.

## Trade-offs

Define dependency lifetimes and cleanup. Manual wiring at startup often suffices for small projects.

Related patterns include [Ports and Adapters](ports-and-adapters.en.md).

Reference [Martin Fowler, Dependency Injection](https://martinfowler.com/articles/injection.html).
