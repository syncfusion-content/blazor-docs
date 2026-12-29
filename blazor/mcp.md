---
layout: post
title: Syncfusion Blazor MCP Server | AI Coding Assistant
description: Accelerate Blazor development with the Syncfusion Blazor MCP Server. Access documentation, APIs, code examples, and release history in your AI-powered IDE.
platform: Blazor
control: Syncfusion Blazor MCP Server
documentation: ug
---

# Syncfusion Blazor MCP Server

Syncfusion<sup style="font-size:70%">&reg;</sup> MCP Server accelerates Blazor application development by providing deep knowledge directly in your AI-powered IDE. [Model Context Protocol](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) (MCP) integration enables quick access to documentation, [API references](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.html), and code-generation features from within the development environment.

These tools speed up development and reinforce best practices for Syncfusion component integration.

**Connection options**

- **Remote HTTPS:** Connects to the hosted Syncfusion MCP Server through a Streamable HTTP endpoint.
- **STDIO:** Runs the [Syncfusion.Blazor.MCP](https://www.nuget.org/packages/Syncfusion.Blazor.MCP) NuGet package locally through the MCP client configuration.

The remote HTTPS connection provides documentation search, package upgrade planning, upgrade guides, license management, and the guided upgrade prompt. The STDIO connection provides documentation search.

> The previously available **Agentic UI Builder** (`#sf_blazor_ui_builder`) has been upgraded to an **Agent skill-based experience** and is no longer part of the MCP Server. To learn more about the new **Agentic UI Builder**, see the [Agentic UI Builder documentation](https://blazor.syncfusion.com/documentation/agentic-ui-builder). The **AI Coding Assistant** (`#sf_blazor_assistant`) has been **renamed** to **search_docs** (`#search_docs`) to ensure the tool name follows MCP naming conventions.

## Key Benefits

- **Expert Component Knowledge** - Deep understanding of [145+ Blazor components](https://www.syncfusion.com/blazor-components) and their implementation patterns.
- **Unlimited Usage** - No request limits, time restrictions, or query caps.
- **Privacy-Focused** - The tools operate based on the user's query and do not store any content, data, or prompts.

## Installation

### Prerequisites

Before beginning, ensure the following prerequisites are met:

- Microsoft [.NET SDK 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) or later
- A **compatible MCP client** ([Visual Studio Code](https://code.visualstudio.com/), [Syncfusion BoldCreate](https://docs.boldcreate.ai/desktop), [Cursor](https://www.cursor.com/), [JetBrains Rider](https://www.jetbrains.com/rider/), etc.)
- An active [Syncfusion API key](https://www.syncfusion.com/account/api-key) (required for the STDIO connection)
- A **Blazor application** (existing or new). See [Quick Start](https://blazor.syncfusion.com/documentation/getting-started/blazor-web-app)
- An active Syncfusion license (any of the following):
  - [Commercial License](https://www.syncfusion.com/sales/pricing?category=ui-components)
  - [Free Community License](https://www.syncfusion.com/products/communitylicense)
  - [Free Trial](https://www.syncfusion.com/account/manage-trials/start-trials)

For the remote HTTPS connection, supported MCP clients provide browser-based OAuth sign-in. A Syncfusion API key is used for CI or headless agent access.

For the STDIO connection, the .NET SDK and an active [Syncfusion API key](https://www.syncfusion.com/account/api-key) are required.

### Getting Your API Key for STDIO

Generate the Syncfusion API key from the [API Key page](https://www.syncfusion.com/account/api-key) and store it in a `.txt` or `.key` file. The saved file will be referenced in the MCP configuration:

```json
"env": {
  "Syncfusion_API_Key_Path": "D:\\syncfusion-key.txt"
}
```

> Alternatively, the API key can also be set directly using `"Syncfusion_API_Key": "YOUR_API_KEY"` in the env configuration. Using a file path is recommended to keep the key out of source control.

### Setting Up in MCP Clients

#### Remote HTTPS connection

Create a configuration file in your project folder to connect to the hosted server. The tabs below show the configuration for each supported MCP client.

{% tabs %}
{% highlight bash tabtitle="VS Code" %}

// Create a `.vscode/mcp.json` file in your workspace:

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "type": "http",
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

// After creating or updating the file:
// 1. Save the file.
// 2. Open the Command Palette (Ctrl+Shift+P or Cmd+Shift+P on macOS).
// 3. Run: Developer: Reload Window

{% endhighlight %}
{% highlight bash tabtitle="BoldCreate" %}

// Create a `.boldcreate/mcp.json` file in the root of your workspace:

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "type": "http",
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

// After creating the file, click Start in the inline action to install the server.
// Alternatively, go to **Customize -> MCPs -> This computer** and click `Check` to discover the MCP server.

{% endhighlight %}
{% highlight bash tabtitle="Cursor" %}

// Create a `.cursor/mcp.json` file in the root directory of your project opened in Cursor.

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

{% endhighlight %}
{% highlight bash tabtitle="JetBrains Rider" %}

// Open AI Assistant chat, type /, and select Add Command.
// Click Add on the MCP settings page.
// Choose HTTP and enter the hosted MCP Server URL:

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "url": "https://mcp.syncfusion.com/mcp"
    }
  }
}

// Click OK, then click Apply. The server starts and shows Connected status.

{% endhighlight %}
{% endtabs %}

The remote server uses OAuth sign-in for supported MCP clients. The client opens a browser and connects through Google, Microsoft, or Syncfusion Identity. For CI or headless agents, generate the API key from the [Syncfusion API key](https://www.syncfusion.com/account/api-key) page and configure it with the `X-API-Key` header. API-key connections provide access to remote MCP tools, except `get_license_key` and `start_trial`, which require OAuth sign-in.

#### STDIO connection

Create a configuration file in your project folder to configure the local server for your workspace. **Replace `YOUR_API_KEY_FILE_PATH` with the path to your API key file.** The tabs below show a working configuration for each supported MCP client.

**For .NET 10 and .NET 11** :

> `dnx` is used in .NET 10 to execute .NET tools directly from NuGet without requiring a prior installation. It automatically downloads and starts the [Syncfusion.Blazor.MCP](https://www.nuget.org/packages/Syncfusion.Blazor.MCP) NuGet package when first used.

{% tabs %}
{% highlight bash tabtitle="VS Code" %}

// Create a `.vscode/mcp.json` file in your workspace:

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "type": "stdio",
      "command": "dnx",
      "args": ["Syncfusion.Blazor.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

// After creating or updating the file:
// 1. Save the file.
// 2. Open the Command Palette (Ctrl+Shift+P or Cmd+Shift+P on macOS).
// 3. Run: Developer: Reload Window
// The MCP client automatically resolves and starts the configured server.

{% endhighlight %}
{% highlight bash tabtitle="BoldCreate" %}

// For BoldCreate desktop application create a `.boldcreate/mcp.json` file in the root of your workspace:
// Add the following configuration to the opened mcp.json file and save it.

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "command": "dnx",
      "args": ["Syncfusion.Blazor.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

// Save the file. BoldCreate automatically detects the configuration and connects to the MCP server.
// Go to **Customize -> MCPs -> This computer**.
// Click `Check` to reload and discover the MCP server.

{% endhighlight %}
{% highlight bash tabtitle="Cursor" %}

// Create a `.cursor/mcp.json` file in the root directory of your project opened in Cursor.

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "command": "dnx",
      "args": ["Syncfusion.Blazor.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

{% endhighlight %}
{% highlight bash tabtitle="JetBrains Rider" %}

// In JetBrains Rider, go to `Settings -> AI -> Air -> MCP Servers`.
// The JetBrains Air MCP configuration file is located at: `C:\Users\<username>\.jetbrains\mcp\mcp.json`
// Add the following configuration to the mcpServers object in mcp.json:

{
  "mcpServers": {
    "sf-blazor-mcp": {
      "command": "dnx",
      "args": ["Syncfusion.Blazor.MCP", "--yes"],
      "env": {
        "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
        // or
        // "Syncfusion_API_Key": "YOUR_API_KEY"
      }
    }
  }
}

// After updating the file:
// 1. Save the file and reload the Your servers list.
// 2. Ensure `sf-blazor-mcp` is enabled and click OK.
// The updated configuration is applied to new AI sessions.

{% endhighlight %}
{% endtabs %}

**For .NET 8 / .NET 9 (using a local tool):**

You can install the [Syncfusion.Blazor.MCP](https://www.nuget.org/packages/Syncfusion.Blazor.MCP) NuGet package as a local tool without a global installation. For guidance on installing and managing local .NET tools, refer to the [.NET tools documentation](https://learn.microsoft.com/en-us/dotnet/core/tools/local-tools-how-to-use).

1. If the project does not already have a tool manifest, create one in the project root:

    ```bash
    dotnet new tool-manifest
    ```

    This generates a `dotnet-tools.json` file that tracks local .NET tools for the workspace.

2. Install the `Syncfusion.Blazor.MCP` NuGet package locally:

    ```bash
    dotnet tool install Syncfusion.Blazor.MCP
    ```

3. Configure the MCP client by creating or updating `.vscode/mcp.json`:

    ```json
    {
      "mcpServers": {
        "sf-blazor-mcp": {
          "type": "stdio",
          "command": "dotnet",
          "args": ["tool", "run", "syncfusion-blazor-mcp"],
          "env": {
            "Syncfusion_API_Key_Path": "YOUR_API_KEY_FILE_PATH"
            // or
            // "Syncfusion_API_Key": "YOUR_API_KEY"
          }
        }
      }
    }
    ```

4. Save the file and reload the IDE window to start the server.

### Verifying Server Discovery

**VS Code:** To verify that the MCP server is recognized by VS Code:

1. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P` on macOS).
2. Run:

    ```text
    MCP: List Servers
    ```

    or

    ```text
    MCP: Show Installed Servers
    ```

3. Confirm that `sf-blazor-mcp` appears in the list of configured MCP servers.

In VS Code, MCP servers are managed through these commands. If `sf-blazor-mcp` is listed, the server configuration has been successfully recognized. Proceed to the validation step below to confirm active communication.

**BoldCreate:** Go to **Customize -> MCPs -> This computer**, click **Check**, and confirm that `sf-blazor-mcp` appears as `Connected · 1 tool`.

**Cursor:** After creating `.cursor/mcp.json`, verify that Cursor detects and loads the Syncfusion Blazor MCP Server:

1. Open **Settings -> Customize -> MCPs** and confirm that `sf-blazor-mcp` appears in the MCP server list. If it is not listed, see [troubleshooting](#troubleshooting).
2. If the server is disabled, enable it using its toggle.
3. Verify that `search_docs` is listed among the available tools for the server.

**JetBrains:** Go to **Settings -> AI -> Air -> MCP Servers**, reload the list, and confirm that `sf-blazor-mcp` (`dnx Syncfusion.Blazor.MCP --yes`) appears under **Your servers** with its checkbox selected. Start a new session to use the server.

### Handling MCP Permission Prompts

When running an MCP tool like `search_docs` for the first time in a session, your IDE may prompt for permission to execute the tool:

```text
Allow tool from sf-blazor-mcp?

Options:
• Allow in this Session
• Skip
```

This prompt is expected MCP security behavior. Select **Allow in this Session** to proceed and allow the AI assistant to retrieve documentation and code guidance from the Syncfusion Blazor MCP server.

By default, Cursor requests approval before running an MCP tool. To review a tool call, expand the tool entry in the chat to inspect its arguments, and then approve the request. The tool does not execute until approval is granted.

In BoldCreate, running `search_docs` may display an approval prompt such as `Approve: mcp_sf_blazor_mcp_search_docs`. Select **Allow** to execute the tool.

### Validating MCP Server Functionality

After configuring the server, validate that the MCP server processes queries and returns accurate Syncfusion guidance:

1. Open your AI assistant chat window in the IDE.
2. Run the following prompt using the `search_docs` tool:

    ```text
    #search_docs Create a Syncfusion Blazor Grid with paging, sorting, and filtering enabled.
    ```

3. Confirm the following expected behavior:
    - The `search_docs` tool is invoked by the assistant.
    - An MCP permission prompt appears (if running for the first time). Select **Allow in this Session**.
    - Syncfusion-specific component code, configuration properties, and usage guidance are returned.
    - Tool activity in the chat confirms that `sf-blazor-mcp` is being queried.
    - In Cursor, the `search_docs` tool call appears in the chat with expandable details, including the arguments and response. In JetBrains Rider, the chat may display MCP tool activity indicating that the `sf-blazor-mcp` server and `search_docs` tool were used. In BoldCreate, `sf_blazor_mcp · search_docs` appears after you approve the tool call. If no MCP tool activity appears, the response may not have used the MCP server.

## Available Tools

The remote HTTPS connection provides the following tools and prompt:

| Name | Type | Description |
|---|---|---|
| `search_docs` | Tool | Searches official documentation, API references, and samples for component guidance and troubleshooting. |
| `get_upgrade_versions` | Tool | Detects the project's Syncfusion package versions and identifies valid upgrade targets and the steps required to reach them. |
| `get_upgrade_guide` | Tool | Reviews features, fixes, and breaking changes between two versions, filtered for the components used in the project. |
| `get_license_key` | Tool | Checks the signed-in user's Syncfusion license for the packages used in the project and provides a secure activation reference. |
| `start_trial` | Tool | Starts a one-month Syncfusion trial after the user reviews and accepts the license agreement. |
| `upgrade_syncfusion` | Prompt | Provides the guided migration and upgrade workflow from version discovery through implementation. |

The STDIO connection provides documentation search:

| Tool | Description |
|---|---|
| `search_docs` | Searches official documentation, API references, samples, and troubleshooting guidance. |

## Guided Version Upgrade

The `upgrade_syncfusion` prompt takes no arguments and guides a project upgrade from version discovery through implementation. It first examines the project dependencies to identify the platform and current Syncfusion version, then uses the user's request to determine the target version. If the user has not specified a target, it presents the available options and asks them to choose rather than selecting one silently.

The prompt then prepares a migration plan, including the release steps and the relevant code and package changes. It presents the plan for the user's approval and waits. It proceeds with the upgrade only after the user approves; for upgrades spanning multiple major versions, it requests approval one major-version step at a time. Immediately before the first installation, it records the project's build, type-check, and lint baseline, then stops if later checks reveal failures that were not present in the baseline.

### How to use it

In an MCP client that supports prompts, run `/upgrade_syncfusion` in the AI chat and describe your upgrade goal. For example:

```text
/upgrade_syncfusion Upgrade my project to the latest Syncfusion release.
```

**If your IDE does not support MCP prompts**

Copy the full prompt below into the AI chat and include your upgrade goal:

{% promptcards %}
{% promptcard Full Syncfusion Upgrade Prompt %}
Syncfusion Upgrade

Read the project's dependencies: package.json for npm, or the .csproj files for NuGet. Call get_upgrade_versions with the Syncfusion dependencies and the platform the user named or confirmed. If the platform is unclear, ask the user. Never guess.

If the user named no target version, show the targets list the tool returns and ask which one to use. Never default to the latest release silently. With a chosen target, call get_upgrade_versions again with targetVersion to get the path.

For each step in path.steps, call get_upgrade_guide with that step's from and to and the project's components. Do not fetch the guide for the final target directly.

Always send components: the component classes the project renders, keyed by their package. The guide is filtered by this map. Without it, the guide returns every component's changes.

The map is additive. If the user asks about a component the project does not use, such as Schedule, add its package and class to the map, keep the project's own components, and call get_upgrade_guide again.

- If the project's Syncfusion packages declare different versions, tell the user and ask before aligning. Never align automatically.

- Theme packages move with the components at the same version. After install, check the framework version against the theme's peerDependencies (npm) or the packages' TargetFramework (NuGet).

- If path.crossMajor is true, upgrade one major at a time. Show the whole path, then the CHANGES REPORT for step 1, and ask for approval. After each step is installed, ask whether to continue. If yes, present the next step's CHANGES REPORT and ask for its approval. Never offer to approve the whole path at once.

- A named service pack means the latest service pack in the current major.

- For a feature, deprecation, bug fix or known issue, do not pick the target from the latest release. Call get_upgrade_versions for the latest main release, then call get_upgrade_guide for each path step in order. The guide does not filter by the user's description, so read each item's text and issueId to find a match. Stop at the first step with a match, and use that item's own version as the target, not the step's to.

- For a bug fix, call get_upgrade_guide with the affected component's package and class in components, so the response holds that component's fixes. Weekly releases are always included, and a known bug ID is in each item's issueId.

- If the user names a weekly release, use that exact version. Use the next main release or service pack only when you chose the weekly release yourself.

- If no item matches the user's description, the feature may already be in the current version. Do not guess a version or call search_docs. Tell the user the feature is not in the release notes, and ask for a more specific description.

- If the user only asks for the plan, stop after the CHANGES REPORT and change nothing. Do not ask for approval or whether to continue. Capture the baseline later, just before the first install.

Before asking for approval, present a CHANGES REPORT with these sections:

- Files to change: for each item, search the project for the identifiers in its text and details, and record file:line per item id. List each file with its item ids and versions as a markdown table.

- Code changes per file: for each file and item, a markdown table row with the identifier to replace and its replacement.

- Breaking API changes: every item with category breaking-changes, from structuredContent.components, as a markdown table: id, component, version and a one-sentence summary.

- Affected components and packages: the unique components as a markdown table: component and its Syncfusion package. Each group in structuredContent.components carries its packages.

- Step summary: one line per step: from -> to (release type), update or upgrade.

Ask the user to approve the plan, even when they ask to skip approval. Capture a baseline of the build, type-check and lint results just before the first install, and stop on any failure not in the baseline. Use search_docs for wiring detail beyond the guide text.
{% endpromptcard %}
{% endpromptcards %}

## Common use cases

The examples below show how to use the MCP tools for common Blazor development tasks. You can invoke a tool directly in your AI chat or describe what you need and let the assistant select the appropriate tool.

**Get Started**

Use `search_docs` to get contextual guidance, code snippets, and configuration examples for any component.

{% promptcards %}
{% promptcard Grid with Paging & Sorting %}
#search_docs Create a Syncfusion Blazor Grid with paging, sorting, and filtering enabled.
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard RichTextEditor Setup %}
#search_docs How do I set up the Syncfusion Blazor RichTextEditor with a custom toolbar and form integration?
{% endpromptcard %}
{% endpromptcards %}

**Implement Features**

Get step-by-step help for adding specific features to components that are already in the project.

{% promptcards %}
{% promptcard Grid Export %}
#search_docs How can I add PDF and Excel export options to my existing Grid's toolbar?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Kanban Features %}
#search_docs How do I enable drag-and-drop and swimlane grouping in the Kanban component?
{% endpromptcard %}
{% endpromptcards %}

**Troubleshooting**

Describe the problem in plain language, and let `search_docs` help resolve it.
{% promptcards %}
{% promptcard Grid Issues %}
#search_docs Why isn't my Grid loading or rendering data correctly?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Schedule Issues %}
#search_docs Why aren't my Schedule events displaying or saving correctly?
{% endpromptcard %}
{% endpromptcards %}

**Remote HTTPS Upgrade Planning**

Use the remote HTTPS connection to plan package upgrades or guide the upgrade process.

{% promptcards %}
{% promptcard Plan an Upgrade %}
#get_upgrade_versions What are the next available versions to upgrade my project?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Review Changes Between Versions %}
#get_upgrade_guide What changed in Grid between 30.1.37 and 31.1.17?
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Run Guided Upgrade %}
/upgrade_syncfusion Upgrade my project to the latest Syncfusion release.
{% endpromptcard %}
{% endpromptcards %}

**Remote HTTPS License Management**

Use the remote HTTPS connection to check license availability or start a trial for the Syncfusion packages used in the project.

> **Activation note:** The `get_license_key` and `start_trial` tools return a one-time reference token. Activate the new license or trial by running `sfdotnet license activate --token <reference>` in the project terminal. The reference token expires after 10 minutes and is valid for a single activation only.

{% promptcards %}
{% promptcard Check License %}
#get_license_key Activate the Syncfusion license for the packages used in my project.
{% endpromptcard %}
{% endpromptcards %}

{% promptcards %}
{% promptcard Start a Trial %}
#start_trial Start a Syncfusion trial for the packages used in my project after I accept the license agreement.
{% endpromptcard %}
{% endpromptcards %}

## Best Practices

To get the most out of the Syncfusion Blazor MCP Server:

- **Be Specific** - Include the platform and component in your queries (for example, *"Create a Syncfusion Blazor Grid with paging and filtering"*).
- **Provide Context** - Include applicable versions, expected outcomes, and any requirements or limitations that may affect the request.
- **Use Descriptive Queries** - Avoid overly brief or ambiguous requests. Providing sufficient detail helps improve the accuracy and relevance of the response.
- **Stay Consistent** - Keep file organization, naming conventions, and coding standards consistent throughout your Blazor project.
- **Start Fresh for New Topics** - Begin a new chat when switching to a different component or task to maintain clean context.
- **Use Advanced AI Models** - For best results, use **Claude Sonnet 4.5 or higher**. Other compatible models include **GPT-5 and Gemini 3 Pro**. Higher-capability models produce more accurate component implementations.
- **For Troubleshooting** - Use AI suggestions for common issues. Consult the [official documentation](https://blazor.syncfusion.com/documentation/introduction) or [support](https://support.syncfusion.com/support/tickets/create) for complex problems.
- **Minimize Active Tools** - Limit the number of active MCP tools in your IDE to prevent tool-selection ambiguity and improve response accuracy.

> Always review AI-generated code before using it in production.

## Troubleshooting

### Manual MCP Server Validation

If the MCP server fails to start or connect in your IDE, manually test package restore and startup by running the [Syncfusion.Blazor.MCP](https://www.nuget.org/packages/Syncfusion.Blazor.MCP) NuGet package with `dnx` in your terminal:

```bash
dnx Syncfusion.Blazor.MCP --yes
```

Expected startup output:

```text
Application started. Press Ctrl+C to shut down.
```

This verifies that the package resolves and downloads from NuGet and that the MCP server executable starts without errors. Press `Ctrl+C` to terminate the process after verification.

### Common Issues and Solutions

The table below lists frequently encountered issues and suggested resolutions to help diagnose and address common setup or usage challenges.

| Issue | Solution |
|-------|----------|
| **Server failed to start** | Update to .NET 8 SDK or higher, verify JSON syntax in the config file, and restart your IDE. Run `dnx Syncfusion.Blazor.MCP --yes` in a terminal to verify NuGet package restore and startup. |
| **Invalid API key** | Verify your key is active at the [Syncfusion Account Page](https://www.syncfusion.com/account/api-key). |
| **Incorrect API key config** | For the file path: verify file location and content. For inline key: check the key is correctly updated. |
| **Wrong config file location** | VS Code: `.vscode/mcp.json` • BoldCreate: `C:\Users\<username>\.boldcreate\mcp.json` (Global) or `.boldcreate/mcp.json` (Project scope) • Cursor: `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` in your home directory for all projects • JetBrains Rider: `C:\Users\<username>\.jetbrains\mcp\mcp.json` |
| **BoldCreate does not list `sf-blazor-mcp`** | Verify that the MCP configuration is valid and `sf-blazor-mcp` is defined under `mcpServers`. In **Customize -> MCPs -> This computer**, click **Check** to reload MCP servers. |
| **Tool does not run in BoldCreate** | If prompted with `Approve: mcp_sf_blazor_mcp_search_docs`, select **Allow** to authorize the tool call. |
| **Cursor does not list `sf-blazor-mcp` or `search_docs` is unavailable** | Confirm that `.cursor/mcp.json` is located in the Cursor workspace root, the JSON is valid, and `sf-blazor-mcp` is defined under `mcpServers`. Restart Cursor and verify that the server is enabled in **Settings -> Customize -> MCPs**. |
| **Tool does not run in Cursor** | By default, Cursor requests approval before running MCP tools. Approve the pending `search_docs` tool call in the chat. If no tool call appears, explicitly invoke the tool, for example by starting the prompt with `#search_docs`. |
| **JetBrains does not list `sf-blazor-mcp` or `search_docs` is unavailable** | Go to **Settings -> AI -> Air -> MCP Servers**, click **Edit MCPs**, and verify that `mcp.json` is valid JSON with `sf-blazor-mcp` under `mcpServers`. Save the file, reload the list, make sure the server checkbox is selected, and start a new session. If the server is listed but does not work, check the API key path and run `dnx Syncfusion.Blazor.MCP --yes` in a terminal. |
| **Check IDE logs** | VS Code: Output panel → **MCP** • Cursor: Output panel (`Ctrl+Shift+U` or `Cmd+Shift+U`) → **MCP Logs** |

## Privacy & Security

The Syncfusion MCP Server is designed with privacy considerations:

* The tools process requests according to the user's query without storing any content or prompts.
* User prompts are not stored or used for other purposes.
* Prompts are not used to train Syncfusion models.
* The assistant provides context, and the final output is produced by the selected AI model.

The MCP Server acts purely as a knowledge bridge, connecting your AI model with Syncfusion-specific expertise while respecting your privacy and maintaining security.

## See Also

- [Blazor Agent Skills for AI Assistants](https://blazor.syncfusion.com/documentation/skills)
- [Agentic Blazor UI Builder Skill for AI Assistants](https://blazor.syncfusion.com/documentation/agentic-ui-builder)
- [Cursor MCP Documentation](https://cursor.com/docs/context/mcp)
