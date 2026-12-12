---
layout: post
title: Sources and Citations in Blazor AI AssistView | Syncfusion®
description: Learn how to show citation chips and a sources list for responses in the Syncfusion Blazor AI AssistView component.
platform: Blazor
control: AI AssistView
documentation: ug
---

# Sources and Citations in Blazor AI AssistView

Use the [Sources](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewPrompt.html#Syncfusion_Blazor_InteractiveChat_AssistViewPrompt_Sources) property of a prompt to attach the sources that a response cites. In the response text, write a number in square brackets, such as `[1]`, to cite a source. The marker is rendered as a citation chip that shows the source domain. Hovering or clicking the chip opens a preview with the title, link and snippet of the source. When a prompt has sources and the response is complete, a **Sources** button below the response lists all sources.

Each [AssistViewSource](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewSource.html) has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `Title` | `string?` | Title shown in the citation chip and the sources list. |
| `Url` | `string?` | Link of the source. |
| `Domain` | `string?` | Domain shown on the chip. The host of `Url` is used when it is empty. |
| `Snippet` | `string?` | Excerpt shown in the preview and the sources list. |
| `Index` | `int?` | One-based citation number. The position in the list is used when it is not set. |

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 400px; width: 650px;">
    <SfAIAssistView Prompts="@prompts" PromptRequested="@PromptRequest"></SfAIAssistView>
</div>

@code {
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt()
        {
            Prompt = "What is Blazor?",
            Response = "Blazor is a .NET web framework that runs C# in the browser or on the server [1]. Components are reusable UI building blocks [2].",
            Sources = new List<AssistViewSource?>()
            {
                new AssistViewSource() { Title = "Blazor overview", Url = "https://learn.microsoft.com/aspnet/core/blazor", Domain = "learn.microsoft.com", Snippet = "Blazor lets you build interactive web UIs using C# instead of JavaScript.", Index = 1 },
                new AssistViewSource() { Title = "Blazor components", Url = "https://learn.microsoft.com/aspnet/core/blazor/components", Domain = "learn.microsoft.com", Snippet = "A component is a self-contained chunk of UI.", Index = 2 }
            }
        }
    };

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}

```

![Blazor AI AssistView Show Citation](./images/ai-assistview-show-citations.webp)

## Show or hide citations

Use the [ShowCitations](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ShowCitations) property to show or hide the citation chips and the **Sources** button. By default, this property is `true`. Set it to `false` to hide them.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 400px; width: 650px;">
    <SfAIAssistView ShowCitations="false" Prompts="@prompts" PromptRequested="@PromptRequest"></SfAIAssistView>
</div>

@code {
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt()
        {
            Prompt = "What is Blazor?",
            Response = "Blazor is a .NET web framework that runs C# in the browser or on the server [1].",
            Sources = new List<AssistViewSource?>()
            {
                new AssistViewSource() { Title = "Blazor overview", Url = "https://learn.microsoft.com/aspnet/core/blazor", Domain = "learn.microsoft.com", Snippet = "Blazor lets you build interactive web UIs using C# instead of JavaScript.", Index = 1 }
            }
        }
    };

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}

```
