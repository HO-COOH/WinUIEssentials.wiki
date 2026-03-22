## SettingsExpander --- *namespace `SettingsExpander`*

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `Content` | :white_check_mark: | Properties |
| `Header` | :white_check_mark: | Properties |
| `Description` | :white_check_mark: | Properties |
| `HeaderIcon` | :white_check_mark: | Properties |
| `ItemsHeader` | :white_check_mark: | Properties |
| `ItemsFooter` | :white_check_mark: | Properties |
| `IsExpanded` | :white_check_mark: | Properties |
| `Expanded` | :x: | Events |
| `Collapsed` | :x: | Events |
| `Items` | :white_check_mark: | ItemsControl |
| `ItemsSource` | :white_check_mark: | ItemsControl |
| `ItemTemplate` | :white_check_mark: | ItemsControl |
| `ItemContainerStyleSelector` | :white_check_mark: | ItemsControl |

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
