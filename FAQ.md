# FAQ: FastSense Dashboard Project

## General / Overview

### What is FastSense?

FastSense is a MATLAB/Octave visualization platform for ultra-fast time-series plotting and real-time sensor monitoring. It handles 100M+ data points at 200+ FPS using intelligent downsampling (MinMax, LTTB), state-dependent threshold rules, live event detection, and interactive dashboards. The core library is pure MATLAB with optional C MEX acceleration via SIMD intrinsics (AVX2, ARM NEON).

**Core value:** Plot massive datasets, define sensor thresholds, detect violations, build rich interactive dashboards—all without external toolboxes.

See the [Home wiki page](wiki/Home.md) for metrics and feature overview.

### What MATLAB/Octave versions are supported?

- **MATLAB:** R2020b or later
- **Octave:** 7.0 or later

Earlier versions are not supported due to required language features (string arrays, certain handle class behaviors, modern graphics APIs).

### What is the license?

FastSense is open-source under the **MIT License**. See `LICENSE.txt` in the repository root.

### Does FastSense require toolboxes?

**No.** FastSense is pure MATLAB/Octave with zero required toolboxes. Optional C MEX acceleration (3–50× speedup) requires a C/C++ compiler (GCC, Clang, or MSVC), which you may already have. MEX is optional; pure-MATLAB fallbacks are always available.

---

## Setup / Installation

### How do I install FastSense?

```matlab
cd /path/to/FastSense
install
```

The `install.m` script adds all library paths, auto-detects your platform, optionally compiles MEX files, and runs a quick sanity check. It's idempotent—safe to call multiple times.

**Detailed instructions:** See [Installation wiki page](wiki/Installation.md).

### What if MEX compilation fails?

No problem. FastSense falls back to pure-MATLAB implementations automatically. Performance will be 3–10× slower on downsampling-heavy workloads, but full functionality is preserved.

To manually rebuild MEX later:
```matlab
cd libs/FastSense
build_mex
```

### Can I run FastSense on Octave?

Yes. Most features work identically. Some notes:

- **Datetime support:** Octave only supports `datenum`, not MATLAB `datetime` objects.
- **Live mode blocking:** Octave's `runLive()` is a blocking loop (no async timers); MATLAB's timer-based live mode is non-blocking.
- **WebBridge:** Python bridge requires Python 3.9+ on your system.

See the [Getting Started guide](wiki/Getting-Started.md) for Octave-specific examples.

### How do I verify my installation?

```matlab
% Run the full test suite
run_all_tests

% Run a simple example
example_basic
```

Both should complete without errors. Test output shows passed/failed counts.

---

## Performance / Optimization

### How fast can FastSense plot data?

Typical performance on modern hardware (i7/M1):
- **10M points:** Zoom in <100ms, interactive 30+ FPS at deep zoom
- **50M points:** Initial render ~500ms, zoom <200ms
- **100M points:** Stress test—requires disk-backed storage (via `FastSenseDataStore`)

See the [Performance wiki page](wiki/Performance.md) for detailed benchmarks.

### Why is my plot slow?

Likely causes and fixes:

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Initial render takes >2s | Too many points or slow downsampling | Switch to `'minmax'` downsampling (faster than LTTB) or reduce pyramid reduction factor |
| Zoom latency >500ms | No pyramid cache built | Zoom once to build cache; subsequent zooms are fast. Or pre-build via `buildPyramid()` |
| Memory spike >1GB | Data too large for RAM | Use disk-backed storage: `Sensor.toDisk()` or `FastSenseDataStore` |
| Violations render slowly | Too many violation markers | Use `downsample_violations()` or toggle `setViolationsVisible(false)` |

**Pro tip:** Enable MEX compilation for 3–50× speedup on downsampling (the bottleneck for >10M points).

### How do I optimize for live updates?

```matlab
% Good: incremental updates on FastSenseWidget
w = FastSenseWidget('Sensor', sensor);
d.addWidget(w);
d.render();
% Later, in live loop:
w.update();  % Fast: only re-downsamples visible range

% Avoid: full refresh() on every tick
d.onLiveTick();  % Slower; calls refresh() on all widgets
```

