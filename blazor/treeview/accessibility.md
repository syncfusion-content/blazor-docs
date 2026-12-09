---
layout: post
title: Accessibility in Blazor TreeView | Syncfusion
description: Build accessible Blazor TreeView with WAI-ARIA roles, keyboard navigation, and screen reader support.
platform: Blazor
control: TreeView
documentation: ug
---

# Accessibility in Blazor TreeView

The [Blazor TreeView](https://www.syncfusion.com/blazor-components/blazor-treeview) component has been designed keeping in mind the [WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/) specifications, and applies WAI-ARIA roles, states, and properties along with `keyboard support`. This component is characterized by complete keyboard interaction support and ARIA accessibility support that makes it easy for people who use assistive technologies (AT) and those who completely rely on keyboard navigation.

The Blazor TreeView component aligns with established accessibility guidelines and standards, including [ADA](https://www.ada.gov/), [Section 508](https://www.section508.gov/), and [WCAG 2.2](https://www.w3.org/TR/WCAG22/) standards. It implements [WCAG roles](https://www.w3.org/TR/wai-aria/#roles) to achieve high accessibility compliance.

The accessibility compliance for the Blazor TreeView component is outlined below.

| Accessibility Criteria | Compatibility |
| -- | -- |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) Support | AA |
| [Section 508](https://www.section508.gov/) Support | <img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes"> |
| Screen Reader Support | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| Right-To-Left Support | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| Color Contrast | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| Mobile Device Support | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| Keyboard Navigation Support | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| [Axe-core](https://www.nuget.org/packages/Deque.AxeCore.Playwright) Accessibility Validation | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |

<style>
    .post .post-content img {
        display: inline-block;
        margin: 0.5em 0;
    }
</style>

<div><img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> - All features of the component meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial"> - Some features of the component do not meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/landing-page/no.png" alt="No"> - The component does not meet the requirement.</div>

## WAI-ARIA Attributes

The Blazor TreeView component implements the [WAI-ARIA Tree View pattern](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/) to ensure comprehensive accessibility. The following ARIA attributes are used within the Blazor TreeView's structure:

| **Element** | **Attribute** | **Purpose** |
| --- | --- | --- |
| Root container | `role="tree"` | Identifies the TreeView as a tree. The role can be overridden through `HtmlAttributes`. |
| Root container | `aria-label` | Provides the accessible name. The default value is `treeview`. It can be overridden through `HtmlAttributes`. |
| Root container | `aria-multiselectable` | Set to `true` when multiple selection is enabled and to `false` otherwise. |
| Root container | `aria-activedescendant` | References the node that currently has keyboard focus. |
| Node list (`ul`) | `role="group"` | Wraps the child nodes of a parent node. |
| Node (`li`) | `role="treeitem"` | Identifies each node as a tree item. |
| Node (`li`) | `aria-level` | Indicates the level of the node. It is updated when a node is moved by drag and drop. |
| Node (`li`) | `aria-expanded` | Set to `true` or `false` on nodes that can have children. It is not rendered on leaf nodes. |
| Node (`li`) | `aria-selected` | Indicates whether the node is selected. |
| Node (`li`) | `tabindex` | Uses roving focus: the focused node has `tabindex="0"` and the other nodes have `tabindex="-1"`. |
| Check box wrapper | `role="checkbox"` | Applied by the component script when a node's check state is toggled. It is not rendered on the initial render. |
| Check box wrapper | `aria-checked` | Set to `true` or `false` when the check state is toggled. The `mixed` value is not set. |
| Check box wrapper | `aria-labelledby` | References the node text so that the check box is announced with the node's name. |

N> `aria-setsize`, `aria-posinset` and `aria-describedby` are not rendered by the TreeView.

## Keyboard Interaction

The Blazor TreeView component adheres to the [WAI-ARIA keyboard interaction guidelines](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/#keyboardinteraction), providing robust keyboard navigation. This enables efficient use for individuals who rely on assistive technologies or prefer keyboard-only interaction. The component supports the following keyboard shortcuts:

| Windows | Mac | Description |
|------|----|-----|
| <kbd>↑</kbd> | <kbd>↑</kbd> | Goes to the previous node. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Goes to the next node. |
| <kbd>→</kbd> | <kbd>→</kbd> | Expands the current node. In RTL mode, collapses it. |
| <kbd>←</kbd> | <kbd>←</kbd> | Collapses the current node. In RTL mode, expands it. |
| <kbd>Home</kbd> | <kbd>fn</kbd>+<kbd>←</kbd> | Goes to the first node. |
| <kbd>End</kbd> | <kbd>fn</kbd>+<kbd>→</kbd> | Goes to the last node. |
| <kbd>F2</kbd> | <kbd>F2</kbd> | Edits the focused node. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Focuses out the edit state without saving the edited text. |
| <kbd>Enter</kbd> |<kbd>return</kbd> | Selects the focused node/saves the edited text. |
| <kbd>Space</kbd> | <kbd>space</kbd> | Checks the current node when check boxes are shown; otherwise selects it. |
| <kbd>Shift</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | <kbd>⇧</kbd> + <kbd>↑</kbd> or <kbd>↓</kbd> | Extends the selection to the previous or next node. |
| <kbd>Ctrl</kbd> + <kbd>A</kbd> | <kbd>⌘</kbd> + <kbd>A</kbd> | Selects all nodes. |

## Ensuring Accessibility

The accessibility levels of the Blazor TreeView component are verified through regular automated testing using the [axe-core](https://www.nuget.org/packages/Deque.AxeCore.Playwright) software tool.

The accessibility compliance of the Blazor TreeView component is shown in the following sample. Open the [sample](https://blazor.syncfusion.com/accessibility/treeview) in a new window to evaluate the accessibility of the Blazor TreeView with accessibility tools.

## See Also

* [Accessibility in Blazor components](https://blazor.syncfusion.com/documentation/common/accessibility)