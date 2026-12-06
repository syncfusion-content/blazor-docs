---
layout: post
title: WAI-ARIA Support in Blazor Pager | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior of the Blazor Pager component, as implemented in its source.
platform: Blazor
control: Pager
documentation: ug
---

# WAI-ARIA Support in Blazor Pager

## Overview

The Blazor Pager renders a root `navigation` element that contains navigation buttons, numeric page links, optional ellipsis links, a page size drop-down and optional message text. Labels for buttons, links and the drop-down come from the Syncfusion string localizer. Keyboard handling is done in Blazor (`@onkeydown` on the root element) with a script that manages Tab focus.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root `div` | `role="navigation"` | Always rendered. |
| Root `div` | `aria-label="Pager Container"` | Fixed English text. It is not localized. |
| Root `div` | `data-role="pager"` | A data attribute used by the component. It is not an ARIA role. |
| Root `div` | `tabindex` | `0`, or `-1` when `TotalItemsCount` and total pages are both 0, or when a `Template` is used. |
| Page container `div` (`e-pagercontainer`) | `role="navigation"` | Nested navigation element that groups the buttons and numeric links. |
| First, Previous, Next and Last page elements | `role="button"` | Rendered as `div` elements. |
| First, Previous, Next and Last page elements | `aria-label` and `title` | Localized text from the keys `Pager_FirstPageTooltip`, `Pager_PreviousPageTooltip`, `Pager_NextPageTooltip` and `Pager_LastPageTooltip`. |
| First, Previous, Next and Last page elements | `aria-disabled="true"` or `"false"` | Always rendered. `true` when that navigation is not available (for example Previous on the first page). |
| First, Previous, Next and Last page elements | `tabindex` | `0` for the element that currently holds the component focus state; otherwise `-1`. See the notes below for exceptions. |
| Numeric page link `a` | `aria-label` | Built as `<Pager_Page> N <Pager_Of> <total> <Pager_Pages>` from localizer keys; for example "Page 2 of 10 pages" with the default English text. |
| Numeric page link `a` | `href="#"`, `tabindex` | `tabindex` is `0` for the focused link and for the last numeric link when the page size drop-down is not shown; otherwise `-1`. |
| Ellipsis link `a` (previous / next page set) | `aria-label` and `title` | Localized from `Pager_PreviousPagerTooltip` and `Pager_NextPagerTooltip`. Rendered only when more page sets exist. |
| Page size drop-down | `aria-label`, `aria-labelledby` | `aria-label` comes from `Pager_PagerDropDownARIA`, and `aria-labelledby="sfpager_items_label"` points to the "items per page" text. Both are passed as attributes to the `SfDropDownList`; the rendered result depends on that component. Rendered only when page sizes are shown. |
| External message `div` | `aria-label` | Localized from `Pager_ExternalMessage`. Rendered only when the external message is enabled (an internal setting, used when the pager is hosted by another component) and the message text is not empty. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>→</kbd> or <kbd>Page Down</kbd> | <kbd>→</kbd> or <kbd>Page Down</kbd> | Goes to the next page. |
| <kbd>←</kbd> or <kbd>Page Up</kbd> | <kbd>←</kbd> or <kbd>Page Up</kbd> | Goes to the previous page. |
| <kbd>Home</kbd> or <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Page Up</kbd> | <kbd>Home</kbd> or <kbd>Ctrl</kbd> + <kbd>⌥</kbd> + <kbd>Page Up</kbd> | Goes to the first page. |
| <kbd>End</kbd> or <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Page Down</kbd> | <kbd>End</kbd> or <kbd>Ctrl</kbd> + <kbd>⌥</kbd> + <kbd>Page Down</kbd> | Goes to the last page. |
| <kbd>Alt</kbd> + <kbd>Page Up</kbd> | <kbd>⌥</kbd> + <kbd>Page Up</kbd> | Moves to the previous set of numeric page links. |
| <kbd>Alt</kbd> + <kbd>Page Down</kbd> | <kbd>⌥</kbd> + <kbd>Page Down</kbd> | Moves to the next set of numeric page links. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next pager item. From the last item, focus moves to the next focusable element after the pager. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the previous pager item. |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Enter</kbd> or <kbd>Space</kbd> | Activates the focused item: a numeric page, First, Previous, Next, Last or an ellipsis link. |
| <kbd>Alt</kbd> + <kbd>J</kbd> | <kbd>⌥</kbd> + <kbd>J</kbd> | Sets focus on the pager root element. The handler is attached to the pager root, so it works while focus is already inside the pager. |

## Accessibility Features

### Keyboard navigation

The keydown handler is on the pager root. The arrow, Page Up/Page Down, Home and End keys change the current page directly (they do not only move focus). The handler ignores these keys when <kbd>Shift</kbd> is held. The root keydown handler is registered with `preventDefault`, so default browser actions for key presses in the pager are suppressed.

### Focus management

The component keeps its own focus state. Focused items get the `e-focus` and `e-focused` classes, and only the focused item has `tabindex="0"`. Tab and Shift+Tab are resolved by a script that finds the next or previous pager item, or the next focusable element outside the pager.

### Localization

Button labels, numeric link labels, the drop-down label and the page message text use the string localizer keys prefixed with `Pager_`. The numeric page text uses the culture number format. The root `aria-label` is the only fixed text.

### Right-to-left

When RTL is enabled (the internal `EnableRtl` set by a parent component, or the global option), the `e-rtl` class is added to the root. The arrow keys are not swapped for RTL: <kbd>→</kbd> always goes to the next page.

### Template

When `Template` is used, the default pager UI is not rendered, the root `tabindex` is `-1`, and keydown events from the template content are stopped from reaching the pager handler.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Page size drop-down

The drop-down is an `SfDropDownList` that receives an `aria-label` (`Pager_PagerDropDownARIA`), a placeholder (`Pager_PagerDropDownPlaceHolder`) and an `aria-labelledby` that references the `e-constant` text span (`id="sfpager_items_label"`, text from `Pager_PagerDropDown`). The id is fixed, so pagers that show the drop-down on the same page repeat the same id.

### Pager message

When `ShowPagerMessage` is true, the current page and total items text is rendered in plain `span` elements using `Pager_CurrentPageInfo` and `Pager_TotalItemsInfo`. They have no role and no live region.

### External message

The external message `div` receives an `aria-label` but no role.

### Numeric item prefix

When `NumericItemPrefix` is set, the visible numeric text starts with the prefix. The `aria-label` of the link does not include the prefix.

## Accessibility Notes

* The current page link receives the `e-currentitem e-active` classes. The component does not render `aria-current` for it.
* Numeric links and ellipsis links are anchors with `href="#"` and no `role`. Disabled First, Previous, Next and Last items use `aria-disabled` and the `e-disable` class.
* An additional set of First, Previous, Next and Last `role="button"` elements is rendered outside the `e-pagercontainer` element (classes `e-mfirst`, `e-mprev`, `e-mnext` and `e-mlast`). The `e-mfirst` element always has `tabindex="0"`.
* Page changes are not announced through a live region.
* The root navigation label is fixed text and is not localized.

## See also

* [Accessibility in Blazor Pager](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
