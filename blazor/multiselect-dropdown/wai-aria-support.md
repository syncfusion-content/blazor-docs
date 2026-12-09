---
layout: post
title: WAI-ARIA Support in Blazor MultiSelect Dropdown | Syncfusion
description: Learn the WAI-ARIA roles, attributes, and keyboard interactions that the Blazor MultiSelect Dropdown renders for its input, chips, and popup list.
platform: Blazor
control: MultiSelect Dropdown
documentation: ug
---

# WAI-ARIA Support in Blazor MultiSelect Dropdown

## Overview

The Blazor MultiSelect Dropdown renders a text input with the `combobox` role, a set of selected values (chips, delimiter text, or a check box summary, depending on `Mode`), and a popup with a `listbox` role and `option` items. The input keeps DOM focus. The active list item is exposed with `aria-activedescendant`. This page lists the attributes and keys found in the component implementation and the condition for each.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Input | `role="combobox"` | Always set. |
| Input | `aria-haspopup="listbox"` | Always set. |
| Input | `aria-expanded` | `false` on first render. Set to `true` when the popup opens and back to `false` when it closes. |
| Input | `aria-label` | The localized `MultiSelect_AriaLabel` text, or `multiselect`. It is not added when you supply `aria-label` through `InputAttributes` or `HtmlAttributes`. |
| Input | `aria-describedby` | Points to the selected-value container: `box_val_<ID>` (Box mode), `default_val_<ID>` (Default mode), or `delim_val_<ID>` (Delimiter and CheckBox modes). When `FloatLabelType` is `Auto` or `Always`, it is replaced by `label_<ID>`. |
| Input | `aria-owns` | `<ID>_popup`. Set when the popup opens and removed when it closes. |
| Input | `aria-controls` | `<ID>_options`. Set when the popup opens, only if the list has items. Removed when the popup closes. |
| Input | `aria-activedescendant` | The `id` of the focused list item (or of the select all item). Set only while the popup is open and an item is focused by keyboard navigation. It is removed when the popup closes. |
| Input | `aria-disabled` | `true` when `Enabled` is `false`, otherwise `false`. The `disabled` attribute is added together with `true`. |
| Input | `readonly` | Set when `Readonly` is `true`. Also always set in `CheckBox` mode. |
| Input | `tabindex` | The value of the `TabIndex` parameter. |
| Floating label | `<label for="<ID>" id="label_<ID>">` | Rendered when `FloatLabelType` is `Auto` or `Always`. It shows the `Placeholder` text. |
| Popup (`div`) | `role="listbox"` | Set whenever the popup is rendered. |
| Popup (`div`) | `aria-multiselectable="true"` | Always set on the popup. |
| Popup (`div`) | `aria-label` | The localized `MultiSelect_Popup` text, or `popup`. |
| List container (`ul`) | `role="presentation"`, `aria-label`, `tabindex="0"`, `id="<ID>_options"` | Set on the item list. `aria-label` uses the same text as the popup. |
| List item (`li`) | `role="option"` | Set on selectable items. Group header items use `role="presentation"`. |
| List item (`li`) | `aria-selected` | `true` or `false` on non-header items. Not rendered when `HideSelectedItem` is `true`. |
| List item (`li`) | `aria-disabled="true"` | Set on items that are in the disabled state. |
| List item (`li`) | `id` | `<ID>_<index>`; selected items in check box mode use `<ID>_selected_<index>`. |
| Select all item (`div`) | `role="option"`, `id="<ID>_selectall"` | Rendered when `ShowSelectAll` is enabled in `CheckBox` mode and the list has more than one item. |
| Clear button (`span`) | `role="button"`, `aria-label` | Rendered when `ShowClearButton` is enabled and there is a selection or typed text. The label is the localized `MultiSelect_ClearButton` text, or `close`. |
| Filter input (CheckBox mode) | `aria-label`, `aria-activedescendant` | Rendered when `AllowFiltering` is enabled in `CheckBox` mode. The label is the localized `MultiSelect_FilterLabel` text, or `filter`. `aria-activedescendant` follows the focused item while the popup is open. |

## Keyboard Interaction

Keys are handled only when the component is enabled and not read-only.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Opens the popup when it is closed. When the popup is open, moves focus to the next item (the first item when none is focused). |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Opens the popup when it is closed. When it is open, moves focus to the previous item. |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the popup. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup. In `CheckBox` mode, focus returns to the input. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | When the popup is open, moves focus to the first available item. |
| <kbd>End</kbd> | <kbd>End</kbd> | When the popup is open, moves focus to the last available item. |
| <kbd>Page Up</kbd> | <kbd>Page Up</kbd> | When the popup is open, moves focus up by the number of items that fit in one page. |
| <kbd>Page Down</kbd> | <kbd>Page Down</kbd> | When the popup is open, moves focus down by the number of items that fit in one page. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Outside `CheckBox` mode, selects the focused item. In `CheckBox` mode, it has no selection action. Enter does not open the popup. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | In `CheckBox` mode, toggles the focused item (or select all when that item is focused). |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup. When the popup is already closed and the mode is not `CheckBox`, it restores the value that was set before the current edit. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Closes the popup if it is open. The component does not prevent the default action of the key. In `CheckBox` mode with `AllowFiltering`, it also calls `focus()` on the input. |
| <kbd>←</kbd> / <kbd>→</kbd> | <kbd>←</kbd> / <kbd>→</kbd> | When the input is empty, in `Box` or `Default` mode with selected values, selects the previous or next chip. The first press selects the last chip. |
| <kbd>Backspace</kbd> | <kbd>Backspace</kbd> | When the input is empty, removes the selected chip, or the last chip when none is selected. In `Delimiter` mode, removes the last value. |
| <kbd>Delete</kbd> | <kbd>Delete</kbd> | When the input is empty, removes the selected chip (`Box` and `Default` modes). |

