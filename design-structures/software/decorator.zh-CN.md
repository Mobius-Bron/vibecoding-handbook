# 装饰器

<!-- id: design-decorator | tags: design-pattern, software, structural -->

[English](decorator.en.md) · [返回目录](README.md)

## 适用场景

需要按配置叠加行为，调用方仍使用共同接口。

## 示例

为文档读取器包上一层计时，再包上一层缓存。每一层实现相同的读取接口并委托给内层。

## 取舍

装饰顺序会改变语义。计时位于缓存内外时，统计的读取范围不同。

相关模式见[代理](proxy.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
