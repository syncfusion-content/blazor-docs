---
layout: post
title: WAI-ARIA Support in Blazor ListBox | Syncfusion
description: Learn the WAI-ARIA roles, attributes, and keyboard interactions that the Blazor ListBox component renders, and the behavior of each feature.
platform: Blazor
control: ListBox
documentation: ug
---

# WAI-ARIA Support in Blazor ListBox

## Overview

The Blazor ListBox component renders a `listbox` container with `option` items and uses native HTML `button` elements for toolbar actions. Keyboard handling is implemented in the component, and the item list uses focus on the item elements themselves (not `aria-activedescendant`). This page lists the roles, attributes, and keys that the component implementation sets, and the condition under which each is set.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root container (`e-listbox-container`) | `role="listbox"` | Always set. |
| Root container | `aria-label` | Always set. The value is the localized `ListBox_AriaLabel` text, or `listbox` when no localized text exists. |
| Root container | `aria-busy` | Set to `true` until the first load of items completes, then `false`. It is not set to `true` again for later data changes or drag and drop. |
| Root container | `tabindex="0"` | Set only when the toolbar is not configured. |
| `e-list-wrap` element | `tabindex="0"` | Set only when the toolbar is configured. In that case the root container has no `tabindex`. |
| `ul` element | `role="presentation"` | Always set. |
| List item (`li`) | `role="option"` | Set on every non-group item. |
| Group header item (`li`) | `role="presentation"` | Set on group header items. They do not receive `tabindex` or `aria-selected`. |
| List item (`li`) | `aria-selected` | Set on every non-group item. The value is `true` when the item value is in the selected values, otherwise `false`. |
| List item (`li`) | `tabindex="-1"` | Set on every non-group item so that the item can receive script focus. |
| No-records item (`li`) | `role="option"` | Rendered when the data source is empty. It carries the no-records or action-failure text. |
| Toolbar container | `role="toolbar"` | Set only when [ToolbarSettings](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.DropDowns.SfListBox-2.html) is configured. |
| Toolbar button | `aria-label`, `title` | Set from the localized button text (for example, `Move Up`). The `disabled` attribute is set when the action is not available. |
| Filter input | `aria-label` | Set only when `AllowFiltering` is enabled with a toolbar. The value is the localized `ListBox_FilterLabel` text, or `search list item`. |
| Hidden control input | `aria-disabled` | Set to `true` when `Enabled` is `false`, otherwise `false`. |

## Keyboard Interaction

Keys are handled only when the component is not read-only. A `ListBoxItemKeyDown` handler can cancel the default action. On Mac, the <kbd>⌘</kbd> key is treated as <kbd>Ctrl</kbd>.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Moves to the previous item. Without checkboxes, the item is also selected. With checkboxes, only focus moves. When the container has focus, moves focus to the first item. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves to the next item. Selection behavior is the same as <kbd>↑</kbd>. When the container has focus, moves focus to the first item. |
| <kbd>Shift</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | <kbd>⇧</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | Moves to the adjacent item and extends the selection when multiple selection is used without checkboxes. |
| <kbd>Ctrl</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | <kbd>⌘</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | Moves focus without changing the selection. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves to the first item. Without checkboxes, the first item is selected. With checkboxes, only focus moves. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves to the last item. Selection behavior is the same as <kbd>Home</kbd>. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Toggles the selection of the focused item. Not applied when the container itself has focus. |
| <kbd>Ctrl</kbd> + <kbd>A</kbd> | <kbd>⌘</kbd> + <kbd>A</kbd> | Selects all items. |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Home</kbd> | <kbd>⌘</kbd> + <kbd>⇧</kbd> + <kbd>Home</kbd> | Selects items from the first item to the current anchor item. |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>End</kbd> | <kbd>⌘</kbd> + <kbd>⇧</kbd> + <kbd>End</kbd> | Selects items from the current anchor item to the last item. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Native browser behavior. The component does not intercept it. |

Toolbar buttons are native `button` elements, so they use the native <kbd>Tab</kbd>, <kbd>Enter</kbd>, and <kbd>Space</kbd> behavior of the browser.