## Accessibility Features

- **Keyboard navigation:** All popup navigation keys above work from the input.
- **Focus management:** DOM focus stays in the input (or the filter input in `CheckBox` mode with filtering). The focused item is exposed through `aria-activedescendant`, not through DOM focus. The outer chip container has `tabindex="-1"`.
- **Screen readers:** The `combobox`, `listbox`, `option`, `aria-expanded`, `aria-selected`, `aria-controls`, `aria-owns`, and `aria-activedescendant` attributes above are what the component provides.
- **RTL:** When `EnableRtl` or the global RTL option is enabled, the `e-rtl` class is added to the container and popup.
- **Localization:** The component reads `MultiSelect_AriaLabel`, `MultiSelect_Popup`, `MultiSelect_ClearButton`, and `MultiSelect_FilterLabel` for ARIA text. English defaults are used when no localized text is found.
- **Selection and multi-selection:** Selected values are shown as chips, delimiter text, or check boxes, according to `Mode`.
- **Virtualization:** With `EnableVirtualization`, the virtual list renders the same `ul`, `li`, `role`, `aria-selected`, and `aria-disabled` markup.
- **Filtering:** In `CheckBox` mode, a filter input in the popup is rendered with an `aria-label`. In other modes, the main input is used for typing.
- **Popup:** `aria-expanded`, `aria-owns`, and `aria-controls` change as the popup opens and closes.
- **High contrast:** The package includes a `fluent2-highcontrast` stylesheet for the MultiSelect.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Selection modes

- **Box and Default:** Selected values render as chips inside a container that `aria-describedby` references. A chip has a `title` with its text. It has no role or `aria-` attribute.
- **Delimiter:** Selected values render as one delimited text in the `delim_val_<ID>` element that `aria-describedby` references.
- **CheckBox:** The popup shows a check box for each item. The state is in `aria-selected` on the `li`. The input is read-only, so typing is replaced by the popup filter when `AllowFiltering` is enabled.

### Select all

In `CheckBox` mode with `ShowSelectAll`, the select all item has `role="option"` and takes part in arrow-key navigation: it can become the active descendant while you navigate with the arrow keys. <kbd>Space</kbd> toggles it.

### Disabled items

Items disabled through the `Fields.Disabled` mapping or the `DisableItem` method receive `aria-disabled="true"` and are skipped by arrow, <kbd>Home</kbd>, <kbd>End</kbd>, and page keys.

### Clear button

The clear button has `role="button"` and a localized `aria-label`. It is activated with the mouse press event and has no `tabindex`.

### Validation

When the component is used in an `EditForm`, the validation result is exposed through CSS classes (`valid`, `modified`, `invalid`) on the container. The component does not set `aria-invalid` or `aria-required`.

### Templates

`ItemTemplate`, `ValueTemplate`, `GroupTemplate`, `HeaderTemplate`, `FooterTemplate`, `SummaryTemplate`, `NoRecordsTemplate`, and `ActionFailureTemplate` replace the content of their elements. The attributes above on the `li` and popup elements are unchanged. Content you provide in templates needs its own accessible text.

### Popup and no records

When no items are available, the popup shows a no-records or action-failure message without a `ul` or `option` items. `aria-controls` is not rendered in that case.

## Accessibility Notes

- `aria-readonly` is not rendered. The read-only state is exposed with the native `readonly` attribute on the input.
- `aria-activedescendant` is added only after keyboard navigation moves to an item, not on the first render, and is removed when the popup closes.
- `aria-expanded`, `aria-owns`, and `aria-controls` are updated by Blazor re-rendering when you open and close the popup.
- Chip removal by the close icon is mouse only (`mousedown`) and the icon is not rendered on device mode. Use <kbd>Backspace</kbd> or <kbd>Delete</kbd> on the keyboard.
- The clear button is mouse only and not in the tab order.
- The `ul` inside the popup has `role="presentation"` and `tabindex="0"`.
- No `aria-invalid` is set on validation errors.
- The Tab key is not prevented, so focus moves to the next element in the page after the popup closes.
- No announcement (live region) is added when items are selected, removed, or when a maximum selection is reached.

## See also

- [Accessibility in Blazor MultiSelect Dropdown](./accessibility)
- [Accessibility in Blazor components](../common/accessibility)
