---
layout: post
title: Dynamic Panes in Blazor Docking Layout Component | Syncfusion
description: Learn how to add, remove, and query panes at runtime in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Dynamic Panes in Blazor Docking Layout

Panes declared in markup form the initial layout. The Docking Layout also lets you add and remove panes at runtime and read the current state of the layout.

## Add panes at runtime

Use the `AddPaneAsync` method to add a pane. Pass a `PaneModel` that describes the pane, the `Id` of the target pane, and a `DockPosition` that tells where to place the new pane relative to the target. The default position is `DockPosition.Center`, which adds the pane as a tab of the target. The method returns `true` when the pane is added.

```cshtml
@using Syncfusion.Blazor.Layouts

<button class="e-btn" @onclick="AddNotes">Add Notes</button>
<button class="e-btn" @onclick="RemoveNotes">Remove Notes</button>

<div style="height:360px;">
    <SfDockingLayout @ref="dock" ID="dynamic-dock" PaneAdded="@(args => Log($"added {args.PaneId}"))" PaneRemoved="@(args => Log($"removed {args.PaneId}"))">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private SfDockingLayout dock;

    private async Task AddNotes()
    {
        var notes = new PaneModel
        {
            Id = "notes",
            Title = "Notes",
            Size = "240px",
            ChildContent = builder => builder.AddContent(0, "Notes content")
        };
        await dock.AddPaneAsync(notes, "editor", DockPosition.Right);
    }

    private async Task RemoveNotes() => await dock.RemovePaneAsync("notes");

    private void Log(string message) { /* write to your log */ }
}
```
![Adding a Pane in Blazor Docking Layout](./images/add-pane.gif)

The `PaneModel` class has the same options as the `DockingLayoutPane` component, such as `Id`, `Title`, `IconCss`, `IsDocument`, `Size`, `MinSize`, `MaxSize`, `AllowClose`, `AllowDock`, `AllowFloat`, `AllowMaximize`, `AllowAutoHide`, `IsLocked`, `ChildContent`, and `HeaderTemplate`. See [Panes](./panes).

## Remove panes

Use the `RemovePaneAsync` method to remove a pane permanently. Unlike closing, a removed pane cannot be reopened with `OpenPaneAsync`. See [Close and reopen panes](./state-management#close-and-reopen-panes).

N> A pane declared in markup comes back when the parent component re-renders its markup. To hide such a pane, close it with `ClosePaneAsync` instead. The `PaneAdded` event is not triggered for panes declared in markup.

## Query the layout

Use the following methods to read the current state of the layout, for example to build a menu of panes, to find the pane that has focus, or to check where a pane is docked. The methods return read-only snapshots of the state at the time of the call. To change the layout, use the methods that dock, move, close, add, or remove panes.

| Method | Description |
| --- | --- |
| `GetPaneAsync(id)` | Gets the `PaneModel` for a pane `Id`, or `null` when the pane does not exist. |
| `GetPanesAsync()` | Gets all panes as a list of `PaneModel`. |
| `GetActivePaneAsync()` | Gets the active pane, or `null`. |
| `GetTabGroupAsync(id)` | Gets the `TabGroupModel` (group `Id`, active pane, and pane IDs) for a group or a pane. |
| `GetParentAsync(id)` | Gets a `ParentInfo` that tells whether the pane is in a split, a tab group, a floating panel, or the auto-hide area. |
| `GetClosedPanesAsync()` | Gets the list of closed panes as `ClosedPaneInfo`. |

## Refresh the layout

Call `RefreshAsync` to re-render the layout after your own component state changed, for example when the content of a pane depends on data that changed outside the layout.

```cshtml
@using Syncfusion.Blazor.Layouts

<button @onclick="Refresh">Refresh</button>

<SfDockingLayout @ref="dock" ID="refresh-dock" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="clock" Title="Clock" Size="220px"><p>@DateTime.Now.ToLongTimeString()</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private SfDockingLayout dock;
    private async Task Refresh() => await dock.RefreshAsync();
}
```

## See also

* [Panes in Blazor Docking Layout](./panes)
* [Docking, Tabs, and Drag and Drop](./docking-and-tabs)
