# 建造者

<!-- id: design-builder | tags: design-pattern, software, creational -->

[English](builder.en.md) · [返回目录](README.md)

## 适用场景

对象有多项可选配置，或者必须在组装完成后才能验证组合约束。

## 示例

报表构造器逐项接收列、过滤条件和分页配置，在 build 时验证列名并产出完整报表定义。

## 取舍

构造器能集中校验，也会增加一个可变的组装对象。少量固定参数可以直接用构造函数。

相关模式见[抽象工厂](abstract-factory.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
