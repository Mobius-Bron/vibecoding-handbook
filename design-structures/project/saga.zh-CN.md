# Saga 分布式事务

<!-- id: design-saga | tags: design-pattern, project, integration -->

[English](saga.en.md) · [返回目录](README.md)

## 适用场景

一个业务操作跨越多个数据归属方，每一方只能提交自己的本地事务。

## 示例

预约流程先预留时段，再登记权益。登记最终失败时，另一个本地操作释放已经预留的时段。步骤可以由协调器或事件订阅推进。

## 取舍

补偿可能与原动作不对称，也可能失败。需记录中间状态，设计可重试的补偿和人工恢复入口。

参考 [Microsoft Azure, Saga](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)。
