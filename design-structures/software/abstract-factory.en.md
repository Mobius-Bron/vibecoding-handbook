# Abstract Factory

<!-- id: design-abstract-factory | tags: design-pattern, software, creational -->

[简体中文](abstract-factory.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a platform or theme determines a family of compatible objects.

## Example

A UI factory creates both buttons and dialogs. Choose the light or dark factory to keep their styles consistent.

## Trade-offs

Adding a family is straightforward. Adding a product type changes the factory contract and all families.

Related patterns include [Factory Method](factory-method.en.md), [Builder](builder.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
