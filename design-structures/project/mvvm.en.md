# Model–View–ViewModel

<!-- id: design-mvvm | tags: design-pattern, project, ui -->

[简体中文](mvvm.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a UI has several states and the framework supports observing or binding them.

## Example

A settings view binds form values, save commands, and errors from a ViewModel that calls application services and updates display state.

## Trade-offs

It isolates presentation logic for testing. Complex two-way bindings need clear update ordering, and ViewModels should avoid owning controls.

Related patterns include [Model–View–Controller](mvc.en.md).

Reference [Microsoft .NET, Model–View–ViewModel](https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm).
