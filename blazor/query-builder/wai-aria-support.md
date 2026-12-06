---
layout: post
title: WAI-ARIA Support in Blazor Query Builder | Syncfusion
description: Learn which labels, ARIA-related attributes, and keyboard behavior the Blazor Query Builder renders, based on the component implementation.
platform: Blazor
control: Query Builder
documentation: ug
---

# WAI-ARIA Support in Blazor Query Builder

## Overview

The Blazor Query Builder is composed of native `input`, `label`, `button`, and `textarea` elements and of Syncfusion DropDownList, DropDownButton, MultiSelect, TextBox, NumericTextBox, DatePicker, DateRangePicker, CheckBox, Button, and Tooltip components. The Query Builder does not render any `role` or `aria-*` attribute itself. Accessibility behavior comes from native elements, `title` attributes on action buttons, and the child components. A script adds drag-and-drop support and handles one key (<kbd>Escape</kbd>).

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Query Builder root (`div.e-query-builder`) | None | No `role`, `aria-label`, or `tabindex` is rendered. Attributes that you pass through `HtmlAttributes` are rendered on this element. |
| AND/OR connector (`input[type=radio]` and `label[for]`) | Native radio group and `label` with `for` | Rendered once for each group (hidden with `display: none` when `EnableIndividualConditions` is `true`). When `EnableIndividualConditions` is `true`, a connector is also rendered before each rule after the first one. The `label` `for` attribute points to the radio `id`. Radios in a pair share the same `name`. |
| AND/OR connector in a locked group | `disabled` | The group-level radio inputs get `disabled` when the group buttons are locked. Rule-level connector inputs get only the `e-disabled` class. |
| NOT toggle | `SfCheckBox` with `Label`, or `SfButton` with `Content` | Rendered when `EnableNotCondition` is `true`. A `SfCheckBox` is used when individual conditions are enabled. Otherwise a `SfButton` is used. The text comes from the `QueryBuilder_NOT` resource. |
| Add button (`SfDropDownButton`) | `title` | Rendered when `EnableIndividualConditions` is `false`. It is an icon-only dropdown button with the menu items Add Group and Add Condition. The `title` text is from the `QueryBuilder_AddButton` resource. |
| Add Condition and Add Group (`SfButton`) | `type="button"` | Rendered as buttons with visible text when `EnableIndividualConditions` is `true`, instead of the dropdown button. Text from `QueryBuilder_AddCondition` and `QueryBuilder_AddGroup`. |
| Delete group, Clone group, Lock group, and Unlock group buttons | `title`, `type="button"` | Icon-only buttons. `title` text is from the `QueryBuilder_DeleteGroup`, `QueryBuilder_CloneGroup`, `QueryBuilder_LockGroup`, and `QueryBuilder_UnLockGroup` resources. |
| Delete rule, Clone rule, Lock rule, and Unlock rule buttons | `title`, `type="button"` | Icon-only buttons (the delete button may have text in vertical display mode). `title` text is from the `QueryBuilder_DeleteRule`, `QueryBuilder_CloneRule`, `QueryBuilder_LockRule`, and `QueryBuilder_UnLockRule` resources. |
| Buttons and editors in a locked rule or group | `disabled` through the child component | `Disabled` or `Enabled=false` is passed to the Button, DropDownList, and input components. |
| Read-only query builder | `Readonly` | Passed to the DropDownList, TextBox, NumericTextBox, MultiSelect, DatePicker, and DateRangePicker components. |
| Field, operator, and value editors | Provided by the child components | `SfDropDownList` (field and operator), and `SfTextBox`, `SfNumericTextBox`, `SfMultiSelect`, `SfDatePicker`, or `SfDateRangePicker` (value). Their `Placeholder` text is set from `QueryBuilder_SelectField`, `QueryBuilder_SelectOperator`, and the value placeholders. No `label` or `aria-label` is added by the Query Builder. |
| Validation message (`SfTooltip`) | Provided by the Tooltip component | Custom-opened tooltip with the `e-querybuilder-error` class. The message text is from the `QueryBuilder_ValidationMessage` resource (default `This field is required`). |
| Drag handle (`span.e-drag-qb-rule`) | None | Rendered when `AllowDragAndDrop` is `true`. It is a `span` without a role, `tabindex`, or label. |
| Summary view toggle (`div.e-collapse-rule`) | `title` | Rendered when `SummaryView` is `true`. Text from `QueryBuilder_SummaryViewTitle` (default `Summary View`). It is a `div` with a click handler, and has no role or `tabindex`. |
| Summary text (`textarea.e-summary-text`) | `readonly` | Shows the rule summary in summary view. |
| Summary Edit button (`button.e-edit-rule`) | `type="button"` | Native button with the text from `QueryBuilder_Edit`. |

