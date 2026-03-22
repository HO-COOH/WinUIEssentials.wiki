## CommandBarHelper

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `AcrylicWorkaround` | :white_check_mark: | Attached/static dependency property. |

The WinUI3's built-in `CommandBar` does not have Acrylic background. We fixed it for you. To use it, simply add `CommandBarHelper.AcrylicWorkaround="True"` as an attached property on your `CommandBar`.
```xml
<CommandBar essential:CommandBarHelper.AcrylicWorkaround="True">
    <AppBarButton Icon="Add" Label="Add"/>
    <AppBarButton Icon="Edit" Label="Edit"/>
    <AppBarButton Icon="Delete" Label="Delete"/>
</CommandBar>
```
|Before|After|
|------|-----|
|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/commandbar-original.png)|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/commandbar-fixed.png)|
