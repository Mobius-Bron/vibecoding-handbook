# Observer

<!-- id: design-observer | tags: design-pattern, software, behavioral -->

[简体中文](observer.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when state changes must notify subscribers that can join and leave.

## Example

Inventory changes notify a list view and a warning widget. Each unsubscribes when disposed.

## Trade-offs

Define notification order, subscription lifetime, and whether callbacks block the producer. Account for reentrancy when a callback changes state.

Related patterns include [Publish–Subscribe](../project/publish-subscribe.en.md), [Event Queue](../game/event-queue.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
