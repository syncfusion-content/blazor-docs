---
layout: post
title: Templates in Blazor MultiSelect Dropdown | Syncfusion
description: Customize Blazor MultiSelect Dropdown list items, selected values, headers, footers, and group headers with templates.
platform: Blazor
control: MultiSelect Dropdown
documentation: ug
---

# Templates in Blazor MultiSelect Dropdown

The MultiSelect provides template options to customize the selected value, selected-item summary, list items, group headers, header, and footer elements.

To get started quickly with templates in the Blazor MultiSelect Dropdown component, watch the following video:
{% youtube "https://www.youtube.com/watch?v=6A61PDatD0s" %}

## Value template

Customize how the currently selected value is displayed in the input by using the [ValueTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.MultiSelectModel-1.html#Syncfusion_Blazor_DropDowns_MultiSelectModel_1_ValueTemplate) property.

In the following sample, the selected value displays combined text from `FirstName` and `Designation` separated by a hyphen.

{% highlight cshtml %}

{% include_relative code-snippet/template/value-template.razor %}

{% endhighlight %}

![Blazor MultiSelect Dropdown with value template](./images/blazor-multiselect-dropdown-value-template.webp)

## Summary template

Replace the selected-item chips with a custom summary by using the [SummaryTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.MultiSelectModel-1.html#Syncfusion_Blazor_DropDowns_MultiSelectModel_1_SummaryTemplate) property. Use the [SummaryTagCount](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfMultiSelect-2.html#Syncfusion_Blazor_DropDowns_SfMultiSelect_2_SummaryTagCount) property to set how many selected items are shown as chips before the summary appears. The default value of `SummaryTagCount` is `3`.

The summary is rendered only when the number of selected items is strictly greater than `SummaryTagCount`. For example, when `SummaryTagCount` is `3`:

- With 3 selected items, the default chips are displayed.
- With 4 selected items, the `SummaryTemplate` is displayed.

If `SummaryTemplate` is not provided, the default chips are always displayed.

> The summary template is supported only when the [Mode](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfMultiSelect-2.html#Syncfusion_Blazor_DropDowns_SfMultiSelect_2_Mode) property is set to `VisualMode.CheckBox`.

The template receives a `SummaryTemplateContext` object as `context`. It has the following members:

| Member | Description |
|--------|-------------|
| `SelectedCount` | The number of selected items. |
| `SelectedItems` | The selected items. |
| `TotalAvailable` | The total number of items available for selection. |
| `SelectionPercentage` | The percentage of available items that are selected. |

In the following sample, `SummaryTagCount` is set to `3`. After the fourth country is selected, the input shows the selected count, the total count, and the selection percentage instead of chips.

{% highlight cshtml %}

{% include_relative code-snippet/template/summary-template.razor %}

{% endhighlight %}

## Item template

Customize the content of each list item by using the [ItemTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfDropDownBase-1.html#Syncfusion_Blazor_DropDowns_SfDropDownBase_1_ItemTemplate) property.

In the following sample, each list item is split into two columns to display related data.

{% highlight cshtml %}

{% include_relative code-snippet/template/item-template.razor %}

{% endhighlight %}

![Blazor MultiSelect Dropdown with item template](./images/blazor-multiselect-dropdown-item-template.webp)

## Group template

Customize the group header title (used for both inline and floating headers) by using the [GroupTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfDropDownBase-1.html#Syncfusion_Blazor_DropDowns_SfDropDownBase_1_GroupTemplate) property.

In the following sample, employees are grouped by city.

{% highlight cshtml %}

{% include_relative code-snippet/template/group-template.razor %}

{% endhighlight %}

![Blazor MultiSelect Dropdown with GroupTemplate](./images/template/blazor-multiselect-group-template.webp)

## Header template

Render a custom header at the top of the popup by using the [HeaderTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.MultiSelectModel-1.html#Syncfusion_Blazor_DropDowns_MultiSelectModel_1_HeaderTemplate) property.

In the following sample, the header and list items are presented in two columns similar to a grid layout.

{% highlight cshtml %}

{% include_relative code-snippet/template/header-template.razor %}

{% endhighlight %}

![Blazor MultiSelect Dropdown with header template](./images/blazor-multiselect-dropdown-header-template.webp)

## Footer template

Render a custom footer at the bottom of the popup list by using the [FooterTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.MultiSelectModel-1.html#Syncfusion_Blazor_DropDowns_MultiSelectModel_1_FooterTemplate) property.

In the following sample, the footer displays the total number of list items.

{% highlight cshtml %}

{% include_relative code-snippet/template/footer-template.razor %}

{% endhighlight %}

![Blazor MultiSelect Dropdown with footer template](./images/blazor-multiselect-dropdown-footer-template.webp)

## No records template

Customize the popup content when no items are available or when search yields no matches by using the [NoRecordsTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfDropDownBase-1.html#Syncfusion_Blazor_DropDowns_SfDropDownBase_1_NoRecordsTemplate) property.

In the following sample, the popup displays a “no data available” message.

{% highlight cshtml %}

{% include_relative code-snippet/template/no-record-template.razor %}

{% endhighlight %}

![Blazor MultiSelect Dropdown without data](./images/blazor-multiselect-dropdown-without-data.webp)

## Action failure template

Customize the popup content displayed when a remote data request fails by using the [ActionFailureTemplate](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfDropDownBase-1.html#Syncfusion_Blazor_DropDowns_SfDropDownBase_1_ActionFailureTemplate) property.

In the following sample, the component shows a notification when data retrieval fails.

{% highlight cshtml %}

{% include_relative code-snippet/template/action-failure-template.razor %}

{% endhighlight %}

![Blazor MultiSelect Dropdown with action failure template](./images/blazor-multiselect-dropdown-action-template.webp)