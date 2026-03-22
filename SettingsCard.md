## SettingsCard --- *namespace `SettingsCard`*

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `Header` | :white_check_mark: | properties |
| `Description` | :white_check_mark: | properties |
| `HeaderIcon` | :white_check_mark: | properties |
| `ActionIcon` | :white_check_mark: | properties |
| `ActionIconToolTip` | :white_check_mark: | properties |
| `IsClickEnabled` | :white_check_mark: | properties |
| `IsActionIconVisible` | :white_check_mark: | properties |
| `ContentAlignment` | :white_check_mark: | properties |

See the same class in [Community Tookit](https://github.com/CommunityToolkit/Windows) for documentation.
- Add this to `App.xaml` (UWP)
```xml
<Application.Resources>
    <controls:XamlControlsResources>
        <controls:XamlControlsResources.MergedDictionaries>
            <ResourceDictionary Source="ms-appx:///UWPPackage/SettingsCard_Resource.xaml"/>
            ...
        </controls:XamlControlsResources.MergedDictionaries>
    </controls:XamlControlsResources>
</Application.Resources>
```

> [!NOTE]
> For WinUI3, add `#include #include <winrt/Microsoft.UI.Xaml.Controls.AnimatedVisuals.h>` to your `pch.h`
