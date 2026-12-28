---
layout: post
title: Set the Disabled State in Blazor Split Button | Syncfusion®
description: Disable a Blazor Split Button by setting the Disabled property to true so users cannot trigger the primary action or open the popup.
platform: Blazor
control: Split Button
documentation: ug
---

# Set the disabled state of a Split Button

## Overview

The [Disabled](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_Disabled) property controls whether the [Blazor Split Button](https://www.syncfusion.com/blazor-components/blazor-split-button) can be used. When `Disabled` is `true`, the primary action and the dropdown are non-interactive and the component displays its disabled appearance. The property is a Boolean and defaults to `false`.

Disable the entire component when none of its actions are currently available, such as Save before a document has changed. If only one dropdown action is unavailable, keep the Split Button enabled and set the [DropDownMenuItem.Disabled](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.DropDownMenuItem.html#Syncfusion_Blazor_SplitButtons_DropDownMenuItem_Disabled) property on that item instead.

## Configuration

| API | Purpose |
| --- | --- |
| [Disabled](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_Disabled) | Boolean controlling interaction with the primary button and dropdown. Defaults to `false`; set it to `true` or bind it to state. |
| [Content](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.SfSplitButton.html#Syncfusion_Blazor_SplitButtons_SfSplitButton_Content) | String label displayed on the primary button. |
| [DropDownMenuItems](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.DropDownMenuItems.html) | Child-content tag that declares the actions shown in the popup. Each item's `Text` supplies its label. |
| [DropDownMenuItem.Disabled](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.SplitButtons.DropDownMenuItem.html#Syncfusion_Blazor_SplitButtons_DropDownMenuItem_Disabled) | Boolean to disable only an individual popup action while leaving the Split Button available. |

Set `Disabled="true"` for a fixed, initially disabled component. For dynamic state, bind `Disabled` to a Boolean expression such as `Disabled="@(!HasUnsavedChanges)"`; when the parent state changes and the component re-renders, the disabled state updates. Use `DropDownMenuItem.Disabled` instead when only one action is unavailable.

## Example

### Static disabled state

```cshtml
@using Syncfusion.Blazor.SplitButtons

<SfSplitButton Content="Save" Disabled="true" IconCss="e-icons e-save">
    <DropDownMenuItems>
        <DropDownMenuItem Text="Save as..."></DropDownMenuItem>
        <DropDownMenuItem Text="Save and close"></DropDownMenuItem>
    </DropDownMenuItems>
</SfSplitButton>
```

### Dynamic state for a document editor

The Save Split Button stays disabled until the user marks the document as changed. In a real editor, clear the unsaved state after the save operation has completed successfully.

```cshtml
@using Syncfusion.Blazor.SplitButtons

<p>Document state: @(HasUnsavedChanges ? "Unsaved changes" : "No pending changes")</p>
<button @onclick="MarkDocumentChanged">Edit document</button>

<SfSplitButton Content="Save"
               IconCss="e-icons e-save"
               Disabled="@(!HasUnsavedChanges)">
    <SplitButtonEvents Clicked="SaveDocument"></SplitButtonEvents>
    <DropDownMenuItems>
        <DropDownMenuItem Text="Save as..."></DropDownMenuItem>
        <DropDownMenuItem Text="Save and close"></DropDownMenuItem>
    </DropDownMenuItems>
</SfSplitButton>

<p role="status">@StatusMessage</p>

@code {
    private bool HasUnsavedChanges { get; set; }
    private string StatusMessage { get; set; } = "The document is up to date.";

    private void MarkDocumentChanged()
    {
        HasUnsavedChanges = true;
        StatusMessage = "The document has unsaved changes.";
    }

    private void SaveDocument(Syncfusion.Blazor.SplitButtons.ClickEventArgs args)
    {
        HasUnsavedChanges = false;
        StatusMessage = "Changes marked as saved in this example.";
    }
}
```

To disable only one menu action while leaving the primary Save button and other menu items active, bind that item's property instead:

```cshtml
@using Syncfusion.Blazor.SplitButtons

<SfSplitButton Content="Save">
    <DropDownMenuItems>
        <DropDownMenuItem Text="Save as..."></DropDownMenuItem>
        <DropDownMenuItem Text="Export as PDF" Disabled="@(!CanExportPdf)"></DropDownMenuItem>
    </DropDownMenuItems>
</SfSplitButton>

@code {
    private bool CanExportPdf { get; set; }
}
```

![Blazor Split Button displayed in the disabled state](./../images/blazor-splitbutton-disabled-state.webp)

## Real-world usage scenario

In a document editor, keep Save disabled when the loaded document has no pending changes. Set the application's dirty-state flag when the user edits content, then clear it only after the save request succeeds. This avoids enabling Save unnecessarily and prevents the UI from implying that changes were persisted when a request fails.