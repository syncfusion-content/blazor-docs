---
layout: post
title: Localization in Blazor Mention | Syncfusion
description: Localize the Blazor Mention no-records message using resource files and culture settings.
platform: Blazor
control: Mention
documentation: ug
---

# Localization in Blazor Mention

The [Blazor Mention](https://www.syncfusion.com/blazor-components/blazor-mention) component supports localization. The Mention component localizes the message shown in the suggestion popup when no items match the typed text.

## Localization Using `.resx`

Resource file (.resx) is used to translate the static text of the Range Slider.

A resource file is an XML file that contains key-value pairs representing localized text. Refer to [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-11.0&viewFallbackFrom=aspnetcore-7.0) to learn how to configure and use localization in ASP.NET Core applications.

Add `.resx` file to [Resources](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization/provide-resources?view=aspnetcore-11.0) folder and enter the key value (Locale Keywords) in the **Name** column and the translated string in the **Value** column.

## Localization keys

The Mention component uses the following key from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `Mention_NoRecordsTemplate` | No records found |

N> Download the default and culture-specific resource files from the [blazor-locale](https://github.com/syncfusion/blazor-locale) repository. Update the resource files whenever you upgrade the Syncfusion® Blazor NuGet packages to avoid mismatched strings.

## Set up localization

In this guide, we used Blazor Web App with **IneteractiveMode** as **Auto**

If you haven’t created your Blazor app yet, follow the [Blazor getting started guide](https://blazor.syncfusion.com/documentation/mention/getting-started-webapp) to create a project.

**Step 1: Adding culture-based .resx files**

Add the default `SfResources.resx` file and the culture-specific files (for example, `SfResources.de.resx`) to the **Resources** folder of the application, and set **Access Modifier** of `SfResources.resx` to **Public**.

**Step 2: Create localization service**

Create a class that implements [ISyncfusionStringLocalizer](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ISyncfusionStringLocalizer.html) and returns the `ResourceManager` of `SfResources`.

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

**Step 3: Configure `Program.cs`**

* Set the culture of the application
* Register services: Register the `SyncfusionLocalizer` and Blazor services in `~/Program.cs`.

{% tabs %}

{% highlight c# tabtitle="Program.cs" %}

using Syncfusion.Blazor;
using BlazorWebApp.Client;
using System.Globalization;

CultureInfo.DefaultThreadCurrentCulture = new CultureInfo("de-DE");
CultureInfo.DefaultThreadCurrentUICulture = new CultureInfo("de-DE");

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents()
    .AddInteractiveWebAssemblyComponents();
builder.Services.AddSyncfusionBlazor();
builder.Services.AddSingleton(typeof(ISyncfusionStringLocalizer), typeof(SyncfusionLocalizer));

{% endhighlight %}

{% endtabs %}

**Step 4: Update project file**

Add the following property to the project file (e.g., LocalizationSample.csproj):

{% tabs %}

{% highlight c# tabtitle=".csproj" %}

<PropertyGroup>
    <BlazorWebAssemblyLoadAllGlobalizationData>true</BlazorWebAssemblyLoadAllGlobalizationData>
</PropertyGroup>

{% endhighlight %}

{% endtabs %}

**Step 5: Add Mention component**

Open a Razor file and add the Blazor Mention component.

{% tabs %}

{% highlight razor tabtitle="Home.razor" %}

@page "/"
@rendermode InteractiveAuto
@using Syncfusion.Blazor.DropDowns

<div id="commentsMention" contenteditable="true" placeholder="Type @@ and tag country"></div>

<SfMention TItem="Country" DataSource="@Countries" Target="#commentsMention">
    <ChildContent>
        <MentionFieldSettings Text="Name"></MentionFieldSettings>
    </ChildContent>
</SfMention>

<style>

    #commentsMention {
        min-height: 100px;
        border: 1px solid #D7D7D7;
        width: 600px;
        font-size: 14px;
        padding: 8px;
        border-radius: 4px;
    }

    div#commentsMention[placeholder]:empty:before {
        content: attr(placeholder);
        color: #555;
    }

</style>

@code {

    public class Country {
        public string Name { get; set; } = string.Empty;
    }

    List<Country> Countries = new()
    {

    };

}

{% endhighlight %}

{% endtabs %}

**Step 6: Run the application**

Run the application using <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS) to display the Blazor Mention with the selected culture.

![Blazor Localization Mention component](./images/blazor-localization-mention-component.webp)

