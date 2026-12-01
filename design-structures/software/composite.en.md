# Composite

<!-- id: design-composite | tags: design-pattern, software, structural -->

[简体中文](composite.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when objects form a tree and callers need the same operation on leaves and groups.

## Example

Files and folders both expose size. A file returns its own size and a folder totals its children.

## Trade-offs

The shared interface limits what callers can do with every node. Define whether references can introduce cycles.

Related patterns include [Visitor](visitor.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
