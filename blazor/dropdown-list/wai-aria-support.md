---
layout: post
title: WAI-ARIA Support in Blazor DropDownList | Syncfusion
description: Learn the WAI-ARIA roles, attributes, keyboard interaction, and accessibility behavior implemented by the Syncfusion Blazor DropDownList component.
platform: Blazor
control: DropDownList
documentation: ug
---

# WAI-ARIA Support in Blazor DropDownList

## Overview

The Blazor DropDownList renders a focusable container with the `combobox` role and a popup that contains the list of options. The inner text input of the component is read-only and is removed from the tab order (`tabindex="-1"`). The container receives keyboard focus and handles the keyboard interaction. This page lists the roles, attributes, and keys that are set by the component source, together with the condition under which each one is applied.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Container | `role="combobox"` | Set on every render of the component. |
| Container | `aria-haspopup="listbox"` | Indicates that the container opens a listbox popup. |
| Container | `aria-expanded` | `false` on first render. Set to `true` when the popup opens and to `false` when it closes. |
| Container | `aria-controls` | Set to `<ID>_options` when the popup opens and the list has at least one item. Removed when the popup closes. Not present on first render. |
| Container | `aria-label` | Localized default value `dropdownlist` (resource key `DropDownList_AriaLabel`). It is not added when `aria-label` is already supplied through `InputAttributes` or `HtmlAttributes`. |
| Container | `aria-label`, `aria-describedby`, `aria-required`, `aria-labelledby`, `aria-valuenow`, `aria-valuetext`, `aria-sort`, `aria-details` | When any of these attributes are supplied through `InputAttributes` or `HtmlAttributes`, the component moves them to the container element so that they apply to the focusable element. |
| Container | `tabindex` | Set to the value of the `TabIndex` property. Set to `-1` when `Enabled` is `false`. |
| Container | `autocorrect="off"`, `spellcheck="false"`, `autocapitalize="off"`, `autocomplete="off"` | Set to turn off browser text assistance. |
| Input element | `tabindex="-1"` | The inner input is not a tab stop. Focus stays on the container. |
| Input element | `aria-owns` | Set to `<ID>_popup` by the component script when the popup opens. Removed when the popup closes. This attribute is not rendered by Blazor and is not present on first render. |
| Popup | `role="listbox"` | Set on the popup element (`<ID>_popup`). |
| Popup | `aria-label` | Localized default value `dropdownlist` (resource key `DropDownList_AriaLabel`, the same key as the container). |
| List (`ul`) | `aria-label` | Localized default value `popup` (resource key `DropDownList_Popup`). The `ul` element has `tabindex="0"` and the id `<ID>_options`. The `ul` does not have its own `role` in the DropDownList. |
| Option (`li`) | `role="option"` | Set on each data item. |
| Option (`li`) | `role="presentation"` | Set on group header items (when `GroupBy` is used). |
| Option (`li`) | `id` | `<ID>_option_<n>`, where `n` is the zero-based position among non-header items. Not set on group headers. |
| Option (`li`) | `aria-selected="true"` | Added to the selected option when a selection is made in the rendered list. Other options do not have `aria-selected`. |
| Disabled option (`li`) | `aria-disabled="true"`, `aria-selected="false"` | Set on items that are disabled through the `Disabled` field mapping in `DropDownListFieldSettings`. |
| Filter input | `aria-label` | Localized default value `filter` (resource key `DropDownList_FilterLabel`). Rendered only when `AllowFiltering` is `true`. |
| Filter input | `aria-activedescendant` | Set to the id of the option that has the focus class, or otherwise the selected option. Rendered only when `AllowFiltering` is `true`. Empty when no option is focused or selected. |
| Filter input | `role`, `aria-expanded`, `aria-haspopup`, `tabindex` and the other attributes of the container | When `AllowFiltering` is `true`, the filter input is given a copy of the container attributes, including `role="combobox"`. |
| No records message | Text only | Shown inside the popup content element when the list is empty. No role or live region is set. |

## Keyboard Interaction

The component registers key handling on the container element. Key handling is not registered when the component runs in device (mobile) mode. Keys have no effect when `Enabled` is `false` or `Readonly` is `true`.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the popup. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup and returns focus to the component. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup and returns focus to the component. The current selection does not change. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Selects the next enabled item. Works when the popup is open or closed. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Selects the previous enabled item. Works when the popup is open or closed. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Selects the first item. |
| <kbd>End</kbd> | <kbd>End</kbd> | Selects the last item. |
| <kbd>Page Up</kbd> | <kbd>Page Up</kbd> | Moves up one page of the list. Handled only when the popup is open. |
| <kbd>Page Down</kbd> | <kbd>Page Down</kbd> | Moves down one page of the list. Handled only when the popup is open. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Opens the popup when it is closed. When the key is pressed inside the filter input, it types a space. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | When the popup is open, selects the focused item, closes the popup, and returns focus to the component. When the popup is closed, opens the popup. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | When the popup is open, closes it and keeps focus on the component. When the popup is closed, moves focus using native browser behavior. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Closes the popup when it is open. Focus then moves to the previous focusable element by native browser behavior. |
| Printable characters | Printable characters | When the popup is closed and filtering is not used, the component runs an incremental search on the typed characters and selects the matching item. |

