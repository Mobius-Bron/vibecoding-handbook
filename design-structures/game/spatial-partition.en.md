# Spatial Partition

<!-- id: design-spatial-partition | tags: design-pattern, game, performance -->

[简体中文](spatial-partition.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when nearby-object queries spend too much time scanning all entities.

## Example

Index interactable objects in grid cells. Query cells intersecting the search area and then check exact distances.

## Trade-offs

Movement needs index updates. Choose a cell size or tree for object distribution and query range, then measure query and maintenance costs.

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/spatial-partition.markdown).
