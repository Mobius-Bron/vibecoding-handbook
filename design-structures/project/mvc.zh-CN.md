# MVC

<!-- id: design-mvc | tags: design-pattern, project, ui -->

[English](mvc.en.md) · [返回目录](README.md)

## 适用场景

交互和业务数据变化需要由不同部件处理。

## 示例

在课程检索页面，控制器解析筛选请求，模型负责课程数据与规则，视图呈现结果。

## 取舍

框架对三者的分工可能不同。明确请求转换和展示逻辑的边界，避免控制器积累业务规则。

相关模式见[MVVM](mvvm.zh-CN.md)。

参考 [Martin Fowler, Model–View–Controller](https://martinfowler.com/eaaCatalog/modelViewController.html)。
