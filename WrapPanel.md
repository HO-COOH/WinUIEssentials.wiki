## WrapPanel

## Properties (WinUI3 IDL)

| Name | IsDependencyProperty | Description |
|---|---|---|
| `HorizontalSpacing` | :white_check_mark: | `Double` property. |
| `VerticalSpacing` | :white_check_mark: | `Double` property. |
| `Orientation` | :white_check_mark: | `Microsoft.UI.Xaml.Controls.Orientation` property. |

A panel that position child elements from left to right first then wrap to new row when the width is not enough.
Switching orientation to position child elements from top to bottom first then wrap to new column when the height is not enough.

A better implementation to community toolkit that does NOT crash!

Usage:
```xml
 <ListView ItemsSource="{x:Bind WrapPanelCollection, Mode=OneWay}">
    <ListView.ItemsPanel>
        <ItemsPanelTemplate>
            <essential:WrapPanel x:Name="sampleWrapPanel" />
        </ItemsPanelTemplate>
    </ListView.ItemsPanel>
</ListView>
```

![](https://raw.githubusercontent.com/HO-COOH/WinUIEssentials/master/assets/wrappanel.gif)
