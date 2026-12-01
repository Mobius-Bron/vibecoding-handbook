# Interpreter

<!-- id: design-interpreter | tags: design-pattern, software, behavioral -->

[简体中文](interpreter.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a small, relatively stable language describes business rules.

## Example

A tag filter parses AND, OR, and label checks into a tree and evaluates each node against a record.

## Trade-offs

Define grammar, error reporting, and complexity limits. A mature parsing tool is easier to maintain as the language grows.

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
