# 观察者

<!-- id: design-observer | tags: design-pattern, software, behavioral -->

[English](observer.en.md) · [返回目录](README.md)

## 适用场景

状态变化需要通知多个动态加入或离开的订阅者。

## 示例

库存变化后通知列表视图和预警组件。组件销毁时解除订阅。

## 取舍

约定通知顺序、订阅生命周期和生产者是否等待回调。回调内再次修改状态时要考虑重入。

相关模式见[发布订阅](../project/publish-subscribe.zh-CN.md)、[事件队列](../game/event-queue.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
