---
layout: post
title: Create a Blazor WebAssembly App with prerendering | Syncfusion®
description: Learn how to create a Blazor Web App with Interactive WebAssembly prerendering using Blazor components.
platform: blazor
control: Common
documentation: ug
---

# Create a Blazor Web App with Interactive WebAssembly Prerendering

This guide explains how to create a Blazor Web App that uses the Interactive WebAssembly render mode. Components are prerendered on the server during the initial request and then become interactive in the browser after the WebAssembly runtime loads.

The Interactive WebAssembly render mode combines the SEO and fast initial page load benefits of server-side prerendering with the client-side execution model of Blazor WebAssembly.

## Prerequisites

* [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet) 10.0 or later
* [Visual Studio](https://visualstudio.microsoft.com/downloads/) 2026 or [Visual Studio Code](https://code.visualstudio.com/) with [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension

## Create a Blazor project

If you already have a Blazor Web App configured with Interactive WebAssembly rendering, you can skip this section and proceed to [Install required packages](#install-the-required-blazor-packages).

Otherwise, create a new Blazor application by following the [Getting started guide](https://blazor.syncfusion.com/documentation/getting-started/blazor-web-app) for a **Blazor Web App (Interactive WebAssembly)**.

Alternatively, create a **Blazor Web App** using Visual Studio Code via [Microsoft Templates](https://learn.microsoft.com/en-us/aspnet/core/blazor/tooling?view=aspnetcore-10.0&pivots=vsc), the [Blazor Extension](https://blazor.syncfusion.com/documentation/visual-studio-code-integration/create-project), or the [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension.

The template creates a `server` project and a `client` project. Components that run in the browser using WebAssembly, such as **Pages/Counter.razor**, are located in the client project, while the server project hosts the application and handles prerendering.

The generated `Components/App.razor` applies `InteractiveWebAssembly` to the app's `HeadOutlet` and `Routes` components. Prerendering is enabled by default, so no additional host page or render-mode configuration is required.

### Install the required Blazor packages

Install the [Syncfusion.Blazor.Grid](https://www.nuget.org/packages/Syncfusion.Blazor.Grid/) and [Syncfusion.Blazor.Themes](https://www.nuget.org/packages/Syncfusion.Blazor.Themes/) NuGet packages. All Syncfusion Blazor packages are available on [nuget.org](https://www.nuget.org/packages?q=syncfusion.blazor). See the [NuGet packages](https://blazor.syncfusion.com/documentation/nuget-packages) topic for details. Install these packages in the .Client project.

{% tabcontents %}

{% tabcontent Visual Studio %}

1. Go to *Tools → NuGet Package Manager → Manage NuGet Packages for Solution*.
2. Search the required NuGet packages (`Syncfusion.Blazor.Grid` and `Syncfusion.Blazor.Themes`) and install them.

Alternatively, you can install the same packages using the Package Manager Console with the following commands.

{% tabs %}
{% highlight razor tabtitle="Package Manager Console" %}

Install-Package Syncfusion.Blazor.Grid -Version {{ site.releaseversion }}
Install-Package Syncfusion.Blazor.Themes -Version {{ site.releaseversion }}

{% endhighlight %}
{% endtabs %}

{% endtabcontent %}

{% tabcontent Visual Studio Code %}

Open the terminal and run the following commands.

{% tabs %}
{% highlight razor tabtitle="Terminal" %}

dotnet add package Syncfusion.Blazor.Grid -v {{ site.releaseversion }}
dotnet add package Syncfusion.Blazor.Themes -v {{ site.releaseversion }}

{% endhighlight %}
{% endtabs %}

{% endtabcontent %}

{% endtabcontents %}

### Add import namespaces

After the packages are installed, open the **~/_Imports.razor** file in the `.Client` project and import the `Syncfusion.Blazor` and `Syncfusion.Blazor.Grids` namespaces.

{% tabs %}
{% highlight razor tabtitle="~/_Imports.razor" %}

@using Syncfusion.Blazor
@using Syncfusion.Blazor.Grids

{% endhighlight %}
{% endtabs %}

### Register the Blazor service

Open the **Program.cs** file in both the server and client projects. Add the following namespace reference `using Syncfusion.Blazor;` at the top and register the Syncfusion Blazor service.

{% tabs %}
{% highlight C# tabtitle="Program.cs" %}

builder.Services.AddSyncfusionBlazor();

{% endhighlight %}
{% endtabs %}

### Add stylesheet and script resources

The theme stylesheet and script can be accessed from NuGet through [Static Web Assets](https://blazor.syncfusion.com/documentation/appearance/themes#static-web-assets). Include the [stylesheet](https://blazor.syncfusion.com/documentation/appearance/themes) at the end of the `<head>` section in the server project's **Components/App.razor**.

{% tabs %}
{% highlight razor tabtitle="App.razor" %}

<link href="_content/Syncfusion.Blazor.Themes/fluent2.css" rel="stylesheet" />

{% endhighlight %}
{% endtabs %}

Include the required [script references](https://blazor.syncfusion.com/documentation/common/adding-script-references) at the end of the `<body>` section in the server project's **App.razor** file to enable DataGrid functionality.

{% tabs %}
{% highlight razor tabtitle="App.razor" %}

<script src="_content/Syncfusion.Blazor.Core/scripts/syncfusion-blazor.min.js" type="text/javascript"></script>

{% endhighlight %}
{% endtabs %}

### Add Blazor DataGrid component

Open the **Pages/Counter.razor** file in the client project and replace the existing content with the following [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid)  component:

{% tabs %}
{% highlight razor tabtitle="Counter.razor" %}

@page "/counter"

@using Syncfusion.Blazor.Grids

<SfGrid DataSource="@Orders" AllowPaging="true" AllowSorting="true"/>

@code {
    
    public List<Order> Orders { get; set; }

    protected override void OnInitialized()
    {
        var customers = new string[] { "James Hopper", "Michael Smith", "Sarah Johnson", "Robert Davis", "Emily Wilson" };
        var cities = new string[] { "New York", "Los Angeles", "Chicago", "Houston", "Phoenix" };
        var baseDate = new DateTime(2025, 1, 1);
        Orders = Enumerable.Range(1, 10).Select(x => new Order()
        {
            OrderID = 1000 + x,
            CustomerName = customers[(x - 1) % customers.Length],
            ShipCity = cities[(x - 1) % cities.Length],
            Freight = Math.Round(10.5 + (x * 7.3), 2),
            OrderDate = baseDate.AddDays(-x),
        }).ToList();
    }

    public class Order {
        public int? OrderID { get; set; }
        public string CustomerName { get; set; }
        public string ShipCity { get; set; }
        public DateTime? OrderDate { get; set; }
        public double? Freight { get; set; }
    }
}

{% endhighlight %}
{% endtabs %}

The **Counter** page uses the Interactive WebAssembly render mode. During the initial request, the page is prerendered on the server and included in the HTML response. After the WebAssembly runtime loads, the component becomes interactive in the browser, enabling Blazor DataGrid features such as paging and sorting.

### Run and verify the app

In the integrated terminal, navigate to the main (server) project folder and run the application:

{% tabs %}
{% highlight bash tabtitle="Terminal" %}

dotnet run

{% endhighlight %}
{% endtabs %}

After the application starts, open the URL displayed in the terminal in a browser. Navigate to the **Counter** page and verify that the DataGrid is displayed correctly. To confirm that prerendering is working, view the page source and verify that the Grid markup is present in the initial HTML response before the WebAssembly runtime loads.

## Resolve service errors during prerendering

An Interactive WebAssembly component is first rendered on the server. A service registered only in the `Client` project's `Program.cs` is not available during this server prerender, so injecting a client-only service can cause a runtime dependency-injection error.

Register a server capable implementation of the service in the server project's `Program.cs`, as well as the client implementation in the `.Client` project's `Program.cs`. For services that cannot run on the server, make the dependency optional during prerendering or disable prerendering for the affected component. See Microsoft's guidance on [client-side services that fail to resolve during prerendering](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/prerender?view=aspnetcore-10.0#client-side-services-fail-to-resolve-during-prerendering) and [disabling prerendering](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/prerender?view=aspnetcore-10.0#disable-prerendering).

## See also

- [ASP.NET Core Blazor render modes](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes?view=aspnetcore-11.0)
- [Tooling for ASP.NET Core Blazor in Visual Studio Code](https://learn.microsoft.com/en-us/aspnet/core/blazor/tooling?view=aspnetcore-11.0&pivots=vsc)
- [.NET and .NET Core support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [Prerender on ASP.NET Core Razor components](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/integration)
- [Stateful reconnection after prerendering](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/lifecycle#stateful-reconnection-after-prerendering)
