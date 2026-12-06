---
layout: post
title: Accessibility in Blazor Spinner | Syncfusion
description: Learn how the Blazor Spinner component exposes accessibility semantics such as the alert role, aria-label, and label text, and how it behaves with keyboard and screen readers.
platform: Blazor
control: Spinner
documentation: ug
---

# Accessibility in Blazor Spinner

The Blazor Spinner component applies [WAI-ARIA](https://www.w3.org/TR/wai-aria/#roles) attributes to support users of assistive technologies.


## WAI-ARIA attributes

The Blazor Spinner component renders a root `div` element that carries the following attributes:

| Attributes | Purpose |
| --- | --- |
| `role` | Set to `alert` on the Spinner root element. Because `alert` is a live region role, assistive technologies can announce the content of the element when it is rendered or updated. |
| `aria-label` | Provides an accessible name for the Spinner. It is added only when the [Label](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Spinner.SfSpinner.html#Syncfusion_Blazor_Spinner_SfSpinner_Label) property is not set. The default value is `Loading`, and it is read from the `Spinner_Loading` localization resource when one is available. |

When the `Label` property is set, the text is rendered in a `div` with the `e-spin-label` class inside the Spinner, and no `aria-label` is added. The label text is therefore the visible text content of the `alert` element.

{% tabs %}
{% highlight razor %}

<SfSpinner Visible="true" Label="Loading data..."></SfSpinner>

{% endhighlight %}
{% endtabs %}

N> The `role` and `aria-label` attributes are applied once, when the component initializes. They are not recomputed if the `Label` property changes afterwards.

### Visibility

When `Visible` is `false`, the Spinner root element is given the `e-spin-hide` class, which applies `display: none` in the theme styles. The element is removed from the visual layout and from the accessibility tree while hidden. The component does not set `aria-hidden`, `aria-busy`, or `aria-live` attributes.

### Custom templates

The animation can be replaced by using the `SpinnerTemplates` child tag with a `Template`. The Spinner does not add any ARIA attributes to the template content. When using a custom template, make sure that the content is perceivable and provide a text alternative where needed, for example, by using the `Label` property.

## Keyboard interaction

The Blazor Spinner component is a non-interactive indicator. It does not render a `tabindex` attribute, does not handle keyboard events, and does not receive or manage focus. No keyboard shortcuts are supported.

## Right-to-left

The Spinner source does not contain any right-to-left specific logic. The Spinner animation and the label are laid out by the theme styles.

## See also

* [Accessibility in Blazor components](../common/accessibility.md)
