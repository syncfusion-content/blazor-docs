---
layout: post
title: Prevent a pane from closing in Blazor Docking Layout | Syncfusion
description: Learn how to prevent a pane from being closed in the Blazor Docking Layout, either always or only when it has unsaved changes.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Prevent a pane from closing in Blazor Docking Layout

There are two ways to stop a pane from closing: turn the close option off, or cancel the close in an event.

## Always keep a pane open

Set `AllowClose` to `false` on the pane. The close button is removed from its tab, and the <kbd>Delete</kbd> key does nothing for it. Setting `IsLocked` to `true` also blocks closing, and blocks dragging as well.

```cshtml
@using Syncfusion.Blazor.Layouts

<div style="height:300px;">
    <SfDockingLayout ID="noclose-dock">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px" AllowClose="false"><p>Always open</p></DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>
```

N> `AllowClose="false"` restricts the user only. `ClosePaneAsync` still closes the pane. Use the event below to block closing from code too.

## Keep a pane open when it has unsaved changes

Handle the `OnPaneClose` event and set `Cancel` to `true`. The `Trigger` property tells whether the user or your code requested the close.

```cshtml
@using Syncfusion.Blazor.Layouts


<div style="height:300px;">
    <SfDockingLayout ID="cancel-close-dock" OnPaneClose="OnPaneCloseHandler">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="notes" Title="Notes" Size="220px">
                <textarea @bind="notesText" @bind:event="oninput"></textarea>
            </DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

@code {
    private string notesText = string.Empty;

    private void OnPaneCloseHandler(PaneCloseEventArgs args)
    {
        if (args.PaneId == "notes" && notesText.Length > 0)
        {
            args.Cancel = true;
        }
    }
}
```

The layout waits for the handler for the time set in `CancelableEventTimeout` (250 ms by default). Do the check in memory, or increase `CancelableEventTimeout` when it needs more time. See [Cancelable event timeout](../events#cancelable-event-timeout).

## See also

* [Panes](../panes#pane-permissions)
* [State Management](../state-management#close-and-reopen-panes)
