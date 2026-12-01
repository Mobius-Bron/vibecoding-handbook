# Bulkhead

<!-- id: design-bulkhead | tags: design-pattern, project, reliability -->

[简体中文](bulkhead.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when one request class or dependency could exhaust shared resources needed by unrelated work.

## Example

Give report generation and online queries separate concurrency budgets and bounded queues. Throttle full report queues while preserving query capacity.

## Trade-offs

Isolation can lower idle resource utilization. Allocate budgets from measured demand and monitor wait time and rejections per partition.

Reference [Microsoft Azure, Bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead).
