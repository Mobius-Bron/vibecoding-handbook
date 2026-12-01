# 绞杀榕模式

<!-- id: design-strangler-fig | tags: design-pattern, project, delivery -->

[English](strangler-fig.en.md) · [返回目录](README.md)

## 适用场景

旧系统需要逐步替换，全面重写难以一次验证和切换。

## 示例

网关先将报表流量导向新模块，其他功能仍走旧系统。验证数据一致性后，逐批迁移后续用例。

## 取舍

两套实现并存会增加运维成本。先明确每一步的路由、数据归属、回滚和退役条件。

参考 [Martin Fowler, Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)。
