---
layout: post
title: WAI-ARIA Support in Blazor MultiColumn ComboBox | Syncfusion
description: Learn the WAI-ARIA roles, attributes, and keyboard interactions that the Blazor MultiColumn ComboBox sets on its input and grid popup.
platform: Blazor
control: MultiColumn ComboBox
documentation: ug
---

# WAI-ARIA Support in Blazor MultiColumn ComboBox

## Overview

The Blazor MultiColumn ComboBox renders a text input with the `combobox` role. Its popup is a container that holds a Syncfusion Blazor DataGrid, which displays the items as rows and columns. This page lists the ARIA attributes and keys that the MultiColumn ComboBox source sets, and the condition for each. The row, cell, and header markup inside the popup is rendered by the DataGrid component and is not defined in the MultiColumn ComboBox source.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Input | `role="combobox"` | Always set. |
| Input | `aria-label="combobox"` | Set by default. It is not localized. |
| Input | `aria-expanded` | `false` on first render. Set to `true` when the popup opens, and to `false` when it closes. The script also sets it when the popup is rendered and closed. |
| Input | `aria-autocomplete="both"` | Always set to `both`. The value is not configurable. |
| Input | `aria-live="assertive"` | Always set. |
| Input | `aria-controls` | `<ID>_grid_content_table`. Set when the popup opens and removed when it closes. |
| Input | `aria-owns` | `<ID>_popup`. Set by script when the popup is rendered and removed when it closes. |
| Input | `aria-disabled` | Rendered by the shared input component. A unit test in the repository confirms `aria-disabled="false"` and `tabindex="0"` on an enabled input. |
| Popup (`div`) | `role="dialog"` | Set on the popup container (`<ID>_popup`). |
| Popup (`div`) | `aria-label="multicolumncombobox"` | Set on the popup container. The text is fixed and not localized. |
| Popup grid (`SfGrid`) | `id="<ID>_grid"`, class `e-multicolumn-grid` | The grid markup and its roles come from the DataGrid component. |
| No records message | `class="e-no-records"` | A plain `div` with text. It has no role. |

## Keyboard Interaction

Key actions are attached to the component container and to the popup grid (after the popup opens).

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the popup if it is closed. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup if it is open. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Selects the next row of the grid. When no row is selected, selects the first row. Applies when the popup is open. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Selects the previous row of the grid. When no row is selected, selects the first row. Applies when the popup is open. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Selects the first row of the grid when the popup is open. The default action of the key is not prevented, so the cursor also moves in the input. |
| <kbd>End</kbd> | <kbd>End</kbd> | Selects the last row of the grid when the popup is open. The default action of the key is not prevented, so the cursor also moves in the input. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | When the popup is open and a row is selected, commits that row as the value and closes the popup. Has no other action. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Closes the popup if it is open. The default action is not prevented, so focus moves to the next element. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Closes the popup if it is open. The default action is not prevented, so focus moves to the previous element. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Opens the popup. The key still types a space in the input. |

Typing, <kbd>Backspace</kbd>, and <kbd>Delete</kbd> in the input call the filtering or popup-open action (see Filtering below).

## Accessibility Features

- **Keyboard navigation:** The keys above work from the input. Moving up and down selects rows in the grid.
- **Focus management:** Focus remains in the input. After a row is selected in the grid, the component calls `focus()` on the input. When `PersistFocus` is enabled, the component calls `focus()` on the input after the popup closes. `aria-activedescendant` is not set.
- **Screen readers:** The `combobox` role, `aria-expanded`, `aria-controls`, `aria-owns`, and `aria-autocomplete` on the input describe the popup relationship.
- **RTL:** When the global RTL option is enabled, the component adds the `e-rtl` class to the popup, and RTL is passed to the input and the popup.
- **Localization:** The no-records and action-failure text is read from the `ComboBox_NoRecordsTemplate` and `ComboBox_ActionFailureTemplate` keys of the localizer. The English text is used when no value is found. The input and popup `aria-label` values are fixed strings.
- **Filtering:** When `AllowFiltering` is enabled, typing in the input filters the grid rows.
- **Virtualization:** `EnableVirtualization` is passed to the grid, so row and column virtualization is done by the DataGrid.
- **Popup:** The popup closes on <kbd>Esc</kbd>, <kbd>Alt</kbd> + <kbd>↑</kbd>, <kbd>Tab</kbd>, and a mouse press outside the component and the popup.
- **High contrast:** The package includes a `fluent2-highcontrast` stylesheet for the MultiColumn ComboBox.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Selection

Selecting a row from the keyboard raises the `ValueSelect` event and writes the row text to the input. The value is committed to `Value` and the `ValueChange` event is raised when you press <kbd>Enter</kbd> or click a row. The grid is configured with row selection mode. The selected-row state markup is produced by the DataGrid.

### Filtering

With `AllowFiltering` enabled, typing filters the grid. Without `AllowFiltering`, typing, <kbd>Backspace</kbd>, and <kbd>Delete</kbd> open the popup when it is closed. Filtering is skipped when the component is disabled or read-only.

### Popup and no records

When no data is available, a `div` with the no-records or action-failure text is shown in the popup. You can replace it with `NoRecordsTemplate` or `ActionFailureTemplate`.

### Grouping, sorting, and paging

The grid settings (`GroupByField`, `AllowSorting`, `AllowMultiSorting`, `AllowPaging`, `AllowColumnResizing`) are passed to the DataGrid. The keyboard and ARIA behavior of those features comes from the DataGrid.

### Templates

`GroupTemplate`, `NoRecordsTemplate`, `ActionFailureTemplate`, and column templates replace the content of their elements. Provide readable text in your templates.

### Clear button

When `ShowClearButton` is enabled, the clear button is rendered by the shared input component. Its ARIA attributes are not defined in the MultiColumn ComboBox source.

### Validation

`UpdateValidateClass` runs after <kbd>Enter</kbd> to update the validation CSS classes. The component does not set `aria-invalid` or `aria-required`.

## Accessibility Notes

- The popup has `role="dialog"`, not `listbox`. Items are grid rows and are not `option` elements.
- `aria-activedescendant`, `aria-haspopup`, `aria-selected`, and `aria-readonly` are not set by the MultiColumn ComboBox source.
- `aria-autocomplete` is always `both`, whether or not `AllowFiltering` is enabled.
- `aria-expanded`, `aria-controls`, and `aria-owns` are added and removed as the popup opens and closes. `aria-controls` and `aria-owns` are not present on first render.
- The input `aria-label` and popup `aria-label` are not localized.
- There is no keyboard handling for <kbd>Page Up</kbd> and <kbd>Page Down</kbd> in the component, although the script maps these keys.
- The <kbd>Alt</kbd> + <kbd>J</kbd> shortcut is not implemented by this component.
- Keyboard row selection uses the DataGrid selection; the selected row is not linked to the input through `aria-activedescendant`.
- The dropdown icon and clear button are mouse and touch controls rendered by the shared input component.

## See also

- [Accessibility in Blazor MultiColumn ComboBox](./accessibility)
- [Accessibility in Blazor components](../common/accessibility)
