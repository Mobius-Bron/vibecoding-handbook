# Reproduce bugs and test for regressions

<!-- id: engineering-reproduce-and-test-regressions | tags: testing, debugging, regression -->

[简体中文](reproduce-and-test-regressions.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a bug can be reproduced by a user action, command, or input and the fix needs evidence on that path.

## Example

Record the version, prerequisites, steps, expected result, and actual result. If file import loses its final batch, reproduce it with five items in batches of two and assert all five are written, including the last.

## Details

Assert observable behavior. Before the fix, confirm the test fails for the same reason. Afterward, run it and adjacent cases. Record timing, concurrency, or randomness that affects reproduction.
