## SettingsCard --- *namespace `SettingsCard`*

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `Header` | :check_box: | properties |
| `Description` | :check_box: | properties |
| `HeaderIcon` | :check_box: | properties |
| `ActionIcon` | :check_box: | properties |
| `ActionIconToolTip` | :check_box: | properties |
| `IsClickEnabled` | :check_box: | properties |
| `IsActionIconVisible` | :check_box: | properties |
| `ContentAlignment` | :check_box: | properties |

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
