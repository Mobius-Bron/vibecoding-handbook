# 事务发件箱

<!-- id: design-transactional-outbox | tags: design-pattern, project, integration -->

[English](transactional-outbox.en.md) · [返回目录](README.md)

## 适用场景

保存业务数据后必须发送事件，数据库和消息系统无法用同一事务提交。

## 示例

在同一数据库事务保存预约和待发事件。转发进程扫描发件箱，发布事件后更新发送状态。

## 取舍

发布成功但标记失败会带来重复。为事件分配稳定 ID，让消费者去重，并监控积压。

相关模式见[幂等键](idempotency-key.zh-CN.md)、[发布订阅](publish-subscribe.zh-CN.md)。

参考 [Microsoft Azure, Transactional Outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)。
