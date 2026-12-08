---
layout: post
title: State Management in Blazor Docking Layout Component | Syncfusion
description: Learn how to close and reopen panes, control render mode, and save, load, and reset the layout in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# State Management in Blazor Docking Layout

The Docking Layout keeps track of which panes are open, where they are docked, which tab is active, and the size of each pane. This page explains how to close and reopen panes and how to save, load, and reset the whole layout.

## Close and reopen panes

Users close a pane with the close button on its tab, by pressing <kbd>Delete</kbd> on a focused tab, or by choosing **Close** in the tab menu. A closed pane is remembered together with its previous position.

* `ClosePaneAsync(id)` closes a pane from code.
* `OpenPaneAsync(id)` reopens a closed pane at the place it was closed from.
* `GetClosedPanesAsync()` lists the closed panes.

Both methods return `true` when the operation succeeded.

```cshtml

@using Syncfusion.Blazor.Layouts

<button @onclick="CloseOutput">Close Output</button>
<button @onclick="OpenOutput">Open Output</button>

<div style="height:360px;">
    <SfDockingLayout @ref="dock" ID="state-dock"
                     OnPaneClose="@(args => args.Cancel = args.PaneId == "editor")"
                     OnPaneClosed="@(args => Log($"closed {args.PaneId}"))">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output" Size="260px"><pre>Build succeeded.</pre></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private SfDockingLayout dock;

    private async Task CloseOutput() => await dock.ClosePaneAsync("output");

    private async Task OpenOutput() => await dock.OpenPaneAsync("output");

    private void Log(string message) { /* write to your log */ }
}

```

To prevent the user from closing a pane, set `AllowClose="false"` on the pane or group. `ClosePaneAsync` still closes such a pane. To block a close from code as well, set `Cancel` to `true` in the `OnPaneClose` event.

N> A closed pane stays declared in the layout and can be reopened. To remove a pane permanently, use `RemovePaneAsync`. See [Dynamic Panes](./dynamic-panes).

## Pane render mode

`RenderMode` controls what happens to the content of inactive tabs. With `Keep` (default), the content stays rendered, so form input and component state are preserved. With `Destroy`, the content is removed while its tab is hidden and created again when the tab is activated. Set it on the layout, and override it on individual panes. See [Panes](./panes#pane-content).

## Active pane

A pane becomes active when its tab is selected, or when it is docked or reopened. Use `GetActivePaneAsync` to read it, `ActivatePaneAsync(id)` to change it, and the `OnActivePaneChanged` event to react to changes. The event arguments hold the `PaneId` and the `PreviousPaneId`.

## Save a layout

`SaveLayoutAsync` returns the current layout as a JSON string. The JSON describes the arrangement of splits and tab groups, pane sizes, the active pane, floating panels, and auto-hidden panes. It does not contain pane content.

## Load a layout

`LoadLayoutAsync(json)` replaces the current layout with a saved one and returns `true` when the layout was accepted. A layout that fails validation is rejected, the current layout stays unchanged, and the `OnLoadFailed` event is triggered. Its arguments hold the `Path` of the problem and a `Message`.

Because the saved JSON holds no content, set `ContentRef` on each pane. The layout uses this name to find the pane content again when it loads a layout. An unknown name renders an empty placeholder and triggers `OnLoadFailed`.

## Reset a layout

`ResetLayoutAsync` returns the layout to the arrangement declared in markup.

```cshtml

<button @onclick="Save">Save</button>
<button @onclick="Load">Load</button>
<button @onclick="Reset">Reset</button>

<div style="height:360px;">
    <SfDockingLayout @ref="dock" ID="save-dock"
                     OnLoadFailed="@(args => Log($"Load failed at {args.Path}: {args.Message}"))">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px" ContentRef="explorer"><p>Explorer</p></DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true" ContentRef="editor"><p>Editor</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private SfDockingLayout dock;
    private string savedLayout = string.Empty;

    private async Task Save() => savedLayout = await dock.SaveLayoutAsync();

    private async Task Load()
    {
        if (savedLayout.Length > 0)
        {
            await dock.LoadLayoutAsync(savedLayout);
        }
    }

    private async Task Reset() => await dock.ResetLayoutAsync();

    private void Log(string message) { /* write to your log */ }
}

```

## Persist the layout

To keep the layout between page loads, store the string returned by `SaveLayoutAsync` in your own storage, such as browser storage or a database, and pass it to `LoadLayoutAsync` after the first render. The `OnLayoutChanged` event is triggered after every completed layout change. Its `Layout` argument holds the layout JSON, and `Kind` tells what changed. This makes it the right place to save the layout.

```cshtml

<SfDockingLayout ID="persist-dock" OnLayoutChanged="@(args => SaveToStorage(args.Layout))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" ContentRef="a"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" IsDocument="true" ContentRef="b"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private void SaveToStorage(string layoutJson)
    {
        // Save layoutJson to your storage.
    }
}

```

N> `OnLayoutChanged` is never triggered in the middle of a drag.

## See also

* [Dynamic Panes in Blazor Docking Layout](./dynamic-panes)
* [Events in Blazor Docking Layout](./events)
