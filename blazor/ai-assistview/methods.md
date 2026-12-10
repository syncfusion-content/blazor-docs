---
layout: post
title: Methods in Blazor AI AssistView | Syncfusion®
description: Execute prompts dynamically in Blazor AI AssistView using ExecutePromptAsync method to trigger PromptRequested event callbacks.
platform: Blazor
control: AI AssistView
documentation: ug
---

# Methods in Blazor AI AssistView

The following methods are available in the AI AssistView component. Get a reference to the component with `@ref` to call them.

## Executing prompt

You can use the [ExecutePromptAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ExecutePromptAsync_System_String_) method to execute the prompts dynamically in the AI AssistView. It accepts prompts as string values, which triggers the [PromptRequested](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_PromptRequested) event and performs the callback actions.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button id="executePrompt" @onclick="GenerateContent">Execute Prompt</button>
    <SfAIAssistView @ref="AIAssist" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private SfAIAssistView AIAssist;
    private async Task GenerateContent()
    {
        await AIAssist.ExecutePromptAsync("What is the current temperature?");
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
<style>
    #executePrompt {
        margin-bottom: 10px;
        border: none;
        border-radius: 4px;
        padding: 5px 10px;
    }
</style>
```

## ScrollToBottomAsync

You can use the [ScrollToBottomAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ScrollToBottomAsync) method to scroll the AI AssistView to the latest content. The method has no effect while auto-scroll is paused because the user scrolled up.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button @onclick="ScrollToLatest">Scroll to bottom</button>
    <SfAIAssistView @ref="AIAssist" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private SfAIAssistView AIAssist;
    private async Task ScrollToLatest()
    {
        await AIAssist.ScrollToBottomAsync();
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## SelectConversationAsync

You can use the [SelectConversationAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_SelectConversationAsync_System_String_) method to open a saved conversation by its `Id`. An unknown or already active identifier is ignored. The method saves the current conversation and triggers the `ConversationChanged` event with the action `selected`.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button @onclick="OpenConversation">Open conversation</button>
    <SfAIAssistView @ref="AIAssist" ShowConversationHistory="true" ConversationHistory="@conversations" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private SfAIAssistView AIAssist;
    private List<AssistViewConversation> conversations = new List<AssistViewConversation>()
    {
        new AssistViewConversation() { Id = "chat-1", Title = "What is AI?", Time = DateTime.UtcNow.ToString("O"),
            Prompts = new List<AssistViewPrompt>() { new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence." } } }
    };
    private async Task OpenConversation()
    {
        await AIAssist.SelectConversationAsync("chat-1");
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## DeleteAllConversationsAsync

You can use the [DeleteAllConversationsAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_DeleteAllConversationsAsync) method to delete every saved conversation. It triggers the `ConversationsCleared` event and then starts a new empty conversation.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button @onclick="DeleteAll">Delete all</button>
    <SfAIAssistView @ref="AIAssist" ShowConversationHistory="true" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private SfAIAssistView AIAssist;
    private async Task DeleteAll()
    {
        await AIAssist.DeleteAllConversationsAsync();
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## ForkConversationAsync

You can use the [ForkConversationAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ForkConversationAsync_System_String_) method to create a new conversation that contains the active message path up to the specified message identifier. When no identifier is passed, the latest message is used. The method returns the new conversation `Id`, or `null` when the branch cannot be created, for example while a response is streaming. On success, the `ConversationForked` event is triggered.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button @onclick="Fork">Fork conversation</button>
    <SfAIAssistView @ref="AIAssist" ShowConversationHistory="true" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private SfAIAssistView AIAssist;
    private async Task Fork()
    {
        string newConversationId = await AIAssist.ForkConversationAsync();
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## GetBranches

You can use the [GetBranches](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_GetBranches) method to get the selectable response branches of the active conversation as a list of [AssistViewBranchInfo](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewBranchInfo.html). The list is empty when the conversation has no prompts.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button @onclick="CountBranches">Count branches</button>
    <SfAIAssistView @ref="AIAssist" ShowConversationHistory="true" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private SfAIAssistView AIAssist;
    private void CountBranches()
    {
        List<AssistViewBranchInfo> branches = AIAssist.GetBranches();
        Console.WriteLine($"Branches: {branches.Count}");
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## OpenBranchListAsync

You can use the [OpenBranchListAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_OpenBranchListAsync_System_String_) method to open the branch picker for the specified prompt identifier. When no identifier is passed, the latest prompt is used.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <button @onclick="OpenBranches">Open branch list</button>
    <SfAIAssistView @ref="AIAssist" ShowConversationHistory="true" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private SfAIAssistView AIAssist;
    private async Task OpenBranches()
    {
        await AIAssist.OpenBranchListAsync();
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```