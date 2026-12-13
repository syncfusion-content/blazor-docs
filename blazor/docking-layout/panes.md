---
layout: post
title: Panes in Blazor Docking Layout Component | Syncfusion
description: Learn how to define panes, set their content, document and tool panes, size, header template, and permissions in the Syncfusion Blazor Docking Layout component.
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
            <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px">
                <p>Explorer content</p>
            </DockingLayoutPane>
            <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true">
                <p>Editor content</p>
            </DockingLayoutPane>
        </DockingLayoutPanes>
    </SfDockingLayout>
</div>
```
![Blazor Docking Layout with Panes](./images/panes.webp)

Panes are arranged along the `Orientation` of `DockingLayoutPanes`. The default value is `Orientation.Horizontal`, which places panes side by side. Set `Orientation.Vertical` to stack them. To build nested arrangements, use `DockingLayoutSplit` and `DockingLayoutTabGroup`. See [Docking, Tabs, and Drag and Drop](./docking-and-tabs#tab-groups) and [Resizing](./resizing#nested-splits).

## Pane content

Place the content of a pane inside the `DockingLayoutPane` tag, or inside its `ChildContent` tag. Only the content of the active pane of each tab group is rendered.

Use the layout `RenderMode` property to control what happens to the content of inactive tabs:

| `PaneRenderMode` | Behavior |
| --- | --- |
| `Keep` | The content of every pane in a group stays rendered and inactive panes are hidden. Form state is preserved. This is the default value. |
| `Destroy` | The content of an inactive pane is removed and rendered again when its tab is activated. |

The `RenderMode` property of an individual `DockingLayoutPane` overrides the layout setting for that pane. See [State Management](./state-management#pane-render-mode).

### ChildContent and ContentRef

A pane gets its content from `ChildContent`. Content written directly inside the `DockingLayoutPane` tag is the `ChildContent`, so the two panes below are equivalent.

```cshtml
@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="content-dock" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="output" Title="Output" Size="220px">
            <p>Build succeeded.</p>
        </DockingLayoutPane>
        <DockingLayoutPane Id="problems" Title="Problems" Size="auto" IsDocument="true">
            <ChildContent>
                <p>No problems.</p>
            </ChildContent>
        </DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```

`ContentRef` is an optional name for the content of a pane, for example `ContentRef="output"`. `ChildContent` is the markup that is rendered. `ContentRef` is only a name and holds no markup. Keep the name stable between releases of your app.

| Property | Holds | Rendered |
| --- | --- | --- |
| `ChildContent` | The markup of the pane. | Yes |
| `ContentRef` | A name for the content. | No |

N> A saved layout is loaded against the panes that are declared in markup or added with `AddPaneAsync`, and the content of those panes is rendered. A layout that names a pane `Id` that is not declared is rejected and triggers `LoadFailed`. See [State Management](./state-management#load-a-layout).

## Document panes and tool panes

Every pane is either a document pane or a tool pane. The kind decides which panes can share a tab group, and which pane the layout protects in `Classic` mode:

| Kind | How to declare | Typical use |
| --- | --- | --- |
| Document pane | `IsDocument="true"` | The main working content, such as an editor or a report. |
| Tool pane | `IsDocument="false"` (default) | Supporting content around the documents, such as an explorer, an output window, or properties. |

The group of the first document pane is rendered with the ARIA `main` role, and the other groups with the `group` role. In the default `Classic` [layout mode](./docking-and-tabs#layout-modes), the document area is kept in the layout:

* The last document pane cannot be closed, floated, or auto-hidden.
* A document pane can only be tabbed with other document panes, and a tool pane only with other tool panes. The center drop zone is disabled otherwise.

In `Free` mode, these rules do not apply.

```cshtml
@using Syncfusion.Blazor.Layouts


<SfDockingLayout ID="kinds-dock" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="200px"><p>Tool pane</p></DockingLayoutPane>
        <DockingLayoutPane Id="page1" Title="Page 1" Size="auto" IsDocument="true"><p>Document pane</p></DockingLayoutPane>
        <DockingLayoutPane Id="page2" Title="Page 2" IsDocument="true"><p>Document pane</p></DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```

## Header template

Use `HeaderTemplate` to replace the tab header text with your own markup, for example to show an icon, a badge, or formatted text. The `Title` is still used as the accessible name of the tab and in the announcements of screen readers, so set it even when a template is used.

```cshtml
@using Syncfusion.Blazor.Layouts

<SfDockingLayout ID="header-dock" Height="300px">
    <DockingLayoutPanes>
        <DockingLayoutPane Id="explorer" Title="Explorer" Size="220px">
            <HeaderTemplate>
                <span>Explorer <small>(tools)</small></span>
            </HeaderTemplate>
            <ChildContent>
                <p>Explorer content</p>
            </ChildContent>
        </DockingLayoutPane>
        <DockingLayoutPane Id="editor" Title="Editor" Size="auto" IsDocument="true">
            <p>Editor content</p>
        </DockingLayoutPane>
    </DockingLayoutPanes>
</SfDockingLayout>
```
![Blazor Docking Layout with Header Template](./images/template.webp)

## Pane sizing

`Size`, `MinSize`, and `MaxSize` accept `px` and `%` values. They apply along the direction of the split that holds the pane, which is the width for panes placed side by side and the height for stacked panes. The default `Size` is `auto`, which shares the remaining space.

| Property | Description |
| --- | --- |
| `Size` | The initial size along the direction of the split, for example `"250px"`, `"30%"`, or `"auto"`. Any other value that is not `auto` becomes `0px`. |
| `MinSize` | The smallest size that resizing keeps. No minimum by default. |
| `MaxSize` | The largest size that resizing keeps. No maximum by default. |

Fixed sizes can shrink when the container is too small, so that stacked panes stay inside the layout. A pane with `Size="auto"` absorbs changes in the container size. See [Resizing](./resizing).

### Layout width and height

The layout has `Width` and `Height` properties that accept any CSS length. Both default to `100%`. A percentage height needs a parent element that has a height; otherwise the layout collapses. The layout re-measures itself when its container changes size.

## Pane permissions

Each of the following properties of `DockingLayoutPane` turns off one user action for a pane. Use `IsLocked` to block dragging and closing together.

| Property | Default | Description |
| --- | --- | --- |
| `AllowClose` | `true` | When `false`, the tab has no close button and the <kbd>Delete</kbd> key does nothing. |
| `AllowDock` | `true` | When `false`, the pane cannot be dragged to a new place. |
| `AllowFloat` | `true` | When `false`, **Float** is not offered for the pane. |
| `AllowMaximize` | `true` | When `false`, the maximize button does nothing. |
| `AllowAutoHide` | `true` | When `false`, the pin and auto-hide action is not shown. |
| `IsLocked` | `false` | When `true`, the user can neither drag nor close the pane. |


N> These properties restrict user actions only. Methods such as `DockPaneAsync`, `ClosePaneAsync`, and `FloatPaneAsync` still work for these panes. Use the cancelable events to block code-initiated actions as well. See [Events](./events).

## See also

* [Dynamic Panes in Blazor Docking Layout](./dynamic-panes)
* [Docking, Tabs, and Drag and Drop](./docking-and-tabs)
