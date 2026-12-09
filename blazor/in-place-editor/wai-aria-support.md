---
layout: post
title: WAI-ARIA Support in Blazor In-place Editor | Syncfusion
description: Learn which attributes, keyboard shortcuts, and focus behavior the Blazor In-place Editor implements, based on the component source.
platform: Blazor
control: In-place Editor
documentation: ug
---

# WAI-ARIA Support in Blazor In-place Editor

## Overview

The Blazor In-place Editor renders a focusable root `div` that shows the value in display mode. In edit mode it renders an editor component (TextBox by default, or the component you configure) with Save and Cancel buttons. The In-place Editor does not render any `role` or `aria-*` attribute itself. Its accessibility behavior comes from the root `tabindex`, `title` attributes, keyboard handling, and the child components (TextBox, Button, Tooltip, Spinner, and the editor you choose).

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root (`div.e-inplaceeditor`) | `tabindex="0"` | Rendered by default. Changed to `-1` when `Disabled` is `true`. Set to `-1` by the script on <kbd>Shift</kbd> + <kbd>Tab</kbd> in edit mode. Set back to `0` by the script when the editor closes. |
| Root | `title` | Set from the `InPlaceEditor_EditAreaClick` or `InPlaceEditor_EditAreaDoubleClick` localization resource when `EditableOn` is `Click` or `DoubleClick`. The component removes this title from its attribute set while the editor is open and sets it again when the editor closes (see Accessibility Notes). |
| Root | `role`, `aria-*` | None rendered by the component. Attributes you pass through `HtmlAttributes` are rendered on the root. |
| Edit icon (`span.e-editable-overlay`) | `title` | Shows `Click to edit` when `EditableOn` is `EditIconClick`, or the same text as the root `title` for the other modes. The icon is a `span` with no role and no `tabindex`. |
| Display value (`span.e-editable-value`) | None | Plain text. For `RichTextEditor` the content is rendered as HTML. |
| Save button (`SfButton`) | `type="button"`, `title` | Added the first time the editor is opened. The `title` is the `InPlaceEditor_Save` resource, with `Save` as fallback, or the `Content` of the save button when you set it. The default button contains only an icon `span`. |
| Cancel button (`SfButton`) | `type="button"`, `title` | Added the first time the editor is opened. The `title` is the `InPlaceEditor_Cancel` resource, with `Cancel` as fallback, or the `Content` of the cancel button when you set it. The default button contains only an icon `span`. |
| Loading indicator (`SfSpinner`) | Provided by the Spinner component | Rendered inside the editor container for `Loading`. |
| Popup mode container (`SfTooltip`) | Provided by the Tooltip component | In `Popup` mode, the editor is rendered in a tooltip with `OpensOn="Custom"`. |
| Validation message | Provided by the editor and form validation | The In-place Editor reads `.validation-message` elements to decide whether to submit. It adds no `aria-invalid` or `aria-describedby`. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the In-place Editor root (display mode), then to the next focusable element. In `Popup` mode, <kbd>Tab</kbd> on the Cancel button closes the editor and continues focus navigation. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves to the previous focusable element. When the editor is open, the root `tabindex` is set to `-1`, and the editor is saved or cancelled according to `ActionOnBlur` (`Submit` saves, `Cancel` cancels). Applies when the event target is not a `button`. |
| <kbd>Enter</kbd> | <kbd>Return</kbd> | When the root has focus in display mode, opens the editor. Not applied when `Disabled` is `true`. |
| <kbd>Enter</kbd> | <kbd>Return</kbd> | In edit mode, saves the value when `SubmitOnEnter` is `true` and focus is inside the editor component. Not applied inside a RichTextEditor. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | In edit mode, cancels the edit and returns to display mode. When the editor is an input, it is blurred first. Not applied inside a RichTextEditor. |
| <kbd>Space</kbd> or <kbd>Enter</kbd> | <kbd>Space</kbd> or <kbd>Return</kbd> | Activates the focused Save or Cancel button (native button behavior). |

## Accessibility Features

### Keyboard navigation

The root is the tab stop in display mode. The edit icon is not focusable. Use <kbd>Enter</kbd> on the root to open the editor with the keyboard, for any `EditableOn` value.

### Focus management

* When the editor opens in `Inline` mode, the editor component receives focus through its `FocusAsync` method. This is skipped when `BeginEdit` sets `CancelFocus` or when `Type` is `Slider`.
* When the editor closes, the script moves focus back to the root, unless the close was triggered by the <kbd>Tab</kbd> key.
* Open `Popup` mode editors are cancelled on page scroll and window resize on non-device browsers.

### Screen readers

Screen reader output depends on the `title` attributes and on the child components. The Save and Cancel buttons have an accessible name from `title` only when they contain just the default icon.

### Localization

The root title and the Save and Cancel button titles are read from the `InPlaceEditor_EditAreaClick`, `InPlaceEditor_EditAreaDoubleClick`, `InPlaceEditor_Save`, and `InPlaceEditor_Cancel` localization keys. See [Localization](./localization).

### Right-to-left

When `EnableRtl` is `true`, or RTL is enabled globally, the root gets the `e-rtl` class.

### Disabled state

When `Disabled` is `true`, the root gets the `e-disable` class and `tabindex="-1"`. No `aria-disabled` is rendered.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Editable trigger modes

* `Click` and `DoubleClick`: A mouse click or double click on the container opens the editor. The keyboard alternative is <kbd>Enter</kbd> on the root.
* `EditIconClick`: Only a click on the edit icon opens the editor. The icon cannot receive focus, so use <kbd>Enter</kbd> on the root.

### Popup mode

The editor is shown in a `SfTooltip`. The popup content is moved to the `AppendTo` element when set. Focus is not moved to the editor component by `FocusEditor` in popup mode (the call applies to `Inline` mode only).

### Save and cancel on blur

`ActionOnBlur` controls what happens when you click outside the open editor: `Submit` (saves if there is no `.validation-message`), `Cancel`, or `Ignore`. Keyboard blur with <kbd>Shift</kbd> + <kbd>Tab</kbd> follows the same setting.

### Save and cancel buttons

`ShowButtons` controls whether the buttons are rendered. Without them, use <kbd>Enter</kbd> and <kbd>Esc</kbd>, when `SubmitOnEnter` is enabled.

### Validation

When a validation message is present, the value is not submitted on blur. The In-place Editor does not expose the invalid state with ARIA attributes.

### Templates

When a `Template` is used, the template content is rendered in place of the default editor. The Enter and Esc handling also applies to controls inside the template, when they are inside the editable component container.

## Accessibility Notes

* The root has no `role` and no accessible name, other than its `title`. Add `role` and `aria-label` through `HtmlAttributes` if needed.
* The edit icon is a `span` with a `title` and no keyboard access.
* The root markup contains a static `title` binding that uses the constant text `title`, which is overridden by the localized title in the attribute set. When `EditableOn` is `EditIconClick`, or while the editor is open, the component removes the title from the attribute set, so the rendered root `title` may be the text `title`. This was found by code reading and was not run.
* The Save and Cancel buttons are icon-only by default and depend on `title` for a name.
* `aria-disabled` is not set for `Disabled`.
* The state change from display to edit mode is not announced by any live region.
* The key handlers use `event.code` and `keyCode`, so key mapping follows physical key codes.

## See also

* [Accessibility in Blazor In-place Editor](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
