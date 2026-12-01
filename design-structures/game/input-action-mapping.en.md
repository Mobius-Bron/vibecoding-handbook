# Input Action Mapping

<!-- id: design-input-action-mapping | tags: design-pattern, game, interaction -->

[简体中文](input-action-mapping.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a game supports multiple input devices, remapping, or interaction contexts.

## Example

Map keyboard, controller, and touch events to actions such as Jump or Confirm. Gameplay consumes actions, and menus switch action contexts.

## Trade-offs

Define press, release, hold, and tick buffering semantics. Test priority when menu and gameplay inputs overlap.

Related patterns include [Command](../software/command.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/command.markdown).
