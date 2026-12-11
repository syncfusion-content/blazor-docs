---
layout: post
title: Math Equations in Blazor AI AssistView | Syncfusion®
description: Learn how to write LaTeX math in responses and render inline and block equations with KaTeX in the Syncfusion Blazor AI AssistView component.
platform: Blazor
control: AI AssistView
documentation: ug
---

# Math Equations in Blazor AI AssistView

AI responses often contain formulas. The AI AssistView renders LaTeX math in response text with [KaTeX](https://katex.org/), so equations appear as formatted mathematics instead of raw markup. No property is needed to turn this on.

## Writing math in responses

Write math in LaTeX inside the response text. The AI AssistView finds the math delimiters and renders the equations. Use one of the following delimiters:

| Delimiter | Rendering | Example |
|-----------|-----------|---------|
| `$ ... $` | Inline equation, placed within the text line. | `$ax^2 + bx + c = 0$` |
| `$$ ... $$` | Block equation, placed on its own line and centered. | `$$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} $$` |

Math is rendered in both static and streamed responses. The equations adapt to the light and dark themes. Math inside code spans and code blocks is shown as written, so a formula that must stay literal can be placed in a code block.

The sample below returns an inline formula and a block equation in each response. Users can type a math question or pick a prompt suggestion to get the formatted answer.

```cshtml
@using Syncfusion.Blazor.InteractiveChat

<div class="aiassist-container" style="height: 400px; width: 650px;">
    <SfAIAssistView ID="mathAIAssistView"
                PromptSuggestions="@PromptSuggestions"
                PromptRequested="@OnPromptRequest"
                ResponseStopped="@OnResponseStopped">
    <AssistViews>
        <AssistView Header="Math Equations">
            <BannerTemplate>
                <div class="banner-content">
                    <span class="e-icons e-calculation"></span>
                    <h3>Math Equations</h3>
                    <i>LaTeX formulas in answers render with KaTeX.</i>
                </div>
            </BannerTemplate>
        </AssistView>
    </AssistViews>
</SfAIAssistView>
</div>

@code {
    private CancellationTokenSource? activeRequest;

private List<string> PromptSuggestions { get; set; } = new()
{
    "Derive the quadratic formula",
    "Compound interest: 10,000 at 7% a year plus 500 a month for 10 years",
    "Explain the Fourier transform with its formula"
};

private async Task OnPromptRequest(AssistViewPromptRequestedEventArgs args)
{
    activeRequest?.Cancel();

    var request = new CancellationTokenSource();
    activeRequest = request;
    await Task.Delay(300, request.Token);
    args.Response = GetMathResponse(args.Prompt);
}

private Task OnResponseStopped(ResponseStoppedEventArgs args)
{
    activeRequest?.Cancel();
    return Task.CompletedTask;
}

private static string GetMathResponse(string prompt)
{
    if (prompt.Contains("quadratic", StringComparison.OrdinalIgnoreCase))
    {
        return """
            For the equation $ax^2 + bx + c = 0$, the solutions are:

            $$
            x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
            $$
            """;
    }

    if (prompt.Contains("compound interest", StringComparison.OrdinalIgnoreCase))
    {
        return """
            With monthly deposits made at the end of each month, the balance is:

            $$
            A = P(1+i)^n + PMT \left(\frac{(1+i)^n - 1}{i}\right)
            $$

            Here, $i = \frac{0.07}{12}$ and $n = 120$.
            """;
    }

    return """
        The Fourier transform of $f(t)$ is:

        $$
        F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-i\omega t}\,dt
        $$
        """;
    }
}
```

![Blazor AI AssistView Math Equation](./images/ai-assistview-math-equation.webp)
