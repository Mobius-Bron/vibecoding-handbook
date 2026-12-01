# Entity Component System

<!-- id: design-entity-component-system | tags: design-pattern, game, composition -->

[简体中文](entity-component-system.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when many entities can be grouped by component types and processed in batches.

## Example

Entities provide identity, Position and Velocity hold data, and a movement system queries entities with both.

## Trade-offs

Design for system order, structural changes, and synchronization. Object components can cover cases without data-oriented batching.

Related patterns include [Component Composition](component.en.md), [Data Locality](data-locality.en.md).

Reference [Unity Entities, Entity Component System concepts](https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/concepts-intro.html).
