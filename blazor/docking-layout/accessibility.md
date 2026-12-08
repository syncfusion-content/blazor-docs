---
layout: post
title: Accessibility in Blazor Docking Layout | Syncfusion
description: Learn how Blazor Docking Layout supports accessibility with WAI-ARIA roles, keyboard navigation, and right-to-left support.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Accessibility in Blazor Docking Layout

The Blazor Docking Layout component exposes its structure to assistive technologies and can be operated with the keyboard.

| Accessibility Criteria | Compatibility |
| -- | -- |
| [Right-To-Left Support](../common/accessibility#right-to-left-support) | <img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes"> |
| [Keyboard Navigation Support](../common/accessibility#keyboard-navigation-support) | <img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes"> |

<style>
    .post .post-content img {
        display: inline-block;
        margin: 0.5em 0;
    }
</style>
<div><img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes"> - All features of the component meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> - Some features of the component do not meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/not-supported.png" alt="No"> - The component does not meet the requirement.</div>

## WAI-ARIA

The layout root has the `region` role. Use the `AriaLabel` property to set its accessible name. The default value is `Workspace Docking Layout`. Set a specific name when a page has more than one layout.

Tab strips use the `tablist`, `tab`, and `tabpanel` roles, and splitter bars use the `separator` role. The group of the first document pane uses the `main` role. Pane icons are hidden from assistive technologies, so the pane `Title` is the accessible name. The close and pin buttons have labels that include the pane title.

```cshtml

@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="a11y-dock" AriaLabel="Project workspace" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

```

## Keyboard interaction

The following key shortcuts can be used to operate the Blazor Docking Layout without a pointing device:

| Windows | Mac | Actions |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus between the tabs, buttons, and splitter bars of the layout. |
| <kbd>←</kbd> / <kbd>→</kbd> | <kbd>←</kbd> / <kbd>→</kbd> | Moves focus between the tabs of a horizontal tab strip. |
| <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> | Moves focus between the tabs of a vertical tab strip. |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | <kbd>⌃</kbd> + <kbd>⇧</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | Moves the focused tab one position within its group. Available when `AllowReorder` is `true`. |
| <kbd>Delete</kbd> | <kbd>Delete</kbd> | Closes the focused pane when `AllowClose` is `true`. |
| <kbd>Context Menu</kbd> or <kbd>Shift</kbd> + <kbd>F10</kbd> | <kbd>Context Menu</kbd> or <kbd>⇧</kbd> + <kbd>F10</kbd> | Opens the menu of the focused tab. |
| <kbd>←</kbd> / <kbd>→</kbd> / <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>←</kbd> / <kbd>→</kbd> / <kbd>↑</kbd> / <kbd>↓</kbd> | On a focused splitter bar, moves the bar by 10 px. Press <kbd>Shift</kbd> with an arrow key to move it by 50 px. |
| <kbd>Home</kbd> / <kbd>End</kbd> | <kbd>Home</kbd> / <kbd>End</kbd> | On a focused splitter bar, moves the bar to its extremes. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | On a focused splitter bar, collapses the first pane to its minimum size and restores it on the next press. |
| <kbd>Escape</kbd> | <kbd>Escape</kbd> | Closes an open auto-hide flyout or cancels a drag. |

In the tab menu, use <kbd>↑</kbd> / <kbd>↓</kbd> to move between items, <kbd>Home</kbd> / <kbd>End</kbd> to jump to the first or last item, <kbd>Enter</kbd> or <kbd>Space</kbd> to run the focused item, and <kbd>Escape</kbd> to close the menu.

When the layout is right-to-left, the arrow keys follow the reading direction.

## Right-to-left

The layout follows the `EnableRtl` option of the Syncfusion Blazor service. See [Right-to-left](./style#right-to-left).

## Responsive behavior

The layout fills its container and re-measures when the container size changes. See [Resizing](./resizing#responsive-behavior).

## See also

* [Accessibility in Blazor components](../common/accessibility)
