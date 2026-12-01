# Object Pool

<!-- id: design-object-pool | tags: design-pattern, game, performance -->

[简体中文](object-pool.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when profiling shows frequent short-lived allocations or initialization are causing frame-time spikes.

## Example

Borrow floating labels or emitters from a pool and return them at the end. Clear old state and subscriptions.

## Trade-offs

Define capacity, exhaustion, and return rules. A pool retains memory, and incomplete reset makes reuse bugs hard to reproduce.

Related patterns include [Flyweight](../software/flyweight.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/object-pool.markdown).
