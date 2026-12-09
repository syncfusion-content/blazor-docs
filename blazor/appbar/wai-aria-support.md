---
layout: post
title: WAI-ARIA Support in Blazor AppBar | Syncfusion
description: Elements, attributes and keyboard behavior that the Blazor AppBar component provides for accessibility.
platform: Blazor
control: AppBar
documentation: ug
---

# WAI-ARIA Support in Blazor AppBar

## Overview

The Blazor AppBar renders a native `<header>` element that contains its child content. The component does not add `role`, `aria-*`, or `tabindex` attributes and has no key handler. Accessibility of the contents depends on the child elements you place in the AppBar.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| Root `<header>` | Implicit landmark (native element) | The component renders `<header>` and does not set a `role` attribute. The landmark exposed to assistive technology is the browser's default for `<header>`. |
| Root `<header>` | Unmatched attributes (`HtmlAttributes`) | Any `aria-*`, `role` or other attributes supplied by the application are applied to the `<header>`. |
| `AppBarSeparator`, `AppBarSpacer` | None | No role or ARIA attributes are set in source. |

## Keyboard Interaction

The AppBar has no keyboard handler. Only native browser behavior applies.

| Windows | Mac | Action |
|---|---|---|
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next focusable child (such as a button or link) you place in the AppBar. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable child. |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | Handled by the focused child control, not by the AppBar. |

## Accessibility Features

### Right-to-left

When the global `EnableRtl` option is on, the `e-rtl` class is added to the `<header>`. The AppBar has no `EnableRtl` property of its own.

### Position, mode and color

`Position`, `Mode` and `ColorMode` only change CSS classes (for example, bottom position, dense or prominent height, light or dark color). They do not change any ARIA attribute.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Accessibility Notes

- The AppBar is not a focus target and has no `tabindex`.
- Give the `<header>` an accessible name with an unmatched attribute such as `aria-label="Main"` when more than one banner is needed. The component does not set one.
- Icon-only buttons placed inside the AppBar need their own accessible names; the AppBar does not provide them.

## See also

* [Accessibility in Blazor AppBar](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
