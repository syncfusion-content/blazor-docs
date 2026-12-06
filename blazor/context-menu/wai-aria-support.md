---
layout: post
title: WAI-ARIA Support in Blazor Context Menu | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior of the Blazor Context Menu component, as implemented in its source.
platform: Blazor
control: Context Menu
documentation: ug
---

# WAI-ARIA Support in Blazor Context Menu

## Overview

The Blazor Context Menu renders a container with the `navigation` role. Inside it, each menu level is a `ul` with the `menu` role, and each item is an `li` with the `menuitem` role. Keyboard handling is done partly in Blazor (`@onkeydown` on the `ul` and `li` elements) and partly in a script that is attached to the container.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Container `div` | `role="navigation"` | Always rendered on the root element of the component. |
| Container `div` | `aria-label` | Defaults to an auto-generated value such as `contextmenu-0`. When `HtmlAttributes` contains an `aria-label` and does not contain an `id`, that value is used instead. |
| Menu level `ul` | `role="menu"` | Rendered for the root menu and for every opened submenu level. |
| Menu level `ul` | `tabindex="0"` | Makes each menu level focusable. The component focuses the root `ul` when the menu is positioned and opened. |
| Menu item `li` | `role="menuitem"` | Rendered for every non-separator item. |
| Menu item `li` | `tabindex="-1"` | Items are focusable by script or arrow keys, but are not in the Tab sequence. |
| Menu item `li` | `aria-label` | Set to the item text. A value supplied for the same attribute through the item's HTML attributes (`Fields.HtmlAttributes`) is applied after it and replaces it. |
| Separator `li` | `role="separator"` | Rendered for items that are marked as separators. |
| Menu item `li` | `aria-haspopup="true"` | Added only to items that have child items. |
| Menu item `li` | `aria-expanded="true"` or `"false"` | Added only to items that have child items. The value is `true` when the item carries the selected state at render time, otherwise `false`. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves focus to the next item in the current menu level. After the last item, focus returns to the first item. Separators, disabled items and hidden items are skipped. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Moves focus to the previous item in the current menu level. Focus wraps from the first item to the last. Separators, disabled items and hidden items are skipped. |
| <kbd>→</kbd> | <kbd>→</kbd> | Opens the submenu of the focused item when the item has child items. When `EnableRtl` is true (or RTL is enabled globally), <kbd>←</kbd> performs this action. |
| <kbd>←</kbd> | <kbd>←</kbd> | Closes the current submenu and returns focus to the parent item. This applies only when a submenu is open. When RTL is enabled, <kbd>→</kbd> performs this action. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the deepest open menu level. When only the root level is open, the context menu closes. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Selects the focused item (raises `ItemSelected`). If the item has child items, its submenu opens. Otherwise the menu closes. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves focus to the first item of the root menu level. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves focus to the last item of the root menu level. |

<kbd>Space</kbd> is not handled by the component.

## Accessibility Features

### Keyboard navigation

Arrow key navigation skips separators, disabled items and hidden items. The script calls `preventDefault` on key presses that originate from a menu item or menu element, which prevents default browser actions such as page scrolling while you navigate.

### Focus management

When the menu opens, the script focuses the root `ul`. For submenus opened with the keyboard, focus moves to the submenu; when a submenu closes through the keyboard, focus returns to the selected parent item.

### Right-to-left

When `EnableRtl` is true, or RTL is enabled globally through the Syncfusion Blazor service options, the open and close keys for submenus are swapped (<kbd>←</kbd> opens, <kbd>→</kbd> closes), and the `e-rtl` class is applied for layout.

### Touch and mobile

On devices (`IsDevice`), only the deepest opened level is rendered. For submenu levels a header row with a back icon is rendered. This header `li` has no role and responds to click only.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled items

A disabled item receives the `e-disabled` class. No `aria-disabled` attribute is rendered by the component. Keyboard navigation skips disabled items.

### Items with URLs

When an item has a `Url` and no template is used, the item content is rendered as an anchor (`a`) inside the `li`.

### Templates

When `MenuTemplates` provides an item template, the template replaces the item text and icon. The `li` keeps its `role`, `tabindex` and `aria-label` (item text).

### Icons

Icon `span` elements and the caret `span` that marks items with child items are rendered without `aria-hidden` or any other ARIA attribute.

## Accessibility Notes

* The root `ul` and the `li` items are not rendered with `aria-disabled`, `aria-orientation` or `aria-checked`.
* The `aria-expanded` value is calculated when the item is rendered from the selected state of the item. It is not updated by script.
* Opening the menu is triggered by the browser `contextmenu` event (and a touch handler) on the target; the component does not register any key combination to open it.
* `Home` and `End` act on the root level item list only, not on open submenus.
* Submenus are also opened by a mouse-over handler on items (not on devices).

## See also

* [Accessibility in Blazor Context Menu](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
