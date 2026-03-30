# Examples

FastSense includes 80+ runnable examples demonstrating core features, layouts, data handling, sensor/threshold workflows, event detection, dashboard components, and performance at scale.

## Running Examples

```matlab
install;
cd examples

example_basic;          % Run a specific example
run_all_examples;       % Run all examples sequentially (non-interactive)
demo_all;               % Interactive demo with ENTER pauses (keeps all plots open)
```

## Quick Start

| Example | Data Points | Description |
|---------|------------|-------------|
| `example_basic` | 10M | Noisy sine wave with warning and alarm thresholds. Core FastSense workflow: addLine, addThreshold, render, interactive zoom |
| `example_multi` | 5 × 1M | Five sensor lines with shared thresholds and automatic color cycling |
| `example_100M` | 100M | Extreme-scale stress test demonstrating real-time zoom on 100 million points (~800 MB dataset) |

## Layout & Dashboard Examples

| Example | Description |
|---------|-------------|
| `example_dashboard` | 2×2 FastSenseGrid with bands, shaded confidence regions, filled areas, and event markers. Demonstrates setTileSpan(), per-tile themes, and title/label management |
| `example_dashboard_9tile` | 3×3 industrial monitoring console with 9 signal types (15M+ total points). Shows multi-sensor layouts with NaN gaps, LTTB downsampling, recovery markers, overlaid channels, and fill-under-curve |
| `example_mixed_tiles` | 2×3 grid mixing FastSense optimized plots with raw MATLAB axes (bar, scatter, histogram). Demonstrates hybrid layout patterns |
| `example_dock` | FastSenseDock with 5 tabbed dashboards (Temperature, Power, Hydraulics, Electrical, Environmental) using datetime axes and synchronized zoom |
| `example_dock_disk` | Five disk-backed tabs with 35 sensors and ~100M total points distributed across tiles. Shows automatic memory-to-disk transitions and state-dependent dynamic thresholds |
| `example_dock_many_tabs` | 20 tabs in a single FastSenseDock window, exercising the scrollable tab bar left/right navigation |
| `example_linked` | Three linked subplots (pressure, temperature, vibration) with synchronized zoom/pan using LinkGroup |
| `example_multi_sensor_linked` | 4-channel real-time dashboard with linked axes, state-dependent alarms (idle/running/maintenance modes), and warning/critical level visualization |

## Data Handling & Patterns

| Example | Data Characteristics | Description |
|---------|--------|-------------|
| `example_nan_gaps` | 1M points with NaN dropouts | Seamless handling of missing data regions with no visual artifacts |
| `example_uneven_sampling` | Variable rate (10 Hz + 10 kHz bursts) | Event-driven data acquisition with sparse monitoring interrupted by dense measurement periods |
| `example_vibration` | 20M points @ 50 kHz | High-frequency accelerometer data with shaft harmonics and bearing fault detection |
| `example_ecg` | 5M points @ 1 kHz | Biomedical ECG with QRS complexes, T waves, baseline wander, and injected PVCs (arrhythmias) |
| `example_lttb_vs_minmax` | 5M damped sine wave | Side-by-side comparison of LTTB (shape-preserving) vs MinMax (extrema-preserving) downsampling with linked zoom |

## Visual Features & Styling

| Example | Description |
|---------|-------------|
| `example_alarm_bands` | 2M industrial dataset with 4-level alarm hierarchy (HH/H/L/LL). Color-coded bands with line style differentiation and violation marker toggle |
| `example_themes` | Same 10M dataset rendered in all 6 built-in themes (default, dark, light, industrial, scientific, ocean) plus color palette variants |
| `example_toolbar` | Interactive toolbar UI with data cursor (snap-to-nearest), crosshair hover, grid/legend toggle, Y-axis autoscale, PNG export, and metadata overlay. Live mode with file polling |
| `example_datetime` | 50M-point temperature series with datetime X-axis. Auto-adaptive tick labels (day/hour/minute/second precision based on zoom). Compares toolbar datetime formatting with/without FastSenseToolbar |
| `example_visual_features` | 2×2 FastSenseGrid showcasing addBand (alarm zones), addShaded (confidence intervals), addFill (area-under-curve), and addMarker (event annotations) |
| `example_navigator_overlay` | Standalone NavigatorOverlay (interactive zoom rectangle with dimming) for custom overview+detail view patterns |

## Sensor & Threshold Workflows

| Example | Description |
|---------|-------------|
| `example_sensor_static` | Basic Sensor with unconditional upper/lower static thresholds (e.g., warning 80, alarm 95) |
| `example_sensor_threshold` | Dynamic thresholds that switch based on StateChannel (machine mode: idle/running/evacuated). Each mode has its own alarm limits |
| `example_sensor_multi_state` | Two StateChannels (numeric machine mode + string zone identifier) with compound conditions (e.g., 'running AND zone_b') |
| `example_sensor_registry` | Complete SensorRegistry workflow: list(), get(), getMultiple(), printTable(), register(), unregister(), and interactive viewer() GUI |
| `example_sensor_dashboard` | 2×2 FastSenseGrid combining registry sensor retrieval with dynamic threshold rules and multi-panel layout |
| `example_sensor_todisk` | Sensor.toDisk() migration to SQLite-backed FastSenseDataStore for 100M+ point datasets with round-trip toMemory(), custom metadata columns, and disk-backed rendering |

