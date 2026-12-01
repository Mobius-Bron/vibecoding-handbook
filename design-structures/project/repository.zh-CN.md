# 仓储

<!-- id: design-repository | tags: design-pattern, project, data -->

[English](repository.en.md) · [返回目录](README.md)

## 适用场景

领域对象需要按业务语义查询和保存，并希望封装存储细节。

## 示例

预约仓储提供按日期查找待确认预约的方法，应用服务通过它读取预约集合。

## 取舍

用用例需要的查询定义边界。为每张表加一套通用 CRUD 包装往往只有转发，也会隐藏真实查询代价。

相关模式见[工作单元](unit-of-work.zh-CN.md)。

参考 [Martin Fowler, Repository](https://martinfowler.com/eaaCatalog/repository.html)。
