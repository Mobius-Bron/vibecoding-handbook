# Scene Stack

<!-- id: design-scene-stack | tags: design-pattern, game, runtime -->

[简体中文](scene-stack.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a pause menu, settings panel, or dialog temporarily covers a scene and then gives control back.

## Example

Push pause and settings overlays above gameplay. The top receives input first, and popping it restores the layer below.

## Trade-offs

Define which layers render or update and who owns resources. Use explicit coexistence when both scenes must remain fully active.

Related patterns include [Finite State Machine](finite-state-machine.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/state.markdown).
