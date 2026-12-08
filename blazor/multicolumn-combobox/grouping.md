---
layout: post
title: Grouping in Blazor MultiColumn ComboBox | Syncfusion
description: Group Blazor MultiColumn ComboBox items by category using the GroupByField property for grouped display.
platform: Blazor
control: MultiColumn ComboBox
documentation: ug
---

# Grouping in Blazor MultiColumn ComboBox

The Blazor MultiColumn ComboBox supports grouping items by a specified category. Use the [GroupByField](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.MultiColumnComboBox.SfMultiColumnComboBox-2.html#Syncfusion_Blazor_MultiColumnComboBox_SfMultiColumnComboBox_2_GroupByField) property to map the data field that provides the group key for each item.

In the following example, product names are grouped by their category using the `GroupByField` property.

{% highlight cshtml %}

{% include_relative code-snippet/grouping/grouping.razor %}

{% endhighlight %}

{% previewsample "https://blazorplayground.syncfusion.com/embed/BXLftOhUpZaoRSjs?appbar=false&editor=false&result=true&errorlist=false&theme=bootstrap5" backgroundimage "[Blazor MultiColumn ComboBox with Grouping](./images/grouping/blazor_multicolumn_combobox_grouping.gif)" %}

## How grouping works

The component renders one header row for each distinct value of the `GroupByField` field. Items with that value appear under the header. Group headers are labels only, so users cannot select them, and `Value` is always taken from `ValueField`.

Order the data source by the group field before you bind it. Items that share a group key should be next to each other in the list, so each group appears once.

N> Make sure the field named in `GroupByField` exists on the model. If the name does not match a property, no group headers appear. Replace null or empty group values with a label such as `Other` in the data.

## Group items in a form

The following example groups a product picker by category inside an `EditForm`. It uses `DataAnnotations` to require a selection and shows the validation message when the user submits without choosing a product.

{% highlight cshtml %}

{% include_relative code-snippet/grouping/grouping-form.razor %}

{% endhighlight %}

## Best practices

* Keep group names short and consistent so that users can scan the headers.
* Sort the data once when it loads. Do not sort it on every render.
* Use `nameof(Product.Category)` for the group field name to avoid typing errors.
* Validate the `ValueField` value, not the group.
* For large lists, review [Virtualization](./virtualization) and [Filtering](./filtering), and test them together with grouping.

## Troubleshooting

| Issue | Cause | Resolution |
|---|---|---|
| No group headers appear. | `GroupByField` does not match a property name on the model. | Use the exact property name, including case. |
| The same group appears more than once. | The data source is not ordered by the group field. | Order the data by the group field before binding. |
| A header has no text. | The group field is null or empty for some items. | Set a default group name, such as `Other`, in the data. |
| A group header cannot be selected. | Headers are labels, not items. | Select one of the items under the header. |

## See also

* [Columns](./column)
* [Filtering](./filtering)
* [Sorting](./sorting)
* [Data binding](./data-binding)
* [Virtualization](./virtualization)
* [Form validation](./form-validation)

