# Update Method

<!-- id: design-update-method | tags: design-pattern, game, runtime -->

[简体中文](update-method.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when many scene objects need independent behavior each frame or simulation tick.

## Example

The scheduler calls update on moving platforms and animated objects. Removals are applied after iteration.

## Trade-offs

Define ordering, mutation timing, and sleep rules. A batched system can handle hot paths with many similar objects.

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/update-method.markdown).
