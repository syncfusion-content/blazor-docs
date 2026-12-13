---
layout: post
title: Accessibility in Blazor Docking Layout | Syncfusion
description: Learn how Blazor Docking Layout supports accessibility with WAI-ARIA roles, keyboard navigation, focus management, screen readers, and right-to-left support.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Accessibility in Blazor Docking Layout

The Blazor Docking Layout component exposes its structure to assistive technologies and can be operated with the keyboard. Selecting, reordering, docking, closing, and auto-hiding panes and resizing splitter bars have keyboard alternatives to the pointer actions.

## Accessibility compliance

The following table rates how the component meets each accessibility criterion, using the legend below the table. Right-to-left support is complete, and the other criteria are partly met. See the note after the legend for the known keyboard limitation of floating panes.

| Accessibility Criteria | Compatibility |
| -- | -- |
| [WCAG 2.1 (AA) Support](https://www.w3.org/TR/WCAG21/) | <img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> |
| [Section 508 Support](https://www.section508.gov/) | <img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> |
| [Screen Reader Support](../common/accessibility#screen-reader-support) | <img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> |
| [Right-To-Left Support](../common/accessibility#right-to-left-support) | <img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes"> |
| [Keyboard Navigation Support](../common/accessibility#keyboard-navigation-support) | <img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> |

<style>
    .post .post-content img {
        display: inline-block;
        margin: 0.5em 0;
    }
</style>
<div><img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes"> - All features of the component meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> - Some features of the component do not meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/not-supported.png" alt="No"> - The component does not meet the requirement.</div>

N> Keyboard operation of floating panes is limited to the tab menu and the buttons of the floating header. Moving and resizing a floating pane with the keyboard is not available.

## WAI-ARIA

The component follows the [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/) for tabs, window splitters, menus, and toolbars. The following table lists the roles and attributes that the component renders.

| Element | Role | Attributes |
| --- | --- | --- |
| Layout root | `region` | `aria-label` from `AriaLabel`. |
| Group of the first document pane | `main` | `aria-label` set to the title of the active pane. |
| Other tab groups | `group` | `aria-label` set to the title of the active pane. |
| Tab strip | `tablist` | `aria-label` set to `Panel Tabs`. |
| Tab | `tab` | `aria-label` (pane title), `aria-selected`, `aria-controls`, and a roving `tabindex`. |
| Pane content | `tabpanel` | `aria-labelledby` pointing to the tab. |
| Splitter bar | `separator` | `aria-orientation`, `aria-valuemin`, `aria-valuemax`, `aria-valuenow`, `aria-label`, and `tabindex="0"`. |
| Collapse button of a splitter bar | `button` | `aria-label` and `aria-expanded`. |
| Auto-hide rail | `toolbar` | `aria-orientation` and `aria-label`. |
| Auto-hide rail tab | `button` | `aria-expanded`, `aria-controls`, and `aria-label` (pane title). |
| Auto-hide flyout | `region` | `aria-label` (pane title). |
| Floating panel | `dialog` | `aria-label` (pane title). |
| Tab menu | `menu` with `menuitem` items | Disabled items have `aria-disabled`. |
| Menu, overflow, pin, close, and maximize buttons | `button` | `aria-label` that includes the pane title, such as `Close Explorer`. `aria-haspopup="menu"` on buttons that open a menu. |
| Live region | `status` | `aria-live="polite"` and `aria-atomic="true"`. |

Pane icons and the glyphs inside buttons have `aria-hidden="true"`, so the pane `Title` is the accessible name.

### AriaLabel

The `AriaLabel` property sets the accessible name of the layout. The default value is `Workspace Docking Layout`. Set a specific name when a page has more than one layout, so that assistive technologies can tell the layouts apart.

```cshtml
@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="a11y-dock" AriaLabel="Project workspace" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```


N> Give every pane a meaningful `Title`. When you use a `HeaderTemplate`, the accessible name of the tab still comes from the `Title`.

## Keyboard interaction

Every pointer action of the Blazor Docking Layout has a keyboard alternative. The shortcuts are grouped by the part of the layout that has focus: tabs, the keyboard move mode, splitter bars, and the auto-hide rail with its flyout and menus. On a Mac, <kbd>⌃</kbd> is Control, <kbd>⇧</kbd> is Shift, and <kbd>⌥</kbd> is Option.

### Tabs

The tab strip of each group is a single stop in the <kbd>Tab</kbd> sequence. These shortcuts move between tabs, reorder them, close them, and open the tab menu while a tab has focus.

| Windows | Mac | Actions |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus between the active tab of each group, the buttons, and the splitter bars. Inactive tabs are not in the tab sequence. |
| <kbd>←</kbd> / <kbd>→</kbd> | <kbd>←</kbd> / <kbd>→</kbd> | Moves focus to the previous or next tab of the group and activates it. The tabs wrap around. The keys follow the reading direction in right-to-left layouts. |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | <kbd>⌃</kbd> + <kbd>⇧</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | Moves the focused tab one position within its group. Has no effect when `AllowReorder` is `false`. |
| <kbd>Delete</kbd> or <kbd>Ctrl</kbd> + <kbd>W</kbd> or <kbd>Ctrl</kbd> + <kbd>F4</kbd> | <kbd>Delete</kbd> or <kbd>⌃</kbd> + <kbd>W</kbd> or <kbd>⌃</kbd> + <kbd>F4</kbd> | Closes the focused pane. The `OnPaneClose` event is still triggered and can cancel it. |
| <kbd>Context Menu</kbd> or <kbd>Shift</kbd> + <kbd>F10</kbd> | <kbd>Context Menu</kbd> or <kbd>⇧</kbd> + <kbd>F10</kbd> | Opens the tab menu of the focused tab. |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> | <kbd>⌥</kbd> + <kbd>⇧</kbd> + <kbd>M</kbd> | Starts the keyboard move mode for the focused tab. Not available for a locked pane. |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | <kbd>⌥</kbd> + <kbd>⇧</kbd> + <kbd>O</kbd> | Opens a menu with all tabs of the layout, so that a pane can be activated quickly. |

### Keyboard move mode

Move mode is the keyboard alternative to drag and drop. The same `OnDrop` and `PaneDocked` events are triggered, and the same drop restrictions apply.

| Key | Action |
| --- | --- |
| <kbd>←</kbd> / <kbd>→</kbd> | Selects the previous or next target pane. |
| <kbd>↑</kbd> / <kbd>↓</kbd> | Selects the drop zone: `Center`, `Top`, `Bottom`, `Left`, or `Right`. Zones that are not allowed are skipped. |
| <kbd>Enter</kbd> | Drops the pane at the selected target and zone. |
| <kbd>Escape</kbd> | Cancels the move. |

A preview rectangle shows the selected drop zone, and the live region announces each target.

### Splitter bars

Each splitter bar between two docked panes is focusable, so that the panes can be resized without a pointing device. The shortcuts apply while a bar has focus.

| Windows | Mac | Actions |
| --- | --- | --- |
| <kbd>←</kbd> / <kbd>→</kbd> | <kbd>←</kbd> / <kbd>→</kbd> | On a vertical splitter bar (panes side by side), moves the bar by 10 px. |
| <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> | On a horizontal splitter bar (panes stacked), moves the bar by 10 px. |
| <kbd>Shift</kbd> + arrow key | <kbd>⇧</kbd> + arrow key | Moves the bar by 50 px. |
| <kbd>Home</kbd> / <kbd>End</kbd> | <kbd>Home</kbd> / <kbd>End</kbd> | Moves the bar to either extreme, within the size constraints of the panes. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Collapses the first pane to its minimum size, and restores it on the next press. |

Bars respect `MinSize` and `MaxSize`. The size is committed shortly after the last key press, and the live region announces the new size.

### Auto-hide rail, flyout, and menus

These shortcuts move focus along the tabs of an auto-hide rail, open and close the flyout of an auto-hidden pane, and operate the menus of the layout, such as the tab menu and the tab list menu.

| Windows | Mac | Actions |
| --- | --- | --- |
| <kbd>←</kbd> / <kbd>→</kbd> or <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>←</kbd> / <kbd>→</kbd> or <kbd>↑</kbd> / <kbd>↓</kbd> | Moves focus between the tabs of an auto-hide rail. Left and right keys are used for a horizontal rail, and up and down keys for a vertical rail. |
| <kbd>Home</kbd> / <kbd>End</kbd> | <kbd>Home</kbd> / <kbd>End</kbd> | Moves focus to the first or last tab of the rail. |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Enter</kbd> or <kbd>Space</kbd> | Opens the flyout of the focused rail tab. |
| <kbd>Escape</kbd> | <kbd>Escape</kbd> | Closes an open flyout. While a drag or a move is active, it cancels it instead. |
| <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>↑</kbd> / <kbd>↓</kbd> | In a menu, moves focus between the items. The items wrap around. |
| <kbd>Home</kbd> / <kbd>End</kbd> | <kbd>Home</kbd> / <kbd>End</kbd> | In a menu, moves focus to the first or last item. |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Enter</kbd> or <kbd>Space</kbd> | In a menu, runs the focused item. |
| <kbd>Escape</kbd> | <kbd>Escape</kbd> | In a menu, closes the menu and returns focus to the element that opened it. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | In a menu, closes the menu. |

N> Alt + Shift shortcuts can clash with the shortcuts of the operating system or of a screen reader, for example input language switching. In that case, use the tab menu (<kbd>Shift</kbd> + <kbd>F10</kbd>) to dock, float, or auto-hide a pane.

## Focus management

The layout moves focus for you when panes change, so that keyboard and screen reader users do not lose their place after a pane is docked, closed, or opened. It also never traps focus. The following rules apply:

* The tab strip uses a roving `tabindex`. Only the active tab is in the <kbd>Tab</kbd> sequence, and the arrow keys move between the tabs.
* When a pane is activated, reopened, or docked from code or from the keyboard, focus moves to the tab of that pane, so the user does not lose their place.
* When an auto-hide flyout opens, it can be focused. Focus that leaves the flyout closes it, and <kbd>Escape</kbd> closes it.
* Menus move focus to the first enabled item when they open. When a menu is closed with <kbd>Escape</kbd>, focus returns to the element that opened it.
* Splitter bars are focusable, and the collapse buttons of a bar are shown while the bar has focus.
* Focused elements show a visible focus outline in all themes.
* No keyboard trap exists. Move mode and menus always exit with <kbd>Escape</kbd>.

## Screen readers

The component announces the result of important actions in a polite live region. The messages include:

* `Explorer docked.`, `Explorer docked Left relative to Editor.`
* `Explorer closed.`, `Explorer opened.`
* `Explorer floating.`, `Explorer maximized.`, `Explorer restored.`
* `Explorer auto-hidden.`, `Explorer pinned.`, `Explorer flyout opened.`
* `Explorer added.`, `Explorer removed.`
* `Layout loaded.`, `Layout reset.`, `The layout could not be loaded.`
* The new size of a splitter bar after a keyboard resize, and each target while in move mode.

The announcements use the pane `Title`, so use short, unique titles. Test your own pane content with the screen readers that your users use, because the content of a pane is under the control of your application.

## Right-to-left

The layout follows the `EnableRtl` option of the Syncfusion Blazor service. In right-to-left layouts, the arrow keys follow the reading direction for tabs, rails, splitter bars, and move mode. See [Right-to-left](./style#right-to-left).

## Responsive behavior

The layout fills its container and re-measures when the container size changes. See [Resizing](./resizing#responsive-behavior).

## See also

* [Accessibility in Blazor components](../common/accessibility)
* [Events in Blazor Docking Layout](./events)
