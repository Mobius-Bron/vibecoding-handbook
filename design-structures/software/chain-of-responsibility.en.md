# Chain of Responsibility

<!-- id: design-chain-of-responsibility | tags: design-pattern, software, behavioral -->

[简体中文](chain-of-responsibility.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when ordered candidate handlers can decide which one takes a request.

## Example

An import chain asks CSV, JSON, and text handlers in order. The first match handles the file, and a full miss returns unsupported format.

## Trade-offs

Make priority stable and define the terminal result. Test overlapping matches separately.

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
