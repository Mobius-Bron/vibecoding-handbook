# 服务层

<!-- id: design-service-layer | tags: design-pattern, project, boundaries -->

[English](service-layer.en.md) · [返回目录](README.md)

## 适用场景

同一业务用例可能由页面、接口和后台任务共同触发。

## 示例

确认预约服务统一协调权限、领域规则、持久化和事务结果，外部入口只负责转换参数。

## 取舍

按用例定义入口。服务层适合协调事务，复杂的业务约束可保留在负责这些约束的领域对象中。

相关模式见[工作单元](unit-of-work.zh-CN.md)、[仓储](repository.zh-CN.md)。

参考 [Martin Fowler, Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html)。
