---
layout: post
title: WAI-ARIA Support in Blazor Card | Syncfusion
description: Learn which WAI-ARIA roles, attributes, and keyboard behavior the Blazor Card component renders and how to add accessibility attributes yourself.
platform: Blazor
control: Card
documentation: ug
---

# WAI-ARIA Support in Blazor Card

## Overview

The Blazor Card component is a static, presentational container made of plain `div` elements. The component does not render any `role`, `aria-*`, or `tabindex` attributes and does not handle keyboard events. Any accessibility semantics must come from the attributes and content that you supply.

## WAI-ARIA Roles and Attributes

| Element | Role / Attribute | Description |
| --- | --- | --- |
| Card root (`div.e-card`) | None rendered by the component | No `role`, `aria-*`, or `tabindex` is added. |
| Card root (`div.e-card`) | Any attribute that you set on `SfCard` (for example `role`, `aria-label`, `aria-labelledby`, `tabindex`) | Unmatched attributes are captured by `HtmlAttributes` and rendered on the root element through `@attributes`. |
| Header, content, footer, stacked sections (`div`) | None rendered by the component | These sections are plain `div` elements with CSS classes. |
| Card image and header image (`div`) | None rendered by the component | Images are set as a CSS `background-image` on a `div`. No `img` element or `alt` text is rendered. |
| Footer button (`button.e-btn.e-card-btn`) | Native `button` semantics | Rendered by `CardFooterContent` only when the `Text` property is set. No ARIA attributes are added. |

## Keyboard Interaction

The component does not define keyboard shortcuts. The card root is not focusable unless you add `tabindex` yourself. Interactive elements inside the card follow native browser behavior.

| Windows | Mac | Action |
| --- | --- | --- |
| <kbd>Tab</kbd> | <kbd>Tab</kbd> | Moves focus to the next focusable element inside the card (native browser behavior). |
| <kbd>Shift</kbd> + <kbd>Tab</kbd> | <kbd>Shift</kbd> + <kbd>Tab</kbd> | Moves focus to the previous focusable element (native browser behavior). |
| <kbd>Enter</kbd> or <kbd>Space</kbd> | <kbd>Return</kbd> or <kbd>Space</kbd> | Activates a footer `button` that has focus (native browser behavior). |

## Accessibility Features

### Keyboard navigation

The component adds no key handling. Focus order follows the DOM order of the content that you place inside the card.

### Right-to-left

When `EnableRtl` is `true`, or when RTL is enabled globally through the Syncfusion Blazor service options, the `e-rtl` class is added to the card root element. The component does not add a `dir` attribute.

### Focus styling

The theme style sheets include `:focus` styles for `.e-card` and for the footer buttons and links (`.e-card-btn`). The `.e-card` focus style applies only when the card receives focus, which requires a `tabindex` that you add.

### High contrast

A `fluent2-highcontrast` theme style sheet is included in the package.

## Accessibility Compliance

No accessibility compliance statements are made on this page; behavior listed is derived from the component implementation.

## Feature-Specific Accessibility Behavior

### Images

`CardImage` and the `ImageUrl` of `CardHeader` render a `div` with an inline `background-image` style. Because no `img` element or `alt` text is rendered, the image is not exposed as an image to assistive technologies. Provide the equivalent information as text, or add `role="img"` and `aria-label` in your own markup.

### Titles and text content

`Title`, `SubTitle`, `Content`, and footer button `Text` are rendered as text inside `div` or `button` elements. The component does not render heading elements.

### Orientation

The `Orientation` property only adds CSS classes to change layout. It does not change DOM roles or reading order.

### Adding attributes

```cshtml
<SfCard role="article" aria-label="Product summary">
    <CardHeader Title="Product" />
    <CardContent Content="Description of the product." />
</SfCard>
```

## Accessibility Notes

* The card has no accessible name unless you set `aria-label` or `aria-labelledby`.
* The card root is not focusable by default.
* Images rendered through `CardImage` and header `ImageUrl` have no text alternative.
* Only the `SfCard` component captures additional attributes. `CardHeader`, `CardContent`, `CardFooter`, `CardFooterContent`, `CardImage`, and `CardStacked` do not render user-supplied attributes.

## See also

* [Accessibility in Blazor Card](./accessibility)
* [Accessibility in Blazor components](../common/accessibility)
