## NavigationViewHelper

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `AcrylicWorkaround` | :white_check_mark: | Attached/static dependency property. |
| `ClipToBounds` | :white_check_mark: | Attached/static dependency property. |

The WinUI3's built-in `NavigationView` does not have Acrylic background with the dropdown menu and the overflow menu when it's at top. We fixed it for you. To use it, simply add `TimePickerHelper.AcrylicWorkaround="True"` as an attached property on your `NavigationView` when it has `PaneDisplayMode="Top"`.
```xml
<NavigationView
    ...
    essential:NavigationViewHelper.AcrylicWorkaround="True"
    PaneDisplayMode="Top">

    ...Other contents...
</NavigationView>
```
|Before|After|
|------|-----|
|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/navigationview-original.png)|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/navigationview-fixed.png)|
