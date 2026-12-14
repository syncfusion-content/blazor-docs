---
layout: post
title: Floating Panes in Blazor Docking Layout Component | Syncfusion
description: Learn how to float, move, resize, maximize, restore, and re-dock panes in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Floating Panes in Blazor Docking Layout

A floating pane is detached from the docked layout and shown in its own movable panel above the layout. A floating panel can be dragged by its header and resized from its corner grip. It stays inside the layout area.

## Float a pane

A docked pane can be detached into a floating panel by the user or by your code. The pane stays part of the layout while it floats, and it can be docked again at any time. Floating can be turned off for the whole layout or for individual panes. See [Restrict floating and maximizing](#restrict-floating-and-maximizing). Users can float a pane in either of the following ways:

* Double-click the pane tab.
* Right-click the tab (or press the <kbd>Context Menu</kbd> key or <kbd>Shift</kbd> + <kbd>F10</kbd>) and choose **Float**.

To float a pane from code, call the `FloatPaneAsync` method with the pane `Id`. The optional second argument sets the initial bounds. The method returns `true` when the pane floated.

```cshtml
@using Syncfusion.Blazor.Layouts

<button class="e-btn" @onclick='() => dock.FloatPaneAsync("output")'>Float Output</button>
<button class="e-btn" @onclick='() => dock.FloatPaneAsync("explorer", new FloatingBounds { Left = 40, Top = 40, Width = 300, Height = 200 })'>Float Explorer at 40,40</button>
<button class="e-btn" @onclick='() => dock.DockPaneAsync("output")'>Dock Output back</button>

<div style="height:400px;">
    <SfDockingLayout @ref="dock" ID="floating-dock">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px">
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
}
```

![Floating a Pane in Blazor Docking Layout](./images/float-pane.gif)

N> In the default `Classic` [layout mode](./docking-and-tabs#layout-modes), the last document pane cannot be floated.

## Floating bounds

The position and size of a floating pane are described by the `FloatingBounds` class, which has the `Left`, `Top`, `Width`, and `Height` properties. All values are in pixels, and `Left` and `Top` are measured from the top-left corner of the layout. A `Width` or `Height` of `0` lets the layout choose the size.

* Use `GetFloatingBoundsAsync` to read the bounds of a pane. It returns `null` when the pane is not floating.
* Use `SetFloatingBoundsAsync` to move or resize a floating pane.

```cshtml
@using Syncfusion.Blazor.Layouts

<button @onclick="FloatOutput">Float Output</button>
<button @onclick="ReadBounds">Read Output bounds</button>
<button @onclick="MoveOutput">Move Output</button>
<p>@boundsText</p>

<div style="height:400px;">
    <SfDockingLayout @ref="dock" ID="bounds-dock">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output" Size="240px"><p>Output</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private SfDockingLayout dock;
    private string boundsText = string.Empty;

    private async Task FloatOutput() => await dock.FloatPaneAsync("output");

    private async Task ReadBounds()
    {
        FloatingBounds bounds = await dock.GetFloatingBoundsAsync("output");
        // bounds is null when the pane is not floating.
        boundsText = bounds is null ? "Output is not floating." : $"Left {bounds.Left}, Top {bounds.Top}, Width {bounds.Width}, Height {bounds.Height}";
    }

    private async Task MoveOutput()
    {
        await dock.SetFloatingBoundsAsync("output", new FloatingBounds { Left = 60, Top = 60, Width = 360, Height = 240 });
    }
}
```

## Maximize and restore

A pane can be maximized so it fills the layout. A floating panel has a maximize button in its header, and double-clicking the header also maximizes it. A docked pane can be maximized from code.

* `MaximizePaneAsync` maximizes a pane.
* `RestorePaneAsync` returns it to its previous size.

```cshtml
@using Syncfusion.Blazor.Layouts

<button class="e-btn" @onclick='() => dock.MaximizePaneAsync("output")'>Maximize Output</button>
<button class="e-btn" @onclick='() => dock.RestorePaneAsync("output")'>Restore Output</button>

<div style="height:400px;">
    <SfDockingLayout @ref="dock" ID="maximize-dock">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output" Size="240px"><p>Output</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private SfDockingLayout dock;
}
```
![Maximizing a Pane in Blazor Docking Layout](./images/maximize-pane.gif)

## Re-dock a floating pane

A floating pane returns to the layout when the user chooses **Dock** from its **Properties** menu, or when the `DockPaneAsync` method is called for it. A pane can also be docked relative to another pane. See [Docking, Tabs, and Drag and Drop](./docking-and-tabs).

## Restrict floating and maximizing

Floating and maximizing are available for every pane by default. Use the following settings to turn them off for the whole layout or for individual panes.

| Setting | Effect |
| --- | --- |
| `SfDockingLayout.AllowFloat` | Set to `false` to disable floating for all panes. The default value is `true`. |
| `DockingLayoutPane.AllowFloat` | Set to `false` to remove **Float** from the menu for one pane. The default value is `true`. |
| `DockingLayoutPane.AllowMaximize` | Set to `false` to disable the maximize button for one pane. The default value is `true`. |
| `DockingLayoutPane.IsLocked` | Blocks the user from moving or closing the pane. |

N> These settings restrict user actions only. The `FloatPaneAsync` and `MaximizePaneAsync` methods still work for such panes. Use the events below to block code-initiated actions as well.

## Floating events

The layout triggers events before and after a pane floats or maximizes, and after it is restored. The events that run before the action can cancel it.

| Event | Description |
| --- | --- |
| `OnPaneFloat` | Triggers before a pane floats. Set `Cancel` to `true` in the event arguments to stop it. |
| `PaneFloated` | Triggers after a pane floated. The arguments hold the final `Bounds`. |
| `OnPaneMaximize` | Triggers before a pane maximizes. Set `Cancel` to `true` to stop it. |
| `PaneMaximized` | Triggers after a pane maximized. |
| `PaneRestored` | Triggers after a pane is restored. |

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout Height="300px" ID="floating-events"
                 OnPaneFloat="@(args => args.Cancel = blockFloat)"
                 PaneFloated="@(args => Log($"floated {args.PaneId}"))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" IsDocument="true"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private bool blockFloat = true;
    private void Log(string message) { /* write to your log */ }
}
```

## See also

* [Events in Blazor Docking Layout](./events)
* [State Management in Blazor Docking Layout](./state-management)
