# Data Locality

<!-- id: design-data-locality | tags: design-pattern, game, performance -->

[简体中文](data-locality.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when profiling indicates a hot loop stalls on scattered data access.

## Example

Store frequently updated particle positions together and keep rarely read render metadata in a separate array, letting updates scan sequentially.

## Trade-offs

Match layout to the common access pattern. Splitting data adds index maintenance, so measure before and after.

Reference [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/data-locality.markdown).
