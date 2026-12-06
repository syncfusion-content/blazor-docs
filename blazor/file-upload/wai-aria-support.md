---
layout: post
title: WAI-ARIA Support in Blazor File Upload | Syncfusion
description: Learn the WAI-ARIA roles, attributes, localized labels and keyboard interaction of the Blazor File Upload (Uploader) component, based on its implementation.
platform: Blazor
control: File Upload
documentation: ug
---

# WAI-ARIA Support in Blazor File Upload

## Overview

The Blazor File Upload (Uploader) component renders a browse button, a hidden file input, a drop area text, an optional file list and, when `AutoUpload` is `false`, Clear and Upload buttons. The file list is rendered in two ways. When `AsyncSettings.SaveUrl` is not set (or a `Template` is used), the file list is rendered by the Razor markup. When `AsyncSettings.SaveUrl` is set, the file list and its buttons are created by the client script. The attributes below state which path applies.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Browse button (`e-upload-browse-btn`) | `aria-label="Browse for file to upload"` | Always rendered. The text is fixed and is not localized. |
| Browse button | `title` | The browse text: `Browse...` by default, the localized `Uploader_Browse` text, or the `Browse` value of `UploaderButtons`. |
| Browse button | `tabindex` | Set from the `TabIndex` property (default `0`). |
| File input | `aria-label` | The localized `Uploader_Uploader` text, or `uploader` when no translation exists. |
| File input | `tabindex="-1"` | The native input is not in the tab order. The browse button opens the file dialog. |
| File input | `disabled` and `aria-disabled="true"` | Rendered only when `Enabled` is `false`. The browse button does not receive `disabled` or `aria-disabled` from the component. |
| File input | `multiple`, `accept`, `webkitdirectory` | Rendered when `AllowMultiple`, `AllowedExtensions` and `DirectoryUpload` are set. |
| Remove icon (`e-file-remove-btn`) | `role="button"`, `aria-label`, `title`, `tabindex` | Rendered in the Razor-rendered file list for files that are not yet uploaded. The label is the localized `Uploader_Remove` text (default `Remove`). `tabindex` comes from `TabIndex`. |
| Delete icon (`e-file-delete-btn`) | `role="button"`, `aria-label`, `title`, `tabindex` | Rendered in the Razor-rendered file list after a successful upload. The label is the localized `Uploader_Delete` text (default `Delete file`). |
| File list icons created by script (remove, delete, retry, pause, resume, abort) | `aria-label` and `title` | Set by script for the file list rendered when `SaveUrl` is set. The text is localized (`Remove`, `Delete file`, `Retry`, `Pause`, `Resume`, `Abort`). `tabindex` is `0` by default. `role="button"` is added for the icons of the list created from the `Files` property; icons created for files selected by the user have no `role`. |
| Clear and Upload buttons | `title` and text | Native `button` elements, rendered when `AutoUpload` is `false`. The text and title are the localized `Uploader_Clear` and `Uploader_Upload` values, or the `Clear` and `Upload` values of `UploaderButtons`. |
| Upload button | `disabled` | Rendered in the Razor-rendered list when all files are already uploaded, or when the only selected file fails validation. In the script-rendered list, it is set when every file in the list is uploaded, failed or in progress. |
| File name (`e-file-name`) | `title` | The full file name. |
| Progress (`progressbar` element) | `value="0"`, `max="100"` | Rendered while a file uploads. It is a non-standard element with no `role` or `aria-valuenow`; the percentage is also shown as text. |
| Drop area text | None | A plain `span` with the localized `Uploader_DropFilesHint` text (default `Or drop files here`). |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus between the browse button, the file list icons and the Clear and Upload buttons (native browser behavior). |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Activates the focused element: opens the file dialog (browse button), uploads (Upload), clears the list (Clear), or removes, deletes, retries, pauses or resumes the file item that has focus. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Activates native `button` elements (browse, Clear and Upload) by browser behavior. The component does not handle <kbd>Space</kbd> for the icon elements. |

The script-rendered file list handles <kbd>Enter</kbd> through a key handler on the uploader container. The Razor-rendered list handles <kbd>Enter</kbd> on the Remove, Delete, Clear and Upload elements.

## Accessibility Features

* **Keyboard navigation:** The browse button, file list icons and action buttons are focusable and respond to <kbd>Enter</kbd>.
* **Focus management:** In the script-rendered list, when the Upload and Clear buttons are created, focus moves to the Upload button. After a file is removed, focus returns to the browse button (except when the abort icon was used).
* **Screen readers:** The input, browse button and icons expose their names through `aria-label`. Status text (for example `File uploaded successfully`) is plain text in the file list.
* **RTL:** In right-to-left mode, the file type and file name are rendered in a reversed container in the Razor-rendered list. `EnableRtl` or the global Syncfusion Blazor option applies.
* **Localization:** The component uses the localizer keys `Uploader_Browse`, `Uploader_Abort`, `Uploader_Cancel`, `Uploader_Clear`, `Uploader_Delete`, `Uploader_DropFilesHint`, `Uploader_InProgress`, `Uploader_InvalidFileType`, `Uploader_InvalidMaxFileSize`, `Uploader_InvalidMinFileSize`, `Uploader_Pause`, `Uploader_PauseUpload`, `Uploader_ReadyToUploadMessage`, `Uploader_Remove`, `Uploader_RemovedFailedMessage`, `Uploader_RemovedSuccessMessage`, `Uploader_Resume`, `Uploader_Retry`, `Uploader_Upload`, `Uploader_UploadFailedMessage`, `Uploader_UploadSuccessMessage` and `Uploader_Uploader`. English text is used when a key has no translation.
* **Disabled state:** `Enabled="false"` adds the `e-disabled` class to the container and `disabled` with `aria-disabled="true"` to the file input.
* **Drag and drop:** Files can be dropped on the drop area (`DropArea`). The keyboard alternative is the browse button.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### File validation messages

File size and file type validation results (`File size is too large`, `File size is too small`, `File type is not allowed`) are shown as status text in the file list item. The component does not set `role="alert"`, `aria-live` or `aria-describedby` for these messages, and does not move focus to them.

### Templates

When `Template` is set, the file list item content is supplied by the application and the component does not add `role`, label or keyboard handling to it. The Razor-rendered Remove and Delete icons are not rendered. Add accessible controls to the template.

### Upload progress

While a file uploads, a percentage is shown as text and as a `progressbar` element. The element has no `role` or value attributes, so progress is not exposed as a progress bar.

### Directory upload and multiple files

`DirectoryUpload` and `AllowMultiple` set attributes on the native input only. They do not add an announcement.

### Custom input attributes

`InputAttributes` and the `HtmlAttributes` entries (such as `aria-describedby`) are copied to the file input, except `title`, `data-sf-style` and `class`, which are applied to the container.

## Accessibility Notes

* There is no <kbd>Esc</kbd> key handling in the component.
* There is no live region. Upload results, validation messages and progress are not announced by the component.
* The browse button `aria-label` (`Browse for file to upload`) is fixed English text and replaces the visible button text as the accessible name.
* The `progressbar` element is not a valid ARIA role and is not exposed as a progress bar.
* The browse button is not disabled by `Enabled="false"`; only the file input receives `disabled` and `aria-disabled`.
* The file list is a plain `ul` without a label.

## See also

* [Accessibility in Blazor File Upload](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
