---
layout: post
title: WAI-ARIA Support in Blazor DropDownButton | Syncfusion
description: Lists the WAI-ARIA roles, attributes and keyboard behavior implemented in the Blazor DropDownButton source.
platform: Blazor
control: DropDownButton
documentation: ug
---

# WAI-ARIA Support in Blazor DropDownButton

## Overview

The Blazor DropDownButton renders a button that opens a popup. The popup can contain a menu built from `Items` or custom content from `PopupContent`. This page lists the ARIA attributes and keyboard behavior that the component source sets. Attributes marked as conditional depend on the settings described in the table.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Button | `aria-haspopup="true"` | Added on every render pass of parameters unless an `aria-haspopup` value is already supplied through `HtmlAttributes`. |
| Button | `aria-expanded` | Set to `true` or `false` according to whether the popup is rendered. It is added only if `HtmlAttributes` does not already contain `aria-expanded`. It is changed to `true` when the popup opens and to `false` when it closes. |
| Button | `aria-label` | Set to `<Content> dropdownbutton` when `Content` is set, or `dropdownbutton` when it is not. A value supplied through `HtmlAttributes` is used instead. The default text is not localized. |
| Button | `aria-owns` | Set to the popup `id` when the popup opens, unless an `aria-owns` value already exists. See Accessibility Notes for the close behavior. |
| Popup container (`div`) | `role="navigation"` | Set on the popup container element that is rendered while the popup is open. |
| Menu (`ul.e-dropdown-menu`) | `role="menu"`, `tabindex="0"` | Rendered when `Items` is set. The menu receives focus when the popup opens, unless the popup contains a color palette. |
| Menu item (`li`) | `role="menuitem"` | Set on every non-separator item, unless the item already has a `role` attribute. |
| Menu item (`li`) | `tabindex="-1"` | Set on non-separator, non-disabled items, unless a `tabindex` is already present. |
| Menu item (`li`) | `aria-hidden="true"` | Set only when the item has `Disabled` set to `true` and is not a separator. |
| Separator item (`li`) | none | Separators have the `e-separator` class and no `role`. |
| Item link (`a`) | `href` | Rendered instead of plain text when the item has `Url` set and `ItemTemplate` is not used. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Opens the popup when the button has focus and the popup is closed. |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the popup when the button has focus and the popup is closed. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves focus to the next enabled item in the open popup. Separators and disabled items are skipped, and focus wraps from the last item to the first. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Moves focus to the previous enabled item in the open popup. Separators and disabled items are skipped, and focus wraps from the first item to the last. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | On a focused item, raises the `ItemSelected` event, closes the popup, and returns focus to the button. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the open popup and returns focus to the button. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the open popup and returns focus to the button. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Closes the open popup and returns focus to the button. |

Pressing <kbd>Enter</kbd> on the button itself is handled as a button click. The click handler toggles the popup. The component has no separate <kbd>Enter</kbd> key code for the button.

## Accessibility Features

### Keyboard navigation

Arrow keys move focus between menu items by script. The focused item receives the `e-focused` class and DOM focus. Items are focusable by script (`tabindex="-1"`) but are not in the Tab sequence.

### Focus management

When the popup opens, focus moves to the popup menu. When the popup closes through <kbd>Esc</kbd>, <kbd>Tab</kbd>, <kbd>Alt</kbd> + <kbd>↑</kbd> or item selection, focus returns to the button. When the popup closes by a click on the page, the script returns focus to the button only if the close came from a click inside the popup.

### Screen readers

Screen reader output depends on the attributes in the table above: `aria-haspopup`, `aria-expanded`, `aria-label` on the button, and `role` values on the popup and items.

### Right-to-left

Setting `EnableRtl` (or the global `EnableRtl` option) adds the `e-rtl` class to the button. No ARIA attribute or key mapping changes for RTL in the component source.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled state

`Disabled` is passed to the inner button. When `Disabled` is `true`, the menu `ul` is rendered without any items. A disabled item (`DropDownMenuItem.Disabled`) gets the `e-disabled` class and `aria-hidden="true"`, has no `tabindex`, and is skipped by arrow key navigation.

### Popup

The popup is created only when it is opened (`renderPopup`). The `OnOpen` event can cancel opening, which also applies to the <kbd>Space</kbd> and <kbd>Alt</kbd> + <kbd>↓</kbd> shortcuts.

### Item template and popup content

With `ItemTemplate`, the template output is rendered inside each `li`. The `role`, `tabindex` and `aria-hidden` values still come from the component. With `PopupContent`, the content is rendered inside the `role="navigation"` container, and the component adds no roles to it.

### URL items

When an item has `Url`, the text is rendered in an `a` element with an `href`.

## Accessibility Notes

* `role="button"` is not set by this component's source; the button element is rendered by the `SfButton` component of the Buttons package, which is not part of this repository.
* The `aria-disabled` attribute is not set by the source. Disabled items use `aria-hidden="true"`.
* The `aria-label` default is the fixed English word `dropdownbutton` and is not localized. Set `aria-label` through `HtmlAttributes` to provide a localized name.
* `aria-owns` is added on open. The close code removes it only when the key is absent (the condition is inverted), so the attribute remains after the popup closes.
* `aria-expanded` and `aria-haspopup` are added in `OnParametersSetAsync`, so they can be missing before the first parameter pass completes.
* The `Items` menu uses `aria-hidden` on disabled items, which removes them from the accessibility tree rather than announcing them as disabled.
* <kbd>Space</kbd> opens the popup only when it is closed and does not close it.
* The Enter-to-select handler uses `KeyboardEventArgs.Code`, so the numeric keypad <kbd>Enter</kbd> (`NumpadEnter`) is not handled for item selection by the C# handler.

## See also

* [Accessibility in Blazor DropDownButton](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
