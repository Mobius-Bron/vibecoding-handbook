# Finite State Machine

<!-- id: design-finite-state-machine | tags: design-pattern, game, interaction -->

[简体中文](finite-state-machine.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when an entity has explicit states and transitions such as idle, running, and jumping.

## Example

Grounded jump input enters Jump. Landing returns to Idle or Run. Entry and exit actions run with the transitions.

## Trade-offs

State combinations can grow quickly. Model independent dimensions separately and use hierarchy for repeated transitions.

Related patterns include [State](../software/state.en.md), [Behavior Tree](behavior-tree.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/state.markdown).
