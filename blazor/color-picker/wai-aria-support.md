---
layout: post
title: WAI-ARIA Support in Blazor ColorPicker | Syncfusion
description: Learn the WAI-ARIA roles, attributes, labels and keyboard interaction that the Blazor ColorPicker component renders, based on its implementation.
platform: Blazor
control: ColorPicker
documentation: ug
---

# WAI-ARIA Support in Blazor ColorPicker

## Overview

The Blazor ColorPicker has two parts. In popup mode (default), a Syncfusion Blazor Split Button opens the color popup. In `Inline` mode, the popup content is rendered directly in the page. The popup content is either a palette of color tiles or a gradient picker (a handle on a color area with a hue slider and an optional opacity slider), plus optional value inputs, mode switcher, and Apply and Cancel buttons. The hue and opacity controls are Syncfusion Blazor Slider components, and the value inputs are TextBox and NumericTextBox components. Attributes and keyboard behavior of those child components come from the child components and are not described here.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Primary split button (popup mode only) | `aria-label` | Set by script after render. The value is the `aria-label` from `HtmlAttributes` when provided; otherwise the localized text of the `ColorPicker` key (default `ColorPicker`). |
| Dropdown split button (popup mode only) | `aria-label` | Set by script after render to the localized `ColorPicker_MoreOptions` text (default `More Options`). |
| Container (`e-container`) | `HtmlAttributes` | All `HtmlAttributes` are applied to the container except `aria-label`, which is skipped to avoid a duplicate label. |
| Native color input | `tabindex="-1"` | The hidden `input type="color"` is removed from the tab order and has no `aria-label`. |
| Default palette (`e-palette`) | `role="grid"`, `aria-label="Color Palette"`, `tabindex="0"` | Rendered when `PresetColors` is not set. The label is a fixed English string. |
| Custom palette group (`e-palette`) | `tabindex="0"` | Rendered for each group when `PresetColors` is set. No `role` or `aria-label` is rendered on the group. |
| Palette row | `role="row"` | Rendered for each row of tiles. The row length is set by `Columns`. |
| Palette tile (`e-tile`) | `role="gridcell"` | Rendered for every tile. |
| Palette tile | `aria-label` | The tile color as a lowercase hex value (for example `#ff0000`, or `#rrggbbaa` when the color has opacity). It is empty for the no-color tile. |
| Palette tile | `aria-selected` | Rendered as `false` on every tile. Script sets it to `true` on the tile reached by keyboard navigation. A selection made by mouse or the `Value` parameter is shown with the `e-selected` class only. |
| Recent colors palette (`e-recent-palette`) | `tabindex="0"` | Rendered when `ShowRecentColors` is `true` and at least one recent color exists. It has a visible `label` text (default `Recent Colors`, key `ColorPicker_RecentColors`) that is not programmatically linked to the palette. Tiles use the same `row`, `gridcell`, `aria-label` and `aria-selected` as above. |
| Picker handle (`e-handler`) | `tabindex="0"` | The gradient picker handle. It has no role, label or value attributes. |
| Picker tooltip | `role="tooltip"` | Rendered only while the handle is dragged with the mouse or touch, not during keyboard movement. It contains a color swatch and no text. |
| Mode switch button | `title` | Native `button`. `title` is the localized `ColorPicker_ModeSwitcher` text (default `Switch Mode`). Rendered when `ModeSwitcher` is `true`. `disabled` when `Disabled` is `true`. |
| Format switch button | `title` | Native `button`. `title` is the localized `ColorPicker_FormatSwitcher` text (default `Toggle format`). `disabled` when `Disabled` is `true`. |
| Apply and Cancel buttons | `title` and text | Native `button` elements rendered when `ShowButtons` is `true`. Text and `title` use the localized `ColorPicker_Apply` (default `Apply`) and `ColorPicker_Cancel` (default `Cancel`) values. `disabled` when `Disabled` is `true`. |
| Hex, R/G/B (or H/S/V) and A inputs | `Placeholder` | The inputs use floating placeholders `HEX`, `R`, `G`, `B` (or `H`, `S`, `V`) and `A`. The labels are fixed English strings. |

