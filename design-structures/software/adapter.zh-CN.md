# 适配器

<!-- id: design-adapter | tags: design-pattern, software, structural -->

[English](adapter.en.md) · [返回目录](README.md)

## 适用场景

现有接口和调用方的约定不同，但两者能表达相同的业务操作。

## 示例

把外部地址服务的响应转换成项目的地址结果，并把超时翻译成统一的错误类型。

## 取舍

映射层便于替换服务，也要明确上游行为无法等价转换时怎么处理。

相关模式见[桥接](bridge.zh-CN.md)、[端口与适配器（六边形架构）](../project/ports-and-adapters.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
