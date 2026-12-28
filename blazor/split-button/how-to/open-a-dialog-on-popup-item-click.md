---
layout: post
title: Open a Dialog on Popup Click in Blazor Split Button | Syncfusion®
description: Open a Blazor Dialog when a Split Button popup item is selected by handling the ItemSelected event and invoking the Dialog's ShowAsync method.
platform: Blazor
control: Split Button
documentation: ug
---

# Open a dialog on a Split Button popup item click

## Overview

Use the [Blazor Split Button](https://www.syncfusion.com/blazor-components/blazor-split-button)'s `ItemSelected` event to respond when a user selects an item from its standard dropdown menu. The event handler receives a [MenuEventArgs](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.MenuEventArgs.html) instance; inspect its [Item](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.MenuEventArgs.html#Syncfusion_Blazor_SplitButtons_MenuEventArgs_Item) property to determine which [DropDownMenuItem](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.DropDownMenuItem.html) was selected. This is useful when an action needs additional input or confirmation before it runs.

## Configuration

Add a [SplitButtonEvents](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SplitButtonEvents.html) child and assign a handler to its [ItemSelected](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SplitButtonEvents.html#Syncfusion_Blazor_SplitButtons_SplitButtonEvents_ItemSelected) callback. It is raised for a selected dropdown item, not for the primary button click.

The example uses [Blazor Dialog](https://www.syncfusion.com/blazor-components/blazor-dialog) (`SfDialog`) visibility methods: call [ShowAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Popups.SfDialog.html#Syncfusion_Blazor_Popups_SfDialog_ShowAsync_System_Nullable_System_Boolean__) after identifying the Delete item, then call [HideAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Popups.SfDialog.html#Syncfusion_Blazor_Popups_SfDialog_HideAsync_System_String_) from the dialog's confirmation or cancellation button. Keep the actual delete operation in the confirmation handler.

## Example

This document-management example asks for confirmation before removing the current document from its in-memory sample list. Selecting **Cancel** only closes the dialog; the document is not removed.

```cshtml
@using System.Collections.Generic
@using System.Threading.Tasks
@using Syncfusion.Blazor.SplitButtons
@using Syncfusion.Blazor.Popups

<SfSplitButton Content="Document actions">
    <SplitButtonEvents ItemSelected="HandleItemSelected"></SplitButtonEvents>
    <DropDownMenuItems>
        <DropDownMenuItem Id="rename" Text="Rename"></DropDownMenuItem>
        <DropDownMenuItem Id="delete" Text="Delete"></DropDownMenuItem>
    </DropDownMenuItems>
</SfSplitButton>

@if (Documents.Count > 0)
{
    <p>Current document: @Documents[0]</p>
}
else
{
    <p>No document is currently available.</p>
}
<p role="status">@StatusMessage</p>

<SfDialog @ref="DeleteDialog"
          Header="Delete document?"
          Content="Are you sure you want to delete the current document? This action cannot be undone."
          Width="350px"
          IsModal="true"
          Visible="false"
          ShowCloseIcon="false">
    <DialogButtons>
        <DialogButton Content="Delete" IsPrimary="true" OnClick="ConfirmDelete"></DialogButton>
        <DialogButton Content="Cancel" OnClick="CancelDelete"></DialogButton>
    </DialogButtons>
</SfDialog>

@code {
    private SfDialog DeleteDialog;
    private List<string> Documents { get; } = new List<string> { "Quarterly report.docx" };
    private string PendingDocumentName { get; set; } = string.Empty;
    private string StatusMessage { get; set; } = "Choose an action for the current document.";

    private async Task HandleItemSelected(MenuEventArgs args)
    {
        if (args.Item.Id == "delete" && Documents.Count > 0)
        {
            PendingDocumentName = Documents[0];
            await DeleteDialog.ShowAsync();
        }
        else if (args.Item.Id == "rename")
        {
            StatusMessage = "Rename selected.";
        }
    }

    private async Task ConfirmDelete()
    {
        if (string.IsNullOrEmpty(PendingDocumentName))
        {
            return;
        }

        Documents.Remove(PendingDocumentName);
        StatusMessage = $"{PendingDocumentName} deleted.";
        PendingDocumentName = string.Empty;
        await DeleteDialog.HideAsync();
    }

    private async Task CancelDelete()
    {
        PendingDocumentName = string.Empty;
        StatusMessage = "Deletion canceled.";
        await DeleteDialog.HideAsync();
    }
}
```

![Dialog example for a Blazor Split Button popup action](./../images/blazor-splitbutton-dialog.webp)

## Real-world usage scenario

In a document-management application, selecting **Delete** should identify the current document and open a modal confirmation dialog. Only the dialog's confirm callback should invoke the application's delete service; canceling or dismissing the dialog must leave the document unchanged. Replace the sample's in-memory `Documents.Remove` call with the persistence operation and update the UI only after that operation succeeds.