---
layout: post
title: WAI-ARIA Support in Blazor SpeedDial | Syncfusion
description: Describes the roles, attributes, and keyboard behavior that the Blazor SpeedDial component renders, based on its implementation.
platform: Blazor
control: SpeedDial
documentation: ug
---

# WAI-ARIA Support in Blazor SpeedDial

## Overview

The Blazor SpeedDial renders a floating action button (`SfFab`, a native `<button>`) and, when `Items` or `PopupTemplate` is set, a popup. Items render as `<li role="menuitem">` inside a `<ul role="menu">`. Keyboard handling is on the button. Focus stays on the button while the active item is shown with a CSS class.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| Button | `aria-expanded` | Set from the open state. The value is a .NET Boolean passed to the element, so the exact rendered form depends on Blazor attribute rendering. Verify in the browser. |
| Button | `aria-haspopup` | Set only when the popup is rendered (`Items` has entries or `PopupTemplate` is set). |
| Button | `aria-controls` | Set only when the popup is rendered. The value is `<id>_popup`. See Accessibility Notes. |
| Button | `disabled` | Rendered from `Disabled` through the inner `SfFab`. |
| `<ul>` | `role="menu"` | Rendered when the popup uses `Items` (not `PopupTemplate`). |
| `<li>` | `role="menuitem"` | Rendered for every item. |
| `<li>` | `aria-label` | The item `Text`. Rendered only when `Text` is not empty. |
| `<li>` | `title` | The item `Title`. Rendered only when `Title` is not empty. |
| `<li>` | `aria-disabled` | Set only when the item has `Disabled` set to `true`. |
| `<li>` | `id` | The item `ID`, or `<id>_li_<index>` when no `ID` is set. |
| Popup `<div>` | Entries from the component's internal attributes | Contains position styles. No `role` and no `aria-label` are set on this element. |

## Keyboard Interaction

Keys are handled on the SpeedDial button.

| Windows | Mac | Action |
|---|---|---|
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | When the popup is open and an item is active, raises `ItemClicked` for that item and closes the popup. Otherwise toggles the popup (ignored when `OpensOnHover` is `true`). |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup. |
| <kbd>→</kbd> / <kbd>↓</kbd> | <kbd>→</kbd> / <kbd>↓</kbd> | Linear mode: moves the active item to the next enabled item. Radial mode: moves to the next or previous enabled item, depending on the `Position` and the radial `Direction` (clockwise or anticlockwise). |
| <kbd>←</kbd> / <kbd>↑</kbd> | <kbd>←</kbd> / <kbd>↑</kbd> | Linear mode: moves the active item to the previous enabled item. Radial mode: the reverse of <kbd>→</kbd> / <kbd>↓</kbd> for the same axis. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Activates the first enabled item. |
| <kbd>End</kbd> | <kbd>End</kbd> | Activates the last enabled item. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Resets the active item index. The popup is not closed by the component. |

Arrow, Home, and End keys work only while the popup is open and the popup is built from `Items`. They do nothing when `PopupTemplate` is used. The direction that is "next" or "previous" in Linear mode is reversed when the popup is laid out in reverse (vertical bottom or horizontal right).

## Accessibility Features

### Keyboard navigation

Disabled items are skipped by Home, End, and the arrow keys.

### Focus management

DOM focus stays on the button. The active item gets the `e-speeddial-active-li` CSS class. The component does not set `aria-activedescendant`. For `PopupTemplate`, a script calls `focus()` on the popup element after the open animation finishes.

### Screen readers

Menu, menu item, name, and disabled information come from the attributes above. Item changes of the active item are visual (CSS class) only.

### Popup

The popup closes on <kbd>Esc</kbd>, on a click outside the control (document click handled by a script), on item activation, and on a click on the overlay when `IsModal` is `true`. With `OpensOnHover`, mouse enter and leave also open and close it.

### RTL

When RTL is enabled globally (service options), the `e-rtl` class and mirrored position classes are applied to the popup. No ARIA attribute is changed.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Items

Each item is a menu item. Icon-only items without `Text` have no `aria-label`; use `Title`, `ItemTemplate`, or `HtmlAttributes` on the item to provide a name.

### Popup template

With `PopupTemplate`, no `menu` or `menuitem` roles are rendered. The popup `<div>` receives an attribute named `tab-index` (with a hyphen) while the popup is open, which is not the HTML `tabindex` attribute. The template content is responsible for its own semantics and keyboard support.

### Modal

`IsModal` renders an overlay `<div>` that closes the popup on click. The overlay has no role, and the component sets no `aria-modal` and does not trap focus.

### Hover

`OpensOnHover` opens the popup on mouse hover. The button's Enter and Space keys do not toggle the popup in this mode.

## Accessibility Notes

* `aria-controls` is set to `<id>_popup`, but the popup `<div>` has no `id` attribute set in the component source. The reference does not point to an element unless the application adds a matching `id`.
* The popup container has no `aria-label`. Only items can have `aria-label`.
* `aria-expanded`, `aria-haspopup`, and `aria-disabled` are passed as Boolean values. Confirm the rendered text in the browser.
* Active item changes are conveyed by a CSS class, not by `aria-activedescendant` or focus movement.
* Clicking a disabled item is not blocked in the component code. The `e-disabled` class is added for styling.

## See also

* [Accessibility in Blazor SpeedDial](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
