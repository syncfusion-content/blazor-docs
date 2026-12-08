---
layout: post
title: State Management in Blazor Docking Layout Component | Syncfusion
description: Learn how to close and reopen panes, control render mode, and save, load, reset, and persist the layout in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# State Management in Blazor Docking Layout

The Docking Layout keeps track of which panes are open, where they are docked, which tab is active, and the size of each pane. This page explains how to close and reopen panes and how to save, load, and reset the whole layout.

## Close and reopen panes

Users close a pane with the close button on its tab, by pressing <kbd>Delete</kbd> on a focused tab, or by choosing **Close** in the tab menu. A closed pane is not destroyed. The layout remembers it together with its previous position, so it can be reopened.

* `ClosePaneAsync(id)` closes a pane from code.
* `OpenPaneAsync(id)` reopens a closed pane at the place it was closed from.
* `GetClosedPanesAsync()` returns the closed-pane list.

`ClosePaneAsync` and `OpenPaneAsync` return `true` when the operation succeeded. In `Classic` mode, the last document pane cannot be closed.

```cshtml
@using Syncfusion.Blazor.Layouts

<button class="e-btn" @onclick="CloseOutput">Close Output</button>
<button class="e-btn" @onclick="OpenOutput">Open Output</button>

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
[Blazor Docking Layout](./images/close-open.gif)

To prevent the user from closing a pane, set `AllowClose="false"` on the pane or group. `ClosePaneAsync` still closes such a pane. To block a close from code as well, set `Cancel` to `true` in the `OnPaneClose` event.

N> A closed pane stays declared in the layout and can be reopened. To remove a pane permanently, use `RemovePaneAsync`. See [Dynamic Panes](./dynamic-panes).

### Closed-pane list

`GetClosedPanesAsync` returns a list of `ClosedPaneInfo` objects, one for each closed pane.

| Property | Description |
| --- | --- |
| `PaneId` | The `Id` of the closed pane. Pass it to `OpenPaneAsync`. |
| `GroupId` | The pane that the closed pane was grouped with. It is the place where the pane returns when it is reopened. |
| `Index` | Reserved for the tab index. It is currently always `0`. |

Use the list to build a menu of closed panes that the user can reopen. See [Restore closed panes from a menu](./how-to/restore-closed-panes-from-menu).

## Pane render mode

`RenderMode` controls what happens to the content of an inactive tab. It accepts the `PaneRenderMode` values.

| `PaneRenderMode` | Behavior | Use when |
| --- | --- | --- |
| `Keep` (default) | The content stays rendered and is only hidden. Form input and component state are preserved. | The pane has user input or state that must survive a tab change. |
| `Destroy` | The content is removed while its tab is hidden and is created again when the tab is activated. | The pane is heavy, or it must load fresh data each time it is shown. |

Set `RenderMode` on the layout to apply a mode to every pane. Set it on a `DockingLayoutPane` to override the layout value for that pane. A pane without its own value uses the layout value.

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="render-dock" RenderMode="PaneRenderMode.Destroy" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutTabGroup Id="tools" Size="260px">
            <DockingLayoutPane Id="notes" Title="Notes" RenderMode="PaneRenderMode.Keep">
                <textarea></textarea>
            </DockingLayoutPane>
            <DockingLayoutPane Id="log" Title="Log"><p>Created again on each activation.</p></DockingLayoutPane>
        </DockingLayoutTabGroup>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```

In this example, the `Notes` pane keeps its text when another tab is activated, and the `Log` pane is rendered again each time.

## Active pane

The active pane is the selected tab of the group that was used last. A pane becomes active when:

* The user selects its tab, or moves to it with the arrow keys.
* It is docked or reopened.
* `ActivatePaneAsync(id)` is called. It returns `false` for an unknown or closed pane, and moves focus to the tab.

Use `GetActivePaneAsync` to read the active pane, and the `OnActivePaneChanged` event to react to a change. The event arguments hold the `PaneId`, the `PreviousPaneId`, and the `Trigger`.

## Save a layout

`SaveLayoutAsync` returns the current layout as a JSON string. The JSON describes the arrangement of splits and tab groups, pane sizes, the active pane, floating panels, auto-hidden panes, and closed panes. It holds pane identifiers only. It does not contain pane content or .NET type names.

```cshtml
@using Syncfusion.Blazor.Layouts

<button @onclick="Save">Save</button>
<p>@savedLayout</p>

<SfDockingLayout @ref="dock" ID="save-json-dock" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private SfDockingLayout dock;
    private string savedLayout = string.Empty;

    private async Task Save() => savedLayout = await dock.SaveLayoutAsync();
}
```

## Load a layout

`LoadLayoutAsync(json)` replaces the current layout with a saved one and returns `true` when the layout was applied.

The layout is validated before anything changes. A layout is rejected, and the current layout stays unchanged, when:

* The JSON is not valid or has an unsupported structure or value.
* The JSON names a pane `Id` that is not declared in markup or added with `AddPaneAsync`.

