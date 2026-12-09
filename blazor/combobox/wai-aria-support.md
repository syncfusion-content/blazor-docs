---
layout: post
title: WAI-ARIA Support in Blazor ComboBox | Syncfusion
description: Learn the WAI-ARIA roles, attributes, keyboard interaction, and accessibility behavior implemented by the Syncfusion Blazor ComboBox component.
platform: Blazor
control: ComboBox
documentation: ug
---

# WAI-ARIA Support in Blazor ComboBox

## Overview

The Blazor ComboBox renders an editable text input with the `combobox` role and a popup that contains the list of options. The input itself is the focusable element and handles keyboard input. This page lists the roles, attributes, and keys that are set by the component source, together with the condition under which each one is applied.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Input | `role="combobox"` | Set on first render. A `role` value supplied through `InputAttributes` is kept. |
| Input | `aria-expanded` | `false` on first render. Set to `true` when the popup opens and to `false` when it closes. A value supplied through `InputAttributes` is not replaced on first render. |
| Input | `aria-autocomplete="both"` | Set on first render. |
| Input | `aria-controls` | Set to `<ID>_options` when the popup opens and the list has items. Removed when the popup closes. It is also updated after typing: it is set to `<ID>_options` when the filtered list has items and is cleared when the list is empty. It is not present on first render. |
| Input | `aria-label` | Localized default value `combobox` (resource key `ComboBox_AriaLabel`). It is not added when `aria-label` is already supplied through `InputAttributes` or `HtmlAttributes`. |
| Input | `aria-owns` | Set to `<ID>_popup` by the component script when the popup opens. Removed when the popup closes. Not rendered by Blazor, so it is not present on first render. |
| Input | `autocorrect="off"`, `spellcheck="false"`, `autocapitalize="off"`, `autocomplete="off"` | Set to turn off browser text assistance. |
| Popup | `role="dialog"` | Set on the popup element (`<ID>_popup`). |
| Popup | `aria-label` | Localized default value `combobox` (resource key `ComboBox_AriaLabel`). |
| List (`ul`) | `role="listbox"` | Set on the list that holds the options. The `ul` has the id `<ID>_options` and `tabindex="0"`. |
| List (`ul`) | `aria-label` | Localized default value `popup` (resource key `ComboBox_Popup`). |
| Option (`li`) | `role="option"` | Set on each data item. |
| Option (`li`) | `role="presentation"` | Set on group header items (when `GroupBy` is used). |
| Option (`li`) | `aria-selected="true"` | Added to the selected option when a selection is made in the rendered list. Other options do not have `aria-selected`. |
| Disabled option (`li`) | `aria-disabled="true"`, `aria-selected="false"` | Set on items that are disabled through the `Disabled` field mapping in `ComboBoxFieldSettings`. |
| No records message | Text only | Shown inside the popup content element when the list is empty. No role or live region is set. |

## Keyboard Interaction

The component registers key handling on the container element. Key handling is not registered when the component runs in device (mobile) mode. Keys have no effect when `Enabled` is `false` or `Readonly` is `true`.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the popup. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup and returns focus to the input. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup and returns focus to the input. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Selects the next enabled item. When `Autofill` is enabled and the popup is closed, opens the popup instead. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Selects the previous enabled item. When `Autofill` is enabled and the popup is closed, opens the popup instead. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | When the popup is open, selects the first item. When the popup is closed, the key keeps its native behavior (moves the text caret). |
| <kbd>End</kbd> | <kbd>End</kbd> | When the popup is open, selects the last item. When the popup is closed, the key keeps its native behavior (moves the text caret). |
| <kbd>Page Up</kbd> | <kbd>Page Up</kbd> | Moves up one page of the list. Handled only when the popup is open. |
| <kbd>Page Down</kbd> | <kbd>Page Down</kbd> | Moves down one page of the list. Handled only when the popup is open. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | When the popup is open, selects the focused item (or applies the typed text as a custom value when `AllowCustom` is enabled and no item is focused), closes the popup, and returns focus to the input. When the popup is closed, no component action is run. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | When the popup is open, closes it. Focus then moves by native browser behavior. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Closes the popup when it is open. Focus then moves to the previous focusable element by native browser behavior. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Types a space in the input. |

## Accessibility Features

### Keyboard navigation

