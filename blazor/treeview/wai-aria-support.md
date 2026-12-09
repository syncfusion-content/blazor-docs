---
layout: post
title: WAI-ARIA Support in Blazor TreeView | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior implemented by the Blazor TreeView component.
platform: Blazor
control: TreeView
documentation: ug
---

# WAI-ARIA Support in Blazor TreeView

## Overview

The Blazor TreeView renders its root and nodes from Razor and uses a script for keyboard handling, focus, selection state and check box state. This page lists the roles, ARIA attributes and keys that the implementation sets, and the condition under which each is set.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root element | `role` | `tree` by default. A `role` entry in `HtmlAttributes` replaces it. |
| Root element | `aria-label` | Rendered as `treeview`. The value is fixed in the component and is not localized. |
| Root element | `aria-multiselectable` | Set by the script to `true` when `AllowMultiSelection` is enabled and `false` otherwise. It is set after the first render. |
| Root element | `aria-activedescendant` | Set by the script after a node receives focus. It points to the `<root id>_active` ID. It is removed and re-set each time focus moves. It is not present before the first focus change. |
| Root list (empty tree) | `role="tree"` | Rendered on the empty `ul` when the tree has no data to render. |
| Child list (`ul`) | `role="group"` | Rendered on lists created for the nodes, including child lists. |
| Node (`li`) | `role="treeitem"` | Rendered on every node. |
| Node (`li`) | `aria-level` | Rendered with the node level. The script updates it when a node is moved by drag and drop. |
| Node (`li`) | `aria-expanded` | Rendered as `true` or `false` only for nodes that have child data, `HasChildren` set, or child nodes. It is not rendered on leaf nodes. |
| Node (`li`) | `aria-selected` | Rendered as `true` or `false` from the selected state of the node. |
| Node (`li`) | `tabindex` | Not rendered on touch devices. Otherwise `-1`, except the first node when virtualization is enabled, which is `0`. The script sets `0` on the first node and moves `0` to the focused node. |
| Focused node (`li`) | `id` | The script sets the ID `<root id>_active` on the focused node and removes it from the previously focused node. |
| Check box wrapper | `role="checkbox"`, `aria-checked`, `aria-labelledby` | Set by the script when a node check state is toggled. They are not rendered on the first render. `aria-checked` is `true` or `false`. `mixed` is not set. `aria-labelledby` references the node text, which receives the ID `<node id>_text`. |

## Keyboard Interaction

Key handling is not active while a text box inside the TreeView, such as the node editor, has focus, except for <kbd>Enter</kbd> and <kbd>Esc</kbd> in the editor.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> | Moves focus to the previous or next visible node. |
| <kbd>→</kbd> | <kbd>→</kbd> | Expands the focused node. In RTL, collapses it. |
| <kbd>←</kbd> | <kbd>←</kbd> | Collapses the focused node. In RTL, expands it. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves focus to the first root node. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves focus to the last node. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Selects the focused node. With `AllowMultiSelection` and <kbd>Ctrl</kbd> held, unselects it if it is already selected. In the node editor, saves the text. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Toggles the check state when `ShowCheckBox` is enabled, otherwise selects the focused node. |
| <kbd>Shift</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>⇧</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | Extends the selection to the previous or next node. |
| <kbd>Ctrl</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>⌃</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | Moves focus to the previous or next node. |
| <kbd>Ctrl</kbd> + <kbd>A</kbd> | <kbd>⌃</kbd> + <kbd>A</kbd> | Selects all nodes when `AllowMultiSelection` is enabled. |
| <kbd>F2</kbd> | <kbd>F2</kbd> | Starts editing the focused node when `AllowEditing` is enabled and the node is not disabled. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | In the node editor, restores the previous text and returns focus to the node. |

N> The script also registers combinations of <kbd>Ctrl</kbd> and <kbd>Shift</kbd> with the arrow keys, <kbd>Home</kbd>, <kbd>End</kbd> and <kbd>Enter</kbd>, and <kbd>Shift</kbd> + <kbd>Space</kbd> and <kbd>Ctrl</kbd> + <kbd>Space</kbd>. They run the same navigation or selection action as the key without the modifier.

## Accessibility Features

### Keyboard navigation and focus management

- Focus uses a roving `tabindex`, so one node is in the page tab sequence.
- The focused node gets the `e-node-focus` class and the `_active` ID, which `aria-activedescendant` on the root points to.
- Key handling is ignored while an expand or collapse animation is running.
- After editing, focus returns to the edited node.

### Screen readers

Output depends on the roles and states above: `tree`, `treeitem`, `group`, `aria-level`, `aria-expanded`, `aria-selected` and, after toggling, `checkbox` with `aria-checked`. `aria-setsize` and `aria-posinset` are not rendered.

### RTL

`EnableRtl` (or the global RTL option) adds the `e-rtl` class, passes RTL to the node editor, and swaps the effect of the <kbd>→</kbd> and <kbd>←</kbd> keys.

### Selection and multi-selection

`aria-selected` is rendered per node and `aria-multiselectable` is set on the root. Multi-selection by keyboard uses <kbd>Shift</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> and <kbd>Ctrl</kbd> + <kbd>A</kbd>.

### Virtualization

With `EnableVirtualization`, the `e-virtualization` class is added, the first node gets `tabindex="0"` on render, and skeleton placeholders are rendered while nodes load. The skeleton placeholders have no ARIA attributes in the TreeView markup.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Check boxes

When `ShowCheckBox` is enabled, each node renders a check box. The check box role and `aria-checked` are added the first time its state is toggled by the user or by a key. <kbd>Space</kbd> toggles it. The indeterminate state is shown by the `e-stop` class only.

### Node editing

With `AllowEditing`, <kbd>F2</kbd> shows a text box in place of the node text. <kbd>Enter</kbd> ends the edit and saves the text. <kbd>Esc</kbd> restores the old text. The text box has no label or ARIA attribute set by the TreeView.

### Disabled nodes and TreeView

`Disabled` adds the `e-disabled` class on the root. A node disabled through its data adds the disabled class on the node. The component does not render `aria-disabled` on either.

### Drag and drop

`AllowDragAndDrop` is mouse and touch driven. There is no keyboard action for moving nodes. `aria-level` is updated after a drop.

### Node templates

`NodeTemplate` content is rendered inside the node. The component adds an `e-interaction` class on the root when a template is used. Roles and labels inside a template are not set by the component.

### Load on demand

While child nodes load, a spinner is shown in the expand icon area. The spinner has no role or live region set by the TreeView.

## Accessibility Notes

- The expand and collapse icons are mouse affordances. They have no role or `tabindex`. Use <kbd>→</kbd> and <kbd>←</kbd> from the keyboard.
- `aria-label="treeview"` is not localized. Override it through `HtmlAttributes` if the tree needs a specific name.
- The check box role, `aria-checked` and `aria-labelledby` are not present until a check state changes. Initially checked nodes are rendered as a check box frame with CSS classes only.
- `aria-activedescendant` and the `_active` ID are applied by script, not on the first render.
- `aria-multiselectable` is set by script after the first render.
- On touch devices nodes get no `tabindex` and the roving focus code is skipped.
- `aria-setsize`, `aria-posinset` and `aria-disabled` are not rendered.

## See also

* [Accessibility in Blazor TreeView](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
