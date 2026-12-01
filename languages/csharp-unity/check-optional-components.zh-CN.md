# 使用前确认可选组件存在

<!-- id: unity-check-optional-components | tags: csharp, unity, components, validation -->

[English](check-optional-components.en.md) · [返回目录](README.md)

## 适用场景

同一脚本可挂在多种 GameObject 上，只有部分对象装有某个组件。先确认查找成功，再访问返回的组件。

## 示例

可选的轮廓提示可以先调用 `TryGetComponent<Outline>(out var outline)`。返回成功时更新 `outline.enabled`，找不到时跳过提示。这里的 `Outline` 是项目提供的组件类型。

## 要点

必需组件缺失时，应报告配置错误。跨帧缓存组件后，再次使用时仍应按引擎对象生命周期判断有效性。

相关写法见[检查 Unity 对象是否仍可用](unity-object-null-checks.zh-CN.md)。

参考 [Unity, Component.TryGetComponent](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Component.TryGetComponent.html)。
