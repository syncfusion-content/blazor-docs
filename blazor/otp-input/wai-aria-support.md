---
layout: post
title: WAI-ARIA Support in Blazor OTP Input | Syncfusion
description: Learn the WAI-ARIA roles, attributes, keyboard behavior and accessibility features that the Blazor OTP Input component renders.
platform: Blazor
control: OTP Input
documentation: ug
---

# WAI-ARIA Support in Blazor OTP Input

## Overview

The Blazor OTP Input renders a container `div` with one native `input` element for each character (`Length`, default `4`). Each input accepts one character. The component moves focus between the inputs and handles <kbd>Backspace</kbd>, <kbd>Delete</kbd>, the left and right arrow keys and paste.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Container `div` | `role="group"` | Always set. The container has no default accessible name. Add one through `HtmlAttributes`, for example `aria-label` or `aria-labelledby`. |
| Each `input` | `aria-label` | Set to `Enter Otp Character <n>` (n starts at 1) by default. When `AriaLabels` is provided, the item at the same index is used. Inputs without a matching item use the default. |
| Each `input` | `disabled` | Set when `Disabled` is `true`. `aria-disabled` is not set. |
| Each `input` | `type` | `number`, `text` or `password`, from the `Type` property. |
| Each `input` | `inputmode` | `numeric` when `Type` is `Number`, otherwise `text`. A value provided with the `inputmode` key in `HtmlAttributes` is used instead. |
| Each `input` | `maxlength="1"` | Always set. |
| Each `input` | `placeholder` | Set from `Placeholder`: one character is used for all inputs, otherwise the character at the same index. |
| Separator `span` | none | Rendered between inputs when `Separator` is set. No role or `aria-hidden` is added. |
| Hidden `input` | `type="hidden"` | Holds the value for forms. It is not exposed as an interactive control. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next input, and out of the group from the last input. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the previous input, and out of the group from the first input. |
| <kbd>←</kbd> | <kbd>←</kbd> | Moves focus to the previous input and selects its character. Stays on the first input at the start. |
| <kbd>→</kbd> | <kbd>→</kbd> | Moves focus to the next input and selects its character. Stays on the last input at the end. |
| <kbd>Backspace</kbd> | <kbd>Delete</kbd> | Clears the current input. When the current input is empty, clears the previous input and moves focus to it. |
| <kbd>Delete</kbd> | <kbd>Fn</kbd> + <kbd>Delete</kbd> | Clears the current input. When the current input is empty, clears the next input and moves focus to it. |
| <kbd>Ctrl</kbd> + <kbd>V</kbd> | <kbd>⌘</kbd> + <kbd>V</kbd> | Pastes the clipboard text from the current input onward, one character per input. Requires clipboard read access in the browser. |

After a character is typed, focus moves to the next input. The up and down arrow keys and the mouse wheel are blocked on the inputs. When `Type` is `Number`, the script blocks non-digit keys (except <kbd>Tab</kbd> and key combinations that include <kbd>Shift</kbd> or <kbd>Ctrl</kbd>).

## Accessibility Features

* **Keyboard navigation**: Each input is a native focusable element. The inputs are reached in the page tab order, and the arrow keys move between them.
* **Focus management**: With `AutoFocus` set to `true`, the component focuses the first empty input after the first render (the last input if all are filled). `FocusAsync` does the same. `FocusOutAsync` removes focus from all inputs. The focused input receives the `e-otp-input-focus` class. Selecting a filled input selects its character.
* **Screen readers**: Each input has its own `aria-label`, and the group is exposed with `role="group"`. Use `AriaLabels` and `HtmlAttributes` to give meaningful names.
* **Right-to-left**: The component adds the `e-rtl` class to the container when RTL is enabled in the Syncfusion Blazor service options. The component has no `EnableRtl` property.
* **Localization**: The default per-input labels are fixed English strings. Provide localized text through `AriaLabels`.
* **High contrast**: The source includes a `fluent2-highcontrast` theme stylesheet for the OTP Input.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Aria labels

The `AriaLabels` property takes an array of strings. The string at index `i` becomes the `aria-label` of the input at index `i`. If the array is shorter than `Length`, the remaining inputs keep the default labels.

### HTML attributes

`HtmlAttributes` are applied to the container `div`, not to the inputs. The exception is the `inputmode` key, which is read for each input. The `name` key is moved to the hidden input.

### Input types

* **Number**: `type="number"` with `inputmode="numeric"`. Non-digit keys are blocked by script, and non-digit characters in `Value` are ignored.
* **Text**: `type="text"` with `inputmode="text"`.
* **Password**: `type="password"` with `inputmode="text"`. The characters are masked by the browser.

### Disabled

When `Disabled` is `true`, every input has the native `disabled` attribute and cannot receive focus. There is no read-only option.

### Separator and placeholder

The separator text is rendered in a `span` between inputs. The component does not add `aria-hidden` to it. The placeholder is the native `placeholder` attribute of each input.

### Paste

A paste on an input reads the text through the browser clipboard API and fills the inputs from the current position. If the browser blocks clipboard access, the paste is not applied.

## Accessibility Notes

* The group has no accessible name unless you add one with `HtmlAttributes`.
* The default per-input labels are English and are not localized.
* There is no `aria-disabled`, `aria-invalid`, `aria-required` or `aria-describedby` support in the component.
* The Number type blocks keys through `keydown`. The check allows combinations with <kbd>Shift</kbd> and <kbd>Ctrl</kbd> but not <kbd>⌘</kbd>, so <kbd>⌘</kbd> + <kbd>V</kbd> on a Number type input can be blocked on Mac.
* RTL is enabled only through the global service option.

## See also

* [Accessibility in Blazor OTP Input](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
