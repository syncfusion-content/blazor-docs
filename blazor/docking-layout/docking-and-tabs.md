---
layout: post
title: Docking, Tabs, and Drag and Drop in Blazor Docking Layout | Syncfusion
description: Learn about layout modes, dock positions, tab groups, tab strip options, and drag and drop in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Docking, Tabs, and Drag and Drop in Blazor Docking Layout

Users rearrange the layout by dragging a pane tab and dropping it on another pane. A pane can be placed next to another pane or grouped with it as a tab. The same operations are available from code.

## Layout modes

The `LayoutMode` property decides how strictly the layout protects its structure. Use `Classic` for an application that has a main working area, such as an editor, surrounded by tool panes. Use `Free` when all panes are equal and users may arrange them in any way.

| `DockingLayoutMode` | Behavior |
| --- | --- |
| `Classic` | Keeps a central document area. Drop zones that would break this rule are disabled (greyed out), and the last document pane cannot be closed or floated. This is the default value. |
| `Free` | Does not restrict where panes are docked. |

Mark the panes that form the central area with `IsDocument="true"`. See [Panes](./panes#document-panes-and-tool-panes).

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="free-dock" LayoutMode="DockingLayoutMode.Free" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="Pane A"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="Pane B"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```

## Dock positions

A pane is always docked relative to a target pane, and the `DockPosition` enumeration says on which side. The drop guide, `DockPaneAsync`, `MovePaneAsync`, and `AddPaneAsync` all use the same values.

| `DockPosition` | Result |
| --- | --- |
| `Center` | Adds the pane as a tab in the target group. |
| `Top`, `Bottom` | Splits the target and places the pane above or below it. |
| `Left`, `Right` | Splits the target and places the pane before or after it. These are the left and right sides, and they are reversed in right-to-left layouts. |

## Drag and drop

Users move a pane by dragging its tab onto another pane. While the tab is dragged, a drop guide appears over the pane under the pointer and shows where the pane can be placed:

* The center of the guide groups the dragged pane with the pane under the pointer as a tab.
* An arrow tile splits the pane under the pointer.
* The four outer tiles dock the pane along a whole edge of the layout. For these drops, the `TargetId` in the event arguments is empty.

Press <kbd>Escape</kbd> while dragging to cancel the drag.

### Drop indicators

The layout previews the result of a drop before the pointer is released, so the user can see the change without committing to it. While a pane is dragged, the following indicators are shown:

* A highlighted preview rectangle covers the area that the dragged pane will take after the drop.
* The active tile of the drop guide is highlighted. A tile that is not allowed for the dragged pane is disabled, for example the center tile of a document group for a tool pane in `Classic` mode.
* A line between tabs shows the new tab position when a tab is reordered inside its group.

A drop outside any zone, or a drop after <kbd>Escape</kbd>, leaves the layout unchanged, and `OnDragStop` reports `IsCanceled`.

### Drag with the keyboard

Press <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> on a focused tab to start the keyboard move mode. Use the left and right arrow keys to select the target pane, the up and down arrow keys to select the zone, <kbd>Enter</kbd> to drop, and <kbd>Escape</kbd> to cancel. See [Accessibility](./accessibility#keyboard-move-mode).

The drop guide is shown by default. Set `EnableDockNavigator` to `false` to hide it. The drop preview is still shown in that case.

### Restrict dragging and dropping

Use the following pane settings to control what the user can drag. The settings restrict the user only, and the events in the next section can restrict a drop in more detail.

* Set `AllowDock="false"` on a pane to prevent it from being dragged. `DockPaneAsync` then returns `false` for that pane.
* Set `IsLocked="true"` to block the user from dragging or closing the pane.
* Set `AllowDock="false"` on a pane that must stay where it is, and handle `OnDrop` to allow or reject specific targets.

### Cancel a drag or a drop

Use the `OnDragStart` event to stop a drag and the `OnDrop` event to stop a drop. Set `Cancel` to `true` in the event arguments. `OnDragStart` runs when the drag begins and identifies the pane in `PaneId`, so use it to keep specific panes in place. `OnDrop` runs when the pointer is released and also has the `TargetId` and `Position`, so use it to refuse specific targets or positions.

```cshtml
@using Syncfusion.Blazor.Layouts

<div style="height:420px;">
    <SfDockingLayout ID="dnd-dock"
                     OnDragStart="OnDragStartHandler"
                     OnDrop="OnDropHandler"
                     PaneDocked="@(args => Log($"Docked {args.PaneId} -> {args.TargetId} ({args.Position})"))">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px" MinSize="120px">
                <ul><li>Program.cs</li><li>App.razor</li></ul>
            </DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true" AllowClose="false">
                <p>Drop panes here.</p>
            </DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output" Size="260px" MinSize="150px">
                <pre>Build succeeded.</pre>
            </DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private void OnDragStartHandler(PaneDragStartEventArgs args)
    {
        // Set args.Cancel = true to stop the drag.
    }

    private void OnDropHandler(PaneDropEventArgs args)
    {
        // Block tabbing a pane into the Editor group.
        args.Cancel = args.TargetId == "editor" && args.Position == DockPosition.Center;
    }

    private void Log(string message) { /* write to your log */ }
}
```

During a drag, `TargetId` is the active pane of the group under the pointer. If a handler needs asynchronous work, the layout waits for the time set in `CancelableEventTimeout` (250 ms by default). If the time runs out, the action continues, a late `Cancel` is ignored, and `OnCancelableEventTimeout` is triggered.

## Dock from code

The layout can be rearranged from your application without user interaction. The following methods take the `Id` of a pane and, where needed, a target pane and a `DockPosition`:

* `DockPaneAsync(id, targetId, position)` docks a pane relative to a target pane. Without a target, it re-docks a floating pane.
* `MovePaneAsync(id, targetId, position)` moves a pane to a new position relative to a target.

* `ReorderTabAsync(id, index)` changes the tab position of a pane inside its group.
* `AddPaneAsync(pane, targetId, position)` adds a new pane at a target. See [Dynamic Panes](./dynamic-panes).

`DockPaneAsync` and `MovePaneAsync` return `true` when the layout changed, and `false` when an ID is unknown, the pane is not dockable, or an event handler canceled the operation. The same `OnDrop` and `PaneDocked` events are triggered as for a user drag.

## Tab groups

Panes that are docked at the center of each other share one tab group. Declare a tab group in markup with `DockingLayoutTabGroup`.

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="tabs-dock" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutTabGroup Id="tools" Size="260px" ActivePaneId="output">
            <DockingLayoutPane Id="output" Title="Output"><p>Output</p></DockingLayoutPane>
            <DockingLayoutPane Id="problems" Title="Problems"><p>Problems</p></DockingLayoutPane>
        </DockingLayoutTabGroup>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```
