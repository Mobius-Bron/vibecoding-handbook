# Strangler Fig

<!-- id: design-strangler-fig | tags: design-pattern, project, delivery -->

[简体中文](strangler-fig.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a legacy system needs incremental replacement and a big-bang cutover is risky.

## Example

Route reporting to a new module first and leave other uses on the old system. Migrate more slices after verifying data consistency.

## Trade-offs

Operating two implementations adds cost. Define routing, data ownership, rollback, and retirement for each slice.

Reference [Martin Fowler, Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html).
