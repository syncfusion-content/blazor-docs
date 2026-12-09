---
layout: post
title: WAI-ARIA Support in Blazor Spinner | Syncfusion
description: Learn which WAI-ARIA roles, attributes, and localization resources the Blazor Spinner component renders, based on the component implementation.
platform: Blazor
control: Spinner
documentation: ug
---

# WAI-ARIA Support in Blazor Spinner

## Overview

The Blazor Spinner is a non-interactive loading indicator. It renders a root `div` with `role="alert"` and, when no `Label` is set, an `aria-label`. The spinner graphic is an `svg` element with no ARIA attributes. The component does not handle keyboard events or focus.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Spinner root (`div.e-spinner-pane`) | `role="alert"` | Always set when the component initializes. |
| Spinner root | `aria-label` | Set only when the `Label` property is null or empty at initialization. The value comes from the `Spinner_Loading` localization resource when a localizer provides it. Otherwise the value is `Loading`. |
| Label (`div.e-spin-label`) | None | Rendered as text only when `Label` is set. In that case no `aria-label` is added to the root. |
| Spinner graphic (`svg`) | None | No `role`, `aria-hidden`, or title is rendered. |

## Keyboard Interaction

The Spinner has no keyboard interaction. It does not render `tabindex`, does not handle keyboard events, and does not receive or manage focus.

## Accessibility Features

### Screen readers

The `alert` role and the `aria-label` or label text are the only semantics that the component provides. The component does not set `aria-live`, `aria-busy`, or `aria-hidden`.

### Localization

The default `aria-label` text is read from the `Spinner_Loading` resource key through the Syncfusion Blazor localizer. If no value is returned, the text falls back to `Loading`. The `Label` property text is not localized by the component.

### Visibility

When `Visible` is `false`, the root element gets the `e-spin-hide` class and the spinner graphic is not rendered. When `Visible` is `true`, the `e-spin-show` class is applied. The component does not use `aria-hidden` for this.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Label

`Label` is rendered as text inside `div.e-spin-label` within the spinner container. When it is set, the component does not add `aria-label` to the root.

```cshtml
<SfSpinner Visible="true" Label="Loading data..."></SfSpinner>
```

### Custom templates

When a spinner template is defined through `SpinnerTemplates`, the template replaces the built-in `svg` (unless animations are globally disabled). The component adds no ARIA attributes to the template content.

### Spinner type

The `Type` property selects the `svg` renderer (Material, Bootstrap, Fabric/HighContrast, and so on). All renderers render the `svg` without ARIA attributes.

## Accessibility Notes

* `role` and `aria-label` are added once, in `OnInitializedAsync`. If `Label` changes later, `aria-label` is not added or removed.
* The `role="alert"` attribute stays on the root while the spinner is hidden. The hidden state relies on the `e-spin-hide` class and theme CSS.
* No `aria-busy` is set on the content that the spinner covers.
* RTL: the Spinner source contains no right-to-left logic.

## See also

* [Accessibility in Blazor Spinner](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
