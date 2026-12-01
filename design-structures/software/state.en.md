# State

<!-- id: design-state | tags: design-pattern, software, behavioral -->

[简体中文](state.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when legal actions and behavior depend on an object's current state.

## Example

An upload responds to cancel differently while queued, active, or complete. State transitions run their associated actions centrally.

## Trade-offs

Useful when state behavior is substantial. An enum and transition table may suffice for a few simple transitions.

Related patterns include [Finite State Machine](../game/finite-state-machine.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
