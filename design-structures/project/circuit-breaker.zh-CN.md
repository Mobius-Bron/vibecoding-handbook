# 熔断器

<!-- id: design-circuit-breaker | tags: design-pattern, project, reliability -->

[English](circuit-breaker.en.md) · [返回目录](README.md)

## 适用场景

依赖持续失败或超时，继续调用会占用资源并放大故障。

## 示例

连续失败达到阈值后打开熔断器，后续请求快速失败。冷却后允许少量探测，再决定是否恢复。

## 取舍

按依赖设置阈值并记录状态变化。静态阈值可能误判流量突变，快速失败仍需让调用方处理。

相关模式见[重试](retry.zh-CN.md)。

参考 [Microsoft Azure, Circuit Breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)。
