# Bridge

<!-- id: design-bridge | tags: design-pattern, software, structural -->

[简体中文](bridge.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when two dimensions vary independently and their combinations multiply.

## Example

Separate message types from delivery channels. Both reminders and digests delegate to email or in-app senders.

## Trade-offs

Both sides can evolve independently and require an additional interface and composition step. Keep it simpler when only one side varies.

Related patterns include [Adapter](adapter.en.md).

Reference [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610).
