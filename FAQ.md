# FastPlot Project FAQ

## General / Overview

### What is FastPlot?

FastPlot is an ultra-fast time series plotting library for MATLAB and GNU Octave, designed to visualize datasets from 1K to 100M+ points with interactive zoom/pan at 200+ FPS. It achieves 99.96% point reduction through smart downsampling algorithms while maintaining visual fidelity. The library includes sensor monitoring with state-dependent thresholds, event detection, dashboard layouts, and optional web-based visualization.

**Key libraries:**
- **FastSense**: Core plotting with dynamic downsampling, themes, and disk-backed storage
- **Dashboard**: Widget-based dashboard engine (24-column grid, edit mode, JSON persistence)
- **SensorThreshold**: Sensor data containers with condition-based threshold rules
- **EventDetection**: Event grouping, statistics, Gantt viewer, live pipeline
- **WebBridge**: TCP server for web visualization

See the [Architecture Overview](Architecture.md) for detailed system diagrams.

### What versions are supported?

- **MATLAB**: R2020b and later
- **GNU Octave**: 7.0 and later
- **Operating Systems**: Windows, macOS (Intel and Apple Silicon), Linux

Optional C MEX acceleration requires a C compiler:
- Windows: Microsoft Visual C++ (included with MATLAB)
- macOS/Linux: GCC or Clang

### What is the license?

FastPlot is distributed under the **MIT License**. See `LICENSE` file in the repository root for full terms.

---

## Setup

### How do I install FastPlot?

1. **Clone or download** the repository
2. **Run the install script**:
   ```matlab
   cd FastPlot
   install;
   ```

This adds all library paths and optionally compiles MEX accelerators. The script is idempotent—safe to run multiple times.

**Verify installation:**
```matlab
run_all_tests;           % Run full test suite
run_all_examples;        % Execute 23+ examples
```

### How do I enable MEX acceleration?

MEX compilation is optional and automatic on first run of `install;`. To manually rebuild:

```matlab
cd FastPlot
build_mex;
```

**Architecture support:**
- **x86_64**: AVX2 with SSE2 fallback
- **ARM64** (Apple Silicon): NEON intrinsics
- **Any platform**: Automatic scalar fallback if SIMD unavailable

To verify MEX is active:
```matlab
which minmax_core_mex    % Should show compiled .mexw64 / .mexa64 / etc.
```

To disable MEX and use pure MATLAB:
```matlab
delete FastSense/private/*.mex*
```

### Do I need any toolboxes?

No. FastPlot is pure MATLAB with zero toolbox dependencies. Optional MEX acceleration uses only standard C libraries bundled with MATLAB.

### How do I update FastPlot?

1. Pull latest changes from repository
2. Run `install;` again—all paths and MEX binaries are updated
3. Run `run_all_tests;` to verify

### Can I use FastPlot in Octave?

Yes. Octave 7+ is fully supported:
- Pure MATLAB code path works identically
- MEX compilation supported via `build_mex;` (uses GCC/Clang)
- All features available except web-based visualization (WebBridge)

---

## Performance

### How fast is FastPlot compared to standard plot()?

```
Dataset    | plot()     | FastSense  | Speedup
-----------|------------|------------|----------
10M points | 2.1 s      | 4.7 ms     | 450×
50M points | timeout*   | 18 ms      | ∞
100M pts   | OOM*       | 40 ms      | ∞
```

*`plot()` either hangs or runs out of memory on large datasets.

**Typical performance metrics:**
- 10M points: 4.7 ms zoom cycle (212 FPS)
- 50M points: 18 ms (56 FPS) 
- 100M points: 40 ms (25 FPS)
- Point reduction: 99.96% (10M→4K displayed)

See [Performance Guide](Performance.md) for detailed benchmarks and tuning options.

### Why is zoom/pan so fast?

Three techniques work together:

1. **MinMax/LTTB downsampling**: Reduces N points to ~2×pixel_width points (typically 4K for a 1920px axis)
2. **Binary search**: O(log N) lookup of visible range instead of O(N) scan
3. **Lazy multi-resolution pyramid**: Pre-computed downsampling levels for instant zoom-out on 50M+ datasets

Binary search + downsampling alone achieves 10–50× speedup. The pyramid provides another 10–100× at full zoom-out.

### What is the pyramid cache?

