---
layout: post
title: WAI-ARIA Support in Blazor Breadcrumb | Syncfusion
description: Elements, ARIA attributes and keyboard behavior implemented by the Blazor Breadcrumb component.
platform: Blazor
control: Breadcrumb
documentation: ug
---

# WAI-ARIA Support in Blazor Breadcrumb

## Overview

The Blazor Breadcrumb renders a native `<nav>` element that contains ordered lists (`<ol>`) of items (`<li>`). Items are links (`<a>`), or a `<span>` for the active item when `EnableActiveItemNavigation` is `false`. The overflow menu button, the collapsed button and the overflow popup have extra attributes described below.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| Root `<nav>` | Implicit navigation landmark (native element) | No `role` attribute is rendered. |
| Root `<nav>` | `aria-label="breadcrumb"` | Always set. If you pass your own `aria-label` as an unmatched attribute, your value is used instead. |
| Root `<nav>` | `aria-disabled` | Always set to `true` when `Disabled` is `true`, otherwise `false`. |
| Item `<li>` | `aria-disabled` | Always set. `true` when the item's `Disabled` is `true`, otherwise `false`. |
| Item `<li>` | `aria-current="page"` | Set only on the item that is the active item (the last item, or the item that matches `ActiveItem`). |
| Item link `<a>` | `tabindex="-1"` | Set only when the Breadcrumb or the item is disabled. |
| Item link `<a>` | `aria-label="home"` | Set only when the item has no `Text` (icon-only item). The value is a fixed English string. |
| Overflow menu button `<li>` (`OverflowMode="Menu"`) | `aria-label="breadcrumb-menu-button"`, `tabindex="0"` | Rendered when items overflow `MaxItems`. The label is a fixed English string. |
| Collapsed button `<li>` (`OverflowMode="Collapsed"`) | `aria-label="breadcrumb-collapsed-button"`, `tabindex="0"` | Rendered while the items are collapsed. The label is a fixed English string. |
| Overflow popup `<ul>` | `role="menu"`, `tabindex="0"` | Rendered when the menu popup is open. The items inside are `<li>` elements without a `menuitem` role. |

## Keyboard Interaction

| Windows | Mac | Action |
|---|---|---|
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | Native browser behavior. Moves between the item links, the menu or collapsed button, and the popup list. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | On a focused item link, native link activation. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | On the overflow menu button, opens or closes the popup (handled on key up). |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | On the collapsed button, expands the hidden items (handled on key up). |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the overflow popup (handled by the script while the popup is open). |

## Accessibility Features

### Focus management

When the overflow popup opens, the script moves focus to the popup `<ul>`. A mouse click outside the menu button and popup closes it.

### Right-to-left

`EnableRtl` (or the global `EnableRtl` option) adds the `e-rtl` class to the Breadcrumb and to the overflow popup. No ARIA attribute changes.

### Disabled state

A disabled Breadcrumb or item sets `aria-disabled="true"` and the `e-disabled` class. Links of disabled items also get `tabindex="-1"`.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Overflow modes

- `Menu`: overflowing items move to a popup opened by the menu button.
- `Collapsed`: middle items are hidden behind the collapsed button until it is activated.
- `Hidden`, `Wrap`, `Scroll`: no extra buttons or ARIA attributes are added.

### Templates

`ItemTemplate` replaces the rendered link or span, so the link-related attributes in the table (`tabindex`, `aria-label="home"`) are not rendered. The `<li>` attributes are still rendered. `SeparatorTemplate` replaces the default `/` separator.

### Active item

With `EnableActiveItemNavigation="false"` the active item is a `<span>` instead of a link, so it is not focusable. It still has `aria-current="page"` on its `<li>`.

## Accessibility Notes

- The labels `home`, `breadcrumb-menu-button` and `breadcrumb-collapsed-button` are hard-coded English strings; they do not use the localizer.
- The menu button and collapsed button are `<li>` elements with `tabindex="0"` but no `button` role.
- The `<li>` separators are rendered as list items without `aria-hidden`.
- The menu button and collapsed button respond to <kbd>Enter</kbd> only, not <kbd>Space</kbd>.
- The popup list has `role="menu"` but its children have no `menuitem` role and there is no arrow-key navigation.
- A disabled item's link is only removed from the tab order; the link keeps its `href`.

## See also

* [Accessibility in Blazor Breadcrumb](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
