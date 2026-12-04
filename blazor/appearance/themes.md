---
layout: post
title: Apply and Customize Blazor Themes | Syncfusion®
description: Learn how to use Blazor themes via static web assets, CDN, LibMan, or NPM, optimize with lite CSS, and explore theme customization options.
platform: Blazor
component: Appearance
documentation: ug
---

# Apply and Customize Blazor Themes

The following themes are available in the [Blazor components](https://www.syncfusion.com/blazor-components) library.

## Latest themes (Recommended)

| Theme family | Variants | Style sheet names |
|---|---|---|
| Tailwind 3.4 | Light,<br>Dark | `tailwind3.css`,<br>`tailwind3-dark.css` |
| Bootstrap 5.3 | Light,<br>Dark | `bootstrap5.3.css`,<br>`bootstrap5.3-dark.css` |
| Fluent 2 | Light,<br>Dark | `fluent2.css`,<br>`fluent2-dark.css` |
| Material 3 | Light,<br>Dark | `material3.css`,<br>`material3-dark.css` |

## Legacy themes

| Theme family | Variants | Style sheet names |
|---|---|---|
| Bootstrap 5 | Light,<br>Dark | `bootstrap5.css`,<br>`bootstrap5-dark.css` |
| Bootstrap 4 | Light | `bootstrap4.css` |
| Bootstrap 3 | Light,<br>Dark | `bootstrap.css`,<br>`bootstrap-dark.css` |
| Google’s Material | Light,<br>Dark | `material.css`,<br>`material-dark.css` |
| Tailwind CSS | Light,<br>Dark | `tailwind.css`,<br>`tailwind-dark.css` |
| Fluent | Light,<br>Dark | `fluent.css`,<br>`fluent-dark.css` |
| Microsoft Office Fabric | Light,<br>Dark | `fabric.css`,<br>`fabric-dark.css` |

## Accessibility theme

| Theme | Style sheet name | Notes |
|---|---|---|
| High Contrast | `highcontrast.css` | Designed for accessibility-focused experiences |

N> The `Bootstrap 3` theme is based on Bootstrap v3. The `Bootstrap 4` theme is based on Bootstrap v4, specifically v4.3. It is compatible with Bootstrap v4.6 applications, as there are no significant differences between v4.3 and v4.6 that affect Blazor components.

## Optimized CSS themes

Blazor themes are available in two variants to help optimize application performance.

### Standard theme files

The default theme files (for example, `<theme_name>.css`) include styling for both **normal** and **bigger** size modes. This provides full UI flexibility but results in a larger file size.

### Lite theme files

The optimized lite theme files (for example, `<theme_name>-lite.css`):

- Include styles only for normal size mode  
- Omit bigger size mode styles  
- Can reduce file size by about 30%, improving load times

### When to use lite themes

Use the lite theme variant when your application does not require bigger size mode. In those cases reference the `-lite.css` file instead of the standard theme file.

The following image compares the [Blazor Button](https://www.syncfusion.com/blazor-components/blazor-button) component in **normal** and **bigger** size modes:

![Blazor Button component shown in normal size mode and bigger size mode side by side](./images/bigger-theme-button.webp)

The following table maps theme display names to their corresponding standard and optimized (lite) CSS filenames:

| Theme (display) | Standard filename | Lite filename |
| --- | --- | --- |
| Fluent 2 | `fluent2.css` | `fluent2-lite.css` |
| Fluent 2 Dark | `fluent2-dark.css` | `fluent2-dark-lite.css` |
| Material 3 | `material3.css` | `material3-lite.css` |
| Material 3 Dark | `material3-dark.css` | `material3-dark-lite.css` |
| Bootstrap 5.3 | `bootstrap5.3.css` | `bootstrap5.3-lite.css` |
| Bootstrap 5.3 Dark | `bootstrap5.3-dark.css` | `bootstrap5.3-dark-lite.css` |
| Bootstrap 5 | `bootstrap5.css` | `bootstrap5-lite.css` |
| Bootstrap 5 Dark | `bootstrap5-dark.css` | `bootstrap5-dark-lite.css` |
| Bootstrap 4 | `bootstrap4.css` | `bootstrap4-lite.css` |
| Bootstrap | `bootstrap.css` | `bootstrap-lite.css` |
| Bootstrap Dark | `bootstrap-dark.css` | `bootstrap-dark-lite.css` |
| Google’s Material | `material.css` | `material-lite.css` |
| Google’s Material Dark | `material-dark.css` | `material-dark-lite.css` |
| Tailwind | `tailwind.css` | `tailwind-lite.css` |
| Tailwind Dark | `tailwind-dark.css` | `tailwind-dark-lite.css` |
| Fluent | `fluent.css` | `fluent-lite.css` |
| Fluent Dark | `fluent-dark.css` | `fluent-dark-lite.css` |
| Microsoft Office Fabric | `fabric.css` | `fabric-lite.css` |
| Microsoft Office Fabric Dark | `fabric-dark.css` | `fabric-dark-lite.css` |
| High Contrast | `highcontrast.css` | `highcontrast-lite.css` |

## Theme reference methods in a Blazor application

You can reference Blazor themes using the following approaches:

1. [Static web assets](#static-web-assets) - Reference CSS from local package assets.
2. [CDN](#cdn-reference) - Reference CSS from the Syncfusion CDN.
3. [CRG](https://blazor.syncfusion.com/documentation/common/custom-resource-generator) - Generate resources only for the components used in the application.
4. [Theme Studio](https://blazor.syncfusion.com/documentation/appearance/theme-studio) - Customize and generate themes for the components used in the application.
5. [NPM packages](#npm-package-reference) - Customize existing themes and bundle the styles with your application.

If you need to customize a theme or bundle it with other styles, use [Static web assets](#static-web-assets) or [NPM packages](#npm-package-reference) instead of a [CDN reference](#cdn-reference).

## Static web assets

### Enable static web assets usage

To use Blazor theme files from static web assets, ensure the app serves static files by calling [UseStaticFiles](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.staticfileextensions.usestaticfiles) in `~/Program.cs`.

N> For a **Blazor Web App** using **Server**, **WebAssembly**, or **Auto** interactive render modes, ensure that `UseStaticFiles()` is configured in the **server project**. For a **standalone Blazor WebAssembly app**, no server-side middleware configuration is required.

### Reference the theme stylesheet from static web assets

Blazor themes are provided as static web assets in the [Syncfusion.Blazor.Themes](https://www.nuget.org/packages/Syncfusion.Blazor.Themes/) and [Syncfusion.Blazor](https://www.nuget.org/packages/Syncfusion.Blazor/) NuGet Packages.

* For **Blazor Web App** projects using **Server, WebAssembly, or Auto** interactive render modes, add the stylesheet to the `<head>` section of **`~/Components/App.razor`**.

* For a **Blazor WebAssembly standalone app**, add the stylesheet to the `<head>` section of **`~/wwwroot/index.html`**.

When using individual NuGet packages in your application, install the [Syncfusion.Blazor.Themes](https://www.nuget.org/packages/Syncfusion.Blazor.Themes/) NuGet package and reference the theme stylesheet as shown below:

```html
<head>
    <link href="_content/Syncfusion.Blazor.Themes/fluent2.css" rel="stylesheet" />
</head>
```

To use the optimized (lite) variant that excludes bigger-size mode styles, reference the `-lite` file:

```html
<head>
    <link href="_content/Syncfusion.Blazor.Themes/fluent2-lite.css" rel="stylesheet" />
</head>
```

When using [Syncfusion.Blazor](https://www.nuget.org/packages/Syncfusion.Blazor/) package, reference it from the styles path:

```html
<head>
    <link href="_content/Syncfusion.Blazor/styles/fluent2.css" rel="stylesheet" />
</head>
```

To reference the optimized (lite) CSS files from the [Syncfusion.Blazor](https://www.nuget.org/packages/Syncfusion.Blazor/) NuGet package, use the following:

```html
<head>
    <link href="_content/Syncfusion.Blazor/styles/fluent2-lite.css" rel="stylesheet" />
</head>
```

### Prevent stale cached themes using asset fingerprinting

Browsers can continue to use a cached Blazor theme stylesheet after the Blazor packages are upgraded. To load the latest theme after an upgrade, call `MapStaticAssets()` in the **~/Program.cs** file and reference the theme stylesheet using `@Assets[]` in the **~/Components/App.razor** file. The generated URL includes a fingerprint that changes whenever the file content changes, so browsers automatically request the updated stylesheet.

```html
<head>
    <link href="@Assets["_content/Syncfusion.Blazor.Themes/fluent2.css"]" rel="stylesheet" />
</head>
```

Blazor theme files are self-contained and do not depend on external fonts or images referenced through relative URLs for normal rendering. Serving them through fingerprinted URLs therefore does not affect theme rendering.

For the complete configuration, including script references and alternative cache-busting approaches, refer to [Prevent stale cached assets using asset fingerprinting](../common/adding-script-references#prevent-stale-cached-assets-using-asset-fingerprinting).

## CDN reference

Instead of using a local resource on your server, you can reference the theme style sheets from a cloud CDN. CDN stands for **[Content Delivery Network](https://learn.microsoft.com/en-us/microsoft-365/enterprise/content-delivery-networks?view=o365-worldwide)**. It is a network of servers distributed across different locations. CDNs are commonly used to deliver downloadable content such as software, images, videos, and streaming media.

Blazor Themes are available through the CDN. Ensure that the version in the URL matches the version of the Blazor package you are using.

```html
<head>
    <link href="https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fluent2.css" rel="stylesheet" />
</head>
```

To reference an optimized CSS file, use the following syntax:

```html
<head>
    <link href="https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/<theme_name>-lite.css" rel="stylesheet" />
</head>
```

<table style="width:100%">
<tr>
<th style="width:30%">Theme Name</th>
<th style="width:70%">CDN Reference</th>
</tr>
<tr>
<td>Tailwind 3.4</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/tailwind3.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Tailwind 3.4 Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/tailwind3-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 5.3</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap5.3.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 5.3 Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap5.3-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Fluent 2</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fluent2.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Fluent 2 Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fluent2-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Material 3</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material3.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Material 3 Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material3-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Material 3 Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material3-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Material 3 Dark Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material3-dark-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 5</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap5.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 5 Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap5-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 5 Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap5-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 5 Dark Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap5-dark-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 4</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap4.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 4 Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap4-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 3</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 3 Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 3 Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Bootstrap 3 Dark Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/bootstrap-dark-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Google's Material</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Google's Material Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Google’s Material Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Google’s Material Dark Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/material-dark-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Tailwind CSS</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/tailwind.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Tailwind CSS Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/tailwind-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Tailwind CSS Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/tailwind-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Tailwind CSS Dark Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/tailwind-dark-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Fluent</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fluent.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Fluent Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fluent-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Fluent Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fluent-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Fluent Dark Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fluent-dark-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Microsoft Office Fabric</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fabric.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Microsoft Office Fabric Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fabric-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Microsoft Office Fabric Dark</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fabric-dark.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>Microsoft Office Fabric Dark Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/fabric-dark-lite.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>High Contrast</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/highcontrast.css
{% endhighlight %}

</td>
</tr>
<tr>
<td>High Contrast Lite</td>
<td>

{% highlight cshtml %}
https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/highcontrast-lite.css
{% endhighlight %}

</td>
</tr>
</table>

## LibMan

Library Manager ([LibMan](https://learn.microsoft.com/en-us/aspnet/core/client-side/libman/libman-vs?view=aspnetcore-10.0)) is a client-side library acquisition tool that downloads popular libraries and frameworks from a file system or a CDN.

LibMan offers the following advantages:

1. Only the library files you need are downloaded.

2. Additional tooling, such as [Node.js](https://nodejs.org/en/download), [npm](https://www.npmjs.com/), and [WebPack](https://webpack.js.org/), isn't necessary to acquire a subset of files in a library.

3. Files can be placed in a specific location without resorting to build tasks or manual file copying.

### Client-side library dialog

1. Right-click the project folder where the files should be added and select **Add → Client-Side Library**. The Add Client-Side Library dialog appears, as shown below.

![Add Client-Side Library dialog in Visual Studio](images/theme-client-side.webp)

2. Select **unpkg** from the provider dropdown to retrieve the Syncfusion theme asset (@syncfusion/blazor-themes).

![Select unpkg provider](images/client-library-unpkg.webp)

3. You can refer the combined component styles by using `@syncfusion/blazor-themes@{{ site.ej2version }}` in the library textbox.

![Library text box populated with blazor-themes](images/library-unpkg.webp)

4. For example, select **Choose specific files** and choose the Fluent 2 theme (SCSS-Themes/fluent2.scss) in the dialog, and click Install.

![Files selection dialog showing Fluent 2 SCSS files](images/library-unpkg-theme.webp)

5. By using the target location textbox, you can specify the location of where files will be stored in the application.

For example, the default location `wwwroot/lib/syncfusion/blazor-themes/` has been modified to `wwwroot/themes/syncfusion/blazor-themes/`.

![Target Location field set to wwwroot/themes/syncfusion/blazor-themes/](images/client-side-target-unpkg.webp)

6. Click **Install** button then `libman.json` file is added to the root application with the following content.

{% tabs %}
{% highlight json tabtitle="libman.json" %}

{
  "version": "3.0",
  "defaultProvider": "unpkg",
  "libraries": [
    {
      "library": "@syncfusion/blazor-themes@{{ site.ej2version }}",
      "destination": "wwwroot/themes/syncfusion/blazor-themes/",
      "files": [
        "SCSS-Themes/fluent2.scss"
      ]
    }
  ]
}

{% endhighlight %}
{% endtabs %}

N> If you use individual component styles, install the styles of their dependent components as well. See the [Available NuGet packages](https://blazor.syncfusion.com/documentation/nuget-packages#available-nuget-packages) section for the dependency list.

7. You can add the `SCSS theme` for Blazor applications through LibMan and compile it by using the [Web Compiler 2022+](https://marketplace.visualstudio.com/items?itemName=Failwyn.WebCompiler64) by following steps.

* Open Visual Studio 2022 and click the Extensions in the toolbar.

    ![Visual Studio Extensions menu in the toolbar](images/vs_extension.webp)

* Search the `Web Compiler 2022+` in search box and download the extension.

    ![Web Compiler 2022+ extension in the Visual Studio Manage Extensions dialog](images/web_compiler.webp)

* Right-click the `SCSS` file and click the Web Compiler to compile the file.

![Web Compiler context menu on the fluent2.scss file](images/themes-libman-compile.webp)

* The `compilerconfig.json` file is created by default as shown in the following code snippet.

{% tabs %}
{% highlight json tabtitle="compilerconfig.json" %}

[
  {
    "outputFile": "wwwroot/themes/syncfusion/blazor-themes/SCSS-Themes/fluent2.css",
    "inputFile": "wwwroot/themes/syncfusion/blazor-themes/SCSS-Themes/fluent2.scss"
  }
]

{% endhighlight %}
{% endtabs %}

* The `SCSS` file has been compiled to the `CSS` file. Then, add the compiled CSS file at the end of the `<head>` section in the **App.razor** file.

{% tabs %}
{% highlight c# tabtitle="App.razor" %}

<link href="/themes/syncfusion/blazor-themes/scss-themes/fluent2.css" rel="stylesheet" />

{% endhighlight %}
{% endtabs %}

8. Run the application. The Fluent 2 theme downloaded through LibMan is applied.

N> [View Blazor LibMan sample on GitHub](https://github.com/SyncfusionExamples/blazor-libman)

## NPM package reference

The [Blazor Themes NPM package](https://www.npmjs.com/package/@syncfusion/blazor-themes) contains `SCSS` files for all themes supported by [Blazor components](https://www.syncfusion.com/blazor-components). These SCSS files customize theme variables using a web compiler. The package includes component wise SCSS files and overall components SCSS files.

You can add the `SCSS theme` for Blazor applications through NPM package and compile it by using the [Web Compiler 2022+](https://marketplace.visualstudio.com/items?itemName=Failwyn.WebCompiler64) by following steps.

* Open Visual Studio 2022 and click the Extensions in the toolbar.

    ![VS Extension](images/vs_extension.webp)

* Search the `Web Compiler 2022+` in search box and download the extension.

    ![Web Compiler 2022+](images/web_compiler.webp)

* Install the [Blazor Themes](https://www.npmjs.com/package/@syncfusion/blazor-themes) NPM package using the below command.

    ```
    npm install @syncfusion/blazor-themes
    ```

* Create a `SCSS` file in the Static Web Assets folder (e.g., ~/wwwroot/styles/custom.scss). Next, define the [theme variables](https://blazor.syncfusion.com/documentation/appearance/theme-studio#common-variables) to override and import the theme as shown in the following.

    In the following code, the primary theme variable color is changed. For all components:

    ```scss
    /* @use 'blazor-themes/SCSS-Themes/<Theme name>.scss'; */
    @use 'blazor-themes/SCSS-Themes/fluent.scss' with ( $primary: blue );
    ```

    **Output:**

    ![Overall Theme Output](images/overall_theme_output.webp)

    For the Calendar (individual) component:

    ```scss
    /* @use 'blazor-themes/SCSS-Themes/<Package name>/<Control name>/<Theme name>.scss'; */
    @use 'blazor-themes/SCSS-Themes/calendars/calendar/fluent.scss' with ( $primary: #666699 );
    ```

    **Output:**

    ![Individual Theme Output](images/individual_theme_output.webp)

* Then, Right-click the created `SCSS` file and click the `Web Compiler` option to compile the file.

    ![Web Compiler Option](images/web_compiler_option.webp)

* The `compilerconfig.json` file is created by default. Then, provide the location of the compiled CSS file and include a path in `compilerconfig.json` as shown in the following code snippet.

    ```json
    [
      {
        "outputFile": "wwwroot/styles/custom.css",
        "inputFile": "wwwroot/styles/custom.scss",
        "options": {
          "loadPaths": "node_modules/@syncfusion"
        }
      }
    ]
    ```

* The `SCSS` file has been compiled to the `CSS` file. Then, add the compiled CSS file to the `<head>` element of the Host page.

    ```html
    <head>
      ...
      ...
      <link href="styles/custom.css" rel="stylesheet" />
    </head>
    ```

* Run the application to see the customized Fluent theme applied.

It is important to note that the Material 3 theme uses CSS variables. To override its variables, you should import the Material 3 theme's SCSS file and then customize the [Material 3 variables](https://blazor.syncfusion.com/documentation/appearance/theme-studio#material-3-theme) like this:

```scss
// Import the Material 3 theme
@use 'blazor-themes/SCSS-Themes/material3.scss';

// Override Material 3 variables
:root {
    // Customize the primary color
    --color-sf-primary: 26 26 192;
}
```

N> If you come across the **'Can't find stylesheet to import'** error, ensure that you have installed the [Blazor Themes](https://www.npmjs.com/package/@syncfusion/blazor-themes) NPM package in the project's directory rather than the solution's directory.

The following shows the importing theme path for the overall theme.

```css
@use 'blazor-themes/SCSS-Themes/{THEME-NAME}.scss' as *;
```

N> For compiling Sass files in **Visual Studio 2019**, the WebCompiler extension will only support the **node-sass** package. However, our **Syncfusion Blazor-themes** packages have been updated to be compatible with the **Sass** package. As a result of this changes, might encounter issues when using WebCompiler in visual studio 2019.

Below table lists the importing theme path for the individual components.

<table style="width:100%">
    <tr>
        <th style="width:25%">Component</th>
        <th style="width:75%">Importing theme path</th>
    </tr>
    <tr>
        <td>Accordion</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/accordion/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>AppBar</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/appbar/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>AutoComplete</td>
        <td>@use 'blazor-themes/SCSS-Themes/dropdowns/auto-complete/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Avatar</td>
        <td>@use 'blazor-themes/SCSS-Themes/layouts/avatar/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Badge</td>
        <td>@use 'blazor-themes/SCSS-Themes/notifications/badge/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Barcode</td>
        <td>@use 'blazor-themes/SCSS-Themes/barcode-generator/barcode/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Breadcrumb</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/breadcrumb/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Button</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/button/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>ButtonGroup</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/button/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Calendar</td>
        <td>@use 'blazor-themes/SCSS-Themes/calendars/calendar/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Card</td>
        <td>@use 'blazor-themes/SCSS-Themes/layouts/card/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Carousel</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/carousel/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>CheckBox</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/check-box/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Chip</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/chips/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Color Picker</td>
        <td>@use 'blazor-themes/SCSS-Themes/inputs/color-picker/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>ComboBox</td>
        <td>@use 'blazor-themes/SCSS-Themes/dropdowns/combo-box/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>ContextMenu</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/context-menu/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Dashboard Layout</td>
        <td>@use 'blazor-themes/SCSS-Themes/layouts/dashboard-layout/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>DataGrid</td>
        <td>@use 'blazor-themes/SCSS-Themes/grids/grid/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>DatePicker</td>
        <td>@use 'blazor-themes/SCSS-Themes/calendars/datepicker/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>DateRange Picker</td>
        <td>@use 'blazor-themes/SCSS-Themes/calendars/daterangepicker/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>DateTime Picker</td>
        <td>@use 'blazor-themes/SCSS-Themes/calendars/datetimepicker/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Dialog</td>
        <td>@use 'blazor-themes/SCSS-Themes/popups/dialog/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Predefined Dialogs</td>
        <td>@use 'blazor-themes/SCSS-Themes/popups/dialog/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Dropdown Menu</td>
        <td>@use 'blazor-themes/SCSS-Themes/dropdowns/drop-down-list/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Dropdown List</td>
        <td>@use 'blazor-themes/SCSS-Themes/dropdowns/drop-down-list/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>FileManager</td>
        <td>@use 'blazor-themes/SCSS-Themes/filemanager/file-manager/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>File Upload</td>
        <td>@use 'blazor-themes/SCSS-Themes/inputs/uploader/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Floating Action Button</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/floating-action-button/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>In-place Editor</td>
        <td>@use 'blazor-themes/SCSS-Themes/inplace-editor/inplace-editor/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Input Mask</td>
        <td>@use 'blazor-themes/SCSS-Themes/inputs/input/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Kanban</td>
        <td>@use 'blazor-themes/SCSS-Themes/kanban/kanban/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>ListBox</td>
        <td>@use 'blazor-themes/SCSS-Themes/dropdowns/list-box/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>ListView</td>
        <td>@use 'blazor-themes/SCSS-Themes/lists/list-view/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Menu Bar</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/menu/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Message</td>
        <td>@use 'blazor-themes/SCSS-Themes/notification/message/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>MultiSelect Dropdown</td>
        <td>@use 'blazor-themes/SCSS-Themes/dropdowns/multi-select/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Numeric TextBox</td>
        <td>@use 'blazor-themes/SCSS-Themes/inputs/numerictextbox/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Pager</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/pager/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>ImageEditor</td>
        <td>@use 'blazor-themes/SCSS-Themes/image-editor/image-editor/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Pivot Table</td>
        <td>@use 'blazor-themes/SCSS-Themes/pivotview/pivotview/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>ProgressButton</td>
        <td>@use 'blazor-themes/SCSS-Themes/splitbuttons/progress-button/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>QueryBuilder</td>
        <td>@use 'blazor-themes/SCSS-Themes/querybuilder/query-builder/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>RadioButton</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/radio-button/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Range Slider</td>
        <td>@use 'blazor-themes/SCSS-Themes/inputs/slider/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Scheduler</td>
        <td>@use 'blazor-themes/SCSS-Themes/schedule/schedule/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Sidebar</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/sidebar/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Signature</td>
        <td>@use 'blazor-themes/SCSS-Themes/inputs/signature/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Skeleton</td>
        <td>@use 'blazor-themes/SCSS-Themes/notification/skeleton/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Speed Dial</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/speed-dial/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Spinner</td>
        <td>@use 'blazor-themes/SCSS-Themes/popups/spinner/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Tabs</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/tab/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>TextBox</td>
        <td>@use 'blazor-themes/SCSS-Themes/inputs/textbox/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>TimePicker</td>
        <td>@use 'blazor-themes/SCSS-Themes/calendars\timepicker/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Toast</td>
        <td>@use 'blazor-themes/SCSS-Themes/popups/toast/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Toggle Switch Button</td>
        <td>@use 'blazor-themes/SCSS-Themes/buttons/button/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Toolbar</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/toolbar/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>Tooltip</td>
        <td>@use 'blazor-themes/SCSS-Themes/popups/tooltip/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>TreeGrid</td>
        <td>@use 'blazor-themes/SCSS-Themes/treegrid/treegrid/{THEME-NAME}.scss'</td>
    </tr>
    <tr>
        <td>TreeView</td>
        <td>@use 'blazor-themes/SCSS-Themes/navigations/treeview/{THEME-NAME}.scss'</td>
    </tr>
</table>

## Render Blazor components offline using Material and Tailwind themes

**Material** and **Tailwind** themes use the online `Roboto` font by default. If your application needs to work offline or in a local network without internet access, follow these steps to use offline fonts.

### Download customized styles using Custom Resource Generator (CRG)

1. Download the minified styles for the required components from the [CRG](https://blazor.syncfusion.com/crg/) site. Learn more about CRG in the [help documentation](https://blazor.syncfusion.com/documentation/common/custom-resource-generator).

2. Unzip the downloaded file. It contains the styles of the selected components and an `import.json` file that stores the current settings.
   
   ![Select styles folder](images/crg-styles.webp)

3. Navigate to the **styles** folder. For Material and Tailwind themes, you'll find CSS files and a **customized** folder. The CSS files in the **customized** folder don't contain online Google Font dependencies.
   
   ![Open customized folder](images/customized-folder-crg.webp)

4. Open the **customized** folder, which contains CSS files without online dependencies.
   
   ![Customized CSS](images/custom-css-crg.webp)

5. Copy the files from the **customized** folder to your Blazor application's `~/wwwroot` folder.

6. Reference the custom styles in your Blazor application to render components without internet access.

    * For **Blazor Web App** (using Server, WebAssembly, or Auto interactive render modes), add the reference in `~/Components/App.razor`.
    * For **Blazor WebAssembly Standalone App**, add the reference in `~/wwwroot/index.html`.

    ```html
    <head>
        ....
        <link href="material.min.css" rel="stylesheet" />
    </head>
    ```

### Use customized styles from the `Syncfusion.Blazor.Themes` package and CDN

Starting from version `v23.2.4`, customized `Material` and `Tailwind` themes are available in the [Syncfusion.Blazor.Themes](https://www.nuget.org/packages/Syncfusion.Blazor.Themes/) package and via CDN.

#### Static web asset reference

```html
<head>
    ....
    <link href="_content/Syncfusion.Blazor.Themes/customized/material.css" rel="stylesheet" />
</head>
```

#### CDN reference

```html
<head>
    ....
    <link href="https://cdn.syncfusion.com/blazor/{{ site.blazorversion }}/styles/customized/material.css" rel="stylesheet" />
</head>
```
