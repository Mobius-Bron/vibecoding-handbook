# 重试

<!-- id: design-retry | tags: design-pattern, project, reliability -->

[English](retry.en.md) · [返回目录](README.md)

## 适用场景

依赖可能暂时不可用，并且重复请求的效果可控。

## 示例

请求遇到暂时超时后，在总期限内按带抖动的退避计划有限重试。参数错误直接返回。

## 取舍

避免各层叠加重试放大流量。写操作先考虑幂等性，测试总超时和最大次数。

相关模式见[熔断器](circuit-breaker.zh-CN.md)、[幂等键](idempotency-key.zh-CN.md)。

参考 [Microsoft Azure, Retry](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)。
