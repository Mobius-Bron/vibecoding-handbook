# 事件溯源

<!-- id: design-event-sourcing | tags: design-pattern, project, data -->

[English](event-sourcing.en.md) · [返回目录](README.md)

## 适用场景

业务需要追溯发生过的更改，并支持由事件重建状态。

## 示例

预约系统将提交、确认和取消作为不可变事件写入。读取状态时，可以重放预约的事件流，或者使用由事件生成的查询视图。

## 取舍

事件版本演进、重放成本和隐私删除都要提前考虑。事务发件箱负责可靠投递，而事件溯源决定系统用什么记录作为状态来源。

参考 [Microsoft Azure, Event Sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)。
