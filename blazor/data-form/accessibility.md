---
layout: post
title: Accessibility in Blazor Data Form | Syncfusion
description: Learn how the Blazor Data Form supports accessibility standards, labels, validation messages, keyboard interaction, and ARIA attributes.
platform: Blazor
control: Data Form
documentation: ug
---

# Accessibility in Blazor Data Form

The Blazor Data Form component renders labels, fieldsets, and validation messages using native HTML elements. This page describes the accessibility behavior that the component implements.


## WAI-ARIA attributes

The Blazor Data Form renders a native HTML `form` element and relies on native semantics (`label`, `fieldset`, `legend`, and the submit button) instead of a custom ARIA role. The Data Form itself adds no `role` attribute and no `tabindex` attribute. The Data Form adds the following attributes:

| Attributes | Purpose |
| --- | --- |
| `label` with `for` | Each field label is rendered as a `label` element whose `for` attribute points to the field's `ID` (the `ID` set on the form item, otherwise the model property name). This associates the label with the editor. For `bool` properties, the label is rendered after the editor. When [EnableFloatingLabel](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DataForm.SfDataForm.html) is enabled, the separate `label` element is not rendered and the editor's floating label is used instead. |
| `fieldset` and `legend` | A [form group](./form-group) is rendered as a `fieldset` element with a `legend` that contains the group's `LabelText`. This lets assistive technologies announce the group name. |
| `disabled` and `aria-disabled` | Applied to the group's `fieldset` when the Data Form's `Enabled` property or the group's `Enabled` property is `false`. |

The input editors inside the Data Form (for example, TextBox, NumericTextBox, DropDownList, DatePicker, and CheckBox) are Syncfusion components. Their roles and ARIA attributes are described on the respective component's accessibility page.

## Validation messages

The Data Form displays validation errors by using the Blazor `ValidationMessage` component, in one of two modes selected by `ValidationDisplayMode`:

* **Inline**: The validation message is rendered in the DOM next to the editor.
* **Tooltip**: The validation message is shown in a Syncfusion Tooltip when the pointer hovers over the editor. The tooltip opens on hover only and has no keyboard or focus trigger in the Data Form source.

The Data Form does not add `aria-invalid`, `aria-describedby`, `role="alert"`, or `aria-live` to the editors or validation messages.

## Keyboard interaction

The Data Form does not define its own keyboard handlers. It contains no `keydown` handlers and no `tabindex` management. Keyboard behavior comes from the browser and from the editors rendered in the form:

| Windows | Mac | Actions |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next focusable editor or button in DOM order, following the browser's native behavior. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable editor or button. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Submits the form when focus is in a single-line editor or on the submit button, following native HTML form behavior. Submitting runs validation and raises `OnSubmit`, or `OnValidSubmit` and `OnInvalidSubmit`. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Activates the focused button, following native button behavior. |

Keys that are specific to an editor (for example, arrow keys in a DropDownList or DatePicker) are documented on that component's accessibility page.

The Data Form does not move focus to the first invalid field after a failed submit.

## Localization and RTL

* The default **Submit** button text and the field labels can be localized. The button text uses the `DataForm_SubmitContent` localization key. Labels and validation messages are localized with the `Display` attribute and validation attribute resources. See [Localization](./localization).
* The Data Form source does not contain its own RTL logic, such as an `EnableRtl` property or a `dir` attribute, in its razor, C#, or style files. Right-to-left rendering is not set by the Data Form itself.

## See also

* [Accessibility in Blazor components](../common/accessibility)
* [Localization in Blazor Data Form](./localization)
* [Validation in Blazor Data Form](./validation)
