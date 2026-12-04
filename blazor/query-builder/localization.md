---
layout: post
title: Localization in Blazor Query Builder | Syncfusion
description: Localize Blazor Query Builder button labels, operators, placeholders and messages using resource files and culture settings.
platform: Blazor
control: QueryBuilder
documentation: ug
---

# Localization in Blazor Query Builder

The [Blazor Query Builder](https://www.syncfusion.com/blazor-components/blazor-query-builder) component supports localization. The Query Builder localizes button labels, tooltips, condition and operator names, placeholders, and validation messages. Dates and numbers follow the current culture. Localization uses the common Syncfusion® Blazor localization infrastructure, in which the component reads its UI strings from a shared resource file (`SfResources.resx`) through the `ISyncfusionStringLocalizer` service.

## Localization keys

The Query Builder uses the following keys from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `QueryBuilder_AddCondition` | Add Condition |
| `QueryBuilder_AddGroup` | Add Group |
| `QueryBuilder_AND` | AND |
| `QueryBuilder_Between` | Between |
| `QueryBuilder_Contains` | Contains |
| `QueryBuilder_DeleteGroup` | Delete group |
| `QueryBuilder_DeleteRule` | Remove this condition |
| `QueryBuilder_Edit` | EDIT |
| `QueryBuilder_Empty` | Empty |
| `QueryBuilder_EndsWith` | Ends With |
| `QueryBuilder_Equal` | Equal |
| `QueryBuilder_GreaterThan` | Greater Than |
| `QueryBuilder_GreaterThanOrEqual` | Greater Than Or Equal |
| `QueryBuilder_In` | In |
| `QueryBuilder_LessThan` | Less Than |
| `QueryBuilder_LessThanOrEqual` | Less Than Or Equal |
| `QueryBuilder_NotBetween` | Not Between |
| `QueryBuilder_NotEmpty` | Not Empty |
| `QueryBuilder_NotEqual` | Not Equal |
| `QueryBuilder_NotIn` | Not In |
| `QueryBuilder_OR` | OR |
| `QueryBuilder_OtherFields` | Other Fields |
| `QueryBuilder_Remove` | REMOVE |
| `QueryBuilder_SelectField` | Select a field |
| `QueryBuilder_SelectOperator` | Select operator |
| `QueryBuilder_SelectValue` | Enter Value |
| `QueryBuilder_StartsWith` | Starts With |
| `QueryBuilder_SummaryViewTitle` | Summary View |
| `QueryBuilder_ValidationMessage` | This field is required |
| `QueryBuilder_Null` | Is Null |
| `QueryBuilder_NotNull` | Is Not Null |
| `QueryBuilder_NotStartsWith` | Does Not Start With |
| `QueryBuilder_NotEndsWith` | Does Not End With |
| `QueryBuilder_NotContains` | Does Not Contain |
| `QueryBuilder_LockGroup` | Lock Group |
| `QueryBuilder_UnlockGroup` | Unlock Group |
| `QueryBuilder_LockRule` | Lock Rule |
| `QueryBuilder_UnlockRule` | Unlock Rule |
| `QueryBuilder_CloneGroup` | Clone Group |
| `QueryBuilder_CloneRule` | Clone Rule |
| `QueryBuilder_PlaceholderValue` | Select Value |
| `QueryBuilder_PlaceholderDateRangeValue` | Choose a Range |
| `QueryBuilder_PlaceholderDateValue` | Select a date |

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

Override the text for a key in the culture-specific file. The following example shows the `QueryBuilder_AddCondition` entry in `SfResources.de.resx`.

{% tabs %}

{% highlight xml tabtitle="SfResources.de.resx" %}

<data name="QueryBuilder_AddCondition" xml:space="preserve">
  <value>Bedingung hinzufügen</value>
</data>

{% endhighlight %}

{% endtabs %}


## Expected behavior

* When the current UI culture has a matching `.resx` file, the component displays the translated strings.
* When a key is missing from the culture-specific file, the string from the default `SfResources.resx` file (English) is used.
* Operator names shown in the operator drop-down use the localized strings, while the operator values stored in the rule model and the generated SQL or predicate remain unchanged.

N> You can also explore our [Blazor Query Builder example](https://blazor.syncfusion.com/demos/query-builder/default-functionalities?theme=fluent2) to know how to render and configure the query builder.
