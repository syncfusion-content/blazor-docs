---
layout: post
title: Blazor ProgressBar Range Examples | Syncfusion®
description: Learn how to configure value bounds and color ranges in Syncfusion Blazor ProgressBar using Minimum, Maximum, and ProgressBarRangeCollection.
platform: Blazor
control: ProgressBar
documentation: ug
---

# Blazor ProgressBar Range

The Range feature in Syncfusion Blazor ProgressBar defines the numeric bounds of a progress indicator and maps value intervals to distinct colors. You set the overall numeric span with [Minimum](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.SfProgressBar.html#Syncfusion_Blazor_ProgressBar_SfProgressBar_Minimum) and [Maximum](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.ProgressBar.SfProgressBar.html#Syncfusion_Blazor_ProgressBar_SfProgressBar_Maximum), and you assign threshold colors using `ProgressBarRangeCollection` and `ProgressBarRange`.

## Overview

A progress bar communicates completion or capacity against a defined scale. By default, the scale runs from `0` to `100`, and the bar renders a single color. When you configure custom bounds or color ranges, the component translates raw metrics—such as disk bytes, CPU load, or SLA percentages—into immediate visual status cues.

Developers use the Range feature when:
- Metrics do not naturally start at `0` or end at `100` (for example, temperature from `-20` to `50` or scores from `0` to `1000`).
- Users need to distinguish healthy, warning, and critical states at a glance without reading exact numbers.
- A dashboard displays threshold-driven KPIs where color changes must reflect business rules.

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

## API Reference

### SfProgressBar Range Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Minimum` | `double` | `0` | Defines the starting value of the progress bar scale. |
| `Maximum` | `double` | `100` | Defines the ending value of the progress bar scale. |
| `Value` | `double` | `0` | Sets the current progress value within the `Minimum` and `Maximum` bounds. |

### ProgressBarRange Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Start` | `double` | `0` | Sets the lower bound of the value interval for this range. |
| `End` | `double` | `0` | Sets the upper bound of the value interval for this range. |
| `Color` | `string` | `null` | Sets the fill color applied when `Value` falls between `Start` and `End`. |

## Basic Example

The following example sets custom `Minimum` and `Maximum` bounds and defines three color ranges on a linear ProgressBar.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="70" Minimum="0" Maximum="100" Height="60">
    <ProgressBarRangeCollection>
        <ProgressBarRange Color="#2BB20E" Start="0" End="40" />
        <ProgressBarRange Color="#FFA500" Start="41" End="70" />
        <ProgressBarRange Color="#E53935" Start="71" End="100" />
    </ProgressBarRangeCollection>
</SfProgressBar>
```

Because `Value` is `70`, it falls within the second range (`41` to `70`), so the progress bar renders in orange (`#FFA500`).

![Blazor ProgressBar with Range](images/blazor-determinate-progressbar.webp)

## Advanced Examples

### Dynamic Range Generation

In configuration-driven dashboards, you can generate `ProgressBarRange` items from a C# collection using `@foreach`.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="@CurrentLoad" Minimum="0" Maximum="100" Height="60" ShowProgressValue="true">
    <ProgressBarRangeCollection>
        @foreach (var range in HealthRanges)
        {
            <ProgressBarRange Color="@range.Color" Start="@range.Start" End="@range.End" />
        }
    </ProgressBarRangeCollection>
</SfProgressBar>

@code {
    private double CurrentLoad { get; set; } = 64;

    private List<RangeConfig> HealthRanges { get; set; } = new()
    {
        new RangeConfig { Start = 0, End = 50, Color = "#2E7D32" },
        new RangeConfig { Start = 51, End = 80, Color = "#F57C00" },
        new RangeConfig { Start = 81, End = 100, Color = "#C62828" }
    };

    public class RangeConfig
    {
        public double Start { get; set; }
        public double End { get; set; }
        public string Color { get; set; } = string.Empty;
    }
}
```

### Runtime Range Updates with User Interaction

You can bind `Value` to an input control so users can test how the ProgressBar transitions across ranges in real time.

```cshtml
@using Syncfusion.Blazor.ProgressBar
@using Syncfusion.Blazor.Inputs

<div style="margin-bottom: 16px;">
    <label>CPU Utilization: @CpuUsage%</label>
    <SfSlider TValue="double" Min="0" Max="100" @bind-Value="@CpuUsage" />
</div>

<SfProgressBar Type="ProgressType.Linear" Value="@CpuUsage" Minimum="0" Maximum="100" Height="60" ShowProgressValue="true">
    <ProgressBarRangeCollection>
        <ProgressBarRange Color="#2E7D32" Start="0" End="50" />
        <ProgressBarRange Color="#F57C00" Start="51" End="80" />
        <ProgressBarRange Color="#C62828" Start="81" End="100" />
    </ProgressBarRangeCollection>
</SfProgressBar>

@code {
    private double CpuUsage { get; set; } = 72;
}
```

![Blazor ProgressBar Range Color Change](images/blazor-progressbar-change-range-color.webp)

### Custom Non-Percentage Scale

When tracking metrics such as storage in gigabytes (`0` to `500 GB`), set `Minimum` and `Maximum` to match the domain unit directly.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="420" Minimum="0" Maximum="500" Height="60">
    <ProgressBarRangeCollection>
        <ProgressBarRange Color="#1976D2" Start="0" End="350" />
        <ProgressBarRange Color="#F57C00" Start="351" End="450" />
        <ProgressBarRange Color="#C62828" Start="451" End="500" />
    </ProgressBarRangeCollection>
</SfProgressBar>
```

## Interactive Demo Samples

### Server Health Indicator

This sample simulates live server CPU polling and updates the ProgressBar color automatically as load crosses thresholds.

```cshtml
@using Syncfusion.Blazor.ProgressBar

<SfProgressBar Type="ProgressType.Linear" Value="@ServerLoad" Minimum="0" Maximum="100" Height="60" ShowProgressValue="true">
    <ProgressBarRangeCollection>
        <ProgressBarRange Color="#2E7D32" Start="0" End="50" />
        <ProgressBarRange Color="#F57C00" Start="51" End="80" />
        <ProgressBarRange Color="#C62828" Start="81" End="100" />
    </ProgressBarRangeCollection>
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

**Expected result:** Clicking **Simulate Load** cycles the bar from `35%` (green) to `72%` (orange) and `92%` (red).

## Troubleshooting

- **Range color does not apply:** Verify that `Start` and `End` values do not leave gaps for the current `Value`, and ensure `Value` is within `Minimum` and `Maximum`.
- **Overlapping ranges:** Keep range intervals mutually exclusive (for example, `0–50`, `51–80`, `81–100`) so the active range is unambiguous.
- **Scale appears stuck at 0% or 100%:** Confirm that `Minimum` is strictly less than `Maximum` and that `Value` uses the same unit as `Minimum` and `Maximum`.

## Best Practices

- **Use consistent status colors:** Apply green for healthy/complete, orange/amber for warning, and red for critical states across your application.
- **Align thresholds with business rules:** Store threshold values in configuration or constants so UI ranges match backend alerting rules.
- **Ensure color accessibility:** Pair color changes with text labels or `ShowProgressValue="true"` so users with color-vision deficiency can still read the status.
- **Avoid gaps between ranges:** Cover the entire `[Minimum, Maximum]` span continuously.

## Related Features

- [ProgressBar Types](types.md)
- [ProgressBar Customization](customization.md)
- [ProgressBar Animation](animation.md)
- [ProgressBar Events](events.md)
- [ProgressBar Accessibility](accessibility.md)
