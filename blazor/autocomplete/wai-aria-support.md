---
layout: post
title: WAI-ARIA Support in Blazor AutoComplete | Syncfusion
description: Learn the WAI-ARIA roles, attributes, keyboard interaction, and accessibility behavior implemented by the Syncfusion Blazor AutoComplete component.
platform: Blazor
control: AutoComplete
documentation: ug
---

# WAI-ARIA Support in Blazor AutoComplete

## Overview

The Blazor AutoComplete renders a text input and a popup that lists suggestions for the typed text. The input is the focusable element and handles keyboard input. This page lists the roles, attributes, and keys that are set by the component source, together with the condition under which each one is applied.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Input | `aria-label` | Localized default value `autocomplete` (resource key `AutoComplete_AriaLabel`). It is not added when `aria-label` is already supplied through `InputAttributes` or `HtmlAttributes`. |
| Input | `aria-expanded` | Not rendered on first render. Set to `true` when the suggestion popup opens and to `false` when it closes. The component script also sets this attribute when the popup opens and closes. |
| Input | `aria-controls` | Set to `<ID>_options` when the popup opens. Removed when the popup closes. It is also updated after typing: it is set to `<ID>_options` when the suggestion list has items and is cleared when the list is empty. It is not present on first render. |
| Input | `aria-owns` | Set to `<ID>_popup` by the component script when the popup opens. Removed when the popup closes. Not rendered by Blazor, so it is not present on first render. |
| Input | `autocomplete="off"` | Set on the input element. |
| Popup | `role="dialog"` | Set on the popup element (`<ID>_popup`). |
| Popup | `aria-label` | Localized default value `autocomplete` (resource key `AutoComplete_AriaLabel`). |
| List (`ul`) | `role="listbox"` | Set on the list that holds the suggestions. The `ul` has the id `<ID>_options` and `tabindex="0"`. |
| List (`ul`) | `aria-label` | Localized default value `popup` (resource key `AutoComplete_Popup`). |
| Suggestion (`li`) | `role="option"` | Set on each data item. |
| Suggestion (`li`) | `role="presentation"` | Set on group header items (when `GroupBy` is used). |
| Suggestion (`li`) | `aria-selected="true"` | Added to the selected suggestion when a selection is made in the rendered list. Other items do not have `aria-selected`. |
| Disabled suggestion (`li`) | `aria-disabled="true"`, `aria-selected="false"` | Set on items that are disabled through the `Disabled` field mapping in `AutoCompleteFieldSettings`. |
| No records message | Text only | Shown inside the popup content element when the list is empty. No role or live region is set. |

## Keyboard Interaction

The component registers key handling on the container element. Key handling is not registered when the component runs in device (mobile) mode. Keys have no effect when `Enabled` is `false` or `Readonly` is `true`. When the input contains text and the popup is closed, <kbd>↑</kbd>, <kbd>↓</kbd>, <kbd>Page Up</kbd>, and <kbd>Page Down</kbd> are not handled by the component.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the suggestion popup. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup and returns focus to the input. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup and returns focus to the input. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves the focus highlight to the next enabled suggestion. Without virtualization, moving past the last suggestion wraps to the first. With `Autofill` enabled and the popup closed, opens the popup instead. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Moves the focus highlight to the previous enabled suggestion. Without virtualization, moving before the first suggestion wraps to the last. With `Autofill` enabled and the popup closed, opens the popup instead. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | When the popup is open, moves to the first suggestion. When the popup is closed, the key keeps its native behavior (moves the text caret). |
| <kbd>End</kbd> | <kbd>End</kbd> | When the popup is open, moves to the last suggestion. When the popup is closed, the key keeps its native behavior (moves the text caret). |
| <kbd>Page Up</kbd> | <kbd>Page Up</kbd> | Moves up one page of the list. Handled only when the popup is open. |
| <kbd>Page Down</kbd> | <kbd>Page Down</kbd> | Moves down one page of the list. Handled only when the popup is open. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | When the popup is open, selects the focused suggestion, closes the popup, and returns focus to the input. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | When the popup is open and a suggestion has the focus highlight, selects it and closes the popup. Focus then moves by native browser behavior. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Closes the popup when it is open. Focus then moves to the previous focusable element by native browser behavior. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Types a space in the input. |

## Accessibility Features

### Keyboard navigation

