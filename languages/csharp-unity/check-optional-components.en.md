# Check optional components before use

<!-- id: unity-check-optional-components | tags: csharp, unity, components, validation -->

[简体中文](check-optional-components.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use this when a script runs on several GameObject variants and some lack a component. Check that lookup succeeded before accessing the returned component.

## Example

For an optional highlight, call `TryGetComponent<Outline>(out var outline)` first. Update `outline.enabled` on success and skip the hint otherwise. `Outline` is a component type provided by the project.

## Details

Report a configuration error for a missing required component. A component cached across frames still needs the appropriate engine lifetime check when used later.

See also [checking whether a Unity object is still available](unity-object-null-checks.en.md).

Reference [Unity, Component.TryGetComponent](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Component.TryGetComponent.html).
