---
layout: post
title: WAI-ARIA Support in Blazor Rating | Syncfusion
description: Learn the WAI-ARIA roles, attributes and keyboard interaction that the Blazor Rating component renders, based on its implementation.
platform: Blazor
control: Rating
documentation: ug
---

# WAI-ARIA Support in Blazor Rating

## Overview

The Blazor Rating component renders the rating items inside a `div` element that has the `slider` role and is focusable. The reset button, when enabled, is a separate focusable element with the `button` role. Keyboard handling is done by a script on the focused element, and the ARIA values are rendered by the component on every render.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Item list (`e-rating-item-list`) | `role="slider"` | Always rendered. Identifies the item list as a slider. |
| Item list | `aria-label="rating"` | Always rendered. The label is a fixed string and cannot be changed through a component property. |
| Item list | `aria-valuemin` | Set to the `Min` value. |
| Item list | `aria-valuemax` | Set to the `ItemsCount` value. |
| Item list | `aria-valuenow` | Set to the `Value` of the component. It changes when the value is committed (click, touch release, or keyboard), not while the pointer hovers over an item. |
| Item list | `tabindex` | `0` normally. `-1` when `Disabled` is `true`. It stays `0` when `ReadOnly` is `true`. |
| Hidden form input (`e-rating`) | `aria-label="rating"` | Always rendered on the `input` element, together with the `name` attribute (set to `ID`, or to a generated ID when `ID` is not set). |
| Reset button (`e-reset`) | `role="button"` | Rendered only when `AllowReset` is `true`. |
| Reset button | `aria-label="resetbutton"` | Rendered only when `AllowReset` is `true`. The label is a fixed string. |
| Reset button | `tabindex` | `0` when the button is enabled. `-1` when the value is less than or equal to `Min`, or when `Disabled` is `true`. |
| Reset button | `aria-hidden` | `"true"` when the value is less than or equal to `Min`, or when `Disabled` is `true`. Otherwise `"false"`. |
| Tooltip (`e-rating-tooltip`) | `role="tooltip"` and `aria-hidden="false"` | Rendered inside an item when `ShowTooltip` is `true` and the item matches the current value (or the first item when the current value is `0`). The `aria-hidden` value is fixed and is not changed when the tooltip is shown or hidden. |

## Keyboard Interaction

The keys apply when the item list has focus, except for <kbd>Space</kbd>, which applies when the reset button has focus. The keys do not change the value when `Disabled` or `ReadOnly` is `true`.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Increases the value by one step, up to `ItemsCount`. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Decreases the value by one step, down to `Min`. |
| <kbd>→</kbd> | <kbd>→</kbd> | Increases the value. In right-to-left mode, decreases the value. |
| <kbd>←</kbd> | <kbd>←</kbd> | Decreases the value. In right-to-left mode, increases the value. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | When the reset button has focus, sets the value to `Min`. |

The step size depends on the `Precision` property: `1` for `Full`, `0.5` for `Half`, `0.25` for `Quarter`, and `0.1` for `Exact`.

## Accessibility Features

* **Keyboard navigation:** The item list is reachable with <kbd>Tab</kbd> and the value changes with the arrow keys.
* **Focus management:** A disabled component and a disabled reset button are removed from the tab order with `tabindex="-1"`.
* **Screen readers:** The `slider` role with `aria-valuemin`, `aria-valuenow` and `aria-valuemax` exposes the range and the current value. The label (`ShowLabel`) is plain text, for example `3 / 5`.
* **RTL:** In right-to-left mode, <kbd>←</kbd> and <kbd>→</kbd> are swapped. The mode is read from the global Syncfusion Blazor options (`EnableRtl`), and it also adds the `e-rtl` class to the root element.
* **Touch:** Touch move on the item list changes the value and shows the tooltip while the touch is active.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Reset button

The reset button is rendered only when `AllowReset` is `true`. When the value is at `Min`, it gets the `e-disabled` class, `aria-hidden="true"` and `tabindex="-1"`, so it is skipped by <kbd>Tab</kbd>. The key handler for the button reacts to <kbd>Space</kbd> only.

### Disabled and read-only

`Disabled` adds the `e-disabled` class and sets `tabindex="-1"` on the item list. `ReadOnly` adds the `e-rating-readonly` class. In both cases pointer, touch and arrow-key changes are ignored. Neither state renders `aria-disabled` or `aria-readonly`.

### Tooltip

The tooltip shows the current value, or the content of `TooltipTemplate`. It appears on pointer hover or touch, not on keyboard focus.

### Label and templates

`ShowLabel` renders a `span` with the text `value / ItemsCount`, or the `LabelTemplate` content, before or after the items depending on `LabelPosition`. `FullTemplate` and `EmptyTemplate` replace the item icons. Any accessible text in templates must be supplied by the application.

## Accessibility Notes

* The script handler calls `preventDefault` for every key pressed while the item list has focus, not only for the arrow keys. This can stop <kbd>Tab</kbd> from moving focus out of the item list with the keyboard.
* The tooltip is not shown on keyboard focus, and it is not linked to the slider with `aria-describedby`.
* `aria-label` on the slider and on the input is the fixed text `rating`. Several Rating components on one page have the same label.
* The slider has no `aria-valuetext`, so assistive technologies announce the numeric value.
* The reset button is not activated by <kbd>Enter</kbd>.
* `Visible="false"` adds the `e-rating-hidden` class; the component does not render `aria-hidden` for it.

## See also

* [Accessibility in Blazor Rating](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
