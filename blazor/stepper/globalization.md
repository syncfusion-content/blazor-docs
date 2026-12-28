---
layout: post
title: Globalization in Blazor Stepper Component | Syncfusion®
description: Checkout and learn about Globalization with Blazor Stepper component in Blazor Server App and Blazor WebAssembly App.
platform: Blazor
control: Stepper
documentation: ug
---

# Globalization in Blazor Stepper Component

Globalization helps an application work for users in different languages and regions. In the [Blazor Stepper](https://www.syncfusion.com/blazor-components/blazor-stepper), globalization involves two related tasks:

- **Localization**: Display application-provided step labels and explanatory text in the user's language. The Stepper does not translate custom labels or descriptions automatically.
- **Right-to-left (RTL) layout**: Set the Stepper's direction for languages such as Arabic and Hebrew.

For Blazor component localization and RTL setup, see [Localization of Blazor Components](https://blazor.syncfusion.com/documentation/common/localization) and [Right-to-left Support in Blazor Components](https://blazor.syncfusion.com/documentation/common/right-to-left).

## Localization

### Configure localization

Set the application's culture to control culture-aware .NET formatting and resource lookup. Set `CultureInfo.DefaultThreadCurrentCulture` and `CultureInfo.DefaultThreadCurrentUICulture` to establish the application's default culture. The following example sets the culture in `Program.cs`:

```csharp
using System.Globalization;

CultureInfo.DefaultThreadCurrentCulture = new CultureInfo("en-US");
CultureInfo.DefaultThreadCurrentUICulture = new CultureInfo("en-US");
```

In the Razor component, import the Stepper namespace:

```cshtml
@using Syncfusion.Blazor.Navigations
```

Setting the application culture does not translate values assigned to `Label` or `Text`.

### Localize step labels and descriptions

Use the localized strings from the application as the step's `Label` and `Text`. The `Text` value can be displayed in a tooltip, and a `TooltipTemplate` can present both fields or additional app content.

```cshtml
@using Syncfusion.Blazor.Navigations

<SfStepper ShowTooltip="true">
    <ChildContent>
        <StepperSteps>
            <StepperStep Label="Panier" Text="Vérifiez les articles de votre panier"></StepperStep>
            <StepperStep Label="Livraison" Text="Saisissez votre adresse de livraison"></StepperStep>
            <StepperStep Label="Paiement" Text="Choisissez un mode de paiement"></StepperStep>
            <StepperStep Label="Confirmation" Text="Vérifiez et confirmez votre commande"></StepperStep>
        </StepperSteps>
    </ChildContent>
    <TooltipTemplate>
        <div>
            <strong>@context.Label</strong>
            <div>@context.Text</div>
        </div>
    </TooltipTemplate>
</SfStepper>
```

In an application, replace the sample French strings with values from its translation resources. The Stepper renders the strings supplied by the app; it does not translate them based on `CultureInfo` by itself.

### Dynamically switch localized step content

The following component switches the application-provided Stepper labels and descriptions between English, French, and Arabic. It also enables RTL for Arabic and retains the selected step when the language changes.

```cshtml
@using System.Collections.Generic
@using Syncfusion.Blazor.DropDowns
@using Syncfusion.Blazor.Navigations

<section lang="@selectedCulture" dir="@Direction">
    <div class="mb-4">
        <SfDropDownList TValue="string"
                        TItem="CultureOption"
                        DataSource="@cultureOptions"
                        Placeholder="Select a language"
                        @bind-Value="@selectedCulture"
                        EnableRtl="@IsRtl">
            <DropDownListFieldSettings Text="Text" Value="Code"></DropDownListFieldSettings>
            <DropDownListEvents TValue="string"
                                TItem="CultureOption"
                                ValueChange="OnCultureChanged"></DropDownListEvents>
        </SfDropDownList>
    </div>

    <SfStepper ActiveStep="@activeStep"
               StepChanged="OnStepChanged"
               EnableRtl="@IsRtl"
               ShowTooltip="true">
        <ChildContent>
            <StepperSteps>
                @foreach (var step in LocalizedSteps)
                {
                    <StepperStep Label="@step.Label" Text="@step.Description"></StepperStep>
                }
            </StepperSteps>
        </ChildContent>
        <TooltipTemplate>
            <div>
                <strong>@context.Label</strong>
                <div>@context.Text</div>
            </div>
        </TooltipTemplate>
    </SfStepper>

    @if (activeStep >= 0 && activeStep < LocalizedSteps.Length)
    {
        <p aria-live="polite">@LocalizedSteps[activeStep].Description</p>
    }
</section>

@code {
    private string selectedCulture = "en-US";
    private int activeStep;

    private readonly List<CultureOption> cultureOptions = new()
    {
        new CultureOption("en-US", "English"),
        new CultureOption("fr-FR", "Français"),
        new CultureOption("ar-SA", "العربية")
    };

    private readonly Dictionary<string, StepCopy[]> translations = new()
    {
        ["en-US"] = new[]
        {
            new StepCopy("Account", "Create your account."),
            new StepCopy("Profile", "Add your profile information."),
            new StepCopy("Preferences", "Choose your preferences."),
            new StepCopy("Finish", "Review and complete setup.")
        },
        ["fr-FR"] = new[]
        {
            new StepCopy("Compte", "Créez votre compte."),
            new StepCopy("Profil", "Ajoutez les informations de votre profil."),
            new StepCopy("Préférences", "Choisissez vos préférences."),
            new StepCopy("Terminer", "Vérifiez et terminez la configuration.")
        },
        ["ar-SA"] = new[]
        {
            new StepCopy("الحساب", "أنشئ حسابك."),
            new StepCopy("الملف الشخصي", "أضف معلومات ملفك الشخصي."),
            new StepCopy("التفضيلات", "اختر التفضيلات المناسبة."),
            new StepCopy("إنهاء", "راجع الإعداد وأكمله.")
        }
    };

    private StepCopy[] LocalizedSteps => translations[selectedCulture];
    private bool IsRtl => selectedCulture == "ar-SA";
    private string Direction => IsRtl ? "rtl" : "ltr";

    private void OnCultureChanged(ChangeEventArgs<string, CultureOption> args)
    {
        selectedCulture = args.Value ?? "en-US";
    }

    private void OnStepChanged(StepperChangedEventArgs args)
    {
        activeStep = args.ActiveStep;
    }

    private sealed record CultureOption(string Code, string Text);
    private sealed record StepCopy(string Label, string Description);
}

```

This example updates only the app-provided strings and the Stepper's RTL setting. It does not change `CultureInfo.CurrentCulture` or `CurrentUICulture`. If the rest of the application must also change its formatting and `.resx` resource culture, use the app's culture-switching setup, such as the persisted culture and reload flow described in [Dynamically set the culture](https://blazor.syncfusion.com/documentation/common/localization#dynamically-set-the-culture). Keeping `activeStep` in component state avoids resetting progress when the translated step data is rendered again.

## Right-to-Left (RTL)

### Enable RTL

Set `EnableRtl` to `true` on `SfStepper` to render the component with right-to-left direction. RTL changes the layout direction; it does not translate labels, descriptions, or tooltip text. The Stepper supports horizontal and vertical layouts through `Orientation`. In a horizontal Stepper, enabling RTL reverses the visual sequence of the steps. In a vertical Stepper, the steps remain vertically ordered. `EnableRtl` controls the Stepper layout, while the surrounding container's `lang` and `dir` attributes control the text direction and language metadata.

```cshtml
@using Syncfusion.Blazor.Navigations

<div lang="ar" dir="rtl">
    <SfStepper EnableRtl="true"
               Orientation="StepperOrientation.Horizontal"
               ShowTooltip="true">
        <StepperSteps>
            <StepperStep Label="الحساب" Text="أدخل معلومات الحساب"></StepperStep>
            <StepperStep Label="العنوان" Text="أدخل عنوانك"></StepperStep>
            <StepperStep Label="الدفع" Text="اختر طريقة الدفع"></StepperStep>
            <StepperStep Label="التأكيد" Text="راجع التسجيل وأكمله"></StepperStep>
        </StepperSteps>
    </SfStepper>
</div>
```

For a vertical Stepper, set `Orientation="StepperOrientation.Vertical"`; `EnableRtl` can remain `true` so the Stepper uses right-to-left behavior. Set the surrounding container's `lang` and `dir` attributes to keep the rendered text direction consistent. Test both orientations with the application's actual translated labels and keyboard interactions.

### RTL with localization

For an Arabic experience, supply Arabic values for `Label` and `Text` and enable RTL. The dynamic example above sets `EnableRtl` and the surrounding `dir` attribute when Arabic is selected. Keep the document or component container's `lang` and `dir` values in sync with the selected language so assistive technologies and the rendered content use the correct language and direction.

## Real-world usage scenarios

### Multilingual checkout process

Keep the checkout steps in a translation resource or localized model. Select the appropriate strings for **Cart**, **Delivery**, **Payment**, and **Confirmation**, and assign them to each `StepperStep.Label`. Put a short instruction in `Text` for the tooltip. This localizes only the step content; any checkout forms and validation messages must use their own localization resources.

### Arabic registration wizard

Use Arabic translations for the account, personal information, and confirmation steps. Set `EnableRtl="true"` and configure the surrounding content's `lang="ar"` and `dir="rtl"`. This makes the Stepper layout and text direction match the Arabic interface while preserving the same step data and progression.

### International onboarding workflow

Use the dynamic culture example to switch between translated onboarding labels and descriptions without recreating the workflow at a different step. If onboarding also formats dates, numbers, or resource-backed application text, connect the selector to the app-wide culture-switching mechanism described in [Blazor localization guidance](https://blazor.syncfusion.com/documentation/common/localization#dynamically-set-the-culture).

## Globalization properties and configuration

The following table distinguishes Stepper parameters from application-level culture configuration. For additional Stepper options, see the [SfStepper API](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.SfStepper.html) and [StepperStep API](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Navigations.StepperStep.html).

| Property or setting | Applies to | Type and supported values | Default | Example |
| --- | --- | --- | --- | --- |
| `EnableRtl` | `SfStepper` | `bool`; `true` enables right-to-left layout | `false` | `<SfStepper EnableRtl="true">` |
| `Orientation` | `SfStepper` | `StepperOrientation`; `Horizontal` or `Vertical` | `Horizontal` | `<SfStepper Orientation="StepperOrientation.Vertical">` |
| `Label` | `StepperStep` | `string`; app-provided visible step label | Empty string | `<StepperStep Label="@localizedLabel">` |
| `Text` | `StepperStep` | `string`; app-provided step text, available to tooltip content | Empty string | `<StepperStep Text="@localizedDescription">` |
| `ShowTooltip` | `SfStepper` | `bool`; `true` shows step tooltips | `false` | `<SfStepper ShowTooltip="true">` |
| `TooltipTemplate` | `SfStepper` | Razor template receiving the step context; use it to customize tooltip content | No custom template | `<TooltipTemplate><span>@context.Text</span></TooltipTemplate>` |
| `CultureInfo.CurrentCulture` and `CultureInfo.CurrentUICulture` | Blazor application | `System.Globalization.CultureInfo`; set to a supported culture such as `en-US`, `fr-FR`, or `ar-SA` | Determined by the app/runtime configuration | `DefaultThreadCurrentCulture` establishes the default culture. `CurrentCulture` and `CurrentUICulture` represent the active culture on the current thread or asynchronous execution context. |

To enable RTL globally for supported Blazor components, set `EnableRtl` in `AddSyncfusionBlazor()`:

```csharp
using Syncfusion.Blazor;

builder.Services.AddSyncfusionBlazor(options =>
{
    options.EnableRtl = true;
});
```

Prefer the component parameter when only the Stepper should use RTL. `Orientation`, labels, and tooltip properties configure the Stepper; culture selection and resource management belong to the Blazor application.
