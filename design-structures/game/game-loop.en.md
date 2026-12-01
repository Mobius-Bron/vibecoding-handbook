# Game Loop

<!-- id: design-game-loop | tags: design-pattern, game, runtime -->

[简体中文](game-loop.zh-CN.md) · [Back to index](README.md#english)

## When it applies

A game needs to process input, advance simulation, and display frames continuously even when the player does nothing.

## Example

Each iteration samples input, advances actors and the scene, and submits visible state. Explicit entry points handle window close, pause, and exit.

## Trade-offs

Use the host engine's lifecycle callbacks. Coordinate simulation and rendering rates and define overload behavior.

Related patterns include [Fixed Timestep](fixed-timestep.en.md), [Update Method](update-method.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/game-loop.markdown).