A lazy multi-resolution hierarchy where each level is ~100× smaller than the previous:

```
Level 0 (raw):  50,000,000 points  (800 MB)
Level 1:           500,000 points  (8 MB) — built on first zoom-out (~70ms with MEX)
Level 2:             5,000 points  (80 KB) — built on next zoom-out (~1ms)
```

Subsequent queries at the same zoom level are instant. The pyramid is invalidated when data changes, but since FastSense data is immutable after `addLine()`, this is safe and transparent.

### How does MEX acceleration help?

Three MEX functions use SIMD intrinsics (AVX2, NEON, SSE2) for structured operations:

| Function | Pure MATLAB | MEX + AVX2 | Speedup |
|----------|------------|------------|---------|
| `binary_search_mex` | – | 10–20× | Eliminates interpreter loop |
| `minmax_core_mex` | – | 3–10× | Vectorized min/max reduction |
| `lttb_core_mex` | – | 10–50× | Vectorized area calculation |

All MEX functions have pure-MATLAB fallbacks. If compilation fails, performance degrades gracefully but everything still works.

### How much memory does FastPlot use?

**In-memory storage** (default for <500M points):
```
10M points × 8 bytes × 2 (X+Y) = 160 MB
```

**Disk-backed storage** (automatic for >500M points or explicit `toDisk()`):
- SQLite with chunked BLOB storage reduces working set to ~1–2 MB
- Only visible viewport chunk loaded into RAM
- 100M+ point datasets can be explored with <100 MB peak memory

**Visualization overhead**:
- Downsampled data: ~32 KB (4K points)
- Graphics objects: <1 MB
- **Total during zoom/pan: <2 MB** vs 153 MB for standard `plot()`

See [Performance Guide](Performance.md) for memory tuning via `MemoryLimit` and `StorageMode` options.

### Can I turn off downsampling?

Yes, but not recommended for large datasets:

```matlab
fp = FastSense('DownsampleMethod', 'none');
fp.addLine(x, y);  % Warning issued if y has >5K points
fp.render();       % Slow, high memory, GPU churn
```

For selective control:
```matlab
fp = FastSense('MinPointsForDownsample', 1e5);  % Only downsample if >100K points
```

### How do I optimize for my use case?

```matlab
% Heavy zooming (50M+ points)
FastSenseDefaults.DefaultDownsampleMethod = 'minmax';  % Faster than LTTB
FastSenseDefaults.PyramidReduction = 100;
FastSenseDefaults.DownsampleFactor = 2;

% Real-time streaming (live mode)
FastSenseDefaults.LivePollInterval = 0.2;  % 200 ms polls
FastSenseDefaults.DeferDraw = true;        % Batch renders

% Memory-constrained (mobile, embedded)
FastSenseDefaults.MemoryLimit = 1e8;       % Force disk after 100M points
FastSenseDefaults.StorageMode = 'disk';    % Always use SQLite
```

---

## Integration

### How do I use FastPlot with other plotting libraries?

FastPlot is standalone and doesn't conflict with standard MATLAB plotting. You can mix:

```matlab
% FastSense for time-series
fp = FastSense('Parent', ax1);
fp.addLine(x, y);
fp.render();

% Standard plot() in a different axes
axes(ax2);
scatter(x, y);

% In a FastSenseGrid, mix FastSense and raw axes
fig = FastSenseGrid(2, 2);
fig.tile(1);  % FastSense tile
fig.axes(2);  % Raw MATLAB axes
```

### How do I integrate with my data pipeline?

**Live file polling** (auto-refresh from `.mat` files):
```matlab
fp = FastSense();
fp.addLine(x, y);
fp.render();
fp.runLive('my_data.mat', 'x', 'y', 'UpdateInterval', 1);  % Poll every 1s
```

**Sensor with external state channel**:
```matlab
s = Sensor('process');
s.X = t;
s.Y = signal;
sc = StateChannel('mode');
sc.X = mode_times;
sc.Y = mode_values;
s.addStateChannel(sc);
```

**Event detection pipeline**:
```matlab
cfg = EventConfig();
cfg.addSensor(sensor_obj, t, y);
events = cfg.runDetection();  % Returns Event array
```

See [Live Mode Guide](Live-Mode-Guide.md) and [Event Detection Guide](Event-Detection-Guide.md) for detailed workflows.