## Event Detection

| Example | Description |
|---------|-------------|
| `example_event_detection_live` | Three mock industrial sensors (temp, pressure, vibration) with threshold violations. EventViewer UI with Gantt timeline, interactive table filtering, click-to-plot drill-down, violation highlighting, and live FastSense dashboard with 2-second file polling. Console logging via eventLogger() factory function |
| `example_event_viewer_from_file` | Event persistence workflow: detect events, auto-save to .mat with timestamped backups, open EventViewer.fromFile() with manual/auto-refresh. Simulates background detection updating the store while viewer polls for changes |
| `example_live_pipeline` | Complete LiveEventPipeline orchestration: state-dependent thresholds adapting to machine modes, DataSourceMap for multi-sensor data feeds, IncrementalEventDetector with severity escalation, EventStore with atomic writes and backup rotation, NotificationRule-based email routing, event snapshot PNG generation, and EventViewer auto-refresh |

## Dashboard Engine

| Example | Dashboard Size | Description |
|----------|---|-------------|
| `example_dashboard_engine` | 2×2 grid | Core DashboardEngine setup with sensor-bound FastSenseWidgets, state-dependent dynamic thresholds, JSON save/load, and programmatic widget management (setWidgetPosition, removeWidget) |
| `example_dashboard_all_widgets` | 6×6 grid | Gallery of all 14 widget types on a 24-column grid: FastSenseWidget, NumberWidget, GaugeWidget, StatusWidget, TableWidget, TextWidget, RawAxesWidget, TimelineWidget, HeatmapWidget, BarChartWidget, HistogramWidget, ScatterWidget, ImageWidget, MultiStatusWidget. Includes state-dependent thresholds, event timelines, and sensor binding |
| `example_dashboard_live` | 4×3 grid | DashboardEngine with live mode polling at 1 Hz. Real-time value updates, dynamic alarm logging, mode scheduling (idle/running/maintenance), EventStore integration, and "Live" toolbar toggle button |
| `example_dashboard_groups` | 3×3 grid | GroupWidget in three modes: panel (always visible), collapsible (toggle hide/show with height restoration), and tabbed (multiple views sharing one space). Nesting of NumberWidget, GaugeWidget, StatusWidget, FastSenseWidget children |
| `example_dashboard_info` | 2×2 grid | Dashboard with InfoFile property linking Markdown documentation (.md file). Toolbar "Info" button renders Markdown to HTML and opens in MATLAB browser, showing process diagrams and threshold tables inline |

## Disk-Backed Storage

| Example | Data Size | Description |
|---------|-----------|-------------|
| `example_disk_storage` | 50M–500M | FastSenseDataStore with SQLite chunked storage. Covers memory mode ('memory'), automatic spillover when exceeding MemoryLimit, forced disk mode, range queries, slice reads, zoom/pan re-downsampling from disk only, and metadata column operations (addColumn, getColumn, listColumns) |

## Sensor Detail & Navigator Views

| Example | Description |
|---------|-------------|
| `example_sensor_detail` | SensorDetailPlot combining main FastSense plot (state-dependent thresholds, event shading) with interactive NavigatorOverlay (draggable zoom rect, threshold bands). Shows zoom range methods (setZoomRange, getZoomRange) |
| `example_sensor_detail_basic` | Minimal SensorDetailPlot setup with default options (no state channels, simple thresholds) |
| `example_sensor_detail_dashboard` | Multiple SensorDetailPlots embedded in a FastSenseGrid, each with independent navigator and shared underlying sensor data |
| `example_sensor_detail_datetime` | SensorDetailPlot with datenum X-axis, human-readable time labels, and event highlighting around detected spikes |
| `example_sensor_detail_dock` | Comprehensive multi-tab FastSenseDock integrating SensorDetailPlots with independent navigators alongside plain FastSense tiles, all sharing datenum time axis and cross-tab event visualization |

## Widget Gallery

