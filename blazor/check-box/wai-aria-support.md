---
layout: post
title: WAI-ARIA Support in Blazor CheckBox | Syncfusion
description: Describes the roles, attributes, and keyboard behavior that the Blazor CheckBox component renders, based on its implementation.
platform: Blazor
control: CheckBox
documentation: ug
---

# WAI-ARIA Support in Blazor CheckBox

## Overview

The Blazor CheckBox renders a native `<input type="checkbox">` inside a `<label>`, wrapped in a `<div>`. The checkbox role, checked state, and Space key behavior come from the native input. The component adds `aria-disabled` on the wrapper and an `aria-label` fallback on the label when no visible label is given.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| `<input>` | `type="checkbox"` (implicit `checkbox` role) | Native element. The component does not set `role` or `aria-checked`. |
| `<input>` | `id` | Set from the generated or supplied ID. The `<label for>` points to it. |
| `<input>` | `disabled` | Rendered from `Disabled`. |
| `<input>` | `checked`, `indeterminate` | Rendered from `Checked` and `Indeterminate`. See Accessibility Notes. |
| Wrapper `<div>` | `aria-disabled="true"` or `"false"` | Always rendered. Reflects `Disabled`. |
| `<label>` | `for` | References the input `id`, so the label text names the input. |
| `<label>` | `aria-label` | Rendered only when both `Label` and `ChildContent` are empty. The value is the `aria-label` supplied in `HtmlAttributes` (removed from the input and moved to the label), otherwise `checkbox`. |
| Wrapper `<div>` | `title`, `readonly` | Rendered only when `title` or `readonly` is present in `HtmlAttributes`. |
| Frame `<span>` | `aria-hidden="true"` | The visual check frame is hidden from assistive technologies. |

## Keyboard Interaction

| Windows | Mac | Action |
|---|---|---|
| <kbd>Space</kbd> | <kbd>Space</kbd> | Toggles the focused checkbox (native browser behavior). |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to or from the checkbox (native browser behavior). |

The component script also reacts to <kbd>Space</kbd> on key down by adding the `e-focus` CSS class to the wrapper. It does not change the checked state.

## Accessibility Features

### Keyboard navigation

The input is in the tab order unless `Disabled` is `true`.

### Focus management

A script adds the `e-focus` class to the wrapper when the input receives focus from the keyboard, and removes it on blur. Focus received after a mouse press does not add the class.

### Screen readers

The input is named by its associated label (`Label` or `ChildContent`). When neither is provided, the `aria-label` fallback is used.

### RTL

When `EnableRtl` is `true`, or RTL is enabled globally, the `e-rtl` class is added to the wrapper. No ARIA attribute is changed.

### Localization

The component has no localization keys. The fallback `aria-label` value `checkbox` is fixed text.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Indeterminate and tri-state

`Indeterminate` and `EnableTriState` change the CSS class on the frame (`e-stop`). The component does not set `aria-checked="mixed"`. The `indeterminate` value is rendered as an attribute on the input, and no component script sets the DOM `indeterminate` property.

### Label position

`LabelPosition` changes only the order of the label text and the frame inside the `<label>`. The label-to-input association is the same.

### Disabled

A disabled checkbox has the native `disabled` attribute and `aria-disabled="true"` on the wrapper.

## Accessibility Notes

* The mixed (indeterminate) state is shown visually through a CSS class. No ARIA attribute exposes it.
* The `aria-label` fallback `checkbox` is not descriptive. Provide `Label`, `ChildContent`, or an `aria-label` in `HtmlAttributes`.
* `aria-disabled` is on the wrapper `<div>`, not on the input.
* The component sets no `aria-invalid` or `aria-required`.

## See also

* [Accessibility in Blazor CheckBox](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
