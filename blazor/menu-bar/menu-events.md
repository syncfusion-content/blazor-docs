---
layout: post
title: Events in Blazor Menu Bar | Syncfusion
description: Handle Blazor Menu Bar events such as Created, OnItemRender, and OnOpen to respond to menu interactions.
platform: Blazor
control: Menu Bar 
documentation: ug
---

# Events in Blazor Menu Bar

The Blazor Menu Bar component raises events in response to user interactions. Wire them using the [`MenuEvents`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html) child component inside [`SfMenu`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.SfMenu-1.html). When using the `MenuEvents` tag, the `TValue` parameter must be supplied, and it must match the `TValue` of the parent `SfMenu`.

N> All the events should be provided in a single `MenuEvents` tag.

The following table summarizes each event and when it fires. The `args` parameter passed to each handler is [`MenuEventArgs`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEventArgs-1.html), [`BeforeOpenCloseMenuEventArgs`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.BeforeOpenCloseMenuEventArgs-1.html), or [`OpenCloseMenuEventArgs`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.OpenCloseMenuEventArgs-1.html), depending on the event.

| Event | When it fires |
| --- | --- |
| [Created](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html#Syncfusion_Blazor_Navigations_MenuEvents_1_Created) | After the Blazor Menu Bar has been successfully created. |
| [OnItemRender](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html#Syncfusion_Blazor_Navigations_MenuEvents_1_OnItemRender) | While rendering each menu item (fires for every item, including nested submenu items). |
| [OnOpen](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html#Syncfusion_Blazor_Navigations_MenuEvents_1_OnOpen) | Before the menu item opens. Cancellable: set `args.Cancel = true` to prevent the open. |
| [OnClose](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html#Syncfusion_Blazor_Navigations_MenuEvents_1_OnClose) | Before the submenu closes. Cancellable: set `args.Cancel = true` to prevent the close. |
| [Opened](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html#Syncfusion_Blazor_Navigations_MenuEvents_1_Opened) | After the menu item has opened. |
| [Closed](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html#Syncfusion_Blazor_Navigations_MenuEvents_1_Closed) | After the menu has closed. |
| [ItemSelected](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEvents-1.html#Syncfusion_Blazor_Navigations_MenuEvents_1_ItemSelected) | After a menu item is selected. |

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
    <MenuEvents TValue="MenuItem" Created="Created" OnItemRender="OnItemRender" OnOpen="OnOpen" OnClose="OnClose" Opened="Opened" Closed="Closed" ItemSelected="ItemSelected"></MenuEvents>
</SfMenu>
<div id="preview">@eventName Event Triggered</div>

@code {

    private string eventName = "No";

    private void Created()
    {
        this.eventName = "Created";
    }

    private void OnItemRender(MenuEventArgs<MenuItem> args)
    {
        this.eventName = "OnItemRender";
    }

    private void OnOpen(BeforeOpenCloseMenuEventArgs<MenuItem> args)
    {
        this.eventName = "OnOpen";
    }

    private void OnClose(BeforeOpenCloseMenuEventArgs<MenuItem> args)
    {
        this.eventName = "OnClose";
    }

    private void Opened(OpenCloseMenuEventArgs<MenuItem> args)
    {
        this.eventName = "Opened";
    }

    private void Closed(OpenCloseMenuEventArgs<MenuItem> args)
    {
        this.eventName = "Closed";
    }

    private void ItemSelected(MenuEventArgs<MenuItem> args)
    {
        this.eventName = "ItemSelected";
    }
}

<style>
    #preview {
        float: right;
        padding: 0 350px 0 0;
    }
</style>

```

![Customizing Blazor Menu Bar Items using Event](./images/blazor-menubar-events.webp)

## See also

* [Data source binding and custom menu items](data-source-binding-and-custom-menu-items)
* [Icons](icons)
* [Accessibility](accessibility)
* [Getting Started](getting-started)
