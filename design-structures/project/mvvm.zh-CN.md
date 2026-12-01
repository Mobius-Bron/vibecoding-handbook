# MVVM

<!-- id: design-mvvm | tags: design-pattern, project, ui -->

[English](mvvm.en.md) · [返回目录](README.md)

## 适用场景

界面有多种状态，且框架支持状态绑定或观察。

## 示例

设置页视图绑定 ViewModel 的表单值、保存命令和错误提示，ViewModel 调用应用服务并更新显示状态。

## 取舍

便于独立测试显示逻辑。复杂双向绑定需要控制更新时序，并避免 ViewModel 持有具体控件。

相关模式见[MVC](mvc.zh-CN.md)。

参考 [Microsoft .NET, Model–View–ViewModel](https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm)。
