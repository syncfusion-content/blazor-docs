---
layout: post
title: Localization in Blazor Mention | Syncfusion
description: Learn how to localize the Blazor Mention no-records message using resource files and culture settings for multilingual applications.
platform: Blazor
control: Mention
documentation: ug
---

# Localization in Blazor Mention

The [Blazor Mention](https://www.syncfusion.com/blazor-components/blazor-mention) component supports localization. The Mention component localizes the message shown in the suggestion popup when no items match the typed text.

## Localization using `.resx`

A resource file (.resx) is used to translate the static text of the Mention.

A resource file is an XML file that contains key-value pairs representing localized text. Refer to [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-11.0&viewFallbackFrom=aspnetcore-7.0) to learn how to configure and use localization in ASP.NET Core applications.

Add a `.resx` file to the [Resources](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization/provide-resources?view=aspnetcore-11.0) folder and enter the key value (Locale Keywords) in the **Name** column and the translated string in the **Value** column.

## Localization keys

The Mention component uses the following key from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `Mention_NoRecordsTemplate` | No records found |

N> Download the default and culture-specific resource files from the [blazor-locale](https://github.com/syncfusion/blazor-locale) repository. Update the resource files whenever you upgrade the Syncfusion® Blazor NuGet packages to avoid mismatched strings.

## Set up localization

Follow the [common Blazor localization guide](../common/localization) for resource placement, culture configuration, and registering `SyncfusionLocalizer`.

## Add Mention component

Add the Blazor Mention component to a Razor file. This guide uses a Blazor Web App with the **Auto** interactive render mode.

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

    List<Country> Countries = new();

}

{% endhighlight %}

{% endtabs %}

The `Countries` list is intentionally empty so the `Mention_NoRecordsTemplate` message is displayed. Type `@` in the input area to open the suggestion popup.

## Run the application

Run the application using <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS) to display the Blazor Mention with the selected culture.

![Blazor Localization Mention component](./images/blazor-localization-mention-component.webp)

## See also

* [Localization in Blazor components](../common/localization)
* [Accessibility in Blazor Mention](./accessibility)
