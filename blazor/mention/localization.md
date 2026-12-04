---
layout: post
title: Localization in Blazor Mention | Syncfusion
description: Localize the Blazor Mention no-records message using resource files and culture settings.
platform: Blazor
control: Mention
documentation: ug
---

# Localization in Blazor Mention

The [Blazor Mention](https://www.syncfusion.com/blazor-components/blazor-mention) component supports localization. The Mention component localizes the message shown in the suggestion popup when no items match the typed text. Localization uses the common Syncfusion® Blazor localization infrastructure, in which the component reads its UI strings from a shared resource file (`SfResources.resx`) through the `ISyncfusionStringLocalizer` service.

## Localization keys

The Mention component uses the following key from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `Mention_NoRecordsTemplate` | No records found |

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

Override the text for a key in the culture-specific file. The following example shows the `Mention_NoRecordsTemplate` entry in `SfResources.de.resx`.

{% tabs %}

{% highlight xml tabtitle="SfResources.de.resx" %}

<data name="Mention_NoRecordsTemplate" xml:space="preserve">
  <value>Keine Einträge gefunden</value>
</data>

{% endhighlight %}

{% endtabs %}


## Expected behavior

* When the current UI culture has a matching `.resx` file, the component displays the translated strings.
* When a key is missing from the culture-specific file, the string from the default `SfResources.resx` file (English) is used.
* The localized message is displayed only when no items match and a [NoRecordsTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfMention-1.html) is not defined. A custom template overrides the localized string.

## See also

* [Accessibility](./accessibility)
