---
layout: post
title: WAI-ARIA Support in Blazor Message | Syncfusion
description: Learn the WAI-ARIA roles, attributes and keyboard behavior that the Syncfusion Blazor Message component renders.
platform: Blazor
control: Message
documentation: ug
---

# WAI-ARIA Support in Blazor Message

## Overview

The Blazor Message renders its container with `role="alert"` and, when `ShowCloseIcon` is `true`, a native close button. The component has no JavaScript module. All attributes are rendered by the Razor markup.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Message container (`.e-message`) | `role="alert"` | Always rendered, regardless of `Severity`. |
| Close button (`.e-msg-close-icon`) | `aria-label="Close"` | Rendered only when `ShowCloseIcon` is `true`. This is a fixed English string. |
| Close button | `title` | Rendered only when `ShowCloseIcon` is `true`. The value is read from the `Message_Close` localization key and falls back to `Close`. |
| Close button | `type="button"` | Rendered as a native `<button>` element, so it is in the Tab order. |
| Severity icon (`.e-msg-icon`) | none | Rendered as an empty `span` when `ShowIcon` is `true`. It has no role, label or `aria-hidden`. |
| Message container | `e-rtl` class | Added only when the global Syncfusion option `EnableRtl` is set. This is a style class and not an ARIA attribute. |
| Hidden message | `e-hidden` class | Added when `Visible` is `false` or after the close button is used. This is a style class and not an ARIA attribute. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to or away from the close button. This is native browser behavior for a `button`. The message container itself is not focusable. |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | When the close button has focus, closes the message. The component handles `keydown` for the `Enter` and `Space` codes and also handles the button click. |

## Accessibility Features

### Keyboard navigation

The close button is a native button and can be reached with <kbd>Tab</kbd>. No other element in the Message is focusable.

### Screen readers

The `alert` role marks the container as a live region for assistive technologies. The close button has an accessible name through `aria-label`.

### Right-to-left

Only the global `EnableRtl` option adds the `e-rtl` class. The Message has no component-level `EnableRtl` property.

### Localization

The `title` of the close button comes from the `Message_Close` resource key. The `aria-label` is not localized.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Severity and variant

`Severity` (`Normal`, `Success`, `Info`, `Warning`, `Error`) and `Variant` (`Text`, `Outlined`, `Filled`) add style classes only. The role is `alert` for every severity, and the severity is not exposed through an ARIA attribute. The visible icon has no text alternative, so the content text should state the severity if it matters to the user.

### Close icon

With `ShowCloseIcon="true"`, activating the button hides the message, updates `Visible` through `VisibleChanged`, and raises the `Closed` event with `IsInteracted` set to `true`. The message element stays in the DOM with the `e-hidden` class. Focus is not moved by the component after closing.

### Content

`ChildContent` is rendered inside `.e-msg-content`. The accessibility of the content is the responsibility of the application.

## Accessibility Notes

- `role="alert"` is present from the first render. Whether a screen reader announces a message depends on when the element is inserted or changed in the DOM. The component does not set `aria-live` separately.
- The hidden message remains in the DOM with `role="alert"`, and visibility is controlled by the `e-hidden` class.
- The severity icon is not marked `aria-hidden` and has no label.
- The component handles both `keydown` (Enter/Space) and the button click for the same button. Closing is triggered by whichever event reaches the handler first.
- No focus management after the message closes.

## See also

* [Accessibility in Blazor Message](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
