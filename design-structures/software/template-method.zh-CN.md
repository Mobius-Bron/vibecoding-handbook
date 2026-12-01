# 模板方法

<!-- id: design-template-method | tags: design-pattern, software, behavioral -->

[English](template-method.en.md) · [返回目录](README.md)

## 适用场景

一族流程遵守相同执行顺序，仅部分步骤因实现而异。

## 示例

批量导入依次解析、验证和写入。基类固定顺序，子类实现不同字段的解析。

## 取舍

基类可维持流程约束，但继承会绑定扩展点。步骤需要动态组合时可考虑注入独立策略。

相关模式见[策略模式](../strategy-pattern.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
