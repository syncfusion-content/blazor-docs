---
layout: post
title: WAI-ARIA Support in Blazor TextBox | Syncfusion
description: Learn the WAI-ARIA roles, attributes, keyboard behavior and accessibility features that the Blazor TextBox component renders.
platform: Blazor
control: TextBox
documentation: ug
---

# WAI-ARIA Support in Blazor TextBox

## Overview

The Blazor TextBox renders a native HTML `input` element (or a `textarea` element when `Multiline` is `true`) and adds the WAI-ARIA roles and attributes listed on this page. Keyboard handling is the native browser behavior of the element. The component does not register its own keyboard shortcuts.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| `input` | `role="textbox"` | Set when the `Type` property is `Text` (the `type` attribute is `text`). It is not added for other types such as `Password` or `Email`. |
| `textarea` (when `Multiline` is `true`) | `role="textbox"` | Always set on the multiline element. |
| `input` / `textarea` | `aria-label="textbox"` | Set to `textbox` by default. It is not set when an `aria-label` is already provided through `HtmlAttributes` or `InputAttributes`. |
| `input` / `textarea` | `aria-labelledby="label_<ID>"` | Points to the floating label element. Set when `FloatLabelType` is `Always`, or when it is `Auto` and the component is rendered while not focused. The source does not remove the attribute afterwards. |
| `input` / `textarea` | `aria-disabled` | Always rendered. `true` when `Enabled` is `false`, otherwise `false`. The native `disabled` attribute is added together with `aria-disabled="true"`. |
| `input` / `textarea` | `aria-readonly="true"` | Set together with the native `readonly` attribute when `Readonly` is `true`. Both attributes are removed otherwise. |
| `input` / `textarea` | `tabindex` | Set to the `TabIndex` value (default `0`). Set to `-1` when `Enabled` is `false`. |
| `label` | `for="<ID>"` | Rendered only when `FloatLabelType` is `Auto` or `Always`. Associates the `Placeholder` text with the input. |
| Clear icon `span` | `role="button"`, `aria-label="close"` | Rendered when `ShowClearButton` is `true`, `FloatLabelType` is `Auto` or `Always`, and icons were added with `AddIconAsync`. |
| Clear icon `span` | `aria-hidden="true"` | Rendered when `ShowClearButton` is `true` in all other cases (no floating label, or floating label without added icons). No `role` or `aria-label` is set in this case. |
| Icon `span` added with `AddIconAsync` | none | The component renders only the icon class and the event handlers you supply. No role, label or `tabindex` is added. |

## Keyboard Interaction

The TextBox has no component-specific keyboard shortcuts. Typing, caret movement, selection, copy, cut and paste use the native behavior of the browser for the `input` or `textarea` element.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the TextBox according to the page tab order, and out of it. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable element. |

## Accessibility Features

* **Keyboard navigation**: The input is a native focusable element. `TabIndex` sets its position in the tab order. When `Enabled` is `false`, `tabindex` is `-1`.
* **Focus management**: `FocusAsync` and `FocusOutAsync` move focus to and from the input through script. The container receives the `e-input-focus` class while the input is focused.
* **Screen readers**: The behavior depends on the attributes listed above. Supply your own `aria-label` through `HtmlAttributes` for a meaningful accessible name.
* **Right-to-left**: Set `EnableRtl` to `true`, or enable RTL in the Syncfusion Blazor service options. The component adds the `e-rtl` class to the container.
* **Validation**: Inside an `EditForm`, the container receives the `EditContext` field classes and the `e-error` or `e-success` classes. See [Feature-Specific Accessibility Behavior](#validation).
* **Disabled parent fieldset**: When the TextBox is rendered inside a disabled `fieldset`, the component sets `Enabled` to `false` after initialization.
* **High contrast**: The source includes a `fluent2-highcontrast` theme stylesheet for the TextBox.
* **Touch**: The clear icon handles `touchstart` in addition to mouse events.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Floating label and placeholder

When `FloatLabelType` is `Auto` or `Always`, the `Placeholder` text is rendered in a `label` element linked with `for`, and the native `placeholder` attribute is removed. When `FloatLabelType` is `Never`, `Placeholder` is rendered as the native `placeholder` attribute.

### Multiline

When `Multiline` is `true`, a `textarea` with `role="textbox"` is rendered instead of the `input`. The other attributes in the table above apply to the `textarea` in the same way.

### Clear button

The clear icon responds to mouse and touch events only. It has no `tabindex` and no key handler, so keyboard users clear the value by editing the text. The clear action is ignored when the component is disabled or read-only.

### Validation

The component does not set `aria-invalid` or `aria-describedby`. To expose validation state to assistive technologies, provide them with `HtmlAttributes` and show a validation message component. When `ValidateOnInput` is `true`, validation runs while typing instead of on blur.

### Disabled and read-only

* **Disabled**: `disabled` and `aria-disabled="true"` are set and `tabindex` is `-1`.
* **Read-only**: `readonly` and `aria-readonly="true"` are set. The input stays focusable.

## Accessibility Notes

* `role="textbox"` is added only for `Type="Text"` (and for the multiline `textarea`). Other types rely on the native role of the `input` type.
* When a floating label is used, both `aria-label="textbox"` and `aria-labelledby` can be present on the same element, unless you provide your own `aria-label`.
* The clear icon has a `role="button"` and an `aria-label` only when a floating label and added icons are both present. Otherwise it is hidden with `aria-hidden="true"`.
* The clear icon is not keyboard focusable.
* The default `aria-label` value (`textbox`) and the clear label (`close`) are fixed English strings.
* `aria-placeholder` is not set by the component.

## See also

* [Accessibility in Blazor TextBox](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
