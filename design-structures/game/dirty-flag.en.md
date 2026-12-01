# Dirty Flag

<!-- id: design-dirty-flag | tags: design-pattern, game, performance -->

[简体中文](dirty-flag.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a derived result is costly and inputs may change several times before it is read.

## Example

A local transform change invalidates the world transform. Recompute the required result on its next read and clear the flag.

## Trade-offs

Cover every invalidation source, including descendants. When every write is followed by a read, the flag usually adds complexity.

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/dirty-flag.markdown).
