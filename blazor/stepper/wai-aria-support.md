---
layout: post
title: WAI-ARIA Support in Blazor Stepper | Syncfusion
description: Roles, ARIA attributes, keyboard interaction and accessibility behavior of the Blazor Stepper component, as implemented in its source.
platform: Blazor
control: Stepper
documentation: ug
---

# WAI-ARIA Support in Blazor Stepper

## Overview

The Blazor Stepper renders a `nav` element that contains an ordered list (`ol`) of steps (`li`). The component does not set a `role` attribute. State attributes such as `aria-current` and `tabindex` are applied to the step elements by a script, after the component has rendered. Keyboard handling is done by that script.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Root `nav` | Native `navigation` landmark | Rendered as a `nav` element. No `role` or `aria-label` is added by the component. Attributes supplied through `HtmlAttributes` are applied to this element. |
| Steps list `ol` | Native ordered list | Steps are rendered as `li` elements in an `ol`. |
| Step `li` | `id` | Rendered as `<stepper id>-step-<number>`. |
| Step `li` | `tabindex="0"` | Set by script on the step that is in progress (the active step). Not present until the script has initialized the component. |
| Step `li` | `tabindex="-1"` | Set by script on all other steps. |
| Step `li` | `aria-current="true"` | Set by script on the active step. Not present on first server render. |
| Step `li` | `aria-current="false"` | Set by script on all other steps. |
| Step label `span` (`e-label`) | `aria-disabled="true"` | Rendered only when the step has `Disabled` set to true and the step label is rendered in the `e-label` element. The attribute is omitted otherwise. |

## Keyboard Interaction

Keys are handled on the step `li` elements. They do nothing when `ReadOnly` is true.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>→</kbd>, <kbd>↓</kbd> | <kbd>→</kbd>, <kbd>↓</kbd> | Moves the focus indicator to the next step. Disabled steps are skipped. |
| <kbd>←</kbd>, <kbd>↑</kbd> | <kbd>←</kbd>, <kbd>↑</kbd> | Moves the focus indicator to the previous step. Disabled steps are skipped. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves the focus indicator to the next step. On the last step (when the focus indicator is shown) it leaves the Stepper. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>⇧</kbd> + <kbd>Tab</kbd> | Moves the focus indicator to the previous step. On the first step (when the focus indicator is shown) it leaves the Stepper. |
| <kbd>Home</kbd> | <kbd>Home</kbd> | Moves the focus indicator to the first step (the last step when RTL is enabled). |
| <kbd>End</kbd> | <kbd>End</kbd> | Moves the focus indicator to the last step (the first step when RTL is enabled). |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Enter</kbd> or <kbd>Space</kbd> | Navigates to the step that has the focus indicator (the active step when none is marked) and moves browser focus to that step. In `Linear` mode, only a step next to the active step can be activated. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Removes the focus indicator from the step. |

## Accessibility Features

### Keyboard navigation

The same arrow keys work in horizontal and vertical orientation; the script does not check `Orientation` when it processes arrow keys. With RTL enabled in a horizontal Stepper, the direction of <kbd>←</kbd>, <kbd>↑</kbd> and Shift+<kbd>Tab</kbd> is reversed so that they move to the next step.

### Focus management

* Only the active step has `tabindex="0"`, so the Stepper is one Tab stop.
* Arrow keys, <kbd>Tab</kbd>, <kbd>Home</kbd> and <kbd>End</kbd> move a visual focus indicator by adding the `e-step-focus` class to a step. Browser focus remains on the active step until you press <kbd>Enter</kbd> or <kbd>Space</kbd>.
* Clicking anywhere in the window removes the indicator.

### Right-to-left

RTL is read from the global Syncfusion Blazor option (`EnableRtl`). When enabled, the `e-rtl` class is added to the root and the direction of the keys listed above changes for horizontal steppers and for <kbd>Home</kbd>/<kbd>End</kbd>.

### Localization

The text of the optional marker uses the localizer key `Stepper_Optional`. When the key has no value, the text "Optional" is rendered.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Linear mode

When `Linear` is true, clicking or pressing <kbd>Enter</kbd>/<kbd>Space</kbd> works only for the step immediately before or after the active step.

### Read-only mode

When `ReadOnly` is true, click and keyboard handling are ignored. No `aria-readonly` attribute is rendered.

### Disabled steps

A disabled step is skipped by arrow navigation. The `aria-disabled` attribute is rendered on the label text only (see the table), not on the `li`.

### Validation state

Steps with `IsValid` set show a check icon (`e-check`) or an information icon (`e-circle-info`), and the step gets the `e-step-valid` or `e-step-error` class. The icons are `span` elements with no text alternative and no `aria-invalid`.

### Optional steps

An optional step renders a text `span` ("Optional" or the localized value).

### Tooltip

When `ShowTooltip` is true, each step has a Tooltip that opens on hover only. The tooltip content (label or text, or `TooltipTemplate`) is not shown on keyboard focus.

### Templates

When `Template` is used, the template replaces the step content. The `li` element and its script-set attributes remain.

## Accessibility Notes

* `aria-current` and `tabindex` are applied by script after render, so they are missing before the script initializes.
* `aria-current="false"` is rendered on inactive steps rather than being omitted.
* The visual focus indicator (`e-step-focus`) can differ from the element that has browser focus, so assistive technologies announce the active step, not the step the indicator is on, until <kbd>Enter</kbd> or <kbd>Space</kbd> is pressed.
* The step status (not started, in progress, completed) is expressed through CSS classes only.
* The component does not render `aria-label` on steps or on the Stepper.

## See also

* [Accessibility in Blazor Stepper](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
