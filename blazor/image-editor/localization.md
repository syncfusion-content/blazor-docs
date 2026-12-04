---
layout: post
title: Localization in Blazor Image Editor | Syncfusion
description: Localize Blazor Image Editor toolbar tooltips, dialogs and labels using resource files and culture settings.
platform: Blazor
control: Image Editor
documentation: ug
---

# Localization in Blazor Image Editor

The [Blazor Image Editor](https://www.syncfusion.com/blazor-components/blazor-image-editor) component supports localization. The Image Editor localizes toolbar and tooltip text, annotation, crop, filter, finetune, frame, resize, redact and save dialog labels, and messages. Localization uses the common Syncfusion® Blazor localization infrastructure, in which the component reads its UI strings from a shared resource file (`SfResources.resx`) through the `ISyncfusionStringLocalizer` service.

## Localization keys

The Image Editor uses the following keys from `SfResources.resx`.

| Resource key | Default (en-US) value |
|---|---|
| `ImageEditor_TransformRotateLeftText` | Rotate Left |
| `ImageEditor_AnnotationText` | Add Text |
| `ImageEditor_AnnotationPathText` | Path |
| `ImageEditor_AnnotationEllipseText` | Ellipse |
| `ImageEditor_AnnotationRectangleText` | Rectangle |
| `ImageEditor_AnnotationLineText` | Line |
| `ImageEditor_AnnotationPenText` | Pen |
| `ImageEditor_CropCircleText` | Circle |
| `ImageEditor_CropSquareText` | Square |
| `ImageEditor_CropCustomText` | Custom |
| `ImageEditor_BlurTooltip` | Blur |
| `ImageEditor_SaturationTooltip` | Saturation |
| `ImageEditor_TransformTooltip` | Transform |
| `ImageEditor_DeleteBtnTooltip` | Remove |
| `ImageEditor_ContrastTooltip` | Contrast |
| `ImageEditor_ArrowSquareSolid` | Square Solid |
| `ImageEditor_FillColorTooltip` | Fill Color |
| `ImageEditor_ExposureTooltip` | Exposure |
| `ImageEditor_PenStrokeContent` | Small |
| `ImageEditor_ArrowSquare` | Square |
| `ImageEditor_HueTooltip` | Hue |
| `ImageEditor_FilterChromeTooltip` | Chrome |
| `ImageEditor_FilterColdTooltip` | Cold |
| `ImageEditor_ZoomInTooltip` | Zoom In |
| `ImageEditor_FilterWarmTooltip` | Warm |
| `ImageEditor_FilterGrayscaleTooltip` | Grayscale |
| `ImageEditor_FilterSepiaTooltip` | Sepia |
| `ImageEditor_FilterTooltip` | Filter |
| `ImageEditor_ShapeStrokeContent` | Small |
| `ImageEditor_CloneBtnTooltip` | Duplicate |
| `ImageEditor_DialogContent` | Do you want to save the changes you made to the image? |
| `ImageEditor_ArrowSolid` | Arrow Solid |
| `ImageEditor_AnnotationTooltip` | Annotation |
| `ImageEditor_ArrowNone` | None |
| `ImageEditor_TransformFlipVerticalText` | Vertical |
| `ImageEditor_TransformFlipHorizontalText` | Horizontal |
| `ImageEditor_TransformRotateRightText` | Rotate Right |
| `ImageEditor_StrokeColorTooltip` | Stroke Color |
| `ImageEditor_OpacityTooltip` | Opacity |
| `ImageEditor_StrokeWidthTooltip` | Stroke Width |
| `ImageEditor_OkBtnTooltip` | Apply |
| `ImageEditor_BrightnessTooltip` | Brightness |
| `ImageEditor_DialogHeaderContent` | Confirm Save Changes |
| `ImageEditor_CancelBtnTooltip` | Discard |
| `ImageEditor_FilterInvertTooltip` | Invert |
| `ImageEditor_ArrowCircleSolid` | Circle Solid |
| `ImageEditor_FontFamilyTooltip` | Font Family |
| `ImageEditor_FontStyleBoldText` | Bold |
| `ImageEditor_ArrowCircle` | Circle |
| `ImageEditor_CropSelectionTooltip` | Selection |
| `ImageEditor_ShapeStrokeXLargeText` | X-Large |
| `ImageEditor_ShapeStrokeLargeText` | Large |
| `ImageEditor_FontSizeTooltip` | Font Size |
| `ImageEditor_FontColorTooltip` | Font Color |
| `ImageEditor_ShapeStrokeMediumText` | Medium |
| `ImageEditor_ZoomOutTooltip` | Zoom Out |
| `ImageEditor_DialogYesContent` | Yes |
| `ImageEditor_ShapeStrokeSmallText` | Small |
| `ImageEditor_SliderLabel` | Brightness |
| `ImageEditor_UploaderTooltip` | Browse |
| `ImageEditor_CropTooltip` | Crop and Transform |
| `ImageEditor_FinetuneTooltip` | Finetune |
| `ImageEditor_ResetBtnTooltip` | Reset |
| `ImageEditor_Arrow` | Arrow |
| `ImageEditor_ArrowBar` | Bar |
| `ImageEditor_SaveBtnTooltip` | Save |
| `ImageEditor_ArrowEndContent` | Arrow Solid |
| `ImageEditor_ArrowStartContent` | None |
| `ImageEditor_ArrowEnd` | End |
| `ImageEditor_ArrowStart` | Start |
| `ImageEditor_EditTextBtnTooltip` | Edit |
| `ImageEditor_RedoTooltip` | Redo |
| `ImageEditor_DialogNoContent` | No |
| `ImageEditor_UndoTooltip` | Undo |
| `ImageEditor_FilterDefaultTooltip` | Default |
| `ImageEditor_FontStyleItalicText` | Italic |
| `ImageEditor_ShapeStrokeXSmallText` | X-Small |
| `ImageEditor_UnSupportedDialogHeaderContent` | Unsupported file |
| `ImageEditor_UnSupportedDialogContent` | The selected file is unsupported. |
| `ImageEditor_UnSupportedDialogOkContent` | OK |
| `ImageEditor_DragText` | Drag and drop your image here or |
| `ImageEditor_DropText` | Drop your image here or |
| `ImageEditor_BrowseText` | Browse here... |
| `ImageEditor_SupportText` | Supports: |
| `ImageEditor_ResizeText` | Resize |
| `ImageEditor_ResizeWidth` | Width |
| `ImageEditor_ResizeHeight` | Height |
| `ImageEditor_NonAspect_Tooltip` | Maintain non aspect ratio |
| `ImageEditor_Aspect_Tooltip` | Maintain aspect ratio |
| `ImageEditor_HorizontalFlipBtnTooltip` | Horizontal Flip |
| `ImageEditor_VerticalFlipBtnTooltip` | Vertical Flip |
| `ImageEditor_TransparencyBtnTooltip` | Transparency |
| `ImageEditor_FrameText` | Frame |
| `ImageEditor_FrameNone` | None |
| `ImageEditor_FrameMat` | Mat |
| `ImageEditor_FrameBevel` | Bevel |
| `ImageEditor_FrameLine` | Line |
| `ImageEditor_FrameInset` | Inset |
| `ImageEditor_FrameHook` | Hook |
| `ImageEditor_FrameColorTooltip` | Color |
| `ImageEditor_FrameSizeTooltip` | Size |
| `ImageEditor_FrameOffsetTooltip` | Offset |
| `ImageEditor_FrameRadiusTooltip` | Radius |
| `ImageEditor_FrameAmountTooltip` | Amount |
| `ImageEditor_ResizeWidthText` | W |
| `ImageEditor_ResizeHeightText` | H |
| `ImageEditor_FrameBorderTooltip` | Border |
| `ImageEditor_FrameBorderSolid` | Solid |
| `ImageEditor_FrameBorderDashed` | Dashed |
| `ImageEditor_FrameBorderDotted` | Dotted |
| `ImageEditor_FrameGradientTooltip` | Gradient Color |
| `ImageEditor_StraightenTooltip` | Straighten |
| `ImageEditor_Annotation` | Annotation |
| `ImageEditor_SaveDialogHeader` | Save As |
| `ImageEditor_SaveDialogClose` | Close |
| `ImageEditor_SaveDialogDownload` | Download |
| `ImageEditor_SaveImageSize` | Image Size:  |
| `ImageEditor_SaveCustomBtnTooltip` | Custom |
| `ImageEditor_SaveImageQualityGood` | Good |
| `ImageEditor_SaveImageQualityGreat` | Great |
| `ImageEditor_SaveImageQualityHighest` | Highest |
| `ImageEditor_SaveDialogImageQuality` | Quality |
| `ImageEditor_SaveInfoTooltip` | The image quality option is only available for JPEG format |
| `ImageEditor_SaveDialogImageName` | Image name |
| `ImageEditor_SaveDialogImageFormat` | Format |
| `ImageEditor_ZOrderTooltip` | Z-Order |
| `ImageEditor_BringToFront` | Bring To Front |
| `ImageEditor_BringForward` | Bring Forward |
| `ImageEditor_SendToBack` | Send To Back |
| `ImageEditor_SendBackward` | Send Backward |
| `ImageEditor_OutlineColor` | Outline Color |
| `ImageEditor_RectRadius` | Border Radius |
| `ImageEditor_Redact` | Redact |
| `ImageEditor_Pixelate` | Pixelate |
| `ImageEditor_Pixel_Size` | Pixel Size |
| `ImageEditor_Support_AND` | and |

N> Download the default and culture-specific resource files from the [blazor-locale](https://github.com/syncfusion/blazor-locale) repository. Update the resource files whenever you upgrade the Syncfusion® Blazor NuGet packages to avoid mismatched strings.

## Set up localization

1. Add the default `SfResources.resx` file and the culture-specific files (for example, `SfResources.de.resx`) to the **Resources** folder of the application, and set **Access Modifier** of `SfResources.resx` to **Public**.
2. Create a class that implements `ISyncfusionStringLocalizer` and returns the `ResourceManager` of `SfResources`.

{% tabs %}

{% highlight c# tabtitle="SyncfusionLocalizer.cs" %}

using Syncfusion.Blazor;

public class SyncfusionLocalizer : ISyncfusionStringLocalizer
{
    public string GetText(string key)
    {
        return this.ResourceManager.GetString(key);
    }

    public System.Resources.ResourceManager ResourceManager
    {
        get
        {
            // Replace the ApplicationNamespace with your application name.
            return ApplicationNamespace.Resources.SfResources.ResourceManager;
        }
    }
}

{% endhighlight %}

{% endtabs %}

3. Register the localizer and the Syncfusion® Blazor services in the **Program.cs** file.

{% tabs %}

{% highlight c# tabtitle="Program.cs" %}

using Syncfusion.Blazor;

builder.Services.AddSyncfusionBlazor();
builder.Services.AddSingleton(typeof(ISyncfusionStringLocalizer), typeof(SyncfusionLocalizer));

{% endhighlight %}

{% endtabs %}

4. Set the application culture, for example by using `CultureInfo.DefaultThreadCurrentCulture` and `CultureInfo.DefaultThreadCurrentUICulture` in **Program.cs**. To switch the culture at runtime, see [Dynamically set the culture](https://blazor.syncfusion.com/documentation/common/localization#dynamically-set-the-culture).

## Customize the strings in a .resx file

Override the text for a key in the culture-specific file. The following example shows the `ImageEditor_UndoTooltip` entry in `SfResources.de.resx`.

{% tabs %}

{% highlight xml tabtitle="SfResources.de.resx" %}

<data name="ImageEditor_UndoTooltip" xml:space="preserve">
  <value>Rückgängig</value>
</data>

{% endhighlight %}

{% endtabs %}


## Expected behavior

* When the current UI culture has a matching `.resx` file, the component displays the translated strings.
* When a key is missing from the culture-specific file, the string from the default `SfResources.resx` file (English) is used.
* Localized strings are applied to toolbar items, tooltips and dialogs when the editor is rendered, so set the culture before the component loads.

N> Explore the [Blazor Image Editor example](https://blazor.syncfusion.com/demos/image-editor/default-functionalities?theme=fluent2) to see how to render and configure the Image Editor.
