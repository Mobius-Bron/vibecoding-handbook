# 中介者

<!-- id: design-mediator | tags: design-pattern, software, behavioral -->

[English](mediator.en.md) · [返回目录](README.md)

## 适用场景

多个对象彼此协调，逻辑散在多条互相调用的路径上。

## 示例

设置窗口的中介者处理表单输入，统一决定预览、保存按钮和错误提示的状态。

## 取舍

可集中协调规则。要限制它的职责，避免把各对象的内部业务都搬到中介者。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
