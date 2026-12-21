---
layout: post
title: How to enable right-to-left (RTL) in Blazor Menu Bar | Syncfusion
description: Enable right-to-left layout for Blazor Menu Bar by setting the EnableRtl property to true for RTL language support.
platform: Blazor
control: Menu Bar 
documentation: ug
---

# How to enable right-to-left (RTL) in Blazor Menu Bar

The Blazor Menu Bar component supports right-to-left (RTL) layout direction for languages such as Arabic and Hebrew. Enable RTL by setting [`EnableRtl='true'`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.SfMenu-1.html#Syncfusion_Blazor_Navigations_SfMenu_1_EnableRtl) on the `SfMenu` component. When enabled, the Blazor Menu bar reverses its layout: items align to the right, submenus open toward the left, and any built-in icons are mirrored.

The following example illustrates how to enable right-to-left support in the Blazor Menu Bar component.

```cshtml
@using Syncfusion.Blazor.Navigations

<SfMenu TValue="MenuItem" EnableRtl="true">
    <MenuItems>
        <MenuItem Text="File">
            <MenuItems>
                <MenuItem Text="Open"></MenuItem>
                <MenuItem Text="Save"></MenuItem>
                <MenuItem Text="Exit"></MenuItem>
            </MenuItems>
        </MenuItem>
        <MenuItem Text="Edit">
            <MenuItems>
                <MenuItem Text="Cut"></MenuItem>
                <MenuItem Text="Copy"></MenuItem>
                <MenuItem Text="Paste"></MenuItem>
            </MenuItems>
        </MenuItem>
        <MenuItem Text="View">
            <MenuItems>
                <MenuItem Text="Toolbar"></MenuItem>
                <MenuItem Text="Sidebar"></MenuItem>
                <MenuItem Text="Full Screen"></MenuItem>
            </MenuItems>
        </MenuItem>
        <MenuItem Text="Tools">
            <MenuItems>
                <MenuItem Text="Spelling & Grammar"></MenuItem>
                <MenuItem Text="Customize"></MenuItem>
                <MenuItem Text="Options"></MenuItem>
            </MenuItems>
        </MenuItem>
    </MenuItems>
</SfMenu>

```

![Blazor Menu Bar with RTL (Right-to-Left) layout enabled](./../images/blazor-menubar-right-to-left.webp)

*The menu items are right-aligned and submenus open to the left when RTL is enabled.*

## See also

* [Getting Started with Blazor Menu Bar](https://blazor.syncfusion.com/documentation/menu-bar/getting-started)
* [Accessibility in Blazor Menu Bar](https://blazor.syncfusion.com/documentation/menu-bar/accessibility)
* [Change orientation in Blazor Menu Bar](https://blazor.syncfusion.com/documentation/menu-bar/how-to/change-orientation)