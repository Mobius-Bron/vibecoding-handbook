# Singleton

<!-- id: design-singleton | tags: design-pattern, software, creational -->

[简体中文](singleton.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a scope genuinely requires one instance and callers need access to it.

## Example

Create one telemetry scheduler during process startup and have the application entry point own shutdown. Other modules share it.

## Trade-offs

Define the uniqueness scope, initialization, and shutdown order. Hidden global dependencies make isolation and replacement harder.

Related patterns include [Dependency Injection](../project/dependency-injection.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