For dashboards with 20+ widgets, use dirty flags:
```matlab
d.markDirty(widgetIndex);  % Mark only changed widgets
d.onLiveTick();             % Refreshes only dirty widgets
```

---

## Integration / External Use

### How do I integrate FastSense with other MATLAB tools?

FastSense exposes a clean API for embedding in larger workflows:

```matlab
% Create a Sensor from external data
s = Sensor('Name', 'Temperature', 'X', timestamps, 'Y', temperatures);
s.addStateChannel(StateChannel('Machine', machine_mode_x, machine_mode_y));
s.addThreshold(ThresholdRule('Alert', 50, 'upper', 'Color', [1 0 0]));
s.resolve();

% Plot standalone
fp = FastSense();
fp.addSensor(s);
fp.render();

% Or embed in a dashboard
d = DashboardEngine('Name', 'Factory Monitor');
d.addWidget('fastsense', 'Sensor', s, 'Position', [1 1 12 4]);
d.render();
```

**No changes needed** to your existing MATLAB code—FastSense is purely additive.

### Can I use FastSense with Simulink?

Indirectly. Export Simulink logged data to `.mat` files, then load into FastSense:

```matlab
% In Simulink: save SimulationData to 'sim_data.mat'
data = load('sim_data.mat');
s = Sensor('X', data.time, 'Y', data.signal);
```

See [examples/example_disk_storage.m](examples/example_disk_storage.m) for working patterns.

### How do I export plots for reports?

```matlab
fp = FastSense();
% ... add lines, thresholds, render ...

% PNG export
fp.exportPNG('my_plot.png', 1200, 800);  % 1200×800 pixels

% MATLAB figure export (native)
print(fp.hFigure, 'my_plot.pdf', '-dpdf', '-r300');
```

Or use the interactive toolbar (right-click gear icon → PNG Export).

### Can I use FastSense in a CI/CD pipeline?

Yes. Run headless (no display):

```matlab
% In CI runner:
setenv('DISPLAY', ':99');  % Xvfb on Linux
fp = FastSense('Visible', false);
fp.addLine(x, y);
fp.render();
fp.exportPNG('report.png');
exit
```

Tests use this pattern—see `run_all_tests.m` for details.

### How do I set up live monitoring with FastSense?

Use `LiveEventPipeline` for end-to-end real-time detection:

```matlab
% Define sensors with thresholds
sensors = {...
    Sensor('Temp', 'MatFile', 'live_data.mat', 'KeyName', 'temperature')
    Sensor('Pressure', 'MatFile', 'live_data.mat', 'KeyName', 'pressure')
};

% Create a live pipeline
config = EventConfig('Sensors', sensors);
pipeline = LiveEventPipeline(config);
pipeline.start();  % Runs a 15s timer, reads from live_data.mat, detects events

% In your data writer (separate process/thread):
while true
    % Append new samples to live_data.mat (atomic writes!)
    % Pipeline will pick up changes on next tick
    pause(0.1);
end
```

See [Event Detection Guide](wiki/Event-Detection-Guide.md) and [Live Mode Guide](wiki/Live-Mode-Guide.md).

### How do I integrate FastSense with a web dashboard?

Use **WebBridge** to stream data to a browser:

```matlab
d = DashboardEngine('Name', 'Factory Dashboard');
d.addWidget('fastsense', 'Sensor', sensor1);
d.addWidget('number', 'Sensor', sensor2);
d.render();

% Expose to web
d.serve('port', 8080);

% Open http://localhost:8080 in browser
```

See [WebBridge Guide](wiki/WebBridge-Guide.md) for setup and architecture.

---

## Mermaid Architecture Diagrams

### Data Flow: From Sensor to Display

```mermaid
graph TD
    A["Sensor.X, Sensor.Y<br/>(raw time-series)"]
    B["Sensor.resolve()<br/>(apply thresholds)"]
    C["ResolvedThresholds<br/>ResolvedViolations<br/>ResolvedStateBands"]
    D["FastSense.addSensor()"]
    E["FastSense.render()"]
    F["Binary search + Downsampling<br/>(MinMax or LTTB)"]
    G["Render to axes<br/>(line, threshold, marker objects)"]
    
    A --> B --> C --> D --> E --> F --> G
```

### Dashboard Widget Hierarchy

