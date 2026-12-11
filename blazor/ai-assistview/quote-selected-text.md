---
layout: post
title: Quote Selected Text in Blazor AI AssistView | Syncfusion®
description: Learn how to quote selected response text in the next prompt and handle the QuoteAdded event in the Syncfusion Blazor AI AssistView component.
platform: Blazor
control: AI AssistView
documentation: ug
---

# Quote Selected Text in Blazor AI AssistView

Users can quote part of a response in their next prompt. When text is selected in a response, a floating quote button appears next to the selection. Clicking the button, or pressing <kbd>Alt</kbd> + <kbd>Q</kbd>, adds the selected text as a quote preview above the prompt input. The preview can be removed before the prompt is sent. When the prompt is submitted, the quoted text is sent with it.

The [QuoteAdded](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_QuoteAdded) event is triggered when the quote is added. Its [QuoteAddedEventArgs](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.QuoteAddedEventArgs.html) has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `QuotedText` | `string` | The text selected by the user. |
| `MessageId` | `string` | Identifier of the message that contains the quoted text. |
| `CharacterCount` | `int` | Number of characters in the quoted text. |

The quoted text is available as the `Quote` property of the `AssistViewPromptRequestedEventArgs` in the [PromptRequested](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_PromptRequested) event, and as the `Quote` property of the prompt in the `Prompts` collection.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 400px; width: 650px;">
    <SfAIAssistView Prompts="@prompts" QuoteAdded="@OnQuoteAdded" PromptRequested="@PromptRequest"></SfAIAssistView>
</div>

<p>@status</p>

@code {
    private string status = "Select text in the response and press Alt+Q.";
    private List<AssistViewPrompt> prompts = new List<AssistViewPrompt>()
    {
        new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence, enabling machines to mimic human intelligence for tasks such as learning, problem-solving, and decision-making." }
    };

    private void OnQuoteAdded(QuoteAddedEventArgs args)
    {
        status = $"Quoted {args.CharacterCount} characters: {args.QuotedText}";
    }

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = string.IsNullOrEmpty(args.Quote)
            ? "This is a fixed reply."
            : $"You quoted: {args.Quote}";
    }
}

```

![Blazor AI AssistView Quote selected text](./images/ai-assistview-Qutoted-Text.webp)
