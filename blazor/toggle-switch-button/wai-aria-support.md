---
layout: post
title: WAI-ARIA Support in Blazor Toggle Switch Button | Syncfusion
description: Describes the roles, attributes, and keyboard behavior that the Blazor Toggle Switch Button renders, based on its implementation.
platform: Blazor
control: Toggle Switch Button
documentation: ug
---

# WAI-ARIA Support in Blazor Toggle Switch Button

## Overview

The Blazor Toggle Switch Button (`SfSwitch`) renders a native `<input type="checkbox">` with a fixed `aria-label` and an `aria-disabled` attribute. The track, labels, and handle are `<span>` elements. The component does not set `role="switch"`.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| `<input>` | `type="checkbox"` (implicit `checkbox` role) | Native element. No `role="switch"` is set. |
| `<input>` | `aria-label="switch"` | Fixed text, always rendered. `HtmlAttributes` entries are rendered after it on the same element. |
| `<input>` | `aria-disabled="true"` or `"false"` | Always rendered. Reflects `Disabled`. |
| `<input>` | `disabled` | Rendered from `Disabled`. |
| `<input>` | `checked`, `name`, `value`, `id` | Rendered from the matching properties. |
| `<span class="e-switch-on">`, `<span class="e-switch-off">` | None | Show `OnLabel` and `OffLabel` text. They are not linked to the input and have no `aria-hidden`. |

## Keyboard Interaction

| Windows | Mac | Action |
|---|---|---|
| <kbd>Space</kbd> | <kbd>Space</kbd> | Toggles the focused switch (native checkbox behavior). |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to or from the switch (native behavior). |

The component script adds the `e-focus` class on focus and removes it on blur, mouse down, and <kbd>Space</kbd> key up. It does not change the checked state.

## Accessibility Features

### Keyboard navigation

The input is in the tab order unless `Disabled` is `true`.

### Focus management

The `e-focus` class on the container is set by script after the input receives focus. It is a visual indicator only.

### Screen readers

The input is exposed as a checkbox with the name `switch` unless the name is replaced through `HtmlAttributes`. The checked state comes from the native `checked` property. `OnLabel` and `OffLabel` text is plain content next to the input.

### RTL

When `EnableRtl` is `true`, or RTL is enabled globally, the `e-rtl` class is added to the container. No ARIA attribute is changed.

### Touch

The container handles touch start, move, and end to support dragging the handle. This does not affect ARIA attributes.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### On and off labels

`OnLabel` and `OffLabel` are rendered as text in the track. They do not become the accessible name of the input.

### Disabled

A disabled switch renders `disabled` and `aria-disabled="true"` on the input.

### Persistence

With `EnablePersistence`, the checked state is stored in `localStorage`. This has no ARIA effect.

## Accessibility Notes

* The role is `checkbox`, not `switch`. The component does not render `role="switch"`.
* The default name `switch` is not descriptive. Supply an `aria-label` through `HtmlAttributes`, or label the input with an external `<label for>` that uses the input `id`.
* No `<label>` element is rendered by the component.

## See also

* [Accessibility in Blazor Toggle Switch Button](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
