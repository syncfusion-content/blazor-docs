---
layout: post
title: Events in Blazor Docking Layout Component | Syncfusion
description: Handle Blazor Docking Layout events such as Created, OnDrop, OnPaneClose, OnResizeStop, and OnLayoutChanged for pane actions.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Events in Blazor Docking Layout

This section explains the events of the Blazor Docking Layout component that are triggered for the appropriate actions. The events are properties of the `SfDockingLayout` component.

Events that happen before an action have a `Cancel` property in their arguments. Set `Cancel` to `true` to stop the action. Every event argument has the `PaneId` of the affected pane and a `Trigger` value that tells whether the action came from the `User`, the `Api` (a method call), or `Restore` (loading a saved layout).

## Created

The `Created` event triggers once after the first interactive render. It is not triggered during prerendering.

```cshtml

@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="created-dock" Created="CreatedHandler" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" IsDocument="true"><p>A</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void CreatedHandler(object args)
    {
        // Here you can customize your code
    }
}

```

## Destroyed

The `Destroyed` event triggers when the layout is disposed. Do not call methods of the layout from this handler.

## Drag and drop

| Event | Arguments | Description |
| --- | --- | --- |
| `OnDragStart` | `PaneDragStartEventArgs` | Triggers when a pane drag begins. Set `Cancel` to `true` to stop the drag. |
| `OnDragStop` | `PaneDragStopEventArgs` | Triggers when a drag ends, including cancelled drags. `Cancelled` tells whether the drag was cancelled. |
| `OnDrop` | `PaneDropEventArgs` | Triggers before a pane docks. Has `TargetId` and `Position`. Set `Cancel` to `true` to stop the drop. |
| `OnPaneDocked` | `PaneDockedEventArgs` | Triggers after a pane docked. Has `TargetId` and `Position`. |

```cshtml

<SfDockingLayout ID="drop-dock"
                 OnDrop="OnDropHandler"
                 OnPaneDocked="@(args => Log($"{args.PaneId} -> {args.TargetId} ({args.Position})"))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" Size="200px"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" Size="auto" IsDocument="true"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void OnDropHandler(PaneDropEventArgs args)
    {
        args.Cancel = args.Position == DockPosition.Center;
    }

    private void Log(string message) { /* write to your log */ }
}

```

## Close

| Event | Arguments | Description |
| --- | --- | --- |
| `OnPaneClose` | `PaneCloseEventArgs` | Triggers before a pane closes. Set `Cancel` to `true` to keep the pane open. |
| `OnPaneClosed` | `PaneClosedEventArgs` | Triggers after a pane closed. |

## Resize

| Event | Arguments | Description |
| --- | --- | --- |
| `OnResizeStart` | `SeparatorResizeEventArgs` | Triggers when a splitter bar drag begins. Set `Cancel` to `true` to stop it. |
| `OnResizing` | `SeparatorResizeEventArgs` | Triggers repeatedly while a bar is dragged, at most once every 100 ms. |
| `OnResizeStop` | `SeparatorResizeEventArgs` | Triggers when the drag ends. `Sizes` holds the final sizes. |

## Float, maximize, and restore

| Event | Arguments | Description |
| --- | --- | --- |
| `OnPaneFloat` | `PaneFloatEventArgs` | Triggers before a pane floats. Set `Cancel` to `true` to stop it. |
| `OnPaneFloated` | `PaneFloatedEventArgs` | Triggers after a pane floated. Has the final `Bounds`. |
| `OnPaneMaximize` | `PaneMaximizeEventArgs` | Triggers before a pane maximizes. Set `Cancel` to `true` to stop it. |
| `OnPaneMaximized` | `PaneMaximizedEventArgs` | Triggers after a pane maximized. |
| `OnPaneRestored` | `PaneRestoredEventArgs` | Triggers after a pane is restored. |

## Auto-hide

| Event | Arguments | Description |
| --- | --- | --- |
| `OnAutoHideChanging` | `AutoHideChangeEventArgs` | Triggers before a pane is auto-hidden or pinned. Set `Cancel` to `true` to stop it. |
| `OnAutoHideChanged` | `AutoHideChangeEventArgs` | Triggers after the change. `IsPinned` is `true` after a pin. `Edge` holds the edge. |

## Add and remove

| Event | Arguments | Description |
| --- | --- | --- |
| `OnPaneAdded` | `PaneChangeEventArgs` | Triggers after a pane is added with `AddPaneAsync`. It is not triggered for panes declared in markup. |
| `OnPaneRemoved` | `PaneChangeEventArgs` | Triggers after a pane is removed with `RemovePaneAsync`. |

## Active pane and layout changes

| Event | Arguments | Description |
| --- | --- | --- |
| `OnActivePaneChanged` | `ActivePaneChangeEventArgs` | Triggers when another pane becomes active. Has the `PreviousPaneId`. |
| `OnLayoutChanged` | `LayoutChangeEventArgs` | Triggers after every completed layout change. `Kind` tells what changed (`Dock`, `Float`, `AutoHide`, `Pin`, `Close`, `Open`, `Maximize`, `Minimize`, `Restore`, `Resize`, `Reorder`, `Add`, `Remove`, `Load`, or `Reset`). `Layout` holds the layout as JSON. |

```cshtml

<SfDockingLayout ID="layout-dock" OnLayoutChanged="OnLayoutChangedHandler">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" Size="200px"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" Size="auto" IsDocument="true"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void OnLayoutChangedHandler(LayoutChangeEventArgs args)
    {
        // args.Kind tells what changed. args.Layout holds the layout JSON.
    }
}

```

## Load failure

The `OnLoadFailed` event triggers when `LoadLayoutAsync` rejects a layout, or when a pane `ContentRef` cannot be found. `LayoutLoadFailedEventArgs` has the `Path` of the problem and a `Message`.

## Veto time-out

Cancelable events give the handler the time set in the `VetoTimeout` property (250 ms by default; `TimeSpan.Zero` waits without a limit). When the time runs out, the action continues, a late `Cancel` is ignored, and the `OnVetoTimeout` event triggers. Its `VetoTimeoutEventArgs` has the `EventName` and the `Timeout`.

## See also

* [Floating Panes](./floating-panes)
* [Auto-Hide](./auto-hide)
* [State Management](./state-management)