## Keyboard Interaction

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus between the focusable elements (palette, picker handle, sliders, inputs and buttons) by native browser behavior. |
| <kbd>→</kbd> | <kbd>→</kbd> | Picker handle: increases saturation by 3 units (by 1 unit with <kbd>Ctrl</kbd>). In right-to-left mode, decreases it. Palette: selects the next tile (see the note on inline mode below). |
| <kbd>←</kbd> | <kbd>←</kbd> | Picker handle: decreases saturation by 3 units (by 1 unit with <kbd>Ctrl</kbd>). In right-to-left mode, increases it. Palette: selects the previous tile. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Picker handle: increases the brightness value by 3 units (by 1 unit with <kbd>Ctrl</kbd>). Palette: selects the tile ten positions earlier. |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Picker handle: decreases the brightness value by 3 units (by 1 unit with <kbd>Ctrl</kbd>). Palette: selects the tile ten positions later. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Picker handle: applies the current color and closes the popup, then returns focus to the ColorPicker. Palette: applies the selected tile and closes the popup, but only when a tile is already selected. |

Notes:

* The palette arrow keys and <kbd>Enter</kbd> are handled by a script that is attached only when `Inline` is `true`. The picker handle keys are handled by the component itself and work in both modes.
* The script handler for the palette does not receive the right-to-left setting, so the palette arrow keys are not mirrored in right-to-left mode.
* Palette keys act when the focus is on the palette (`e-palette`) element. The tiles themselves are not focusable.
* The hue and opacity sliders, text inputs and buttons use their own keyboard behavior.

## Accessibility Features

* **Keyboard navigation:** The picker handle and the palette can be changed with the arrow keys, and the popup content is reachable with <kbd>Tab</kbd>.
* **Focus management:** When the popup content with the gradient picker is positioned, focus is moved to the picker handle. After <kbd>Enter</kbd> applies a color, the component sets focus back to the trigger button (popup mode) or to the picker or palette (inline mode). `FocusAsync` can also be called from code.
* **Screen readers:** Tiles expose the color value as `aria-label`. The split buttons expose a localizable `aria-label`.
* **RTL:** `EnableRtl` is passed to the split button, sliders and inputs. The picker handle left and right keys are mirrored.
* **Localization:** `aria-label`, `title`, button text and the recent colors label use the localizer keys `ColorPicker`, `ColorPicker_MoreOptions`, `ColorPicker_FormatSwitcher`, `ColorPicker_ModeSwitcher`, `ColorPicker_Apply`, `ColorPicker_Cancel` and `ColorPicker_RecentColors`. English text is used when a key has no translation.
* **Disabled state:** `Disabled` disables the split button, buttons, sliders and inputs.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Popup and inline modes

In popup mode, the popup is opened by the Split Button. The component does not render `aria-haspopup`, `aria-expanded` or `aria-owns` itself. Any such attributes on the split button come from the Split Button component. In inline mode, no split button is rendered, so the labels in the first two rows of the table do not apply.

### Palette mode and recent colors

Preset colors are rendered as rows of `gridcell` tiles. When `ShowRecentColors` is `true`, the last used colors (up to 10) are shown in a second palette with a text label.

### Value inputs

When the value inputs are shown, the hex, numeric and opacity fields are rendered with `Readonly` and `Enabled` states from the component. The format switch button changes the numeric fields between RGB and HSV and updates the labels.

### Opacity

When `EnableOpacity` is `true`, an opacity slider and an `A` input are added.

### Touch

The picker area handles `touchstart`, `touchmove` and `touchend`, so the color can be selected by touch.

## Accessibility Notes

* The `aria-label` values of the split buttons are applied by script after render. They are not part of the first server render.
* The picker handle has no `role`, `aria-label` or value attributes, so its position is not announced by assistive technologies.
* The palette `aria-selected` attribute is not kept in sync for mouse selection or for the `Value` parameter; use the visual `e-selected` class only as a visual indicator.
* The no-color tile has an empty `aria-label`.
* The mode switch and format switch buttons are icon-only and rely on `title` for their name.
* The default palette label `Color Palette` and the input labels (`HEX`, `R`, `G`, `B`, `A`) are not localized.
* `aria-label` set in `HtmlAttributes` names the primary split button only and is not applied to the container.

## See also

* [Accessibility in Blazor ColorPicker](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
