# 发布订阅

<!-- id: design-publish-subscribe | tags: design-pattern, project, integration -->

[English](publish-subscribe.en.md) · [返回目录](README.md)

## 适用场景

同一业务事件需要被多个独立处理方消费。

## 示例

课程发布后，搜索索引和通知模块各自订阅发布事件，按自己的节奏处理。

## 取舍

定义投递语义、顺序、重试和事件版本。需要强一致同步响应的步骤应单独设计。

相关模式见[观察者](../software/observer.zh-CN.md)、[事务发件箱](transactional-outbox.zh-CN.md)。

参考 [Microsoft Azure, Publish–Subscribe](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber)。
