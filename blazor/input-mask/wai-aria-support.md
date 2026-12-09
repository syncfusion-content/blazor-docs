---
layout: post
title: WAI-ARIA Support in Blazor Input Mask | Syncfusion
description: Learn the WAI-ARIA roles, attributes, keyboard behavior and accessibility features that the Blazor Input Mask component renders.
platform: Blazor
control: Input Mask
documentation: ug
---

# WAI-ARIA Support in Blazor Input Mask

## Overview

The Blazor Input Mask (`SfMaskedTextBox`) renders a native HTML `input` element through the shared input base. It adds the roles and attributes listed on this page. Mask handling is done by script on the input. The component does not register keyboard shortcuts of its own.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| `input` | `role="textbox"` | Set during initialization. |
| `input` | `aria-label="maskedinput"` | Passed to the input base as an additional attribute. A value supplied through `HtmlAttributes` can replace it. |
| `input` | `aria-disabled` | Always rendered. `true` when `Enabled` is `false`, otherwise `false`. The native `disabled` attribute is added together with `aria-disabled="true"`. |
| `input` | `readonly` | Set when `Readonly` is `true`. `aria-readonly` is not set. |
| `input` | `tabindex` | Set to the `TabIndex` value. Set to `-1` when `Enabled` is `false`. |
| `label` | `for="<ID>"` | Rendered only when `FloatLabelType` is `Auto` or `Always`. Associates the `Placeholder` text with the input. |
| Clear icon `span` | `role="button"`, `aria-label="clear"` | Rendered when `ShowClearButton` is `true`. |

## Keyboard Interaction

The component has no component-specific keyboard shortcuts. The script handles typed characters, <kbd>Backspace</kbd>, <kbd>Delete</kbd>, cut and paste to keep the text in the mask format. Other keys use native input behavior.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the input according to the page tab order, and out of it. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable element. |
| <kbd>Backspace</kbd> / <kbd>Delete</kbd> | <kbd>Delete</kbd> / <kbd>Fn</kbd> + <kbd>Delete</kbd> | Restores the prompt character (or the literal at that position) instead of removing the character. |

## Accessibility Features

* **Keyboard navigation**: The input is a native focusable element. `TabIndex` sets its position in the tab order. When `Enabled` is `false`, `tabindex` is `-1`.
* **Focus management**: `FocusAsync` and `FocusOutAsync` move focus to and from the input. The container receives the `e-input-focus` class while the input is focused. The clear icon is hidden when the input loses focus.
* **Screen readers**: The behavior depends on the attributes listed above. Provide a meaningful `aria-label` through `HtmlAttributes` when the default is not sufficient.
* **Right-to-left**: Set `EnableRtl` to `true`, or enable RTL in the Syncfusion Blazor service options. The component adds the `e-rtl` class to the container.
* **Validation**: Inside an `EditForm`, the container receives the `EditContext` field classes. See [Validation](#validation).
* **Disabled parent fieldset**: When the component is rendered inside a disabled `fieldset`, it sets `Enabled` to `false` after initialization.
* **High contrast**: The source includes a `fluent2-highcontrast` theme stylesheet for the Input Mask.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Mask, prompt characters and literals

The `input` value contains the mask format, including prompt characters (`PromptChar`) and literal characters. These characters are part of the text of the element.

### Placeholder and floating label

When `FloatLabelType` is `Auto` or `Always`, the `Placeholder` is rendered in a `label` linked with `for`. When `FloatLabelType` is `Never`, `Placeholder` is rendered as the native `placeholder` attribute. When a `Placeholder` is set and there is no `Value`, the mask text is placed in the input on focus.

### Clear button

The clear icon has `role="button"` and `aria-label="clear"`. It has no `tabindex` and responds to mouse and touch events only.

### Validation

The component does not set `aria-invalid`, `aria-required` or `aria-describedby`. To expose validation state to assistive technologies, provide them with `HtmlAttributes` and show a validation message component.

### Disabled and read-only

* **Disabled**: `disabled` and `aria-disabled="true"` are set and `tabindex` is `-1`.
* **Read-only**: Only the native `readonly` attribute is set. The input stays focusable.

## Accessibility Notes

* `aria-readonly`, `aria-labelledby`, `aria-required`, `aria-invalid`, `aria-describedby` and `aria-multiline` are not set by the component.
* The default `aria-label` (`maskedinput`) and the clear label (`clear`) are fixed English strings.
* The clear icon is not keyboard focusable.
* The prompt characters of the mask are part of the input text, so they are present in the element value that assistive technologies read.

## See also

* [Accessibility in Blazor Input Mask](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
