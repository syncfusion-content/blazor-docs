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

## Localization Using `.resx`

Resource file (.resx) is used to translate the static text of the Image Editor.

A resource file is an XML file that contains key-value pairs representing localized text. Refer to [Localization](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization?view=aspnetcore-11.0&viewFallbackFrom=aspnetcore-7.0) to learn how to configure and use localization in ASP.NET Core applications.

Add `.resx` file to [Resources](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/localization/provide-resources?view=aspnetcore-11.0) folder and enter the key value (Locale Keywords) in the **Name** column and the translated string in the **Value** column.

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

In this guide, we used Blazor Web App with **InteractiveMode** as **Auto**

If you haven’t created your Blazor app yet, follow the [Blazor getting started guide](https://blazor.syncfusion.com/documentation/image-editor/getting-started-with-web-app) to create a project.

**Step 1: Adding culture-based .resx files**

Add the default `SfResources.resx` file and the culture-specific files (for example, `SfResources.de.resx`) to the **Resources** folder of the application, and set **Access Modifier** of `SfResources.resx` to **Public**.

**Step 2: Create localization service**

Create a class that implements [ISyncfusionStringLocalizer](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ISyncfusionStringLocalizer.html) and returns the `ResourceManager` of `SfResources`.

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

**Step 3: Configure `Program.cs`**

* Set the culture of the application
* Register services: Register the `SyncfusionLocalizer` and Blazor services in `~/Program.cs`.

{% tabs %}

{% highlight c# tabtitle="Program.cs" %}

using Syncfusion.Blazor;
using BlazorWebApp.Client;
using System.Globalization;

CultureInfo.DefaultThreadCurrentCulture = new CultureInfo("de-DE");
CultureInfo.DefaultThreadCurrentUICulture = new CultureInfo("de-DE");

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents()
    .AddInteractiveWebAssemblyComponents();
builder.Services.AddSyncfusionBlazor();
builder.Services.AddSingleton(typeof(ISyncfusionStringLocalizer), typeof(SyncfusionLocalizer));

{% endhighlight %}

{% endtabs %}

**Step 4: Update project file**

Add the following property to the project file (e.g., LocalizationSample.csproj):

{% tabs %}

{% highlight xml tabtitle=".csproj" %}

<PropertyGroup>
    <BlazorWebAssemblyLoadAllGlobalizationData>true</BlazorWebAssemblyLoadAllGlobalizationData>
</PropertyGroup>

{% endhighlight %}

{% endtabs %}

**Step 5: Add Image Editor component**

Open a Razor file and add the Blazor Image Editor component.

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
    SfImageEditor ImageEdit;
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
        await ImageEdit.OpenAsync("https://ej2.syncfusion.com/react/demos/src/image-editor/images/bridge.png");
    }

    private async Task ToolbarItemClicked(Syncfusion.Blazor.Navigations.ClickEventArgs args)
    {
        if (args.Item.Text == "Rotate")
        {
            await ImageEdit.RotateAsync(90);
        }
    }
}

{% endhighlight %}

{% endtabs %}

**Step 6: Run the application**

Run the application using <kbd>Ctrl</kbd>+<kbd>F5</kbd> (Windows) or <kbd>⌘</kbd>+<kbd>F5</kbd> (macOS) to display the Blazor Image Editor with the selected culture.

![Blazor Localization Image Editor component](./images/blazor-localization-imageeditor-component.webp)

