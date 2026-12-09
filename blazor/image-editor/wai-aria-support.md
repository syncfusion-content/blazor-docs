---
layout: post
title: WAI-ARIA Support in Blazor Image Editor | Syncfusion
description: Learn which WAI-ARIA attributes, keyboard shortcuts, and focus behavior the Blazor Image Editor implements, based on the component source.
platform: Blazor
control: Image Editor
documentation: ug
---

# WAI-ARIA Support in Blazor Image Editor

## Overview

The Blazor Image Editor draws the image on `canvas` elements and uses Syncfusion Toolbar, Button, DropDownButton, Slider, and TextBox components for its user interface. The Image Editor itself adds only a few ARIA attributes. The roles and attributes of the toolbar and other child controls come from those components. Keyboard shortcuts are handled by a script on the `document`.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Editor root (`div.e-image-editor`) | None added by the Image Editor | No `role`, `aria-label`, or `tabindex` is set. The script removes the `tabindex` attribute from the root element during initialization. Attributes you pass in `HtmlAttributes` are rendered on this element. |
| Canvases (`canvas.e-lower-canvas` and the script-created upper canvas) | None | No `role`, `aria-label`, or text alternative is set. The image content is not exposed to assistive technologies. |
| Toolbar (`SfToolbar`) | Provided by the Toolbar component | The Image Editor renders its main, contextual, and quick access toolbars with `SfToolbar`. See the Toolbar accessibility documentation for its roles. |
| Toolbar items | `TooltipText` | Each built-in item has a tooltip text from localization (with an English default), for example `Undo`, `Redo`, `Zoom In`. |
| Undo (`#undo`) and Redo (`#redo`) toolbar items | `aria-disabled="true"` or `"false"` | Set by the script when the undo/redo state is refreshed (after an action), not on first render. `true` when there is nothing to undo or redo. The `e-overlay` class is toggled at the same time. |
| Zoom In (`#zoomin`) and Zoom Out (`#zoomout`) toolbar items | `aria-disabled="true"` or `"false"` | Set by the script when the zoom state is refreshed. `true` at the maximum or minimum zoom factor. |
| Disabled editor | `e-overlay` class | When `Enabled` is `false`, only the `e-overlay` class is added. No `aria-disabled` is set on the root. |
| Read-only editor | `e-overlay e-readonly` classes | When `IsReadOnly` is `true`, only classes are added. No `aria-readonly` is set. |
| Filter thumbnails (`canvas.e-ie-filter-canvas`) | `tabindex` | The thumbnail of the selected filter has `tabindex="0"` and the others `tabindex="-1"`. This is updated by the script when filters are rendered or when a filter is chosen with <kbd>Enter</kbd>. |
| Straighten label and value (`span`) | `tabindex="-1"` | Rendered inside the Straighten toolbar item. |
| Dropdown buttons (`ImageEditorDropdownButton`) | `tabindex` | Set from the `TabIndex` property, which defaults to `-1`. |
| Drop area browse link (`a.e-ie-drop-browse`) | `href=""` | A native link. The drop area is shown when no image is loaded. |

## Keyboard Interaction

The key handler is attached to the `document`, so these shortcuts are handled for the whole page while the editor is on it, and not only when the editor has focus. Keys are matched by `KeyboardEvent.key`.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> | <kbd>Ctrl</kbd> + <kbd>Z</kbd> | Undo the last action. Works when `AllowUndoRedo` is `true`. |
| <kbd>Ctrl</kbd> + <kbd>Y</kbd> | <kbd>Ctrl</kbd> + <kbd>Y</kbd> | Redo the last action. Works when `AllowUndoRedo` is `true`. |
| <kbd>Ctrl</kbd> + <kbd>+</kbd> | <kbd>Ctrl</kbd> + <kbd>+</kbd> | Zoom in. Works when `ZoomTrigger` includes `Commands`. The browser zoom shortcut is prevented. |
| <kbd>Ctrl</kbd> + <kbd>-</kbd> | <kbd>Ctrl</kbd> + <kbd>-</kbd> | Zoom out. Works when `ZoomTrigger` includes `Commands`. The browser zoom shortcut is prevented. |
| <kbd>Delete</kbd> | <kbd>Delete</kbd> | Deletes the selected shape or freehand drawing. |
| <kbd>Escape</kbd> | <kbd>Escape</kbd> | Cancels the current operation, such as an annotation drawing or crop selection. |
| <kbd>Enter</kbd> | <kbd>Return</kbd> | Applies the resize when the resize inputs are shown. When a filter thumbnail has focus in the contextual toolbar, applies that filter. |
| <kbd>Enter</kbd> | <kbd>Return</kbd> | In a dropdown popup, selects the focused item. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus with native browser behavior. When the text annotation input is open, it also applies the text shape. |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves between toolbar and other controls. Keys inside the Toolbar, DropDownButton, Slider, and TextBox are provided by those components. |

