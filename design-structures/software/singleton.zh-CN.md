# 单例

<!-- id: design-singleton | tags: design-pattern, software, creational -->

[English](singleton.en.md) · [返回目录](README.md)

## 适用场景

确实需要某个作用域内唯一的实例，并希望让调用者访问它。

## 示例

应用启动时创建一个进程级遥测调度器，由入口负责关闭。其他模块复用这个实例。

## 取舍

明确唯一性的边界、初始化和释放顺序。隐藏的全局依赖会增加测试隔离和替换实例的成本。

相关模式见[依赖注入](../project/dependency-injection.zh-CN.md)。

参考 [Design Patterns, Addison-Wesley](https://www.informit.com/store/design-patterns-elements-of-reusable-object-oriented-9780201633610)。
