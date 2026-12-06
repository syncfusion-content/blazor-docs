---
layout: post
title: Accessibility in Blazor TextArea | Syncfusion
description: Learn how Blazor TextArea supports accessibility with ARIA attributes, keyboard behavior, and screen readers.
platform: Blazor
control: TextArea
documentation: ug
---

# Accessibility in Blazor TextArea

The Blazor TextArea renders a native HTML `textarea` element and adds [WAI-ARIA](https://www.w3.org/TR/wai-aria/) attributes where described on this page.


## WAI-ARIA attributes

The Blazor TextArea renders a native HTML `textarea` element. The component does not add an explicit `role` attribute, so assistive technologies use the implicit multi-line text box role of the native element. The component sets the following attributes on the `textarea` element based on its state.

| **Attribute** | **Functionality** |
| --- | --- |
| aria-multiline | Always set to `true` to indicate that the element accepts multiple lines of text. |
| aria-label | Set to `textarea` by default, unless an `aria-label` is already provided through `HtmlAttributes`. Provide your own `aria-label` to give the TextArea a meaningful accessible name. |
| aria-labelledby | Set to the ID of the floating label element (`label_<ID>`) when [FloatLabelType](./floating-label) is `Auto` or `Always`. |
| aria-readonly | Set to `true` when the `ReadOnly` property is `true`, along with the native `readonly` attribute. The attribute is removed otherwise. |
| aria-disabled | Set to `true` along with the native `disabled` attribute when the `Enabled` property is `false`. Set to `false` when the component is enabled. |

When the clear button is enabled using the `ShowClearButton` property, the clear icon element is rendered with `role="button"` and `aria-label="close"`.

### Floating label and placeholder

When `FloatLabelType` is `Auto` or `Always`, the `Placeholder` text is rendered as a `label` element associated with the `textarea` through the `for` attribute, and the native `placeholder` attribute is removed. When `FloatLabelType` is `Never`, the `Placeholder` text is rendered as the native `placeholder` attribute. See [Floating label](./floating-label) for more details.

### Enabled and ReadOnly states

* **Enabled**: When `Enabled` is `false` (or the obsolete `Disabled` property is `true`), the `textarea` receives the `disabled` and `aria-disabled="true"` attributes and its `tabindex` is set to `-1`. The TextArea also follows the disabled state of a parent `fieldset`.
* **ReadOnly**: When `ReadOnly` is `true`, the `textarea` receives the `readonly` and `aria-readonly="true"` attributes. The element remains focusable, so keyboard and screen reader users can read and select the text but cannot edit it.

### Validation state

When the TextArea is used inside an `EditForm` and bound with `@bind-Value`, the container element receives the validation CSS classes from the form's `EditContext` (for example, `valid`, `invalid`, `modified valid`, and `modified invalid`), and the `e-error` or `e-success` classes. The component does not set the `aria-invalid` attribute. To expose the invalid state or validation messages to assistive technologies, provide them through your own attributes, for example `aria-invalid` and `aria-describedby` using `HtmlAttributes`, together with a validation message component. See [Form support](./form-support) for more details.

## Keyboard interaction

The Blazor TextArea does not define custom keyboard shortcuts. It uses the native keyboard behavior of the HTML `textarea` element, such as typing, arrow key caret movement, selection, copy, cut, paste, and <kbd>Enter</kbd> to insert a new line.

| Windows | Mac | Actions |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the TextArea according to the page tab order and moves focus out of it. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable element. |

The `TabIndex` property sets the `tabindex` attribute of the `textarea` element to control its position in the tab order. A disabled TextArea is removed from the tab order.

## Right-to-left support

Set the `EnableRtl` property to `true` to render the TextArea in right-to-left direction. The component adds the `e-rtl` class to its container. RTL can also be enabled globally through the Syncfusion Blazor service options (`EnableRtl`).

## Localization

The TextArea does not provide built-in localized strings. The `Placeholder` text, and the `aria-label` you supply through `HtmlAttributes`, are rendered as provided, so supply them in the required language. The default `aria-label` (`textarea`) and the clear button label (`close`) are fixed English strings in the component.

## See also

- [Accessibility in Blazor components](../common/accessibility)
