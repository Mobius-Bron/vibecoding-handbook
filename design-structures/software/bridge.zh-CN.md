# 桥接

<!-- id: design-bridge | tags: design-pattern, software, structural -->

[English](bridge.en.md) · [返回目录](README.md)

## 适用场景

对象有两条独立变化的维度，组合数量随两者相乘。

## 示例

将消息类型与传输渠道分开。普通提醒和摘要通知都委托邮件或站内消息发送器。

## 取舍

两边可以独立扩展，也多了一层组合与接口。只有一条维度在变化时可以先简化。

相关模式见[适配器](adapter.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
