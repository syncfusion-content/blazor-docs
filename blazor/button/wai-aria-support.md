---
layout: post
title: WAI-ARIA Support in Blazor Button | Syncfusion
description: Describes the roles, attributes, and keyboard behavior that the Blazor Button component renders, based on its implementation.
platform: Blazor
control: Button
documentation: ug
---

# WAI-ARIA Support in Blazor Button

## Overview

The Blazor Button renders a native HTML `<button>` element. It does not add a `role` or any `aria-*` attribute of its own. Name, role, focus, and keyboard activation come from the native element. Additional attributes can be supplied through `HtmlAttributes`.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| `<button>` | Implicit `button` role | Provided by the native element. The component does not set `role`. |
| `<button>` | `disabled` | Rendered from the `Disabled` property. Disabled buttons are removed from the tab order and cannot be activated by the browser. |
| `<button>` | Any attribute in `HtmlAttributes` (for example `aria-label`, `title`) | Applied to the `<button>` element. The component does not generate an `aria-label` for icon-only buttons. |
| Icon `<span>` | None | The icon element rendered from `IconCss` has no `aria-hidden` or label. |

## Keyboard Interaction

The component adds no key handling of its own. The following behavior is native to the browser for a focused `<button>`.

| Windows | Mac | Action |
|---|---|---|
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Activates the button (browser behavior). |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Activates the button (browser behavior). |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next focusable element (browser behavior). |

## Accessibility Features

### Keyboard navigation

The button is in the tab order unless `Disabled` is `true`.

### Focus management

The `FocusAsync` method moves focus to the button element from code.

### Screen readers

A screen reader receives the native button role, the button content as its name, and the disabled state. For an icon-only button (`IconCss` set with no `Content` or `ChildContent`), the component supplies no text alternative. Provide one through `HtmlAttributes`, for example `aria-label`.

### RTL

When `EnableRtl` is `true`, or RTL is enabled globally through the Syncfusion Blazor service options, the `e-rtl` CSS class is added. No ARIA attribute is changed.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Toggle button

When `IsToggle` is `true`, each click adds or removes the `e-active` CSS class. The component does not set `aria-pressed` or any other attribute for the toggle state, so the state is conveyed visually only unless you add an attribute through `HtmlAttributes`.

### Icons and content

`Content` is rendered when set. Otherwise `ChildContent` is rendered. The icon `<span>` is placed before or after the content based on `IconPosition`.

## Accessibility Notes

* The component does not set `aria-label` automatically. Icon-only buttons need an accessible name from the application.
* Toggle state is not exposed through an ARIA attribute.
* Keyboard activation relies on native `<button>` behavior.

## See also

* [Accessibility in Blazor Button](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
