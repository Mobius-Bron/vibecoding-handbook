# 数据传输对象

<!-- id: design-data-transfer-object | tags: design-pattern, project, data -->

[English](data-transfer-object.en.md) · [返回目录](README.md)

## 适用场景

跨进程或接口边界需要稳定的数据形状。

## 示例

订单列表接口返回编号和状态 DTO，内部模型可以演进，输出仍按公开字段生成。

## 取舍

为字段变更定义兼容策略。DTO 要映射和测试，边界简单且模型已经适合传输时，避免多层重复拷贝。

参考 [Martin Fowler, Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html)。
