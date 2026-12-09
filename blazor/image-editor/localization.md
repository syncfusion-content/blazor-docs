---
layout: post
title: Localization in Blazor Image Editor | Syncfusion
description: Localize Blazor Image Editor toolbar tooltips, dialogs and labels using resource files and culture settings.
platform: Blazor
control: Image Editor
documentation: ug
---

# Localization in Blazor Image Editor

The [Blazor Image Editor](https://www.syncfusion.com/blazor-components/blazor-image-editor) component supports localization. The Image Editor localizes toolbar and tooltip text, annotation, crop, filter, finetune, frame, resize, redact and save dialog labels, and messages according to the culture.

## Localization using `.resx`

A resource file (.resx) is used to translate the static text of the Image Editor.

A resource file is an XML file that contains key-value pairs representing localized text. Refer to [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-11.0&viewFallbackFrom=aspnetcore-7.0) to learn how to configure and use localization in ASP.NET Core applications.

Add a `.resx` file to the [Resources](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization/provide-resources?view=aspnetcore-11.0) folder and enter the key value (Locale Keywords) in the **Name** column and the translated string in the **Value** column.

## Localization keys

The Image Editor uses the following keys from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `ImageEditor_Annotation` | Annotation |
| `ImageEditor_AnnotationEllipseText` | Ellipse |
| `ImageEditor_AnnotationLineText` | Line |
| `ImageEditor_AnnotationPathText` | Path |
| `ImageEditor_AnnotationPenText` | Pen |
| `ImageEditor_AnnotationRectangleText` | Rectangle |
| `ImageEditor_AnnotationText` | Add Text |
| `ImageEditor_AnnotationTooltip` | Annotation |
| `ImageEditor_Arrow` | Arrow |
| `ImageEditor_ArrowBar` | Bar |
| `ImageEditor_ArrowCircle` | Circle |
| `ImageEditor_ArrowCircleSolid` | Circle Solid |
| `ImageEditor_ArrowEnd` | End |
| `ImageEditor_ArrowEndContent` | Arrow Solid |
| `ImageEditor_ArrowNone` | None |
| `ImageEditor_ArrowSolid` | Arrow Solid |
| `ImageEditor_ArrowSquare` | Square |
| `ImageEditor_ArrowSquareSolid` | Square Solid |
| `ImageEditor_ArrowStart` | Start |
| `ImageEditor_ArrowStartContent` | None |
| `ImageEditor_Aspect_Tooltip` | Maintain aspect ratio |
| `ImageEditor_BlurTooltip` | Blur |
| `ImageEditor_BrightnessTooltip` | Brightness |
| `ImageEditor_BringForward` | Bring Forward |
| `ImageEditor_BringToFront` | Bring To Front |
| `ImageEditor_BrowseText` | Browse here... |
| `ImageEditor_CancelBtnTooltip` | Discard |
| `ImageEditor_CloneBtnTooltip` | Duplicate |
| `ImageEditor_ContrastTooltip` | Contrast |
| `ImageEditor_CropCircleText` | Circle |
| `ImageEditor_CropCustomText` | Custom |
| `ImageEditor_CropSelectionTooltip` | Selection |
| `ImageEditor_CropSquareText` | Square |
| `ImageEditor_CropTooltip` | Crop and Transform |
| `ImageEditor_DeleteBtnTooltip` | Remove |
| `ImageEditor_DialogContent` | Do you want to save the changes you made to the image? |
| `ImageEditor_DialogHeaderContent` | Confirm Save Changes |
| `ImageEditor_DialogNoContent` | No |
| `ImageEditor_DialogYesContent` | Yes |
| `ImageEditor_DragText` | Drag and drop your image here or |
| `ImageEditor_DropText` | Drop your image here or |
| `ImageEditor_EditTextBtnTooltip` | Edit |
| `ImageEditor_ExposureTooltip` | Exposure |
| `ImageEditor_FillColorTooltip` | Fill Color |
| `ImageEditor_FilterChromeTooltip` | Chrome |
| `ImageEditor_FilterColdTooltip` | Cold |
| `ImageEditor_FilterDefaultTooltip` | Default |
| `ImageEditor_FilterGrayscaleTooltip` | Grayscale |
| `ImageEditor_FilterInvertTooltip` | Invert |
| `ImageEditor_FilterSepiaTooltip` | Sepia |
| `ImageEditor_FilterTooltip` | Filter |
| `ImageEditor_FilterWarmTooltip` | Warm |
| `ImageEditor_FinetuneTooltip` | Finetune |
| `ImageEditor_FontColorTooltip` | Font Color |
| `ImageEditor_FontFamilyTooltip` | Font Family |
| `ImageEditor_FontSizeTooltip` | Font Size |
| `ImageEditor_FontStyleBoldText` | Bold |
| `ImageEditor_FontStyleItalicText` | Italic |
| `ImageEditor_FrameAmountTooltip` | Amount |
| `ImageEditor_FrameBevel` | Bevel |
| `ImageEditor_FrameBorderDashed` | Dashed |
| `ImageEditor_FrameBorderDotted` | Dotted |
| `ImageEditor_FrameBorderSolid` | Solid |
| `ImageEditor_FrameBorderTooltip` | Border |
| `ImageEditor_FrameColorTooltip` | Color |
| `ImageEditor_FrameGradientTooltip` | Gradient Color |
| `ImageEditor_FrameHook` | Hook |
| `ImageEditor_FrameInset` | Inset |
| `ImageEditor_FrameLine` | Line |
| `ImageEditor_FrameMat` | Mat |
| `ImageEditor_FrameNone` | None |
| `ImageEditor_FrameOffsetTooltip` | Offset |
| `ImageEditor_FrameRadiusTooltip` | Radius |
| `ImageEditor_FrameSizeTooltip` | Size |
| `ImageEditor_FrameText` | Frame |
| `ImageEditor_HorizontalFlipBtnTooltip` | Horizontal Flip |
| `ImageEditor_HueTooltip` | Hue |
| `ImageEditor_NonAspect_Tooltip` | Maintain non aspect ratio |
| `ImageEditor_OkBtnTooltip` | Apply |
| `ImageEditor_OpacityTooltip` | Opacity |
| `ImageEditor_OutlineColor` | Outline Color |
| `ImageEditor_PenStrokeContent` | Small |
| `ImageEditor_Pixel_Size` | Pixel Size |
| `ImageEditor_Pixelate` | Pixelate |
| `ImageEditor_RectRadius` | Border Radius |
| `ImageEditor_Redact` | Redact |
| `ImageEditor_RedoTooltip` | Redo |
| `ImageEditor_ResetBtnTooltip` | Reset |
| `ImageEditor_ResizeHeight` | Height |
| `ImageEditor_ResizeHeightText` | H |
| `ImageEditor_ResizeText` | Resize |
| `ImageEditor_ResizeWidth` | Width |
| `ImageEditor_ResizeWidthText` | W |
| `ImageEditor_SaturationTooltip` | Saturation |
| `ImageEditor_SaveBtnTooltip` | Save |
| `ImageEditor_SaveCustomBtnTooltip` | Custom |
| `ImageEditor_SaveDialogClose` | Close |
| `ImageEditor_SaveDialogDownload` | Download |
| `ImageEditor_SaveDialogHeader` | Save As |
| `ImageEditor_SaveDialogImageFormat` | Format |
| `ImageEditor_SaveDialogImageName` | Image name |
| `ImageEditor_SaveDialogImageQuality` | Quality |
| `ImageEditor_SaveImageQualityGood` | Good |
| `ImageEditor_SaveImageQualityGreat` | Great |
| `ImageEditor_SaveImageQualityHighest` | Highest |
| `ImageEditor_SaveImageSize` | Image Size:  |
| `ImageEditor_SaveInfoTooltip` | The image quality option is only available for JPEG format |
| `ImageEditor_SendBackward` | Send Backward |
| `ImageEditor_SendToBack` | Send To Back |
| `ImageEditor_ShapeStrokeContent` | Small |
| `ImageEditor_ShapeStrokeLargeText` | Large |
| `ImageEditor_ShapeStrokeMediumText` | Medium |
| `ImageEditor_ShapeStrokeSmallText` | Small |
| `ImageEditor_ShapeStrokeXLargeText` | X-Large |
| `ImageEditor_ShapeStrokeXSmallText` | X-Small |
| `ImageEditor_SliderLabel` | Brightness |
| `ImageEditor_StraightenTooltip` | Straighten |
| `ImageEditor_StrokeColorTooltip` | Stroke Color |
| `ImageEditor_StrokeWidthTooltip` | Stroke Width |
| `ImageEditor_Support_AND` | and |
| `ImageEditor_SupportText` | Supports: |
| `ImageEditor_TransformFlipHorizontalText` | Horizontal |
| `ImageEditor_TransformFlipVerticalText` | Vertical |
| `ImageEditor_TransformRotateLeftText` | Rotate Left |
| `ImageEditor_TransformRotateRightText` | Rotate Right |
| `ImageEditor_TransformTooltip` | Transform |
| `ImageEditor_TransparencyBtnTooltip` | Transparency |
| `ImageEditor_UndoTooltip` | Undo |
| `ImageEditor_UnSupportedDialogContent` | The selected file is unsupported. |
| `ImageEditor_UnSupportedDialogHeaderContent` | Unsupported file |
| `ImageEditor_UnSupportedDialogOkContent` | OK |
| `ImageEditor_UploaderTooltip` | Browse |
| `ImageEditor_VerticalFlipBtnTooltip` | Vertical Flip |
| `ImageEditor_ZoomInTooltip` | Zoom In |
| `ImageEditor_ZoomOutTooltip` | Zoom Out |
| `ImageEditor_ZOrderTooltip` | Z-Order |

N> Download the default and culture-specific resource files from the [blazor-locale](https://github.com/syncfusion/blazor-locale) repository. Update the resource files whenever you upgrade the Syncfusion® Blazor NuGet packages to avoid mismatched strings.

## Set up localization

Follow the [common Blazor localization guide](../common/localization) for resource placement, culture configuration, and registering `SyncfusionLocalizer`.

## Add Image Editor component

Add the Blazor Image Editor component to a Razor file. This guide uses a Blazor Web App with the **Auto** interactive render mode.

The custom **Rotate** toolbar item below uses hard-coded text, which is not localized by `SfResources.resx`.

{% tabs %}

{% highlight razor tabtitle="Home.razor" %}

@page "/"
@rendermode InteractiveAuto

@using Syncfusion.Blazor.ImageEditor
@using Syncfusion.Blazor.Navigations

<SfImageEditor @ref="ImageEdit" Toolbar="customToolbarItem" Height="400">
    <ImageEditorEvents Created="OpenAsync" ToolbarItemClicked="ToolbarItemClicked"></ImageEditorEvents>
</SfImageEditor>

@code {
    SfImageEditor? ImageEdit;
    private List<ImageEditorToolbarItemModel> customToolbarItem = new List<ImageEditorToolbarItemModel>()
    {
        new ImageEditorToolbarItemModel { Name = "Open" },
        new ImageEditorToolbarItemModel { Name = "Undo" },
        new ImageEditorToolbarItemModel { Name = "Redo" },
        new ImageEditorToolbarItemModel { Name = "Zoom" },
        new ImageEditorToolbarItemModel { Name = "Annotation" },
        new ImageEditorToolbarItemModel { Name = "Save" },
        new ImageEditorToolbarItemModel { Text = "Rotate", TooltipText = "Rotate", Align = ItemAlign.Center }
    };

    private async Task OpenAsync()
    {
        if (ImageEdit is not null)
        {
            await ImageEdit.OpenAsync("https://blazor.syncfusion.com/documentation/image-editor/images/blazor-image-editor-open.webp");
        }
    }

    private async Task ToolbarItemClicked(Syncfusion.Blazor.Navigations.ClickEventArgs args)
    {
        if (args.Item.Text == "Rotate" && ImageEdit is not null)
        {
            await ImageEdit.RotateAsync(90);
        }
    }
}

{% endhighlight %}

{% endtabs %}

## Run the application

Run the application using <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS) to display the Blazor Image Editor with the selected culture.

![Blazor Localization Image Editor component](./images/blazor-localization-imageeditor-component.webp)

N> Explore the [Blazor Image Editor example](https://blazor.syncfusion.com/demos/image-editor/default-functionalities?theme=fluent2) to learn how to render and configure the component.

## See also

* [Localization in Blazor components](../common/localization)
