---
layout: post
title: WAI-ARIA Support in Blazor SpeechToText | Syncfusion
description: Learn the WAI-ARIA attributes, localized labels and keyboard interaction of the Blazor SpeechToText component, based on its implementation.
platform: Blazor
control: SpeechToText
documentation: ug
---

# WAI-ARIA Support in Blazor SpeechToText

## Overview

The Blazor SpeechToText component renders a Syncfusion Blazor Button (`SfButton`) that starts and stops speech recognition. The component sets an `aria-label` on the button that changes with the listening state. An optional tooltip (`SfTooltip`) shows the action text on hover. Other element attributes, such as the native button element and its focus behavior, come from the `SfButton` component.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Button | `aria-label` | Always passed to the button. When no `aria-label` is supplied in `HtmlAttributes`, the value is `Press to start speaking and transcribe your words` in the idle state and `Press to stop speaking and end transcription` while listening. The text is updated when the component re-renders after the state change. |
| Button | `aria-label` from `HtmlAttributes` | When `HtmlAttributes` contains a non-empty `aria-label`, that value is used in both states and the state-based text is not applied. |
| Button | `disabled` (through `Disabled`) | `Disabled` is passed to the button. The component does not render `aria-disabled`. |

The component does not render a `role`, `aria-pressed`, `aria-live`, or `tabindex` attribute itself.

## Keyboard Interaction

The component registers a `click` handler on the button and no key handler. Keyboard activation therefore relies on the browser and `SfButton` converting <kbd>Enter</kbd> or <kbd>Space</kbd> on the focused button into a click; this conversion is not implemented in the SpeechToText source.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the button, unless it is disabled (native browser behavior). |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Enter</kbd> or <kbd>Space</kbd> | Activates the focused button through the click handler, which starts or stops listening. |

## Accessibility Features

* **Keyboard navigation:** The control is a single button activated with a click, so it can be used without a pointer when the button supports keyboard activation.
* **Screen readers:** The `aria-label` text describes the action that the button performs and changes with the state.
* **Localization:** The default `aria-label` texts, tooltip texts and error messages are read through the localizer with these keys: `SpeechToText_Start_AriaLabel`, `SpeechToText_Stop_AriaLabel`, `SpeechToText_Start_TooltipText`, `SpeechToText_Stop_TooltipText`, and the error keys `SpeechToText_NotAllowed_Error`, `SpeechToText_AudioCapture_Error`, `SpeechToText_Network_Error`, `SpeechToText_NoSpeech_Error`, `SpeechToText_Aborted_Error`, `SpeechToText_ServiceNotAllowed_Error`, `SpeechToText_UnsupportedBrowser_Error`, `SpeechToText_Default_Error`. When a key has no translation, the English text in the component is used.
* **RTL:** When the global Syncfusion Blazor option `EnableRtl` is set, the button gets the `e-rtl` class.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Tooltip

When `ShowTooltip` is `true` (default), the button is wrapped in an `SfTooltip` that opens on hover. The text comes from `TooltipSettings.Text` and `TooltipSettings.StopStateText` (defaults `Start Listening` and `Stop Listening`, localized when the defaults are unchanged). The tooltip is configured to open on hover only.

### Button text and icons

The visible text is `ButtonSettings.Text` in the idle state and `ButtonSettings.StopStateText` while listening. When the text for the current state is empty, the button gets the `e-round` class and shows only the icon. In that case the `aria-label` is the only accessible name.

### Listening state

While listening, the button gets the `e-listening-state` class. This state is visual and is not announced except through the changed `aria-label`.

### Errors

Recognition errors are reported through the `SpeechRecognitionError` event with a localized `ErrorMessage`. The component does not render the message in the page, so the application must present it.

### Unsupported browsers

When the browser does not support the speech recognition API, the button is still rendered and the start and stop callbacks are raised on click. The component does not mark the button as unavailable.

## Accessibility Notes

* The `aria-label` changes with the state, but there is no `aria-pressed` or live region, and the announcement depends on the screen reader.
* The tooltip opens on hover only. The `aria-label` is the keyboard and screen reader equivalent.
* Errors and transcript changes are exposed through events only; the component renders no live region.
* If you set `aria-label` in `HtmlAttributes`, it does not change with the listening state.

## See also

* [Accessibility in Blazor SpeechToText](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
