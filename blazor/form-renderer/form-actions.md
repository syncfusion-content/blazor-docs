---
layout: post
title: Form Actions in Blazor Form Renderer | Syncfusion
description: Learn here all about form actions such as submit, change, reset, and others in the Syncfusion Blazor Form Renderer component.
platform: Blazor
control: Form Renderer
documentation: ug
---

# Form Actions in Blazor Form Renderer

This section explains the form actions that can be performed in the Form Renderer control.

Forms typically include buttons to perform common actions. A submit button submits the form, a reset button restores the form to its initial state, and a plain button can be used to execute custom logic. This page explains how to define each button as a field in `properties` and describes the events raised when users click them.

A button is a regular field in `properties` with `type: "button"`. The kind of button is decided by `buttonType`:

| `buttonType` | Behavior | Event |
| --- | --- | --- |
| `"submit"` | Validates the form. Raises `OnSubmit` if validation passes. | `OnSubmit` |
| `"reset"` | Resets every field. | — (native form reset, no event) |
| `"button"` | Plain click button. | `OnButtonClick` |

## Submitting the form

The form created with the Form Renderer control can be submitted when a submit button is defined in the form schema. To enable form submission, declare a button field in `properties` with `buttonType: "submit"` and include it in the `layout` array.

```json
{
  "submit": {
    "id": "submit_button_initial",
    "name": "defaultFormsubmit",
    "type": "button",
    "label": "Submit",
    "buttonType": "submit",
    "widget": "button",
    "style": "primary",
    "disabled": false
  }
}
```

When the user clicks the submit button, the renderer validates the form. If validation passes, it raises `OnSubmit` with the current form data and an `IsValid` flag. The callback receives a `FormRendererSubmitEventArgs` argument. Check `IsValid` to determine whether the form passed validation.

| Member | Type | Description |
| --- | --- | --- |
| `Data` | `IDictionary<string, object?>` | Values of visible, enabled fields, keyed by each field's `name`. Layout-only fields such as buttons, messages, panels, tables, tabs, and cards are excluded. |
| `IsValid` | `bool` | `true` if every required field is filled and every validation rule passes at submission time. |

> The submission `data` object is keyed by the field's **name**, which is the same key you declared in `properties`. This keeps the payload stable when the schema is reorganized in the form builder.

The following example renders a Form Renderer with email, password, and remember-me fields, along with a submit button. When the user clicks **Submit**, the `OnSubmit` event is raised with the form data and the validation status:

{% tabs %}
{% highlight razor %}

<SfFormRenderer Schema="@ActiveSchema">
    <FormRendererEvents OnSubmit="HandleSubmit"></FormRendererEvents>
</SfFormRenderer>

@code {
    public void HandleSubmit(FormRendererSubmitEventArgs args)
    {
        Console.WriteLine("Form submitted with data: " + args.IsValid);
    }

    private string ActiveSchema = @"
    {
        ""version"": ""0.1.0"",
        ""properties"": {
            ""emailAddress"": {
            ""id"": ""textbox_1785491685456_167"",
            ""name"": ""emailAddress"",
            ""type"": ""string"",
            ""label"": ""Email Address"",
            ""textboxType"": ""email"",
            ""required"": true,
            ""widget"": ""textbox""
            },
            ""password"": {
            ""id"": ""textbox_1785491685456_537"",
            ""name"": ""password"",
            ""type"": ""string"",
            ""label"": ""Password"",
            ""textboxType"": ""password"",
            ""required"": true,
            ""minLength"": 6,
            ""widget"": ""textbox""
            },
            ""rememberMe"": {
            ""id"": ""checkbox_1785491685456_262"",
            ""name"": ""rememberMe"",
            ""type"": ""boolean"",
            ""label"": ""Remember Me"",
            ""widget"": ""checkbox""
            },
            ""submit"": {
            ""id"": ""submit_button_initial"",
            ""name"": ""defaultFormsubmit"",
            ""type"": ""button"",
            ""label"": ""Submit"",
            ""buttonType"": ""submit"",
            ""widget"": ""button"",
            ""style"": ""primary"",
            ""disabled"": false
            }
        },
        ""layout"": [
            {
            ""type"": ""field"",
            ""propertyId"": ""emailAddress""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""password""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""rememberMe""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""submit""
            }
        ],
        ""settings"": {
            ""name"": ""Untitled Form""
        }
    }";
}

{% endhighlight %}
{% endtabs %}

## Resetting the form

A reset button restores the form to its initial state. To enable form reset, declare a button field in `properties` with `buttonType: "reset"` and include it in the `layout` array.

```json
{
  "reset": {
    "id": "reset_button_initial",
    "name": "defaultFormreset",
    "type": "button",
    "label": "Reset",
    "buttonType": "reset",
    "widget": "button",
    "style": "primary",
    "disabled": false
  }
}
```
The `reset` button does not raise an event. Clicking it triggers the browser's native form-reset behavior, which restores every field to its initial value.

