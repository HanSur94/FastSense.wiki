# FastSense FAQ

## General / Overview

### What is FastSense?
FastSense is an ultra-fast time-series plotting library for MATLAB (R2020b+) and GNU Octave (7+) designed to handle massive datasets (100M+ points) with smooth interactive zoom/pan. It combines smart downsampling, multi-resolution caching, and optional SIMD-accelerated MEX kernels to achieve 50–100× speedup over MATLAB's native `plot()` function while using minimal GPU memory (0.06 MB vs 153 MB for 10M points).

**Key libraries:**
- **FastSense** — Core plotting with themes and downsampling
- **Dashboard** — 8 widget types arranged on responsive grids
- **SensorThreshold** — Tag-based sensor data with state-dependent thresholds
- **EventDetection** — Threshold violation detection with Gantt viewer
- **WebBridge** — REST API for web-based visualization

See [[Home]] for overview and key metrics.

### What MATLAB versions are supported?
FastSense requires **MATLAB R2020b or later** or **GNU Octave 7+**. No toolboxes are needed. The codebase uses only built-in MATLAB/Octave functionality (handle classes, `containers.Map`, graphics objects) plus optional MEX acceleration for performance-critical kernels.

See [[Installation]] for detailed version requirements and compatibility notes.

### What is the license?
FastSense is distributed under the MIT License. See `LICENSE.txt` in the repository root.

### Is there a Python version?
No native Python version, but the **WebBridge** component (included) provides REST and WebSocket APIs, enabling Python clients to query MATLAB/FastSense data in real time. See `bridge/python/` for a reference Python FastAPI consumer and `examples/06-webbridge/example_webbridge_dashboard.py` for a matplotlib dashboard example.

### Can I use FastSense in production?
Yes. FastSense has been stress-tested with 100M+ point datasets, multi-month continuous monitoring, and high-frequency live updates (10+ Hz). The event detection pipeline supports persistent storage and email notifications. However, review [[Performance]] and [[MEX-Acceleration]] to optimize for your specific workload.

---

## Setup

### How do I install FastSense?
Run `install.m` in the repository root. This adds all library paths and compiles MEX accelerators automatically:

```matlab
>> cd /path/to/fastsense
>> install
```

On first run, MEX compilation may take 30–60 seconds depending on your CPU. Subsequent calls are instant (caching enabled). Compilation requires a supported C/C++ compiler (included with MATLAB; Octave uses gcc/clang).

See [[Installation]] for detailed instructions and troubleshooting.

### Can I skip MEX compilation?
Yes. Set the environment variable before calling `install`:
```bash
export FASTSENSE_SKIP_BUILD=1
matlab -r "install"
```

FastSense gracefully falls back to pure-MATLAB implementations, though performance will be 3–50× slower on large datasets. MEX is optional but strongly recommended for interactive 10M+ point plots.

### How do I verify the installation?
Run the test suite:
```matlab
>> tests/run_all_tests
```

Expected output: ~70+ tests passing. Two pre-existing failures are normal (related to deprecated features deferred to future work).

Alternatively, run a quick example:
```matlab
>> examples/run_all_examples
```

This launches 23 interactive examples showcasing all major features.

### What if MEX compilation fails?
Check the build log in `scripts/build_mex.log` for error details. Common issues:
- **No C compiler:** Install MATLAB's C/C++ compiler support via `mex -setup C++`
- **Missing SQLite:** The bundled SQLite3 amalgamation should work; if not, contact support
- **ARM64 (Apple Silicon):** Use NEON SIMD flags; auto-detected in `build_mex.m`

If compilation still fails, MEX is optional; FastSense runs with pure-MATLAB fallbacks.

---

## Performance

