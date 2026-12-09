---
layout: post
title: WAI-ARIA Support in Blazor Accordion | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior implemented by the Blazor Accordion component.
platform: Blazor
control: Accordion
documentation: ug
---

# WAI-ARIA Support in Blazor Accordion

## Overview

The Blazor Accordion renders each item as a header with `role="button"` and, when the item has content, a panel with `role="region"`. Header and panel are linked with `aria-controls` and `aria-labelledby`. Keyboard handling is attached by the Accordion script (`sf-accordion.ts`) on the root element.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| Item header (`.e-acrdn-header`) | `role="button"` | Always set. |
| Item header | `tabindex="0"` | Set on render. Changed to `" "` (a single space) when the item is disabled, and back to `0` when it is enabled again. |
| Item header | `aria-controls` | Set on render. Points to the `id` of the item's content panel. |
| Item header | `aria-disabled` | Set on render to `false`. Becomes `true` when the item's `Disabled` is `true`. |
| Item header | `aria-expanded` | Not rendered for a collapsed item on first render. Set to `true` when the item is expanded on first render (`Expanded` or `ExpandedIndices`), and set to `false`/`true` when the expanded state changes. After a user expands an item, the script also sets it to `true` when the expand animation ends. |
| Content panel (`.e-acrdn-panel`) | `role="region"` | Set only when the panel is rendered. A panel is rendered only if the item has `Content` or `ContentTemplate`, and only after the item has been expanded at least once. |
| Content panel | `aria-labelledby` | Set on render. Points to the `id` of the item's header. |
| Content panel | `aria-hidden` | Not rendered for a collapsed item on first render. Set to `false` when expanded and `true` when collapsed after a state change. The script sets it to `false` when an expand animation ends and to `true` when a collapse animation ends. |

## Keyboard Interaction

Keyboard handling is attached to the Accordion root only when the Accordion is not nested inside another Accordion. It acts when the event target is the root or an item header.

| Windows | Mac | Action |
|---|---|---|
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | Clicks the focused header, which expands or collapses the item. The key is ignored while the panel's expand/collapse animation is running. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves focus to the header of the next item. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Moves focus to the header of the previous item. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves focus to the first header. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves focus to the last header. |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | Native browser behavior. Every enabled header has `tabindex="0"`, so each header is a tab stop. |

## Accessibility Features

### Keyboard navigation

Headers are focusable and can be reached with the keys listed above.

### Focus management

When a header receives focus, the script adds the `e-item-focus` class to its item. The class is removed when the header loses focus. Focus stays on the header after expanding or collapsing.

### Right-to-left

`EnableRtl` (or the global `EnableRtl` option) adds the `e-rtl` class to the root element. No ARIA attribute or key mapping changes with RTL.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled items

A disabled item gets `aria-disabled="true"` and `tabindex=" "` on its header and an overlay CSS class on the item. The attribute values come from the item's `Disabled` property.

### Expand mode

With `ExpandMode="Single"`, expanding an item collapses the previously expanded item, so `aria-expanded`/`aria-hidden` are updated on both. With `Multiple`, items change independently.

### Templates

`HeaderTemplate` and `ContentTemplate` render inside the header (`role="button"`) and the panel (`role="region"`). Interactive elements inside templates are the application's responsibility; they are not given roles by the Accordion.

## Accessibility Notes

- A collapsed item has no `aria-expanded` and no `aria-hidden` on first render. These are added after an expand/collapse state change.
- The content panel is not in the DOM until the item is first expanded, so `aria-controls` can point to an `id` that does not yet exist.
- Items without `Content` or `ContentTemplate` render only the header (no panel), but still receive `aria-controls`.
- Arrow, <kbd>Home</kbd> and <kbd>End</kbd> navigation uses header elements only; focus does not move into panel content. Nested Accordions do not have their own key handler.
- Disabled headers use `tabindex=" "` rather than `-1`.

## See also

* [Accessibility in Blazor Accordion](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