## Accessibility Features

- **Keyboard navigation:** Item focus moves with the keys listed above. The component calls the browser `focus()` method on the item and scrolls it into view (`scrollIntoView` with `block: nearest`).
- **Focus management:** Items use `tabindex="-1"` and receive real DOM focus. The component does not use `aria-activedescendant`. Pressing <kbd>Shift</kbd> + <kbd>Tab</kbd> on an item temporarily sets the container `tabindex` to `-1` and restores it to `0` so that focus leaves the list.
- **Screen readers:** The `listbox`, `option`, `aria-selected`, `aria-label`, and `aria-busy` attributes listed above are the information exposed by the component.
- **RTL:** When `EnableRtl` or the global RTL option is enabled, the component adds the `e-rtl` class to the container. No ARIA attribute changes.
- **Localization:** The `ListBox_AriaLabel`, `ListBox_FilterLabel`, `ListBox_MoveUp`, `ListBox_MoveDown`, `ListBox_MoveTo`, `ListBox_MoveFrom`, `ListBox_MoveAllTo`, `ListBox_MoveAllFrom`, `ListBox_SelectAllText`, `ListBox_UnSelectAllText`, `ListBox_NoRecordsTemplate`, and `ListBox_ActionFailureTemplate` keys are read from the localizer. English defaults are used when no value is found.
- **Selection and multi-selection:** `aria-selected` is rendered from the component's selected values for each render.
- **Filtering:** The filter input is a text input with an `aria-label`.
- **Drag and drop:** Drag and drop is pointer driven (see [Accessibility Notes](#accessibility-notes)).
- **High contrast:** The package includes a `fluent2-highcontrast` stylesheet for the ListBox.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Selection and checkbox mode

When `ShowCheckbox` is enabled, arrow keys and <kbd>Home</kbd>/<kbd>End</kbd> move focus only. Use <kbd>Space</kbd> to change the selection. The checkbox is a visual element inside the `li`; the state is exposed through `aria-selected` on the `li`.

### Select all

When `ShowCheckbox` and `ShowSelectAll` are enabled, a select-all row is rendered with a checkbox and a localized text (`Select All` or `Unselect All`). The row is a `div` without `role` or `tabindex` and responds to mouse click. Use <kbd>Ctrl</kbd> + <kbd>A</kbd> from the keyboard to select all items.

### Filtering

With `AllowFiltering` and a toolbar, a text input is rendered with `aria-label`, a clear button, and the placeholder from `FilterBarPlaceholder`. The input is read-only when the ListBox is read-only.

### Toolbar

Toolbar actions (`MoveUp`, `MoveDown`, `MoveTo`, `MoveFrom`, `MoveAllTo`, `MoveAllFrom`) are buttons with an `aria-label` and `title`. A button is disabled (`disabled` attribute) when its action cannot run, for example `Move Up` when the first item is selected.

### Group headers

Group header items use `role="presentation"` and do not receive `aria-selected` or `tabindex`.

### Templates and no records

Item templates replace the item content inside the `li`; the `li` attributes are unchanged. Provide readable text in templates. When no data is available, an item with `role="option"` shows the `NoRecordsTemplate`, the `ActionFailureTemplate`, or the localized default text.

## Accessibility Notes

- The `aria-multiselectable` attribute is not rendered on the ListBox container in the current implementation, even though multiple selection is the default selection mode.
- Disabled items (`EnableItems` with `enable` set to `false`) receive the `e-disabled` CSS class only. `aria-disabled` is not set on the item.
- `aria-busy` is set only for the first load. Later data updates are not announced through `aria-busy`.
- Drag and drop works with the mouse or touch. No keyboard alternative for drag and drop is implemented; use the toolbar buttons to move items.
- The select-all row can be activated only by pointer; use <kbd>Ctrl</kbd> + <kbd>A</kbd> from the keyboard.
- The clear button inside the filter input is rendered by the shared input component, and its attributes are not defined in the ListBox source.

## See also

- [Accessibility in Blazor ListBox](./accessibility)
- [Accessibility in Blazor components](../common/accessibility)
