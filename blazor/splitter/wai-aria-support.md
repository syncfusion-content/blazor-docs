---
layout: post
title: WAI-ARIA Support in Blazor Splitter | Syncfusion
description: Learn the WAI-ARIA roles, attributes and keyboard behavior that the Syncfusion Blazor Splitter component renders.
platform: Blazor
control: Splitter
documentation: ug
---

# WAI-ARIA Support in Blazor Splitter

## Overview

The Blazor Splitter renders each pane as a `region` and each bar between two panes as a focusable `separator`. This page lists the roles, attributes and keyboard behavior that the component implementation sets. Some attributes are set in the rendered markup and some are updated by the component script after the Splitter is initialized or after a user interaction.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Pane (`.e-pane`) | `role="region"` | Set on every visible pane at first render. |
| Pane | `tabindex="0"` | Set at first render, so each pane can receive focus. |
| Pane | `aria-label="Pane N"` | Set at first render. `N` is the 1-based index of the visible pane. The word "Pane" comes from the `Splitter_Pane` localization key and falls back to "Pane" when no translation is found. |
| Pane | `aria-expanded` | Not rendered initially. The component script sets it to `true` or `false` on the two panes next to a separator when a pane is collapsed or expanded. |
| Separator (`.e-split-bar`) | `role="separator"` | Set at first render on every bar between two visible panes. |
| Separator | `tabindex` | Rendered as `0`. After the script initializes, the bar is set to `-1`. The script sets it to `0` while the bar has focus and back to `-1` when it loses focus. |
| Separator | `aria-orientation` | Rendered as `horizontal` or `vertical`, matching the [Orientation](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Layouts.SfSplitter.html#Syncfusion_Blazor_Layouts_SfSplitter_Orientation) property of the Splitter. |
| Separator | `aria-valuemin`, `aria-valuemax`, `aria-valuenow` | Rendered as `0`, `100` and `0`. After initialization the script replaces them. `aria-valuenow` is the pane size in percent (see [Accessibility Notes](#accessibility-notes)). `aria-valuemin` and `aria-valuemax` come from the `Min` and `Max` of the pane at the same index when they are set. Otherwise they stay `0` and `100`. The values are refreshed after a keyboard-driven resize. |
| Collapse / expand buttons inside the separator | `aria-label` | `Left` and `Right` when the Splitter is horizontal. `Up` and `Down` when it is vertical. |
| Collapse / expand buttons inside the separator | `tabindex="-1"` | The buttons are not in the Tab order. |
| Splitter root | `dir="rtl"` | Set only when `EnableReversePanes` is `true`. |
| Splitter root | `e-rtl` class | Added when `EnableRtl` is `true` or the global Syncfusion option `EnableRtl` is set. This is a style class and not an ARIA attribute. |

## Keyboard Interaction

The Splitter script handles keys on the Splitter element. The following keys are handled by the component:

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus through the focusable content of a pane and then to the next separator. From the last separator, focus moves to the next pane or leaves the Splitter. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves focus in the reverse order: from a separator to the previous pane, or to the previous separator. From the first pane, focus leaves the Splitter. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | When a separator has focus, toggles the pane next to it that has `Collapsible` set to `true`. The pane is collapsed if it is expanded and expanded if it is collapsed. Nothing happens when neither neighboring pane is collapsible. |

Panes have `tabindex="0"` and can be focused with <kbd>Tab</kbd>. Focusable elements placed inside the pane content follow the browser's default behavior.

## Accessibility Features

### Keyboard navigation

Separators are reachable with <kbd>Tab</kbd> and <kbd>Shift</kbd> + <kbd>Tab</kbd>. The component moves focus to a separator through script, and it applies the `e-keyboard-focus` class to the focused separator only when the focus came from the keyboard.

### Focus management

After <kbd>Enter</kbd> collapses or expands a pane, focus is returned to the separator that was used.

### Screen readers

Screen readers receive the pane role and label, the separator role, orientation and value range, and the labels of the collapse and expand buttons. The `aria-expanded` state on the panes is available only after a collapse or expand action.

### Right-to-left

Set `EnableRtl` to `true` to render the `e-rtl` class. `EnableReversePanes` reverses the order of the pane settings and sets `dir="rtl"` on the Splitter element.

### Localization

The pane label prefix is read from the `Splitter_Pane` resource key. If the key is not translated, the English word "Pane" is used. The `Left`, `Right`, `Up` and `Down` button labels are fixed strings in the component and are not read from resources.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Resizing

Resizing by mouse or touch is handled on the separator. The Splitter source does not register an arrow-key handler for resizing (see [Accessibility Notes](#accessibility-notes)). The `Resizable` option of a pane controls whether the separator is resizable. When a neighboring pane is not resizable, the resize handle is hidden.

### Collapsible panes

When a pane has `Collapsible` set to `true`, the separator shows collapse and expand buttons. The buttons have an `aria-label` but `tabindex="-1"`, so they are used by pointer. The keyboard alternative is <kbd>Enter</kbd> on the focused separator. After the action, `aria-expanded` is set on the two panes next to the separator.

### Templates

Pane content, set through `Content`, `ContentTemplate` or child content, is placed inside the `region` element. HTML in `Content` is sanitized. The content of a template is the responsibility of the application. The `Separator` template replaces the resize handle only and the separator keeps its role and attributes.

### Disabled state

When `Enabled` is `false`, the Splitter adds the disabled class to the root element. No `aria-disabled` attribute is set.

## Accessibility Notes

- The Splitter script defines arrow-key resize logic, but the keydown handler registered on the Splitter element handles only <kbd>Tab</kbd> and <kbd>Enter</kbd>. Arrow keys are therefore not listed as a supported resize shortcut on this page.
- `aria-valuenow`, `aria-valuemin` and `aria-valuemax` are written by the component script (initialization, `updateSeparator`, after a resize and after a keyboard resize call). They are not computed in the markup.
- Separators carry `tabindex="-1"` after initialization and become focusable (`0`) only once the component script moves focus to them. The separator focus handler blurs the bar when focus was not moved by the component itself, so pointer focus on a bar is not retained.
- The `Left`, `Right`, `Up` and `Down` button labels are not localizable.
- There is no `aria-disabled` and no `aria-controls` relationship between a separator and its panes.
- `aria-expanded` is written only by the collapse and expand script. It is not part of the rendered markup.

## See also

* [Accessibility in Blazor Splitter](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
