# Iterator

<!-- id: design-iterator | tags: design-pattern, software, behavioral -->

[简体中文](iterator.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when callers need ordered traversal while the collection hides its storage.

## Example

A search iterator yields one record at a time and fetches pages as needed. Reading the first few records leaves later pages untouched.

## Trade-offs

Define behavior under concurrent modification and whether iteration can perform I/O or raise errors.

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
