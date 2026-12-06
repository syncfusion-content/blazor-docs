---
layout: post
title: WAI-ARIA Support in Blazor Numeric TextBox | Syncfusion
description: Learn the WAI-ARIA roles, attributes, keyboard behavior and accessibility features that the Blazor Numeric TextBox component renders.
platform: Blazor
control: Numeric TextBox
documentation: ug
---

# WAI-ARIA Support in Blazor Numeric TextBox

## Overview

The Blazor Numeric TextBox renders a native HTML `input` element with `role="spinbutton"` and the ARIA value attributes listed on this page. Optional spin buttons and a clear icon are rendered as separate elements. Keyboard increment and decrement are handled by script on the input.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| `input` | `role="spinbutton"` | Set during parameter processing, before the first render. |
| `input` | `aria-live="assertive"` | Set together with the role. |
| `input` | `aria-valuenow` | Set to the current `Value` when the value is not `null`. Removed when the value is cleared to `null`. |
| `input` | `aria-valuemin` | Set to `Min` only when `Min` differs from the minimum of the `TValue` type. Otherwise the attribute is removed. |
| `input` | `aria-valuemax` | Set to `Max` only when `Max` differs from the maximum of the `TValue` type. Otherwise the attribute is removed. |
| `input` | `aria-invalid` | `true` or `false`. Updated only when `StrictMode` is `false` (validation runs on value or `Min` / `Max` changes). Not set when `StrictMode` is `true` (the default). |
| `input` | `aria-label="numerictextbox"` | Set to `numerictextbox` by default. It is not set when an `aria-label` is already provided through `HtmlAttributes` or `InputAttributes`. |
| `input` | `aria-labelledby="label_<ID>"` | Points to the floating label element. Set when `FloatLabelType` is `Always`, or when it is `Auto` and the component is rendered while not focused. |
| `input` | `aria-disabled` | Always rendered. `true` when `Enabled` is `false`, otherwise `false`. The native `disabled` attribute is added together with `aria-disabled="true"`. |
| `input` | `aria-readonly="true"` | Set together with the native `readonly` attribute when `Readonly` is `true`. Both are removed otherwise. |
| `input` | `tabindex` | Set to the `TabIndex` value. Set to `-1` when `Enabled` is `false`. |
| `label` | `for="<ID>"` | Rendered only when `FloatLabelType` is `Auto` or `Always`. |
| Spin button `span` (up and down) | `role="button"` | Rendered when `ShowSpinButton` is `true`. |
| Spin button `span` (up and down) | `aria-label`, `title` | Set to `Increment value` and `Decrement value` by default. Localized with the `NumericTextBox_IncrementTitle` and `NumericTextBox_DecrementTitle` resource keys. |
| Clear icon `span` | `aria-hidden="true"` | Rendered when `ShowClearButton` is `true`. No role or label is set. |

## Keyboard Interaction

The input must have focus for the shortcuts to apply. The arrow keys have no effect when `Readonly` is `true`.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Increments the value by `Step`. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Decrements the value by `Step`. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the input according to the page tab order, and out of it. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable element. |

Other keys use native input behavior. While typing, the script blocks characters that do not fit the numeric pattern for the current decimal separator (and `Decimals` when `ValidateDecimalOnType` is `true`). Shortcuts with <kbd>Ctrl</kbd> or <kbd>⌘</kbd>, <kbd>Backspace</kbd> and <kbd>Enter</kbd> are not blocked.

## Accessibility Features

* **Keyboard navigation**: The input is a native focusable element. The spin buttons and clear icon are not part of the tab order.
* **Focus management**: `FocusAsync` and `FocusOutAsync` move focus to and from the input. The container receives the `e-input-focus` class while the input is focused. When an editable input receives focus, the value is shown without group separators and the text is selected.
* **Screen readers**: The value, range and invalid state are exposed through `aria-valuenow`, `aria-valuemin`, `aria-valuemax` and `aria-invalid` as described above.
* **Right-to-left**: Set `EnableRtl` to `true`, or enable RTL in the Syncfusion Blazor service options. The component adds the `e-rtl` class to the container.
* **Localization**: The spin button labels use the `NumericTextBox_IncrementTitle` and `NumericTextBox_DecrementTitle` resource keys. The default `aria-label` (`numerictextbox`) is a fixed English string.
* **Validation**: Inside an `EditForm`, the container receives the `EditContext` field classes. See [Validation](#validation).
* **Disabled parent fieldset**: When the component is rendered inside a disabled `fieldset`, it sets `Enabled` to `false` after initialization.
* **High contrast**: The source includes a `fluent2-highcontrast` theme stylesheet for the Numeric TextBox.
* **Touch**: The spin buttons and clear icon handle touch events.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Spin buttons

The spin buttons have `role="button"` and an accessible name, but they have no `tabindex` and no key handler. They respond to mouse and touch only. Keyboard users change the value with <kbd>↑</kbd> and <kbd>↓</kbd> in the input.

### Mouse wheel

When `AllowMouseWheel` is `true` (default) and the input has focus on a non-device browser, the mouse wheel increments or decrements the value. This is a pointer-only interaction.

### Min, Max and range

`aria-valuemin` and `aria-valuemax` are rendered only for a `Min` or `Max` that you set. With `StrictMode` set to `true` (default), values outside the range are trimmed to the range.

### Validation

`aria-invalid` is updated only when `StrictMode` is `false`. In that mode, a value outside `Min` / `Max`, or an invalid number, adds the `e-error` class and sets `aria-invalid="true"`. The component does not set `aria-describedby` or `aria-required`.

### Clear button

The clear icon is hidden from assistive technologies with `aria-hidden="true"` and responds to mouse and touch events only.

## Accessibility Notes

* `aria-invalid` is not present when `StrictMode` is `true`.
* `aria-valuemin` and `aria-valuemax` are absent when `Min` and `Max` are not set.
* When a floating label is used, both `aria-label="numerictextbox"` and `aria-labelledby` can be present on the input, unless you provide your own `aria-label`.
* The spin buttons are not keyboard focusable.
* The input type is not set by the component. When `type="number"` is supplied through `InputAttributes`, `Format` is changed to `f`.

## See also

* [Accessibility in Blazor Numeric TextBox](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
