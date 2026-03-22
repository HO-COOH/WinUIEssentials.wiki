## SliderHelper

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `AcrylicWorkaround` | :white_check_mark: | Attached/static dependency property. |

The WinUI3's built-in `Slider` does not have Acrylic background on its tooltip. We fixed it for you. To use it, simply add `SliderHelper.AcrylicWorkaround="True"` as an attached property on your `Slider`.
```xml
<Slider
    Width="200"
    VerticalAlignment="Center"
    essential:SliderHelper.AcrylicWorkaround="True" />
```
|Before|After|
|------|-----|
|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/slider-original.png)|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/slider-fixed.png)|
