# 服务定位器

<!-- id: design-service-locator | tags: design-pattern, game, composition -->

[English](service-locator.en.md) · [返回目录](README.md)

## 适用场景

引擎或插件边界限制了构造时的依赖传递，而多个调用方需要获取同一种运行服务。

## 示例

为音频提供一个范围明确的服务注册表。生产环境启动时注册音频输出，测试注册记录请求的实现。关卡专用服务按关卡处理注册和卸载。

## 取舍

查询会隐藏依赖，且可能受初始化顺序影响。处理服务缺失和关闭顺序。能直接传入依赖时，更容易跟踪和测试。

参考 [Robert Nystrom, Service Locator](https://github.com/munificent/game-programming-patterns/blob/master/book/service-locator.markdown)。
