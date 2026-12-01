# Code review checklist

<!-- id: engineering-code-review-checklist | tags: review, testing -->

[简体中文](code-review-checklist.zh-CN.md) · [Back to index](README.md#english)

Use these three questions to review the implementation and verification evidence for a feature change or bug fix.

1. **Requirement**. Does the normal entry point behave as requested? Do existing callers need to change?
2. **Edge cases and failures**. What happens with empty input, invalid parameters, or partial failure? Could a retry apply the same data change twice?
3. **Verification**. Do tests cover the paths affected by the change? How can someone reproduce the verification?

For example, when reviewing a file import, use a small file to check the success path, use a file with an invalid row to check the error, and verify the effect of importing the same file again against the requirement.
