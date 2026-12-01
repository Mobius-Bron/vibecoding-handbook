# 事件队列

<!-- id: design-event-queue | tags: design-pattern, game, interaction -->

[English](event-queue.en.md) · [返回目录](README.md)

## 适用场景

事件产生和处理的时机不同，处理器需要在安全阶段统一消费。

## 示例

碰撞阶段记录拾取事件，模拟步尾处理库存和反馈。事件携带标识和必要的值，避免引用随后销毁的对象。

## 取舍

定义顺序、容量、处理阶段和重复事件行为。短路径上立即调用足够时，可省掉队列。

相关模式见[观察者](../software/observer.zh-CN.md)。

参考 [Robert Nystrom, Game Programming Patterns](https://github.com/munificent/game-programming-patterns/blob/master/book/event-queue.markdown)。
