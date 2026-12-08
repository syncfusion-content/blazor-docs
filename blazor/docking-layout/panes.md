---
layout: post
title: Panes in Blazor Docking Layout Component | Syncfusion
description: Learn how to define panes, set their content, size, header template, and permissions in the Syncfusion Blazor Docking Layout component.
platform: Blazor
control: Docking Layout
documentation: ug
---

# Panes in Blazor Docking Layout

A pane is the basic building block of the Docking Layout. Each pane has a tab header and content area, and can be docked, grouped, floated, auto-hidden, resized, and closed. Panes are declared with the `DockingLayoutPane` component inside `DockingLayoutPanes`.

## Define panes

Every pane needs a unique `Id`. The `Id` is used by the layout methods and appears in every event argument. A duplicate `Id` throws an `InvalidOperationException`.

* `Title` sets the text shown in the tab and the pane header. When it is empty, the `Id` is shown. The text is rendered as plain text.
* `IconCss` sets a CSS class for an icon shown before the title. The icon is hidden from assistive technologies, so the `Title` remains the accessible name.

```cshtml

@using Syncfusion.Blazor.Layouts

<div style="height:360px;">
    <SfDockingLayout ID="panes-dock">
        <DockingLayoutPanes>
            <DockingLayoutPane Id="explorer" Title="Explorer" IconCss="e-icons e-folder" Size="220px">
                <p>Explorer content</p>
            </DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true">
                <p>Editor content</p>
            </DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>

```

Panes are arranged along the `Orientation` of `DockingLayoutPanes`. The default value is `Orientation.Horizontal`, which places panes side by side. Set `Orientation.Vertical` to stack them. To build nested arrangements, use `DockingLayoutSplit` and `DockingLayoutTabGroup`. See [Docking, Tabs, and Drag and Drop](./docking-and-tabs#tab-groups) and [Resizing](./resizing#nested-splits).

## Pane content

Place the content of a pane inside the `DockingLayoutPane` tag, or inside its `ChildContent` tag. Only the content of the active pane of each tab group is rendered.

Use the layout `RenderMode` property to control what happens to the content of inactive tabs:

| `PaneRenderMode` | Behavior |
| --- | --- |
| `Keep` | The content of every pane in a group stays rendered and inactive panes are hidden. Form state is preserved. This is the default value. |
| `Destroy` | The content of an inactive pane is removed and rendered again when its tab is activated. |

The `RenderMode` property of an individual `DockingLayoutPane` overrides the layout setting for that pane.

## Document panes

Set `IsDocument="true"` to mark a pane as a document pane, such as an editor. The group of the first document pane is rendered with the ARIA `main` role. In the default `Classic` [layout mode](./docking-and-tabs#layout-modes), the document area is kept in the layout and the last document pane cannot be closed or floated.

## Header template

Use `HeaderTemplate` to replace the tab header text with your own markup.

```cshtml

<DockingLayoutPane Id="explorer" Title="Explorer" Size="220px">
    <HeaderTemplate>
        <span>Explorer <small>(tools)</small></span>
    </HeaderTemplate>
    <ChildContent>
        <p>Explorer content</p>
    </ChildContent>
</DockingLayoutPane>

```

## Pane sizing

`Size`, `MinSize`, and `MaxSize` accept `px` and `%` values. The default `Size` is `auto`, which shares the remaining space.

| Property | Description |
| --- | --- |
| `Size` | The initial size along the direction of the split, for example `"250px"`, `"30%"`, or `"auto"`. Any other value that is not `auto` becomes `0px`. |
| `MinSize` | The smallest size that resizing keeps. No minimum by default. |
| `MaxSize` | The largest size that resizing keeps. No maximum by default. |

Fixed sizes can shrink when the container is too small, so that stacked panes stay inside the layout. A pane with `Size="auto"` absorbs changes in the container size. See [Resizing](./resizing).

### Layout width and height

The layout has `Width` and `Height` properties that accept any CSS length. Both default to `100%`. A percentage height needs a parent element that has a height; otherwise the layout collapses. The layout re-measures itself when its container changes size.

## Pane permissions

The following properties of `DockingLayoutPane` control what a user can do with a pane.

| Property | Default | Description |
| --- | --- | --- |
| `AllowClose` | `true` | When `false`, the tab has no close button and the <kbd>Delete</kbd> key does nothing. |
| `AllowDock` | `true` | When `false`, the pane cannot be dragged to a new place. |
| `AllowFloat` | `true` | When `false`, **Float** is not offered for the pane. |
| `AllowMaximize` | `true` | When `false`, the maximize button does nothing. |
| `AllowAutoHide` | `true` | When `false`, the pin and auto-hide action is not shown. |
| `IsLocked` | `false` | When `true`, the user can neither drag nor close the pane. |
| `AllowedDropTargets` | `null` | The IDs of the panes or groups where this pane can be dropped. |

N> These properties restrict user actions only. Methods such as `DockPaneAsync`, `ClosePaneAsync`, and `FloatPaneAsync` still work for these panes. Use the cancelable events to block code-initiated actions as well. See [Events](./events).

## See also

* [Dynamic Panes in Blazor Docking Layout](./dynamic-panes)
* [Docking, Tabs, and Drag and Drop](./docking-and-tabs)
