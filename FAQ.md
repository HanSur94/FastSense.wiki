# FAQ — FastSense & FastPlot

## General / Overview

### What is FastSense / FastPlot?

FastSense (formerly FastPlot) is an ultra-fast MATLAB/Octave time-series plotting library optimized for datasets ranging from 1,000 to 100+ million points. It achieves 212 FPS on 10M-point datasets through intelligent downsampling and optional SIMD-accelerated MEX kernels. The library comprises five integrated modules:

- **FastSense** — Core plotting with dynamic MinMax/LTTB downsampling, pyramid caching, and zoom/pan
- **Dashboard** — Tiled and tabbed layouts with 8 widget types (plots, numbers, gauges, tables, timelines)
- **SensorThreshold** — State-dependent threshold rules and violation detection
- **EventDetection** — Real-time and historical event tracking with Gantt visualization
- **WebBridge** — TCP-based integration with web browsers via REST/WebSocket

All components work standalone or in combination with zero external toolbox dependencies.

### Which MATLAB versions are supported?

**MATLAB:** R2020b and later (figure-based APIs).

**Octave:** 6.0+ (tested regularly via CI).

Both platforms receive equal support. Pure-MATLAB implementations work everywhere; optional MEX accelerators are compiled at first use with automatic fallback.

### What is the license?

See `LICENSE` file in the repository root. Check the wiki [Installation](wiki/Installation.md) page for license terms.

### Can I use FastSense with Simulink or Stateflow?

Not directly. FastSense is a plotting library for static or externally-updated data. For real-time Simulink streaming, export data to `.mat` files and use FastSense's live-mode file polling feature (see [Live Mode Guide](wiki/Live-Mode-Guide.md)).

---

## Setup

### How do I install FastSense?

1. Clone the repository:
   ```bash
   git clone https://github.com/HanSur94/FastSense.git
   cd FastSense
   ```

2. Run the installation script in MATLAB or Octave:
   ```matlab
   install
   ```

   This adds all library directories to the path, compiles MEX accelerators (if available), verifies core classes, and runs JIT warmup.

3. Verify installation by running an example:
   ```matlab
   example_basic
   ```

See [Installation](wiki/Installation.md) for detailed instructions.

### Do I need to compile MEX files?

No. The `install` script attempts MEX compilation automatically but falls back gracefully. Pure-MATLAB implementations are always available and correct; MEX provides optional 3–50x speedups. To skip MEX compilation (e.g., in CI), set the `FASTSENSE_SKIP_BUILD` environment variable.

### Can I use FastSense without installing?

Yes, for testing. Add the repo root to the MATLAB path and run `addpath(genpath('FastSense'))`. However, the `install` script is recommended for MEX compilation and JIT warmup.

### How do I report a bug or request a feature?

