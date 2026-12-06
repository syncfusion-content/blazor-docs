---
layout: post
title: WAI-ARIA Support in Blazor ProgressButton | Syncfusion
description: Lists the WAI-ARIA attributes and keyboard behavior implemented in the Blazor ProgressButton source.
platform: Blazor
control: ProgressButton
documentation: ug
---

# WAI-ARIA Support in Blazor ProgressButton

## Overview

The Blazor ProgressButton renders a button (using the `SfButton` component) with an optional spinner and progress bar. The component source adds one ARIA attribute and has no custom keyboard handling. Keyboard operation comes from the native button element.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Button | `aria-label` | Set to `<Content> Progress` (for example, `Submit Progress`) unless `aria-label` is supplied in `HtmlAttributes`. It is added after the first render, in `OnAfterRenderAsync`, not on the initial markup. When `Content` is empty, the value is ` Progress`. |
| Button | `id` | Set from the `id` parameter value. |
| Button | `disabled` state | `Disabled` is passed to the inner `SfButton`. |

The spinner (`SfSpinner`) and the `span.e-progress` element have no `role` or `aria-*` attributes set by this component.

## Keyboard Interaction

The component has no keyboard handler. The button is activated with the native browser keys for a button, which raise a click event that starts the progress.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | Browser behavior for a focused button: raises a click. The click starts progress if the button is enabled and progress is not already active. |

## Accessibility Features

### Focus management

The public `FocusAsync` method sets focus on the button. `StartAsync` and `ClickAsync` also move focus to the button.

### Right-to-left

`EnableRtl` is passed to the inner button. No ARIA attribute changes.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled state

When `Disabled` is `true`, the click handler does nothing: progress does not start and `OnClick` is not raised.

### Progress and spinner

Progress is shown only visually, through the `e-progress` element width and the spinner. The source does not set `role="progressbar"`, `aria-valuenow`, `aria-busy`, or a live region. A screen reader is not notified of progress changes by the component.

## Accessibility Notes

* The `aria-label` replaces the visible `Content` as the accessible name. The label always ends in `Progress`, so it does not match the visible text.
* `aria-label` is added after the first render, so it is absent in the server-prerendered markup.
* Progress and spinner state is not exposed to assistive technologies.
* While progress is active, a click is ignored. There is no attribute that tells assistive technology the button is busy.

## See also

* [Accessibility in Blazor ProgressButton](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
