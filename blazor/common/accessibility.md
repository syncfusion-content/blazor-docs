---
layout: post
title: Accessibility in Blazor components | Syncfusion®
description: Blazor components support WCAG 2.2, Section 508, WAI-ARIA, ADA, and keyboard accessibility standards.
platform: Blazor
control: Common
documentation: ug
---

# Accessibility in Blazor components

All Blazor components follow WAI-ARIA by default, enabling accessible web applications that are fully navigable with assistive technologies.

## Accessibility overview

Accessibility in components refers to designing and building user interface elements so that users with disabilities can perceive, operate, and understand them. Examples include sufficient color contrast, alternative text for images, and keyboard-operable controls and interactions.

## Accessibility standards

A component is accessible when it is implemented in accordance with recognized accessibility standards.

The accessibility of the components consists of the following standards and aspects:

[ADA](https://www.ada.gov/) - A law to ensure that people with disabilities have the same opportunities and access as people without disabilities.

[WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/) - Guidelines from the W3C to ensure web content is accessible to people with disabilities, organized by success criteria at levels A, AA, and AAA.

[Section 508](https://www.section508.gov/) - U.S. federal standards for making electronic and information technology accessible, aligned with WCAG.

[WAI-ARIA](https://www.w3.org/WAI/ARIA/) - Roles, states, and properties that enhance accessibility of dynamic web content and applications for assistive technologies.

[Keyboard navigation](https://www.w3.org/TR/WCAG22/#keyboard-accessible) - The ability to use a keyboard to interact with and navigate a user interface.

Blazor components adhere to these established standards.

## Accessibility compliance

Accessibility support in Blazor components is based on adhering to and [applying recognized standards and technical specifications](#accessibility-standards) to ensure an intuitive experience for people with disabilities.

There are several methodologies of accessibility validation that can be performed on the Blazor components, such as:

The [WAI-ARIA patterns](https://www.w3.org/WAI/ARIA/apg/patterns/) are followed by the Blazor components to enable appreciable accessibility.

Each Blazor component is evaluated with manual screen reader testing and automated tests to ensure required attributes and behaviors are present.

Attributes are assigned and updated correctly during interaction. Each component has an appropriate `role` and ARIA attributes defined by the [WCAG 2.2](https://www.w3.org/TR/WCAG22/) specification.

In addition to the methodologies mentioned above, Blazor components are constructed to support the following accessibility aspects.

### Screen reader support

Blazor components are designed with accessibility and implement [WAI-ARIA](https://www.w3.org/WAI/ARIA/) guidelines to ensure compatibility with widely used assistive technologies. This enables users who rely on screen readers to effectively navigate, understand, and interact with application content.

The following screen readers are supported and validated with Blazor components:

* [JAWS](https://vispero.com/lp/download-jaws/) for Windows
* [NVDA](https://download.nvaccess.org/documentation/userGuide.html#Introduction) for Windows
* [Narrator](https://support.microsoft.com/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1) for Windows
* [VoiceOver](https://support.apple.com/guide/voiceover/vo2706/mac) for macOS

### Right-to-left support

Right-to-Left (RTL) support allows applications to effectively communicate with users who use languages that are written from right to left, such as Arabic, Hebrew, etc. Blazor components support the Right-to-Left feature. Refer to the [Right-to-Left documentation](https://blazor.syncfusion.com/documentation/common/right-to-left) to learn more about this support.

### Color contrast

Blazor components include [predefined themes](https://blazor.syncfusion.com/documentation/appearance/themes) that provide sufficient color contrast to benefit users with visual impairments.

### Mobile device support

Blazor components are more user-friendly and accessible to individuals using mobile devices, including those with disabilities. These are designed to be responsive, adaptable to various screen sizes and orientations, and touch-friendly.

### Keyboard navigation support

Blazor components support keyboard navigation, allowing users who rely on alternate methods to effortlessly navigate and interact with the component.

## Ensuring accessibility

Ensuring the accessibility of Blazor components is crucial for making the product inclusive and user-friendly for individuals with disabilities. This process involves various types of accessibility testing, including:

* **Automated testing**: Accessibility is validated using [axe-core](https://www.nuget.org/packages/Deque.AxeCore.Playwright) with Playwright tests.

* **Manual testing**: Manual evaluation using screen readers such as [Narrator](https://support.microsoft.com/windows/complete-guide-to-narrator-e4397a0d-ef4f-b386-d8ae-c172f109bdb1), [JAWS](https://vispero.com/lp/download-jaws/), [NVDA](https://download.nvaccess.org/documentation/userGuide.html#Introduction) for Windows and [VoiceOver](https://support.apple.com/guide/voiceover/vo2706/mac) for macOS.

Blazor components continually improve based on standards updates and user feedback to enhance accessibility.

## Voluntary Product Accessibility Template

The [Voluntary Product Accessibility Template (VPAT)](https://www.itic.org/policy/accessibility/vpat) provides a structured format to document how information and communication technology (ICT) products and services comply with accessibility standards. This template helps organizations clearly and effectively communicate their conformance with standards such as **Section 508**, **WCAG 2.2**, and **EN 301 549**.

[Download the Latest VPAT Document](https://www.itic.org/dotAsset/0d397438-611d-47da-861a-be9ee508da51.docx)

To review the accessibility conformance of Syncfusion<sup style="font-size:70%">&reg;</sup> products, you can download the latest version of the **Syncfusion<sup style="font-size:70%">&reg;</sup> VPAT document** here: [Syncfusion Blazor VPAT document](https://blazor.syncfusion.com/accessibility/blazor-syncfusion-vpat.docx)

This document provides detailed information on how Syncfusion<sup style="font-size:70%">&reg;</sup> products meet accessibility requirements, ensuring they are inclusive and usable for all individuals, including those with disabilities.

## Accessibility support for specific components

Consult the component-specific documents below for details on how Blazor components ensure compliance with accessibility standards, including Section 508, WAI-ARIA, WCAG 2.2, keyboard navigation, and more. The table uses the legend shown below.

<!-- markdownlint-disable MD033 -->
<table>
<tr>
<td>
<b>Components</b>
</td>
<td>
<b>WCAG 2.2</b>
</td>
<td>
<b>Section 508</b>
</td>
<td>
<b>Screen Reader</b>
</td>
<td>
<b>Right-To-Left</b>
</td>
<td>
<b>Color Contrast</b>
</td>
<td>
<b>Mobile Device</b>
</td>
<td>
<b>Keyboard Navigation</b>
</td>  
<td>
<b>Accessibility Example</b>
</td>
<td>
<b>Accessibility Documentation</b>
</td>
</tr>
<tr>
<td>
3D Chart
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
---
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/3d-chart/accessibility" target="_blank" aria-label="3D Chart accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Accordion 
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/accordion" target="_blank" aria-label="Accordion accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/accordion/accessibility" target="_blank" aria-label="Accordion accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Accumulation Chart
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/accumulation-chart" target="_blank" aria-label="Accumulation Chart accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/accumulation-chart/accessibility" target="_blank" aria-label="Accumulation Chart accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
AppBar
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/appbar" target="_blank" aria-label="AppBar accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/appbar/accessibility" target="_blank" aria-label="AppBar accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
AI AssistView
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/ai-assistview" target="_blank" aria-label="AI AssistView accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/ai-assistview/accessibility" target="_blank" aria-label="AI AssistView accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
AutoComplete
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/autocomplete" target="_blank" aria-label="AutoComplete accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/autocomplete/accessibility" target="_blank" aria-label="AutoComplete accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Breadcrumb
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/breadcrumb" target="_blank" aria-label="Breadcrumb accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/breadcrumb/accessibility" target="_blank" aria-label="Breadcrumb accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Bullet Chart
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/bullet-chart" target="_blank" aria-label="Bullet Chart accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/bullet-chart/accessibility" target="_blank" aria-label="Bullet Chart accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Button
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/button" target="_blank" aria-label="Button accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/button/accessibility" target="_blank" aria-label="Button accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Button Group
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/button-group" target="_blank" aria-label="Button Group accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/button-group/accessibility" target="_blank" aria-label="Button Group accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Calendar
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/calendar" target="_blank" aria-label="Calendar accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/calendar/accessibility" target="_blank" aria-label="Calendar accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Carousel
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> 
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/carousel" target="_blank" aria-label="Carousel accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/carousel/accessibility" target="_blank" aria-label="Carousel accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Chart
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/chart" target="_blank" aria-label="Chart accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/chart/accessibility" target="_blank" aria-label="Chart accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Chat UI
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/chat-ui" target="_blank" aria-label="Chat UI accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/chat-ui/accessibility" target="_blank" aria-label="Chat UI accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
CheckBox
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/checkbox" target="_blank" aria-label="CheckBox accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/check-box/accessibility" target="_blank" aria-label="CheckBox accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Chip
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/chips" target="_blank" aria-label="Chip accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/chip/accessibility" target="_blank" aria-label="Chip accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Circular Gauge
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/circulargauge" target="_blank" aria-label="Circular Gauge accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/circular-gauge/accessibility" target="_blank" aria-label="Circular Gauge accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Color Picker
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/color-picker" target="_blank" aria-label="Color Picker accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/color-picker/accessibility" target="_blank" aria-label="Color Picker accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
ComboBox
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/combobox" target="_blank" aria-label="ComboBox accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/combobox/accessibility" target="_blank" aria-label="ComboBox accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
ContextMenu
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/context-menu" target="_blank" aria-label="ContextMenu accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/context-menu/accessibility" target="_blank" aria-label="ContextMenu accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Dashboard
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/dashboardlayout" target="_blank" aria-label="Dashboard accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/dashboard-layout/accessibility" target="_blank" aria-label="Dashboard accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Grid
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/datagrid" target="_blank" aria-label="Grid accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/datagrid/accessibility" target="_blank" aria-label="Grid accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
DatePicker
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/datepicker" target="_blank" aria-label="DatePicker accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/datepicker/accessibility" target="_blank" aria-label="DatePicker accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
DateRangePicker
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/daterangepicker" target="_blank" aria-label="DateRangePicker accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/daterangepicker/accessibility" target="_blank" aria-label="DateRangePicker accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Datetime Picker
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/datetimepicker" target="_blank" aria-label="Datetime Picker accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/datetime-picker/accessibility" target="_blank" aria-label="Datetime Picker accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Dialog
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/dialog" target="_blank" aria-label="Dialog accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/dialog/accessibility" target="_blank" aria-label="Dialog accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Dropdown Menu
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/dropdown-button" target="_blank" aria-label="Dropdown Menu accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/drop-down-menu/accessibility" target="_blank" aria-label="Dropdown Menu accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
DropDown List
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/dropdownlist" target="_blank" aria-label="DropDown List accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/dropdown-list/accessibility" target="_blank" aria-label="DropDown List accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Dropdown Tree
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/dropdowntree" target="_blank" aria-label="Dropdown Tree accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/dropdown-tree/accessibility" target="_blank" aria-label="Dropdown Tree accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
FileManager
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/filemanager" target="_blank" aria-label="FileManager accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/file-manager/accessibility" target="_blank" aria-label="FileManager accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
File Upload
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/uploader" target="_blank" aria-label="File Upload accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/file-upload/accessibility" target="_blank" aria-label="File Upload accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Floating Action Button
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/fab" target="_blank" aria-label="Floating Action Button accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/floating-action-button/accessibility" target="_blank" aria-label="Floating Action Button accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
HeatMap Chart
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/heatmap" target="_blank" aria-label="HeatMap Chart accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/heatmap-chart/accessibility" target="_blank" aria-label="HeatMap Chart accessibility documentation">Documentation</a>
</td>
</tr>
</tr>
<tr>
<td>
In-place editor
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/inplace-editor" target="_blank" aria-label="In-place editor accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/in-place-editor/accessibility" target="_blank" aria-label="In-place editor accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Image Editor
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/image-editor" target="_blank" aria-label="Image Editor accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/image-editor/accessibility" target="_blank" aria-label="Image Editor accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Input Mask
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/maskedtextbox" target="_blank" aria-label="Input Mask accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/input-mask/accessibility" target="_blank" aria-label="Input Mask accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Kanban
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/kanban" target="_blank" aria-label="Kanban accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/kanban/accessibility" target="_blank" aria-label="Kanban accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Linear Gauge
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/lineargauge" target="_blank" aria-label="Linear Gauge accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/linear-gauge/accessibility" target="_blank" aria-label="Linear Gauge accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
ListBox
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/listbox" target="_blank" aria-label="ListBox accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/listbox/accessibility" target="_blank" aria-label="ListBox accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
ListView
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/listview" target="_blank" aria-label="ListView accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/listview/accessibility" target="_blank" aria-label="ListView accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Maps
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/maps" target="_blank" aria-label="Maps accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/maps/accessibility" target="_blank" aria-label="Maps accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Mention
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/mention" target="_blank" aria-label="Mention accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/mention/accessibility" target="_blank" aria-label="Mention accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Menu Bar
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/menu" target="_blank" aria-label="Menu Bar accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/menu-bar/accessibility" target="_blank" aria-label="Menu Bar accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Message
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/message" target="_blank" aria-label="Message accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/message/accessibility" target="_blank" aria-label="Message accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
MultiColumn ComboBox
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
---
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/multicolumn-combobox/accessibility" target="_blank" aria-label="MultiColumn ComboBox accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
MultiSelect Dropdown
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/multiselect" target="_blank" aria-label="MultiSelect Dropdown accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/multiselect-dropdown/accessibility" target="_blank" aria-label="MultiSelect Dropdown accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Numeric TextBox
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/numerictextbox" target="_blank" aria-label="Numeric TextBox accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/numeric-textbox/accessibility" target="_blank" aria-label="Numeric TextBox accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Pager
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/pager" target="_blank" aria-label="Pager accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/pager/accessibility" target="_blank" aria-label="Pager accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
OTP Input
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Supported">
</td>
<td>
---
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/otp-input/accessibility" target="_blank" aria-label="OTP Input accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Pivot Table
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/pivot-table" target="_blank" aria-label="Pivot Table accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/pivot-table/accessibility" target="_blank" aria-label="Pivot Table accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
ProgressBar
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/progress-bar" target="_blank" aria-label="ProgressBar accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/progress-bar/accessibility" target="_blank" aria-label="ProgressBar accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
ProgressButton
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/progress-button" target="_blank" aria-label="ProgressButton accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/progress-button/accessibility" target="_blank" aria-label="ProgressButton accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Query Builder
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/querybuilder" target="_blank" aria-label="Query Builder accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/query-builder/accessibility" target="_blank" aria-label="Query Builder accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
RadioButton
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/radio-button" target="_blank" aria-label="RadioButton accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/radio-button/accessibility" target="_blank" aria-label="RadioButton accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Range Selector
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/range-selector" target="_blank" aria-label="Range Selector accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/range-selector/accessibility" target="_blank" aria-label="Range Selector accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Range Slider
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/slider" target="_blank" aria-label="Range Slider accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/range-slider/accessibility" target="_blank" aria-label="Range Slider accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Rating
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/rating" target="_blank" aria-label="Rating accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/rating/accessibility" target="_blank" aria-label="Rating accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Ribbon
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Intermediate">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
---
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/ribbon/accessibility" target="_blank" aria-label="Ribbon accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Scheduler
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/schedule" target="_blank" aria-label="Scheduler accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/scheduler/accessibility" target="_blank" aria-label="Scheduler accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Sidebar
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/sidebar" target="_blank" aria-label="Sidebar accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/sidebar/accessibility" target="_blank" aria-label="Sidebar accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Signature
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/signature" target="_blank" aria-label="Signature accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/signature/accessibility" target="_blank" aria-label="Signature accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Skeleton
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/skeleton" target="_blank" aria-label="Skeleton accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/skeleton/accessibility" target="_blank" aria-label="Skeleton accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Smith Chart
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/smith-chart" target="_blank" aria-label="Smith Chart accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/smith-chart/accessibility" target="_blank" aria-label="Smith Chart accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Sparkline
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/sparkline" target="_blank" aria-label="Sparkline accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/sparkline/accessibility" target="_blank" aria-label="Sparkline accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Speech To Text
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/full.png" alt="Yes">
</td>
<td>
---
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/speech-to-text/accessibility" target="_blank" aria-label="Speech To Text accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
SpeedDial
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/speeddial" target="_blank" aria-label="SpeedDial accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/speeddial/accessibility" target="_blank" aria-label="SpeedDial accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
SplitButton
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/split-button" target="_blank" aria-label="SplitButton accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/split-button/accessibility" target="_blank" aria-label="SplitButton accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Splitter
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/splitter" target="_blank" aria-label="Splitter accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/splitter/accessibility" target="_blank" aria-label="Splitter accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Stepper
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/stepper" target="_blank" aria-label="Stepper accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/stepper/accessibility" target="_blank" aria-label="Stepper accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Stock Chart
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/stock-chart" target="_blank" aria-label="Stock Chart accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/stock-chart/accessibility" target="_blank" aria-label="Stock Chart accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Tabs
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/tab" target="_blank" aria-label="Tabs accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/tabs/accessibility" target="_blank" aria-label="Tabs accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
TextBox
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/textbox" target="_blank" aria-label="TextBox accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/textbox/accessibility" target="_blank" aria-label="TextBox accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Timeline
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/timeline" target="_blank" aria-label="Timeline accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/timeline/accessibility" target="_blank" aria-label="Timeline accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
TimePicker
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/timepicker" target="_blank" aria-label="TimePicker accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/timepicker/accessibility" target="_blank" aria-label="TimePicker accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Toast
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/toast" target="_blank" aria-label="Toast accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/toast/accessibility" target="_blank" aria-label="Toast accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Toggle Switch Button
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/switch" target="_blank" aria-label="Toggle Switch Button accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/toggle-switch-button/accessibility" target="_blank" aria-label="Toggle Switch Button accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Toolbar
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/toolbar" target="_blank" aria-label="Toolbar accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/toolbar/accessibility" target="_blank" aria-label="Toolbar accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
Tooltip
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/tooltip" target="_blank" aria-label="Tooltip accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/tooltip/accessibility" target="_blank" aria-label="Tooltip accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
TreeGrid
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/treegrid" target="_blank" aria-label="TreeGrid accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/treegrid/accessibility" target="_blank" aria-label="TreeGrid accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
TreeMap
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
N/A
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/treemap" target="_blank" aria-label="TreeMap accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/treemap/accessibility" target="_blank" aria-label="TreeMap accessibility documentation">Documentation</a>
</td>
</tr>
<tr>
<td>
TreeView
</td>
<td>
AA
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes">
</td>
<td>
<a href="https://blazor.syncfusion.com/accessibility/treeview" target="_blank" aria-label="TreeView accessibility demo">Demo</a>
</td>
<td>
<a href="https://blazor.syncfusion.com/documentation/treeview/accessibility" target="_blank" aria-label="TreeView accessibility documentation">Documentation</a>
</td>
</tr>
</table>

<style>
    .post .post-content img {
        display: inline-block;
        margin: 0.5em 0;
    }
</style>
<div><img src="https://cdn.syncfusion.com/content/images/landing-page/yes.png" alt="Yes"> - All features of the component meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/documentation/partial.png" alt="Partial"> - Some features of the component do not meet the requirement.</div>

<div><img src="https://cdn.syncfusion.com/content/images/landing-page/no.png" alt="No"> - The component does not meet the requirement.</div>

