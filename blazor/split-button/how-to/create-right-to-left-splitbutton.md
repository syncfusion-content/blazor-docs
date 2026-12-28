---
layout: post
title: How to enable right-to-left Blazor Split Button | Syncfusion
description: Enable right-to-left rendering in Blazor Split Button by setting the EnableRtl property to true for RTL languages.
platform: Blazor
control: Split Button
documentation: ug
---

# Create a right-to-left Split Button

## Overview

Right-to-left (RTL) rendering changes the [Blazor Split Button](https://www.syncfusion.com/blazor-components/blazor-split-button)'s text direction and layout so its content and popup are appropriate for languages written from right to left, such as Arabic and Hebrew. Use RTL when the control is part of an RTL interface; the primary action and its dropdown should follow the same direction.

## Configuration

Set the [EnableRtl](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_EnableRtl) property to `true` to enable RTL rendering. It is a Boolean and defaults to `false`.

| Property | Purpose |
| --- | --- |
| [EnableRtl](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_EnableRtl) | Enables RTL layout and text direction for this Split Button and its popup. |
| [Content](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_Content) | Sets the text shown on the primary button. Supply the localized label for the selected language. |
| [IconCss](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_IconCss) | Applies CSS icon classes to the primary button. Use an icon class available in the application's loaded icon styles. |

## Example

The following example switches between English and Arabic labels. Updating the bound `IsRightToLeft` value causes Blazor to render the component with the selected direction. In an application, derive that value and the text from the active culture or localization service instead of a sample toggle.

```cshtml
@using Syncfusion.Blazor.SplitButtons

<button @onclick="ToggleLanguage">Switch interface language</button>

<SfSplitButton Content="@SaveText"
               IconCss="e-icons e-save"
               EnableRtl="@IsRightToLeft">
    <DropDownMenuItems>
        <DropDownMenuItem Text="@SaveAsText"></DropDownMenuItem>
        <DropDownMenuItem Text="@SaveAndCloseText"></DropDownMenuItem>
    </DropDownMenuItems>
</SfSplitButton>

@code {
    private bool IsRightToLeft { get; set; }

    private string SaveText => IsRightToLeft ? "حفظ" : "Save";
    private string SaveAsText => IsRightToLeft ? "حفظ باسم" : "Save as";
    private string SaveAndCloseText => IsRightToLeft ? "حفظ وإغلاق" : "Save and close";

    private void ToggleLanguage()
    {
        IsRightToLeft = !IsRightToLeft;
    }
}
```

![Right to Left in Blazor Split Button](./../images/blazor-splitbutton-right-to-left.webp)

## Real-world usage scenario

In an enterprise application used by Arabic- and Hebrew-speaking teams, read the current UI culture when rendering the page. Bind `EnableRtl` to the culture's direction and localize `Content` and each popup item's `Text` from the same resource set. This keeps the button, popup, and action labels consistent when users switch languages.
