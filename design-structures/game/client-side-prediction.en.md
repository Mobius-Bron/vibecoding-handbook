# Client-side Prediction and Reconciliation

<!-- id: design-client-side-prediction | tags: design-pattern, game, simulation -->

[简体中文](client-side-prediction.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when networked games need immediate local input feedback with server-authoritative state.

## Example

Predict local movement and retain unacknowledged inputs. On an authoritative state and ACK, replay the remaining inputs from that state.

## Trade-offs

Prediction mismatches can cause visual jumps. Smooth display corrections and keep predicted and authoritative data distinct. Test latency and reordering.

Related patterns include [Fixed Timestep](fixed-timestep.en.md), [Deterministic Replay](deterministic-replay.en.md).

Reference [Glenn Fiedler, Game Networking](https://gafferongames.com/post/what_every_programmer_needs_to_know_about_game_networking/).
