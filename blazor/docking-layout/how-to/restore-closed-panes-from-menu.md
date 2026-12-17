---
layout: post
title: Restore closed panes from a menu in Blazor Docking Layout | Syncfusion
description: Learn how to list the closed panes of the Blazor Docking Layout and let the user reopen them from a menu.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Restore closed panes from a menu in Blazor Docking Layout

A closed pane is remembered by the layout and can be reopened at its previous place. This article shows how to list the closed panes in a menu and reopen the one that the user selects.

* `GetClosedPanesAsync` returns the closed panes as `ClosedPaneInfo` objects with the `PaneId`.
* `GetPaneAsync` returns the `Title` of a pane for the label of the menu item.
* `OpenPaneAsync` reopens the pane.

The list is refreshed in the `LayoutChanged` event, so it stays current when the user closes or reopens a pane.

```cshtml
@using Syncfusion.Blazor.Layouts

<div style="height:360px;">
    <SfDockingLayout @ref="dock" ID="restore-dock" LayoutChanged="@(_ => RefreshClosed())">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="200px"><p>Explorer</p></DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output" Size="240px"><p>Output</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

<button class="e-btn" @onclick="ToggleMenu" aria-haspopup="menu" aria-expanded="@showMenu">Closed panes (@closed.Count)</button>

@if (showMenu)
{
    <ul role="menu">
        @if (closed.Count == 0)
        {
            <li role="presentation">No closed panes</li>
        }
        @foreach (var item in closed)
        {
            <li role="none">
                <button class="e-btn" role="menuitem" @onclick="() => Reopen(item.Id)">@item.Title</button>
            </li>
        }
    </ul>
}

@code {
    private SfDockingLayout dock;
    private bool showMenu;
    private List<(string Id, string Title)> closed = new();

    private void ToggleMenu() => showMenu = !showMenu;

    private async Task RefreshClosed()
    {
        var list = new List<(string Id, string Title)>();
        foreach (var info in await dock.GetClosedPanesAsync())
        {
            var pane = await dock.GetPaneAsync(info.PaneId);
            list.Add((info.PaneId, pane?.Title ?? info.PaneId));
        }

        closed = list;
        StateHasChanged();
    }

    private async Task Reopen(string id)
    {
        await dock.OpenPaneAsync(id);
        showMenu = false;
    }
}
```
![Restoring Closed Panes in Blazor Docking Layout](../images/restore-pane.gif)

After `OpenPaneAsync`, the layout triggers `LayoutChanged` with the `Open` kind, which refreshes the list.

## See also

* [State Management](../state-management#closed-pane-list)
* [Events](../events#close)
