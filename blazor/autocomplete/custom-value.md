---
layout: post
title: Custom Value in Blazor AutoComplete | Syncfusion®
description: Allow users to enter and submit values not present in the Blazor AutoComplete data source using the AllowCustom property, or restrict to data items only.
platform: Blazor
control: AutoComplete
documentation: ug
---

# Custom Value in Blazor AutoComplete

The AutoComplete supports entering custom values that are not present in the predefined data set. This behavior is controlled by the [AllowCustom](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.AutoCompleteModel.html#Syncfusion_Blazor_DropDowns_AutoCompleteModel_AllowCustom) property, which is enabled by default. When enabled, the component accepts text that does not match any item and stores it in `Value`, so it is available through `@bind-Value` and the `ValueChange` event. To restrict input to only the items in the data source, set `AllowCustom="false"`.

{% highlight Razor %}

{% include_relative code-snippet/custom-value/custom-value-enable.razor %}

{% endhighlight %}

## Restrict input to data source items

Set `AllowCustom="false"` when only items from the data source are valid, for example a list of supported shipping countries.

{% highlight Razor %}

{% include_relative code-snippet/custom-value/custom-value-disable.razor %}

{% endhighlight %}

## Detect a custom value

Handle the [ValueChange](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.AutoCompleteEvents-2.html#Syncfusion_Blazor_DropDowns_AutoCompleteEvents_2_ValueChange) event to find out whether the user typed a new value. The `ChangeEventArgs.ItemData` property holds the matching data item. It is `null` when the text matches no item, so a non-empty `Value` with a `null` `ItemData` is a custom value.

The following example uses the event inside an `EditForm`. It requires a value and shows a message when a new city is entered.

{% highlight Razor %}

{% include_relative code-snippet/custom-value/custom-value-form.razor %}

{% endhighlight %}

N> Custom text is not checked against the data source. Normalize it (trim, and compare without case) and validate it on the server before you save it. Otherwise "nyc" and "NYC" are stored as different values.

## Best practices

* Tell users that free text is allowed, for example with a label or helper text.
* Use `AllowCustom="false"` when a value outside the list would break a later step.
* Raise `MinLength` and use [filtering](./filtering) or [virtualization](./virtualization) for large lists.
* Validate custom values on the server as well as in the form.

## Troubleshooting

| Issue | Cause | Resolution |
|---|---|---|
| Typed text is cleared when the input loses focus. | `AllowCustom` is `false`. | Set `AllowCustom="true"`. |
| `ItemData` is `null` in `ValueChange`. | The typed text matches no data item. | Treat it as a custom value. |
| `Value` is `null` with object data. | `AutoCompleteFieldSettings` does not map the value field. | Set `Value` on `AutoCompleteFieldSettings`. |
| Near-duplicate values are saved. | Custom text is not normalized. | Trim and normalize the text before saving. |

## See also

* [Events](./events)
* [Value binding](./value-binding)
* [Data binding](./data-binding)
* [Filtering](./filtering)
* [Custom value in MultiColumn ComboBox](../multicolumn-combobox/custom-value)