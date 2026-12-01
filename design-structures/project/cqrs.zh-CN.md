# 命令查询职责分离（CQRS）

<!-- id: design-cqrs | tags: design-pattern, project, data -->

[English](cqrs.en.md) · [返回目录](README.md)

## 适用场景

写入需要表达复杂业务约束，读取需要不同形状或性能策略。

## 示例

课程报名命令验证名额后写入，列表查询使用预聚合视图。读写模型也可以共享数据库。

## 取舍

分开读写模型会增加实现和排查成本。若采用异步投影，应明确数据延迟和读己之写的体验。

相关模式见[旁路缓存](cache-aside.zh-CN.md)。

参考 [Microsoft Azure, Command Query Responsibility Segregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)。
