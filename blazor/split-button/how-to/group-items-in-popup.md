---
layout: post
title: How to group items in Blazor Split Button popup | Syncfusion
description: Group items in Blazor Split Button popup by rendering a ListView with grouping inside PopupContent for organized menus.
platform: Blazor
control: Split Button
documentation: ug
---

# Group items in the Split Button popup

## Overview

Grouping popup actions makes a longer menu easier to scan by placing related commands under category headings. For example, a document editor can keep common clipboard operations separate from less frequently used paste options.

The [Blazor Split Button](https://www.syncfusion.com/blazor-components/blazor-split-button)'s [PopupContent](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_PopupContent) accepts custom Razor content and **replaces the default popup menu content**. Render a [Blazor ListView](https://www.syncfusion.com/blazor-components/blazor-listview) (`SfListView`) in that content and configure the ListView's data and grouping fields.

## Configuration

| API | Purpose |
| --- | --- |
| [PopupContent](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_PopupContent) | A `RenderFragment` that supplies custom popup content. When used, the default Split Button dropdown menu items are replaced by this content. |
| [SfListView.DataSource](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Lists.SfListView-1.html#Syncfusion_Blazor_Lists_SfListView_1_DataSource) | Provides the `IEnumerable<TValue>` collection displayed in the ListView. |
| [ListViewFieldSettings.Text](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Lists.ListViewFieldSettings-1.html#Syncfusion_Blazor_Lists_ListViewFieldSettings_1_Text) | Maps each data record's display text to a property such as `Text`. |
| [ListViewFieldSettings.GroupBy](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Lists.ListViewFieldSettings-1.html#Syncfusion_Blazor_Lists_ListViewFieldSettings_1_GroupBy) | Names the data property, such as `Category`, used to group records. |
| [SfListView.SortOrder](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Lists.SfListView-1.html#Syncfusion_Blazor_Lists_SfListView_1_SortOrder) | Controls ListView item ordering with `None`, `Ascending`, or `Descending`. Use `None` to retain the supplied data order. |
| [ListViewEvents.Clicked](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Lists.ListViewEvents-1.html#Syncfusion_Blazor_Lists_ListViewEvents_1_Clicked) | Handles clicks on custom ListView rows. The callback receives `ClickEventArgs<TValue>`. |

## Example

This example groups clipboard commands into Basic Actions and Advanced Actions. Since the ListView is custom popup content, its own `Clicked` event handles a selected row; the Split Button's `ItemSelected` event does not handle interactions inside this ListView.

```cshtml
@using System.Collections.Generic
@using Syncfusion.Blazor.SplitButtons
@using Syncfusion.Blazor.Lists

<SfSplitButton Content="Paste">
    <SplitButtonEvents Clicked="HandlePrimaryClick"></SplitButtonEvents>
    <PopupContent>
        <div style="width: 260px;">
            <SfListView TValue="ClipboardAction"
                        DataSource="@ClipboardActions"
                        SortOrder="Syncfusion.Blazor.Lists.SortOrder.None">
                <ListViewFieldSettings TValue="ClipboardAction"
                                       Id="Id"
                                       Text="Text"
                                       GroupBy="Category">
                </ListViewFieldSettings>
                <ListViewEvents TValue="ClipboardAction"
                                Clicked="HandleActionClick">
                </ListViewEvents>
            </SfListView>
        </div>
    </PopupContent>
</SfSplitButton>

<p role="status">@StatusMessage</p>

@code {
    private List<ClipboardAction> ClipboardActions { get; } = new List<ClipboardAction>
    {
        new ClipboardAction { Id = "cut", Text = "Cut", Category = "Basic Actions" },
        new ClipboardAction { Id = "copy", Text = "Copy", Category = "Basic Actions" },
        new ClipboardAction { Id = "paste", Text = "Paste", Category = "Basic Actions" },
        new ClipboardAction { Id = "paste-special", Text = "Paste Special", Category = "Advanced Actions" },
        new ClipboardAction { Id = "paste-link", Text = "Paste as Hyperlink", Category = "Advanced Actions" },
        new ClipboardAction { Id = "paste-formula", Text = "Paste as Formula", Category = "Advanced Actions" }
    };

    private string StatusMessage { get; set; } = "Choose a clipboard action.";

    private void HandlePrimaryClick(Syncfusion.Blazor.SplitButtons.ClickEventArgs args)
    {
        StatusMessage = "The primary Paste action was clicked.";
    }

    private void HandleActionClick(Syncfusion.Blazor.Lists.ClickEventArgs<ClipboardAction> args)
    {
        if (args.ItemData is not null)
        {
            StatusMessage = $"{args.ItemData.Text} selected.";
        }
    }

    public class ClipboardAction
    {
        public string Id { get; set; } = string.Empty;
        public string Text { get; set; } = string.Empty;
        public string Category { get; set; } = string.Empty;
    }
}
```

`ClipboardAction` is the row model. `Id` provides a stable key, `Text` is mapped to the visible action label, and `Category` supplies the group heading. `GroupBy="Category"` creates the two groups from the matching values in the data.

![Grouped items in the Blazor Split Button popup using ListView](./../images/blazor-splitbutton-grouping.webp)

## Real-world usage scenario

In a document editor, grouping Cut, Copy, and Paste under **Basic Actions** keeps the common operations easy to find, while Paste Special, Paste as Hyperlink, and Paste as Formula can live under **Advanced Actions**. The same data-driven pattern works for grouped export formats in an administrative dashboard or grouped workflow commands.
