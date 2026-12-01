# 幂等键

<!-- id: design-idempotency-key | tags: design-pattern, project, reliability -->

[English](idempotency-key.en.md) · [返回目录](README.md)

## 适用场景

客户端可能在未收到响应时重试有副作用的请求。

## 示例

创建报表时，服务原子地记录请求键和执行结果，重复键返回已有结果。若同一个键携带不同参数，则按约定拒绝。

## 取舍

定义键的作用域和保存期限，并处理同时到达的重复请求。对外部副作用也要提供恢复或去重机制。

相关模式见[重试](retry.zh-CN.md)、[事务发件箱](transactional-outbox.zh-CN.md)。

参考 [Stripe, Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)。