All open, close, navigation, and selection operations listed above can be performed from the keyboard. Disabled items (`Disabled` field mapping) are excluded from <kbd>↑</kbd>, <kbd>↓</kbd>, and page navigation.

### Focus management

* The input is the tab stop. The `TabIndex` property is passed to the shared input component.
* After a selection by <kbd>Enter</kbd> and after <kbd>Esc</kbd> or <kbd>Alt</kbd> + <kbd>↑</kbd>, the component moves focus back to the input.
* The `FocusAsync` and `FocusOutAsync` methods move focus to and from the component from code.
* The component does not set `aria-activedescendant`. The focused option is indicated only by the `e-item-focus` CSS class.

### Screen readers

The attributes listed in the table above give assistive technologies the name, role, expanded state, popup relationship, option role, selected state, and disabled state. The default accessible names (`combobox`, `popup`) are localized strings; see Localization below.

### Right-to-left

When `EnableRtl` is `true` (or the global `EnableRtl` option is set), the component adds the `e-rtl` class to the popup and passes `EnableRtl` to the input element.

### Localization

The accessible names are read from the Syncfusion localizer with these keys. If a key is not found, the default value is used.

| Resource key | Default value | Used for |
| --- | --- | --- |
| `ComboBox_AriaLabel` | `combobox` | `aria-label` of the input and of the popup (`role="dialog"`) |
| `ComboBox_Popup` | `popup` | `aria-label` of the list (`role="listbox"`) |

The no-records and action-failure messages are also resolved through the localizer and are shown as text.

### Virtualization

When `EnableVirtualization` is `true`, the list is rendered by an internal component. Option elements keep the `option` and `presentation` roles. The inner `ul` of the virtual list does not have a `role` or an `aria-label`.

### High contrast

The package ships a `fluent2-highcontrast` theme stylesheet. This page does not describe its colors.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Selection

The selected option receives `aria-selected="true"` and the selected CSS class when a selection is made. The attribute is removed from the previously selected option. Options that were never selected do not render `aria-selected`.

### Filtering and typing

The same input is used for typing and filtering. The typed text is the value of the input, and `aria-autocomplete="both"` is set on it. `aria-controls` is updated as the filtered list changes. With `Autofill`, the completed part of the text is selected in the input.

### Custom value

When `AllowCustom` is enabled, <kbd>Enter</kbd> applies the typed text as the value if no item is focused.

### Disabled items

Items disabled through the `Disabled` field mapping get `aria-disabled="true"` and `aria-selected="false"`, and keyboard navigation skips them.

### Grouping

Group header items use `role="presentation"`.

### Templates

`ItemTemplate`, `GroupTemplate`, `HeaderTemplate`, `FooterTemplate`, `NoRecordsTemplate`, and `ActionFailureTemplate` render your markup inside the elements described above. The `li` role is still set by the component. Any roles or labels inside the template content are your responsibility.

### Clear button and dropdown icon

When `ShowClearButton` is `true`, the clear button, and the dropdown icon, are rendered by the shared input component, not by the ComboBox markup. See Accessibility Notes.

### Popup

* `aria-expanded` and `aria-controls` on the input are updated through the component's open and close handling.
* `aria-owns` on the input is added and removed by the component script when the popup opens and closes.

## Accessibility Notes

* `aria-controls` and `aria-owns` are not present until the popup has opened (or the user has typed).
* `aria-owns` and `aria-controls` both reference parts of the popup. `aria-owns` points to the popup element and `aria-controls` points to the list.
* The popup has `role="dialog"` and the list inside it has `role="listbox"`.
* The input has no `aria-activedescendant`, and options in the non-virtual list have no `id`. Screen readers are not told which option has the visual focus through ARIA.
* Only the selected option has `aria-selected`; other options do not render `aria-selected="false"`, except disabled options.
* The component does not set `aria-invalid` or `aria-required`. To expose `aria-required`, `aria-describedby`, or `aria-labelledby`, pass them in `InputAttributes` or `HtmlAttributes`.
* Key handling is not registered in device (mobile) mode.
* When `EnableVirtualization` is `true`, option ids are built as `<ID>_option_<n>` from a value that is not provided by the ComboBox, so the ids start with `_option_`. Do not rely on them as unique ids.
* The popup resize handle (`AllowResize`), when enabled, is resized by mouse or touch drag in the component script. No keyboard alternative is implemented.

## See also

* [Accessibility in Blazor ComboBox](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
