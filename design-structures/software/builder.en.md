# Builder

<!-- id: design-builder | tags: design-pattern, software, creational -->

[简体中文](builder.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when creation has many options or constraints that can be checked only after assembly.

## Example

A report builder collects columns, filters, and pagination, then validates column names before returning a report definition.

## Trade-offs

A builder centralizes validation and adds a mutable assembly object. A constructor works for a few fixed parameters.

Related patterns include [Abstract Factory](abstract-factory.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