The following example renders a Form Renderer with email, password, and remember-me fields, along with a reset button. When the user clicks **Reset**, every field is restored to its initial state:

{% tabs %}
{% highlight razor %}

<SfFormRenderer Schema="@ActiveSchema"></SfFormRenderer>

@code {
    private string ActiveSchema = @"
    {
    ""version"": ""0.1.0"",
    ""properties"": {
        ""emailAddress"": {
        ""id"": ""textbox_1792584735912_973"",
        ""name"": ""emailAddress"",
        ""type"": ""string"",
        ""label"": ""Email Address"",
        ""textboxType"": ""email"",
        ""required"": true,
        ""widget"": ""textbox"",
        ""labelPosition"": ""top""
        },
        ""password"": {
        ""id"": ""textbox_1792584735912_500"",
        ""name"": ""password"",
        ""type"": ""string"",
        ""label"": ""Password"",
        ""textboxType"": ""password"",
        ""required"": true,
        ""minLength"": 6,
        ""widget"": ""textbox"",
        ""labelPosition"": ""top""
        },
        ""rememberMe"": {
        ""id"": ""checkbox_1792584735912_491"",
        ""name"": ""remember"",
        ""type"": ""boolean"",
        ""label"": ""Remember Me"",
        ""widget"": ""checkbox""
        },
        ""submit"": {
        ""id"": ""default-submit-button"",
        ""name"": ""defaultSubmit"",
        ""type"": ""button"",
        ""label"": ""Submit"",
        ""buttonType"": ""submit"",
        ""widget"": ""button"",
        ""allowMultiple"": true,
        ""style"": ""primary"",
        ""buttonsGroups"": [
            {
            ""id"": ""reset_button_initial"",
            ""name"": ""defaultFormreset"",
            ""type"": ""reset"",
            ""label"": ""Reset"",
            ""buttonType"": ""reset"",
            ""widget"": ""button"",
            ""style"": ""error"",
            ""disabled"": false
            },
            {
            ""label"": ""Submit"",
            ""type"": ""submit"",
            ""style"": ""primary"",
            ""iconCss"": """",
            ""iconPosition"": ""Left"",
            ""disabled"": false
            }
        ],
        ""gap"": ""16px""
        }
    },
    ""layout"": [
        {
        ""type"": ""field"",
        ""propertyId"": ""emailAddress""
        },
        {
        ""type"": ""field"",
        ""propertyId"": ""password""
        },
        {
        ""type"": ""field"",
        ""propertyId"": ""rememberMe""
        },
        {
        ""type"": ""field"",
        ""propertyId"": ""submit""
        }
    ],
    ""settings"": {
        ""name"": ""Untitled Form""
    }
    }";
}

{% endhighlight %}
{% endtabs %}

## Adding custom click actions

A plain click button is a field in `properties` with `buttonType: "button"`. Use it for any custom logic that should run when the button is clicked.

```json
{
  "cancel": {
    "id": "cancel_button_initial",
    "name": "defaultFormcancel",
    "type": "button",
    "label": "Cancel",
    "buttonType": "button",
    "widget": "button",
    "style": "primary",
    "disabled": false
  }
}
```
When the user clicks a `buttonType: "button"` button, the renderer raises the `OnButtonClick` event.

| Member | Type | Description |
| --- | --- | --- |
| `Id` | `string?` | The identifier of the clicked button, when available. |
| `Label` | `string?` | The button's display text, when available. |
| `Event` | `object?` | The event arguments supplied by the clicked button, when available. |

The following example renders a Form Renderer with email, password, and remember-me fields, along with a custom click button. When the user clicks **Cancel**, the `OnButtonClick` event is raised with the button's name, label, and the original click event:

{% tabs %}
{% highlight razor %}

<SfFormRenderer Schema="@ActiveSchema">
    <FormRendererEvents OnButtonClick="HandleButtonClick"></FormRendererEvents>
</SfFormRenderer>

@code {
    private void HandleButtonClick(FormRendererButtonClickEventArgs args)
    {
        Console.WriteLine($"{args}");
    }
    private string contactFormSchema = @"
    {
        ""version"": ""0.1.0"",
        ""properties"": {
            ""emailAddress"": {
            ""id"": ""textbox_1792584735912_973"",
            ""name"": ""emailAddress"",
            ""type"": ""string"",
            ""label"": ""Email Address"",
            ""textboxType"": ""email"",
            ""required"": true,
            ""widget"": ""textbox"",
            ""labelPosition"": ""top""
            },
            ""password"": {
            ""id"": ""textbox_1792584735912_500"",
            ""name"": ""password"",
            ""type"": ""string"",
            ""label"": ""Password"",
            ""textboxType"": ""password"",
            ""required"": true,
            ""minLength"": 6,
            ""widget"": ""textbox"",
            ""labelPosition"": ""top""
            },
            ""rememberMe"": {
            ""id"": ""checkbox_1792584735912_491"",
            ""name"": ""remember"",
            ""type"": ""boolean"",
            ""label"": ""Remember Me"",
            ""widget"": ""checkbox""
            },
            ""submit"": {
            ""id"": ""default-submit-button"",
            ""name"": ""defaultSubmit"",
            ""type"": ""button"",
            ""label"": ""Submit"",
            ""buttonType"": ""submit"",
            ""widget"": ""button"",
            ""allowMultiple"": true,
            ""style"": ""primary"",
            ""buttonsGroups"": [
                {
                ""label"": ""Cancel"",
                ""type"": ""button"",
                ""style"": ""error"",
                ""iconCss"": """",
                ""iconPosition"": ""Left"",
                ""disabled"": false
                },
                {
                ""label"": ""Submit"",
                ""type"": ""submit"",
                ""style"": ""primary"",
                ""iconCss"": """",
                ""iconPosition"": ""Left"",
                ""disabled"": false
                }
            ],
            ""gap"": ""16px""
            }
        },
        ""layout"": [
            {
            ""type"": ""field"",
            ""propertyId"": ""emailAddress""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""password""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""rememberMe""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""submit""
            }
        ],
        ""settings"": {
            ""name"": ""Untitled Form""
        }
    }";
}

{% endhighlight %}
{% endtabs %}

## Detecting field changes

When the value of any field changes, the renderer raises the `OnChange` event. Typing into the `email` or `password` field, picking a date, toggling a switch, picking a value from a dropdown, and program-driven changes from expression evaluation all raise it.

| Member | Type | Description |
| --- | --- | --- |
| `Field` | `string?` | The unique name / identifier of the changed field. |
| `Value` | `object?` | The new value of the field. The type matches the field's `type`: `string` for text-like widgets, `number` for numeric widgets, `boolean` for checkbox / switch, and `any[]` for `multiselect` / `checkboxGroup`. |


`OnChange` is **not** fired for layout-only nodes (`panel`, `table`, `tabs`, `card`) or for presentation-only widgets like `staticHtml` and `message`. Buttons do not raise `OnChange` — clicking them raises `OnSubmit`, `OnButtonClick`, or nothing (for reset).

When a value changes, the renderer:

1. Updates the value of that field in the form state.
2. Re-evaluates every `expressionValue` that references that field.
3. Re-runs any `customValidation` rules that depend on the field.
4. Emits the `OnChange` event with `{ Field, Value }`.

The following example renders a Form Renderer with textbox and checkbox fields. Whenever the value of any field changes, the `OnChange` event is raised with the changed field's name, label, and new value:

{% tabs %}
{% highlight razor %}

<SfFormRenderer Schema="@ActiveSchema">
    <FormRendererEvents OnChange="HandleChange"></FormRendererEvents>
</SfFormRenderer>

@code {
    private void HandleChange(FormRendererChangeEventArgs args)
    {
        Console.WriteLine(args);
    }
    private string ActiveSchema = @"
    {
        ""version"": ""0.1.0"",
        ""properties"": {
            ""emailAddress"": {
            ""id"": ""textbox_1785491685456_167"",
            ""name"": ""emailAddress"",
            ""type"": ""string"",
            ""label"": ""Email Address"",
            ""textboxType"": ""email"",
            ""required"": true,
            ""widget"": ""textbox""
            },
            ""password"": {
            ""id"": ""textbox_1785491685456_537"",
            ""name"": ""password"",
            ""type"": ""string"",
            ""label"": ""Password"",
            ""textboxType"": ""password"",
            ""required"": true,
            ""minLength"": 6,
            ""widget"": ""textbox""
            },
            ""rememberMe"": {
            ""id"": ""checkbox_1785491685456_262"",
            ""name"": ""rememberMe"",
            ""type"": ""boolean"",
            ""label"": ""Remember Me"",
            ""widget"": ""checkbox""
            }
        },
        ""layout"": [
            {
            ""type"": ""field"",
            ""propertyId"": ""emailAddress""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""password""
            },
            {
            ""type"": ""field"",
            ""propertyId"": ""rememberMe""
            }
        ],
        ""settings"": {
            ""name"": ""Untitled Form""
        }
    }";
}

{% endhighlight %}
{% endtabs %}

## Customizing the form once the control is rendered

In Blazor, use the component lifecycle method `OnAfterRender` for one-time setup after the component has rendered:

{% tabs %}
{% highlight razor %}

@code {
    protected override void OnAfterRender(bool firstRender)
    {
        if (firstRender)
        {
            Console.WriteLine("The form has rendered.");
        }
    }
}

{% endhighlight %}
{% endtabs %}
