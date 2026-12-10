---
layout: post
title: Component-Specific CSS in Blazor Themes | Syncfusion®
description: Learn how to reference component-specific theme CSS files directly from Syncfusion Blazor NuGet packages.
platform: Blazor
component: Appearance
documentation: ug
---

# Component-Specific CSS in Blazor Themes

Syncfusion® Blazor components include theme CSS files within their respective NuGet packages. Applications can use either the centralized theme bundle or import component-specific CSS files directly from the corresponding NuGet packages based on their requirements.


## Reference format

Each component stylesheet is exposed as a static web asset from its corresponding NuGet package. Use the following path format to reference a component stylesheet:

```html
<link rel="stylesheet" href="_content/Syncfusion.Blazor.PackageName/styles/theme/component/component.css" />
```

## Supported themes

The following themes and their dark or high-contrast variants are supported across all component-specific CSS packages:

| Theme | Light variant | Dark / High Contrast variant |
| --- | --- | --- |
| Bootstrap 5.3 | `bootstrap5.3` | `bootstrap5.3-dark` |
| Tailwind 3 | `tailwind3` | `tailwind3-dark` |
| Fluent 2 | `fluent2` | `fluent2-dark` |
| Fluent 2 High Contrast | — | `fluent2-highcontrast` |
| Material 3 | `material3` | `material3-dark` |

## Component-to-CSS reference

Replace with one of the supported theme identifiers listed in the preceding table (for example, fluent2, bootstrap5.3, tailwind3, or their dark and high-contrast variants).

