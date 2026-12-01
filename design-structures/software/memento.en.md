# Memento

<!-- id: design-memento | tags: design-pattern, software, behavioral -->

[简体中文](memento.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when an object must restore a prior state while controlling the snapshot format.

## Example

An editor saves document content and selection. Undo history holds the snapshot and delegates restoration to the document.

## Trade-offs

Snapshots cost memory and copying. Consider deltas for large objects and define how external effects are handled.

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
