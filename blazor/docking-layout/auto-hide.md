---
layout: post
title: Auto-Hide in Blazor Docking Layout Component | Syncfusion
description: Learn how to auto-hide panes to the layout edges, open them as flyouts, and pin them back in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Auto-Hide in Blazor Docking Layout

Auto-hide collapses a pane to a tab on one edge of the layout to save space. When the user selects the tab, the pane opens above the layout as a flyout. Pinning the pane returns it to its place in the layout.

## Auto-hide a pane

Users can auto-hide a pane by using the pin button in the pane header or by choosing **Auto Hide** in the tab menu. From code, call `AutoHidePaneAsync` with the pane `Id`. The optional `DockEdge` argument (`Start`, `End`, `Top`, or `Bottom`) selects the edge of the layout where the pane collapses. The method returns `true` when the pane was auto-hidden.

```cshtml
@using Syncfusion.Blazor.Layouts

<button @onclick="HideOutput" class="e-btn e-primary">Auto-hide Output at the bottom</button>
<button @onclick="PinOutput" class="e-btn">Pin Output</button>

<div style="height:400px;">
    <SfDockingLayout @ref="dock" ID="autohide-dock">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px" FlyoutSize="360px">
                <p>Explorer</p>
            </DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true">
                <p>Editor</p>
            </DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output" Size="240px">
                <p>Output</p>
            </DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private SfDockingLayout dock;

    private async Task HideOutput() => await dock.AutoHidePaneAsync("output", DockEdge.Bottom);

    private async Task PinOutput() => await dock.PinPaneAsync("output");
}
```

N> The last document pane in `Classic` [layout mode](./docking-and-tabs#layout-modes) cannot be auto-hidden.

## Flyout

An auto-hidden pane is shown as a tab on a rail along its edge. Selecting the tab opens the pane as a flyout above the docked panes, so the docked panes keep their size. The flyout closes when focus leaves it or when <kbd>Escape</kbd> is pressed, so only one pane is open at a time.

* `OpenFlyoutAsync(id)` opens the flyout of an auto-hidden pane.
* `CloseFlyoutAsync()` closes the open flyout. Pressing <kbd>Escape</kbd> also closes it.
* `FlyoutSize` on `DockingLayoutPane` sets the flyout size. The last size chosen by the user is remembered for each pane.

## Open mode

The `AutoHideOpenMode` property decides what the user must do to open a flyout from the rail. Use `Click` to avoid flyouts that open by accident when the pointer crosses the rail, and `Hover` for a quick look at a pane without a click.

| `AutoHideOpenMode` | Behavior |
| --- | --- |
| `Click` | The flyout opens when the user selects the rail tab. This is the default value. |
| `Hover` | The flyout opens after the pointer rests on the rail tab for the time set in `AutoHideHoverDelay`. |

`AutoHideHoverDelay` is in milliseconds. The default value is `300`. Touch input always uses a tap.

## Pin a pane

Pin an auto-hidden pane with the pin button in its flyout, or call `PinPaneAsync`. The pane returns to the place it was auto-hidden from.

## Restrict auto-hide

Auto-hide is available for every pane by default. Use the following settings to turn it off for the whole layout or for individual panes. These settings restrict the actions of the user only. `AutoHidePaneAsync` still works for such panes.

| Setting | Description |
| --- | --- |
| `SfDockingLayout.AllowAutoHide` | Set to `false` to disable auto-hide for all panes. The default value is `true`. |
| `DockingLayoutPane.AllowAutoHide` | Set to `false` to remove the pin and auto-hide action for one pane. The default value is `true`. |
| `DockingLayoutPane.IsLocked` | A locked pane cannot be auto-hidden by the user. |

## Auto-hide events

The layout triggers one event before a pane is auto-hidden or pinned, and one event after the change. Handle the first one to allow or block the change, and the second one to update your own state.

| Event | Description |
| --- | --- |
| `OnAutoHideChanging` | Triggers before a pane is auto-hidden or pinned. `IsPinned` tells which way the pane is going. Set `Cancel` to `true` to stop the change. |
| `AutoHideChanged` | Triggers after the change. `IsPinned` is `true` after a pin and `false` after an auto-hide. `Edge` holds the edge. |

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout Height="300px" ID="autohide-events"
                 OnAutoHideChanging="@(args => args.Cancel = args.PaneId == "editor")"
                 AutoHideChanged="@(args => Log($"{args.PaneId} pinned: {args.IsPinned}, edge: {args.Edge}"))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="editor" Title="Editor" IsDocument="true"><p>Editor</p></DockingLayoutPane>
        <DockingLayoutPane Id="output" Title="Output" Size="240px"><p>Output</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void Log(string message) { /* write to your log */ }
}
```
## See also

* [Panes in Blazor Docking Layout](./panes)
* [Events in Blazor Docking Layout](./events)
