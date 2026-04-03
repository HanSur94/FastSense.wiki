# Examples

FastSense is a MATLAB/Octave library for ultra-fast time-series visualization and sensor monitoring with intelligent downsampling, event detection, and interactive dashboards. This page catalogs 80+ runnable examples organized by feature area.

## Quick Start

```matlab
install;                % Add libraries to path, compile MEX (optional)
run_all_examples;       % Run all examples sequentially
demo_all;               % Interactive demo with pause between plots
```

## Examples by Category

### Basic Plotting

| Example | Points | Description |
|---------|--------|-------------|
| `example_basic` | 10M | Noisy sine wave with upper/lower thresholds. Core workflow: `addLine()`, `addThreshold()`, `render()` |
| `example_multi` | 5×1M | Five colored sensor lines sharing thresholds. Demonstrates `resetColorIndex()` for color cycling |
| `example_100M` | 100M | Stress test: 100 million point random walk (~800 MB). Shows FastSense scale limits |

### Layouts and Dashboards

| Example | Data Points | Description |
|---------|-------------|-------------|
| `example_dashboard` | 4×1M | 2×2 FastSenseGrid with bands, shading, fills, markers. Per-tile theme override |
| `example_dashboard_9tile` | 15M total | 3×3 grid with 9 signal types (temperature, pressure, vibration, etc.) |
| `example_mixed_tiles` | 500K | 2×3 grid mixing FastSense plots with raw MATLAB axes (bar, scatter, histogram) |
| `example_dock` | 5 tabs × 2M | FastSenseDock tabbed interface with datetime axes, metadata, per-tab themes |
| `example_dock_disk` | 5 tabs × ~100M | Disk-backed tabs with 35 sensors, dynamic state-dependent thresholds |
| `example_dock_many_tabs` | 20 tabs × 200K | Stress test: 20 tabs with scrollable tab bar |
| `example_linked` | 3×1M | Three linked subplots (synchronized zoom/pan via LinkGroup) |
| `example_multi_sensor_linked` | 4×500K | 4-channel industrial dashboard (temperature, pressure, flow, vibration) with linked axes |

### Visual Features

| Example | Points | Description |
|---------|--------|-------------|
| `example_alarm_bands` | 2M | Industrial alarm visualization: HH/H/L/LL zones with dashed/dotted threshold lines |
| `example_lttb_vs_minmax` | 5M | Side-by-side comparison of LTTB and MinMax downsampling algorithms |
| `example_themes` | 1M (×6) | Same data in all 6 theme presets (default, dark, light, industrial, scientific, ocean) |
| `example_toolbar` | 10M | Interactive toolbar with data cursor, crosshair, grid/legend toggle, Y-autoscale, PNG export |
| `example_datetime` | 50M | 579-day datetime X-axis with adaptive tick formatting on zoom |
| `example_visual_features` | 2×500K | 2×2 grid: `addBand()`, `addShaded()`, `addFill()`, `addMarker()` |
| `example_navigator_overlay` | 100K | Standalone NavigatorOverlay for custom overview+detail views |

### Data Handling

| Example | Points / Size | Description |
|---------|---------------|-------------|
| `example_nan_gaps` | 1M | NaN dropout regions—seamless gap visualization |
| `example_uneven_sampling` | Variable | Mixed-rate data (sparse + dense bursts from event-driven acquisition) |
| `example_vibration` | 20M | 50 kHz accelerometer with bearing-fault frequency bursts |
| `example_ecg` | 5M | 1 kHz ECG with QRS complexes, T waves, PVCs, baseline wander |
| `example_disk_storage` | 500M | SQLite-backed disk storage for datasets exceeding RAM |

### Sensors and Thresholds

| Example | Description |
|---------|-------------|
| `example_sensor_static` | Static upper/lower thresholds. Baseline sensor API usage |
| `example_sensor_threshold` | Dynamic thresholds: idle/running/evacuated states with different limits |
| `example_sensor_multi_state` | Two state channels (machine + zone) with compound AND conditions |
| `example_sensor_registry` | SensorRegistry API: `list()`, `get()`, `getMultiple()`, `printTable()`, `viewer()` |
| `example_sensor_dashboard` | 2×2 grid of registered sensors with state-dependent thresholds |
| `example_sensor_todisk` | Moving large sensor datasets to disk-backed SQLite storage |

### Sensor Detail Views

| Example | Description |
|---------|-------------|
| `example_sensor_detail` | SensorDetailPlot with overview navigator + detail FastSense plot |
| `example_sensor_detail_basic` | Minimal SensorDetailPlot example |
| `example_sensor_detail_dashboard` | 3 SensorDetailPlot tiles in a FastSenseGrid |
| `example_sensor_detail_datetime` | SensorDetailPlot with datetime X-axis |
| `example_sensor_detail_dock` | Multi-sensor detail views in a tabbed FastSenseDock |

### Event Detection and Monitoring

| Example | Description |
|---------|-------------|
| `example_event_detection_live` | 3 sensors with real-time violation detection, EventViewer Gantt timeline, click-to-plot drill-down, live dashboard refresh |
| `example_event_viewer_from_file` | EventStore persistence: save detected events to .mat, reload with EventViewer, auto-refresh polling |
| `example_live_pipeline` | Complete LiveEventPipeline: data sources, state channels, notifications, snapshot generation |

