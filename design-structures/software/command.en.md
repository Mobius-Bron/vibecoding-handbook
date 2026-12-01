# Command

<!-- id: design-command | tags: design-pattern, software, behavioral -->

[简体中文](command.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a request needs to be passed around, queued, or recorded as an object.

## Example

A drawing app represents a move with an object ID, start, and end. Both a shortcut and a menu can invoke it.

## Trade-offs

Undo and replay require enough context to deal with objects changed or removed since execution.

Related patterns include [Input Action Mapping](../game/input-action-mapping.en.md), [Memento](memento.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
