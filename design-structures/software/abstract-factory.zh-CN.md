# 抽象工厂

<!-- id: design-abstract-factory | tags: design-pattern, software, creational -->

[English](abstract-factory.en.md) · [返回目录](README.md)

## 适用场景

需要按同一平台或主题创建一组能配合使用的对象。

## 示例

界面工厂提供创建按钮与对话框的方法。调用方选用深色或浅色工厂，组件自然来自同一套主题。

## 取舍

增加一套主题较容易。增加一种组件则需要修改工厂接口和各套实现。

相关模式见[工厂方法](factory-method.zh-CN.md)、[建造者](builder.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
