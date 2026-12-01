# Unit of Work

<!-- id: design-unit-of-work | tags: design-pattern, project, data -->

[简体中文](unit-of-work.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when one business operation changes several records and needs one coordinated commit.

## Example

Confirming a booking changes booking status and inserts an audit record. The unit of work tracks both and commits them in one transaction.

## Trade-offs

Define ownership of commit, rollback, and concurrency conflicts. A database transaction cannot undo an external call that already ran.

Reference [Martin Fowler, Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html).
