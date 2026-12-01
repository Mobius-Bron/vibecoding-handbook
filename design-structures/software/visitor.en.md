# Visitor

<!-- id: design-visitor | tags: design-pattern, software, behavioral -->

[简体中文](visitor.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when an object structure has stable types and frequently gains new operations.

## Example

The same document tree accepts validation and export visitors. Each node dispatches to its matching visit method.

## Trade-offs

New operations stay in visitors. Adding a node type typically requires changes to multiple visitors.

Related patterns include [Composite](composite.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
