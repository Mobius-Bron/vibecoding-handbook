# Facade

<!-- id: design-facade | tags: design-pattern, software, structural -->

[简体中文](facade.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a recurring use case spans several subsystems and callers need a stable entry point.

## Example

A document publish facade coordinates validation, preview rendering, and upload. A separate preview tool can still call the renderer directly.

## Trade-offs

Keep the facade scoped to use cases. Adding every subsystem capability creates a large, hard-to-separate interface.

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
