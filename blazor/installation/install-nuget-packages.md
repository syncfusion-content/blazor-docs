---
layout: post
title: Install Syncfusion Blazor NuGet packages | Syncfusion®
description: Learn how to install Syncfusion Blazor NuGet packages using Visual Studio, Package Manager Console, .NET CLI, Visual Studio Code, and Command Prompt.
platform: Blazor
control: Common
documentation: ug
---

# Install Syncfusion® Blazor NuGet packages

Syncfusion<sup style="font-size:70%">&reg;</sup> provides Blazor components as individual NuGet packages on [NuGet.org](https://www.nuget.org/packages?q=Tag%3A%22Blazor%22+Syncfusion). You can use the Syncfusion Blazor NuGet packages in your Blazor application without installing the Syncfusion installer.

This article explains how to install Syncfusion Blazor NuGet packages using the following methods:

- Package Manager UI (Visual Studio)
- Package Manager Console (Visual Studio)
- .NET CLI
- Visual Studio Code
- Command Prompt

After installing the required package, you can configure Syncfusion services, register your license key, and start building Blazor applications with Syncfusion components.

## Prerequisites

Before you begin, confirm the following:

* [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) (version 8.0 or later)
* [Visual Studio](https://visualstudio.microsoft.com/downloads/) 2022 or later, or [Visual Studio Code](https://code.visualstudio.com/) with the [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) extension
* A Blazor project is created. See [Get started with ASP.NET Core Blazor](https://learn.microsoft.com/en-us/aspnet/core/blazor) for details.
* The `NuGet.org` feed is configured in your environment. See [Microsoft package sources documentation](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio#package-sources) for details.
* A valid Syncfusion license key is available for development. See the [licensing overview](https://help.syncfusion.com/common/essential-studio/licensing/overview) for details.

## Overview

NuGet is a package management system for Visual Studio and the .NET SDK. It makes it easy to add, update, and remove external libraries in your application.

N> Syncfusion recommends using [Individual NuGet packages](https://blazor.syncfusion.com/documentation/nuget-packages). These packages are organized by component and namespace, allowing applications to install only the required components. Individual packages have been available since v18.4.0.30 (Essential Studio 2020 Volume 4).

> The [Syncfusion.Blazor](https://www.nuget.org/packages/Syncfusion.Blazor/) consolidated package contains all Syncfusion Blazor components in a single package. Starting with the Volume 2 2026 release, the overall `Syncfusion.Blazor` package was unlisted from [NuGet.org](https://www.nuget.org/packages?q=Tag%3A%22Blazor%22+Syncfusion) and no longer receives updates or new releases. New applications should use individual component packages instead.

For more information, see [Individual NuGet packages](https://blazor.syncfusion.com/documentation/nuget-packages).

## Installation using Package Manager UI

The NuGet **Package Manager UI** allows you to search, install, uninstall, and update Syncfusion<sup style="font-size:70%">&reg;</sup> Blazor NuGet packages in your applications and solutions.

Follow the steps below to locate and install the Syncfusion Blazor NuGet packages into a Blazor application:

1. Right-click on the Blazor application or solution in **Solution Explorer** and select **Manage NuGet Packages...** from the context menu.

   ![Open Manage NuGet Packages from Solution Explorer](images/managenuget.webp)

   Alternatively, open the NuGet package manager in Visual Studio by selecting **Tools → NuGet Package Manager → Manage NuGet Packages for Solution...**.

2. In the **Manage NuGet Packages** window, go to the **Browse** tab and search for the required Syncfusion package.
   Examples include:

      * [Syncfusion.Blazor.Grid](https://www.nuget.org/packages/Syncfusion.Blazor.Grid)
      * [Syncfusion.Blazor.Charts](https://www.nuget.org/packages/Syncfusion.Blazor.Charts)
      * [Syncfusion.Blazor.Schedule](https://www.nuget.org/packages/Syncfusion.Blazor.Schedule)

   Select the package that matches your component requirements and install it.

   N> By default, the [NuGet.org](https://api.nuget.org/v3/index.json) package source is configured in Visual Studio. If `NuGet.org` is not available, see the [Microsoft package sources documentation](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-visual-studio#package-sources) to configure the `NuGet.org` feed URL.

   ![Search for Syncfusion Blazor packages in the Browse tab](images/nugetsearch.webp)

3. When a Blazor package is selected, the right side panel displays detailed information about that package.

4. By default, the latest version is selected. To install a specific release, select the required version from the available options, select **Install**, and accept the license terms. The package is added to the Blazor application.

   ![Install a Syncfusion Blazor package from the Package Manager UI](images/installnuget.webp)

5. After installation, the required Syncfusion assemblies are available in your application. Build and run the application to start developing with the [Syncfusion Blazor components](https://www.syncfusion.com/blazor-components). See the [Blazor documentation](https://blazor.syncfusion.com/documentation/introduction) for further development assistance.

## Installation using Package Manager Console

The **Package Manager Console** lets you install NuGet packages by typing a command instead of searching for them in the UI. Follow the steps below to install a Syncfusion Blazor component package in a Blazor application.

1. Open the Blazor application in Visual Studio, then go to **Tools → NuGet Package Manager → Package Manager Console**.

   ![Package Manager Console in Visual Studio](images/console.webp)

2. The **Package Manager Console** appears at the bottom of Visual Studio. Enter one of the following NuGet commands to install the Syncfusion Blazor NuGet package.

   **Install the Syncfusion Blazor NuGet package in the default project**

   ```powershell
   Install-Package <PackageName>
   ```

   **For example, install the [Syncfusion.Blazor.Grid](https://www.nuget.org/packages/Syncfusion.Blazor.Grid) package:**

   ```powershell
   Install-Package Syncfusion.Blazor.Grid
   ```

   N> Browse Syncfusion Blazor NuGet packages on [NuGet.org](https://www.nuget.org/packages?q=Tags%3A%22Blazor%22+syncfusion).

   **Install the Syncfusion Blazor NuGet package in a specific project**

   ```powershell
   Install-Package <PackageName> -ProjectName <ProjectName>
   ```

   **For example, install the [Syncfusion.Blazor.Grid](https://www.nuget.org/packages/Syncfusion.Blazor.Grid) package into the `SyncfusionBlazorApp` project:**

   ```powershell
   Install-Package Syncfusion.Blazor.Grid -ProjectName SyncfusionBlazorApp
   ```

3. By default, the package is installed at the latest version. To install a specific Syncfusion Blazor release, specify the `-Version` parameter with the Package Manager Console command.

   ```powershell
   Install-Package Syncfusion.Blazor.Grid -Version {{ site.releaseversion }}
   ```

   ![Package Manager Console output showing installed package](images/consoleinstallationoutput.webp)

4. The Package Manager Console installs the selected Syncfusion Blazor component package and its dependencies. After installation finishes, verify that the output indicates a successful package installation.

5. After installation, the required Syncfusion assemblies are available in your application. Build and run the application to start developing with the [Syncfusion Blazor components](https://www.syncfusion.com/blazor-components). See the [Blazor documentation](https://blazor.syncfusion.com/documentation/introduction) for further development assistance.

## Installation using the .NET CLI

The [.NET CLI](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-dotnet-cli) provides functionality to add, restore, pack, publish, and manage packages without modifying project files. Use [dotnet add package](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-package-add) to add a package reference, and [dotnet restore](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-restore) to install it.

Follow the steps below to install Syncfusion Blazor NuGet packages using the .NET CLI.

1. Open a command prompt and navigate to the directory that contains the Blazor application's `.csproj` file.
2. Run the following command to install the NuGet package.

   ```bash
   dotnet add package <PackageName>
   ```

   **For example, install the [Syncfusion.Blazor.Grid](https://www.nuget.org/packages/Syncfusion.Blazor.Grid) package:**

   ```bash
   dotnet add package Syncfusion.Blazor.Grid
   ```

   N> By default, the command installs the latest version when no version flag is provided. Add the `-v` parameter to specify a version: `dotnet add package Syncfusion.Blazor.Grid -v {{ site.releaseversion }}`.

3. After the installation command completes, check the `.csproj` file to verify that the Syncfusion Blazor package reference has been added to the Blazor application.

   ![Blazor Package Entry](images/packageentry.webp)

4. Run the [dotnet restore](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-restore) command to restore all required packages to the application file.

5. After installation, the required Syncfusion assemblies are available in your application. Build and run the application to start developing with the [Syncfusion Blazor components](https://www.syncfusion.com/blazor-components). See the [Blazor documentation](https://blazor.syncfusion.com/documentation/introduction) for further development assistance.

## Installation using Visual Studio Code

You can install Syncfusion Blazor component NuGet packages while developing in Visual Studio Code by using the integrated terminal.

Follow the steps below to install Syncfusion Blazor NuGet packages using the Visual Studio Code.

1. Open the Blazor project folder in **Visual Studio Code**.

2. Open the integrated terminal by selecting:

   **Terminal > New Terminal**

3. Ensure the terminal is opened in the project directory that contains the `.csproj` file.

4. Install the required Syncfusion Blazor package:

   ```bash
   dotnet add package <PackageName>
   ```

   **Example for the [Syncfusion.Blazor.Grid](https://www.nuget.org/packages/Syncfusion.Blazor.Grid) package:**

   ```bash
   dotnet add package Syncfusion.Blazor.Grid
   ```

   **To install a specific version:**

   ```bash
   dotnet add package Syncfusion.Blazor.Grid --version {{ site.releaseversion }}
   ```

After the dotnet add package command completes successfully, the Syncfusion Blazor package reference is added to the project file.

## Installation using the Command Prompt (CMD)

You can use Windows Command Prompt to install Syncfusion Blazor component NuGet packages without using Visual Studio.

Follow the steps below to install Syncfusion Blazor NuGet packages using the command prompt.

1. Open **Command Prompt**.

2. Navigate to the project folder that contains the `.csproj` file:

   ```cmd
   cd C:\Projects\MyBlazorApp
   ```

3. Install the required Syncfusion Blazor package:

   ```cmd
   dotnet add package <PackageName>
   ```

   **Example for the [Syncfusion.Blazor.Grid](https://www.nuget.org/packages/Syncfusion.Blazor.Grid) package:**

   ```cmd
   dotnet add package Syncfusion.Blazor.Grid
   ```

   To install a specific version:

   ```cmd
   dotnet add package Syncfusion.Blazor.Grid --version {{ site.releaseversion }}
   ```

4. Restore project dependencies:

   ```cmd
   dotnet restore
   ```

5. Build the application:

   ```cmd
   dotnet build
   ```

6. Verify that the package reference has been added to the project file:

   ```cmd
   type MyBlazorApp.csproj
   ```

The selected Syncfusion Blazor component package and its dependencies are installed and ready for development.