| Example | Widget Type(s) | Description |
|---------|---|-------------|
| `example_widget_fastsense` | FastSenseWidget | All data-binding modes: Sensor-bound with auto/disabled thresholds, inline XData/YData, and state-dependent threshold rules |
| `example_widget_number` | NumberWidget | Five configurations: Sensor binding (auto value/units/trend), custom format strings, value functions, static values, and struct-returning callbacks with trend indicators |
| `example_widget_gauge` | GaugeWidget | Four styles (arc, donut, bar, thermometer) with Sensor binding (auto range from thresholds), ValueFcn polling, color zones, and static values |
| `example_widget_status` | StatusWidget | Deriving alarm state from sensors (worst threshold violation), custom status functions, and static status values with color coding |
| `example_widget_table` | TableWidget | Three modes: static alarm logs (cell arrays), dynamic system status (DataFcn callbacks), and sensor-bound recent readings. Displays threshold violations in tabular format |
| `example_widget_barchart` | BarChartWidget | Vertical/horizontal orientations, DataFcn-sourced categorical data with labels, plain numeric arrays, and sensor-bound distributions |
| `example_widget_heatmap` | HeatmapWidget | Temperature grid (hour-of-day vs day-of-week with 'jet'), correlation matrices ('hot'), and sensor-bound vibration data reshaped to 2D with configurable colormaps |
| `example_widget_histogram` | HistogramWidget | Sensor-bound (with normal fit overlay) and DataFcn-sourced distributions including log-normal, bimodal, and batch cycle-time data with configurable bin counts |
| `example_widget_scatter` | ScatterWidget | 2D scatter plots with optional third-sensor color mapping. Shows temperature vs pressure (no color), temperature vs flow (colored by vibration), and other bivariate analysis patterns |
| `example_widget_timeline` | EventTimelineWidget | All data-source modes: static structs, Event objects, EventStore binding, callbacks, and filtered EventStore views. Gantt-style colored bars with time range sync |
| `example_widget_text` | TextWidget | Six configurations with different alignment (left/center/right), font sizes, and content types (header, status, timestamp, alert, full-width) |
| `example_widget_rawaxes` | RawAxesWidget | Four custom plot examples using different function signatures: @(ax), @(ax, sensor), @(ax, sensor, tRange), @(ax, tRange). Shows how arbitrary visualization logic embeds in dashboards |
| `example_widget_image` | ImageWidget | Procedurally generated images (grayscale topography, RGB thermal map, checkerboard pattern) with ImageFcn sources, captions, and scaling modes (fit/stretch) |
| `example_widget_multistatus` | MultiStatusWidget | Status grid for 8 sensors across three zones (ok/warning/alarm) with 'dot' and 'square' icon styles. Compact footer variant showing real-time operational status |

## Advanced Topics

| Example | Description |
|---------|-------------|
| `example_stress_test` | 5-tab FastSenseDock with 26 sensors across 5 industrial domains (vacuum chamber, motor diagnostics, environment, gas delivery) totaling ~86M points. Tests rendering performance, downsampling, threshold resolution, interactive zoom/pan at scale |
| `example_dynamic_thresholds_100M` | 10 sensors × 100M points = 1 billion datapoints. Two state channels (numeric machine mode, string recipe phase) with 6 threshold rules per sensor activating under specific state combinations. Demonstrates resolve() at extreme scale |

---

```mermaid
graph TB
    A["🚀 Quick Start"]
    A --> B["example_basic<br/>10M points"]
    A --> C["example_multi<br/>5 × 1M"]
    
    B --> D["Layouts"]
    C --> D
    
    D --> E["example_dashboard<br/>2×2 grid"]
    D --> F["example_dock<br/>5 tabs"]
    D --> G["example_linked<br/>3 linked subplots"]
    
    E --> H["Sensors & Thresholds"]
    F --> H
    
    H --> I["example_sensor_static<br/>Unconditional limits"]
    H --> J["example_sensor_threshold<br/>State-dependent rules"]
    
    I --> K["Event Detection"]
    J --> K
    
    K --> L["example_event_detection_live<br/>Live pipeline"]
    K --> M["example_event_viewer_from_file<br/>Persistence"]
    
    L --> N["Advanced"]
    M --> N
    
    N --> O["example_stress_test<br/>86M points"]
    N --> P["example_100M<br/>Extreme scale"]
    N --> Q["example_disk_storage<br/>500M+ points"]
    
    style A fill:#4CAF50,color:#fff
    style B fill:#2196F3,color:#fff
    style C fill:#2196F3,color:#fff
    style H fill:#FF9800,color:#fff
    style K fill:#f44336,color:#fff
    style N fill:#9C27B0,color:#fff
```

## Benchmarks

| Script | Measurement |
|--------|------------|
| `benchmark` | Render time, zoom latency, memory footprint: FastSense vs MATLAB plot() across 10K–500M points |
| `benchmark_zoom` | Per-frame zoom latency with getframe() GPU flush, p95 percentile calculation, effective FPS |
| `benchmark_features` | Rendering overhead of visual features (bands, shading, fills, markers, themes, dashboards) across 10K–10M scales |
| `benchmark_resolve` | Sensor.resolve() performance: naive O(N×R) vs optimized segment-based approach. Speedup factors for 10K–100M points |
| `benchmark_resolve_stress` | Extreme-scale stress test: 500M points, 2 state channels, ~5000 transitions each, 10K segment boundaries |
| `benchmark_datastore` | SQLite DataStore performance: write time, range query latency, slice read speed, disk footprint, memory efficiency vs .mat files |
| `benchmark_memory` | RAM scaling and performance differences: in-memory vs disk-backed sensors, toDisk/toMemory timing, resolve() with mixed backends |

## See Also

- [[Getting-Started]] — 14-step interactive tutorial
- [[Performance]] — Benchmark results and tuning guidelines
- [[API-Reference:-FastSense]] — Complete property and method reference
- [[Live-Mode-Guide]] — Real-time data streaming and file polling
- [[Dashboard-Engine-Guide]] — Widget-based UI system
