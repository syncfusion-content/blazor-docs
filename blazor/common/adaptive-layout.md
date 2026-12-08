---
layout: post
title: Adaptive Layout in Blazor Components | Syncfusion
description: Learn how Syncfusion Blazor components automatically adapt their layouts across desktop, tablet, and mobile devices to deliver responsive and consistent user experiences.
platform: Blazor
control: Common
documentation: ug
---

# Adaptive layout in Blazor components

Adaptive layout refers to the ability of a component to adjust its structure and interaction behavior based on the available screen size and device. Blazor components use responsive layouts, overflow handling, media queries, and alternate display modes to keep content usable across desktop, tablet, and mobile devices.

An adaptive layout can change the number of visible elements, reorganize component items, replace expanded controls with compact controls, enable scrolling or popup overflow, or switch to a mobile specific presentation. These changes help maintain readability and provide touch friendly interactions without requiring a separate version of the component for each device.

## Responsive and adaptive layout concepts

The following concepts describe common approaches used by Blazor components:

* **Responsive sizing**: The component measures the available width and height and adjusts its layout automatically.
* **Overflow handling**: Items that do not fit in the available space are displayed in a scrollable or popup container.
* **Adaptive UI mode**: The component switches to a layout optimized for smaller screens. This can include simplified navigation and an alternate presentation for editing, filtering, or viewing data.
* **Media queries**: The application detects a screen or container width and changes component settings or layout behavior.
* **Device specific templates**: The application renders a template based on the detected device or screen size.
* **Resizable panes and items**: The component expands or collapses panes and item sizes based on the available space.

Choose the approach that matches the component and application requirements. For example, use overflow modes for navigation components, `EnableAdaptiveUI` for data components that support it, or the `MediaQuery` component to coordinate layout changes across multiple components.

## Component adaptive layout documentation

The following table provides links to component specific adaptive layout documentation.

| Component | Adaptive layout support | Documentation |
|---|---|---|
| AppBar | Adjusts its layout using CSS media queries for different screen sizes. | [AppBar design](https://blazor.syncfusion.com/documentation/appbar/design) |
| Data Form | Provides adaptive layouts for form items and responsive column arrangements. | [Responsive Design](https://blazor.syncfusion.com/documentation/data-form/style-and-appearance#responsive-design) |
| Dashboard Layout | Arranges, resizes, and moves panels responsively as the available layout width changes. | [Dashboard layout responsiveness](https://blazor.syncfusion.com/documentation/dashboard-layout/responsive-adaptive) |
| Grid | Renders an adaptive UI, including mobile-friendly editing and filtering, with `EnableAdaptiveUI`. | [DataGrid adaptive view](https://help.syncfusion.com/grid-sdk/blazor/data-grid/adaptive-layout) |
| ListView | Supports device specific templates and mobile contact layouts. | [Dynamic templates based on device](https://blazor.syncfusion.com/documentation/listview/how-to/dynamic-templates-in-listview-based-on-device) |
| Media Query | Detects breakpoints and updates component properties dynamically. | [Media Query integration](https://blazor.syncfusion.com/documentation/media-query/media-query-integration) |
| Menu Bar | Provides mobile friendly menu behavior and flexible item presentation. | [Menu Bar use-case scenarios](https://blazor.syncfusion.com/documentation/menu-bar/usecase-scenario) |
| Pager | Automatically prioritizes and reorganizes pager elements based on available width. | [Pager responsive layout](https://blazor.syncfusion.com/documentation/pager/responsive-layout) |
| Query Builder | Changes between horizontal and vertical display modes based on desktop or mobile view. | [Change display mode](https://blazor.syncfusion.com/documentation/query-builder/how-to/change-display-mode) |
| Ribbon | Resizes items and adjusts item sizes as the available ribbon width changes. | [Ribbon resizing](https://blazor.syncfusion.com/documentation/ribbon/resizing) |
| Schedule | Supports adaptive UI rendering for mobile and smaller displays. | [Scheduler adaptive view](https://help.syncfusion.com/scheduler-sdk/blazor/schedule/resources#adaptive-ui-in-desktop) |
| Sidebar | Uses the `MediaQuery` property to open or close based on a specified screen resolution. | [Responsive Sidebar](https://blazor.syncfusion.com/documentation/sidebar/auto-close) |
| Splitter | Automatically adjusts adjacent panes while resizing and supports minimum and maximum pane sizes. | [Splitter resizing](https://blazor.syncfusion.com/documentation/splitter/resizing) |
| Tabs | Uses scrollable or popup overflow modes when tab headers exceed the available width. | [Tabs responsive modes](https://blazor.syncfusion.com/documentation/tabs/responsive-modes) |
| Toolbar | Uses scrollable, popup, multi-row, or extended overflow modes. | [Toolbar responsive mode](https://blazor.syncfusion.com/documentation/toolbar/responsive-mode) |
| TreeGrid | Supports adaptive UI rendering for small screens and mobile devices. | [TreeGrid adaptive view](blazor.syncfusion.com/documentation/treegrid/adaptive-layout) |
