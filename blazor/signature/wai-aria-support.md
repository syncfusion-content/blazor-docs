---
layout: post
title: WAI-ARIA Support in Blazor Signature | Syncfusion
description: Learn the WAI-ARIA attributes and keyboard interaction that the Blazor Signature component renders, based on its implementation.
platform: Blazor
control: Signature
documentation: ug
---

# WAI-ARIA Support in Blazor Signature

## Overview

The Blazor Signature component renders an HTML `canvas` element. Strokes are drawn with the mouse or touch. The component adds one ARIA attribute to the canvas and supports a small set of keyboard shortcuts when the canvas has focus. It does not render a role, a value, or a text alternative for the drawn signature.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Canvas (`e-signature`) | `aria-label="signature"` | Always rendered. The label is a fixed string. It is written after the `HtmlAttributes` are applied, so an `aria-label` passed as an additional attribute does not replace it. |
| Canvas | `tabindex="-1"` | Set by script after the component is initialized (not in the first server render). The canvas can receive focus by pointer click or by script, but it is not in the <kbd>Tab</kbd> order. |
| Canvas | `disabled` | Rendered when `Disabled` is `true`, but only after the component re-renders. The attribute values are added to `HtmlAttributes` after the first render, so the first render does not include it. |

The component does not render a `role` attribute.

## Keyboard Interaction

The shortcuts work only when the canvas has focus. Because the canvas has `tabindex="-1"`, it receives focus when the user clicks or touches it. The shortcuts are registered only if `IsReadOnly` and `Disabled` are both `false` when the component is initialized.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undoes the last stroke. |
| <kbd>Ctrl</kbd> + <kbd>Y</kbd> | <kbd>Ctrl</kbd> + <kbd>Y</kbd> | Redoes the last undone stroke. |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | <kbd>Ctrl</kbd> + <kbd>S</kbd> | Starts the save flow: raises `OnSave` (if handled) and, unless the event is canceled, saves the signature as a PNG file named `Signature`. The default browser action is prevented. |
| <kbd>Delete</kbd> | <kbd>Delete</kbd> | Clears all strokes. |

The script checks the `Ctrl` modifier. The <kbd>⌘</kbd> key is not handled, and the letter keys are matched in lowercase (with Caps Lock on, the key value is uppercase and the shortcut is not matched).

## Accessibility Features

* **Keyboard navigation:** Undo, redo, save and clear shortcuts are available while the canvas has focus. Drawing itself requires a mouse or touch.
* **Screen readers:** The canvas exposes only the label `signature`. The drawn content is not available as text.
* **Touch:** The canvas starts drawing on `touchstart` and continues on `touchmove`.
* **Disabled appearance:** When `Disabled` is `true`, the canvas gets `filter: opacity(0.5)` from script.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled and read-only

Disabled and read-only states stop mouse and touch drawing. When either is `true` at initialization, the keyboard shortcuts are not registered. The component does not render `aria-disabled` or `aria-readonly`. A change of `Disabled` or `IsReadOnly` after the first render updates the drawing events only; the keyboard shortcuts are not registered again.

### Programmatic text

`DrawAsync` can draw text onto the canvas. The text is part of the canvas bitmap and is not exposed to assistive technologies.

## Accessibility Notes

* `tabindex="-1"` means keyboard-only users cannot move focus to the canvas with <kbd>Tab</kbd>, so the shortcuts are reachable only after the canvas is focused with a pointer or from application code.
* The component has no keyboard way to draw a stroke.
* There is no role, `aria-describedby`, or live-region update when the signature changes.
* Provide a visible label and alternative way to supply a signature (for example, a typed name) in the application when keyboard-only input must be supported.

## See also

* [Accessibility in Blazor Signature](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
