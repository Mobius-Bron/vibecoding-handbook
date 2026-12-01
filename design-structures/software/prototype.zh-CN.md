# 原型

<!-- id: design-prototype | tags: design-pattern, software, creational -->

[English](prototype.en.md) · [返回目录](README.md)

## 适用场景

同类对象初始化较繁琐，且常从一个已有配置派生。

## 示例

克隆一份通知规则模板，再替换触发阈值。规则的可变条件列表按实例复制，共享只读字典。

## 取舍

复制前定义深浅拷贝、身份和外部资源的处理。拷贝含连接或线程的对象尤其容易留下共享引用。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
