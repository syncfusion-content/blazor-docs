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

The `LayoutMode` property decides how strictly the layout protects its structure.

| `DockingMode` | Behavior |
| --- | --- |
| `Classic` | Keeps a central document area. Drop zones that would break this rule are disabled (greyed out), and the last document pane cannot be closed or floated. This is the default value. |
| `Free` | Does not restrict where panes are docked. |

Mark the panes that form the central area with `IsDocument="true"`. See [Panes](./panes#document-panes).

```cshtml

<SfDockingLayout ID="free-dock" LayoutMode="DockingMode.Free" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

```

## Dock positions

Docking a pane relative to a target uses the `DockPosition` enumeration.

| `DockPosition` | Result |
| --- | --- |
| `Center` | Adds the pane as a tab in the target group. |
| `Top`, `Bottom`, `Left`, `Right` | Splits the target and places the pane on that side. |

## Drag and drop

Drag a tab onto another pane. A drop guide shows the possible drop zones:

* The center of the guide groups the dragged pane with the pane under the pointer as a tab.
* An arrow tile splits the pane under the pointer.
* The four outer tiles dock the pane along a whole edge of the layout. For these drops, the `TargetId` in the event arguments is empty.

Press <kbd>Escape</kbd> while dragging to cancel the drag.

The drop guide is shown by default. Set `EnableDockNavigator` to `false` to hide it. The drop preview is still shown in that case.

### Restrict dragging and dropping

* Set `AllowDock="false"` on a pane to prevent it from being dragged. `DockPaneAsync` then returns `false` for that pane.
* Set `IsLocked="true"` to block the user from dragging or closing the pane.
* Set `AllowedDropTargets` on a pane or group to a list of target IDs. The pane can only be dropped on those targets. The check runs in the browser, so no server round trip occurs during a drag.

### Cancel a drag or a drop

Use the `OnDragStart` event to stop a drag and the `OnDrop` event to stop a drop. Set `Cancel` to `true` in the event arguments.

```cshtml

@using Syncfusion.Blazor.Layouts

<div style="height:420px;">
    <SfDockingLayout ID="dnd-dock"
                     OnDragStart="OnDragStartHandler"
                     OnDrop="OnDropHandler"
                     OnPaneDocked="@(args => Log($"Docked {args.PaneId} -> {args.TargetId} ({args.Position})"))">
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

During a drag, `TargetId` is the active pane of the group under the pointer. If a handler needs asynchronous work, the layout waits for the time set in `VetoTimeout` (250 ms by default). If the time runs out, the action continues, a late `Cancel` is ignored, and `OnVetoTimeout` is triggered.

### Drag panes between layouts

N> Dragging panes between layouts through the `DragGroup` property is not available in this version.

## Dock from code

* `DockPaneAsync(id, targetId, position)` docks a pane relative to a target pane. Without a target, it re-docks a floating pane.
* `MovePaneAsync(id, targetId, position)` moves a pane to a new position relative to a target.

Both methods return `true` when the layout changed, and `false` when an ID is unknown, the pane is not dockable, or an event handler cancelled the operation. The same `OnDrop` and `OnPaneDocked` events are triggered as for a user drag.

```cshtml

<button @onclick="TabExplorerIntoEditor">Tab Explorer into Editor</button>
<button @onclick="DockOutputLeft">Dock Output left of Editor</button>

@code {
    private SfDockingLayout dock;

    private async Task TabExplorerIntoEditor() => await dock.DockPaneAsync("explorer", "editor", DockPosition.Center);

    private async Task DockOutputLeft() => await dock.MovePaneAsync("output", "editor", DockPosition.Left);
}

```

## Tab groups

Panes that are docked at the center of each other share one tab group. Declare a tab group in markup with `DockingLayoutTabGroup`.

```cshtml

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

| Property | Description |
| --- | --- |
| `Id` | The group identifier. It is the target for `AddPaneAsync` and `AllowedDropTargets`. |
| `ActivePaneId` | The pane that is active initially. It must name a pane in the group. |
| `AllowReorder` | Allows reordering tabs by dragging them or with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>←</kbd>/<kbd>→</kbd>. The default value is `true`. |
| `AllowEmpty` | Keeps the group in the layout after its last pane leaves. |
| `AllowClose`, `AllowDock`, `IsLocked`, `AllowedDropTargets` | Apply the same restriction to every pane of the group. |

Use `ActivatePaneAsync` to activate a tab from code and `ReorderTabAsync(id, index)` to change the tab order. The `OnActivePaneChanged` event is triggered when another pane becomes active.

N> `AllowReorder` limits the user only. `ReorderTabAsync` still reorders the tabs.

## Tab strip position and overflow

Set `TabStripPosition` to place the tab strip at the `Top` (default), `Bottom`, `Start`, or `End` of a group.

Set `TabOverflow` to decide what happens when tabs do not fit:

| `TabOverflow` | Behavior |
| --- | --- |
| `Scroll` | The tab strip scrolls. This is the default value. |
| `Menu` | Tabs that do not fit are listed in a menu. |
| `Wrap` | Tabs wrap onto additional lines. |

```cshtml

<SfDockingLayout ID="strip-dock" TabStripPosition="TabStripPosition.Bottom" TabOverflow="TabOverflow.Menu" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" IsDocument="true"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" IsDocument="true"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

```

## Tab menu

Right-click a tab, or press the <kbd>Context Menu</kbd> key or <kbd>Shift</kbd> + <kbd>F10</kbd> on a focused tab, to open the tab menu. It offers **Float**, **Dock As Tabbed Document**, **Dock**, **Auto Hide**, and **Close**. Items that are not allowed for the pane are disabled.

## See also

* [Floating Panes](./floating-panes)
* [Auto-Hide](./auto-hide)
* [Events in Blazor Docking Layout](./events)
