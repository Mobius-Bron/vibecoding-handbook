# 模块化单体

<!-- id: architecture-modular-monolith | tags: architecture, modules, deployment -->

[English](modular-monolith.en.md) · [返回目录](README.md)

## 适用场景

团队希望先以一个部署单元交付，同时让不同领域独立组织代码和数据访问。

## 示例

预约应用包含目录、预约和提醒模块。预约通过目录模块的公开接口读取可用时段。各模块负责解释和写入自己拥有的数据。通过依赖检查阻止绕过公开接口。

## 要点

一次部署可降低运行复杂度，模块会一起发布和扩缩容。若某个模块需要独立扩展或交付，先评估数据归属、调用与故障边界，再决定是否拆出。

模块内部职责可参考[分层架构](../design-structures/project/layered-architecture.zh-CN.md)。

参考 [Martin Fowler, Monolith First](https://martinfowler.com/bliki/MonolithFirst.html)。
