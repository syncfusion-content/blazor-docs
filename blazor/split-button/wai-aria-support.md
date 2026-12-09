---
layout: post
title: WAI-ARIA Support in Blazor SplitButton | Syncfusion
description: Lists the WAI-ARIA roles, attributes and keyboard behavior implemented in the Blazor SplitButton source.
platform: Blazor
control: SplitButton
documentation: ug
---

# WAI-ARIA Support in Blazor SplitButton

## Overview

The Blazor SplitButton renders a primary action button and a secondary DropDownButton inside an `e-split-btn-wrapper` container. The secondary button opens a popup menu from `Items` or `PopupContent`. The popup and the secondary button use the DropDownButton implementation, so its behavior applies here.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Primary button | `aria-label` | Uses an `aria-label` from `HtmlAttributes` if present. Otherwise it is the `Content` text, or the localized text for the key `SplitButton` (default `SplitButton`) when `Content` is empty (icon-only button). |
| Secondary (arrow) button | `aria-label` | Localized text for the key `DropDownButton_MoreOptions`. The default is `More Options`. |
| Secondary button | `tabindex="-1"` | Always set, so the arrow button is not in the Tab sequence. |
| Secondary button | `aria-haspopup="true"` | Set by the inner DropDownButton. |
| Secondary button | `aria-expanded` | `true` when the popup is open, otherwise `false`. |
| Secondary button | `aria-owns` | Set to the popup `id` when the popup opens. See Accessibility Notes. |
| Popup container (`div`) | `role="navigation"` | Rendered while the popup is open. |
| Menu (`ul`) | `role="menu"`, `tabindex="0"` | Rendered when `Items` is set. |
| Menu item (`li`) | `role="menuitem"` | Set on non-separator items. |
| Menu item (`li`) | `tabindex="-1"` | Set on non-separator, non-disabled items. |
| Menu item (`li`) | `aria-hidden="true"` | Set only on disabled items. |

## Keyboard Interaction

Keys on the primary button are forwarded to the secondary DropDownButton handler. Keys inside the open popup are handled by the popup script.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Opens the popup when the primary button has focus and the popup is closed. |
| <kbd>Enter</kbd> (on primary button) | <kbd>Enter</kbd> (on primary button) | Opens the popup when it is closed. The `Clicked` event is also raised by the button click. |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the popup when the primary button has focus and the popup is closed. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves focus to the next enabled item in the open popup. Separators and disabled items are skipped, and focus wraps from the last item to the first. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Moves focus to the previous enabled item in the open popup. Separators and disabled items are skipped, and focus wraps from the first item to the last. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | On a focused item, raises the `ItemSelected` event, closes the popup, and returns focus to the button. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the open popup and returns focus to the button. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the open popup and returns focus to the button. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Closes the open popup and returns focus to the button. |

## Accessibility Features

### Keyboard navigation

The primary button is the only part of the split button in the Tab sequence because the arrow button has `tabindex="-1"`. The popup is opened from the primary button with <kbd>Enter</kbd>, <kbd>Space</kbd> or <kbd>Alt</kbd> + <kbd>↓</kbd>. Arrow keys move focus between popup items.

### Focus management

Opening the popup moves focus to the menu. Closing it with <kbd>Esc</kbd>, <kbd>Tab</kbd>, <kbd>Alt</kbd> + <kbd>↑</kbd> or item selection returns focus to the button element of the DropDownButton, which is the secondary button.

### Screen readers

Screen reader output depends on the names and state attributes in the table above.

### Right-to-left

`EnableRtl` (or the global `EnableRtl` option) adds the `e-rtl` class to the wrapper and passes `EnableRtl` to both buttons. No ARIA attribute or key mapping changes.

### Localization

The default accessible names `SplitButton` and `More Options` can be replaced through the localizer using the keys `SplitButton` and `DropDownButton_MoreOptions`.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled state

`Disabled` is passed to both buttons. Disabled menu items get `aria-hidden="true"` and are skipped by arrow key navigation.

### Popup

The popup is rendered only while open. The `OnOpen` event can cancel opening, including for keyboard shortcuts.

### Templates

`PopupContent` is rendered inside the popup container. The component adds no roles to it.

## Accessibility Notes

* The default `aria-label` for the primary button is set in the component and reads the `Content` text. If `Content` is empty, an icon-only button is named `SplitButton` unless you set `aria-label` in `HtmlAttributes`.
* The popup's focus return goes to the secondary button, not the primary button.
* Pressing <kbd>Enter</kbd> on the primary button opens the popup and also raises the browser click, so `Clicked` is raised as well.
* `aria-owns` is added on open and not removed on close (inverted condition in the close code).
* `role="button"` and `aria-disabled` are not set by this source.
* The container has no `role="group"`.

## See also

* [Accessibility in Blazor SplitButton](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
