---
layout: post
title: WAI-ARIA Support in Blazor TextArea | Syncfusion
description: Learn the WAI-ARIA attributes, keyboard behavior and accessibility features that the Blazor TextArea component renders.
platform: Blazor
control: TextArea
documentation: ug
---

# WAI-ARIA Support in Blazor TextArea

## Overview

The Blazor TextArea renders a native HTML `textarea` element. The component does not add a `role` attribute, so the implicit role of the native element applies. It adds the WAI-ARIA attributes listed on this page. Keyboard handling is the native browser behavior of the `textarea`.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| `textarea` | `aria-multiline="true"` | Always set during initialization. |
| `textarea` | `aria-label="textarea"` | Set to `textarea` by default. It is not set when an `aria-label` is already provided through `HtmlAttributes` or `InputAttributes`. |
| `textarea` | `aria-labelledby="label_<ID>"` | Points to the floating label element. Set when `FloatLabelType` is `Always`, or when it is `Auto` and the component is rendered while not focused. The source does not remove the attribute afterwards. |
| `textarea` | `aria-disabled` | Always rendered. `true` when `Enabled` is `false` (or the obsolete `Disabled` is `true`), otherwise `false`. The native `disabled` attribute is added together with `aria-disabled="true"`. |
| `textarea` | `aria-readonly="true"` | Set together with the native `readonly` attribute when `ReadOnly` is `true`. Both attributes are removed otherwise. |
| `textarea` | `tabindex` | Set to the `TabIndex` value. Set to `-1` when `Enabled` is `false`. |
| `textarea` | `maxlength`, `rows`, `cols` | Set when `MaxLength`, `RowCount` and `ColumnCount` are greater than `0`. |
| `label` | `for="<ID>"` | Rendered only when `FloatLabelType` is `Auto` or `Always`. Associates the `Placeholder` text with the `textarea`. |
| Clear icon `span` | `role="button"`, `aria-label="close"` | Rendered when `ShowClearButton` is `true`. |

## Keyboard Interaction

The TextArea has no component-specific keyboard shortcuts. Typing, caret movement, selection, copy, cut, paste and <kbd>Enter</kbd> to insert a new line use the native behavior of the browser.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the TextArea according to the page tab order, and out of it. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable element. |

## Accessibility Features

* **Keyboard navigation**: The `textarea` is a native focusable element. `TabIndex` sets its position in the tab order. When `Enabled` is `false`, `tabindex` is `-1`.
* **Focus management**: `FocusAsync` and `FocusOutAsync` move focus to and from the `textarea`. The container receives the `e-input-focus` class while it is focused.
* **Screen readers**: The behavior depends on the attributes listed above. Supply your own `aria-label` through `HtmlAttributes` for a meaningful accessible name.
* **Right-to-left**: Set `EnableRtl` to `true`, or enable RTL in the Syncfusion Blazor service options. The component adds the `e-rtl` class to the container.
* **Validation**: Inside an `EditForm`, the container receives the `EditContext` field classes and the `e-error` or `e-success` classes. See [Validation](#validation).
* **High contrast**: The source includes a `fluent2-highcontrast` theme stylesheet for the TextArea.
* **Touch**: The clear icon handles `touchstart` in addition to mouse events.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Floating label and placeholder

When `FloatLabelType` is `Auto` or `Always`, the `Placeholder` text is rendered in a `label` element linked with `for`, and the native `placeholder` attribute is removed. When `FloatLabelType` is `Never`, `Placeholder` is rendered as the native `placeholder` attribute.

### Clear button

The clear icon responds to mouse and touch events only. It has no `tabindex` and no key handler. The clear action is ignored when the component is disabled or read-only.

### Validation

The component does not set `aria-invalid` or `aria-describedby`. To expose validation state to assistive technologies, provide them with `HtmlAttributes` and show a validation message component. When `ValidateOnInput` is `true`, validation runs while typing instead of on blur.

### Disabled and read-only

* **Disabled**: `disabled` and `aria-disabled="true"` are set and `tabindex` is `-1`.
* **Read-only**: `readonly` and `aria-readonly="true"` are set. The `textarea` stays focusable.

## Accessibility Notes

* The `textarea` always carries the default `aria-label="textarea"` unless you provide your own. With a floating label, `aria-label` and `aria-labelledby` can both be present on the same element.
* The default `aria-label` (`textarea`) and the clear label (`close`) are fixed English strings.
* The clear icon is not keyboard focusable.
* A `textarea` inside a disabled `fieldset` is disabled by the browser. The component's own `Enabled` state is not updated from the `fieldset` (the script file for the TextArea does not call the fieldset status update).

## See also

* [Accessibility in Blazor TextArea](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
