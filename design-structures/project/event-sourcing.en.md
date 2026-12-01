# Event Sourcing

<!-- id: design-event-sourcing | tags: design-pattern, project, data -->

[简体中文](event-sourcing.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when changes must be auditable and state must be reconstructible from recorded events.

## Example

A booking system appends submitted, confirmed, and canceled events. Build booking state by replaying its events or querying a derived read model.

## Trade-offs

Plan for event versions, replay costs, and privacy deletion. An outbox handles reliable delivery, while event sourcing determines the source of state.

Reference [Microsoft Azure, Event Sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing).
