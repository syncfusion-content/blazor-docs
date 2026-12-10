---
layout: post
title: Events in Blazor AI AssistView | Syncfusion®
description: Handle Blazor AI AssistView events like Created and PromptRequested to trigger actions when component loads or user submits a prompt.
platform: Blazor
control: AI AssistView
documentation: ug
---

# Events in Blazor AI AssistView

This section describes the AI AssistView events that will be triggered when appropriate actions are performed. The following events are available in the AI AssistView component.

## Created

The AI AssistView component triggers the [Created](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_Created) event when the component rendering is completed.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView Created="Created" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void Created()
    {
        // Your required action here
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## PromptRequested

The [PromptRequested](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_PromptRequested) event is triggered when the prompt request is made in the AI AssistView component.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## PromptChanged

The [PromptChanged](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_PromptChanged) event is triggered when the prompt text is changed in the AI AssistView component.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView PromptChanged="PromptChange" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void PromptChange()
    {
        // Your required action here
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## ActiveConversationIdChanged

The [ActiveConversationIdChanged](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ActiveConversationIdChanged) event is triggered when the active conversation identifier changes, after a conversation is created, selected or cleared. The event argument is the new identifier, or an empty string when no saved conversation is active. Use `@bind-ActiveConversationId` for two-way binding.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView ShowConversationHistory="true" ActiveConversationId="@activeId" ActiveConversationIdChanged="OnActiveConversationIdChanged" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private string activeId = string.Empty;
    private void OnActiveConversationIdChanged(string id)
    {
        activeId = id;
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## ConversationChanged

The [ConversationChanged](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationChanged) event is triggered when a conversation is created, selected, renamed, pinned, archived or deleted. The [AssistViewConversationEventArgs](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewConversationEventArgs.html) argument provides the following properties.

| Property | Description |
|----------|-------------|
| `Action` | The action: `created`, `selected`, `renamed`, `pinned`, `archived` or `deleted`. |
| `ConversationId` | Identifier of the conversation. |
| `Title` | Title of the conversation. |
| `IsPinned` | Pinned state. Set when `Action` is `pinned`. |
| `IsArchived` | Archived state. Set when `Action` is `archived`. |

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView ShowConversationHistory="true" ConversationChanged="OnConversationChanged" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void OnConversationChanged(AssistViewConversationEventArgs args)
    {
        Console.WriteLine($"{args.Action}: {args.ConversationId}");
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## ConversationSave

The [ConversationSave](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationSave) event is triggered when a conversation is ready to be stored: after each prompt and response, and after a rename, pin, archive or undo of a delete. The `Conversation` property of the [AssistViewConversationEventArgs](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewConversationEventArgs.html) holds the conversation to store. The `Action` property is not set.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView ShowConversationHistory="true" ConversationSave="OnConversationSave" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private Dictionary<string, AssistViewConversation> store = new Dictionary<string, AssistViewConversation>();
    private void OnConversationSave(AssistViewConversationEventArgs args)
    {
        if (args.Conversation != null)
        {
            store[args.Conversation.Id] = args.Conversation;
        }
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## ConversationsCleared

The [ConversationsCleared](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationsCleared) event is triggered when every conversation is deleted, for example by the [DeleteAllConversationsAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_DeleteAllConversationsAsync) method. The event has no arguments. Deleting a single conversation raises `ConversationChanged` with the action `deleted` instead.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView ShowConversationHistory="true" ConversationsCleared="OnConversationsCleared" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void OnConversationsCleared()
    {
        // Your required action here
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## ConversationForked

The [ConversationForked](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationForked) event is triggered after a conversation is branched into a new conversation. The [AssistViewConversationEventArgs](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewConversationEventArgs.html) argument provides the following properties. The event is not raised when `AllowConversationBranching` is `false`.

| Property | Description |
|----------|-------------|
| `ConversationId` | Identifier of the new conversation. |
| `SourceConversationId` | Identifier of the conversation that was branched. |
| `MessageId` | Identifier of the message where the branch ends. |

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView ShowConversationHistory="true" AllowConversationBranching="true" ConversationForked="OnConversationForked" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void OnConversationForked(AssistViewConversationEventArgs args)
    {
        Console.WriteLine($"Branched {args.ConversationId} from {args.SourceConversationId} at {args.MessageId}");
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## QuoteAdded

The [QuoteAdded](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_QuoteAdded) event is triggered when the user selects text in a response and clicks the quote button or presses <kbd>Alt</kbd> + <kbd>Q</kbd>. The [QuoteAddedEventArgs](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.QuoteAddedEventArgs.html) argument provides the following properties.

| Property | Description |
|----------|-------------|
| `QuotedText` | The text selected by the user. |
| `MessageId` | Identifier of the message that contains the quoted text. |
| `CharacterCount` | Number of characters in the quoted text. |

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView QuoteAdded="OnQuoteAdded" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void OnQuoteAdded(QuoteAddedEventArgs args)
    {
        Console.WriteLine($"{args.CharacterCount} characters quoted from {args.MessageId}");
    }
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}
```

## OnAttachmentUploadReady

The [OnAttachmentUploadReady](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_OnAttachmentUploadReady) event is triggered before the attached files upload begins in the AI AssistView

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView OnAttachmentUploadReady="OnAttachmentUploadReady" AttachmentSettings="attachmentSettings" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void OnAttachmentUploadReady(AttachmentUploadReadyEventArgs args)
    {
        // Your required action here
    }
    private AssistViewAttachmentSettings attachmentSettings = new AssistViewAttachmentSettings()
    {
        Enable = true,
        SaveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Save",
        RemoveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Remove"
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## AttachmentUploadSuccess

The [AttachmentUploadSuccess](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AttachmentUploadSuccess) event is triggered when the attached file is successfully uploaded in the AI AssistView.

```cshtml

@using Syncfusion.Blazor.InteractiveChat
@using Syncfusion.Blazor.Inputs

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView AttachmentUploadSuccess="AttachmentUploadSuccess" AttachmentSettings="attachmentSettings" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void AttachmentUploadSuccess(SuccessEventArgs args)
    {
        // Your required action here
    }
    private AssistViewAttachmentSettings attachmentSettings = new AssistViewAttachmentSettings()
    {
        Enable = true,
        SaveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Save",
        RemoveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Remove"
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## AttachmentUploadFailed

The [AttachmentUploadFailed](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AttachmentUploadFailed) event is triggered when the attached file upload fails in the AI AssistView.

```cshtml

@using Syncfusion.Blazor.InteractiveChat
@using Syncfusion.Blazor.Inputs

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView AttachmentUploadFailed="AttachmentUploadFailed" AttachmentSettings="attachmentSettings" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void AttachmentUploadFailed(FailureEventArgs args)
    {
        // Your required action here
    }
    private AssistViewAttachmentSettings attachmentSettings = new AssistViewAttachmentSettings()
    {
        Enable = true,
        SaveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Save",
        RemoveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Remove"
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## AttachmentRemoved

The [AttachmentRemoved](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AttachmentRemoved) event is triggered when an attached file is removed in the AI AssistView.

```cshtml

@using Syncfusion.Blazor.InteractiveChat
@using Syncfusion.Blazor.Inputs

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView AttachmentRemoved="AttachmentRemoved" AttachmentSettings="attachmentSettings" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void AttachmentRemoved(RemovingEventArgs args)
    {
        // Your required action here
    }
    private AssistViewAttachmentSettings attachmentSettings = new AssistViewAttachmentSettings()
    {
        Enable = true,
        SaveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Save",
        RemoveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Remove"
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## AttachmentRemoving

The [AttachmentRemoving](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AttachmentRemoving) event is triggered when an attached file is being removed in the AI AssistView.

```cshtml

@using Syncfusion.Blazor.InteractiveChat
@using Syncfusion.Blazor.Inputs

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView AttachmentRemoving="AttachmentRemoving" AttachmentSettings="attachmentSettings" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void AttachmentRemoving(AttachmentRemovingEventArgs args)
    {
        // Your required action here
    }
    private AssistViewAttachmentSettings attachmentSettings = new AssistViewAttachmentSettings()
    {
        Enable = true,
        SaveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Save",
        RemoveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Remove"
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```

## AttachmentClick

The [AttachmentClick](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AttachmentClick) event is triggered when an attached file is clicked in the AI AssistView.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 350px; width: 650px;">
    <SfAIAssistView AttachmentClick="OnAttachmentClick" AttachmentSettings="attachmentSettings" PromptRequested="PromptRequest"></SfAIAssistView>
</div>

@code {
    private void OnAttachmentClick(AttachmentClickEventArgs args)
    {
        // Your required action here
    }
    private AssistViewAttachmentSettings attachmentSettings = new AssistViewAttachmentSettings()
    {
        Enable = true,
        SaveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Save",
        RemoveUrl = "https://blazor.syncfusion.com/services/production/api/FileUploader/Remove"
    };
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(1000);
        var defaultResponse = "For real-time prompt processing, connect the AI AssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services. Ensure you obtain the necessary API credentials to authenticate and enable seamless integration.";
        args.Response = defaultResponse;
    }
}
```
