---
layout: post
title: WAI-ARIA Support in Blazor Sidebar | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior of the Blazor Sidebar component, as implemented in its source.
platform: Blazor
control: Sidebar
documentation: ug
---

# WAI-ARIA Support in Blazor Sidebar

## Overview

The Blazor Sidebar renders a single `div` element that contains your content. The component source does not add a `role` or any `aria-*` attribute to it. Roles and labels must be supplied by the application through HTML attributes on the Sidebar. The component has no keyboard handling of its own.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Sidebar root `div` | `tabindex="0"` | Always rendered. An application-supplied `tabindex` attribute replaces it. |
| Sidebar root `div` | `id`, `class`, `style` | Rendered by the component (`id`, state classes such as `e-open`/`e-close` and position classes, and inline style). These are not ARIA attributes. |
| Sidebar root `div` | Any attribute passed to the component, such as `role`, `aria-label` or `aria-labelledby` | Copied to the root element as given. The component sets no default `role`. |
| Sidebar container `div` (`SfSidebarContainer`) | `tabindex="0"` | Rendered on the container element when the Sidebar is placed inside a Sidebar container. |

## Keyboard Interaction

The component has no built-in key handling. The Sidebar root and the container are focusable (`tabindex="0"`) so they take part in the Tab sequence, and focusable elements placed inside the Sidebar use their own native keyboard behavior.

## Accessibility Features

### Keyboard navigation

There are no component-specific key bindings. Content inside the Sidebar is reached by the normal Tab order.

### Right-to-left

When `EnableRtl` is true, or RTL is enabled globally, the `e-rtl` class is added to the root element.

### Touch and mobile

When `EnableGestures` is true (default), swipe gestures on the document body and on the Sidebar open and close it. On devices, the Sidebar can close on a document `mousedown` or `touchstart` outside it when `CloseOnDocumentClick` is true. These are pointer-only ways to change the state; no key opens or closes the Sidebar.

### Backdrop

When `ShowBackdrop` is true, a modal overlay element is created by script. It has no role or label.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Providing a landmark role and name

Add `role` and a label as additional attributes on the component (unmatched attributes are captured) to expose the Sidebar as a landmark. The component copies unknown attributes to the root element; it does not interpret them.

```cshtml
<SfSidebar role="complementary" aria-label="Main navigation">
    ...
</SfSidebar>
```

### Open and closed state

The open and closed state is expressed through CSS classes and transforms on the root element. The component does not render `aria-expanded` or `aria-hidden` for it. A trigger button must manage `aria-expanded` itself.

### Dock

When `EnableDock` is true, the Sidebar stays visible in a narrow docked width when closed.

## Accessibility Notes

* No default `role`, `aria-label` or `aria-hidden` is rendered.
* Closing the Sidebar does not set `aria-hidden`, `hidden` or `inert` in the component source, and does not move focus. The application should move focus when it opens or closes the Sidebar.
* There is no key (for example <kbd>Esc</kbd>) that closes the Sidebar.
* Opening and closing are driven by `IsOpen`, `MediaQuery`, swipe gestures or a document click outside the Sidebar (`CloseOnDocumentClick`).

## See also

* [Accessibility in Blazor Sidebar](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