## Accessibility Features

### Keyboard navigation

All open, close, and selection operations listed above can be performed from the keyboard. Disabled items (`Disabled` field mapping) are excluded from <kbd>↑</kbd>, <kbd>↓</kbd>, and page navigation.

### Focus management

* The container is the tab stop. Its `tabindex` follows the `TabIndex` property.
* After a selection by <kbd>Enter</kbd> and after <kbd>Esc</kbd> or <kbd>Alt</kbd> + <kbd>↑</kbd>, the component moves focus back to the container.
* The `FocusAsync` and `FocusOutAsync` methods move focus to and from the component from code.
* When `AllowFiltering` is `true`, the filter input in the popup exposes the option that has the focus through `aria-activedescendant`.

### Screen readers

The attributes listed in the table above give assistive technologies the name, role, expanded state, popup relationship, option role, selected state, and disabled state. The default accessible names (`dropdownlist`, `popup`, `filter`) are localized strings; see Localization below.

### Right-to-left

When `EnableRtl` is `true` (or the global `EnableRtl` option is set), the component adds the `e-rtl` class to the popup and passes `EnableRtl` to the input element.

### Localization

The accessible names are read from the Syncfusion localizer with these keys. If a key is not found, the default value is used.

| Resource key | Default value | Used for |
| --- | --- | --- |
| `DropDownList_AriaLabel` | `dropdownlist` | `aria-label` of the container and of the popup (`role="listbox"`) |
| `DropDownList_Popup` | `popup` | `aria-label` of the list (`ul`) |
| `DropDownList_FilterLabel` | `filter` | `aria-label` of the filter input |

The no-records and action-failure messages are also resolved through the localizer and are shown as text.

### Virtualization

When `EnableVirtualization` is `true`, the list is rendered by an internal component. Option elements keep the `option` and `presentation` roles and the `<ID>_option_<n>` ids. The `n` value restarts at 0 for the rendered window of items, not for the whole data set. The inner `ul` of the virtual list does not have a `role` or an `aria-label`.

### High contrast

The package ships a `fluent2-highcontrast` theme stylesheet. This page does not describe its colors.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Selection

The selected option receives `aria-selected="true"` and the selected CSS class when a selection is made. The attribute is removed from the previously selected option. Options that were never selected do not render `aria-selected`.

### Filtering

When `AllowFiltering` is `true`, the popup contains a filter input with `aria-label` and `aria-activedescendant`. The filter input has the `combobox` role copied from the container attributes. The component script moves focus to the filter input when the popup opens.

### Disabled items

Items disabled through the `Disabled` field mapping get `aria-disabled="true"` and `aria-selected="false"`, and keyboard navigation skips them.

### Grouping

Group header items use `role="presentation"` and have no `id`. They are not counted in the `<ID>_option_<n>` numbering.

### Templates

`ItemTemplate`, `GroupTemplate`, `HeaderTemplate`, `FooterTemplate`, `NoRecordsTemplate`, and `ActionFailureTemplate` render your markup inside the elements described above. The `li` role and id are still set by the component. Any roles or labels inside the template content are your responsibility.

### Clear button

When `ShowClearButton` is `true`, the clear button is rendered by the shared input component, not by the DropDownList markup. See Accessibility Notes.

### Popup

* `aria-expanded` and `aria-controls` on the container are updated through the component's open and close handling.
* `aria-owns` on the input element is added and removed by the component script when the popup opens and closes.

## Accessibility Notes

* `aria-controls` is not present until the popup has opened at least once with items in the list.
* `aria-owns` is set on the inner input element, not on the container that has the `combobox` role.
* The `ul` in the DropDownList popup has no `role`. The `listbox` role is on the popup wrapper.
* Only the selected option has `aria-selected`; other options do not render `aria-selected="false"`, except disabled options.
* `aria-activedescendant` is exposed only on the filter input. Without `AllowFiltering`, the container has no `aria-activedescendant`.
* The component does not set `aria-invalid`, `aria-required`, `aria-readonly`, or `aria-disabled` on the container. To expose `aria-required`, `aria-describedby`, or `aria-labelledby`, pass them in `HtmlAttributes` or `InputAttributes`.
* The component source defines a localized clear-button label (`DropDownList_ClearButton`, default `close`), but the DropDownList markup does not use it.
* Key handling is not registered in device (mobile) mode.
* The popup resize handle (`AllowResize`) is resized by mouse or touch drag in the component script. No keyboard alternative is implemented.

## See also

* [Accessibility in Blazor DropDownList](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
