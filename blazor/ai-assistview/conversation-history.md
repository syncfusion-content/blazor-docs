---
layout: post
title: Conversation History in Blazor AI AssistView | Syncfusion®
description: Learn how to enable, bind, persist, branch and export conversation history in the Syncfusion Blazor AI AssistView component.
platform: Blazor
control: AI AssistView
documentation: ug
---

# Conversation History in Blazor AI AssistView

The AI AssistView component can keep a list of saved conversations and show them in a history panel. Users can start a new conversation, switch between saved conversations, and rename, pin, archive or delete them. Your application owns the stored data, so conversations can be loaded from and saved to any store.

Refer to the [Conversation History demo](https://blazor.syncfusion.com/demos/ai-assistview/conversation-history?theme=fluent2) for a live example.


## Enable conversation history

Use the [ShowConversationHistory](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ShowConversationHistory) property to show the conversation history panel. By default, this property is `false`. Hiding the panel does not remove the conversations from the [ConversationHistory](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationHistory) collection.

## Bind conversations

Use the [ConversationHistory](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationHistory) property to provide the saved conversations as a `List<AssistViewConversation>`. The component updates the active item as prompts and responses are added. Temporary conversations are not added to this collection.

Each [AssistViewConversation](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewConversation.html) has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `Id` | `string` | Unique identifier of the conversation. |
| `Title` | `string` | Title shown in the history panel. |
| `Time` | `string` | Last activity time in ISO 8601 format. |
| `IsPinned` | `bool` | Pins the conversation in the history panel. Default is `false`. |
| `IsArchived` | `bool` | Marks the conversation as archived. Archived conversations stay in the collection and can be restored. Default is `false`. |
| `Prompts` | `List<AssistViewPrompt>` | Prompts and responses on the active path of the conversation. |

Use the [ActiveConversationId](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ActiveConversationId) property to get the `Id` of the open conversation. It is empty when no saved conversation is active. The property supports two-way binding through the [ActiveConversationIdChanged](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ActiveConversationIdChanged) event, which is raised after a conversation is created, selected or cleared.

> Changing `ActiveConversationId` in code does not open a conversation. Use the [SelectConversationAsync](#selecting-a-conversation-from-code) method to open one.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 450px; width: 750px;">
    <SfAIAssistView ShowConversationHistory="true"
                    ConversationHistory="@conversations"
                    @bind-ActiveConversationId="@activeConversationId"
                    PromptRequested="@PromptRequest">
    </SfAIAssistView>
</div>


@code {
    private string activeConversationId = "chat-1";
    private List<AssistViewConversation> conversations = new List<AssistViewConversation>()
    {
        new AssistViewConversation()
        {
            Id = "chat-1",
            Title = "What is AI?",
            Time = DateTime.UtcNow.AddHours(-2).ToString("O"),
            Prompts = new List<AssistViewPrompt>()
            {
                new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence, enabling machines to mimic human intelligence." }
            }
        },
        new AssistViewConversation()
        {
            Id = "chat-2",
            Title = "Release notes",
            Time = DateTime.UtcNow.AddDays(-1).ToString("O"),
            IsPinned = true,
            Prompts = new List<AssistViewPrompt>()
            {
                new AssistViewPrompt() { Prompt = "Summarize the release notes.", Response = "The release adds conversation history, citations, quoting and feedback." }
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

![Blazor AI AssistView Conservation History](./images/ai-assistview-Conservation-History.webp)

## Manage conversations

The history panel lets users manage the saved conversations:

* **New conversation**: starts an empty conversation and raises `ConversationChanged` with the action `created`.
* **Select**: opens a saved conversation and restores its prompts and responses. The current conversation is saved first.
* **Rename, pin, archive and delete**: update the conversation in the `ConversationHistory` collection.
* **Delete all**: removes every saved conversation and starts a new empty one.

## Events

The following events are raised for the history actions. Each event receives an [AssistViewConversationEventArgs](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewConversationEventArgs.html).

| Event | Raised when |
|-------|-------------|
| [ConversationChanged](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationChanged) | A conversation is created, selected, renamed, pinned, archived or deleted. `Action` holds `created`, `selected`, `renamed`, `pinned`, `archived` or `deleted`. |
| [ConversationSave](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationSave) | A conversation is ready to be stored: after each prompt and response, and after a rename, pin, archive or undo of a delete. `Conversation` holds the data to store. |
| [ConversationsCleared](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationsCleared) | Every conversation is deleted. No arguments are passed. |
| [ConversationForked](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ConversationForked) | A conversation is branched into a new conversation. |

The `AssistViewConversationEventArgs` class has the following properties:

| Property | Type | Description |
|----------|------|-------------|
| `Action` | `string?` | The history action. It is not set for `ConversationSave` and `ConversationForked`. |
| `Conversation` | `AssistViewConversation?` | The conversation to persist. Set for `ConversationSave`. |
| `ConversationId` | `string` | Identifier of the conversation related to the event. |
| `Title` | `string` | Title of the conversation. |
| `IsPinned` | `bool?` | Pinned state. Set when `Action` is `pinned`. |
| `IsArchived` | `bool?` | Archived state. Set when `Action` is `archived`. |
| `SourceConversationId` | `string?` | Identifier of the branched conversation. Set for `ConversationForked`. |
| `MessageId` | `string?` | Identifier of the message where the branch ends. Set for `ConversationForked`. |

The following example stores the conversations in memory and logs the other events.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 450px; width: 750px;">
    <SfAIAssistView ShowConversationHistory="true"
                    ConversationHistory="@conversations"
                    ConversationChanged="@OnConversationChanged"
                    ConversationSave="@OnConversationSave"
                    ConversationsCleared="@OnConversationsCleared"
                    PromptRequested="@PromptRequest">
    </SfAIAssistView>
</div>

<ul>
    @foreach (var entry in log)
    {
        <li>@entry</li>
    }
</ul>

@code {
    private List<AssistViewConversation> conversations = new List<AssistViewConversation>();
    private Dictionary<string, AssistViewConversation> store = new Dictionary<string, AssistViewConversation>();
    private List<string> log = new List<string>();

    private void OnConversationChanged(AssistViewConversationEventArgs args)
    {
        log.Add($"{args.Action}: {args.ConversationId} ({args.Title})");
    }

    private void OnConversationSave(AssistViewConversationEventArgs args)
    {
        if (args.Conversation != null)
        {
            store[args.Conversation.Id] = args.Conversation;
            log.Add($"saved: {args.Conversation.Id}");
        }
    }

    private void OnConversationsCleared()
    {
        store.Clear();
        log.Add("all conversations cleared");
    }

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}

```

## Methods

### Selecting a conversation from code

Use the [SelectConversationAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_SelectConversationAsync_System_String_) method to open a saved conversation by its `Id`. An unknown or already active identifier is ignored. The method saves the current conversation and raises `ConversationChanged` with the action `selected`.

### Deleting all conversations

Use the [DeleteAllConversationsAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_DeleteAllConversationsAsync) method to remove every saved conversation. It raises `ConversationsCleared` and then starts a new empty conversation. Clearing the `ConversationHistory` collection directly does not raise this event.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 450px; width: 750px;">
    <button @onclick="OpenSecond">Open "Release notes"</button>
    <button @onclick="DeleteAll">Delete all</button>
    <SfAIAssistView @ref="assistView"
                    ShowConversationHistory="true"
                    ConversationHistory="@conversations"
                    PromptRequested="@PromptRequest">
    </SfAIAssistView>
</div>

@code {
    private SfAIAssistView assistView;
    private List<AssistViewConversation> conversations = new List<AssistViewConversation>()
    {
        new AssistViewConversation() { Id = "chat-1", Title = "What is AI?", Time = DateTime.UtcNow.ToString("O"),
            Prompts = new List<AssistViewPrompt>() { new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence." } } },
        new AssistViewConversation() { Id = "chat-2", Title = "Release notes", Time = DateTime.UtcNow.ToString("O"),
            Prompts = new List<AssistViewPrompt>() { new AssistViewPrompt() { Prompt = "Summarize the release notes.", Response = "The release adds conversation history." } } }
    };

    private async Task OpenSecond()
    {
        await assistView.SelectConversationAsync("chat-2");
    }

    private async Task DeleteAll()
    {
        await assistView.DeleteAllConversationsAsync();
    }

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}

```

## Conversation branching

Use the [AllowConversationBranching](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AllowConversationBranching) property to let users create a new conversation from a message. By default, this property is `true`. A branch action appears beneath a completed assistant response. Choosing it creates a new conversation that contains the active path through that message and raises `ConversationForked`. When the property is `false`, the branching UI is hidden and `ConversationForked` is not raised.

The following methods work with branches:

| Method | Description |
|--------|-------------|
| [ForkConversationAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_ForkConversationAsync_System_String_) | Creates a new conversation up to the specified message identifier, or up to the latest message when no identifier is passed. It returns the new conversation `Id`, or `null` when the branch cannot be created, for example while a response is streaming. |
| [GetBranches](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_GetBranches) | Returns the selectable response branches of the active conversation as a `List<AssistViewBranchInfo>`. The list is empty when there are no prompts. |
| [OpenBranchListAsync](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_OpenBranchListAsync_System_String_) | Opens the branch picker for the specified prompt identifier, or for the latest prompt when no identifier is passed. |

Each [AssistViewBranchInfo](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.AssistViewBranchInfo.html) has `LastPromptId`, `Prompt`, `Preview`, `Length`, `UpdatedAt` and `Active` properties.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 450px; width: 750px;">
    <button @onclick="Fork">Fork conversation</button>
    <button @onclick="ShowBranches">Open branch list</button>
    <SfAIAssistView @ref="assistView"
                    ShowConversationHistory="true"
                    AllowConversationBranching="true"
                    ConversationHistory="@conversations"
                    ActiveConversationId="chat-1"
                    ConversationForked="@OnConversationForked"
                    PromptRequested="@PromptRequest">
    </SfAIAssistView>
</div>

<p>@message</p>

@code {
    private SfAIAssistView assistView;
    private string message = string.Empty;
    private List<AssistViewConversation> conversations = new List<AssistViewConversation>()
    {
        new AssistViewConversation() { Id = "chat-1", Title = "What is AI?", Time = DateTime.UtcNow.ToString("O"),
            Prompts = new List<AssistViewPrompt>() { new AssistViewPrompt() { Prompt = "What is AI?", Response = "AI stands for Artificial Intelligence." } } }
    };

    private async Task Fork()
    {
        string newId = await assistView.ForkConversationAsync();
        message = newId == null ? "The branch cannot be created." : $"New conversation: {newId}";
    }

    private async Task ShowBranches()
    {
        message = $"Branches: {assistView.GetBranches().Count}";
        await assistView.OpenBranchListAsync();
    }

    private void OnConversationForked(AssistViewConversationEventArgs args)
    {
        message = $"Branched {args.ConversationId} from {args.SourceConversationId} at {args.MessageId}";
    }

    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}

```

## Export conversations

Use the [AllowConversationExport](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AllowConversationExport) property to show or hide the export menu in the header. By default, this property is `true`. When it is `false`, the export action is hidden and the saved conversations are not changed.

## Temporary chat

Use the [AllowTemporaryChat](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.InteractiveChat.SfAIAssistView.html#Syncfusion_Blazor_InteractiveChat_SfAIAssistView_AllowTemporaryChat) property to let users start a temporary conversation from the header. By default, this property is `true`. A temporary conversation is not added to `ConversationHistory` and is discarded when another conversation is opened.

```cshtml

@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 450px; width: 750px;">
    <SfAIAssistView ShowConversationHistory="true"
                    AllowConversationExport="false"
                    AllowTemporaryChat="false"
                    PromptRequested="@PromptRequest">
    </SfAIAssistView>
</div>

@code {
    private async Task PromptRequest(AssistViewPromptRequestedEventArgs args)
    {
        await Task.Delay(500);
        args.Response = "This is a fixed reply. Connect the component to your AI service to generate real responses.";
    }
}

```
