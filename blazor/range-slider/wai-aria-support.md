---
layout: post
title: WAI-ARIA Support in Blazor Slider | Syncfusion
description: Learn the WAI-ARIA roles, attributes and keyboard interaction that the Blazor Slider component renders, based on its implementation.
platform: Blazor
control: Slider
documentation: ug
---

# WAI-ARIA Support in Blazor Slider

## Overview

The Blazor Slider component renders each handle as a focusable element with the `slider` role. A `Range` type slider has two handles. Optional increase and decrease buttons, ticks, limits and a tooltip are rendered by the component. Keyboard changes are handled by the component and update the value through the same code path as the pointer.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Handle (`e-handle`; two handles for `SliderType.Range`) | `role="slider"` | Always rendered. |
| Handle | `tabindex="0"` | Always rendered, including when `Enabled` is `false` or `ReadOnly` is `true`. |
| Handle | `aria-label="slider"` | Always rendered. The text is fixed and is the same for both handles of a range slider. |
| Handle | `aria-orientation` | `horizontal` or `vertical`, from the `Orientation` property. |
| Handle | `aria-valuemin` | The `Min` value. Rendered by the component and set again by script when the handle position is updated. |
| Handle | `aria-valuemax` | The `Max` value. Rendered by the component and set again by script when the handle position is updated. |
| Handle | `aria-valuenow` | The current value of the handle. Set by script after the component is initialized and after each value change, so it is not present in the first server render. When `CustomValues` is used, the value from `CustomValues` at the handle index is used. |
| Slider container (`e-slider`) | `tabindex="-1"` | The slider element can be focused by script or pointer but is not in the tab order. |
| Hidden input | `type="hidden"`, `tabindex="-1"`, `name` | Carries the value for form posts. Not exposed as a control. |
| Increase and decrease buttons | `aria-label` and `title` | Rendered when `ShowButtons` is `true`. The text is `Increase` and `Decrease` by default, or the localized values of `Slider_IncrementTitle` and `Slider_DecrementTitle`. The elements are `div`s with `tabindex="-1"` and no role. |
| Ticks (`li` and `span` elements) | `role="presentation"`, `aria-hidden="true"` | Rendered for the tick marks and tick labels when `SliderTicks` is used. |
| Tooltip | None added by the Slider | Rendered by the Syncfusion Blazor Tooltip component when `SliderTooltip` is visible. |

## Keyboard Interaction

The keys apply when a handle has focus. They do nothing when `Enabled` is `false` or `ReadOnly` is `true`. Other keys are ignored.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>→</kbd> or <kbd>↑</kbd> | <kbd>→</kbd> or <kbd>↑</kbd> | Increases the value by `Step`. In right-to-left mode, <kbd>→</kbd> and <kbd>↑</kbd> decrease the value. |
| <kbd>←</kbd> or <kbd>↓</kbd> | <kbd>←</kbd> or <kbd>↓</kbd> | Decreases the value by `Step`. In right-to-left mode, <kbd>←</kbd> and <kbd>↓</kbd> increase the value. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves the handle to `Min`. For the second handle of a range slider, moves it to the value of the first handle. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves the handle to `Max`. For the first handle of a range slider, moves it to the value of the second handle. |
| <kbd>Page Up</kbd> | <kbd>Page Up</kbd> | Increases the value by the `LargeStep` of `SliderTicks`, or by 10 when no `SliderTicks` is configured. In right-to-left mode, decreases the value. |
| <kbd>Page Down</kbd> | <kbd>Page Down</kbd> | Decreases the value by the `LargeStep` of `SliderTicks`, or by 10 when no `SliderTicks` is configured. In right-to-left mode, increases the value. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next handle or focusable element (native browser behavior). |

## Accessibility Features

* **Keyboard navigation:** Each handle is in the tab order and responds to arrow, Home, End, Page Up and Page Down keys.
* **Focus management:** Focus is moved to the slider element when a handle is pressed with the mouse or touch. A visual focus style is applied when a handle receives focus by the <kbd>Tab</kbd> key.
* **Screen readers:** The `slider` role with `aria-valuemin`, `aria-valuemax`, `aria-valuenow` and `aria-orientation` describes each handle.
* **RTL:** `EnableRtl` (or the global Syncfusion Blazor `EnableRtl` option) mirrors the handle position and swaps the direction of the keys.
* **Localization:** The increase and decrease button labels use the `Slider_IncrementTitle` and `Slider_DecrementTitle` keys, with English fallbacks.
* **Touch:** Handles respond to `touchstart`, `touchmove` and `touchend`.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Range slider

A `SliderType.Range` slider renders two handles, each with the `slider` role and its own `aria-valuenow`. The handles are not separated by the keys: Home and End on a handle stop at the other handle's value.

### Increase and decrease buttons

The buttons are rendered when `ShowButtons` is `true`. They are not focusable (`tabindex="-1"`), so they are for pointer use. The keyboard equivalent is the arrow keys on the handle.

### Tooltip

When the tooltip is visible and `ShowOn` is `Hover` or `Auto`, the tooltip is shown for about 300 ms when a handle receives focus, and it is closed after a key press changes the value.

### Custom values

When `CustomValues` is set, `aria-valuenow` contains the custom value of the current index, while `aria-valuemin` and `aria-valuemax` contain `Min` and `Max`.

### Enabled and read-only

`Enabled="false"` adds the `e-disabled` class and `ReadOnly="true"` adds the `e-read-only` class to the container. Pointer and keyboard changes are ignored in both states. The handles keep `tabindex="0"`, and the component does not render `aria-disabled` or `aria-readonly`.

## Accessibility Notes

* `aria-valuenow` is set by script after initialization, not in the first server render.
* `aria-label="slider"` is fixed and not localized. On a range slider both handles have the same label.
* The component does not render `aria-valuetext` or `aria-labelledby`.
* The disabled and read-only states are not exposed through ARIA attributes, and the handles stay in the tab order.
* The increase and decrease buttons are not keyboard focusable.
* The tooltip shown on focus is closed after about 300 ms and is not linked to the handle with an ARIA attribute.

## See also

* [Accessibility in Blazor Slider](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
