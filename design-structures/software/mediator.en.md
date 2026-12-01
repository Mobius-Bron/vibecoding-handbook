# Mediator

<!-- id: design-mediator | tags: design-pattern, software, behavioral -->

[简体中文](mediator.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when several objects coordinate through scattered calls to one another.

## Example

A settings dialog mediator handles edits and decides the preview, save button, and error state together.

## Trade-offs

Coordination becomes explicit. Keep each object's own business logic outside the mediator.

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
