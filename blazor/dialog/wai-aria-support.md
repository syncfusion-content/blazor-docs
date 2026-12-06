---
layout: post
title: WAI-ARIA Support in Blazor Dialog | Syncfusion
description: Learn the WAI-ARIA roles, attributes, focus handling and keyboard behavior that the Syncfusion Blazor Dialog component implements.
platform: Blazor
control: Dialog
documentation: ug
---

# WAI-ARIA Support in Blazor Dialog

## Overview

The Blazor Dialog renders an element with `role="dialog"`, links it to its header and content with ARIA attributes, moves focus into the dialog when it opens, and returns focus to the previously focused element when it closes. For modal dialogs, the component also keeps <kbd>Tab</kbd> focus inside the dialog. This page lists what the implementation sets.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Dialog element (`.e-dialog`) | `role="dialog"` | Rendered on every dialog, modal or not. |
| Dialog element | `aria-modal="true"` | Rendered only when `IsModal` is `true`. For a non-modal dialog the attribute is not rendered. |
| Dialog element | `aria-labelledby` | Points to `{ID}_title` (the header element) when a `Header` or `HeaderTemplate` is present. Otherwise it points to `{ID}_dialog-content`. |
| Dialog element | `aria-describedby` | Always `{ID}_dialog-content`, the content element. |
| Dialog element | `tabindex="-1"` | Set by script when the dialog is shown. This lets the dialog element receive focus when it has no focusable content. |
| Header title (`.e-dlg-header`) | `id="{ID}_title"` | Rendered only when a header exists. It is the target of `aria-labelledby`. |
| Content (`.e-dlg-content`) | `id="{ID}_dialog-content"` | Always rendered when the content area is rendered. It is the target of `aria-describedby`. |
| Close icon button (`ShowCloseIcon="true"`) | `aria-label="Close"` | A fixed English string. |
| Close icon button | `title` | Read from the `Dialog_Close` localization key. When no translation is found, the text is `Close`. |
| Close icon button | `type="button"` | The close icon is a Syncfusion `SfButton`. |
| Footer buttons (`DialogButton`) | `type` | `button`, `submit` or `reset`, from the `Type` property of the button. |
| Dialog element | `e-rtl` class | Added when `EnableRtl` is `true` or the global Syncfusion option `EnableRtl` is set. This is a style class and not an ARIA attribute. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the dialog when `CloseOnEscape` is `true` (the default). The key is ignored when another popup, other than a dialog, tooltip or toolbar popup, is open on the page. The close goes through the `OnClose` event, so it can be canceled. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | In a modal dialog, pressing <kbd>Tab</kbd> on the last focusable element moves focus to the first focusable element of the dialog. In a non-modal dialog, this wrap is not applied. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | In a modal dialog, pressing it on the first focusable element moves focus to the last focusable element. In a non-modal dialog, this wrap is not applied. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | When focus is in an `input` element inside the dialog and the dialog has a primary button (`IsPrimary="true"`), the primary footer button is clicked. Enter in a `textarea` does not trigger it. |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | When focus is in a `textarea` or a `contenteditable="true"` element and the dialog has a primary button, the primary footer button is clicked. The source checks `ctrlKey`, so <kbd>⌘</kbd> is not handled. |

Footer buttons and the close icon are native buttons, so <kbd>Enter</kbd> and <kbd>Space</kbd> activate them through browser behavior.

## Accessibility Features

### Keyboard navigation

The component script listens to `keydown` on the dialog element. Esc, the modal Tab wrap and the Enter shortcuts above come from this listener. Other keys use browser behavior.

### Focus management

- **On open**: focus moves in this order: the first valid element with the `autofocus` attribute, otherwise the first focusable element in the content, otherwise the primary footer button, otherwise the close icon button. If none exists, the dialog element receives focus. If you handle the `Opened` event, focus is moved after that handler and it can be skipped by setting `PreventFocus` in the event arguments.
- **On close**: focus returns to the element that was active before the dialog opened, unless `PreventFocus` is set in the close event arguments.
- **Overlay click**: clicking the overlay of a modal dialog moves focus back into the dialog unless `PreventFocus` is set in `OnOverlayModalClick`.

### Screen readers

The dialog role, its name (`aria-labelledby`), its description (`aria-describedby`) and the modal state (`aria-modal`) are available in the rendered markup. The close icon has an accessible name through `aria-label`.

### Right-to-left

`EnableRtl` adds the `e-rtl` class and the script passes the setting to the dialog popup and the resize handle placement.

### Localization

The close icon `title` is read from the `Dialog_Close` resource key. The `aria-label` of the close icon is not localized.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Modal dialog

A modal dialog renders an overlay element (`.e-dlg-overlay`) in a container, sets `aria-modal="true"`, and wraps <kbd>Tab</kbd> focus inside the dialog as described above. The overlay is a plain `div`. Content behind the overlay is not marked `inert` or `aria-hidden` by the component.

### Header, content and footer templates

`HeaderTemplate`, `ContentTemplate` and `FooterTemplate` render inside the same header, content and footer containers, so the `aria-labelledby` and `aria-describedby` links remain. With a `HeaderTemplate`, the accessible name comes from the template text. If the dialog has no header, the content element is used as the label.

### Footer buttons

Buttons added through `DialogButtons` are rendered as `SfButton` elements in the footer. `Disabled` buttons are rendered as disabled. Set `IsPrimary="true"` on one button to enable the <kbd>Enter</kbd> shortcut.

### Dragging and resizing

`AllowDragging` and `EnableResize` are mouse and touch features. No keyboard alternative for moving or resizing is present in the source.

### Dialog service

`SfDialogService` and `SfDialogProvider` render predefined dialogs (alert, confirm, prompt) through `SfDialog` with `IsModal="true"`, so the same markup and modal behavior apply.

## Accessibility Notes

- The existing accessibility page lists `aria-grabbed` as set on a draggable dialog and `aria-modal` as `false` for non-modal dialogs. In the component source `aria-modal` is omitted for non-modal dialogs, and `aria-grabbed` is only removed (never set) when the dialog is destroyed.
- The modal Tab wrap works from the last footer or content element. Focusable elements outside the dialog stay reachable by the pointer and by assistive technology because the page is not made inert.
- The Enter shortcut is available only after the script has moved focus into the dialog on open (it depends on the `hasFocusableNode` flag), and only when a primary button exists.
- The close icon `aria-label` is a fixed string; only the `title` is localized.
- The Esc key does not close the dialog while another non-dialog popup is open.

## See also

* [Accessibility in Blazor Dialog](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
