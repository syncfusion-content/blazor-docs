---
layout: post
title: Z-Order in Blazor Image Editor | Syncfusion
description: Control the stacking order of annotations in Blazor Image Editor by bringing shapes forward or sending them backward.
platform: Blazor
control: Image Editor
documentation: ug
---

# Z-Order in Blazor Image Editor

The Image Editor supports z-order control to manage the stacking order of annotations. This capability is useful when designing templates such as greeting cards or posters, where arranging multiple annotations in the correct order is essential.

The following z-order actions are available:

- [Bring forward](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ImageEditor.SfImageEditor.html#Syncfusion_Blazor_ImageEditor_SfImageEditor_BringForwardAsync_System_String_) – Swap the annotation identified by its ID with the one directly above it.
- [Send backward](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ImageEditor.SfImageEditor.html#Syncfusion_Blazor_ImageEditor_SfImageEditor_SendBackwardAsync_System_String_) – Swap the annotation identified by its ID with the one directly below it.
- [Bring to front](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ImageEditor.SfImageEditor.html#Syncfusion_Blazor_ImageEditor_SfImageEditor_BringToFrontAsync_System_String_) – Move the annotation identified by its ID in front of all other annotations.
- [Send to back](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ImageEditor.SfImageEditor.html#Syncfusion_Blazor_ImageEditor_SfImageEditor_SendToBackAsync_System_String_) – Move the annotation identified by its ID behind all other annotations.

Each action works on one annotation, identified by its `ID`. The Image Editor assigns IDs in the form `shape_1`, `shape_2`, and so on. In the example below, `shape_3` is the third rectangle drawn, which is the green one. To reorder an annotation that a user selects, read its ID from the [ShapeSettings](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ImageEditor.ShapeSettings.html) objects returned by `GetShapesAsync` and pass that ID to the method.

The example sets `Toolbar` to an empty collection, which hides the default toolbar so that only the sample's buttons are used.

The following example demonstrates z-order support:

```cshtml
@using Syncfusion.Blazor.ImageEditor
@using Syncfusion.Blazor.Buttons

<div style="padding-bottom: 15px">
    <SfButton OnClick="DrawShapes">Draw Shapes</SfButton>
    <SfButton OnClick="BringForward">Bring Forward</SfButton>
    <SfButton OnClick="SendBackward">Send Backward</SfButton>
    <SfButton OnClick="BringToFront">Bring To Front</SfButton>
    <SfButton OnClick="SendToBack">Send To Back</SfButton>
</div>

<SfImageEditor @ref="ImageEditor" Toolbar="customToolbarItem" Height="400">
    <ImageEditorEvents Created="OpenAsync"></ImageEditorEvents>
</SfImageEditor>

@code {
    SfImageEditor ImageEditor;
    private List<ImageEditorToolbarItemModel> customToolbarItem = new List<ImageEditorToolbarItemModel>() { };
    private async Task OpenAsync()
    {
        await ImageEditor.OpenAsync("https://ej2.syncfusion.com/react/demos/src/image-editor/images/bridge.png");
    }

    private async Task DrawShapes()
    {
        ImageDimension Dimension = await ImageEditor.GetImageDimensionAsync();
        await ImageEditor.DrawRectangleAsync(Dimension.X.Value + 10, Dimension.Y.Value + 10, 150, 70, 2, "", "red");
        await ImageEditor.DrawRectangleAsync(Dimension.X.Value + 20, Dimension.Y.Value + 20, 150, 70, 2, "", "red");
        await ImageEditor.DrawRectangleAsync(Dimension.X.Value + 30, Dimension.Y.Value + 30, 150, 70, 2, "", "green");
        await ImageEditor.DrawRectangleAsync(Dimension.X.Value + 40, Dimension.Y.Value + 40, 150, 70, 2, "", "red");
    }

    private async Task BringForward()
    {
        await ImageEditor.BringForwardAsync("shape_3");
    }

    private async Task SendBackward()
    {
        await ImageEditor.SendBackwardAsync("shape_3");
    }

    private async Task BringToFront()
    {
        await ImageEditor.BringToFrontAsync("shape_3");
    }

    private async Task SendToBack()
    {
        await ImageEditor.SendToBackAsync("shape_3");
    }
}
```

![Blazor Image Editor z-order example](./images/blazor-image-editor-z-order.webp)