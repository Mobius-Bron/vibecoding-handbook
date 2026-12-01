# Component Composition

<!-- id: design-component | tags: design-pattern, game, composition -->

[简体中文](component.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when entities combine capabilities and inheritance would multiply the variants.

## Example

Separate interaction, inventory, and visuals into components. Doors and chests can both be interactive, and only the chest needs inventory.

## Trade-offs

Define dependencies, initialization, and what to do when a component is absent. Excessive implicit messaging hides state and behavior.

Related patterns include [Entity Component System](entity-component-system.en.md).

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/component.markdown).
