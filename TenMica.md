## TenMica

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `BindThemeTo` | :x: | Directly binding to Element.ActualTheme does not work in C++ due to https://github.com/microsoft/microsoft-ui-xaml/issues/10390 Microsoft.UI.Xaml.ElementTheme ActualTheme; static Microsoft.UI.Xaml.DependencyProperty ActualThemeProperty{ get; }; So we bind to an Element instead |

Simulated [Mica effect](https://learn.microsoft.com/en-us/windows/apps/design/style/mica) for Windows 10 (that also works on Windows 11 if you want to force the effect even when the user disabled it in system settings). 
This is a drop-in replacement for WinUI3's built-in `MicaBackdrop`, and it automatically handles:
- Cross-screen window moving with different dpi
- Wallpaper changes
- Theme changes
- Monitor changes
- GPU driver reset / GPU changes
- Works with software (no GPU) and hardware rendering

```xml
<Window ...>
    <Window.SystemBackdrop>
        <essential:TenMicaBackdrop BindThemeTo="{x:Bind RootGrid}" EnableWhenInactive="{x:Bind EnableInactiveSwitch.IsOn, Mode=OneWay}" />
    </Window.SystemBackdrop>

    ...
</Window>
```

|Light|Dark|
|-----|----|
|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/tenmica-light.png)|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/tenmica-dark.png)|
