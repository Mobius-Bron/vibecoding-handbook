# Type Object

<!-- id: design-type-object | tags: design-pattern, game, composition -->

[简体中文](type-object.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when variants largely differ by configuration and each new type should not require a subclass.

## Example

An item instance references a type with weight and an icon while storing its own quantity or durability. Designers can add type data.

## Trade-offs

Type data needs validation and stable IDs. New behavior may still require code when configuration cannot express it.

Related patterns include [Flyweight](../software/flyweight.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/type-object.markdown).
