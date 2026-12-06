---
layout: post
title: WAI-ARIA Support in Blazor ButtonGroup | Syncfusion
description: Lists the roles, attributes and keyboard behavior of the Blazor ButtonGroup as implemented in its source.
platform: Blazor
control: ButtonGroup
documentation: ug
---

# WAI-ARIA Support in Blazor ButtonGroup

## Overview

The Blazor ButtonGroup renders a container (`div.e-btn-group`) that holds `ButtonGroupButton` items. The `Mode` setting decides how the items render. In `Default` mode each item is an `SfButton`. In `Single` mode each item is a radio `input` with a `label`. In `Multiple` mode each item is a checkbox `input` with a `label`. Selection behavior therefore comes from native input elements.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Container (`div.e-btn-group`) | none | No `role` or `aria-label` is set by the component. Values supplied through `HtmlAttributes` are applied to the container. |
| Item, `Default` mode | `SfButton` | Rendered by the Buttons package; `Disabled`, `IsToggle`, `IsPrimary` and `HtmlAttributes` are passed to it. The component sets no `role` or `aria-*`. |
| Item, `Single` mode | `input type="radio"` | Native radio with a generated `id`. The radio `name` is the item `Name`, or a group-generated name shared by all items when `Name` is not set. |
| Item, `Multiple` mode | `input type="checkbox"` | Native checkbox with a generated `id`. |
| Input (`Single` / `Multiple`) | `checked`, `disabled` | `checked` reflects `Selected`. `disabled` reflects `Disabled`. |
| Label (`Single` / `Multiple`) | `for` | Points to the `id` of its input, so the label text is the accessible name of the input. |
| Label (`Single` / `Multiple`) | `title` | Set from the `title` value in the item `HtmlAttributes`. It is empty when none is given. |

## Keyboard Interaction

The component has no keyboard handling. Behavior is native to the rendered elements:

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus between buttons, or into and out of a radio group or between checkboxes, according to browser behavior. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Browser behavior for the focused button or checkbox (activate or toggle). |
| <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> | <kbd>↑</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> | Browser behavior for radio inputs in `Single` mode: moves selection within the radio group. |

## Accessibility Features

### Selection and multi-selection

`Single` mode uses radio inputs that share a `name`, so the browser keeps one selected item. `Multiple` mode uses checkboxes, so any number of items can be checked. The checked state is exposed by the native input, not by `aria-pressed` or `aria-checked`.

### Screen readers

Name and state come from the native `input` and its associated `label` in `Single` and `Multiple` modes. In `Default` mode they come from the `SfButton` content.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Disabled items

`Disabled` on an item is rendered as the native `disabled` attribute on the input, or passed to `SfButton` in `Default` mode.

### Icons

In `Single` and `Multiple` modes the icon is rendered in a `span` inside the label with no `aria-hidden`. In `Default` mode the icon is rendered by `SfButton`.

## Accessibility Notes

* The container has no `role="group"` and no accessible name. Add `role` and `aria-label` through `HtmlAttributes` to name the group.
* The component does not set `aria-pressed` for toggle or selected buttons in any mode.
* The input `id` is generated in the markup during render; do not rely on it from application code.
* Icon-only items need a `title` or other accessible name; only `title` is mapped onto the label.

## See also

* [Accessibility in Blazor ButtonGroup](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
