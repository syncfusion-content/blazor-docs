---
layout: post
title: WAI-ARIA Support in Blazor Tooltip | Syncfusion
description: Learn the WAI-ARIA roles, attributes and keyboard behavior that the Syncfusion Blazor Tooltip component implements.
platform: Blazor
control: Tooltip
documentation: ug
---

# WAI-ARIA Support in Blazor Tooltip

## Overview

The Blazor Tooltip renders its popup with `role="tooltip"` and links the popup to the target element through `aria-describedby`. The link is added by script when the tooltip opens and removed when it closes. The tooltip can open on hover, focus, click or by code, and the <kbd>Esc</kbd> key closes it.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Tooltip popup (`.e-tooltip-wrap`) | `role="tooltip"` | Rendered with the popup markup. The popup is rendered after the tooltip is first requested to open. |
| Tooltip popup | `aria-hidden="false"` | A fixed value in the rendered markup. The source does not set `aria-hidden="true"` when the tooltip is closed. |
| Tooltip popup | `id="{ID}_content"` | Target of the `aria-describedby` value on the target element. |
| Target element | `aria-describedby` | Added by script when the tooltip opens for that target. The value `{ID}_content` is appended to existing `aria-describedby` ids, separated by a space. When the tooltip closes, only that id is removed. If no other id remains, the attribute is removed. |
| Target element | `data-tooltip-id` | Added with `aria-describedby` and removed when the tooltip closes. It stores the tooltip content id. |
| Target element | `title` | When the target has a `title` attribute, the script clears it while the tooltip is shown. The value is kept in the `sf-tooltip` attribute and restored when the tooltip closes. |
| Sticky close icon (`IsSticky="true"`) | `role="button"` | Rendered inside the popup only when `IsSticky` is `true`. |
| Sticky close icon | `aria-label="Press escape to close the Tooltip"` | A fixed English string. The element has no `tabindex`. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the open tooltip. The listener is registered on the `document`, so it works wherever focus is on the page. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus between focusable target elements by native browser behavior. When the tooltip opens on focus (`OpensOn` is `Focus`, or `Auto` on a non-touch device), focusing the target opens the tooltip and moving focus away closes it. |

## Accessibility Features

### Keyboard navigation

Focus-based opening is available with `OpensOn="Focus"` and with the default `Auto` mode on non-touch devices (`Hover Focus`). On touch devices, `Auto` uses only `Hover`. The target must be focusable (for example a button or link, or an element with `tabindex`) for focus to open the tooltip. The Tooltip does not add `tabindex` to targets.

### Screen readers

The tooltip content is linked to its target through `aria-describedby` only while the tooltip is open. The popup has `role="tooltip"`.

### Right-to-left

Set `EnableRtl` to `true` or use the global `EnableRtl` option. The setting is passed to the popup created by the script.

### Touch

On touch devices, `Auto` uses the `Hover` trigger, which responds to touch. A touch outside the target closes a non-sticky tooltip.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### OpensOn modes

| Mode | Behavior |
| --- | --- |
| `Auto` | Opens on hover and on focus (non-touch). Touch devices use hover behavior. |
| `Hover` | Opens on mouse over or touch. Keyboard focus does not open it. |
| `Focus` | Opens when the target receives focus (`focusin`) and closes when focus leaves the container (`focusout`). |
| `Click` | Opens on mouse down or touch start of the target. |
| `Custom` | No automatic triggers. Use the `OpenAsync` and `CloseAsync` methods. |

For keyboard users, use `Auto` or `Focus`. With `Hover` or `Click`, the tooltip content is not reachable by keyboard.

### Sticky tooltip

With `IsSticky="true"` the tooltip stays open until it is closed. The close icon can be activated by pointer. For keyboard users, <kbd>Esc</kbd> closes it, which matches the `aria-label` text of the close icon.

### Templates

`Content` and `ContentTemplate` render in the `.e-tip-content` element inside the `role="tooltip"` container. The popup is not given `tabindex`, so interactive content inside it is not added to the Tab order by the component.

### Multiple targets

When `Target` is a selector for several elements, `aria-describedby` and `data-tooltip-id` are moved to the currently active target and removed from the previous one.

## Accessibility Notes

- `aria-hidden` is always `"false"` in the markup and is not changed by the source when the tooltip closes. The existing accessibility page describes a `true` default; this is not in the component source.
- The `aria-label` of the sticky close icon is not localized, and the icon is not keyboard focusable.
- The popup is moved by the script into the container (`body` by default), so it is not located next to the target in the DOM.
- The `Tab` row in the existing accessibility page applies only to focus-based triggers.

## See also

* [Accessibility in Blazor Tooltip](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
