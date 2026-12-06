---
layout: post
title: Accessibility in Blazor Card | Syncfusion
description: Learn about accessibility in the Blazor Card component, including ARIA attributes, keyboard behavior, and right-to-left support.
platform: Blazor
control: Card
documentation: ug
---

# Accessibility in Blazor Card

The Blazor Card component is a static, presentational container. It renders plain `div` elements and does not add component-specific [WAI-ARIA](https://www.w3.org/TR/wai-aria/#roles) roles, states, or keyboard handling. Accessibility of the card content depends on the markup and attributes you supply.


## WAI-ARIA attributes

The Blazor Card component does not render any `role`, `aria-*`, or `tabindex` attributes by default. The card root element is a `div` with the `e-card` class, and the header, content, image, footer, and stacked sections are also plain `div` elements.

Additional HTML attributes that you set on the `SfCard` component (for example `role`, `aria-label`, `aria-labelledby`, or `tabindex`) are passed through to the card root element. Use them to expose the card to assistive technologies when your scenario requires it.

```cshtml
<SfCard role="article" aria-label="Product summary">
    <CardHeader Title="Product" />
    <CardContent Content="Description of the product." />
</SfCard>
```

## Keyboard interaction

The Blazor Card component does not define component-specific keyboard shortcuts and does not handle keyboard events. The card itself is not focusable by default.

Interactive elements that you place inside the card, such as the buttons rendered by `CardFooterContent` with the `Text` property or any buttons, links, or inputs you add, follow standard browser keyboard behavior (<kbd>Tab</kbd> / <kbd>Shift</kbd> + <kbd>Tab</kbd> to move focus, <kbd>Enter</kbd> or <kbd>Space</kbd> to activate a button).

## Right-to-left support

Set the `EnableRtl` property to `true` to render the card with right-to-left layout. The component adds the `e-rtl` class to the card root element. The class is also applied when RTL is enabled globally through the Syncfusion Blazor service options. No `dir` attribute is added by the component.

```cshtml
<SfCard EnableRtl="true">
    <CardHeader Title="بطاقة" />
    <CardContent Content="المحتوى" />
</SfCard>
```

## Ensuring accessibility

* Provide an accessible name for the card when it represents a distinct region by using `aria-label` or `aria-labelledby` on `SfCard`.
* `CardImage` and the header image (`ImageUrl` on `CardHeader`) are rendered as CSS `background-image` on `div` elements and do not render an `img` element or `alt` text. Provide the equivalent text in nearby content, or add `role="img"` and `aria-label` to your own image markup when the image conveys information.
* Ensure that any interactive content inside the card is reachable by keyboard and has a visible label.

## See also

* [Accessibility in Blazor components](../common/accessibility.md)
