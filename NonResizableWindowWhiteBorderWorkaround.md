## NonResizableWindowWhiteBorderWorkaround

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `Window` | :x: | `Microsoft.UI.Xaml.Window` property. |

WASDK 1.6 has [this issue](https://github.com/microsoft/microsoft-ui-xaml/issues/9978) that window has a white border when you `SetBorderAndTitleBar(false, false)`.
This controls helps to workaround it by providing a simple syntax you declare right in your window's first element's `Resource`
```xml
<Window ...>

    <StackPanel>
        <StackPanel.Resources>
            <essential:NonResizableWindowWhiteBorderWorkaround x:Name="Workaround" Window="{x:Bind}" />
        </StackPanel.Resources>
    </StackPanel>
</Window>
```

Before:

![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/non-resizable-window-white-border.png)

After:

![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/non-resizable-window-white-border-workaround.png)
