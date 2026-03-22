## SwitchPresenter

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `CurrentCase` | :white_check_mark: | `Case` property. |
| `SwitchCases` | :white_check_mark: | `CaseCollection` property. |
| `Value` | :white_check_mark: | `Object` property. |

Almost the same as community's `SwitchPresenter`. But lacking reflection in C++ means you need to explicitly write out the value type in xaml in `Case.Value` property.

For example, if you binding the `SwitchPresenter.Value` to a `Boolean`, you need to write the `Case.Value` to `<x:Boolean>True</x:String>`:
```xml
<essential:SwitchPresenter Value="{Binding IsOn, ElementName=LoadingState, Mode=OneWay}">
    <essential:Case>
        <essential:Case.Value>
            <x:Boolean>True</x:Boolean>
        </essential:Case.Value>
        <TextBlock Text="True value content">
    </essential:Case>
</essential:SwitchPresenter>
```
You should most likely use `Binding` instead of `x:Bind`, because when `{x:Bind}` is evaluated the controls are not finished loading, causing a crash
