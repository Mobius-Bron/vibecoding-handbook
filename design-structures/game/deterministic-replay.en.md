# Deterministic Replay

<!-- id: design-deterministic-replay | tags: design-pattern, game, simulation -->

[简体中文](deterministic-replay.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when reproducing a match from its inputs or building compact session replays.

## Example

Record initial state, seed, and inputs per simulation tick. Replay with a compatible build and compare state digests periodically.

## Trade-offs

Platform differences, concurrency, and floating-point behavior can break determinism. Use periodic snapshots or recorded outcomes where determinism is unavailable.

Related patterns include [Fixed Timestep](fixed-timestep.en.md), [Client-side Prediction and Reconciliation](client-side-prediction.en.md).

Reference [Glenn Fiedler, Deterministic Lockstep](https://gafferongames.com/post/deterministic_lockstep/).
