---
layout: post
title: Animation in Blazor Menu Bar | Syncfusion
description: Configure animation effects and duration for opening Blazor Menu Bar submenus using MenuAnimationSettings.
platform: Blazor
control: Menu Bar
documentation: ug
---

# Animation in Blazor Menu Bar

To change the open/close animation of the Blazor Menu Bar component, the [`MenuAnimationSettings`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuAnimationSettings.html) child tag of [`SfMenu`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.SfMenu-1.html) is used to initialize the animation properties. [`Duration`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuAnimationSettings.html#Syncfusion_Blazor_Navigations_MenuAnimationSettings_Duration) is specified in milliseconds, and `Effect` accepts any value from the [`MenuEffect`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuEffect.html) enum. The same `Duration` and `Effect` apply to both the opening and closing transitions of the submenu. The [`MenuItem`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuItem.html) and [`MenuItems`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.MenuItems.html) child tags define the menu structure that is animated.

The supported effects are:

| Effect | Functionality |
| ------------ | ----------------------- |
| None | Transforms the submenu without any animation. |
| SlideDown | Transforms the submenu with a slide-down effect. |
| ZoomIn | Transforms the submenu with a zoom-in effect. |
| FadeIn | Transforms the submenu with a fade-in effect. |

When `MenuAnimationSettings` is not specified, the Menu Bar uses the default values of `MenuAnimationSettings`: `Effect` is `SlideDown`, `Duration` is `400` ms, and `Easing` is `ease`. Use `MenuAnimationSettings` to override these defaults.

The following example shows how to configure a `SlideDown` animation with a duration of 800 ms for the Menu Bar's submenu popup.

```cshtml
@using Syncfusion.Blazor.Navigations

<SfMenu TValue="MenuItem">
    <MenuAnimationSettings Effect="MenuEffect.SlideDown" Duration="800"></MenuAnimationSettings>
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

```

![Blazor Menu Bar with SlideDown animation](./images/blazor-menubar-animation.webp)

The following example shows how to configure a `ZoomIn` animation with a duration of 600 ms for the Menu Bar's submenu popup.

```cshtml
@using Syncfusion.Blazor.Navigations

<SfMenu TValue="MenuItem">
    <MenuAnimationSettings Effect="MenuEffect.ZoomIn" Duration="600"></MenuAnimationSettings>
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
    </MenuItems>
</SfMenu>

```

To disable animation for users who prefer reduced motion, set `Effect="@MenuEffect.None"`.

```cshtml
@using Syncfusion.Blazor.Navigations

<SfMenu TValue="MenuItem">
    <MenuAnimationSettings Effect="@MenuEffect.None"></MenuAnimationSettings>
    <MenuItems>
        <MenuItem Text="File">
            <MenuItems>
                <MenuItem Text="Open"></MenuItem>
                <MenuItem Text="Save"></MenuItem>
                <MenuItem Text="Exit"></MenuItem>
            </MenuItems>
        </MenuItem>
    </MenuItems>
</SfMenu>

```

## See also

* [Style and Appearance](style-and-appearance)
* [Getting Started with Blazor Menu Bar](getting-started)
* [Menu Bar Use Case Scenarios](usecase-scenario)