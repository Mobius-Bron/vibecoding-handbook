# Template Method

<!-- id: design-template-method | tags: design-pattern, software, behavioral -->

[简体中文](template-method.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a family of workflows follows one sequence with a few steps varying by implementation.

## Example

A bulk import parses, validates, and writes. The base class enforces the order and subclasses parse their own fields.

## Trade-offs

The base class maintains invariants and couples callers to its extension points. Inject independent strategies when steps must be combined dynamically.

Related patterns include [Strategy Pattern](../strategy-pattern.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
