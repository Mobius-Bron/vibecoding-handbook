# 端口与适配器（六边形架构）

<!-- id: design-ports-and-adapters | tags: design-pattern, project, boundaries -->

[English](ports-and-adapters.en.md) · [返回目录](README.md)

## 适用场景

业务需要独立于界面、存储和供应商 API 演进。

## 示例

核心定义预约操作和可用时段接口。HTTP 适配器调用操作，数据库适配器实现时段查询。测试用内存实现。

## 取舍

以实际测试边界和变化点定义端口。为每个简单函数建接口会增加组装与导航成本。

相关模式见[分层架构](layered-architecture.zh-CN.md)、[适配器](../software/adapter.zh-CN.md)、[依赖注入](dependency-injection.zh-CN.md)。

参考 [Alistair Cockburn, Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)。
