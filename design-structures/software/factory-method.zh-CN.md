# 工厂方法

<!-- id: design-factory-method | tags: design-pattern, software, creational -->

[English](factory-method.en.md) · [返回目录](README.md)

## 适用场景

上层流程固定，流程中创建的产品类型由具体实现决定。

## 示例

导入基类负责读取和校验文件，把创建解析器留给 CSV 导入器和 JSON 导入器各自实现。

## 取舍

调用流程能复用，但用继承替换创建行为会增加子类。创建逻辑简单时可以注入一个函数。

相关模式见[抽象工厂](abstract-factory.zh-CN.md)、[依赖注入](../project/dependency-injection.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