### How do I export plots?

```matlab
% PNG export via toolbar
% (Click the PNG icon in FastSenseToolbar)

% Programmatic export
fig = fp.hFigure;
exportgraphics(fig, 'plot.png', 'Resolution', 150);

% Vector export (slow, large file for many points)
exportgraphics(fig, 'plot.pdf', 'ContentType', 'vector');
```

### Can I use FastPlot with CI/CD?

Yes. All examples run headless:

```bash
# GitHub Actions
matlab -batch "install; run_all_tests;"

# Octave
octave --eval "install; run_all_tests;"
```

Benchmark results are exported as JSON:
```matlab
results = run_ci_benchmark();
% Outputs to github-action-benchmark JSON format
```

### How do I integrate with web dashboards?

Use **WebBridge** for real-time web visualization:

```matlab
% MATLAB side
eng = DashboardEngine('My Dashboard', 'Theme', 'dark');
eng.addWidget('fastsense', 1, 1, 6, 2, 'Sensor', sensor_obj);
eng.render();
eng.serve(8080);  % Start TCP server on port 8080

% Web browser
% Navigate to http://localhost:8080
% Real-time updates via WebSocket
```

See [WebBridge Guide](WebBridge-Guide.md) for protocol details and custom clients.

### How do I add custom widgets to the dashboard?

```matlab
classdef MyCustomWidget < DashboardWidget
    methods
        function render(obj)
            % Your rendering code
        end
        function refresh(obj)
            % Your update code
        end
        function type = getType(obj)
            type = 'mycustom';
        end
        function s = toStruct(obj)
            s = toStruct@DashboardWidget(obj);
            s.CustomField = obj.CustomField;
        end
    end
end

% Register in DashboardEngine
eng = DashboardEngine();
eng.addWidget('mycustom', 1, 1, 3, 2);
```

---

## Links to Detailed Guides

| Topic | Link |
|-------|------|
| **Getting Started** | [Getting Started Guide](Getting-Started.md) |
| **API Reference** | [FastSense API](API-Reference:-FastPlot.md), [Dashboard API](API-Reference:-Dashboard.md), [Sensors API](API-Reference:-Sensors.md) |
| **Examples** | [80+ Examples Index](Examples.md) |
| **Themes & Styling** | [Theme System](API-Reference:-Themes.md) |
| **Datetime Support** | [Datetime Guide](Datetime-Guide.md) |
| **Dashboard Layout** | [Dashboard Engine Guide](Dashboard-Engine-Guide.md) |
| **Live Monitoring** | [Live Mode Guide](Live-Mode-Guide.md) |
| **Event Detection** | [Event Detection Guide](Event-Detection-Guide.md) |
| **Web Integration** | [WebBridge Guide](WebBridge-Guide.md) |
| **Performance Tuning** | [Performance Guide](Performance.md) |
| **MEX Acceleration** | [MEX Acceleration Guide](MEX-Acceleration.md) |

---

## Troubleshooting

### FastSense is slow on my dataset

1. Verify MEX is compiled: `which minmax_core_mex`
2. Check point count: `numel(y)` — if >500M, use `toDisk()` mode
3. Reduce downsampling target: `DownsampleFactor = 1` (trades accuracy for speed)
4. Profile: `run_ci_benchmark();` to see bottleneck

### Memory usage is high

1. Enable disk storage: `fp.toDisk()` (automatic for >500M points)
2. Reduce `MemoryLimit`: `FastSenseDefaults.MemoryLimit = 1e8` (100M points)
3. Clear old figures: `close all`
4. Check for memory leaks: `memory` in MATLAB

### Violations aren't showing

1. Verify `ShowViolations = true` in `addThreshold()`
2. Check direction: 'upper' = Y > threshold, 'lower' = Y < threshold
3. Ensure data is rendered: `fp.render()`
4. Check threshold value — is it actually violated? Add debugging line

### Tests are failing

1. Run `install;` to reset paths
2. Clear persistent cache: `clearAllMemoizedCaches` (MATLAB) or restart Octave
3. Check MATLAB version: `version` should be R2020b+
4. Run individual test: `runtests('TestBinarySearch.m', 'Verbose')`

---

**Last Updated:** 2026-03-19  
**Version:** 2.0  
**Repository:** https://github.com/fastplot/fastplot-matlab