![Blazor Docking Layout with Tab Group](./images/tabgroup.webp)

| Property | Description |
| --- | --- |
| `Id` | The group identifier. It is the target for `AddPaneAsync`. |
| `ActivePaneId` | The pane that is active initially. It must name a pane in the group. |
| `AllowReorder` | Allows reordering tabs by dragging them or with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>←</kbd>/<kbd>→</kbd>. The default value is `true`. |
| `Size` | The size of the group inside its parent split. The default value is `auto`. |
| `ChildContent` | The `DockingLayoutPane` components of the group. |

Use `ActivatePaneAsync` to activate a tab from code and `ReorderTabAsync(id, index)` to change the tab order. The `ActivePaneChanged` event is triggered when another pane becomes active.

N> `AllowReorder` limits the user only. `ReorderTabAsync` still reorders the tabs.

## Tab strip position and overflow

Set `TabStripPosition` to place the tab strip at the `Top` (default), `Bottom`, `Start`, or `End` of a group. `Start` and `End` follow the reading direction, so `Start` is the left side in left-to-right layouts and the right side in right-to-left layouts.

Set `TabOverflow` to decide what happens when tabs do not fit:

| `TabOverflow` | Behavior |
| --- | --- |
| `Scroll` | The tab strip scrolls. This is the default value. |
| `Menu` | Tabs that do not fit are listed in a menu. |
| `Wrap` | Tabs wrap onto additional lines. |

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="free-layout" Height="300px" Width="100%"
                     LayoutMode="DockingLayoutMode.Free"
                     TabStripPosition="TabStripPosition.Bottom"
                     TabOverflow="TabOverflow.Menu">
        <DockingLayoutPanes Orientation="Orientation.Horizontal">
            <DockingLayoutTabGroup Id="group-a">
                <DockingLayoutPane Id="source" Title="Source Control"><ChildContent>Source control content</ChildContent></DockingLayoutPane>
                <DockingLayoutPane Id="debug" Title="Run and Debug"><ChildContent>Debug content</ChildContent></DockingLayoutPane>
            </DockingLayoutTabGroup>
            <DockingLayoutPane Id="editor" Title="Editor"><ChildContent>Editor content</ChildContent></DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output"><ChildContent>Output content</ChildContent></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
```
![Blazor Docking Layout with Tab Strip Position](./images/tab-strip-position.webp)

## Tab menu

Right-click a tab, or press the <kbd>Context Menu</kbd> key or <kbd>Shift</kbd> + <kbd>F10</kbd> on a focused tab, to open the tab menu. It offers **Float**, **Dock As Tabbed Document**, **Dock**, **Auto Hide**, and **Close**. Items that are not allowed for the pane are disabled.

## See also

* [Floating Panes](./floating-panes)
* [Auto-Hide](./auto-hide)
* [Events in Blazor Docking Layout](./events)
