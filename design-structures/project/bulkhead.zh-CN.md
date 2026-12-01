# 舱壁隔离

<!-- id: design-bulkhead | tags: design-pattern, project, reliability -->

[English](bulkhead.en.md) · [返回目录](README.md)

## 适用场景

一类请求或依赖可能耗尽共享资源，影响原本独立的工作。

## 示例

报表生成和在线查询分别使用独立的并发配额和有界队列。报表排满时依照策略限流，查询仍有容量。

## 取舍

容量隔离会降低空闲资源的利用率。根据实测需求分配配额，并为每个隔离区监控等待时间和拒绝量。

参考 [Microsoft Azure, Bulkhead](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead)。
