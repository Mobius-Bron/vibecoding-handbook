# Adapter

<!-- id: design-adapter | tags: design-pattern, software, structural -->

[简体中文](adapter.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when an existing interface differs from the caller's contract and both can express the same operation.

## Example

Translate an external address service response into the application's address result and convert timeouts to a shared error type.

## Trade-offs

The mapping makes providers replaceable. Define what happens when upstream behavior has no equivalent.

Related patterns include [Bridge](bridge.en.md), [Ports and Adapters](../project/ports-and-adapters.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
