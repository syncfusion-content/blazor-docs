---
layout: post
title: WAI-ARIA Support in Blazor Skeleton | Syncfusion
description: Learn the WAI-ARIA roles and attributes that the Syncfusion Blazor Skeleton component renders.
platform: Blazor
control: Skeleton
documentation: ug
---

# WAI-ARIA Support in Blazor Skeleton

## Overview

The Blazor Skeleton renders a single placeholder `div` with live-region attributes and an accessible label. The component is display-only. It has no keyboard handling, no focusable elements and no JavaScript module. All attributes are rendered by the Razor markup.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Skeleton element (`.e-skeleton`) | `role="alert"` | Always rendered. |
| Skeleton element | `aria-busy="true"` | Always rendered with the fixed value `true`. The component does not change it. |
| Skeleton element | `aria-live="polite"` | Always rendered. |
| Skeleton element | `aria-label` | Rendered with the `Label` property value. When `Label` is not set, the value is read once during initialization from the `Skeleton_Label` localization key. If the key is not available, the attribute is rendered with an empty value. |
| Skeleton element | `e-visible-none` class | Added when `Visible` is `false`. This is a style class and not an ARIA attribute. |

## Keyboard Interaction

The Skeleton has no keyboard handling and no focusable elements. It uses native browser behavior only.

## Accessibility Features

### Screen readers

The `alert` role, `aria-live="polite"`, `aria-busy="true"` and `aria-label` are available on the placeholder element.

### Localization

Set the `Label` property to provide the accessible name directly. When it is not set, the component uses the `Skeleton_Label` resource key.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Shape, size and shimmer effect

`Shape` (`Text`, `Circle`, `Square`, `Rectangle`), `Width`, `Height` and `Effect` (`Wave`, `Fade`, `Pulse`, `None`) change style classes and inline size only. They do not change ARIA attributes. The effect `None` does not change the attributes either.

### Visibility

When `Visible` is `false`, the `e-visible-none` class is added. The element and its ARIA attributes remain in the DOM.

## Accessibility Notes

- `aria-busy` is always `true` in the markup. The component does not set it to `false`. Remove the Skeleton from the page, or set `Visible` to `false`, when the content has loaded. Setting `Visible` to `false` does not change `aria-busy` or `role`.
- Each Skeleton instance renders its own `role="alert"` element. A page that renders many Skeleton components renders as many `alert` elements.
- `Label` is read from the localization resource only when the component initializes. Changing the culture later does not update an already rendered label.
- If neither `Label` nor the `Skeleton_Label` resource has a value, `aria-label` is empty.

## See also

* [Accessibility in Blazor Skeleton](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
