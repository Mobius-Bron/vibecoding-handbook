# Cache-Aside

<!-- id: design-cache-aside | tags: design-pattern, project, data -->

[简体中文](cache-aside.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when frequent reads tolerate some staleness and backing storage needs relief.

## Example

Read a course description from cache first. On a miss, load and cache it, then invalidate its key after updates.

## Trade-offs

Account for expiry, concurrent fills, and hot-key stampedes. Set expiry for freshness needs and consider coalescing loads.

Reference [Microsoft Azure, Cache-Aside](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside).
