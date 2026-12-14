---
layout: post
title: Accessibility Support in Blazor Pager Component | Syncfusion®
description: Learn about accessibility features in Blazor Pager component, including WAI-ARIA roles and keyboard navigation.
platform: Blazor
control: Pager
documentation: ug
---

# Accessibility in Blazor Pager Component

The Blazor Pager component is designed to meet widely recognized accessibility standards, ensuring compatibility with assistive technologies and delivering an inclusive experience. It adheres to the following guidelines:

- [ADA](https://www.ada.gov/) – Americans with Disabilities Act compliance for accessible digital content.
- [Section 508](https://www.section508.gov/) – U.S. federal accessibility requirements for software applications.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) – Web Content Accessibility Guidelines for perceivable, operable, and understandable content.
- [WAI-ARIA Roles](https://www.w3.org/TR/wai-aria/#roles) – Accessible Rich Internet Applications specifications for improved interaction with assistive technologies.

## Accessibility Compliance

The table below lists the accessibility features supported by the Blazor Pager component:

| Accessibility Criteria | Compatibility |
| -- | -- |
| [WCAG 2.2 Support](../common/accessibility#accessibility-standards) | AA |
| [Section 508 Support](../common/accessibility#accessibility-standards) | <img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> |
| [Screen Reader Support](../common/accessibility#screen-reader-support) | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">  |
| [Right-To-Left Support](../common/accessibility#right-to-left-support) | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| [Color Contrast](../common/accessibility#color-contrast) | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| [Mobile Device Support](../common/accessibility#mobile-device-support) | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| [Keyboard Navigation Support](../common/accessibility#keyboard-navigation-support) | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |
| [Axe-core Accessibility Validation](../common/accessibility#ensuring-accessibility) | <img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> |

<style>
    .post .post-content img {
        display: inline-block;
        margin: 0.5em 0;
    }
</style>

**Legend:**

<div><img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes"> - Fully meets the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate"> - Partially meets the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/not-supported.png" alt="No"> - Does not meet the requirement.</div>

## WAI-ARIA

The Blazor Pager component applies Accessible Rich Internet Applications ([WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/patterns/)) roles and attributes to improve interoperability with assistive technologies. The tables below list each element by its CSS class selector, the attribute it uses, and its purpose.

### Pager container

| Selector | Attribute | Purpose |
|----------|-----------|---------|
| `.e-pager` | `role="navigation"` | Marks the whole pager as a navigation region, so screen readers can jump to it. |
| | `aria-label="Pager Container"` | Names the navigation region, so users hear what it is before they enter it. |
| `.e-pagercontainer` | `role="navigation"` | Marks the page items and navigation buttons as a navigation group. |

### Navigation buttons

| Selector | Attribute | Purpose |
|----------|-----------|---------|
| `.e-first`, `.e-prev`, `.e-next`, `.e-last` | `role="button"` | Tells assistive technology that the icon is a button the user can activate. |
| | `title` | Shows a tooltip that says where the button moves, such as the first or previous page. |
| | `aria-label` | Announces where the button moves when a screen reader reaches it. |
| | `aria-disabled="true"` or `"false"` | Tells users that the button has no effect in its direction, such as Previous on the first page. |

### Ellipsis links

The ellipsis links move the selection to the previous or next group of pages.

| Selector | Attribute | Purpose |
|----------|-----------|---------|
| `.e-pp` (previous group) | `title`, `aria-label` | Shows and announces that the link moves to the previous group of pages. |
| `.e-np` (next group) | `title`, `aria-label` | Shows and announces that the link moves to the next group of pages. |

### Page items

| Selector | Attribute | Purpose |
|----------|-----------|---------|
| `.e-numericitem` | `aria-label="Page <n> of <total> Pages"` | Announces which page the item opens and how many pages exist in total. |

### Page-size dropdown

The page-size dropdown is a `SfDropDownList` inside `.e-pagesizes`. It sets `PageSize` when the user selects an item.

| Selector | Attribute | Purpose |
|----------|-----------|---------|
| `.e-pagerdropdown` | `aria-label` | Names the dropdown, so screen readers announce it as the page-size control. |
| | `aria-labelledby="sfpager_items_label"` | Uses the visible "Items per page" label as the dropdown name, so the name matches what sighted users see. |

## Keyboard navigation

The Blazor Pager component supports keyboard interactions to ensure accessibility for individuals relying on assistive technologies or keyboard navigation. The available shortcuts are:

| **Windows**                     | **Mac**                          | **Action**                                |
|---------------------------------|----------------------------------|-------------------------------------------|
| <kbd>Page Down</kbd> / <kbd>→</kbd> | <kbd>Page Down</kbd> / <kbd>→</kbd> | Navigate to the next page                |
| <kbd>Page Up</kbd> / <kbd>←</kbd>   | <kbd>Page Up</kbd> / <kbd>←</kbd>   | Navigate to the previous page            |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | <kbd>Enter</kbd> / <kbd>Space</kbd> | Select the currently focused page        |
| <kbd>Tab</kbd>                      | <kbd>Tab</kbd>                      | Move focus to the next pager item        |
| <kbd>Shift</kbd> + <kbd>Tab</kbd>   | <kbd>⇧</kbd> + <kbd>Tab</kbd>       | Move focus to the previous pager item    |
| <kbd>Home</kbd>                     | <kbd>Home</kbd>                     | Navigate to the first page               |
| <kbd>End</kbd>                      | <kbd>End</kbd>                      | Navigate to the last page                |
| <kbd>Alt</kbd> + <kbd>Page Up</kbd> | <kbd>⌥</kbd> + <kbd>Page Up</kbd>   | Navigate to the previous pager group     |
| <kbd>Alt</kbd> + <kbd>Page Down</kbd>| <kbd>⌥</kbd> + <kbd>Page Down</kbd> | Navigate to the next pager group         |

For a live demo of the keyboard interactions, see the [Pager keyboard navigation demo](https://blazor.syncfusion.com/demos/pager/keyboard-navigation?theme=fluent2).


## Ensuring accessibility

The Blazor Pager component's accessibility compliance is validated using [axe-core](https://www.nuget.org/packages/Deque.AxeCore.Playwright) integrated with Playwright tests. This automated testing ensures adherence to accessibility standards and identifies potential issues.

An interactive sample is available to evaluate the component’s accessibility using standard tools:

- [Accessibility Evaluation Sample](https://blazor.syncfusion.com/accessibility/pager)

## See also

* [Accessibility in Blazor components](https://blazor.syncfusion.com/documentation/common/accessibility)