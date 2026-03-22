## SettingsExpander --- *namespace `SettingsExpander`*

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `Content` | :check_box: | Properties |
| `Header` | :check_box: | Properties |
| `Description` | :check_box: | Properties |
| `HeaderIcon` | :check_box: | Properties |
| `ItemsHeader` | :check_box: | Properties |
| `ItemsFooter` | :check_box: | Properties |
| `IsExpanded` | :check_box: | Properties |
| `Expanded` | :x: | Events |
| `Collapsed` | :x: | Events |
| `Items` | :check_box: | ItemsControl |
| `ItemsSource` | :check_box: | ItemsControl |
| `ItemTemplate` | :check_box: | ItemsControl |
| `ItemContainerStyleSelector` | :check_box: | ItemsControl |

See the same class in [Community Tookit](https://github.com/CommunityToolkit/Windows) for documentation.
![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/settings-expander.png)
Add this to `App.xaml` (UWP)
```xml
<Application.Resources>
    <controls:XamlControlsResources>
        <controls:XamlControlsResources.MergedDictionaries>
            <ResourceDictionary Source="ms-appx:///UWPPackage/SettingsCard_Resource.xaml"/>
            <ResourceDictionary Source="ms-appx:///UWPPackage/SettingsExpander_Resource.xaml"/>
            ...
        </controls:XamlControlsResources.MergedDictionaries>
    </controls:XamlControlsResources>
</Application.Resources>
```

> [!NOTE]
> For WinUI3, add `#include #include <winrt/Microsoft.UI.Xaml.Controls.AnimatedVisuals.h>` to your `pch.h`
