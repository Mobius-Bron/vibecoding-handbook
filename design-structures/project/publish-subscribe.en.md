# Publish–Subscribe

<!-- id: design-publish-subscribe | tags: design-pattern, project, integration -->

[简体中文](publish-subscribe.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when separate consumers need to react to the same business event.

## Example

Publishing a course emits an event consumed independently by search and notifications.

## Trade-offs

Define delivery guarantees, ordering, retries, and event versioning. Design steps needing synchronous consistency separately.

Related patterns include [Observer](../software/observer.en.md), [Transactional Outbox](transactional-outbox.en.md).

Reference [Microsoft Azure, Publish–Subscribe](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber).