```mermaid
graph TD
    A["DashboardWidget<br/>(abstract base)"]
    B["FastSenseWidget"]
    C["NumberWidget"]
    D["GaugeWidget"]
    E["StatusWidget"]
    F["GroupWidget<br/>(container)"]
    G["RawAxesWidget"]
    H["Other Widgets<br/>(Table, Text, etc.)"]
    
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    
    F -->|contains| A
```

### Event Detection Pipeline

```mermaid
graph LR
    A["DataSource<br/>(live .mat files)"]
    B["IncrementalEventDetector"]
    C["EventStore<br/>(.mat file)"]
    D["EventViewer<br/>(figure UI)"]
    E["NotificationService<br/>(email alerts)"]
    
    A -->|fetchNew| B
    B -->|events| C
    C -->|load| D
    B -->|escalated events| E
```

### Zoom/Pan Interaction

```mermaid
graph TD
    A["User changes XLim<br/>(zoom/pan)"]
    B["axes.XLim listener fires"]
    C["Binary search<br/>on downsampling pyramid"]
    D["Select appropriate<br/>pyramid level"]
    E["Download + re-downsample<br/>visible range"]
    F["Update line/threshold<br/>graphics objects"]
    
    A --> B --> C --> D --> E --> F
```

---

## Troubleshooting

### Why does my dashboard render slowly on first load?

Large dashboards (20+ widgets) may take 2–5s to allocate panels and realize all widgets. This is normal—each widget must render its axes, lines, and markers sequentially. Use staggered realization to unblock the figure:

```matlab
% In custom code:
d.Layout.allocatePanels();  % Creates placeholder panels (~100ms)
drawnow;                     % Unblock figure
d.realizeBatch(1:5);         % Render first batch of widgets
```

Or upgrade to the latest version for automatic viewport culling (renders only visible widgets).

### My FastSenseWidget shows a blank axes after live update.

Likely cause: `UseGlobalTime = true` and the global time slider is outside the data range.

Check:
```matlab
w = d.Widgets{i};  % Get widget
disp(w.UseGlobalTime);  % Should be false for independent plots
% If true and data is recent, manually set xlim:
w.FastSenseObj.hAxes.XLim = [w.Sensor.X(1), w.Sensor.X(end)];
```

### GroupWidget collapse leaves a gap in the layout.

This is a known issue (Phase 2). Workaround: manually call reflow after collapse:

```matlab
g.collapse();
d.Layout.reflow();  % Recompacts grid
```

### Detached widget doesn't update with main dashboard.

Detached widgets are read-only mirrors. Ensure the main dashboard's live timer is running:

```matlab
disp(d.IsLive);     % Should be true
isrunning(d.LiveTimer);  % Should be true
```

If live mode is off, click the Live button in the toolbar or call:
```matlab
d.startLive();
```

### MEX compilation fails on Windows.

Windows requires Microsoft Visual C++ Build Tools (MinVW does not work for MATLAB). Install from https://visualstudio.microsoft.com/downloads/, then retry:

```matlab
build_mex
```

If issues persist, FastSense falls back to pure-MATLAB implementations (slower but functional).

---

## Contributing & Support

### Where do I report bugs?

Open an issue on GitHub: https://github.com/HanSur94/FastSense/issues

Include:
- MATLAB/Octave version
- Operating system
- Minimal reproduction script
- Error message (if any)

### How can I contribute?

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Add tests in `tests/suite/` for new code
4. Run `run_all_tests` to verify
5. Submit a pull request with a clear description

See `.planning/codebase/CONVENTIONS.md` for coding standards.

### Where is the documentation?

- **Wiki:** https://github.com/HanSur94/FastSense/wiki (guides, tutorials, API reference)
- **API Reference:** `wiki/API-Reference-*.md` files (auto-generated)
- **Examples:** `examples/` directory (80+ runnable scripts)
- **Getting Started:** [Getting Started Guide](wiki/Getting-Started.md)

### What is the project roadmap?

See `.planning/ROADMAP.md` and `.planning/milestones/` for current and future work. The v1.0 milestone (multi-page dashboards, detachable widgets, collapsible sections, info tooltips) is complete as of April 2026.

---

**Last updated:** 2026-04-03  
**For API details, see:** [API Reference Pages](wiki/API-Reference:-FastSense.md)
