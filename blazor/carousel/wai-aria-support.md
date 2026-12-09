---
layout: post
title: WAI-ARIA Support in Blazor Carousel | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior implemented by the Blazor Carousel component.
platform: Blazor
control: Carousel
documentation: ug
---

# WAI-ARIA Support in Blazor Carousel

## Overview

The Blazor Carousel root is a focusable region (`tabindex="0"`) that contains slides, previous/next/play buttons and indicators. Keyboard handling is done in C# on the root element and is controlled by `AllowKeyboardInteraction`. Button and indicator labels come from the Syncfusion string localizer.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| Root `<div>` | `role="region"`, `aria-roledescription="carousel"`, `tabindex="0"` | Always set. |
| Root | `aria-label` | Set from the localizer key `Carousel_SlideShow`. If you pass your own `aria-label` as an unmatched attribute, your value is used instead. |
| Items container | `aria-live` | `off` when `AutoPlay` is `true`, `polite` otherwise. |
| Slide `<div>` | `role="group"`, `aria-roledescription="slide"` | Set on each slide. |
| Slide | `aria-hidden` | `false` for the selected slide and `true` for the others. Not set on the cloned slides that are added when `Loop` is enabled and swipe is allowed. |
| Slide | `inert` | Set on non-selected slides and on the loop clones. |
| Previous button | `aria-label` | From localizer key `Carousel_PreviousSlide`. Rendered only when `ButtonsVisibility` is not `Hidden` and `PreviousButtonTemplate` is not used. The button is disabled when `Loop` is `false` and the first slide is selected. |
| Next button | `aria-label` | From localizer key `Carousel_NextSlide`. Same conditions as above, disabled at the last slide when `Loop` is `false`. |
| Play/pause button | `aria-label` | From `Carousel_PlaySlide` when `AutoPlay` is `true`, otherwise from `Carousel_PauseSlide`. Rendered only when `ShowPlayButton` is `true` and `PlayButtonTemplate` is not used. |
| Indicator item | `aria-current` | `true` on the indicator of the selected slide, `false` on the others. Rendered for `Default` and `Dynamic` indicator types. |
| Indicator button | `aria-label` | Built as `Carousel_Slide` + slide number + `Carousel_Of` + slide count. Rendered for the `Default` indicator type without `IndicatorsTemplate`. |

## Keyboard Interaction

Keys are handled on the Carousel root, so they also work while a button or indicator inside it has focus. When `AllowKeyboardInteraction` is `false`, no key handler is attached.

| Windows | Mac | Action |
|---|---|---|
| <kbd>←</kbd> / <kbd>↑</kbd> | <kbd>←</kbd> / <kbd>↑</kbd> | Moves to the previous slide. At the first slide it wraps to the last slide when `Loop` is `true`; does nothing when `Loop` is `false`. |
| <kbd>→</kbd> / <kbd>↓</kbd> | <kbd>→</kbd> / <kbd>↓</kbd> | Moves to the next slide. At the last slide it wraps to the first slide when `Loop` is `true`; does nothing when `Loop` is `false`. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves to the first slide. |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves to the last slide. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Toggles play/pause of automatic slide change. Ignored after focus has moved to one of the Carousel's own buttons or indicator buttons. |
| <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> | Native browser behavior between the root, the buttons and the indicator buttons. |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | On a focused button, native button activation. |

## Accessibility Features

### Focus management

Focusing anything inside the Carousel (`focusin`) pauses automatic sliding and adds a hover-state class; `focusout` removes it and resumes the interval. Focusing one of the Carousel's own buttons or indicator buttons also adds a key-press class, which stops <kbd>Space</kbd> from toggling play/pause.

### Right-to-left

`EnableRtl` (or the global `EnableRtl` option) adds the `e-rtl` class. In swipe handling, the script swaps left and right swipe directions when `e-rtl` is present.

### Localization

The root label and the button and indicator labels use the keys `Carousel_SlideShow`, `Carousel_PreviousSlide`, `Carousel_NextSlide`, `Carousel_PlaySlide`, `Carousel_PauseSlide`, `Carousel_Slide` and `Carousel_Of`. Provide translations through the Syncfusion localization resources.

### Touch

Swipe uses the script's touch module when `EnableTouchSwipe` is on and `SwipeMode` allows `Touch` or `Mouse`. Swipe is a pointer-only way to change slides; the keyboard and buttons are the alternatives.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Auto play and pause on hover/focus

With `AutoPlay`, the slide interval is reset while the pointer is over the Carousel (when `PauseOnHover` is on) or while focus is inside it, and restarts on mouse out or focus out.

### Templates

When `PreviousButtonTemplate`, `NextButtonTemplate`, `PlayButtonTemplate` or `IndicatorsTemplate` is used, the default buttons and their `aria-label` values are not rendered. Accessible names for the template content are the application's responsibility.

### Indicator types

`Fraction` renders text such as `1 / 5` without ARIA attributes. `Progress` renders a bar without text or ARIA attributes. `Dynamic` renders indicator items with `aria-current` but no indicator buttons.

## Accessibility Notes

- Pressing <kbd>←</kbd>/<kbd>↑</kbd> with `EnableRtl` set always selects the last slide; the arrow keys are not mirrored for RTL.
- The play/pause button label uses `Carousel_PlaySlide` while `AutoPlay` is `true` and `Carousel_PauseSlide` while it is `false`. Check that your resource text matches the intended meaning for each state.
- Indicator `<div>` items with `aria-current` are click targets; only the inner `SfButton` in the `Default` type is focusable.
- The first and last cloned slides used for looping are marked `inert` but have no `aria-hidden`.
- The root is a tab stop and also is the element that receives key events.

## See also

* [Accessibility in Blazor Carousel](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
