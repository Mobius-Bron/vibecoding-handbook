# 代理

<!-- id: design-proxy | tags: design-pattern, software, structural -->

[English](proxy.en.md) · [返回目录](README.md)

## 适用场景

调用者需要用同一接口访问目标，同时控制访问、加载时机或远程通信。

## 示例

图像代理保留可显示的尺寸信息，首次绘制时再读取实际位图。

## 取舍

接口看起来相同，响应时间、失败和副作用可能不同。调用约定要明确这些差异。

相关模式见[装饰器](decorator.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
