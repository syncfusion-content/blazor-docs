---
layout: post
title: Localization in Blazor Range Slider | Syncfusion
description: Localize Blazor Range Slider tooltips and button titles using resource files, and apply culture settings for number formatting.
platform: Blazor
control: Range Slider
documentation: ug
---

# Localization in Blazor Range Slider

The [Blazor Range Slider](https://www.syncfusion.com/blazor-components/blazor-range-slider) component supports localization. The Range Slider localizes the **Increase** and **Decrease** button titles, and formats the tooltip and tick values according to the current culture. Localization uses the common Syncfusion® Blazor localization infrastructure, in which the component reads its UI strings from a shared resource file (`SfResources.resx`) through the `ISyncfusionStringLocalizer` service.

## Localization keys

The Range Slider uses the following keys from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `Slider_DecrementTitle` | Decrease |
| `Slider_IncrementTitle` | Increase |

N> Download the default and culture-specific resource files from the [blazor-locale](https://github.com/syncfusion/blazor-locale) repository. Update the resource files whenever you upgrade the Syncfusion® Blazor NuGet packages to avoid mismatched strings.

## Set up localization

1. Add the default `SfResources.resx` file and the culture-specific files (for example, `SfResources.de.resx`) to the **Resources** folder of the application, and set **Access Modifier** of `SfResources.resx` to **Public**.
2. Create a class that implements `ISyncfusionStringLocalizer` and returns the `ResourceManager` of `SfResources`.

{% tabs %}

{% highlight c# tabtitle="SyncfusionLocalizer.cs" %}

using Syncfusion.Blazor;

public class SyncfusionLocalizer : ISyncfusionStringLocalizer
{
    public string GetText(string key)
    {
        return this.ResourceManager.GetString(key);
    }

    public System.Resources.ResourceManager ResourceManager
    {
        get
        {
            // Replace the ApplicationNamespace with your application name.
            return ApplicationNamespace.Resources.SfResources.ResourceManager;
        }
    }
}

{% endhighlight %}

{% endtabs %}

3. Register the localizer and the Syncfusion® Blazor services in the **Program.cs** file.

{% tabs %}

{% highlight c# tabtitle="Program.cs" %}

using Syncfusion.Blazor;

builder.Services.AddSyncfusionBlazor();
builder.Services.AddSingleton(typeof(ISyncfusionStringLocalizer), typeof(SyncfusionLocalizer));

{% endhighlight %}

{% endtabs %}

4. Set the application culture, for example by using `CultureInfo.DefaultThreadCurrentCulture` and `CultureInfo.DefaultThreadCurrentUICulture` in **Program.cs**. To switch the culture at runtime, see [Dynamically set the culture](https://blazor.syncfusion.com/documentation/common/localization#dynamically-set-the-culture).

## Customize the strings in a .resx file

Override the text for a key in the culture-specific file. The following example shows the `Slider_IncrementTitle` entry in `SfResources.de.resx`.

{% tabs %}

{% highlight xml tabtitle="SfResources.de.resx" %}

<data name="Slider_IncrementTitle" xml:space="preserve">
  <value>Aumentar</value>
</data>

{% endhighlight %}

{% endtabs %}

Values and ticks are formatted by using the current culture, so the decimal separator changes with the culture (for example, `1,5` for `de-DE`).

## Expected behavior

* When the current UI culture has a matching `.resx` file, the component displays the translated strings.
* When a key is missing from the culture-specific file, the string from the default `SfResources.resx` file (English) is used.
* The `Decrease` and `Increase` titles are applied to the slider buttons, and are visible when [`ShowButtons`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Inputs.SfSlider-1.html) is enabled.

