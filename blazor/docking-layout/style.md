---
layout: post
title: Style and Appearance in Blazor Docking Layout | Syncfusion
description: Customize the Blazor Docking Layout panes, tabs, separators, and flyouts using CssClass, HtmlAttributes, and CSS class overrides.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Style and Appearance in Blazor Docking Layout

The following content provides the CSS structure that can be used to modify the appearance of the Docking Layout based on your preference.

## Add a custom class

Use the `CssClass` property to add one or more space-separated class names to the root element. The classes are added after the built-in classes, so a custom rule can override the default styling.

```cshtml

@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="styled-dock" CssClass="custom-dock" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" Size="200px"><p>A</p></DockingLayoutPane>
        <DockingLayoutPane Id="b" Title="B" Size="auto" IsDocument="true"><p>B</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

<style>
    .custom-dock .e-dock-tab.e-active {
        border-bottom: 2px solid red;
    }
</style>

```

## Add HTML attributes

Any attribute that does not match a parameter, such as `data-test` or `title`, is added to the root element.

```cshtml

<SfDockingLayout ID="attr-dock" data-test="main-dock" title="Workspace" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="a" Title="A" IsDocument="true"><p>A</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>

```

## CSS class reference

| Class | Element |
| --- | --- |
| `.e-docking-layout` | The root element of the layout. |
| `.e-dock-split` | A split that holds panes or groups. |
| `.e-dock-separator` | A splitter bar between panes. |
| `.e-dock-group` | A tab group. |
| `.e-dock-tabstrip` | The tab strip of a group. |
| `.e-dock-tab` | A pane tab. The active tab also has `.e-active`. |
| `.e-dock-title` | The title text of a tab or header. |
| `.e-dock-icon` | The icon shown before the title. |
| `.e-dock-close` | The close button. |
| `.e-dock-pin` | The pin and auto-hide button. |
| `.e-dock-panel` | The content area of a pane. |
| `.e-dock-float` | A floating panel. Its parts are `.e-dock-float-header` and `.e-dock-float-body`. |
| `.e-dock-rail` | The rail that holds auto-hidden pane tabs. Each tab is `.e-dock-rail-tab`. |
| `.e-dock-flyout` | The flyout of an auto-hidden pane. Its parts are `.e-dock-flyout-header` and `.e-dock-flyout-body`. |

## Right-to-left

The layout follows the `EnableRtl` option of the Syncfusion Blazor service. When it is enabled, the root element gets `dir="rtl"` and the `e-rtl` class, and the splitter drag direction, tab arrow-key navigation, and tab drop indicator follow the reading direction. Enable it when registering the service:

```csharp

builder.Services.AddSyncfusionBlazor(options => { options.EnableRtl = true; });

```

## See also

* [Themes in Syncfusion Blazor components](https://blazor.syncfusion.com/documentation/appearance/themes)
* [Accessibility in Blazor Docking Layout](./accessibility)
