---
layout: post
title: WAI-ARIA Support in Blazor Menu Bar | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior of the Blazor Menu Bar component, as implemented in its source.
platform: Blazor
control: Menu Bar
documentation: ug
---

# WAI-ARIA Support in Blazor Menu Bar

## Overview

The Blazor Menu Bar renders its root items as a `ul` with the `menubar` role and each item as an `li` with the `menuitem` role. Submenus that open as popups are rendered by the Context Menu component internally, so they use the `menu` role. Keyboard handling is split between Blazor (`@onkeydown` on the `ul` and `li` elements) and a script attached to the Menu Bar container.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root `ul` | `role="menubar"` | Rendered for the root item list. In hamburger mode, nested item lists rendered inline also use this role. |
| Root `ul` | `tabindex="0"` | Makes the root list the Tab stop of the component. While a key is pressed inside the menu, the script sets it to `-1` and restores it to `0` after a Tab key press. |
| Menu item `li` | `role="menuitem"` | Rendered for every non-separator item in the root list. |
| Menu item `li` | `tabindex="-1"` | Items are focused by arrow keys or script, and are not in the Tab sequence. |
| Menu item `li` | `aria-label` | Set to the item text. A value supplied for the same attribute through the item's HTML attributes (`Fields.HtmlAttributes`) is applied afterwards and replaces it. |
| Menu item `li` | `aria-haspopup="true"` | Added only to items that have child items. |
| Menu item `li` | `aria-expanded="true"` or `"false"` | Added only to items that have child items. The value is `true` when the item carries the selected state at render time, otherwise `false`. |
| Popup submenu container `div` | `role="navigation"` and `aria-label` | Each opened popup submenu is a Context Menu instance. The label is auto-generated (for example `contextmenu-0`). |
| Popup submenu `ul` | `role="menu"`, `tabindex="0"` | One list per opened submenu level. |
| Popup submenu item `li` | `role="menuitem"`, `tabindex="-1"`, `aria-label` | Same as the Context Menu item; the label is the item text. |
| Popup submenu separator `li` | `role="separator"` | Rendered for separator items in popup submenus. |
| Hamburger icon `span` | `tabindex="0"` | Rendered only when `HamburgerMode` is true, `Target` is empty and `Orientation` is `Horizontal`. It has no role. |

## Keyboard Interaction

Key handling depends on `Orientation` and `HamburgerMode`.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>→</kbd> | <kbd>→</kbd> | Horizontal menu: moves focus to the next root item. Vertical menu: opens the submenu of the focused root item (<kbd>←</kbd> when RTL is enabled). Inside an open popup submenu: opens the submenu of the focused item when it has child items. |
| <kbd>←</kbd> | <kbd>←</kbd> | Horizontal menu: moves focus to the previous root item. Inside an open popup submenu: closes the submenu and returns focus to the parent item (<kbd>→</kbd> when RTL is enabled). |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Horizontal menu: opens the submenu of the focused root item. Vertical menu and open popup submenus: moves focus to the next item, wrapping at the end. Separators, disabled items and hidden items are skipped. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Vertical menu and open popup submenus: moves focus to the previous item, wrapping at the start. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Selects the focused item. If the item has child items, its submenu opens; otherwise the open menu closes. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Inside an open popup submenu: closes the deepest open level. It has no effect on the root list of a non-hamburger menu. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves focus to the first root item. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves focus to the last root item. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus out of the root list. When a popup submenu is open, it closes the submenu. |

## Accessibility Features

### Keyboard navigation

Arrow navigation skips separators, disabled items and hidden items. The script calls `preventDefault` on all keys except Tab and Shift+Tab pressed inside the Menu Bar.

### Focus management

* The root `ul` is the single Tab stop. When it receives focus from another element, the script moves focus to its first item and marks it with the `e-focused` class.
* When a popup submenu opens through the keyboard, focus moves into it. When it closes through the keyboard, focus returns to the selected parent item.

### Right-to-left

When `EnableRtl` is true, or RTL is enabled globally, the keys that open and close submenus are swapped and the `e-rtl` class is applied.

### Hamburger mode

In hamburger mode the menu items are rendered as an inline list. Arrow keys, <kbd>Enter</kbd>, <kbd>Home</kbd> and <kbd>End</kbd> work in that list.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Orientation

`Orientation` changes which arrow keys move between root items (see the keyboard table). The component does not render `aria-orientation`.

### Disabled items

A disabled item receives the `e-disabled` class. The component does not render `aria-disabled`. Keyboard navigation skips disabled items.

### Items with URLs

When an item has a `Url` and no template is used, the item content is rendered as an anchor (`a`) inside the `li`.

### Templates

When `MenuTemplates` provides an item template, it replaces the item text and icon. The `li` keeps `role`, `tabindex` and `aria-label` (item text).

## Accessibility Notes

* The Menu Bar container `div` has no role or `aria-label`. Only the root `ul` carries the `menubar` role.
* In non-hamburger mode, the popup submenus are announced through a `navigation` container with an auto-generated label such as `contextmenu-0`.
* Separator `li` elements in the root list have no `role`.
* `aria-expanded` is calculated when the item is rendered from the selected state of the item. It is not updated by script.
* The hamburger icon `span` is focusable but has no key handler and no role. The click handler is on its parent header `span`, so the header is operated by mouse or touch only.
* Submenus also open from a mouse-over handler.

## See also

* [Accessibility in Blazor Menu Bar](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
