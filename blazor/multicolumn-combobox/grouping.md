---
layout: post
title: Grouping in Blazor MultiColumn ComboBox | Syncfusion
description: Group Blazor MultiColumn ComboBox items by category using the GroupByField property for grouped display.
platform: Blazor
control: MultiColumn ComboBox
documentation: ug
---

# Grouping in Blazor MultiColumn ComboBox

The [Blazor MultiColumn ComboBox](https://www.syncfusion.com/blazor-components/blazor-multicolumn-combobox) supports grouping items by a specified category. Use the [GroupByField](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.MultiColumnComboBox.SfMultiColumnComboBox-2.html#Syncfusion_Blazor_MultiColumnComboBox_SfMultiColumnComboBox_2_GroupByField) property to map the data field that provides the group key for each item.

In the following example, product names are grouped by their category using the `GroupByField` property.

{% highlight razor %}

{% include_relative code-snippet/grouping/grouping.razor %}

{% endhighlight %}

{% previewsample "https://blazorplayground.syncfusion.com/embed/BXLftOhUpZaoRSjs?appbar=false&editor=false&result=true&errorlist=false&theme=bootstrap5" backgroundimage "[Blazor MultiColumn ComboBox with Grouping](./images/grouping/blazor_multicolumn_combobox_grouping.gif)" %}

## When to use grouping

Grouping gives users a first filter by eye before they read the column data. Use it when the list is long and each item belongs to one category.

| Need | Use |
|---|---|
| Categories plus several columns of detail | MultiColumn ComboBox with `GroupByField` |
| Categories with one text column | [Blazor ComboBox grouping](../combobox/grouping) |
| Hierarchy deeper than one level | [Blazor DropDownTree](../dropdown-tree/getting-started) |

Typical business uses:

| Scenario | Group by | Columns |
|---|---|---|
| Employee directory for choosing an approver | `Department` | Name, role, location |
| Product catalog for building a quote | `Category` | Name, price, availability |
| Customer list for routing a support ticket | `Region` | Name, tier, account manager |
| Hospital staff for scheduling | `Specialization` | Name, shift, ward |

Grouping uses one field. Items can have only one group level.

## Related properties

| Property | Type | Description | Example |
|---|---|---|---|
| `GroupByField` | `string` | Field that supplies the group header. It must exist on the model. | `GroupByField="Department"` |
| `DataSource` | `IEnumerable<TItem>` | Items to display. When grouping, order items by the group field first. | `DataSource="@Staff"` |
| `ValueField` | `string` | Field stored in `Value`. Headers never become values. | `ValueField="EmployeeId"` |
| `TextField` | `string` | Field shown in the input after selection. | `TextField="Name"` |
| `PopupWidth` | `string` | Width of the popup. | `PopupWidth="600px"` |

## How grouping works

The component renders one header row for each distinct value of the `GroupByField` field. Items with that value appear under the header. Group headers are labels only, so users cannot select them, and `Value` is always taken from `ValueField`.

Order the data source by the group field before you bind it. Items that share a group key should be next to each other in the list, so each group appears once.

N> Make sure the field named in `GroupByField` exists on the model. If the name does not match a property, no group headers appear. Replace null or empty group values with a label such as `Other` in the data.

## Group items in a form

The following example groups a product picker by category inside an `EditForm`. It uses `DataAnnotations` to require a selection and shows the validation message when the user submits without choosing a product.

{% highlight razor %}

{% include_relative code-snippet/grouping/grouping-form.razor %}

{% endhighlight %}

## See also

* [Columns](./column)
* [Filtering](./filtering)
* [Sorting](./sorting)
* [Data binding](./data-binding)
* [Virtualization](./virtualization)
* [Form validation](./form-validation)

