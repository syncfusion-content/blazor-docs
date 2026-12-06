---
layout: post
title: WAI-ARIA Support in Blazor Chips | Syncfusion
description: Describes the roles, attributes, and keyboard behavior that the Blazor Chips component renders, based on its implementation.
platform: Blazor
control: Chips
documentation: ug
---

# WAI-ARIA Support in Blazor Chips

## Overview

The Blazor Chips (`SfChip`) component renders a container with `role="listbox"` and one `role="option"` element per chip defined in `ChipItems`. Each chip is focusable and handles key presses on the server through Blazor events.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
|---|---|---|
| Container `<div>` | `role="listbox"` | Always rendered. |
| Container `<div>` | `aria-label="listbox"` | Fixed text, always rendered. |
| Container `<div>` | `aria-multiselectable` | Always rendered. The value is `true` when `Selection` is `Multiple`, otherwise `false`. |
| Chip `<div>` | `role="option"` | Rendered for every chip defined in `ChipItems`, regardless of the `Selection` value. |
| Chip `<div>` | `tabindex="0"` | Rendered for every chip, including disabled chips. |
| Chip `<div>` | `aria-label` | The chip `Text`. Empty when `Text` is not set. |
| Chip `<div>` | `aria-selected` | `true` when the chip `Value` is in `SelectedChips`, otherwise `false`. Rendered for every chip. |
| Chip `<div>` | `data-value` | The chip `Value`, or `Text` when `Value` is empty. Not an ARIA attribute. |
| Chip `<div>` | Entries from `ChipItem.HtmlAttributes` | Applied after the attributes above and replace an entry with the same name. |

## Keyboard Interaction

| Windows | Mac | Action |
|---|---|---|
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Runs the chip click logic: toggles selection (when `Selection` is `Single` or `Multiple`) and raises `OnClick`. |
| <kbd>Space</kbd> | <kbd>Space</kbd> | Same as <kbd>Enter</kbd>. A script prevents the default page scroll for <kbd>Space</kbd> on a focused chip. |
| <kbd>Delete</kbd> | <kbd>Delete</kbd> | Deletes the focused chip. Works only when `EnableDelete` is `true`. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus between chips in rendered order (each chip has `tabindex="0"`). |

Enter, Space, and Delete are ignored when the chip has `Enabled` set to `false` or the `SfChip` has `Enabled` set to `false`.

## Accessibility Features

### Keyboard navigation

Every chip is a tab stop. There is no arrow-key navigation between chips.

### Focus management

The component records the focused chip index and adds a focused CSS class to that chip. After a mouse press or a click, focus handling is adjusted for selection chips (`RemoveFocus`).

### Screen readers

The listbox and option roles, `aria-label`, and `aria-selected` are rendered with the markup. They are not set by script after interaction.

### RTL

When `EnableRtl` is `true`, or RTL is enabled globally, the `e-rtl` class is added to the container. No ARIA attribute is changed.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Selection

`Selection` set to `Single` or `Multiple` toggles chips on click, Enter, or Space and updates `aria-selected` on the next render. With `Selection` set to `None`, chips still render with `role="option"` and `aria-selected="false"`.

### Delete

When `EnableDelete` is `true`, each chip without a trailing icon gets a delete `<span>`. The span responds to mouse click only and has no role, label, or tabindex. The keyboard equivalent is the <kbd>Delete</kbd> key on the focused chip.

### Disabled chips

A disabled chip (`ChipItem.Enabled` or `SfChip.Enabled` set to `false`) gets the `e-disabled` CSS class. The component does not set `aria-disabled` or `disabled`, and the chip keeps `tabindex="0"`.

### Templates and custom content

`ChipItem.Template` and `ChildContent` are rendered inside the chip. The `aria-label` stays the chip `Text`.

## Accessibility Notes

* `aria-disabled` is not rendered by the component. Disabled state is conveyed by CSS class only.
* The container `aria-label` is the fixed text `listbox`. Override it through `HtmlAttributes` on `SfChip` if a meaningful name is needed. The container attributes are built from `HtmlAttributes`; confirm the rendered result in the browser.
* The delete icon is mouse-only. Use the <kbd>Delete</kbd> key from the keyboard.
* A chip with only `Template` or icon content and no `Text` has an empty `aria-label`.

## See also

* [Accessibility in Blazor Chips](./accessibility)
* [Accessibility in Syncfusion Blazor components](../common/accessibility)