When a layout is rejected, `LoadLayoutAsync` returns `false` and the `OnLoadFailed` event is triggered. Its `LayoutLoadFailedEventArgs` holds the `Path` of the first invalid value (for example `pane:missing-id`) and a `Message`.

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout Height="300px" @ref="dock" ID="load-dock"
                 OnLoadFailed="@(args => Log($"Load failed at {args.Path}: {args.Message}"))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private SfDockingLayout dock;

    private async Task Load(string json)
    {
        bool loaded = await dock.LoadLayoutAsync(json);
        if (!loaded)
        {
            // The current layout is unchanged. OnLoadFailed has the reason.
        }
    }

    private void Log(string message) { /* write to your log */ }
}
```

Declare every pane that a saved layout can contain before you load it. Panes that were added at runtime must be added again with `AddPaneAsync` before `LoadLayoutAsync` is called.

N> Loading triggers `OnLayoutChanged` with the `Load` kind. The `Trigger` of the resulting events is `Restore`.

## Reset a layout

`ResetLayoutAsync` returns the layout to the arrangement declared in markup. Panes added with `AddPaneAsync` are removed, and closed panes are reopened. It triggers `OnLayoutChanged` with the `Reset` kind.

```cshtml
@using Syncfusion.Blazor.Layouts


<button class="e-btn e-primary" @onclick="Save">Save</button>
<button class="e-btn e-secondary" @onclick="Load">Load</button>
<button class="e-btn e-secondary" @onclick="Reset">Reset</button>

<div style="height:360px;">
    <SfDockingLayout @ref="dock" ID="save-dock"
                     OnLoadFailed="@(args => Log($"Load failed at {args.Path}: {args.Message}"))">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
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
[Blazor Docking Layout](./images/sav-load-reset.gif)

## Persistence scenarios

The layout does not store itself. To keep it between page loads or sessions, save the string that `SaveLayoutAsync` returns, and pass it to `LoadLayoutAsync` after the first render. The `OnLayoutChanged` event is triggered after every completed layout change, and its `Layout` argument holds the layout JSON. This makes it the right place to save. It is never triggered in the middle of a drag.

### Browser storage

Use `localStorage` when the layout belongs to one browser. Use a key that is specific to your page.

```cshtml
@using Syncfusion.Blazor.Layouts
@inject IJSRuntime JS

<SfDockingLayout @ref="dock" ID="browser-dock" Height="360px"
                 OnLayoutChanged="SaveToBrowser">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private const string StorageKey = "app.docking-layout";
    private SfDockingLayout dock;
    private bool restoring;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender)
        {
            string saved = await JS.InvokeAsync<string>("localStorage.getItem", StorageKey);
            if (!string.IsNullOrEmpty(saved))
            {
                restoring = true;
                await dock.LoadLayoutAsync(saved);
                restoring = false;
            }
        }
    }

    private async Task SaveToBrowser(LayoutChangeEventArgs args)
    {
        if (!restoring)
        {
            await JS.InvokeVoidAsync("localStorage.setItem", StorageKey, args.Layout);
        }
    }
}
```

N> `localStorage` is available only after the first interactive render, so load the layout in `OnAfterRenderAsync`. Do not read it during prerendering.

### Server storage

Use server storage when the layout must follow the user across browsers and devices. Save the JSON for the signed-in user, and load it when the page opens. Treat the stored JSON as untrusted input. `LoadLayoutAsync` validates it and rejects what is not valid.

```cshtml
@using Syncfusion.Blazor.Layouts



<SfDockingLayout @ref="dock" ID="server-dock" Height="360px"
                 OnLayoutChanged="@(args => Store.SaveAsync(userId, args.Layout))">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

@code {
    private SfDockingLayout dock;
    private string userId = "current-user-id";

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender)
        {
            string saved = await Store.LoadAsync(userId);
            if (!string.IsNullOrEmpty(saved))
            {
                await dock.LoadLayoutAsync(saved);
            }
        }
    }

    // Replace this in-memory store with your own service that reads and writes a database or a file.
    private static class Store
    {
        private static readonly Dictionary<string, string> layouts = new();

        public static Task SaveAsync(string userId, string layout)
        {
            layouts[userId] = layout;
            return Task.CompletedTask;
        }

        public static Task<string> LoadAsync(string userId)
            => Task.FromResult(layouts.TryGetValue(userId, out var layout) ? layout : null);
    }
}
```

`ILayoutStore` is your own service. It can read and write the JSON in a database or a file for each user.

| Scenario | Stored in | Scope | Best for |
| --- | --- | --- | --- |
| Browser storage | `localStorage` | One browser and one device. | Simple apps and local preferences. |
| Server storage | A database or file store | Every device of the user. | Roaming layouts and shared team layouts. |

## See also

* [Dynamic Panes in Blazor Docking Layout](./dynamic-panes)
* [Events in Blazor Docking Layout](./events)
* [Save the layout to browser storage](./how-to/save-layout-to-browser-storage)
