# 功能开关

<!-- id: design-feature-flags | tags: design-pattern, project, delivery -->

[English](feature-flags.en.md) · [返回目录](README.md)

## 适用场景

功能部署与启用需要分开，或需要按群体控制发布。

## 示例

新报表先对内部用户打开。监控通过后扩大覆盖，稳定后删除发布开关和旧分支。

## 取舍

测试开关两侧并记录负责人和移除时机。长期叠加的开关会增加组合和排障成本。

参考 [Pete Hodgson, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)。
