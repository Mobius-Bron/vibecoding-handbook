# Strategy pattern

<!-- id: design-strategy-pattern | tags: design-pattern, strategy, composition -->

[简体中文](strategy-pattern.zh-CN.md) · [Back to index](README.md#english)

When a workflow has interchangeable implementations that can share input and output contracts, extract the varying part as a strategy and let the caller select the one it needs.

## Example

A report export workflow loads and validates the report. CSV and JSON exporters each implement `serialize(report)` to turn the same report into their respective formats. The caller selects an exporter for the requested format, and the workflow calls it and returns the result.

## Trade-offs

A strategy fits when several implementations change independently and can share a stable contract. A direct implementation is usually clearer when there is only one option and its logic is short. Once strategies are introduced, test each implementation against the common contract and verify the selection logic.
