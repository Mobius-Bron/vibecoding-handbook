# Behavior Tree

<!-- id: design-behavior-tree | tags: design-pattern, game, interaction -->

[简体中文](behavior-tree.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when NPC decisions combine reusable tests and actions, some of which span multiple ticks.

## Example

A guard checks whether to return to its post, then investigates anomalies, and otherwise patrols. Composite nodes select or sequence children under defined rules.

## Trade-offs

Define success, failure, running, and cancellation, including asynchronous cleanup. A few simple NPC states can use a state machine.

Related patterns include [Finite State Machine](finite-state-machine.en.md).

Reference [Epic Games, Behavior Tree Overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-tree-in-unreal-engine---overview).