N> On Mac, the script checks `ctrlKey`, so the shortcuts use <kbd>Ctrl</kbd> and not <kbd>⌘</kbd>.

## Accessibility Features

### Keyboard navigation

Keyboard access to the toolbar, dropdown menus, and inputs relies on the Syncfusion child components. Shape and crop handles and the image on the canvas are changed with the mouse or touch. The script has no keyboard handlers for moving, resizing, or rotating a selection.

### Focus management

After a toolbar action opens another toolbar or dropdown, the script moves focus back to a related toolbar button, using timeouts. For example, focus returns to the Crop, Pen, Line, Shape, Font Family, and Font Size buttons. The text annotation input receives focus when text is added. The selected item of the crop dropdown receives focus when the popup opens.

### Screen readers

The Image Editor supports screen readers only through the child components and through `aria-disabled` on undo, redo, zoom in, and zoom out. The canvas content has no text alternative.

### Localization

Toolbar tooltip text, the drop area text, and other strings are read from the localizer, with English fallback text in the source. See [Localization](./localization).

### Right-to-left

`SfToolbar` instances receive `EnableRtl` from the global Syncfusion Blazor option (`SyncfusionService.options.EnableRtl`). The Image Editor has no `EnableRtl` property of its own.

### Touch

Touch events are wired on the canvases for drawing and selection. On devices, a different toolbar layout is used.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Undo and redo

The state of the Undo and Redo toolbar items is exposed through `aria-disabled` after each change.

### Zoom

Zoom In and Zoom Out toolbar items expose their limits through `aria-disabled`. Zoom with the mouse wheel needs <kbd>Ctrl</kbd> and the pointer over the image, and the wheel is not a keyboard alternative.

### Filters

Filter thumbnails are `canvas` elements. Only the selected filter is in the tab order. <kbd>Enter</kbd> on a thumbnail applies the filter.

### Annotation and text

Text annotations use a text area that is shown on the canvas when you add or edit text. Shapes are drawn on the canvas with the pointer.

### Crop and transform

Crop and transform use the canvas and toolbar buttons. The <kbd>Enter</kbd> handler contains a keyboard crop check, but the check always returns `false`. Therefore <kbd>Enter</kbd> does not apply a crop selection.

### Templates

A custom `ToolbarTemplate` replaces the built-in toolbar. The Image Editor adds no ARIA attributes to template content.

## Accessibility Notes

* Shortcuts are bound to the `document`. They are active even when focus is outside the editor, and they may conflict with other components on the same page.
* The canvases have no `role`, name, or alternative text.
* No keyboard equivalent is implemented for moving, resizing, or rotating shapes and crop selections.
* `aria-disabled` on undo, redo, zoom in, and zoom out is not present on first render.
* `Enabled=false` and `IsReadOnly=true` change CSS classes only.
* The shortcuts <kbd>Ctrl</kbd> + <kbd>S</kbd> and <kbd>Ctrl</kbd> + <kbd>O</kbd> are not implemented as save or open actions in the script. The `Ctrl + S` handler only prevents the browser default.
* On Mac, <kbd>⌘</kbd> is not recognized as the modifier.

## See also

* [Accessibility in Blazor Image Editor](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
