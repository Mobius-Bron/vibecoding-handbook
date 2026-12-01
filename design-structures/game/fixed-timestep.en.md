# Fixed Timestep

<!-- id: design-fixed-timestep | tags: design-pattern, game, runtime -->

[简体中文](fixed-timestep.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when physics or other simulation needs a stable step while rendering rates vary.

## Example

Accumulate frame time, consume it in fixed steps, and render with interpolation based on the remainder. A frame can contain zero or several simulation steps.

## Trade-offs

Cap catch-up steps and define what happens at the limit. Replay also needs controlled inputs, randomness, and system order.

Related patterns include [Game Loop](game-loop.en.md), [Deterministic Replay](deterministic-replay.en.md).

Reference [Glenn Fiedler, Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/).
