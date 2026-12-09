---
layout: post
title: WAI-ARIA Support in Blazor Tabs | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior implemented by the Blazor Tabs component.
platform: Blazor
control: Tabs
documentation: ug
---

# WAI-ARIA Support in Blazor Tabs

## Overview

The Blazor Tabs component renders its header with the Blazor Toolbar component and its content as tab panels. Roles and ARIA attributes come from the Tabs markup and from the Tabs and Toolbar scripts. This page lists what the implementation sets, and when it sets it.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Tabs root | `aria-disabled` | Set to `false` by the script on initialization. The script sets it to `true` when the whole Tabs component is disabled and removes it on destroy. |
| Header container (Toolbar root) | `role="toolbar"` | Rendered by the Toolbar that hosts the tab headers. |
| Header container (Toolbar root) | `aria-orientation` | `horizontal` by default. `vertical` when the header placement is Left or Right. |
| Scroll container or items container | `role="tablist"` | Set by the Tabs script after the first render and after each refresh. It is set on the scroll container when one exists, otherwise on the items container. |
| Tab header (`.e-tab-wrap`) | `role="tab"` | Rendered on every tab header. |
| Tab header | `aria-selected` | Rendered as `false` and set to `true` by the script on the active tab. The script resets the other tabs to `false`. |
| Tab header | `aria-disabled` | Rendered as `true` when the tab item is disabled, otherwise `false`. The script updates it when a tab is enabled or disabled at run time. |
| Tab header | `aria-controls` | Rendered with the ID of the tab panel. After a tab is selected, the script sets it on the active tab only and removes it from the previously active tab. |
| Tab header | `aria-hidden` | Set by the script to `true` or `false` when a tab is hidden or shown at run time. It is not rendered initially. |
| Tab header | `tabindex` | Rendered from the `TabIndex` of the tab item (default `-1`) and kept in `data-tabindex`. The script updates it for keyboard focus and removes it when a tab is disabled at run time. |
| Tab header text | `role="presentation"` | Applied to the `.e-tab-text` element. |
| Tab panel | `role="tabpanel"` | Rendered on each panel that is currently in the DOM. |
| Tab panel | `aria-labelledby` | References the ID of the tab header. The tab item `ID` is used when set, otherwise the generated header ID. |
| Overflow button (`.e-hor-nav`) | `role="button"`, `tabindex="0"`, `aria-haspopup="true"`, `aria-label` | Set by the Toolbar script only when the header overflows in `Popup` or `Extended` overflow mode. The label comes from the `Toolbar_Overflow` localization key. |
| Overflow button | `aria-expanded` | Set to `true` or `false` by the script when the popup opens or closes. It is not present before the first open or close. |
| Scroll buttons | `role="button"`, `aria-label`, `aria-disabled` | Created by the scroll module in `Scrollable` overflow mode. The labels are `Scroll left` and `Scroll right` for horizontal headers. |
| Close icon | `title` | Uses the `Tab_CloseButtonTitle` localization key. |
| Confirmation dialog (WebMCP) | `role="alertdialog"`, `aria-modal="true"`, `aria-labelledby`, `aria-describedby` | Rendered only when `EnableWebMcp` is set. |

## Keyboard Interaction

Keyboard navigation is always wired for the Tabs. The arrow keys, <kbd>Home</kbd> and <kbd>End</kbd> are handled by the Toolbar that hosts the headers. <kbd>Enter</kbd>, <kbd>Space</kbd>, <kbd>Delete</kbd> and <kbd>Shift</kbd> + <kbd>F10</kbd> are handled by the Tabs script.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>←</kbd> / <kbd>→</kbd> | <kbd>←</kbd> / <kbd>→</kbd> | Moves focus to the previous or next enabled, visible tab header. The tab is not selected. Not applied when the header is vertical. The keys are not swapped when RTL is enabled. |
| <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> | Moves focus to the previous or next tab header when the header is vertical. In a horizontal header they move focus between items in the open overflow popup. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves focus to the first tab header. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves focus to the last tab header. |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Enter</kbd> or <kbd>Space</kbd> | Selects the focused tab if it is not active and not disabled. On the overflow button, opens or closes the popup. On a scroll button, activates it. |
| <kbd>Shift</kbd> + <kbd>F10</kbd> | <kbd>⇧</kbd> + <kbd>F10</kbd> | Opens the overflow popup if one exists and is closed. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the overflow popup, except in `Extended` overflow mode. |
| <kbd>Delete</kbd> | <kbd>Delete</kbd> | Removes the focused tab when `ShowCloseButton` is enabled. Focus moves to the next tab header if there is one. |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus out of the header. Closes an open overflow popup and restores `tabindex="0"` on the active tab header. |

## Accessibility Features

### Keyboard navigation and focus management

- Keyboard handling is skipped when the Tabs component is disabled.
- When a tab is selected, the script moves focus to the new tab header. Focus is not moved during the initial render.
- Arrow keys scroll the focused tab into view in a scrollable header.

### Screen readers

Screen reader output depends on the roles and states listed above: `tab`, `tabpanel`, `aria-selected`, `aria-controls`, `aria-labelledby` and `aria-disabled`.

### RTL

`EnableRtl` (or the global RTL option) adds the `e-rtl` class and is passed to the header Toolbar. The arrow key actions are not mirrored in RTL.

### Localization

The close icon title uses `Tab_CloseButtonTitle`. The overflow button label uses `Toolbar_Overflow`. The scroll button labels are fixed English strings.

### Touch

Swipe changes the selected tab when `SwipeMode` allows it. It selects the previous or next enabled, visible tab.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled and hidden tabs

A disabled tab renders `aria-disabled="true"`. When a tab is disabled at run time, the script removes its `tabindex`. If it was the active tab, the next tab is selected. Disabled tabs are skipped by arrow key navigation and cannot be selected with <kbd>Enter</kbd> or <kbd>Space</kbd>. A tab hidden at run time gets `aria-hidden="true"`.

### Content loading

With `LoadOn` set to `Dynamic`, only the active panel is in the DOM. With `Init` or `Demand`, a panel is rendered once its content has been loaded. Each rendered panel has `role="tabpanel"`. A tab header can reference a panel by `aria-controls` that is not yet in the DOM.

### Overflow popup

In `Popup` and `Extended` overflow modes, tabs that do not fit move to a popup that is opened from the overflow button. See the overflow button rows above for attributes and keys.

### Header and content templates

`HeaderTemplate` and `ContentTemplate` render inside the tab header and tab panel. Roles inside a template are not set by the component.

### Close button

The close icon is a `span` with a `title` and a click handler. It has no role, `aria-label` or `tabindex`. Keyboard users close a tab with <kbd>Delete</kbd>.

## Accessibility Notes

- The header container has `role="toolbar"` from the Toolbar. `role="tablist"` is placed on an inner element by the script.
- `role="tablist"`, `aria-selected="true"` on the active tab and the `aria-controls` update are applied by script after render, not in the first server render. The first render has `aria-selected="false"` on every tab.
- `aria-haspopup="true"` is only set on the overflow button when overflow occurs. It is not set to `false` otherwise.
- Arrow keys move focus only. A tab is selected with <kbd>Enter</kbd> or <kbd>Space</kbd>.
- Arrow keys are not reversed for RTL.
- The close icon cannot be focused.
- The scroll button labels `Scroll left` and `Scroll right` are not localized.
- The component does not render `aria-label` on the header container or the root. `HtmlAttributes` is applied to the Tabs root element only.

## See also

* [Accessibility in Blazor Tabs](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
