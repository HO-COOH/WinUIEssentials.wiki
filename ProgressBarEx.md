## ProgressBarEx --- *namespace `ProgressBarEx`*

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `HighColor` | :white_check_mark: | HighColor for the highlight color |
| `BaseColor` | :white_check_mark: | Base for the rest of the progress background color |
| `Percent` | :white_check_mark: | 0~100 |
| `Value` | :white_check_mark: | 0~1.0 |

A progress bar with animated highlight colors (and animated progress). Default to vista-like styles but also allows you to customize its color.

|Property| DependencyProperty? | Description
|---|---|---|
|HighColor | :white_check_mark: | the shimmer highlight color
|BaseColor | :white_check_mark: | the base background color of the finish part
|Background | :white_check_mark: | the color of the rest part
|Percent | :white_check_mark: | range: 0~100 
|Value | :white_check_mark: | normalized percent, range: 0.0~1.0

![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/progressbarex.gif)
Add this to `App.xaml` (UWP)
```xml
<Application.Resources>
    <controls:XamlControlsResources>
        <controls:XamlControlsResources.MergedDictionaries>
            <ResourceDictionary Source="ms-appx:///Glyphs.xaml"/>
            ...
        </controls:XamlControlsResources.MergedDictionaries>
    </controls:XamlControlsResources>
</Application.Resources>
```
