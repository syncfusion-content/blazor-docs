---
layout: post
title: WAI-ARIA Support in Blazor Dropdown Tree | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior implemented by the Blazor Dropdown Tree component.
platform: Blazor
control: Dropdown Tree
documentation: ug
---

# WAI-ARIA Support in Blazor Dropdown Tree

## Overview

The Blazor Dropdown Tree renders a read-only input with a popup that contains a Blazor TreeView. The input markup comes from Razor and the shared input component. A script handles popup focus and keys. Node-level roles and keys come from the inner TreeView. This page lists what the implementation sets, and the condition for each.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Input | `role="combobox"` | Rendered on the read-only input. |
| Input | `aria-haspopup="tree"` | Rendered on the input. |
| Input | `aria-expanded` | Rendered as `false`. The script sets it to `true` when the popup opens and to `false` when it closes. |
| Input | `aria-controls` | References the popup ID `<id>_options_<unique id>`. |
| Input | `aria-disabled` | The script sets `false` on initialization and `true` when `Disabled` is set. |
| Input container | `tabindex="0"` | Rendered on the container. The container, not the input, receives keyboard focus. The input has `tabindex="-1"`. |
| Input container | `aria-disabled="true"` | Rendered only when `Disabled` is `true`. |
| Input container | `aria-describedby`, `aria-activedescendant` | Set only after a user selects a node in single selection mode without check boxes. `aria-describedby` is the component ID. `aria-activedescendant` is the ID of the selected node. They are not set on first render. |
| Popup | `role="region"` | Rendered on the popup element when the popup is created. |
| Filter text box | `aria-label` | Rendered when `AllowFiltering` is enabled. It uses `FilterBarPlaceholder`, or the fixed English text `Filter items` when the placeholder is empty. |
| Select All row | `tabindex="0"` | Rendered when `ShowCheckBox` and `ShowSelectAll` are enabled and the tree has data. The label is `Select All` or `Unselect All` from localization. |
| Tree in popup | TreeView roles and attributes | `tree`, `group`, `treeitem`, `aria-level`, `aria-expanded`, `aria-selected`, `aria-multiselectable`. See [WAI-ARIA Support in Blazor TreeView](../treeview/wai-aria-support). |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| **Input** | | |
| <kbd>Alt</kbd> + <kbd>↓</kbd> | <kbd>⌥</kbd> + <kbd>↓</kbd> | Opens the popup. |
| <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves focus to the Select All row when `ShowCheckBox` and `ShowSelectAll` are enabled. |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>⇧</kbd> + <kbd>Tab</kbd> | Closes the popup if it is open and moves focus out of the component. |
| **Filter box** | | |
| <kbd>Esc</kbd> or <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>Esc</kbd> or <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup and returns focus to the input container. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the Select All row if shown, otherwise to the first tree node. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Returns focus to the input container. |
| **Select All row** | | |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Checks or unchecks all nodes. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves focus to the first tree node. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the filter box if filtering is enabled, otherwise to the input container. |
| **Tree nodes** | | |
| <kbd>Esc</kbd> or <kbd>Alt</kbd> + <kbd>↑</kbd> | <kbd>Esc</kbd> or <kbd>⌥</kbd> + <kbd>↑</kbd> | Closes the popup and returns focus to the input container. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Closes the popup. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus to the Select All row, the filter box or the input container, in that order of availability. |
| <kbd>↑</kbd> / <kbd>↓</kbd> / <kbd>→</kbd> / <kbd>←</kbd> / <kbd>Home</kbd> / <kbd>End</kbd> / <kbd>Space</kbd> | Same | Handled by the TreeView. See the [TreeView keyboard interaction](../treeview/wai-aria-support#keyboard-interaction). |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Handled by the TreeView. With `ShowCheckBox`, also checks the focused node. It does not uncheck a checked node. |

## Accessibility Features

### Keyboard navigation and focus management

- When the popup opens, focus moves to the filter box if `AllowFiltering` is enabled. Otherwise, if there is no Select All row, focus moves to the first node. If the Select All row is shown and there is no filter box, the script does not move focus on open; use <kbd>↓</kbd> from the input.
- When the popup closes while the component has focus, focus returns to the input container.
- The popup is appended to `body` (or the configured target), so the popup is outside the component in DOM order.

### Screen readers

Output depends on the roles and states above. The combobox role and its state attributes are on the input, while focus is on the container. See the notes below.

### RTL

The global RTL option adds the `e-rtl` class to the input and the popup. The component has no `EnableRtl` parameter of its own.

### Localization

The Select All labels use `DropDownTree_SelectAll` and `DropDownTree_UnSelectAll`. The empty and error messages use `DropDownTree_NoRecords` and `DropDownTree_RequestFailed`.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Selection and multi-selection

In single selection mode, selecting a node updates the input text and closes the popup. With `AllowMultiSelection` or `ShowCheckBox`, selected values are shown as chips and the popup stays open. Selection state is exposed by `aria-selected` on nodes inside the TreeView.

### Clear button and chips

The clear button is rendered by the shared input component, so its attributes are not described here. The chip close icon is described in the notes below.

### Check boxes and Select All

With `ShowCheckBox`, the nodes show check boxes (see the TreeView page for their attribute behavior). The Select All row is a focusable `div` with a check box and a text label.

### Filtering

With `AllowFiltering`, a text box is rendered at the top of the popup with a clear button from the text box component. Typing filters the nodes and expands the tree.

### No data and errors

When there are no records or the request fails, a `div` with the localized message (or your `NoRecordsTemplate` or `ActionFailureTemplate`) is rendered in the popup. It has no role or live region.

### Disabled state

`Disabled` sets `aria-disabled="true"` on the container and the input. The component also passes `Enabled=false` to the shared input component. The markup that component produces is outside this component's source and is not described here.

### Templates

`ItemTemplate`, `ValueTemplate`, `HeaderTemplate`, `FooterTemplate` and `SelectedItemTemplate` render your content. Roles and labels inside them are not set by the component.

## Accessibility Notes

- `role="combobox"`, `aria-expanded`, `aria-controls` and `aria-haspopup` are on the input, but focus is on the container. Screen readers may not announce the combobox state for the focused container.
- `aria-activedescendant` is set on the container only after a user selects a node in single selection mode, and it is not updated while the user moves through the tree.
- The chip close icon is closed with a mouse `mousedown` handler only. It has no role, `tabindex` or key handling.
- <kbd>Enter</kbd>, <kbd>Space</kbd> and <kbd>↓</kbd> on the input do not open the popup. Use <kbd>Alt</kbd> + <kbd>↓</kbd> or the mouse.
- `aria-invalid` is not set by the component.
- The `Filter items` fallback label is not localized.
- `aria-selected` is provided by the inner TreeView, not by the Dropdown Tree element.

## See also

* [Accessibility in Blazor Dropdown Tree](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