Opening, closing, navigating, and selecting suggestions can all be done from the keyboard. Disabled items (`Disabled` field mapping) are excluded from <kbd>↑</kbd>, <kbd>↓</kbd>, and page navigation.

### Focus management

* The input is the tab stop. The `TabIndex` property is passed to the shared input component.
* DOM focus stays on the input while the user moves through the suggestions. The highlighted suggestion is indicated by the `e-item-focus` CSS class.
* After a selection by <kbd>Enter</kbd> and after <kbd>Esc</kbd> or <kbd>Alt</kbd> + <kbd>↑</kbd>, the component moves focus back to the input.
* The `FocusAsync` and `FocusOutAsync` methods move focus to and from the component from code.

### Screen readers

The attributes listed in the table above give assistive technologies the name, popup relationship, option role, selected state, and disabled state. The default accessible names (`autocomplete`, `popup`) are localized strings; see Localization below.

### Right-to-left

When `EnableRtl` is `true` (or the global `EnableRtl` option is set), the component adds the `e-rtl` class to the popup and passes `EnableRtl` to the input element.

### Localization

The accessible names are read from the Syncfusion localizer with these keys. If a key is not found, the default value is used.

| Resource key | Default value | Used for |
| --- | --- | --- |
| `AutoComplete_AriaLabel` | `autocomplete` | `aria-label` of the input and of the popup (`role="dialog"`) |
| `AutoComplete_Popup` | `popup` | `aria-label` of the list (`role="listbox"`) |

The no-records and action-failure messages are also resolved through the localizer and are shown as text.

### Virtualization

When `EnableVirtualization` is `true`, the list is rendered by an internal component. Suggestion elements keep the `option` and `presentation` roles. The inner `ul` of the virtual list does not have a `role` or an `aria-label`.

### High contrast

The package ships a `fluent2-highcontrast` theme stylesheet. This page does not describe its colors.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Suggestions and filtering

The suggestion list is filtered from the typed text. `aria-controls` is updated as the list changes, and is cleared when there are no suggestions. When there is no match, the no-records text is shown in the popup.

### Selection

The selected suggestion receives `aria-selected="true"` and the selected CSS class. Suggestions that were never selected do not render `aria-selected`.

### Autofill

When `Autofill` is enabled, moving through the suggestions with <kbd>↓</kbd> and <kbd>↑</kbd> updates the text in the input with the highlighted suggestion.

### Disabled items

Items disabled through the `Disabled` field mapping get `aria-disabled="true"` and `aria-selected="false"`, and keyboard navigation skips them.

### Grouping

Group header items use `role="presentation"`.

### Highlight search

When `Highlight` is enabled, the matching text in a suggestion is wrapped in markup. No additional ARIA attributes are set for the highlighted text.

### Templates

`ItemTemplate`, `GroupTemplate`, `HeaderTemplate`, `FooterTemplate`, `NoRecordsTemplate`, and `ActionFailureTemplate` render your markup inside the elements described above. The `li` role is still set by the component. Any roles or labels inside the template content are your responsibility.

### Clear button and popup button

When `ShowClearButton` or `ShowPopupButton` is `true`, the buttons are rendered by the shared input component, not by the AutoComplete markup. See Accessibility Notes.

## Accessibility Notes

* The AutoComplete input does not get `role="combobox"`, `aria-haspopup`, or `aria-autocomplete` from this component. The component code that sets these attributes writes to a container attribute set that the AutoComplete does not pass to the input. To add them, use `InputAttributes`.
* `aria-expanded`, `aria-controls`, and `aria-owns` are not present until the popup has opened (or the user has typed).
* The popup has `role="dialog"` and the list inside it has `role="listbox"`.
* The input has no `aria-activedescendant`, and suggestions in the non-virtual list have no `id`. Screen readers are not told which suggestion has the visual focus through ARIA.
* Only the selected suggestion has `aria-selected`; other suggestions do not render `aria-selected="false"`, except disabled ones.
* The component does not set `aria-invalid` or `aria-required`. To expose `aria-required`, `aria-describedby`, or `aria-labelledby`, pass them in `InputAttributes` or `HtmlAttributes`.
* Key handling is not registered in device (mobile) mode.
* When `EnableVirtualization` is `true`, option ids are built as `<ID>_option_<n>` from a value that is not provided by the AutoComplete, so the ids start with `_option_`. Do not rely on them as unique ids.

## See also

* [Accessibility in Blazor AutoComplete](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
