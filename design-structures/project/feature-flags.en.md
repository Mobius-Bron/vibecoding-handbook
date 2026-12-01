# Feature Flags

<!-- id: design-feature-flags | tags: design-pattern, project, delivery -->

[简体中文](feature-flags.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when deployment and activation need separate timing or rollout by cohort.

## Example

Enable a new report for staff first. Expand after monitoring passes and remove the release flag and old path when stable.

## Trade-offs

Test both flag paths and record ownership and removal timing. Long-lived flags increase combinations and diagnosis costs.

Reference [Pete Hodgson, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html).
