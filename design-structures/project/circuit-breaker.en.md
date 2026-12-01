# Circuit Breaker

<!-- id: design-circuit-breaker | tags: design-pattern, project, reliability -->

[简体中文](circuit-breaker.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when sustained dependency failures would otherwise consume resources and spread.

## Example

Open the breaker after a threshold, fail fast for subsequent requests, then allow a few probes after cooldown before recovering.

## Trade-offs

Tune thresholds by dependency and observe state changes. Spikes can trigger false positives, and callers still need failure handling.

Related patterns include [Retry](retry.en.md).

Reference [Microsoft Azure, Circuit Breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker).
