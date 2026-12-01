# 复现问题并验证回归

<!-- id: engineering-reproduce-and-test-regressions | tags: testing, debugging, regression -->

[English](reproduce-and-test-regressions.en.md) · [返回目录](README.md)

## 适用场景

缺陷可以通过某个用户操作、命令或输入稳定触发，需要证明修复确实覆盖了该路径。

## 示例

记录版本、前置条件、步骤、预期和实际结果。文件导入丢失最后一批时，用批大小为二、输入五条的样例复现，验证总共写入五条且最后一条存在。

## 要点

断言调用方可观察的行为。在修复前确认测试会因为同一个问题失败，修复后运行它及附近用例。涉及时间、并发或随机数时，把影响复现的条件记录下来。