## Keyboard Interaction

The Query Builder defines one keyboard shortcut. All other keys are native browser behavior or are provided by the child components (for example, arrow keys in the DropDownList).

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next focusable control in DOM order, such as connector radios, field, operator, value editors, and action buttons. |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable control. |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Return</kbd> or <kbd>Space</kbd> | Activates a focused button (native button behavior). |
| <kbd>←</kbd> / <kbd>→</kbd> or <kbd>↑</kbd> / <kbd>↓</kbd> | <kbd>←</kbd> / <kbd>→</kbd> or <kbd>↑</kbd> / <kbd>↓</kbd> | Changes the selected AND/OR radio when a radio has focus (native radio group behavior). |
| <kbd>Escape</kbd> | <kbd>Escape</kbd> | Cancels an active rule drag. Removes the drop indicators and the drag clone. The handler is attached to the `document`. |

## Accessibility Features

### Keyboard navigation

Moving through a rule uses <kbd>Tab</kbd> across the native and child controls. The component has no custom arrow-key navigation between rules.

### Focus management

The Query Builder has no `focus()` calls and does not move focus when rules or groups are added, cloned, or removed.

### Screen readers

The `label` with `for` on connector radios, the visible text on Add Condition, Add Group, NOT, and Edit buttons, and the `title` text on icon-only buttons provide names. The field, operator, and value editors depend on the child components.

### Localization

Button titles, connector text, placeholders, operator names, and the validation message are read from `QueryBuilder_*` localization resources, with English text as fallback. See [Localization](./localization).

### Right-to-left

When `EnableRtl` is `true`, or RTL is enabled globally, the `e-rtl` class is added to the root and to the connector and button groups.

### Validation

When validation fails, a tooltip with the validation message is opened for the field or operator. See the feature section below.

### Drag and drop

See the feature section below.

### Touch

Drag and drop uses the Syncfusion `Draggable`, which handles mouse and touch input.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### AND/OR connectors

Connectors are native radio buttons with a `label`. The label `for` attribute matches the radio `id`.

### Lock and unlock

Locking a rule or group disables its buttons and editors through the `Disabled` or `Enabled` property of the child components, and adds the `e-disabled` class to the connector groups. The lock and unlock buttons change their `title` and icon.

### Validation

The tooltip opens on demand (`OpensOn="Custom"`). The Query Builder does not set `aria-invalid`, `aria-describedby`, `role="alert"`, or `aria-live` on the editors or on the tooltip.

### Drag and drop

Rules and groups are moved by dragging the `e-drag-qb-rule` handle with the mouse or touch. The component has no keyboard alternative for moving rules. Locked rules are not draggable. <kbd>Escape</kbd> cancels a drag in progress.

### Templates

Column templates, value templates, and header templates replace the default editors. The Query Builder adds no ARIA attributes to template content.

### Summary view

With `SummaryView`, the rule summary is shown in a read-only `textarea` and the Edit button returns to the editor. The toggle `div` is click-only.

### Group nesting

Groups are nested `div` elements (`e-group-container`, `e-group-body`, `e-rule-list`). No `role="group"`, `aria-level`, or list semantics are rendered.

## Accessibility Notes

* No `role` or `aria-*` attribute is rendered by the Query Builder. The root has no accessible name.
* Icon-only action buttons use `title` as their only name.
* The drag handle, and the summary toggle are not keyboard accessible.
* There is no keyboard alternative for drag and drop.
* The <kbd>Escape</kbd> handler is bound to the whole `document` and acts only on an active drag.
* The tooltip validation message has no programmatic link to the field it describes.
* Locked state is shown with the disabled state of child controls and CSS classes. No `aria-disabled` is added by the Query Builder.
* Group and rule structure is not exposed to assistive technologies.

## See also

* [Accessibility in Blazor Query Builder](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
