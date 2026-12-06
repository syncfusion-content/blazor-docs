---
layout: post
title: WAI-ARIA Support in Blazor Floating Action Button | Syncfusion
description: Describes the roles, attributes, and keyboard behavior that the Blazor Floating Action Button renders, based on its implementation.
platform: Blazor
control: Floating Action Button
documentation: ug
---

# WAI-ARIA Support in Blazor Floating Action Button

## Overview

The Blazor Floating Action Button (`SfFab`) reuses the `SfButton` markup. It renders a native `<button>` element and does not add a `role` or `aria-*` attribute. A script positions the button. It does not change accessibility attributes.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| `<button>` | Implicit `button` role | Provided by the native element. |
| `<button>` | `disabled` | Rendered from the `Disabled` property. |
| `<button>` | `id` | A generated ID is added when `HtmlAttributes` has no `id`. |
| `<button>` | Entries from `HtmlAttributes` | Applied to the `<button>`. Use this for `aria-label` on an icon-only button. |

## Keyboard Interaction

The component adds no key handling. Native browser behavior for a focused `<button>` applies.

| Windows | Mac | Action |
|---|---|---|
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Activates the button (browser behavior). |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Activates the button (browser behavior). |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to or from the button. |

## Accessibility Features

### Keyboard navigation

The button is in the tab order unless `Disabled` is `true`. The `FocusAsync` method inherited from `SfButton` moves focus to it from code.

### Screen readers

Name and role come from the native button and its content. For an icon-only button, the component supplies no text alternative.

### RTL

`EnableRtl` or the global RTL option swaps the left and right placement classes. No ARIA attribute is changed.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Visibility

When `Visible` is `false`, the `e-fab-hidden` CSS class is added. The component does not set `hidden`, `aria-hidden`, or `tabindex` for this state. Whether the hidden button remains focusable depends on the theme CSS.

### Position and target

`Position` and `Target` add position classes through the Blazor markup and a script. Position is not exposed to assistive technologies.

## Accessibility Notes

* No `aria-label` is generated. Icon-only floating action buttons need one from `HtmlAttributes`.
* Visibility is controlled by a CSS class, not by an ARIA or HTML attribute.

## See also

* [Accessibility in Blazor Floating Action Button](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
