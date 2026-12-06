---
layout: post
title: WAI-ARIA Support in Blazor Timeline | Syncfusion
description: Learn the WAI-ARIA roles and attributes that the Syncfusion Blazor Timeline component renders.
platform: Blazor
control: Timeline
documentation: ug
---

# WAI-ARIA Support in Blazor Timeline

## Overview

The Blazor Timeline renders a list of events as an ordered list inside a container with the `navigation` role. The component is display-only. It has no keyboard handlers, no interactive elements of its own, and no JavaScript module. This page lists what the implementation renders.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root `div` (`.e-timeline`) | `role="navigation"` | Always rendered. |
| Root `div` | `aria-label` | Always rendered. Its value is the element ID of the Timeline (the `ID` property value). It is not a descriptive text. |
| Items container | `<ol class="e-timeline-items">` | The items are rendered in an ordered list element. |
| Each item | `<li>` | One list item per `TimelineItem`. |
| Disabled item (`Disabled="true"`) | `e-item-disabled` class | Style class only. No `aria-disabled` attribute is rendered. |

## Keyboard Interaction

The Timeline source has no keyboard handling and no `tabindex`. The Timeline itself does not receive focus. Any focusable elements that you add through `Content`, `OppositeContent` or `Template` follow native browser behavior.

## Accessibility Features

### Screen readers

Screen readers get the `navigation` role, the `aria-label`, and the list structure (`ol` and `li`). Dot icons are rendered as empty `div` elements without a role or label.

### Right-to-left

The `e-rtl` class is added to the root element when the global Syncfusion option `EnableRtl` is set. The Timeline has no component-level `EnableRtl` property.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Templates

- `Content` and `OppositeContent` render inside `div.e-content` and `div.e-opposite-content`. The application is responsible for the accessibility of that content.
- When a `Template` is set, the item `<li>` contains only your template, and the default dot, content and opposite content markup is not rendered. The `<li>` is still rendered with the `e-item-template` class.

### Orientation, alignment and reverse order

`Orientation`, `Alignment` and `Reverse` add style classes (`e-vertical`/`e-horizontal`, `e-align-*`, `e-timeline-reverse`). They do not add ARIA attributes. `Reverse` changes visual layout through CSS classes. The DOM order of the items is the order of the `TimelineItem` entries.

## Accessibility Notes

- `aria-label` repeats the element ID, so a screen reader announces the ID. Provide a meaningful name through your own markup if one is needed. The component does not expose a property to change it.
- `role="navigation"` is used on the container even though the Timeline is not a set of links.
- Disabled items have a style class only and are not marked with `aria-disabled`.
- Decorative dot elements have no `aria-hidden`.

## See also

* [Accessibility in Blazor Timeline](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
