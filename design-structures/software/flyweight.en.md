# Flyweight

<!-- id: design-flyweight | tags: design-pattern, software, structural -->

[简体中文](flyweight.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when many objects duplicate read-only data and sharing can reduce memory use.

## Example

Map cells share terrain material definitions and keep their own positions and orientations.

## Trade-offs

Keep shared data immutable and measure lookup and indirection costs. With few objects, management overhead can outweigh savings.

Related patterns include [Type Object](../game/type-object.en.md), [Object Pool](../game/object-pool.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
