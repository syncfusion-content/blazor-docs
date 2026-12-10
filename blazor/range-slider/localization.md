---
layout: post
title: Localization in Blazor Range Slider | Syncfusion
description: Localize Blazor Range Slider tooltips and button titles using resource files, and apply culture settings for number formatting.
platform: Blazor
control: Range Slider
documentation: ug
---

# Localization in Blazor Range Slider

The [Blazor Range Slider](https://www.syncfusion.com/blazor-components/blazor-range-slider) component supports localization. The Range Slider localizes the **Increase** and **Decrease** button titles, and formats the tooltip and tick values according to the current culture.

## Localization using `.resx`

A resource file (.resx) is used to translate the static text of the Range Slider.

A resource file is an XML file that contains key-value pairs representing localized text. Refer to [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-11.0&viewFallbackFrom=aspnetcore-7.0) to learn how to configure and use localization in ASP.NET Core applications.

Add a `.resx` file to the [Resources](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization/provide-resources?view=aspnetcore-11.0) folder and enter the key value (Locale Keywords) in the **Name** column and the translated string in the **Value** column.

## Localization keys

The Range Slider uses the following keys from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `Slider_DecrementTitle` | Decrease |
| `Slider_IncrementTitle` | Increase |

N> Download the default and culture-specific resource files from the [blazor-locale](https://github.com/syncfusion/blazor-locale) repository. Update the resource files whenever you upgrade the Syncfusion® Blazor NuGet packages to avoid mismatched strings.

## Set up localization

Follow the [common Blazor localization guide](../common/localization) for resource placement, culture configuration, and registering `SyncfusionLocalizer`.

## Add Range Slider component

Add the Blazor Range Slider component to a Razor file. This guide uses a Blazor Web App with the **Auto** interactive render mode.

{% tabs %}

{% highlight razor tabtitle="Home.razor" %}

@page "/"
@rendermode InteractiveAuto
@using Syncfusion.Blazor.Inputs

<SfSlider @bind-Value="@value" ShowButtons="true">
    <SliderTooltip IsVisible="true" ShowOn="TooltipShowOn.Hover" Placement="TooltipPlacement.After"></SliderTooltip>
</SfSlider>

@code {
    int value = 30;
}

{% endhighlight %}

{% endtabs %}

## Run the application

Run the application using <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS) to display the Blazor Range Slider with the selected culture.

![Blazor Localization Range Slider component](./images/blazor-localization-rangeslider-component.webp)

## See also

* [Localization in Blazor components](../common/localization)
