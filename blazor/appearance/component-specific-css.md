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


<table>
<thead>
<tr>
<th>NuGet Package</th>
<th>Component</th>
<th>Static Web Asset Path</th>
</tr>
</thead>
<tbody>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Accordion</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/accordion/accordion.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.InteractiveChat</td>
    <td>AI AssistView</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.InteractiveChat/styles/&lt;THEME-NAME&gt;/ai-assistview/ai-assistview.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>AppBar</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/appbar/appbar.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.DropDowns</td>
    <td>AutoComplete</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.DropDowns/styles/&lt;THEME-NAME&gt;/auto-complete/auto-complete.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Layouts</td>
    <td>Avatar</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Layouts/styles/&lt;THEME-NAME&gt;/avatar/avatar.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Notifications</td>
    <td>Badge</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Notifications/styles/&lt;THEME-NAME&gt;/badge/badge.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.BarcodeGenerator</td>
    <td>Barcode</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.BarcodeGenerator/styles/&lt;THEME-NAME&gt;/barcode/barcode.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.BlockEditor</td>
    <td>BlockEditor</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.BlockEditor/styles/&lt;THEME-NAME&gt;/blockeditor/blockeditor.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Breadcrumb</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/breadcrumb/breadcrumb.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Buttons</td>
    <td>Button</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Buttons/styles/&lt;THEME-NAME&gt;/button/button.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.SplitButtons</td>
    <td>ButtonGroup</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.SplitButtons/styles/&lt;THEME-NAME&gt;/button-group/button-group.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Calendars</td>
    <td>Calendar</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Calendars/styles/&lt;THEME-NAME&gt;/calendar/calendar.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Cards</td>
    <td>Card</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Cards/styles/&lt;THEME-NAME&gt;/card/card.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Carousel</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/carousel/carousel.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.InteractiveChat</td>
    <td>Chat UI</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.InteractiveChat/styles/&lt;THEME-NAME&gt;/chat-ui/chat-ui.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Buttons</td>
    <td>CheckBox</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Buttons/styles/&lt;THEME-NAME&gt;/check-box/check-box.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Buttons</td>
    <td>Chips</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Buttons/styles/&lt;THEME-NAME&gt;/chips/chips.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>ColorPicker</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/color-picker/color-picker.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.DropDowns</td>
    <td>ComboBox</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.DropDowns/styles/&lt;THEME-NAME&gt;/combo-box/combo-box.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>ContextMenu</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/context-menu/context-menu.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Layouts</td>
    <td>Dashboard Layout</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Layouts/styles/&lt;THEME-NAME&gt;/dashboard-layout/dashboard-layout.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.DataForm</td>
    <td>DataForm</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.DataForm/styles/&lt;THEME-NAME&gt;/data-form/data-form.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Calendars</td>
    <td>DatePicker</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Calendars/styles/&lt;THEME-NAME&gt;/datepicker/datepicker.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Calendars</td>
    <td>DateRangePicker</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Calendars/styles/&lt;THEME-NAME&gt;/daterangepicker/daterangepicker.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Calendars</td>
    <td>DateTimePicker</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Calendars/styles/&lt;THEME-NAME&gt;/datetimepicker/datetimepicker.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Diagram</td>
    <td>Diagram</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Diagram/styles/&lt;THEME-NAME&gt;/diagram/diagram.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Popups</td>
    <td>Dialog</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Popups/styles/&lt;THEME-NAME&gt;/dialog/dialog.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.WordProcessor</td>
    <td>DocumentEditor</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.WordProcessor/styles/&lt;THEME-NAME&gt;/document-editor/document-editor.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.WordProcessor</td>
    <td>DocumentEditorContainer</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.WordProcessor/styles/&lt;THEME-NAME&gt;/document-editor-container/document-editor-container.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.SplitButtons</td>
    <td>DropDownButton</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.SplitButtons/styles/&lt;THEME-NAME&gt;/drop-down-button/drop-down-button.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.DropDowns</td>
    <td>DropDownList</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.DropDowns/styles/&lt;THEME-NAME&gt;/drop-down-list/drop-down-list.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>DropDownTree</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/drop-down-tree/drop-down-tree.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Grids</td>
    <td>Excel Filter</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Grids/styles/&lt;THEME-NAME&gt;/excel-filter/excel-filter.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.FileManager</td>
    <td>FileManager</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.FileManager/styles/&lt;THEME-NAME&gt;/file-manager/file-manager.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Buttons</td>
    <td>Floating Action Button</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Buttons/styles/&lt;THEME-NAME&gt;/floating-action-button/floating-action-button.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.FormRenderer</td>
    <td>Form Renderer</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.FormRenderer/styles/&lt;THEME-NAME&gt;/form-renderer/form-renderer.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Gantt</td>
    <td>Gantt</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Gantt/styles/&lt;THEME-NAME&gt;/gantt/gantt.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Grids</td>
    <td>Grid</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Grids/styles/&lt;THEME-NAME&gt;/grid/grid.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.ImageEditor</td>
    <td>ImageEditor</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.ImageEditor/styles/&lt;THEME-NAME&gt;/image-editor/image-editor.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.InteractiveChat</td>
    <td>Inline AI Assist</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.InteractiveChat/styles/&lt;THEME-NAME&gt;/inline-ai-assist/inline-ai-assist.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.InPlaceEditor</td>
    <td>In-place Editor</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.InPlaceEditor/styles/&lt;THEME-NAME&gt;/inplace-editor/inplace-editor.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>Input</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/input/input.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Kanban</td>
    <td>Kanban</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Kanban/styles/&lt;THEME-NAME&gt;/kanban/kanban.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.DropDowns</td>
    <td>ListBox</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.DropDowns/styles/&lt;THEME-NAME&gt;/list-box/list-box.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Lists</td>
    <td>ListView</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Lists/styles/&lt;THEME-NAME&gt;/list-view/list-view.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>MaskedTextBox</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/maskedtextbox/maskedtextbox.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.DropDowns</td>
    <td>Mention</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.DropDowns/styles/&lt;THEME-NAME&gt;/mention/mention.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Menu</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/menu/menu.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Notifications</td>
    <td>Message</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Notifications/styles/&lt;THEME-NAME&gt;/message/message.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.MultiColumnComboBox</td>
    <td>MultiColumn ComboBox</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.MultiColumnComboBox/styles/&lt;THEME-NAME&gt;/multicolumn-combobox/multicolumn-combobox.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.DropDowns</td>
    <td>MultiSelect</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.DropDowns/styles/&lt;THEME-NAME&gt;/multi-select/multi-select.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>NumericTextBox</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/numerictextbox/numerictextbox.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>OTP Input</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/otp-input/otp-input.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Pager</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/pager/pager.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.PdfViewer</td>
    <td>PDF Viewer</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.PdfViewer/styles/&lt;THEME-NAME&gt;/pdfviewer/pdfviewer.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.PivotTable</td>
    <td>PivotView</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.PivotTable/styles/&lt;THEME-NAME&gt;/pivotview/pivotview.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Popups</td>
    <td>Popup</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Popups/styles/&lt;THEME-NAME&gt;/popup/popup.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.InteractiveChat</td>
    <td>Primitives</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.InteractiveChat/styles/&lt;THEME-NAME&gt;/primitives/primitives.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.SplitButtons</td>
    <td>ProgressButton</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.SplitButtons/styles/&lt;THEME-NAME&gt;/progress-button/progress-button.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.QueryBuilder</td>
    <td>QueryBuilder</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.QueryBuilder/styles/&lt;THEME-NAME&gt;/query-builder/query-builder.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Buttons</td>
    <td>RadioButton</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Buttons/styles/&lt;THEME-NAME&gt;/radio-button/radio-button.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>Rating</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/rating/rating.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Ribbon</td>
    <td>Ribbon</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Ribbon/styles/&lt;THEME-NAME&gt;/ribbon/ribbon.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.RichTextEditor</td>
    <td>RichTextEditor</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.RichTextEditor/styles/&lt;THEME-NAME&gt;/rich-text-editor/rich-text-editor.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Schedule</td>
    <td>Scheduler</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Schedule/styles/&lt;THEME-NAME&gt;/schedule/schedule.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Sidebar</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/sidebar/sidebar.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>Signature</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/signature/signature.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Notifications</td>
    <td>Skeleton</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Notifications/styles/&lt;THEME-NAME&gt;/skeleton/skeleton.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>Slider</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/slider/slider.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.SmartComponents</td>
    <td>Smart TextArea</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.SmartComponents/styles/&lt;THEME-NAME&gt;/smart-textarea/smart-textarea.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>Speech To Text</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/speech-to-text/speech-to-text.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Buttons</td>
    <td>Speed Dial</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Buttons/styles/&lt;THEME-NAME&gt;/speed-dial/speed-dial.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Spinner</td>
    <td>Spinner</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Spinner/styles/&lt;THEME-NAME&gt;/spinner/spinner.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.SplitButtons</td>
    <td>SplitButton</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.SplitButtons/styles/&lt;THEME-NAME&gt;/split-button/split-button.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Layouts</td>
    <td>Splitter</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Layouts/styles/&lt;THEME-NAME&gt;/splitter/splitter.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Spreadsheet</td>
    <td>Spreadsheet</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Spreadsheet/styles/&lt;THEME-NAME&gt;/spreadsheet/spreadsheet.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Spreadsheet</td>
    <td>Spreadsheet Ribbon</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Spreadsheet/styles/&lt;THEME-NAME&gt;/spreadsheet-ribbon/spreadsheet-ribbon.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Stepper</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/stepper/stepper.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Buttons</td>
    <td>Switch</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Buttons/styles/&lt;THEME-NAME&gt;/switch/switch.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Tabs</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/tab/tab.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>TextArea</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/textarea/textarea.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>TextBox</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/textbox/textbox.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Layouts</td>
    <td>Timeline</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Layouts/styles/&lt;THEME-NAME&gt;/timeline/timeline.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Calendars</td>
    <td>TimePicker</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Calendars/styles/&lt;THEME-NAME&gt;/timepicker/timepicker.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Notifications</td>
    <td>Toast</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Notifications/styles/&lt;THEME-NAME&gt;/toast/toast.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>Toolbar</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/toolbar/toolbar.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Popups</td>
    <td>Tooltip</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Popups/styles/&lt;THEME-NAME&gt;/tooltip/tooltip.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.TreeGrid</td>
    <td>TreeGrid</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.TreeGrid/styles/&lt;THEME-NAME&gt;/treegrid/treegrid.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Navigations</td>
    <td>TreeView</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Navigations/styles/&lt;THEME-NAME&gt;/treeview/treeview.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
<tr>
    <td>Syncfusion.Blazor.Inputs</td>
    <td>Uploader</td>
    <td>
<pre><code class="language-html">&lt;link href="_content/Syncfusion.Blazor.Inputs/styles/&lt;THEME-NAME&gt;/uploader/uploader.css" rel="stylesheet" /&gt;</code></pre>
    </td>
</tr>
</tbody>
</table>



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
