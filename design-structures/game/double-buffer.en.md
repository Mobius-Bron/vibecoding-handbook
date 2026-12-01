# Double Buffer

<!-- id: design-double-buffer | tags: design-pattern, game, performance -->

[简体中文](double-buffer.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when readers need a consistent snapshot while writers are gradually composing the next one.

## Example

The update thread fills a back buffer and publishes it at a defined synchronization point, while rendering reads the previous complete snapshot.

## Trade-offs

Two buffers consume extra memory. If readers retain the old buffer, coordinate ownership with waiting, another buffer, or another protocol.

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/double-buffer.markdown).
