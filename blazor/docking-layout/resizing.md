---
layout: post
title: Resizing in Blazor Docking Layout Component | Syncfusion
description: Learn how to resize panes, nest splits, collapse panes, and handle resize events in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Resizing in Blazor Docking Layout

Docked panes are separated by splitter bars. Users resize neighboring panes by dragging a bar or by using the keyboard. Resizing respects the `MinSize` and `MaxSize` of the panes.

## Resize panes

A splitter bar sits between two docked panes. Dragging the bar, or focusing it and using the keyboard, changes the sizes of the two panes next to it. The following actions are available:

* **Pointer:** drag a splitter bar. Double-click a bar to share the space between its two panes equally.
* **Keyboard:** focus a splitter bar and press the arrow keys to move it by 10 px, or <kbd>Shift</kbd> + arrow key to move it by 50 px. <kbd>Home</kbd> and <kbd>End</kbd> move the bar to its extremes. <kbd>Enter</kbd> collapses the first pane to its minimum and restores it on the next press.

Use `MinSize` and `MaxSize` on a pane to limit resizing. The limit applies along the direction of the split that holds the pane.

```cshtml
@using Syncfusion.Blazor.Layouts

<div style="height:320px;">
    <SfDockingLayout ID="resize-dock">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="nav" Title="Navigation" Size="200px" MinSize="120px" MaxSize="320px">
                <p>Min 120px, max 320px.</p>
            </DockingLayoutPane>
            <DockingLayoutPane Id="main" Title="Main" Size="auto" IsDocument="true">
                <p>Auto size absorbs window changes.</p>
            </DockingLayoutPane>
            <DockingLayoutPane Id="details" Title="Details" Size="260px" MinSize="150px">
                <p>Min 150px.</p>
            </DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>
```
## Live resize

By default, panes resize while the bar is dragged. Set `EnableLiveResize` to `false` to show an outline that follows the pointer, and resize the panes when the pointer is released. Keyboard resizing is not affected.

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="outline-dock" EnableLiveResize="false" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" Size="200px"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" Size="auto" IsDocument="true"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```

## Nested splits

Use `DockingLayoutSplit` to build rows and columns inside the layout. Each split has an `Orientation`, and can hold panes, tab groups, and other splits. Set `Size`, `MinSize`, and `MaxSize` on a split to size it inside its parent.

```cshtml
@using Syncfusion.Blazor.Layouts


<div style="height:420px;">
    <SfDockingLayout ID="split-dock" LayoutMode="DockingLayoutMode.Free">
        <DockingLayoutPanes Orientation="Orientation.Vertical">
            <DockingLayoutSplit Orientation="Orientation.Horizontal" Size="60%">
                <DockingLayoutPane Id="explorer" Title="Explorer" Size="30%"><p>Explorer</p></DockingLayoutPane>
                <DockingLayoutPane Id="editor" Title="Editor" Size="auto"><p>Editor</p></DockingLayoutPane>
            </DockingLayoutSplit>
            <DockingLayoutSplit Orientation="Orientation.Horizontal" Size="auto">
                <DockingLayoutPane Id="output" Title="Output" Size="50%"><p>Output</p></DockingLayoutPane>
                <DockingLayoutPane Id="problems" Title="Problems" Size="auto"><p>Problems</p></DockingLayoutPane>
            </DockingLayoutSplit>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>
```
![Blazor Docking Layout with Nested Splits](./images/nested-splitter.webp)

## Collapse panes

Set `AllowCollapse="true"` on a `DockingLayoutSplit` to show collapse arrows on its splitter bars. An arrow collapses the pane next to it to zero size, and selecting the arrow again restores the previous sizes.

```cshtml
@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="collapse-dock" Height="300px" LayoutMode="DockingLayoutMode.Free">
    <DockingLayoutPanes>
        <DockingLayoutSplit Orientation="Orientation.Horizontal" AllowCollapse="true">
            <DockingLayoutPane Id="left" Title="Left" Size="200px"><p>Left</p></DockingLayoutPane>
            <DockingLayoutPane Id="right" Title="Right" Size="auto"><p>Right</p></DockingLayoutPane>
        </DockingLayoutSplit>
    </DockingLayoutPanes>
</SfDockingLayout>
```

## Resize events

Use the resize events to follow or stop the drag of a splitter bar, for example to save the sizes or to update a dependent view.

| Event | Description |
| --- | --- |
| `OnResizeStart` | Triggers when a bar drag begins. Set `Cancel` to `true` to stop the drag. |
| `OnResizing` | Triggers repeatedly while a bar is dragged, at most once every 100 ms. |
| `OnResizeStop` | Triggers when the drag ends. `Sizes` holds the final sizes of the children of the split. |

The event arguments are of the `SeparatorResizeEventArgs` type, which also has the `Path` of the split and the `SeparatorIndex` of the bar.

N> The browser sends nothing to the server unless a handler is set. In Blazor Server, each `OnResizing` call is a round trip, so keep the handler light.

## Responsive behavior

The layout fills its container, using the `Width` and `Height` properties, and re-measures when the container size changes. Panes with a fixed `Size` keep their size where possible, and the `auto` pane absorbs the change. Fixed sizes shrink when the container becomes too small.

## See also

* [Panes in Blazor Docking Layout](./panes#pane-sizing)
* [State Management in Blazor Docking Layout](./state-management)
