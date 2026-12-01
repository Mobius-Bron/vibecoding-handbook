# 依赖注入

<!-- id: design-dependency-injection | tags: design-pattern, project, boundaries -->

[English](dependency-injection.en.md) · [返回目录](README.md)

## 适用场景

组件需要外部依赖，并希望在不同环境更换实现。

## 示例

邮件通知服务通过构造函数接收发送器。应用入口装配正式发送器，测试装配记录调用的实现。

## 取舍

关注依赖生命周期和资源释放。小项目可直接在入口手动构造，容器复杂度可以随项目增长再引入。

相关模式见[端口与适配器（六边形架构）](ports-and-adapters.zh-CN.md)。

参考 [Martin Fowler, Dependency Injection](https://martinfowler.com/articles/injection.html)。
