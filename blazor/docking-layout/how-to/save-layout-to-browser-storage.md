---
layout: post
title: Save Syncfusion Blazor Docking Layout to Browser Storage
description: Learn how to save the Blazor Docking Layout arrangement to the browser local storage and restore it when the page opens again.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Save the layout to browser storage in Blazor Docking Layout

This article shows how to keep the arrangement of the Docking Layout in the browser `localStorage`, so that the user finds the layout as they left it.

The layout is saved in the [LayoutChanged](../events#active-pane-and-layout-changes) event, which is triggered after every completed layout change. It is restored with `LoadLayoutAsync` after the first render, because `localStorage` is not available during prerendering.

```cshtml
@using Syncfusion.Blazor.Layouts
@inject IJSRuntime JS

<div style="height:400px;">
    <SfDockingLayout @ref="dock" ID="storage-dock" LayoutChanged="SaveLayout"
                     LoadFailed="@(args => Console.WriteLine($"Stored layout ignored: {args.Message}"))">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px"><p>Explorer</p></DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true"><p>Editor</p></DockingLayoutPane>
            <DockingLayoutPane Id="output" Title="Output" Size="240px"><p>Output</p></DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

<button class="e-btn e-primary" @onclick="ResetAsync">Reset layout</button>

@code {
    private const string StorageKey = "my-app.docking-layout";
    private SfDockingLayout dock;
    private bool loading;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (!firstRender)
        {
            return;
        }

        string saved = await JS.InvokeAsync<string>("localStorage.getItem", StorageKey);
        if (!string.IsNullOrEmpty(saved))
        {
            loading = true;
            await dock.LoadLayoutAsync(saved);
            loading = false;
        }
    }

    private async Task SaveLayout(LayoutChangeEventArgs args)
    {
        if (!loading)
        {
            await JS.InvokeVoidAsync("localStorage.setItem", StorageKey, args.Layout);
        }
    }

    private async Task ResetAsync()
    {
        await dock.ResetLayoutAsync();
        await JS.InvokeVoidAsync("localStorage.removeItem", StorageKey);
    }
}
```
![Saving and Restoring Layout in Blazor Docking Layout](../images/reset-layout.gif)

Follow these points:

* Declare every pane that the saved layout can contain. A saved layout that names a pane that is not declared is rejected, and the `LoadFailed` event is triggered.
* Use a storage key that is specific to your application and page.
* The stored text can be edited by the user. `LoadLayoutAsync` validates it, and the current layout stays unchanged when it is not valid.

## See also

* [State Management](../state-management#persistence-scenarios)
* [Events](../events)
