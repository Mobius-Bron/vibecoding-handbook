# 策略模式

<!-- id: design-strategy-pattern | tags: design-pattern, strategy, composition -->

[English](strategy-pattern.en.md) · [返回目录](README.md)

当一个流程有多种可替换的实现，而且可以约定共同的输入和输出时，可以把变化的部分抽成策略，由调用方按需求选择。

## 示例

报表导出流程负责加载并验证报表数据。CSV 和 JSON 导出器各自实现 `serialize(report)`，把同一份数据转换成相应内容。调用方根据请求的格式选择导出器，导出流程调用选中的实现并返回结果。

## 取舍

适合有多个实现、各自会独立变化且输入输出约定稳定的场景。实现只有一种、分支也很短时，直接实现通常更清楚。引入策略后，需要测试每个实现是否遵守共同约定，也要测试选用实现的规则。