| Component | NuGet Package | Static web asset path |
| --- | --- | --- |
| Accordion | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/accordion/accordion.css` |
| AI AssistView | `Syncfusion.Blazor.InteractiveChat` | `_content/Syncfusion.Blazor.InteractiveChat/styles/<THEME-NAME>/ai-assistview/ai-assistview.css` |
| AppBar | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/appbar/appbar.css` |
| AutoComplete | `Syncfusion.Blazor.DropDowns` | `_content/Syncfusion.Blazor.DropDowns/styles/<THEME-NAME>/auto-complete/auto-complete.css` |
| Avatar | `Syncfusion.Blazor.Layouts` | `_content/Syncfusion.Blazor.Layouts/styles/<THEME-NAME>/avatar/avatar.css` |
| Badge | `Syncfusion.Blazor.Notifications` | `_content/Syncfusion.Blazor.Notifications/styles/<THEME-NAME>/badge/badge.css` |
| Barcode | `Syncfusion.Blazor.BarcodeGenerator` | `_content/Syncfusion.Blazor.BarcodeGenerator/styles/<THEME-NAME>/barcode/barcode.css` |
| BlockEditor | `Syncfusion.Blazor.BlockEditor` | `_content/Syncfusion.Blazor.BlockEditor/styles/<THEME-NAME>/blockeditor/blockeditor.css` |
| Breadcrumb | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/breadcrumb/breadcrumb.css` |
| Button | `Syncfusion.Blazor.Buttons` | `_content/Syncfusion.Blazor.Buttons/styles/<THEME-NAME>/button/button.css` |
| ButtonGroup | `Syncfusion.Blazor.SplitButtons` | `_content/Syncfusion.Blazor.SplitButtons/styles/<THEME-NAME>/button-group/button-group.css` |
| Calendar | `Syncfusion.Blazor.Calendars` | `_content/Syncfusion.Blazor.Calendars/styles/<THEME-NAME>/calendar/calendar.css` |
| Card | `Syncfusion.Blazor.Cards` | `_content/Syncfusion.Blazor.Cards/styles/<THEME-NAME>/card/card.css` |
| Carousel | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/carousel/carousel.css` |
| Chat UI | `Syncfusion.Blazor.InteractiveChat` | `_content/Syncfusion.Blazor.InteractiveChat/styles/<THEME-NAME>/chat-ui/chat-ui.css` |
| CheckBox | `Syncfusion.Blazor.Buttons` | `_content/Syncfusion.Blazor.Buttons/styles/<THEME-NAME>/check-box/check-box.css` |
| Chips | `Syncfusion.Blazor.Buttons` | `_content/Syncfusion.Blazor.Buttons/styles/<THEME-NAME>/chips/chips.css` |
| ColorPicker | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/color-picker/color-picker.css` |
| ComboBox | `Syncfusion.Blazor.DropDowns` | `_content/Syncfusion.Blazor.DropDowns/styles/<THEME-NAME>/combo-box/combo-box.css` |
| ContextMenu | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/context-menu/context-menu.css` |
| Dashboard Layout | `Syncfusion.Blazor.Layouts` | `_content/Syncfusion.Blazor.Layouts/styles/<THEME-NAME>/dashboard-layout/dashboard-layout.css` |
| DataForm | `Syncfusion.Blazor.DataForm` | `_content/Syncfusion.Blazor.DataForm/styles/<THEME-NAME>/data-form/data-form.css` |
| DatePicker | `Syncfusion.Blazor.Calendars` | `_content/Syncfusion.Blazor.Calendars/styles/<THEME-NAME>/datepicker/datepicker.css` |
| DateRangePicker | `Syncfusion.Blazor.Calendars` | `_content/Syncfusion.Blazor.Calendars/styles/<THEME-NAME>/daterangepicker/daterangepicker.css` |
| DateTimePicker | `Syncfusion.Blazor.Calendars` | `_content/Syncfusion.Blazor.Calendars/styles/<THEME-NAME>/datetimepicker/datetimepicker.css` |
| Diagram | `Syncfusion.Blazor.Diagram` | `_content/Syncfusion.Blazor.Diagram/styles/<THEME-NAME>/diagram/diagram.css` |
| Dialog | `Syncfusion.Blazor.Popups` | `_content/Syncfusion.Blazor.Popups/styles/<THEME-NAME>/dialog/dialog.css` |
| DocumentEditor | `Syncfusion.Blazor.WordProcessor` | `_content/Syncfusion.Blazor.WordProcessor/styles/<THEME-NAME>/document-editor/document-editor.css` |
| DocumentEditorContainer | `Syncfusion.Blazor.WordProcessor` | `_content/Syncfusion.Blazor.WordProcessor/styles/<THEME-NAME>/document-editor-container/document-editor-container.css` |
| DropDownButton | `Syncfusion.Blazor.SplitButtons` | `_content/Syncfusion.Blazor.SplitButtons/styles/<THEME-NAME>/drop-down-button/drop-down-button.css` |
| DropDownList | `Syncfusion.Blazor.DropDowns` | `_content/Syncfusion.Blazor.DropDowns/styles/<THEME-NAME>/drop-down-list/drop-down-list.css` |
| DropDownTree | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/drop-down-tree/drop-down-tree.css` |
| Excel Filter | `Syncfusion.Blazor.Grids` | `_content/Syncfusion.Blazor.Grids/styles/<THEME-NAME>/excel-filter/excel-filter.css` |
| FileManager | `Syncfusion.Blazor.FileManager` | `_content/Syncfusion.Blazor.FileManager/styles/<THEME-NAME>/file-manager/file-manager.css` |
| Floating Action Button | `Syncfusion.Blazor.Buttons` | `_content/Syncfusion.Blazor.Buttons/styles/<THEME-NAME>/floating-action-button/floating-action-button.css` |
| Form Renderer | `Syncfusion.Blazor.FormRenderer` | `_content/Syncfusion.Blazor.FormRenderer/styles/<THEME-NAME>/form-renderer/form-renderer.css` |
| Gantt | `Syncfusion.Blazor.Gantt` | `_content/Syncfusion.Blazor.Gantt/styles/<THEME-NAME>/gantt/gantt.css` |
| Grid | `Syncfusion.Blazor.Grids` | `_content/Syncfusion.Blazor.Grids/styles/<THEME-NAME>/grid/grid.css` |
| ImageEditor | `Syncfusion.Blazor.ImageEditor` | `_content/Syncfusion.Blazor.ImageEditor/styles/<THEME-NAME>/image-editor/image-editor.css` |
| Inline AI Assist | `Syncfusion.Blazor.InteractiveChat` | `_content/Syncfusion.Blazor.InteractiveChat/styles/<THEME-NAME>/inline-ai-assist/inline-ai-assist.css` |
| In-place Editor | `Syncfusion.Blazor.InPlaceEditor` | `_content/Syncfusion.Blazor.InPlaceEditor/styles/<THEME-NAME>/inplace-editor/inplace-editor.css` |
| Input | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/input/input.css` |
| Kanban | `Syncfusion.Blazor.Kanban` | `_content/Syncfusion.Blazor.Kanban/styles/<THEME-NAME>/kanban/kanban.css` |
| ListBox | `Syncfusion.Blazor.DropDowns` | `_content/Syncfusion.Blazor.DropDowns/styles/<THEME-NAME>/list-box/list-box.css` |
| ListView | `Syncfusion.Blazor.Lists` | `_content/Syncfusion.Blazor.Lists/styles/<THEME-NAME>/list-view/list-view.css` |
| MaskedTextBox | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/maskedtextbox/maskedtextbox.css` |
| Mention | `Syncfusion.Blazor.DropDowns` | `_content/Syncfusion.Blazor.DropDowns/styles/<THEME-NAME>/mention/mention.css` |
| Menu | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/menu/menu.css` |
| Message | `Syncfusion.Blazor.Notifications` | `_content/Syncfusion.Blazor.Notifications/styles/<THEME-NAME>/message/message.css` |
| MultiColumn ComboBox | `Syncfusion.Blazor.MultiColumnComboBox` | `_content/Syncfusion.Blazor.MultiColumnComboBox/styles/<THEME-NAME>/multicolumn-combobox/multicolumn-combobox.css` |
| MultiSelect | `Syncfusion.Blazor.DropDowns` | `_content/Syncfusion.Blazor.DropDowns/styles/<THEME-NAME>/multi-select/multi-select.css` |
| NumericTextBox | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/numerictextbox/numerictextbox.css` |
| OTP Input | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/otp-input/otp-input.css` |
| Pager | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/pager/pager.css` |
| PDF Viewer | `Syncfusion.Blazor.PdfViewer` | `_content/Syncfusion.Blazor.PdfViewer/styles/<THEME-NAME>/pdfviewer/pdfviewer.css` |
| PivotView | `Syncfusion.Blazor.PivotTable` | `_content/Syncfusion.Blazor.PivotTable/styles/<THEME-NAME>/pivotview/pivotview.css` |
| Popup | `Syncfusion.Blazor.Popups` | `_content/Syncfusion.Blazor.Popups/styles/<THEME-NAME>/popup/popup.css` |
| Primitives | `Syncfusion.Blazor.InteractiveChat` | `_content/Syncfusion.Blazor.InteractiveChat/styles/<THEME-NAME>/primitives/primitives.css` |
| ProgressButton | `Syncfusion.Blazor.SplitButtons` | `_content/Syncfusion.Blazor.SplitButtons/styles/<THEME-NAME>/progress-button/progress-button.css` |
| QueryBuilder | `Syncfusion.Blazor.QueryBuilder` | `_content/Syncfusion.Blazor.QueryBuilder/styles/<THEME-NAME>/query-builder/query-builder.css` |
| RadioButton | `Syncfusion.Blazor.Buttons` | `_content/Syncfusion.Blazor.Buttons/styles/<THEME-NAME>/radio-button/radio-button.css` |
| Rating | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/rating/rating.css` |
| Ribbon | `Syncfusion.Blazor.Ribbon` | `_content/Syncfusion.Blazor.Ribbon/styles/<THEME-NAME>/ribbon/ribbon.css` |
| RichTextEditor | `Syncfusion.Blazor.RichTextEditor` | `_content/Syncfusion.Blazor.RichTextEditor/styles/<THEME-NAME>/rich-text-editor/rich-text-editor.css` |
| Scheduler | `Syncfusion.Blazor.Schedule` | `_content/Syncfusion.Blazor.Schedule/styles/<THEME-NAME>/schedule/schedule.css` |
| Sidebar | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/sidebar/sidebar.css` |
| Signature | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/signature/signature.css` |
| Skeleton | `Syncfusion.Blazor.Notifications` | `_content/Syncfusion.Blazor.Notifications/styles/<THEME-NAME>/skeleton/skeleton.css` |
| Slider | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/slider/slider.css` |
| Smart TextArea | `Syncfusion.Blazor.SmartComponents` | `_content/Syncfusion.Blazor.SmartComponents/styles/<THEME-NAME>/smart-textarea/smart-textarea.css` |
| Speech To Text | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/speech-to-text/speech-to-text.css` |
| Speed Dial | `Syncfusion.Blazor.Buttons` | `_content/Syncfusion.Blazor.Buttons/styles/<THEME-NAME>/speed-dial/speed-dial.css` |
| Spinner | `Syncfusion.Blazor.Spinner` | `_content/Syncfusion.Blazor.Spinner/styles/<THEME-NAME>/spinner/spinner.css` |
| SplitButton | `Syncfusion.Blazor.SplitButtons` | `_content/Syncfusion.Blazor.SplitButtons/styles/<THEME-NAME>/split-button/split-button.css` |
| Splitter | `Syncfusion.Blazor.Layouts` | `_content/Syncfusion.Blazor.Layouts/styles/<THEME-NAME>/splitter/splitter.css` |
| Spreadsheet | `Syncfusion.Blazor.Spreadsheet` | `_content/Syncfusion.Blazor.Spreadsheet/styles/<THEME-NAME>/spreadsheet/spreadsheet.css` |
| Spreadsheet Ribbon | `Syncfusion.Blazor.Spreadsheet` | `_content/Syncfusion.Blazor.Spreadsheet/styles/<THEME-NAME>/spreadsheet-ribbon/spreadsheet-ribbon.css` |
| Stepper | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/stepper/stepper.css` |
| Switch | `Syncfusion.Blazor.Buttons` | `_content/Syncfusion.Blazor.Buttons/styles/<THEME-NAME>/switch/switch.css` |
| Tabs | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/tab/tab.css` |
| TextArea | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/textarea/textarea.css` |
| TextBox | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/textbox/textbox.css` |
| Timeline | `Syncfusion.Blazor.Layouts` | `_content/Syncfusion.Blazor.Layouts/styles/<THEME-NAME>/timeline/timeline.css` |
| TimePicker | `Syncfusion.Blazor.Calendars` | `_content/Syncfusion.Blazor.Calendars/styles/<THEME-NAME>/timepicker/timepicker.css` |
| Toast | `Syncfusion.Blazor.Notifications` | `_content/Syncfusion.Blazor.Notifications/styles/<THEME-NAME>/toast/toast.css` |
| Toolbar | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/toolbar/toolbar.css` |
| Tooltip | `Syncfusion.Blazor.Popups` | `_content/Syncfusion.Blazor.Popups/styles/<THEME-NAME>/tooltip/tooltip.css` |
| TreeGrid | `Syncfusion.Blazor.TreeGrid` | `_content/Syncfusion.Blazor.TreeGrid/styles/<THEME-NAME>/treegrid/treegrid.css` |
| TreeView | `Syncfusion.Blazor.Navigations` | `_content/Syncfusion.Blazor.Navigations/styles/<THEME-NAME>/treeview/treeview.css` |
| Uploader | `Syncfusion.Blazor.Inputs` | `_content/Syncfusion.Blazor.Inputs/styles/<THEME-NAME>/uploader/uploader.css` |

## Component-specific CSS references

To load component-specific styles, add a tag for each Syncfusion® Blazor component used in your application.

### Button and Grid components

The following example references the **Button** and **Grid** component stylesheets from `Syncfusion.Blazor.Buttons` and `Syncfusion.Blazor.Grids` using the `fluent2` theme:

```html
<link rel="stylesheet" href="_content/Syncfusion.Blazor.Buttons/styles/fluent2/button/button.css" />
<link rel="stylesheet" href="_content/Syncfusion.Blazor.Grids/styles/fluent2/grid/grid.css" />
```

## Where to reference the styles

Add the required component-specific tags to the section of your Blazor application's host file:

* **Blazor Web App** (Server, WebAssembly, or Auto render modes): **`~/Components/App.razor`**
* **Blazor WebAssembly standalone app**: **`~/wwwroot/index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <base href="/" />

    <link rel="stylesheet" href="_content/Syncfusion.Blazor.Buttons/styles/fluent2/button/button.css" />
    <link rel="stylesheet" href="_content/Syncfusion.Blazor.Grids/styles/fluent2/grid/grid.css" />
</head>
<body>
    ...
</body>
</html>
```

For a Blazor Web App, ensure that UseStaticFiles() is configured in the server project's Program.cs file so that static web assets from NuGet packages can be served. This configuration is not required for a standalone Blazor WebAssembly app.
