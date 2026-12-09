---
layout: post
title: Localization in Blazor Query Builder | Syncfusion
description: Localize Blazor Query Builder button labels, operators, placeholders, and messages using resource files and culture settings.
platform: Blazor
control: QueryBuilder
documentation: ug
---

# Localization in Blazor Query Builder

The [Blazor Query Builder](https://www.syncfusion.com/blazor-components/blazor-query-builder) component supports localization. The Query Builder component contains static text in various features, such as button labels, operator names, placeholders, tooltips, validation messages, and other built-in UI elements that can be translated into different cultures and languages (such as Arabic, German, French, and more).

## Localization using `.resx`

A resource file (.resx) is used to translate the static text of the Query Builder.

A resource file is an XML file that contains key-value pairs representing localized text. Refer to [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-11.0&viewFallbackFrom=aspnetcore-7.0) to learn how to configure and use localization in ASP.NET Core applications.

Add a `.resx` file to [Resources](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization/provide-resources?view=aspnetcore-11.0) folder and enter the key value (Locale Keywords) in the **Name** column and the translated string in the **Value** column.

## Localization keys

The Query Builder uses the following keys from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `QueryBuilder_AddCondition` | Add Condition |
| `QueryBuilder_AddGroup` | Add Group |
| `QueryBuilder_AND` | AND |
| `QueryBuilder_Between` | Between |
| `QueryBuilder_Contains` | Contains |
| `QueryBuilder_CloneGroup` | Clone Group |
| `QueryBuilder_CloneRule` | Clone Rule |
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
| `QueryBuilder_LockGroup` | Lock Group |
| `QueryBuilder_LockRule` | Lock Rule |
| `QueryBuilder_NotBetween` | Not Between |
| `QueryBuilder_NotEmpty` | Not Empty |
| `QueryBuilder_NotEqual` | Not Equal |
| `QueryBuilder_NotIn` | Not In |
| `QueryBuilder_Null` | Is Null |
| `QueryBuilder_NotNull` | Is Not Null |
| `QueryBuilder_NotStartsWith` | Does Not Start With |
| `QueryBuilder_NotEndsWith` | Does Not End With |
| `QueryBuilder_NotContains` | Does Not Contain |
| `QueryBuilder_OR` | OR |
| `QueryBuilder_OtherFields` | Other Fields |
| `QueryBuilder_PlaceholderValue` | Select Value |
| `QueryBuilder_PlaceholderDateRangeValue` | Choose a Range |
| `QueryBuilder_PlaceholderDateValue` | Select a date |
| `QueryBuilder_Remove` | REMOVE |
| `QueryBuilder_SelectField` | Select a field |
| `QueryBuilder_SelectOperator` | Select operator |
| `QueryBuilder_SelectValue` | Enter Value |
| `QueryBuilder_StartsWith` | Starts With |
| `QueryBuilder_SummaryViewTitle` | Summary View |
| `QueryBuilder_UnlockGroup` | Unlock Group |
| `QueryBuilder_UnlockRule` | Unlock Rule |
| `QueryBuilder_ValidationMessage` | This field is required |

N> Download the default and culture-specific resource files from the [blazor-locale](https://github.com/syncfusion/blazor-locale) repository. Update the resource files whenever you upgrade the Syncfusion® Blazor NuGet packages to avoid mismatched strings.

## Set up localization

Follow the [common Blazor localization guide](../common/localization) for resource placement, culture configuration, and registering `SyncfusionLocalizer`.

## Add Query Builder component

Add the Blazor Query Builder component to a Razor file. This guide uses a Blazor Web App with the **Auto** interactive render mode.

{% tabs %}

{% highlight razor tabtitle="Home.razor" %}

@page "/"
@rendermode InteractiveAuto
@using Syncfusion.Blazor.QueryBuilder

<SfQueryBuilder DataSource="@EmployeeData">
    <QueryBuilderRule Condition="or" Rules="@Rules"></QueryBuilderRule>
    <QueryBuilderColumns>
        <QueryBuilderColumn Field="EmployeeID" Label="Employee ID" />
        <QueryBuilderColumn Field="FirstName" Label="First Name" />
        <QueryBuilderColumn Field="HireDate" Label="Hire Date" />
        <QueryBuilderColumn Field="Country" Label="Country" />
    </QueryBuilderColumns>
</SfQueryBuilder>

@code {
    List<RuleModel> Rules = new List<RuleModel>()
    {
            new RuleModel {
                Field="Country",
                Label="Country",
                Type="String",
                Operator="equal",
                Value = "England"
            },
            new RuleModel {
                Field="EmployeeID",
                Label="Employee ID",
                Type="Number",
                Operator="notequal",
                Value = 1001
            }
    };

    public List<EmployeeDetails> EmployeeData = new List<EmployeeDetails>
    {
        new EmployeeDetails {
            FirstName = "Martin",
            EmployeeID = 1001,
            Country = "England",
            HireDate = new DateTime(2014, 4, 23)
        },
        new EmployeeDetails {
            FirstName = "Benjamin",
            EmployeeID = 1002,
            Country = "England",
            HireDate = new DateTime(2014, 6, 19)
        },
        new EmployeeDetails {
            FirstName = "Stuart",
            EmployeeID = 1003,
            Country = "England",
            HireDate = new DateTime(2014, 7, 4)
        },
        new EmployeeDetails {
            FirstName = "Ben",
            EmployeeID = 1004,
            Country = "USA",
            HireDate = new DateTime(2014, 8, 15)
        },
        new EmployeeDetails {
            FirstName = "Joseph",
            EmployeeID = 1005,
            Country = "Spain",
            HireDate = new DateTime(2014, 8, 29)
        }
    };

    public class EmployeeDetails
    {
        public string? FirstName { get; set; }
        public int EmployeeID { get; set; }
        public string? Country { get; set; }
        public DateTime HireDate { get; set; }
    }
}

{% endhighlight %}

{% endtabs %}

## Run the application

Run the application using <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS) to display the Blazor Query Builder with the selected culture.

![Blazor Localization Query Builder component](./images/blazor-localization-querybuilder-component.webp)

## See also

* [Localization in Blazor components](../common/localization)