### How fast is FastSense?
On 10M points:
- **Zoom cycle:** 4.7 ms (212 FPS interactive response)
- **Point reduction:** 99.96% (10M → ~4K displayed points)
- **GPU memory:** 0.06 MB (vs 153 MB for MATLAB's `plot()`)
- **Speedup:** 50–100× faster than MATLAB `plot()` at 10M+ point scales

See [[Performance]] for detailed benchmarks, tuning guidance, and bottleneck analysis.

### How can I optimize for my dataset?
1. **Use MEX acceleration** — 3–50× speedup on downsampling kernels
2. **Choose the right downsampling algorithm:**
   - **MinMax** (default) — Fastest, preserves extremes
   - **LTTB** — Best visual shape, 10% slower
   - **None** — Accurate but slowest; only for <100K points
3. **Disk-backed storage** — For datasets >available RAM, use `FastSenseDataStore` (SQLite)
4. **Live mode polling** — Configure interval to match data arrival rate (15–30s typical)

See [[Live-Mode-Guide]] and `FastSenseDefaults()` for configuration options.

### What is the memory usage?
- **Rendered points:** ~8 bytes/point (double X and Y)
- **Display memory:** ~4000 rendered points regardless of input size
- **Pyramid cache:** ~33% of input data size (compressed min/max levels)
- **SQLite disk mode:** ~0.5 bytes/point (heavily compressed)

For 100M points:
- Memory mode: ~800 MB + pyramid cache (~250 MB) = ~1 GB RAM
- Disk mode: SQLite file on disk, ~50 MB memory footprint

---

## Integration

### How do I save and load dashboards?
Dashboards are saved as JSON (human-readable and version-safe):

```matlab
% Create and save
d = DashboardEngine('MyDash');
d.addWidget('fastsense', 'Sensor', s1);
d.addWidget('status', 'Sensor', s2);
d.save('mydash.json');

% Load
d2 = DashboardEngine.load('mydash.json');
d2.render();
```

Alternatively, export as a MATLAB `.m` script:
```matlab
d.exportScript('mydash.m');
% Later: run mydash.m to recreate the dashboard programmatically
```

See [[Dashboard-Engine-Guide]] for layout options, widget types, and serialization details.

### Can I use FastSense with external data sources?
Yes. Three patterns:

**Pattern 1: Pull from .mat files (live mode)**
```matlab
fp = FastSense();
fp.addLiveFcn(@() load('sensor_data.mat').Y, 'Interval', 5);
fp.startLive();
```

**Pattern 2: Push data via updateData**
```matlab
fp = FastSense();
line_idx = fp.addLine([], [], 'DisplayName', 'Stream');
% In your data loop:
fp.updateData(line_idx, newX, newY);
```

**Pattern 3: LiveEventPipeline with DataSource**
```matlab
pipeline = LiveEventPipeline();
pipeline.DataSourceMap.add('sensor1', MatFileDataSource('path/to/file.mat'));
pipeline.start();
```

See [[Live-Mode-Guide]] for polling intervals, file formats, and error handling.

### How do I integrate FastSense into a CI/CD pipeline?
FastSense includes a benchmark suite (`scripts/run_ci_benchmark.m`) that generates JSON output compatible with GitHub Actions, GitLab CI, and other platforms:

```bash
matlab -r "scripts/run_ci_benchmark; exit" > benchmark.json
```

Results include dataset sizes, zoom cycles, and dashboard render times. Configure thresholds to fail builds if performance regresses beyond 110%.

See [[Performance]] for baseline metrics and `.github/workflows/benchmark.yml` for CI integration example.

### Can I use FastSense with Simulink or other MATLAB packages?
FastSense has no toolbox dependencies and plays well with Simulink:
- **Logged signals:** Extract and plot via `getTimeSeries()` helper
- **Real-time monitoring:** Use WebBridge REST API to query live data from Simulink
- **Dashboards:** Embed FastSense tiles in Simulink-driven GUIs via `uipanel` containers

However, dashboard edit mode (drag/resize) requires a standalone MATLAB figure; it cannot be embedded in Simulink model windows.

### How do I export plots as images or data?
FastSense includes built-in export via the toolbar:

```matlab
fp = FastSense();
fp.addLine(x, y);
fp.render();
% User clicks "Export PNG" button → saves to file

% Programmatic export:
fp.exportImage('myplot.png', 'png');
fp.exportData('mydata.mat', 'mat');  % Raw line data + thresholds
```

Export includes visible data at current zoom level (not the full dataset), preserving the user's interactive view.

---

## Architecture & Data Flow

```mermaid
graph TB
    A["Raw Data<br/>Sensor / File"] -->|"addTag / addLine"| B["FastSense Instance"]
    B -->|"Downsampling<br/>O(log N) binary search"| C["Pyramid Cache<br/>Multi-level MinMax"]
    C -->|"Per-zoom selection"| D["Rendered Points<br/>~4K for any size"]
    D -->|"Graphics draw"| E["Interactive Plot"]
    E -->|"User zoom/pan"| B
    
    A -->|"State channels"| F["StateTag"]
    F -->|"Conditions"| G["MonitorTag<br/>Derived signal"]
    G -->|"Violations"| H["EventDetection"]
    H -->|"Gantt timeline"| I["EventViewer"]
    
    B -->|"Widget + Layout"| J["DashboardEngine"]
    J -->|"JSON save/load"| K["Persistence"]
    J -->|"TCP bridge"| L["WebBridge<br/>→ Python/JS"]
    
    style A fill:#e3f2fd
    style B fill:#fff9c4
    style E fill:#c8e6c9
    style H fill:#f3e5f5
    style J fill:#ffe0b2
    style L fill:#ffccbc
```

See [[Architecture]] for detailed component descriptions, optimization techniques, and data flow through the zoom/pan pipeline.

---

## FAQ by Category

See the wiki navigation in [[Home#Navigation]] for links to detailed guides:
- **Getting started:** [[Getting-Started]], [[Examples]]
- **Core plotting:** [[API-Reference:-FastSense]], [[Performance]]
- **Dashboards:** [[Dashboard-Engine-Guide]], [[API-Reference:-Dashboard]]
- **Sensors & thresholds:** [[API-Reference:-Sensors]], [[Event-Detection-Guide]]
- **Advanced topics:** [[MEX-Acceleration]], [[Architecture]], [[WebBridge-Guide]]
- **Use cases:** [[Use-Case:-Multi-Sensor-Shared-Threshold]]

---

## Contributing & Support

### How do I report bugs or request features?
Open an issue on the [GitHub repository](https://github.com/your-org/fastsense/issues) with:
1. MATLAB/Octave version
2. Dataset size and type (synthetic, .mat file, etc.)
3. Minimal reproducible example
4. Expected vs. actual behavior

### Can I contribute code?
Yes! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Write tests following existing patterns in `tests/suite/`
4. Run the test suite to ensure no regressions
5. Submit a pull request with a clear description

See `.github/CONTRIBUTING.md` for style guidelines and code review process.

### Is there a roadmap for v2.1 or v3.0?
The current v2.0 milestone focuses on the Tag-based domain model (unified sensors, thresholds, and derived signals). Future work includes:
- **v2.1:** Real-time collaborative dashboards (multi-user sync via WebBridge)
- **v3.0:** GPU-accelerated downsampling for ultra-high-frequency data (1M+ Hz)
- **v3.0+:** Interactive 3D time-surface rendering, advanced ML-based anomaly detection

See [[ROADMAP.md]] in `.planning/` for detailed phase planning and current status.