Open an issue on [GitHub Issues](https://github.com/HanSur94/FastSense/issues) with:
- MATLAB/Octave version
- Operating system and architecture
- Minimal reproducible code
- Expected vs. actual behavior

---

## Performance

### How fast is FastSense compared to standard `plot()`?

```mermaid
graph LR
    A["50M points<br/>std plot"]
    B["50M points<br/>FastSense"]
    A -->|FPS| C["~0.5 FPS<br/>5s/frame"]
    B -->|FPS| D["~200 FPS<br/>5ms/frame"]
    style A fill:#fcc
    style B fill:#cfc
    style D fill:#cfc
```

**Benchmarks** (50M-point sine wave, 100x zoom):

| Operation | Standard plot | FastSense | Speedup |
|-----------|---|---|---|
| Render | 2.0s | 5ms | **400x** |
| Zoom-in (10%) | Hangs (>30s) | 8ms | **3750x** |
| Zoom-out (full) | Hangs (>30s) | 15ms | **2000x** |
| Memory (in-memory) | 1.6GB | 0.5GB | **3.2x** |
| Memory (disk-backed) | — | 50MB | — |

See [Performance](wiki/Performance.md) for detailed benchmarks across all data sizes.

### What downsampling methods are available?

**MinMax** — Preserves peaks and valleys (spikes). Best for anomaly detection.

**LTTB** (Largest-Triangle-Three-Buckets) — Preserves visual shape by maximizing triangle area between consecutive points. Best for overall trend visualization.

Both are O(N) with MEX acceleration (10–50x faster). Automatic pyramid caching eliminates repeated downsampling on zoom.

```matlab
fp = FastSense('DefaultDownsampleMethod', 'minmax');  % or 'lttb'
```

### Can I tune performance further?

Yes, via [FastSenseDefaults](wiki/API-Reference:-Utilities.md):

```matlab
defaults = FastSenseDefaults();
defaults.DownsampleFactor = 1.5;        % default 2.0; lower = smoother
defaults.MinPointsToDownsample = 10000; % skip downsampling if < 10K points
defaults.PyramidReduction = 100;        % default 100; pyramid level step
```

See [Performance](wiki/Performance.md) for tuning guidance.

### Does disk storage slow down visualization?

No. Disk-backed `FastSenseDataStore` only loads chunks overlapping the visible range during zoom/pan. A 500M-point dataset on SSD sees <1ms latency for range queries. See [Performance](wiki/Performance.md) for benchmarks.

---

## Integration

### How do I use FastSense with a web frontend?

Use **WebBridge** — a TCP-based protocol for real-time data streaming and action invocation:

```matlab
engine = DashboardEngine('Name', 'Process Monitor');
w = engine.addWidget(FastSenseWidget('Sensor', tempSensor), ...
                     'Title', 'Temperature');
server = WebBridge(engine, 'Port', 5000);
server.serve();  % Start listening for web clients
```

A separate Python bridge (`fastsense-bridge` package) connects to MATLAB via TCP, serves a REST/WebSocket API, and hosts the web dashboard in a browser. See [WebBridge Guide](wiki/WebBridge-Guide.md) for complete setup.

### Can I integrate FastSense with Git for version control?

Yes. The `DashboardEngine` provides JSON save/load and `.m` script export:

```matlab
engine.saveJSON('myDashboard.json');
engine.exportScript('myDashboard.m');
```

Both formats are text-based and merge-friendly. Commit the `.m` file for reproducible dashboard definitions.

### Does FastSense work with CI/CD pipelines?

Yes. Headless rendering is supported via the `DeferDraw` and `ShowProgress` options:

```matlab
fp = FastSense('DeferDraw', true, 'ShowProgress', false);
fp.addLine(x, y);
% ... more configuration ...
fp.render();
drawnow;  % Force rendering off-screen
print(gcf, 'plot.png', '-dpng', '-r150');
```

GitHub Actions workflows are provided for testing (Octave on every PR, MATLAB weekly), benchmarking, and automated release packaging. See [CI/CD workflows](.github/workflows/) for examples.

### How do I stream live data to FastSense?

Use **live mode** with file polling:

```matlab
fp = FastSense('LiveMode', 'on', 'LiveFile', 'sensor_data.mat', ...
               'LiveVarX', 't', 'LiveVarY', 'temperature', ...
               'LiveInterval', 1);  % Poll every 1s
fp.addLine([], []);  % Create empty line
fp.render();
```

Or use **LiveEventPipeline** for continuous event detection with state channels and severity escalation. See [Live Mode Guide](wiki/Live-Mode-Guide.md).

### Can I export plots to PDF or PNG?

Yes, via the toolbar:

```matlab
fp = FastSense();
% ... add lines, render ...
toolbar = FastSenseToolbar(fp);
% User clicks "Export PNG" button → saves to file
```

Or programmatically:

```matlab
print(gcf, 'myplot.pdf', '-dpdf', '-r300');
```

---

## Architecture & Advanced

### How does the rendering pipeline work?

```mermaid
graph TD
    A["addLine X,Y<br/>addThreshold<br/>addBand"]
    B["render<br/>Validate"]
    C["Binary Search<br/>Find Visible Range"]
    D["Downsample<br/>MinMax/LTTB"]
    E["Create Graphics<br/>Axes, Lines, Patches"]
    F["onXLimChanged<br/>Zoom Callback"]
    G["Re-downsample<br/>Visible Range<br/>Pyramid Cache"]
    H["Update Graphics<br/>drawnow LimitRate"]
    
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -->|Loop| F
    
    style B fill:#ccf
    style C fill:#fcc
    style D fill:#fcc
    style E fill:#cfc
    style F fill:#fcf
    style G fill:#fcc
    style H fill:#cfc
```

**Key insights:**
- Downsampling is **render-once, re-downsample-on-zoom** — raw data is never stored on axes
- Binary search finds visible X range in O(log N) time
- Multi-level pyramid caches pre-computed MinMax/LTTB to avoid repeated full scans
- Zoom callback `onXLimChanged` triggers incremental re-downsampling (only visible range)
- Line objects render ~2× pixel width points (e.g., 2560 points on a 1280px-wide monitor)

See [Architecture](wiki/Architecture.md) for detailed pipeline description.

### What is a Sensor object and how does it relate to threshold rules?

A **Sensor** bundles time-series data (`X`, `Y`) with discrete state channels and conditional threshold rules:

```matlab
sensor = Sensor('Key', 'pressure', 'Name', 'Tank Pressure');
sensor.X = time;   % timestamps
sensor.Y = pressure;  % values

% Add state channels (machine mode, recipe phase, etc.)
state_mode = StateChannel('machine');
state_mode.X = [0, 100, 500];
state_mode.Y = [1, 2, 1];  % machine states
sensor.addStateChannel(state_mode);

% Add conditional threshold rules
rule1 = ThresholdRule(struct('machine', 1), 50);  % When machine==1, threshold is 50
rule2 = ThresholdRule(struct('machine', 2), 40);  % When machine==2, threshold is 40
sensor.addThresholdRule(rule1, 'Direction', 'upper', 'Label', 'Warn Hi');
sensor.addThresholdRule(rule2, 'Direction', 'upper', 'Label', 'Warn Hi');

% Resolve (precompute thresholds and violations)
sensor.resolve();

% Plot with thresholds
fp = FastSense();
fp.addSensor(sensor);
fp.render();
```

A single sensor can have multiple conflicting thresholds that activate only when specific state conditions are true. The `resolve()` method pre-computes all violations in a single vectorized pass. See [Sensors API](wiki/API-Reference:-Sensors.md) and [Use Case: Multi-Sensor Shared Threshold](wiki/Use-Case:-Multi-Sensor-Shared-Threshold.md).

### How are MEX accelerators organized?

All MEX source code is in `libs/FastSense/private/mex_src/` with a unified SIMD abstraction:

```
mex_src/
├── simd_utils.h              # SIMD dispatch (AVX2, NEON, SSE2, scalar)
├── binary_search_mex.c       # Binary search (3-20x speedup)
├── minmax_core_mex.c         # MinMax downsampling (5-10x)
├── lttb_core_mex.c           # LTTB downsampling (10-50x)
├── compute_violations_mex.c  # Violation detection (10-100x)
├── violation_cull_mex.c      # Fused violation culling (3-10x)
├── build_store_mex.c         # DataStore bulk write (100x)
├── resolve_disk_mex.c        # Disk-backed resolution (50x)
├── to_step_function_mex.c    # Step function conversion (10x)
└── mksqlite.c                # SQLite BLOB interface
```

**Architecture dispatch:** `simd_utils.h` auto-selects:
- **x86_64 with AVX2** → 4-wide double comparisons
- **x86_64 with SSE2** → 2-wide (fallback if AVX2 unavailable)
- **ARM64 with NEON** → 2-wide
- **Scalar fallback** → pure C loops

See [MEX Acceleration](wiki/MEX-Acceleration.md) for build details.

### How do I understand the codebase structure?

```
FastSense/
├── libs/
│   ├── FastSense/              # Core plotting library
│   │   ├── FastSense.m         # Main class
│   │   ├── FastSenseGrid.m     # Tiled layouts
│   │   ├── FastSenseDock.m     # Tabbed layouts
│   │   ├── FastSenseToolbar.m  # Interactive toolbar
│   │   ├── FastSenseTheme.m    # Theming
│   │   └── private/            # Private functions + MEX source
│   │
│   ├── Dashboard/              # Dashboard engine
│   │   ├── DashboardEngine.m   # Orchestrator
│   │   ├── DashboardWidget.m   # Base class
│   │   ├── FastSenseWidget.m   # Plot widget
│   │   ├── NumberWidget.m      # KPI widget
│   │   ├── GaugeWidget.m       # Gauge widget
│   │   └── ...                 # Other widget types
│   │
│   ├── SensorThreshold/        # Sensor modeling
│   │   ├── Sensor.m            # Core class
│   │   ├── StateChannel.m      # State modeling
│   │   ├── ThresholdRule.m     # Rule definition
│   │   └── SensorRegistry.m    # Sensor catalog
│   │
│   ├── EventDetection/         # Event detection
│   │   ├── EventDetector.m     # Violation detector
│   │   ├── Event.m             # Event class
│   │   ├── EventViewer.m       # Gantt timeline UI
│   │   └── LiveEventPipeline.m # Streaming orchestrator
│   │
│   └── WebBridge/              # Web integration
│       ├── WebBridge.m         # TCP server
│       └── WebBridgeProtocol.m # Message encoding
│
├── examples/                    # 80+ runnable examples
├── tests/                       # Unit & integration tests
├── benchmarks/                  # Performance benchmarks
├── scripts/                     # Build, test, doc generation
├── docs/                        # Design documents
├── .github/workflows/           # CI/CD pipelines
├── install.m                    # Installation script
└── README.md                    # Quick start
```

Start with [Getting Started](wiki/Getting-Started.md) for a 14-lesson tutorial, then explore [Examples](wiki/Examples.md) by category.

---

## Troubleshooting

### MEX compilation failed. Can I still use FastSense?

Yes. Pure-MATLAB implementations are always available and work identically. MEX provides optional speedups. Check `install` output for compilation errors, or run:

```matlab
build_mex('Verbose', true)
```

If compilation is not critical, set `FASTSENSE_SKIP_BUILD=1` and reinstall.

### My dashboard is slow with 20+ widgets. How do I optimize?

1. **Enable dirty-flag optimization** (automatic in recent versions): only widgets with updated data call `refresh()` per live tick.
2. **Use viewport culling**: off-screen widgets are not rendered.
3. **Stagger initial load**: allocate all panels first, then render widgets in batches to avoid blocking the figure.

See [Dashboard Engine Speed Optimization](docs/superpowers/specs/2026-03-19-dashboard-engine-speed-optimization-design.md).

### Why does zooming sometimes hang on very large datasets?

If a dataset is 100M+ points and you try to zoom without MEX acceleration, downsampling can take 1-2s. Enable MEX or reduce the dataset via `toDisk()` to use SQLite-backed storage with chunk-level filtering.

### How do I debug a Sensor violation detection issue?

Use `resolve()` with verbose output:

```matlab
sensor.resolve();
fprintf('Total violations: %d\n', length([sensor.ResolvedViolations.X]));
for i = 1:length(sensor.ResolvedViolations)
    rv = sensor.ResolvedViolations(i);
    fprintf('  Rule %d: %d violations\n', i, length(rv.X));
end
```

Then check threshold values and state channel activation times:

```matlab
getThresholdsAt(sensor, timeOfInterest)  % Returns active thresholds at specific time
```

### How do I contribute to FastSense?

See the repository's `CONTRIBUTING.md` (if present) or open an issue with a feature proposal. Areas for contribution:

- New widget types (HistogramWidget, HeatmapWidget, etc.)
- Documentation and examples
- Bug fixes with test coverage
- Performance improvements

All PRs require passing CI tests (Octave, MATLAB weekly) and code review.

---

## References

```mermaid
graph LR
    A["Home & Quick Start<br/>Installation<br/>Getting Started"]
    B["API References<br/>FastSense<br/>Dashboard<br/>Sensors<br/>Event Detection<br/>Themes"]
    C["Guides<br/>Live Mode<br/>Datetime<br/>Event Detection<br/>Dashboard Engine<br/>WebBridge"]
    D["Examples<br/>80+ code samples<br/>by category"]
    E["Advanced<br/>Architecture<br/>Performance<br/>MEX<br/>Design Specs"]
    
    A --> B
    A --> C
    A --> D
    B --> E
    C --> D
    
    style A fill:#cfc
    style B fill:#fcf
    style C fill:#ffc
    style D fill:#ccf
    style E fill:#ecc
```

- **Quick Start:** [Home](wiki/Home.md), [Installation](wiki/Installation.md)
- **Learning:** [Getting Started](wiki/Getting-Started.md) (14 lessons), [Examples](wiki/Examples.md) (80+ samples)
- **API:** [FastSense](wiki/API-Reference:-FastPlot.md), [Dashboard](wiki/API-Reference:-Dashboard.md), [Sensors](wiki/API-Reference:-Sensors.md), [Themes](wiki/API-Reference:-Themes.md)
- **Advanced:** [Architecture](wiki/Architecture.md), [Performance](wiki/Performance.md), [MEX](wiki/MEX-Acceleration.md)
- **Integration:** [Live Mode](wiki/Live-Mode-Guide.md), [WebBridge](wiki/WebBridge-Guide.md), [Dashboard Engine](wiki/Dashboard-Engine-Guide.md)
