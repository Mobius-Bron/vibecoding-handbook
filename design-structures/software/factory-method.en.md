# Factory Method

<!-- id: design-factory-method | tags: design-pattern, software, creational -->

[简体中文](factory-method.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a workflow is stable and a concrete implementation chooses which product to create inside it.

## Example

An importer base class reads and validates files and leaves parser creation to its CSV and JSON subclasses.

## Trade-offs

The workflow is shared, while overriding creation adds subclasses. Inject a function when construction is simple.

Related patterns include [Abstract Factory](abstract-factory.en.md), [Dependency Injection](../project/dependency-injection.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
