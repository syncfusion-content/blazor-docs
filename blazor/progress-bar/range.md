---
layout: post
title: Blazor ProgressBar Range Examples | Syncfusion®
description: Learn how to configure value bounds and color ranges in Blazor ProgressBar using Minimum, Maximum, and ProgressBarRangeCollection.
platform: Blazor
control: ProgressBar
documentation: ug
---

# Blazor ProgressBar Range

The Range feature in [Blazor ProgressBar](https://www.syncfusion.com/blazor-components/blazor-progressbar) defines the numeric bounds of a progress indicator and maps value intervals to distinct colors. You set the overall numeric span with [Minimum](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.SfProgressBar.html#Syncfusion_Blazor_ProgressBar_SfProgressBar_Minimum) and [Maximum](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.SfProgressBar.html#Syncfusion_Blazor_ProgressBar_SfProgressBar_Maximum), and you assign threshold colors using `ProgressBarRangeColors` and `ProgressBarRangeColor`.

The following example sets custom `Minimum` and `Maximum` bounds on a linear ProgressBar.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="70" Minimum="20" Maximum="80" Height="60">
</SfProgressBar>
```

![Blazor ProgressBar with Range](images/blazor-determinate-progressbar.webp)

## Dynamic range generation

In configuration-driven dashboards, you can generate `ProgressBarRange` items from a C# collection using `@foreach`.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="@CurrentLoad" Minimum="0" Maximum="100" Height="60" ShowProgressValue="true" IsGradient="true">
    <ProgressBarRangeColors>
        @foreach (var range in HealthRanges)
        {
            <ProgressBarRangeColor Color="@range.Color" Start="@range.Start" End="@range.End" />
        }
    </ProgressBarRangeColors>
</SfProgressBar>

@code {
    private double CurrentLoad { get; set; } = 64;

    private List<RangeConfig> HealthRanges { get; set; } = new()
    {
        new RangeConfig { Start = 0, End = 50, Color = "#2E7D32" },
        new RangeConfig { Start = 50, End = 80, Color = "#F57C00" },
        new RangeConfig { Start = 80, End = 100, Color = "#C62828" }
    };

    public class RangeConfig
    {
        public double Start { get; set; }
        public double End { get; set; }
        public string Color { get; set; } = string.Empty;
    }
}
```

![Blazor ProgressBar with Dynamic Range](images/blazor-progressbar-dynamic.webp)

## Runtime range updates with user interaction

You can bind `Value` to an input control so users can test how the ProgressBar transitions across ranges in real time.

```cshtml
@using Syncfusion.Blazor.ProgressBar
@using Syncfusion.Blazor.Inputs

<div style="margin-bottom: 16px;">
    <label>CPU Utilization: @CpuUsage%</label>
    <SfSlider TValue="double" Min="0" Max="100" @bind-Value="@CpuUsage" />
</div>

<SfProgressBar Type="ProgressType.Linear" Value="@CpuUsage" Minimum="0" Maximum="100" Height="60" ShowProgressValue="true" IsGradient="true">
    <ProgressBarRangeColors>
        <ProgressBarRangeColor Color="#2E7D32" Start="0" End="50" />
        <ProgressBarRangeColor Color="#F57C00" Start="50" End="80" />
        <ProgressBarRangeColor Color="#C62828" Start="80" End="100" />
    </ProgressBarRangeColors>
</SfProgressBar>

@code {
    private double CpuUsage { get; set; } = 72;
}
```

![Blazor ProgressBar Range Color Change](images/blazor-progressbar-change-range-ui.webp)

## Custom non-percentage scale

When tracking metrics such as storage in gigabytes (`0` to `500 GB`), set `Minimum` and `Maximum` to match the domain unit directly.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="420" Minimum="0" Maximum="500" Height="60" IsGradient="true">
    <ProgressBarRangeColors>
        <ProgressBarRangeColor Color="#1976D2" Start="0" End="350" />
        <ProgressBarRangeColor Color="#F57C00" Start="350" End="450" />
        <ProgressBarRangeColor Color="#C62828" Start="450" End="500" />
    </ProgressBarRangeColors>
</SfProgressBar>
```

![Blazor ProgressBar with non percentage](images/blazor-progressbar-non-percentage.webp)

## Server health indicator

This sample simulates live server CPU polling and updates the ProgressBar color automatically as load crosses thresholds.

```cshtml
@using Syncfusion.Blazor.ProgressBar


<SfProgressBar Type="ProgressType.Linear" Value="@ServerLoad" Minimum="0" Maximum="100" Height="60" ShowProgressValue="true" IsGradient="true">
    <ProgressBarRangeColors>
        <ProgressBarRangeColor Color="#2E7D32" Start="0" End="50" />
        <ProgressBarRangeColor Color="#F57C00" Start="50" End="80" />
        <ProgressBarRangeColor Color="#C62828" Start="80" End="100" />
    </ProgressBarRangeColors>
</SfProgressBar>

<button class="e-btn" @onclick="SimulateLoad">Simulate Load</button>

@code {
    private double ServerLoad { get; set; } = 35;

    private void SimulateLoad()
    {
        ServerLoad = ServerLoad switch
        {
            <= 50 => 72,
            <= 80 => 92,
            _ => 35
        };
    }
}
```

![Blazor ProgressBar with Health indicate](images/blazor-progressbar-health-indicator.webp)

## Real-World Usage Scenarios

### Server Health Monitoring

Operations dashboards track CPU or memory utilization against clear operational thresholds:
- `0–50%`: Healthy (Green)
- `51–80%`: Warning (Orange)
- `81–100%`: Critical (Red)

### Project Completion Tracker

Project management tools group milestone progress into status bands:
- `0–30%`: Not Started / Early Stage
- `31–70%`: In Progress
- `71–100%`: Near Completion / Completed

### Disk Storage Capacity

Storage monitors alert administrators before volumes run out of space by switching from blue to amber at `75%` and red at `90%`.

### Student Grade Tracker

Learning management systems map numeric scores (`0–100`) to performance tiers such as Needs Improvement, Satisfactory, and Excellent.

## Related Features

- [ProgressBar Types](types.md)
- [ProgressBar Customization](customization.md)
- [ProgressBar Animation](animation.md)
- [ProgressBar Events](events.md)
- [ProgressBar Accessibility](accessibility.md)
