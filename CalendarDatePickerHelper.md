## CalendarDatePickerHelper

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `AcrylicWorkaround` | :white_check_mark: | Attached/static dependency property. |

The WinUI3's built-in `TimePickerHelper` does not have Acrylic background. We fixed it for you. To use it, simply add `TimePickerHelper.AcrylicWorkaround="True"` as an attached property on your `TimePickerHelper`.
```xml
<CalendarDatePicker
    essential:CalendarDatePickerHelper.AcrylicWorkaround="True"
    Header="Calendar"
    PlaceholderText="Pick a date" />
```
|Before|After|
|------|-----|
|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/calendardatepicker-original.png)|![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/calendardatepicker-fixed.png)|
