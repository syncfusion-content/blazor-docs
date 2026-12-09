---
layout: post
title: WAI-ARIA Support in Blazor Toast | Syncfusion
description: Learn the WAI-ARIA roles, attributes and keyboard behavior that the Syncfusion Blazor Toast component implements.
platform: Blazor
control: Toast
documentation: ug
---

# WAI-ARIA Support in Blazor Toast

## Overview

Each toast that the Blazor Toast displays is rendered with `role="alert"`. The optional close button is a native button. Toasts hide automatically after `Timeout` (default `5000` ms), pause while the pointer is over them, and can be dismissed by swipe or by the close button. Toast elements are not focusable.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Each toast element (`.e-toast`) | `role="alert"` | Rendered on every toast, for all content types and templates. |
| Close button (`ShowCloseButton="true"`) | `title` | Read from the `Toast_Close` localization key and falls back to `Close`. |
| Close button | `type="button"` | Rendered as a Syncfusion `SfButton` with the `e-toast-close-icon` class. |
| Close button | `aria-label` | Not rendered. The button has no text, so its accessible name comes from `title` only. |
| Action buttons (`ToastButtons`) | `type="button"` | Rendered as `SfButton` elements. `Disabled` is passed to the button. |
| Toast container (`.e-toast-container`) | none | Rendered without a role or ARIA attribute. It receives the position and `e-rtl` classes. |
| Toast container | `e-rtl` class | Added when `EnableRtl` is `true` or the global Syncfusion option `EnableRtl` is set. This is a style class and not an ARIA attribute. |
| Progress bar (`ShowProgressBar="true"`) | none | Rendered as a `div` with a width style only when `Timeout` is greater than `0`. It has no `role="progressbar"` or value attributes. |
| Icon (`Icon`) | none | Rendered as a `div` with the icon CSS class. It has no label or `aria-hidden`. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the close button and the action buttons of a toast. This is native browser behavior. The toast itself does not receive focus. |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | When the close button has focus, closes the toast. The script also listens to `keydown` on the toast for these keys on the close button. Action buttons use native button behavior. |

## Accessibility Features

### Keyboard navigation

The close button and action buttons are native buttons that can be reached by <kbd>Tab</kbd>. The component does not add a global shortcut to dismiss toasts and does not move focus when a toast is shown or hidden.

### Screen readers

Screen readers can announce toast content through the `alert` role. The close button is named by its `title`.

### Right-to-left

Set `EnableRtl` on the Toast or use the global `EnableRtl` option to add the `e-rtl` class to the container. A toast shown with a `ToastModel` can use its own `EnableRtl` value.

### Localization

The close button `title` is read from the `Toast_Close` resource key.

### Touch

A horizontal swipe left or right on a toast hides it with a slide animation. This is a pointer and touch gesture.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Auto-dismiss

With the default `Timeout` of `5000` ms, a toast is removed without user action. Set `Timeout` to `0` to keep the toast until it is closed by the close button, a click action (`ClickToClose`), swipe or `HideAsync`. When `Timeout` and `ExtendedTimeout` are both greater than `0`, moving the pointer over a toast stops its timer, and moving it out starts the `ExtendedTimeout` countdown. Keyboard focus does not pause the timer.

### Close button

`ShowCloseButton` adds the close button. A click on the button raises the `OnClick` event, and the toast is hidden unless `args.Cancel` is set to `true`. For <kbd>Enter</kbd> or <kbd>Space</kbd> on the focused close button, the script also hides the toast directly on `keydown`.

### Templates

`Title`, `Content`, `TitleTemplate`, `ContentTemplate` and the full toast template render inside the `role="alert"` element. `Title` and `Content` strings are sanitized before they are rendered. The accessibility of template content is the responsibility of the application.

### Action buttons

`ToastButtons` render in the `.e-toast-actions` area as `SfButton` elements. They are only rendered together with title or content (not with a full `Template`).

## Accessibility Notes

- Toast elements have no `tabindex`, `aria-live` or `aria-atomic` attribute. The `alert` role is the only live-region information that the component renders.
- The close button has no `aria-label`. Only the localized `title` provides a name.
- A toast that auto-dismisses can disappear before a keyboard user reaches its buttons, because only the pointer pauses the timer.
- Progress bar and icon elements are not hidden from assistive technology and have no text alternative.
- The existing accessibility page lists only `role="alert"`; the source also renders the `title` on the close button.

## See also

* [Accessibility in Blazor Toast](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
