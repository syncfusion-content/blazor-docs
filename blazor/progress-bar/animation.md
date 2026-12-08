---
layout: post
title: Blazor ProgressBar Animation Examples | Syncfusion®
description: Learn how to enable, configure, and control animation in Blazor ProgressBar using ProgressBarAnimation, Duration, and Delay.
platform: Blazor
control: ProgressBar
documentation: ug
---

# Blazor ProgressBar Animation

The Animation feature in [Blazor ProgressBar](https://www.syncfusion.com/blazor-components/blazor-progressbar) smoothly transitions the progress indicator from its starting state to its target `Value`. You configure animation using the [ProgressBarAnimation](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html) child component with the [Enable](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html#Syncfusion_Blazor_ProgressBar_ProgressBarAnimation_Enable), [Duration](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html#Syncfusion_Blazor_ProgressBar_ProgressBarAnimation_Duration), and [Delay](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.ProgressBarAnimation.html#Syncfusion_Blazor_ProgressBar_ProgressBarAnimation_Delay) properties.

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

## Custom duration and delayed animation

Use `Delay` to wait before starting the transition, and shorten `Duration` for snappier feedback.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="75" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="true" Duration="800" Delay="500"></ProgressBarAnimation>
</SfProgressBar>
```

![Blazor ProgressBar with Delayed Animation](images/blazor-progressbar-Delayed-Animation.webp)

## Toggle animation

Bind `Enable` to a boolean field so users or application settings can turn animation on or off dynamically.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<label>
    <SfCheckBox @bind-Checked="IsAnimationEnabled" />
    Enable Animation
</label>

<SfProgressBar Type="ProgressType.Linear" Value="@ProgressValue" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="@IsAnimationEnabled" Duration="1200" Delay="0"></ProgressBarAnimation>
</SfProgressBar>

<SfButton class="e-btn" @onclick="UpdateProgress">Advance Progress</SfButton>

@code {
    private bool IsAnimationEnabled { get; set; } = true;
    private double ProgressValue { get; set; } = 30;

    private void UpdateProgress()
    {
        ProgressValue = ProgressValue >= 100 ? 20 : ProgressValue + 25;
    }
}
```

![Blazor ProgressBar with Toggle Animation](images/blazor-progressbar-toggle-animation.webp)

## Triggering a fresh animation replay

Call `RefreshAsync()` on the `SfProgressBar` reference when you want to replay the animation from the start.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar @ref="ProgressRef" Type="ProgressType.Linear" Value="85" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="true" Duration="1500" Delay="0"></ProgressBarAnimation>
</SfProgressBar>

<SfButton class="e-btn" @onclick="ReplayAnimation">Replay Animation</SfButton>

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

![Blazor ProgressBar with Replay Animation](images/blazor-progressbar-reply-animation.webp)

## File Upload Tracker

This sample simulates staged file upload progress with smooth `600ms` transitions between chunks.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="@UploadPercent" Height="60" ShowProgressValue="true">
    <ProgressBarAnimation Enable="true" Duration="600" Delay="0"></ProgressBarAnimation>
</SfProgressBar>

<SfButton class="e-btn" @onclick="StartUpload" Disabled="@IsUploading">
    @(IsUploading ? "Uploading..." : "Start Upload")
</SfButton>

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

![Blazor ProgressBar with Upload tracker](images/blazor-progressbar-upload-tracker.webp)

## Real-World Usage Scenarios

### File Upload Progress

As chunks finish uploading, the progress bar animates smoothly between `10%`, `25%`, `55%`, `80%`, and `100%` so users see continuous forward motion.

### Software Installation Wizard

Multi-step installers use a short animation duration (for example, `500ms`) between installation phases to keep the UI responsive without slowing down feedback.

### Data Migration Dashboard

Long-running backend jobs poll progress every few seconds and animate each increment to avoid jarring visual jumps.

### Task Completion Summary

Analytics cards stagger their progress bar animations with `Delay` values (`0ms`, `200ms`, `400ms`) when a dashboard first loads.

## See also

- [ProgressBar Range](range.md)
- [ProgressBar Types](types.md)
- [ProgressBar States](states.md)
- [ProgressBar Events](events.md)
- [ProgressBar Accessibility](accessibility.md)
