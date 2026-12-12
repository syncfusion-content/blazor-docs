---
layout: post
title: Templates in Blazor Form Renderer | Syncfusion
description: Learn how to display templates in the Form Renderer to display the third party components in the forms.
platform: Blazor
control: Form Renderer
documentation: ug
---

# Templates in Blazor Form Renderer component

Templates can be displayed in the Form Renderer control to render third-party components within a form.

This section explains how to use templates in the Form Renderer component.

## Adding templates

Templates can be added to a form in Form Renderer using `<FormRendererCustomWidgetSetting>`.
Use the `<FormRendererCustomWidgetSetting>` directive inside `<FormRendererCustomWidgetSettings>` to define custom templates. Set the `Type` property to target all form fields of a specific widget type.

Multiple `<FormRendererCustomWidgetSetting>` entries can be added inside `<FormRendererCustomWidgetSettings>` to register templates for different widget types.

Call `SetValueAsync` in the custom input's `@onchange` handler to update the value in the Form Renderer. Call `NotifyBlurAsync` when the input loses focus.


```razor
@using Syncfusion.Blazor.FormRenderer

<SfFormRenderer Schema="@contactFormSchema">
    <FormRendererCustomWidgetSettings>
        <FormRendererCustomWidgetSetting Type="textarea" Context="fieldData">
            <textarea id="@fieldData.Id" class="e-input custom-input" name="@fieldData.Name"
                        rows="@(fieldData.AdditionalProperties["Rows"]?.ToString())"
                        minlength="@(fieldData.AdditionalProperties["MinLength"]?.ToString())"
                        maxlength="@(fieldData.AdditionalProperties["MaxLength"]?.ToString())"
                        placeholder="@(fieldData.AdditionalProperties["Placeholder"]?.ToString())"
                        required="@fieldData.Required" disabled="@fieldData.Disabled" aria-invalid="@fieldData.HasError"
                        aria-describedby="@fieldData.AriaDescribedBy"
                        @onchange="args => fieldData.SetValueAsync(args.Value)"
                        @onblur="() => fieldData.NotifyBlurAsync()">@fieldData.ValueAsString</textarea>
        </FormRendererCustomWidgetSetting>
    </FormRendererCustomWidgetSettings>
</SfFormRenderer>

@code {
    private readonly string contactFormSchema = @"
    {
        ""version"": ""1.0.0"",
        ""properties"": {
            ""formHeading"": {
                ""id"": ""formHeading"",
                ""name"": ""formHeading"",
                ""widget"": ""staticHtml"",
                ""hideLabel"": true,
                ""defaultValue"": ""<div style='text-align:center;padding:12px 0;'><h2>Contact Us</h2><p>We would love to hear from you. Please fill out the form below and our team will get back to you.</p></div>""
            },
            ""fullName"": {
                ""id"": ""fullName"",
                ""name"": ""fullName"",
                ""type"": ""string"",
                ""widget"": ""textbox"",
                ""label"": ""Full Name"",
                ""placeholder"": ""Enter your full name"",
                ""required"": true,
                ""minLength"": 2,
                ""maxLength"": 100,
                ""labelPosition"": ""top"",
                ""templateId"": ""textboxTemplate""
            },
            ""email"": {
                ""id"": ""email"",
                ""name"": ""email"",
                ""type"": ""string"",
                ""widget"": ""textbox"",
                ""label"": ""Email Address"",
                ""placeholder"": ""Enter your email address"",
                ""textboxType"": ""email"",
                ""required"": true,
                ""labelPosition"": ""top"",
                ""templateId"": ""emailTemplate""
            },
            ""inquiryType"": {
                ""id"": ""inquiryType"",
                ""name"": ""inquiryType"",
                ""type"": ""string"",
                ""widget"": ""dropdown"",
                ""label"": ""Inquiry Type"",
                ""defaultValue"": """",
                ""placeholder"": ""Select inquiry type"",
                ""options"": [
                    {
                        ""text"": ""General Inquiry"",
                        ""value"": ""general""
                    },
                    {
                        ""text"": ""Sales"",
                        ""value"": ""sales""
                    },
                    {
                        ""text"": ""Support"",
                        ""value"": ""support""
                    },
                    {
                        ""text"": ""Partnership"",
                        ""value"": ""partnership""
                    },
                    {
                        ""text"": ""Feedback"",
                        ""value"": ""feedback""
                    }
                ],
                ""labelPosition"": ""top""
            },
            ""message"": {
                ""id"": ""message"",
                ""name"": ""message"",
                ""type"": ""string"",
                ""widget"": ""textarea"",
                ""label"": ""Message"",
                ""placeholder"": ""Enter your message"",
                ""required"": true,
                ""rows"": 5,
                ""minLength"": 10,
                ""maxLength"": 1000,
                ""labelPosition"": ""top""
            },
            ""consent"": {
                ""id"": ""consent"",
                ""name"": ""consent"",
                ""type"": ""boolean"",
                ""widget"": ""checkbox"",
                ""label"": ""I agree to be contacted regarding my inquiry."",
                ""required"": true,
                ""checked"": false
            },
            ""submit"": {
                ""id"": ""submit"",
                ""name"": ""submit"",
                ""type"": ""button"",
                ""label"": ""Submit"",
                ""buttonType"": ""submit"",
                ""widget"": ""button"",
                ""style"": ""primary""
            }
        },
        ""layout"": [
            {
                ""type"": ""field"",
                ""propertyId"": ""formHeading""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""fullName""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""email""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""inquiryType""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""message""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""consent""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""submit""
            }
        ],
        ""settings"": {
            ""name"": ""Contact Us""
        }
    }";
}
```

