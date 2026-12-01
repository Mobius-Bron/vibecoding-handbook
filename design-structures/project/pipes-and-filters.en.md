# Pipes and Filters

<!-- id: design-pipes-and-filters | tags: design-pattern, project, integration -->

[简体中文](pipes-and-filters.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when data transformations have replaceable or reusable stages.

## Example

An import pipeline parses rows, normalizes fields, validates them, and writes them. Each stage follows a defined data contract.

## Trade-offs

Define error propagation and backpressure. If the data needs repeated reshaping, stages can add copying and scheduling costs.

Reference [Microsoft Azure, Pipes and Filters](https://learn.microsoft.com/en-us/azure/architecture/patterns/pipes-and-filters).
