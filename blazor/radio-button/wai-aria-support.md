---
layout: post
title: WAI-ARIA Support in Blazor Radio Button | Syncfusion
description: Describes the roles, attributes, and keyboard behavior that the Blazor Radio Button renders, based on its implementation.
platform: Blazor
control: RadioButton
documentation: ug
---

# WAI-ARIA Support in Blazor Radio Button

## Overview

The Blazor Radio Button renders a native `<input type="radio">` followed by a `<label for>`. The radio role, group behavior, and arrow-key behavior come from the browser. The component adds no `role` and no `aria-*` attribute.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| `<input>` | `type="radio"` (implicit `radio` role) | Native element. |
| `<input>` | `name` | Rendered from `Name`. Radio buttons with the same `name` form one group in the browser. |
| `<input>` | `id` | A generated ID is used. The label references it. |
| `<input>` | `value`, `checked` | Rendered from `Value` and the checked state. |
| `<input>` | `disabled` | Rendered from `Disabled`. |
| `<label>` | `for` | References the input `id`. The `Label` text names the input. |
| `<input>` | Entries from `HtmlAttributes` | Applied to the `<input>`. |

## Keyboard Interaction

The keys below are native browser behavior for radio inputs that share a `name`. The component does not handle them.

| Windows | Mac | Action |
|---|---|---|
| <kbd>↑</kbd> / <kbd>←</kbd> | <kbd>↑</kbd> / <kbd>←</kbd> | Moves to and selects the previous radio button in the group. |
| <kbd>↓</kbd> / <kbd>→</kbd> | <kbd>↓</kbd> / <kbd>→</kbd> | Moves to and selects the next radio button in the group. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus into or out of the group. |

## Accessibility Features

### Keyboard navigation

Navigation inside a group depends on all buttons using the same `Name`. The component has no script for the keyboard.

### Screen readers

The input is named by the label text (`Label`). The component does not set `aria-label`. If `Label` is empty, an empty `<span>` is rendered inside the label and the input has no name unless one is supplied through `HtmlAttributes`.

### RTL

When `EnableRtl` is `true`, or RTL is enabled globally, the `e-rtl` class is set on the label. When `LabelPosition` is `Before` and `EnableRtl` is `true`, an additional right-position class is added. No ARIA attribute is changed.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Group behavior

Grouping comes from the native `name` attribute. The component does not render a `radiogroup` container or a group label.

### Disabled

The native `disabled` attribute is rendered. The component does not render `aria-disabled`.

### Persistence

With `EnablePersistence`, the checked state is stored in and restored from `localStorage`. This has no ARIA effect.

## Accessibility Notes

* Provide a group label (for example, a `<fieldset>` with `<legend>`, or a container with `role="radiogroup"` and a name) in your page. The component does not render one.
* `aria-disabled` is not rendered by this component.
* The component sets no `aria-required` or `aria-invalid`.

## See also

* [Accessibility in Blazor Radio Button](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
