---
layout: post
title: Events in Blazor Docking Layout Component | Syncfusion
description: Handle Blazor Docking Layout events such as Created, OnDrop, OnPaneClose, OnResizeStop, and LayoutChanged for pane actions.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Events in Blazor Docking Layout

This section explains the events of the Blazor Docking Layout component that are triggered for the appropriate actions. The events are properties of the `SfDockingLayout` component, and they are grouped here by feature.

| Feature | Events |
| --- | --- |
| [Lifecycle](#lifecycle) | `Created`, `Destroyed` |
| [Drag and drop](#drag-and-drop) | `OnDragStart`, `OnDragStop` |
| [Dock](#dock) | `OnDrop`, `PaneDocked` |
| [Close](#close) | `OnPaneClose`, `PaneClosed` |
| [Resize](#resize) | `OnResizeStart`, `OnResizing`, `OnResizeStop` |
| [Float, maximize, and restore](#float-maximize-and-restore) | `OnPaneFloat`, `PaneFloated`, `OnPaneMaximize`, `PaneMaximized`, `PaneRestored` |
| [Auto-hide](#auto-hide) | `OnAutoHideChanging`, `AutoHideChanged` |
| [Add and remove](#add-and-remove) | `PaneAdded`, `PaneRemoved` |
| [Active pane and layout changes](#active-pane-and-layout-changes) | `ActivePaneChanged`, `LayoutChanged` |
| [Errors](#errors) | `LoadFailed`, `OnCancelableEventTimeout` |

## Event arguments

Most event arguments derive from `DockingLayoutEventArgs`, which has these properties:

| Property | Description |
| --- | --- |
| `PaneId` | The `Id` of the affected pane. |
| `Trigger` | Tells what started the action. See [Action trigger values](#action-trigger-values). |

## Cancelable events

Events that happen before an action have a `Cancel` property in their arguments. Set `Cancel` to `true` in the handler to stop the action.

| Event | Argument type | Action that is stopped |
| --- | --- | --- |
| `OnDragStart` | `PaneDragStartEventArgs` | The drag of a pane. |
| `OnDrop` | `PaneDropEventArgs` | Docking a pane at a target and position. |
| `OnPaneClose` | `PaneCloseEventArgs` | Closing a pane. |
| `OnResizeStart` | `SeparatorResizeEventArgs` | Resizing with a splitter bar. |
| `OnPaneFloat` | `PaneFloatEventArgs` | Floating a pane. |
| `OnPaneMaximize` | `PaneMaximizeEventArgs` | Maximizing a pane. |
| `OnAutoHideChanging` | `AutoHideChangeEventArgs` | Auto-hiding or pinning a pane. |

The cancelable events are triggered for actions started by the user and for actions started with the methods of the layout. When a method call is canceled, the method returns `false`. Use the `Trigger` value to cancel only the actions of the user.

```cshtml
@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="cancel-dock" Height="300px" OnPaneClose="OnPaneCloseHandler">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="output" Title="Output" Size="220px"><p>Output</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void OnPaneCloseHandler(PaneCloseEventArgs args)
    {
        // Block closing from the user interface, but allow it from code.
        args.Cancel = args.PaneId == "output" && args.Trigger == ActionTrigger.User;
    }
}
```

## Action trigger values

The `Trigger` property is an `ActionTrigger` value. It tells a handler who started the action, so that the same event can treat a click of the user and a call from your code differently.

| `ActionTrigger` | Meaning |
| --- | --- |
| `User` | The user started the action with the pointer or the keyboard. |
| `Api` | The action was started by calling a method of the layout, such as `ClosePaneAsync`. |
| `Restore` | The action is the result of loading a saved layout with `LoadLayoutAsync`. |

## Cancelable event timeout

A cancelable handler may run asynchronous work. The layout waits for the handler for the time set in the `CancelableEventTimeout` property. The default value is 250 milliseconds, and `TimeSpan.Zero` waits without a limit.

When the time runs out:

* The action continues as if it was not canceled.
* A `Cancel` that is set late is ignored.
* The `OnCancelableEventTimeout` event is triggered. Its `CancelableEventTimeoutEventArgs` has the `EventName`, the `PaneId`, and the `Timeout`.

Keep the handlers of cancelable events short, or increase `CancelableEventTimeout` when the decision needs more time.

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="cancelable-dock" Height="300px"
                 CancelableEventTimeout="TimeSpan.FromSeconds(2)"
                 OnPaneClose="ConfirmClose"
                 OnCancelableEventTimeout="@(args => Log($"{args.EventName} timed out for {args.PaneId}"))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="editor" Title="Editor" IsDocument="true"><p>Editor</p></DockingLayoutPane>
        <DockingLayoutPane Id="notes" Title="Notes" Size="200px"><p>Notes</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private async Task ConfirmClose(PaneCloseEventArgs args)
    {
        bool hasChanges = await CheckForChangesAsync(args.PaneId);
        args.Cancel = hasChanges;
    }

    private Task<bool> CheckForChangesAsync(string paneId) => Task.FromResult(false);

    private void Log(string message) { /* write to your log */ }
}
```

## Lifecycle

The lifecycle events tell your application when the Docking Layout is ready to use and when it is removed from the page. Use them to run initialization code once, or to release resources that your application created for the layout.

### Created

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

### Destroyed

The `Destroyed` event triggers when the layout is disposed. Do not call methods of the layout from this handler.

## Drag and drop

The drag events surround the whole drag of a pane tab. `OnDragStart` is cancelable and runs when the user begins to drag, and `OnDragStop` runs when the drag ends, whether the pane was docked or the drag was canceled. Use them to restrict which panes can be dragged or to track drag operations.

| Event | Arguments | Description |
| --- | --- | --- |
| `OnDragStart` | `PaneDragStartEventArgs` | Triggers when a pane drag begins. Set `Cancel` to `true` to stop the drag. |
| `OnDragStop` | `PaneDragStopEventArgs` | Triggers when a drag ends, including canceled drags. `IsCanceled` tells whether the drag ended without docking. |

## Dock

The dock events are triggered when a pane is placed relative to another pane or to an edge of the layout, by a drag and drop or by methods such as `DockPaneAsync`. `OnDrop` runs before the pane docks and can cancel it. `PaneDocked` runs after the layout has changed.

| Event | Arguments | Description |
| --- | --- | --- |
| `OnDrop` | `PaneDropEventArgs` | Triggers before a pane docks. Has `TargetId` and `Position`. Set `Cancel` to `true` to stop the drop. |
| `PaneDocked` | `PaneDockedEventArgs` | Triggers after a pane docked. Has `TargetId` and `Position`. |

For a drop on an edge of the layout, `TargetId` is empty. `DockPaneAsync` and `MovePaneAsync` trigger the same events as a drag and drop.

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout Height="300px" ID="drop-dock"
                 OnDrop="OnDropHandler"
                 PaneDocked="@(args => Log($"{args.PaneId} -> {args.TargetId} ({args.Position})"))">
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

The close events are triggered when a pane is closed with the close button, the keyboard, or `ClosePaneAsync`. `OnPaneClose` runs before the pane closes and can keep it open. `PaneClosed` runs after the pane closed. A closed pane can be opened again with `OpenPaneAsync`.

| Event | Arguments | Description |
| --- | --- | --- |
| `OnPaneClose` | `PaneCloseEventArgs` | Triggers before a pane closes. Set `Cancel` to `true` to keep the pane open. |
| `PaneClosed` | `PaneClosedEventArgs` | Triggers after a pane closed. |

## Resize

The resize events follow a splitter bar drag from start to end. `OnResizeStart` can stop the drag, `OnResizing` reports the sizes while the bar moves, and `OnResizeStop` reports the final sizes. All three use the same argument type.

| Event | Arguments | Description |
| --- | --- | --- |
| `OnResizeStart` | `SeparatorResizeEventArgs` | Triggers when a splitter bar drag begins. Set `Cancel` to `true` to stop it. |
| `OnResizing` | `SeparatorResizeEventArgs` | Triggers repeatedly while a bar is dragged, at most once every 100 ms. |
| `OnResizeStop` | `SeparatorResizeEventArgs` | Triggers when the drag ends. `Sizes` holds the final sizes. |

`SeparatorResizeEventArgs` has the `Path` of the split, the `SeparatorIndex`, the `Sizes` of the panes, the `Cancel` flag, and `IsCanceled`.

## Float, maximize, and restore

These events are triggered when a pane is detached into a floating panel, when a pane is enlarged to fill the layout, and when a maximized pane returns to its previous size and position. The `OnPaneFloat` and `OnPaneMaximize` events run before the action and can cancel it. The remaining events run after the action completed.

| Event | Arguments | Description |
| --- | --- | --- |
| `OnPaneFloat` | `PaneFloatEventArgs` | Triggers before a pane floats. Set `Cancel` to `true` to stop it. |
| `PaneFloated` | `PaneFloatedEventArgs` | Triggers after a pane floated. Has the final `Bounds`. |
| `OnPaneMaximize` | `PaneMaximizeEventArgs` | Triggers before a pane maximizes. Set `Cancel` to `true` to stop it. |
| `PaneMaximized` | `PaneMaximizedEventArgs` | Triggers after a pane maximized. |
| `PaneRestored` | `PaneRestoredEventArgs` | Triggers after a pane is restored. |

## Auto-hide

These events are triggered when a pane moves to an auto-hide rail or is pinned back into the docked layout. `OnAutoHideChanging` runs before the change and can cancel it. `AutoHideChanged` runs after the change and cannot be canceled. See [Auto-Hide](./auto-hide).

| Event | Arguments | Description |
| --- | --- | --- |
| `OnAutoHideChanging` | `AutoHideChangeEventArgs` | Triggers before a pane is auto-hidden or pinned. `IsPinned` is `true` when the pane is about to be pinned. Set `Cancel` to `true` to stop it. |
| `AutoHideChanged` | `AutoHideChangedEventArgs` | Triggers after the change. `IsPinned` is `true` after a pin. `Edge` holds the edge. It cannot be canceled. |

## Add and remove

These events are triggered when your application adds a pane at runtime with `AddPaneAsync` or removes it permanently with `RemovePaneAsync`. See [Dynamic Panes](./dynamic-panes).

| Event | Arguments | Description |
| --- | --- | --- |
| `PaneAdded` | `PaneChangeEventArgs` | Triggers after a pane is added with `AddPaneAsync`. It is not triggered for panes declared in markup. |
| `PaneRemoved` | `PaneChangeEventArgs` | Triggers after a pane is removed with `RemovePaneAsync`. |

## Active pane and layout changes

`ActivePaneChanged` reports which tab the user is working in. `LayoutChanged` is the single event to use when you need to react to any change of the arrangement, for example to save the layout. It is triggered after every completed change, and `Layout` holds the new layout so that you can store it.

| Event | Arguments | Description |
| --- | --- | --- |
| `ActivePaneChanged` | `ActivePaneChangeEventArgs` | Triggers when another pane becomes active. Has the `PreviousPaneId`. |
| `LayoutChanged` | `LayoutChangeEventArgs` | Triggers after every completed layout change. `Kind` tells what changed (`Dock`, `Float`, `AutoHide`, `Pin`, `Close`, `Open`, `Maximize`, `Minimize`, `Restore`, `Resize`, `Reorder`, `Add`, `Remove`, `Load`, or `Reset`). `Layout` holds the layout as JSON. |

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout Height="300px" ID="layout-dock" LayoutChanged="LayoutChangedHandler">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" Size="200px"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" Size="auto" IsDocument="true"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void LayoutChangedHandler(LayoutChangeEventArgs args)
    {
        // args.Kind tells what changed. args.Layout holds the layout JSON.
    }
}
```

## Errors

These events report problems that the layout handles for you without raising an exception. `LoadFailed` is triggered when a saved layout is rejected, and the current layout stays unchanged. `OnCancelableEventTimeout` is triggered when a cancelable handler takes longer than the time that the layout waits for it.

| Event | Arguments | Description |
| --- | --- | --- |
| `LoadFailed` | `LayoutLoadFailedEventArgs` | Triggers when `LoadLayoutAsync` rejects a layout. Has the `Path` of the first invalid value and a `Message`. |
| `OnCancelableEventTimeout` | `CancelableEventTimeoutEventArgs` | Triggers when a cancelable handler did not finish within `CancelableEventTimeout`. See [Cancelable event timeout](#cancelable-event-timeout). |

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="error-dock" Height="300px"
                 LoadFailed="@(args => Log($"{args.Path}: {args.Message}"))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="editor" Title="Editor" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void Log(string message) { /* write to your log */ }
}
```

## See also

* [Floating Panes](./floating-panes)
* [Auto-Hide](./auto-hide)
* [State Management](./state-management)
