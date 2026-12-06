---
layout: post
title: WAI-ARIA Support in Blazor ListView | Syncfusion
description: Learn which WAI-ARIA roles, attributes, and keyboard interactions the Blazor ListView component renders, and when they are applied.
platform: Blazor
control: ListView
documentation: ug
---

# WAI-ARIA Support in Blazor ListView

## Overview

The Blazor ListView renders a focusable root `div` that contains a `ul` with `role="list"` and `li` items with `role="listitem"`. Keyboard handling and the focus and selection state are managed by a script (`sf-listview.ts`). The script moves a visual focus class (`e-focused`) between items and updates `aria-activedescendant` on the root element. Some attributes are added by the script only after interaction.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root (`div.e-listview`) | `tabindex="0"` | Always rendered. The root is the only tab stop. List items have no `tabindex`. |
| Root | No `role` | The component does not set a role on the root element. |
| Root | `aria-activedescendant` | Set by the script only after a keyboard action (<kbd>Home</kbd>, <kbd>End</kbd>, arrow keys). The value is the `id` of the item that was moved to. It is removed when no target item is found. Not present on first render. |
| List (`ul.e-list-parent`) | `role="list"` | Rendered for the list. When `EnableVirtualization` is `true`, the list is a `div` with `role="list"`. |
| Item (`li.e-list-item`) | `role="listitem"` | Rendered for every data item. In virtualization mode the item is a `div`. |
| Item | `id` | Set to `<ListView id>_<item id>`. This is the value used by `aria-activedescendant`. |
| Item | `aria-level` | Set on first render from the nesting level (starts at `1`). The script updates the value on items of a child list when that list is shown. |
| Group header item | `role="listitem"` | Group header items also use `listitem` and have the group class. |
| Item text wrapper (`div.e-text-content`) | `role="presentation"` | Rendered for non-template items. |
| Item | `aria-selected="false"` | Set by the script on the focused item only when navigating back from a nested list and `ShowCheckBox` is `false`. The component never sets `aria-selected="true"`. |
| Checkbox wrapper (`.e-checkbox-wrapper`) | `role="checkbox"`, `aria-checked`, `aria-labelledby` | Set by the script when `ShowCheckBox` is `true` (or the item has a child list) and the item state is applied or changed. `aria-checked` is `true` or `false`. `aria-labelledby` points to the item text element, which gets the id `<item id>_text`. Not present on first render. |
| Checkbox frame (`span`) | `aria-hidden="true"` | Rendered by the checkbox markup helper. |
| Item tooltip | `title` | Set on the text wrapper from the `Tooltip` field when it is mapped. |
| Disabled item or list | `e-disabled` class | Only a CSS class is applied. No `aria-disabled` is rendered. |

## Keyboard Interaction

Keyboard events are handled on the root element. Key handling is skipped when the event target is an `input` or `textarea`.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↓</kbd> or <kbd>→</kbd> | <kbd>↓</kbd> or <kbd>→</kbd> | Moves to the next item. Disabled items are skipped. Scrolls the item into view. |
| <kbd>↑</kbd> or <kbd>←</kbd> | <kbd>↑</kbd> or <kbd>←</kbd> | Moves to the previous item. Disabled items are skipped. Scrolls the item into view. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves to the first item. If the first entry is a group header, moves to the next entry. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves to the last item. If the last entry is a group header, it moves one entry further. |
| <kbd>Enter</kbd> | <kbd>Return</kbd> | On an item that has child items, opens the child list. Otherwise, toggles the check state of the focused item when `ShowCheckBox` is `true`. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Toggles the check state of the focused item when `ShowCheckBox` is `true`. Has no other effect. The default browser action is prevented unless a `Template` is used. |
| <kbd>Backspace</kbd> | <kbd>Delete</kbd> | Returns to the parent list in a nested list when the header back icon is visible. When `ShowCheckBox` is `true`, items are unchecked first. |

N> The <kbd>→</kbd> and <kbd>←</kbd> keys behave like <kbd>↓</kbd> and <kbd>↑</kbd>. They are not reversed when `EnableRtl` is `true`.

## Accessibility Features

### Keyboard navigation

The root element receives focus with <kbd>Tab</kbd>. Arrow keys then move through the items. Without `ShowCheckBox`, and when the list has no child items, moving with the arrow keys also selects the item. With `ShowCheckBox`, or when the list has items with children, arrow keys only move the focus class, and <kbd>Enter</kbd> or <kbd>Space</kbd> is needed to act on the item.

### Focus management

Items are not focused with DOM focus. The root keeps DOM focus, and the focused item is marked with the `e-focused` class and `aria-activedescendant`. The focus class is removed on `focusout`. When the root receives focus and an item was previously focused, that item is marked again.

### Screen readers

Screen reader output depends on the roles and attributes listed above. Selected state for single selection is shown with the `e-focused` class, not with `aria-selected="true"`.

### Right-to-left

When `EnableRtl` is `true` or RTL is enabled globally in the Syncfusion Blazor options, the root gets the `e-rtl` class. The slide animation direction for nested list navigation is reversed. Key behavior is not changed.

### Virtualization

When `EnableVirtualization` is `true`, the list and items are rendered as `div` elements with the same `list` and `listitem` roles by the Blazor `Virtualize` component. Items that are not rendered are not in the DOM.

### Touch

A right swipe (touch end) on the root navigates back in a nested list.

### High contrast

The ListView source does not contain high contrast styles.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Nested lists

Items with child data render a child list on demand. The script updates `aria-level` for the child items. A header (`ShowHeader`) shows a back icon element (`e-icons e-header-back-icon`) and the header text. The back icon is a `div` with no role, no `tabindex`, and no label, and it can be activated with a mouse click only. Use <kbd>Backspace</kbd> as the keyboard alternative.

### Checkbox lists

With `ShowCheckBox`, a checkbox is rendered in each item (left or right through `CheckBoxPosition`). The script sets `role="checkbox"`, `aria-checked`, and `aria-labelledby` on the checkbox wrapper after interaction or when the checked state is applied.

### Grouping

Group header items are rendered as `listitem` entries with a group class. They are skipped by item focus (`isValidLI` excludes them) and by selection.

### Templates

When `Template` is used, the item content is rendered in place of the default text. The component adds no ARIA attributes to the template content.

### Disabled state

`Enabled="false"` adds the `e-disabled` class to the root. The root keeps `tabindex="0"`. Click selection and item selection through `setSelectLI` check the enabled state. Disabled items (`e-disabled`) are skipped in arrow navigation.

## Accessibility Notes

* The root has no `role` but does have `aria-activedescendant`. Assistive technology support for that combination depends on the role you add. You can set `role` through `HtmlAttributes`.
* `aria-selected="true"` is never set. Selected items are shown only through CSS classes.
* The root has no accessible name by default. Use `HtmlAttributes` to set `aria-label` or `aria-labelledby`.
* `aria-activedescendant`, `aria-checked`, and the checkbox `role` are not present before the first interaction.
* The header back icon is mouse and touch only (and <kbd>Backspace</kbd> on the list).
* `Enabled="false"` does not set `aria-disabled` and does not remove `tabindex`.

## See also

* [Accessibility in Blazor ListView](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
