---
layout: post
title: WAI-ARIA Support in Blazor Mention | Syncfusion
description: Learn the WAI-ARIA roles, attributes, and keyboard interactions that the Blazor Mention component applies to its target element and suggestion popup.
platform: Blazor
control: Mention
documentation: ug
---

# WAI-ARIA Support in Blazor Mention

## Overview

The Blazor Mention component does not render an input. It attaches to a target element that you provide (for example, a `div` with `contenteditable`, a `textarea`, or a Rich Text Editor) and shows a popup list of suggestions when the user types the mention character. ARIA attributes are therefore applied in two places: the target element (by script) and the suggestion popup (by the component markup).

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Target element | `role="textbox"` | Set by script during component initialization, after the first render. It is set on the resolved target element (the content area when the target is a Rich Text Editor). |
| Target element | `contenteditable="true"` | Set by script only when the target is a content-editable element. The `e-mention` class is added at the same time. |
| Target element | `aria-owns` | Set by script when the popup opens. The value is `<ID>_options`, the `id` of the popup list. Removed when the popup closes. |
| Target element | `aria-activedescendant` | Set by script when the popup opens, and only if one list item already has the active (`e-active`) state. The value is the `id` of that item. It is removed when the popup closes. It is not updated while arrow keys move through the list. |
| Popup list (`ul`) | `role="listbox"` | Set when the list has items. |
| Popup list (`ul`) | `aria-label` | Localized `Popup_AriaLabel` text, or `popup` when no localized text exists. |
| Popup list (`ul`) | `tabindex="0"` | Always set on the rendered list. |
| List item (`li`) | `role="option"` | Set on each item, including group header items. |
| List item (`li`) | `id` | `<ID>-<index>` for each item. |
| Disabled list item (`li`) | `aria-disabled="true"`, `aria-selected="false"` | Set only for items disabled through the `Fields.Disabled` mapping or the `DisableItem` method. |
| Popup content container (`div`) | `aria-owns` | Set by script only when the target is inside a Rich Text Editor. The value is the `id` of the Rich Text Editor root element. |

## Keyboard Interaction

Keyboard handling is attached only on non-device (desktop) browsers. The keys act while the popup is open.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>↓</kbd> | <kbd>↓</kbd> | Moves to the next item. When no item is active, moves to the first item. After the last item, it moves to the first item. |
| <kbd>↑</kbd> | <kbd>↑</kbd> | Moves to the previous item. When no item is active, moves to the last item. Before the first item, it moves to the last item. |
| <kbd>Enter</kbd> | <kbd>Enter</kbd> | Inserts the active item and closes the popup. The default action of the key is prevented only when the popup is open. |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | When the popup is open, inserts the active item, closes the popup, and prevents the default action. When the popup is closed, native tab behavior applies. |
| <kbd>Esc</kbd> | <kbd>Esc</kbd> | Closes the popup. |

When `Fields.Disabled` is set, disabled items are skipped by <kbd>↑</kbd> and <kbd>↓</kbd>. Group header items are always skipped.

## Accessibility Features

- **Keyboard navigation:** Items are chosen with arrow keys while the text cursor stays in the target element. The list is not focused by script.
- **Focus management:** Focus remains in the target element. After a selection, the script calls `focus()` on the target element.
- **Screen readers:** `aria-owns` links the target to the list while the popup is open. The `role="listbox"`, `option`, and `aria-label` attributes describe the popup. See [Accessibility Notes](#accessibility-notes) for what the component does not expose.
- **RTL:** When the global RTL option (`SyncfusionService.options.EnableRtl`) is on, the popup container gets the `e-rtl` class and the popup is created with RTL enabled.
- **Localization:** The `Popup_AriaLabel`, `Mention_NoRecordsTemplate`, and `Mention_ActionFailureTemplate` keys are read from the localizer. The English defaults are `popup`, `No records found`, and `The action failure`.
- **Popup:** The popup closes on <kbd>Esc</kbd>, <kbd>Enter</kbd>, <kbd>Tab</kbd>, and on a mouse press outside the target and popup.
- **Touch:** On device browsers, the keyboard handler is not attached. Selection is by tap on the list item.
- **High contrast:** The package includes a `fluent2-highcontrast` stylesheet for the Mention.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Suggestion popup

The popup opens when the mention character is typed (subject to `RequireLeadingSpace`, `MinLength`, and `AllowSpaces`) or when `ShowPopupAsync` is called. Opening the popup does not move focus.

### Filtering

Typing after the mention character filters the list. The component raises the `Filtering` event on each change. The filtered result is shown in the same `listbox`. When no items match, the popup shows the no-records text without a `listbox` or `option` role.

### Inserted mention

The selected item is inserted into a content-editable target as a `span` with the `e-mention-chip` class and `contenteditable="false"`. The chip has no role or other ARIA attribute.

### Disabled items

Items marked as disabled receive `aria-disabled="true"` and `aria-selected="false"` and are skipped by keyboard navigation (when `Fields.Disabled` is used).

### Templates

`ItemTemplate`, `GroupTemplate`, `DisplayTemplate`, `NoRecordsTemplate`, `ActionFailureTemplate`, and `SpinnerTemplate` replace the content of their elements. The `li` attributes listed above are unchanged. Provide text that a screen reader can read.

## Accessibility Notes

- `aria-selected` is not set on enabled items. The selected (active) item is shown by the `e-active` CSS class only.
- `aria-activedescendant` is set only when the popup opens with an item already active. In the source, it is not updated when you press <kbd>↑</kbd> or <kbd>↓</kbd>.
- `role="textbox"`, `aria-owns`, and `aria-activedescendant` are added by script after the first render and after interaction, not in the initial markup.
- The `Alt` + `↓` and `Alt` + `↑` shortcuts, <kbd>Home</kbd>, <kbd>End</kbd>, <kbd>PageUp</kbd>, and <kbd>PageDown</kbd> are mapped by the script, but the component handles only the keys listed above for the popup list.
- There is no `aria-expanded`, `aria-haspopup`, or `aria-autocomplete` on the target element.
- On device browsers, there is no keyboard handler.
- No label is generated for the target element. Provide an accessible name on your own element.

## See also

- [Accessibility in Blazor Mention](./accessibility)
- [Accessibility in Blazor components](../common/accessibility)
