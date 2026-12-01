# Event Queue

<!-- id: design-event-queue | tags: design-pattern, game, interaction -->

[简体中文](event-queue.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when event production and handling occur at different times and consumption belongs to a safe phase.

## Example

Record pickup events during collision and apply inventory and feedback at the end of a tick. Include IDs and required values so destroyed objects need not remain alive.

## Trade-offs

Define ordering, capacity, phase, and duplicate behavior. Direct calls suffice where immediate handling is safe.

Related patterns include [Observer](../software/observer.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/event-queue.markdown).
