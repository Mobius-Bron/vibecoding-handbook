# Service Locator

<!-- id: design-service-locator | tags: design-pattern, game, composition -->

[简体中文](service-locator.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when engine or plugin boundaries limit constructor wiring and several callers need access to a shared service.

## Example

Expose audio through a scoped registry. Production registers audio output at startup and tests register a recording implementation. Register and remove level-specific services with the level.

## Trade-offs

Lookup hides dependencies and can depend on startup order. Handle missing services and shutdown. Direct injection is easier to trace and test where available.

Reference [Robert Nystrom, Service Locator](https://github.com/munificent/game-programming-patterns/blob/master/book/service-locator.markdown).
