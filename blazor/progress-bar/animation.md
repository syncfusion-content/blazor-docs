---
layout: post
title: Blazor ProgressBar Animation Examples | Syncfusion®
description: Learn how to enable, configure, and control animation in Syncfusion Blazor ProgressBar using ProgressBarAnimation, Duration, and Delay.
platform: Blazor
control: ProgressBar
documentation: ug
---

# Blazor ProgressBar Animation

The Animation feature in Syncfusion Blazor ProgressBar smoothly transitions the progress indicator from its starting state to its target `Value`. You configure animation using the [ProgressBarAnimation](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html) child component with the [Enable](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html#Syncfusion_Blazor_ProgressBar_ProgressBarAnimation_Enable), [Duration](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html#Syncfusion_Blazor_ProgressBar_ProgressBarAnimation_Duration), and [Delay](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html#Syncfusion_Blazor_ProgressBar_ProgressBarAnimation_Delay) properties.

## Overview

Animating progress changes helps users perceive state transitions rather than seeing abrupt jumps. By default, animation is enabled (`Enable="true"`) with a `Duration` of `2000` milliseconds and a `Delay` of `0` milliseconds.

Developers use ProgressBar animation when:
- Displaying initial load or dashboard KPIs where a smooth fill draws attention to the metric.
- Updating progress during file uploads, wizards, or background synchronization.
- Coordinating staggered visual entrances across multiple cards using `Delay`.

## Real-World Usage Scenarios

### File Upload Progress

As chunks finish uploading, the progress bar animates smoothly between `10%`, `25%`, `55%`, `80%`, and `100%` so users see continuous forward motion.

### Software Installation Wizard

Multi-step installers use a short animation duration (for example, `500ms`) between installation phases to keep the UI responsive without slowing down feedback.

### Data Migration Dashboard

Long-running backend jobs poll progress every few seconds and animate each increment to avoid jarring visual jumps.

### Task Completion Summary

Analytics cards stagger their progress bar animations with `Delay` values (`0ms`, `200ms`, `400ms`) when a dashboard first loads.

## API Reference

### ProgressBarAnimation Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Enable` | `bool` | `true` | Enables or disables the progress bar transition animation. |
| `Duration` | `double` | `2000` | Sets the length of the animation in milliseconds. |
| `Delay` | `double` | `0` | Sets the wait time in milliseconds before the animation starts. |

## Basic Example

The following example enables animation with a `2000` millisecond duration and `0` millisecond delay.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="90" Height="60" Width="90%" TrackColor="#FFFFFF"
               ShowProgressValue="true" ProgressColor="#2BB20E" TrackThickness="24" CornerRadius="CornerType.Round"
               ProgressThickness="24" Minimum="0" Maximum="100">
    <ProgressBarAnimation Enable="true" Duration="2000" Delay="0"></ProgressBarAnimation>
</SfProgressBar>
```

When the component renders, the green progress fill animates smoothly from `0%` to `90%` over two seconds.

![Blazor ProgressBar with Animation](images/blazor-progressbar-animation.webp)

## Advanced Examples

### Custom Duration and Delayed Animation

Use `Delay` to wait before starting the transition, and shorten `Duration` for snappier feedback.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="75" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="true" Duration="800" Delay="500"></ProgressBarAnimation>
</SfProgressBar>
```

### Toggle Animation at Runtime

Bind `Enable` to a boolean field so users or application settings can turn animation on or off dynamically.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<label>
    <input type="checkbox" @bind="IsAnimationEnabled" />
    Enable Animation
</label>

<SfProgressBar Type="ProgressType.Linear" Value="@ProgressValue" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="@IsAnimationEnabled" Duration="1200" Delay="0"></ProgressBarAnimation>
</SfProgressBar>

<button class="e-btn" @onclick="UpdateProgress">Advance Progress</button>

@code {
    private bool IsAnimationEnabled { get; set; } = true;
    private double ProgressValue { get; set; } = 30;

    private void UpdateProgress()
    {
        ProgressValue = ProgressValue >= 100 ? 20 : ProgressValue + 25;
    }
}
```

### Triggering a Fresh Animation Replay

Call `RefreshAsync()` on the `SfProgressBar` reference when you want to replay the animation from the start.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar @ref="ProgressRef" Type="ProgressType.Linear" Value="85" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="true" Duration="1500" Delay="0"></ProgressBarAnimation>
</SfProgressBar>

<button class="e-btn" @onclick="ReplayAnimation">Replay Animation</button>

@code {
    private SfProgressBar? ProgressRef;

    private async Task ReplayAnimation()
    {
        if (ProgressRef is not null)
        {
            await ProgressRef.RefreshAsync();
        }
    }
}
```

## Interactive Demo Samples

### File Upload Tracker

This sample simulates staged file upload progress with smooth `600ms` transitions between chunks.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="@UploadPercent" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="true" Duration="600" Delay="0"></ProgressBarAnimation>
</SfProgressBar>

<button class="e-btn" @onclick="StartUpload" disabled="@IsUploading">
    @(IsUploading ? "Uploading..." : "Start Upload")
</button>

@code {
    private double UploadPercent { get; set; } = 0;
    private bool IsUploading { get; set; } = false;

    private async Task StartUpload()
    {
        IsUploading = true;
        int[] steps = { 10, 25, 55, 80, 100 };

        foreach (var step in steps)
        {
            UploadPercent = step;
            StateHasChanged();
            await Task.Delay(700);
        }

        IsUploading = false;
    }
}
```

**Expected result:** Clicking **Start Upload** animates the bar through `10%`, `25%`, `55%`, `80%`, and `100%` in sequence.

## Troubleshooting

- **Animation does not play:** Verify that `Enable` is `true` and `Duration` is greater than `0`.
- **Animation feels sluggish during frequent updates:** Reduce `Duration` (for example, `300ms` to `600ms`) when `Value` updates every second.
- **Animation replays unexpectedly:** Avoid recreating the `SfProgressBar` component on every state change; update `Value` in place instead.

## Best Practices

- **Keep duration under 3 seconds:** Long animations delay user comprehension of the current status.
- **Match duration to update frequency:** Use shorter durations (`300ms–800ms`) for live progress feeds and longer durations (`1500ms–2000ms`) for initial dashboard loads.
- **Avoid excessive repeated animations:** Animate only when `Value` meaningfully changes.
- **Respect reduced-motion preferences:** Provide a toggle or disable `Enable` when users prefer reduced motion.

## Related Features

- [ProgressBar Range](range.md)
- [ProgressBar Types](types.md)
- [ProgressBar States](states.md)
- [ProgressBar Events](events.md)
- [ProgressBar Accessibility](accessibility.md)