### Dashboard Engine

| Example | Description |
|---------|-------------|
| `example_dashboard_engine` | DashboardEngine: 24-column grid, sensor binding, dynamic thresholds, JSON save/load round-trip |
| `example_dashboard_all_widgets` | All 15+ widget types: FastSense, Number, Status, Gauge, Table, Text, RawAxes, Timeline, Heatmap, BarChart, Histogram, Scatter, Image, MultiStatus |
| `example_dashboard_live` | DashboardEngine in live mode: timer-driven data updates, real-time rendering |
| `example_dashboard_groups` | GroupWidget in panel/collapsible/tabbed modes for organizing widgets |
| `example_dashboard_info` | Dashboard with InfoFile property linking to Markdown documentation |
| `example_dashboard_advanced` | All v1.0 features: multi-page navigation, info tooltips, detachable widgets, collapsible sections, Y-limits |

### Dashboard Widgets (Individual)

| Example | Description |
|---------|-------------|
| `example_widget_fastsense` | FastSenseWidget: 4 data-binding modes (sensor, inline X/Y, callback, file) |
| `example_widget_number` | NumberWidget: 3 modes (sensor, callback, static) with trend indicators |
| `example_widget_gauge` | GaugeWidget: 4 styles (arc, donut, bar, thermometer) with auto-range |
| `example_widget_status` | StatusWidget: color-coded status indicators from threshold violations |
| `example_widget_table` | TableWidget: tabular data from sensors, callbacks, or event stores |
| `example_widget_rawaxes` | RawAxesWidget: custom MATLAB plotting functions in dashboard grid |
| `example_widget_timeline` | EventTimelineWidget: Gantt-style event visualization |
| `example_widget_text` | TextWidget: static text labels and section headers |
| `example_widget_barchart` | BarChartWidget: vertical/horizontal bars from sensor data |
| `example_widget_heatmap` | HeatmapWidget: 2D color-mapped matrices |
| `example_widget_histogram` | HistogramWidget: frequency distributions with optional normal curve |
| `example_widget_scatter` | ScatterWidget: 2-sensor X/Y plots with optional color mapping |
| `example_widget_image` | ImageWidget: static or callback-generated image display |
| `example_widget_multistatus` | MultiStatusWidget: grid of status indicators for multiple sensors |

### Advanced Topics

| Example | Description |
|---------|-------------|
| `example_stress_test` | 5-tab dock with 26 sensors, ~86M points total. Performance under load |
| `example_dynamic_thresholds_100M` | 10 sensors × 100M points with dynamic thresholds, state channels, severity escalation |

## Running Examples

**Interactive mode** (pause between plots, press ENTER to advance):
```matlab
run_all_examples;       % All examples with 5-second auto-advance
demo_all;               % All examples with manual pause
```

**Single example:**
```matlab
example_basic;          % Run one specific example
example_dashboard_all_widgets;  % Run dashboard with all widget types
```

**With custom parameters:**
```matlab
example_100M;           % Run the 100M-point stress test
```

## Benchmark Examples

| Example | Purpose |
|---------|---------|
| `benchmark` | FastSense vs MATLAB `plot()`: render time, zoom latency, GPU memory across 10K–100M points |
| `benchmark_zoom` | Frame-by-frame zoom latency analysis: effective FPS during interactive pan/zoom |
| `benchmark_features` | Visual feature overhead: bands, shading, fills, markers, themes, at 1M–10M scale |
| `benchmark_resolve` | Sensor.resolve() scalability: naive vs segment-based threshold violation detection |
| `benchmark_datastore` | RAW .mat load vs SQLite DataStore across 10K–500M points |
| `benchmark_memory` | In-memory vs disk-backed sensor storage: RAM usage reduction comparison |

---

## Frequently Used Patterns

### Plot with thresholds
```matlab
fs = FastSense('Name', 'Motor Vibration');
fs.addLine(t, x, 'DisplayName', 'Acceleration');
fs.addThreshold(0.5, 'upper', 'Label', 'Warning', 'Color', [1 0.5 0]);
fs.addThreshold(1.0, 'upper', 'Label', 'Alarm', 'Color', [1 0 0]);
fs.render();
```

### Dashboard with sensor binding
```matlab
d = DashboardEngine('Name', 'Process Monitor');
d.addWidget('fastsense', 'Sensor', temp_sensor, 'Position', [1, 1, 12, 3]);
d.addWidget('number', 'Sensor', press_sensor, 'Position', [13, 1, 6, 1]);
d.addWidget('gauge', 'Sensor', flow_sensor, 'Position', [13, 2, 6, 2]);
d.render();
```

### Live monitoring with file polling
```matlab
fs = FastSense();
fs.addLine(t, y);
fs.render();
fs.startLive('data.mat', @(s) fs.updateData(1, s.t, s.y), 'Interval', 5);
```

---

## See Also

- [[Getting-Started]] — Step-by-step tutorial (15 minutes)
- [[API-Reference:-FastSense]] — Complete API documentation
- [[Performance]] — Benchmark results and optimization tips
- [[Installation]] — Setup and compilation

---

*Total: 80+ runnable examples covering all FastSense features. Contribute new examples via pull request.*
