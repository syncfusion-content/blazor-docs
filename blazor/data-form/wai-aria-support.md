---
layout: post
title: WAI-ARIA Support in Blazor Data Form | Syncfusion
description: Learn which labels, roles, ARIA attributes, and keyboard behavior the Blazor Data Form renders, based on the component implementation.
platform: Blazor
control: Data Form
documentation: ug
---

# WAI-ARIA Support in Blazor Data Form

## Overview

The Blazor Data Form renders a native `EditForm` (`form` element) with `label`, `fieldset`, and `legend` elements. It adds only a few ARIA attributes itself. The editors in the form are Syncfusion components (TextBox, NumericTextBox, DropDownList, DatePicker, CheckBox, and so on), and their roles and ARIA attributes are described on their own pages. The Data Form has no keyboard handlers and does not manage focus.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Form (`form`) | Native `form` semantics | Rendered by `EditForm`. No `role` is added. The `ID` is applied as the element `id`. Values in `CustomAttributes` are also rendered on this element. |
| Field label (`label.e-form-label`) | `for` | Points to the editor ID: the `ID` of the form item, or the model property name when no ID is set. |
| Field label for `bool` properties | `for` | The label is rendered after the editor inside `div.e-form-item`, unless a label position delegate is used. |
| Field label when `EnableFloatingLabel` is `true` | Not rendered | The separate `label` is skipped. The editor floating label and placeholder are used and the text comes from `Display` short name or `LabelText`. This applies when `LabelPosition` is not `Left`. |
| Form group (`fieldset.e-form-group`) | Native `fieldset` semantics | Rendered for each `FormGroup`. |
| Form group title (`legend.e-group-title`) | Native `legend` semantics | Contains the group `LabelText`. |
| Form group (`fieldset`) | `disabled` and `aria-disabled` | Rendered as set when the Data Form `Enabled` or the group `Enabled` is `false`. A bUnit test checks that `aria-disabled` equals `true` in that case. |
| Editors | `Enabled=false` or `Disabled=true` | Set on the editor when the form `Enabled` is `false`, when the form item `IsEnabled` is `false`, or when the property has `[Editable(false)]`. `bool` properties use `Disabled`. |
| Editors | `ReadOnly` | Set when the property has `[ReadOnly(true)]`. |
| Editors | `Placeholder` | Set from `Display(Prompt)`, from the form item `Placeholder`, or from the label text when `EnableFloatingLabel` is `true`. |
| Editors | `maxlength` | Set through `HtmlAttributes` when the property has a `StringLength` attribute with a non-zero maximum. |
| Submit button (`SfButton`) | Native button semantics | Rendered when no `FormButtons` template is defined. Disabled when `Enabled` is `false`. |
| Validation message | Output of `ValidationMessage<T>` | Rendered by the Blazor framework. The Data Form adds no `role`, `aria-live`, `aria-describedby`, or `aria-invalid`. |

## Keyboard Interaction

The Data Form defines no keyboard shortcuts. It contains no `keydown` handlers and no `tabindex` management. The behavior below is native browser behavior for the rendered elements. Keys that are specific to an editor are described on that editor page.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next focusable editor or button in DOM order. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable editor or button. |
| <kbd>Enter</kbd> | <kbd>Return</kbd> | Native form submission from a single-line input, subject to the button type that the browser applies. Submission runs validation and raises `OnSubmit`, or `OnValidSubmit` and `OnInvalidSubmit`. |
| <kbd>Space</kbd> or <kbd>Enter</kbd> | <kbd>Space</kbd> or <kbd>Return</kbd> | Activates a focused button. |

## Accessibility Features

### Keyboard navigation

Tab order follows the DOM order of the rendered items. Items are laid out in a CSS grid by `ColumnCount`, `ColumnSpan`, and group settings, and the DOM order is row by row.

### Focus management

The Data Form does not move focus after submit and does not move focus to the first invalid field.

### Screen readers

Screen reader output comes from the native `label`, `fieldset`, and `legend` elements and from the editors. The Data Form adds `for` on labels and `aria-disabled` on disabled groups.

### Localization

The default submit button text uses the `DataForm_SubmitContent` localization key, with the fallback text `Submit`. Labels use `FormItem.LabelText` or the `Display` attribute. Validation messages come from the validation attribute error messages.

### Validation

`ValidationDisplayMode` selects `Inline`, `Tooltip`, or `None`. See the feature section below.

### Disabled and read-only state

Disabled and read-only state is passed to the editors through their own `Enabled`, `Disabled`, and `ReadOnly` properties.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Labels

Labels are rendered with `for` set to the editor ID. The label text is the first non-empty value of: `FormItem.LabelText`, the `Display` short name, then the property name. With `LabelPosition` set to `Top` or `Left`, only a CSS class changes (`e-label-position-top` or `e-label-position-left`). The DOM order of label and editor does not change, except for `bool` properties.

### Form groups

A `FormGroup` renders as a `fieldset` with a `legend`. A group that is disabled renders `disabled` and `aria-disabled` on the `fieldset`.

### Validation messages

* **Inline**: `ValidationMessage<T>` is rendered in `div.e-form-item-wrapper`, after the editor.
* **Tooltip**: A Syncfusion `SfTooltip` with the `e-error-tooltip` class, `OpensOn="Hover"`, and the target `#<property name>` is rendered. The tooltip is cancelled when it has no text. There is no keyboard or focus trigger in the Data Form source.
* **None**: No validation message is rendered by the Data Form.

### Templates

When a form item has a `Template`, the template content is rendered in place of the editor, and the `label` element is not rendered by the Data Form for that item. Validation messages are still rendered by the Data Form. Add your own label and ARIA attributes in the template.

### Custom form buttons

If `FormButtons` is defined, the default submit button is not rendered. Your own buttons control the button semantics.

### Auto-generated items

Items from `FormAutoGenerateItems` use the same label and editor rendering. The label text uses the `Display` short name or the property name.

## Accessibility Notes

* No `aria-invalid`, `aria-describedby`, `aria-required`, or `role="alert"` is added to editors or validation messages by the Data Form.
* Tooltip validation messages open on mouse hover only.
* The tooltip target is built from the property name (`#<property name>`), while the editor ID can be changed through the form item `ID`. A custom ID can therefore stop the tooltip from matching its editor. This is based on code reading and was not run.
* The Data Form has no RTL logic of its own (no `EnableRtl` property or `dir` attribute).
* The default submit button is created with the attribute name `typeof="submit"` and not `type`. Check the rendered button type in your app before relying on native Enter-key submit behavior.
* The `label` for items with a `Template` is not generated.

## See also

* [Accessibility in Blazor Data Form](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
