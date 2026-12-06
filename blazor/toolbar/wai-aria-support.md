---
layout: post
title: WAI-ARIA Support in Blazor Toolbar | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior implemented by the Blazor Toolbar component.
platform: Blazor
control: Toolbar
documentation: ug
---

# WAI-ARIA Support in Blazor Toolbar

## Overview

The Blazor Toolbar renders its root and item markup from Razor and uses a script for keyboard navigation, overflow handling and scrolling. This page lists the roles, ARIA attributes and keys that the implementation sets, and the condition under which each is set.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Toolbar root | `role="toolbar"` | Rendered on the root element. |
| Toolbar root | `aria-orientation` | `horizontal` by default. `vertical` when the toolbar has the `e-vertical` CSS class. The script updates it when the orientation changes. |
| Toolbar root | `aria-disabled` | Rendered as `false`. `DisableAsync` adds the `e-overlay` class and stops key handling, but the reviewed script does not update this attribute. |
| Toolbar root | Custom attributes | Any entry in `HtmlAttributes`, for example `aria-label`, is rendered on the root. The component does not set `aria-label` itself. |
| Item button | `<button type="button">` | Rendered for items with type `Button` and no `Template`. |
| Item button | `aria-label` | Set to the item `Text`, or to `TooltipText` when `Text` is empty. It is not set when both are empty. |
| Item button | `aria-disabled` | Rendered as `true` when the item is `Disabled`, otherwise `false`. |
| Item button | `tabindex`, `data-tabindex` | Rendered from the item `TabIndex` (default `-1`). The script moves `tabindex` to the focused item. |
| Item container | `title` | Rendered from `TooltipText` when it is set. |
| Template item | `tabindex` | Rendered on the item from `TabIndex` only when `TabIndex` is greater than `-1`. The script moves it to the first focusable child. |
| Aligned groups | `role="group"` | Set by the script on the left, center and right containers that are created when items use alignment. |
| Overflow button | `role="button"`, `tabindex="0"`, `aria-haspopup="true"`, `aria-label` | Set by the script only when items overflow in `Popup` or `Extended` mode. The label comes from the `Toolbar_Overflow` localization key, with `overflow` as the script fallback. |
| Overflow button | `aria-expanded` | Set to `true` or `false` by the script when the popup opens or closes. It is not present before the first open or close. |
| Scroll buttons | `role="button"`, `aria-label`, `aria-disabled` | Created in `Scrollable` mode. Horizontal labels are `Scroll left` and `Scroll right`. `aria-disabled` is `true` while the button cannot scroll further. |

## Keyboard Interaction

Keyboard handling is on by default and is controlled by `AllowKeyboard`. Keys are ignored when focus is in an `input` or `textarea`, and when the Toolbar is disabled.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>→</kbd> | <kbd>→</kbd> | Moves focus to the next enabled, visible item. Not applied in a vertical toolbar. |
| <kbd>←</kbd> | <kbd>←</kbd> | Moves focus to the previous enabled, visible item. Not applied in a vertical toolbar. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | In a vertical toolbar, moves focus to the next item. In a horizontal toolbar, moves focus into the open overflow popup and then to the next popup item. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | In a vertical toolbar, moves focus to the previous item. In a horizontal toolbar, moves focus to the previous popup item while focus is in the popup. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves focus to the first item. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves focus to the last item. When the popup is open, moves focus to the last item in the popup. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | On the overflow button, opens or closes the popup. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the overflow popup, except in `Extended` mode. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus out of the toolbar. If focus is on the overflow button while the popup is open, the popup closes. |

N> Separators, spacers, hidden items and disabled items are skipped by arrow key navigation.

## Accessibility Features

### Keyboard navigation and focus management

- Focus uses a roving `tabindex`. One item at a time is reachable with <kbd>Tab</kbd>, and the arrow keys move between items.
- The script calls `preventDefault` for the handled keys, so the page does not scroll while you navigate.
- Setting `AllowKeyboard` to `false` removes the Toolbar key handling.

### Screen readers

Screen reader output depends on the roles and labels above. Button items get an accessible name from `Text` or `TooltipText`. Template items get no name from the component.

### RTL

`EnableRtl` (or the global RTL option) adds the `e-rtl` class and is passed to the scroll and popup modules. The arrow keys are not mirrored in RTL.

### Localization

The overflow button label uses the `Toolbar_Overflow` localization key. The scroll button labels are fixed English strings.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Overflow modes

- `Popup` and `Extended`: items that do not fit move to a popup that is opened with the overflow button. See the overflow button rows above. The popup closes with <kbd>Esc</kbd> only in `Popup` mode.
- `Scrollable`: scroll buttons are rendered. They can be focused and are disabled at the ends.
- `MultiRow`: items wrap and no overflow button is created.

### Disabled toolbar and items

`DisableAsync(true)` adds the disabled style, stops keyboard handling and disables the scroll buttons. It does not change the root `aria-disabled` value.

A disabled button item has `aria-disabled="true"` and the `e-overlay` class. Clicks on it are ignored and arrow key navigation skips it. The button element itself does not receive the native `disabled` attribute.

### Templates

A template item renders your content inside the item container. Provide your own labels and roles in the template. The script gives the first focusable child the `tabindex` of the item.

### Tooltips

`TooltipText` is rendered as a `title` attribute on the item container.

## Accessibility Notes

- `aria-label` for the toolbar itself must be supplied through `HtmlAttributes`.
- `aria-haspopup="true"` and `aria-expanded` appear on the overflow button only after overflow occurs and the popup has been used.
- Icon-only items need `Text` or `TooltipText` to get an accessible name.
- Arrow keys are not reversed for RTL.
- The script prevents the default action of every key it handles, including <kbd>Enter</kbd> when focus is on an item. This implementation review did not find script code that triggers the item click for <kbd>Enter</kbd> on a regular item.
- The scroll button labels are not localized.

## See also

* [Accessibility in Blazor Toolbar](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
