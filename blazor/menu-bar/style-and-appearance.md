---
layout: post
title: Style and Appearance in Blazor Menu Bar | Syncfusion
description: Customize Blazor Menu Bar appearance by overriding default CSS classes and using Theme Studio for design today.
platform: Blazor
control: Menu Bar 
documentation: ug
---

# Style and Appearance in Blazor Menu Bar

To modify the Blazor Menu Bar appearance, override the default CSS of the [`SfMenu`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.SfMenu-1.html) component. The table below lists the key CSS classes and their purposes. You can also create a custom theme using the Syncfusion [Theme Studio](https://blazor.syncfusion.com/themestudio/), which lets you generate a downloadable theme that overrides the default Syncfusion styles for the entire app. The menu structure is defined with [`MenuItem`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuItem.html) and [`MenuItems`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuItems.html) tags, as in the example below.

| CSS Class | Purpose of Class |
| ----- | ----- |
| .e-menu-container | To customize the menu wrapper |
| .e-menu-container.e-menu-popup | To customize the menu popup |
| .e-menu-container .e-ul .e-menu-item | To customize the menu items |
| .e-menu-container .e-ul .e-menu-item.e-focused | To customize the menu items on focus |
| .e-menu-container .e-ul .e-menu-item .e-caret | To customize the menu item's caret icon |
| .e-menu-container .e-ul .e-menu-item.e-selected | To customize the selected menu item |

## Customizing the Style and Appearance

Use the following CSS to customize the background color, border radius, font, and padding of the menu container and its items, along with the focus and selected states.

```cshtml

@using Syncfusion.Blazor.Navigations

<SfMenu TValue="MenuItem">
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
                <MenuItem Text="Toolbars"></MenuItem>
                <MenuItem Text="Zoom"></MenuItem>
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
        <MenuItem Text="Go"></MenuItem>
        <MenuItem Text="Help"></MenuItem>
    </MenuItems>
</SfMenu>

<style>
    .e-menu-container {
        background-color: #bad9ff;
        border: 1px solid #5a8fd6;
        border-radius: 8px;
        font-family: Georgia, serif;
        font-size: 15px;
    }

    .e-menu-container .e-menu .e-menu-item.e-selected {
        background-color: #8ec6fe;
    }

    .e-menu-container .e-ul .e-menu-item.e-focused {
        background-color: #b3d9ff;
    }

    .e-menu-container .e-ul .e-menu-item {
        padding: 0 16px;
        font-weight: 600;
    }
</style>

```

![Blazor Menu Bar with Style and Appearance](./images/blazor-menubar-style-and-appearance.webp)

## See also

* [Blazor Menu Bar with Rounded Corner](how-to/menu-with-rounded-corner)
* [Animation in Blazor Menu Bar Component](animation)