Multiple `FormRendererCustomWidgetSetting` elements can be added inside `FormRendererCustomWidgetSettings` to register templates for different widget types.

## Adding a template to a single or specific field

To apply a template to a specific field rather than an entire widget type, use `FieldName` or `TemplateID` on `<FormRendererCustomWidgetSetting>` instead of `Type`:

- **`FieldName`** - Matches the `name` value of the target field in the schema.
- **`TemplateID`** - Matches the `templateId` value on the target field in the schema.

> In this case, the `Type` property is not required.

```razor
@using Syncfusion.Blazor.FormRenderer

<SfFormRenderer Schema="@contactFormSchema">
    <FormRendererCustomWidgetSettings>
        <FormRendererCustomWidgetSetting TemplateID="textboxTemplate" Context="fieldData">
            <input id="@fieldData.Id" class="e-input custom-input" name="@fieldData.Name" type="text"
                    value="@fieldData.ValueAsString"
                    placeholder="@(fieldData.AdditionalProperties["Placeholder"]?.ToString())"
                    minlength="@(fieldData.AdditionalProperties["MinLength"]?.ToString())"
                    maxlength="@(fieldData.AdditionalProperties["MaxLength"]?.ToString())"
                    required="@fieldData.Required" disabled="@fieldData.Disabled" readonly="@fieldData.ReadOnly"
                    aria-invalid="@fieldData.HasError" aria-describedby="@fieldData.AriaDescribedBy"
                    @onchange="args => fieldData.SetValueAsync(args.Value)"
                    @onblur="() => fieldData.NotifyBlurAsync()" />
        </FormRendererCustomWidgetSetting>
    </FormRendererCustomWidgetSettings>
</SfFormRenderer>

@code {
    private readonly string contactFormSchema = @"
    {
        ""version"": ""1.0.0"",
        ""properties"": {
            ""formHeading"": {
                ""id"": ""formHeading"",
                ""name"": ""formHeading"",
                ""widget"": ""staticHtml"",
                ""hideLabel"": true,
                ""defaultValue"": ""<div style='text-align:center;padding:12px 0;'><h2>Contact Us</h2><p>We would love to hear from you. Please fill out the form below and our team will get back to you.</p></div>""
            },
            ""fullName"": {
                ""id"": ""fullName"",
                ""name"": ""fullName"",
                ""type"": ""string"",
                ""widget"": ""textbox"",
                ""label"": ""Full Name"",
                ""placeholder"": ""Enter your full name"",
                ""required"": true,
                ""minLength"": 2,
                ""maxLength"": 100,
                ""labelPosition"": ""top"",
                ""templateId"": ""textboxTemplate""
            },
            ""email"": {
                ""id"": ""email"",
                ""name"": ""email"",
                ""type"": ""string"",
                ""widget"": ""textbox"",
                ""label"": ""Email Address"",
                ""placeholder"": ""Enter your email address"",
                ""textboxType"": ""email"",
                ""required"": true,
                ""labelPosition"": ""top"",
                ""templateId"": ""emailTemplate""
            },
            ""inquiryType"": {
                ""id"": ""inquiryType"",
                ""name"": ""inquiryType"",
                ""type"": ""string"",
                ""widget"": ""dropdown"",
                ""label"": ""Inquiry Type"",
                ""defaultValue"": """",
                ""placeholder"": ""Select inquiry type"",
                ""options"": [
                    {
                        ""text"": ""General Inquiry"",
                        ""value"": ""general""
                    },
                    {
                        ""text"": ""Sales"",
                        ""value"": ""sales""
                    },
                    {
                        ""text"": ""Support"",
                        ""value"": ""support""
                    },
                    {
                        ""text"": ""Partnership"",
                        ""value"": ""partnership""
                    },
                    {
                        ""text"": ""Feedback"",
                        ""value"": ""feedback""
                    }
                ],
                ""labelPosition"": ""top""
            },
            ""message"": {
                ""id"": ""message"",
                ""name"": ""message"",
                ""type"": ""string"",
                ""widget"": ""textarea"",
                ""label"": ""Message"",
                ""placeholder"": ""Enter your message"",
                ""required"": true,
                ""rows"": 5,
                ""minLength"": 10,
                ""maxLength"": 1000,
                ""labelPosition"": ""top""
            },
            ""consent"": {
                ""id"": ""consent"",
                ""name"": ""consent"",
                ""type"": ""boolean"",
                ""widget"": ""checkbox"",
                ""label"": ""I agree to be contacted regarding my inquiry."",
                ""required"": true,
                ""checked"": false
            },
            ""submit"": {
                ""id"": ""submit"",
                ""name"": ""submit"",
                ""type"": ""button"",
                ""label"": ""Submit"",
                ""buttonType"": ""submit"",
                ""widget"": ""button"",
                ""style"": ""primary""
            }
        },
        ""layout"": [
            {
                ""type"": ""field"",
                ""propertyId"": ""formHeading""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""fullName""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""email""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""inquiryType""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""message""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""consent""
            },
            {
                ""type"": ""field"",
                ""propertyId"": ""submit""
            }
        ],
        ""settings"": {
            ""name"": ""Contact Us""
        }
    }";
}
```
