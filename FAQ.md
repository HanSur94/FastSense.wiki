# FAQ — FastSense Project

## General / Overview

### What is FastSense?

FastSense is an ultra-fast time-series plotting library for MATLAB and GNU Octave designed to render 1,000 to 100+ million data points with fluid 60+ FPS interactive zoom and pan. It combines dynamic downsampling (MinMax and LTTB algorithms), multi-level pyramid caching, SIMD-accelerated MEX kernels, and intelligent viewport culling to deliver responsive visualization of massive datasets without exhausting memory or GPU.

**Key capabilities:**
- 212 FPS zoom responsiveness on 10M-point datasets
- 99.96% point reduction via intelligent downsampling
- State-dependent threshold rules with violation markers
- Sensor bundling with discrete state channels
- Event detection and real-time monitoring pipelines
- Widget-based dashboards (DashboardEngine)
- Web bridge for remote visualization

See [Home](wiki/Home.md) for a complete overview and quick-start examples.

### What languages and versions does FastSense support?

**Primary languages:**
- MATLAB R2020b and later
- GNU Octave 7.0 and later

**Languages used in implementation:**
- **MATLAB/Octave** — All core plotting, sensor, dashboard, and event detection classes
- **C with SIMD intrinsics** — MEX accelerators (binary_search, minmax_core, lttb_core, violation_cull, compute_violations, build_store, mksqlite)
- **Python 3.8+** — WebBridge server (optional, for web visualization)
- **JavaScript (ES6)** — Web frontend for browser-based dashboards

### What license does FastSense use?

FastSense is open-source under the **MIT License**. You are free to use, modify, and distribute the software for personal, academic, and commercial purposes, subject only to preserving the license notice and copyright.

---

## Setup & Installation

### How do I install FastSense?

**Quickest path:**

1. Clone or download the repository.
2. Run the setup script from the repo root:
   ```matlab
   cd /path/to/FastSense
   install
   ```
   This adds all library paths, detects your system architecture, and optionally compiles MEX accelerators if a C compiler is available.

3. Verify installation:
   ```matlab
   help FastSense
   run('examples/example_basic.m')
   ```

**Manual setup (if `install` fails):**
```matlab
addpath(genpath(pwd))  % Add entire repo to path
```

See [Installation](wiki/Installation.md) for detailed system requirements (C compiler, MATLAB/Octave versions) and troubleshooting.

### Do I need a C compiler to use FastSense?

**No.** FastSense works entirely in pure MATLAB/Octave without any compiled code. MEX accelerators are optional performance enhancements (3–50x speedup on downsampling and binary search).

If a C compiler is detected during `install`, MEX files are compiled automatically. Otherwise, pure-MATLAB fallbacks are used transparently with identical behavior.

### How do I compile MEX accelerators?

After installation, run:
```matlab
build_mex
```

The script detects your platform (x86_64 with AVX2, ARM64 with NEON, etc.) and applies appropriate SIMD compilation flags. MATLAB R2020b+ uses its default compiler; Octave uses GCC. Compilation takes 30–60 seconds. On success, MEX binaries are copied to dependent library directories.

See [MEX Acceleration](wiki/MEX-Acceleration.md) for architecture-specific details and fallback behavior.

### What are the system requirements?

| Component | Requirement |
|-----------|-------------|
| **OS** | Windows, macOS (Intel/Apple Silicon), Linux |
| **MATLAB** | R2020b or later (R2025b tested) |
| **Octave** | 7.0 or later |
| **RAM** | ≥4 GB for typical use; ≥16 GB for 100M-point datasets |
| **C Compiler** | (optional) GCC 9+, Clang 11+, or MSVC 2019+ for MEX compilation |
| **Python** | 3.8+ (optional, for WebBridge server) |

### Can I use FastSense on GNU Octave?

**Yes.** FastSense is fully compatible with GNU Octave 7.0+, including:
- All plotting, sensor, and dashboard functionality
- MEX compilation (uses GCC automatically)
- WebBridge client support (server runs on Python side)

Known Octave-specific behavior:
- `datetime` objects are not available (use `datenum` instead)
- Listener-based linked axes are unavailable (use manual `LinkGroup` configuration)
- Figure event callbacks have different timing; see [Live Mode Guide](wiki/Live-Mode-Guide.md)

---

## Performance & Optimization

### How fast is FastSense compared to MATLAB's `plot()` function?

```
Dataset Size    MATLAB plot()    FastSense    Speedup
─────────────────────────────────────────────────────
10K points      12 ms            2 ms         6x
100K points     >500 ms          3 ms         170x
1M points       Out of memory    8 ms         —
10M points      Out of memory    4.7 ms       —
100M points     Out of memory    15 ms        —
```

FastSense achieves **4.7 ms per zoom cycle (212 FPS)** on 10M points through intelligent downsampling to ~4K screen pixels, O(log N) binary search, and fused SIMD operations.

See [Performance](wiki/Performance.md) for detailed benchmarks and tuning options.

### What downsampling methods does FastSense support?

**Built-in methods:**

| Method | Algorithm | Behavior | Best for |
|--------|-----------|----------|----------|
| `'minmax'` | MinMax bucketing | Preserves peaks/valleys within each pixel bucket | General-purpose (default) |
| `'lttb'` | Largest-Triangle-Three-Buckets | Preserves visual shape via area maximization | Smooth curves, trend analysis |
| `'lttb-log'` | LTTB with logarithmic area | Preserves shape on log-scale Y-axes | Scientific/financial data |
| `'none'` | No downsampling | All points sent to GPU (slow for >100K) | <10K points, precise markers |

Configure at construction or per-line:
```matlab
fp = FastSense('DefaultDownsampleMethod', 'lttb');
fp.addLine(x, y, 'DownsampleMethod', 'minmax');  % Override
```

See [Performance](wiki/Performance.md) for method comparison and tuning guidance.

### How can I optimize rendering for my dashboard?

**Live mode with many widgets:**

1. **Enable dirty-flag caching** — Skip refreshing unchanged widgets:
   ```matlab
   de.useDirtyFlags = true;  % DashboardEngine property
   ```

2. **Reduce refresh interval** — Update less frequently:
   ```matlab
   de.LiveUpdateInterval = 2;  % seconds (default 1)
   ```

3. **Limit downsampling factor** — Reduce computation on very large datasets:
   ```matlab
   FastSenseDefaults().DownsampleFactor = 0.5;  % default 1
   ```

4. **Viewport culling** — Skip rendering off-screen widgets:
   ```matlab
   de.CullOffscreenWidgets = true;
   ```

5. **Compile MEX** — 3–10x speedup on downsampling:
   ```matlab
   build_mex
   ```

See [Dashboard Engine Guide](wiki/Dashboard-Engine-Guide.md) and [Performance](wiki/Performance.md) for detailed tuning tables.

### How do I handle datasets larger than RAM?

FastSense provides **disk-backed storage** via `FastSenseDataStore` (SQLite-based):

```matlab
s = Sensor('X', t, 'Y', y, 'StorageMode', 'disk', 'MemoryLimit', 500e6);
% Data larger than 500 MB is automatically offloaded to .fpdb SQLite file
```

Key features:
- Automatic spillover when data exceeds memory limit
- Lazy loading — only visible data chunks are loaded during zoom
- Threshold resolution and rendering work transparently with disk-backed data
- Custom metadata columns via `addColumn()`

Benchmark: **50M points in <15 ms render time** with <100 MB peak memory.

See [Disk Storage](examples/example_disk_storage.m) for examples.

---

## Integration & CI/CD

### How do I integrate FastSense with my build/test pipeline?

FastSense includes a comprehensive CI/CD setup:

**GitHub Actions workflows:**
- `tests.yml` — Runs Octave tests on every push/PR; optional MATLAB tests weekly
- `release.yml` — Tags trigger automated changelog, version bump, and release packaging
- `generate-docs.yml` — Auto-generates API docs on source changes
- `benchmark.yml` — Performance regression detection with GitHub Pages charts
- `examples.yml` — Smoke tests on all 80+ examples

**Running tests locally:**
```matlab
cd /path/to/FastSense
run('tests/run_all_tests.m')
```

See [CI/CD Documentation](wiki/Architecture.md#continuous-integration) for workflow details and integration patterns.

### How do I export a dashboard to a web application?

Use **WebBridge**, a bidirectional TCP/NDJSON communication system that exposes FastSense dashboards to web browsers:

```matlab
% MATLAB side
de = DashboardEngine(cfg);
web_bridge = WebBridge(de, 'Port', 8080);
web_bridge.serve();  % Starts TCP server and web UI
```

```python
# Python bridge server handles HTTP/WebSocket communication
# (included in FastSense repo, runs separately)
```

Then open `http://localhost:8080` in a browser to view the dashboard with real-time data updates.

**Features:**
- Real-time data streaming via WebSocket
- Remote action invocation (buttons, controls)
- Custom polling intervals
- Multi-client support

See [WebBridge Guide](wiki/WebBridge-Guide.md) and [example_dashboard_live.m](examples/example_dashboard_live.m) for complete setup.

### Can I serialize dashboards to JSON for sharing/persistence?

**Yes.** `DashboardEngine` has built-in JSON and MATLAB script serialization:

```matlab
% Save to JSON
de.saveConfig('my_dashboard.json');

% Save to executable MATLAB script
de.saveAsScript('my_dashboard.m');

% Load from either format
de2 = DashboardEngine.loadConfig('my_dashboard.json');
```

JSON includes all widget configurations, positions, themes, and sensor bindings. Scripts are executable MATLAB functions that reconstruct the dashboard programmatically — useful for version control and code review.

See [DashboardSerializer](wiki/API-Reference:-Dashboard.md) for format details.

---

## Advanced Topics & Architecture

```mermaid
graph TB
    subgraph FastSense["FastSense Core"]
        direction TB
        FS["FastSense"]
        BS["Binary Search"]
        MM["MinMax Downsample"]
        LTTB["LTTB Downsample"]
        Pyr["Pyramid Cache"]
    end

    subgraph SensorThreshold["Sensor/Threshold System"]
        direction TB
        Sensor["Sensor"]
        StateChannel["StateChannel"]
        ThresholdRule["ThresholdRule"]
        Resolve["Resolve<br/>(Violation Detection)"]
    end

    subgraph EventDetection["Event Detection"]
        direction TB
        EventDetector["EventDetector"]
        EventConfig["EventConfig"]
        EventStore["EventStore"]
        EventViewer["EventViewer"]
    end

    subgraph Dashboard["Dashboard Engine"]
        direction TB
        DE["DashboardEngine"]
        FSW["FastSenseWidget"]
        NumberW["NumberWidget"]
        GaugeW["GaugeWidget"]
        GroupW["GroupWidget"]
    end

    subgraph WebBridge["Web Bridge"]
        direction TB
        WB["WebBridge<br/>TCP/NDJSON"]
        PY["Python Server<br/>REST/WebSocket"]
        JS["Web UI<br/>JavaScript+uPlot"]
    end

    Sensor -->|has| StateChannel
    Sensor -->|has| ThresholdRule
    Sensor -->|calls| Resolve
    ThresholdRule -->|condition| Resolve
    
    Resolve -->|violations| EventDetector
    EventDetector -->|events| EventConfig
    EventConfig -->|storage| EventStore
    EventStore -->|display| EventViewer

    FS -->|uses| BS
    FS -->|uses| MM
    FS -->|uses| LTTB
    FS -->|caches| Pyr
    
    Sensor -->|plot| FSW
    FSW -->|embeds| FS
    NumberW -->|reads| Sensor
    GaugeW -->|reads| Sensor
    GroupW -->|contains| FSW
    GroupW -->|contains| NumberW
    
    DE -->|manages| FSW
    DE -->|manages| NumberW
    DE -->|manages| GaugeW
    DE -->|manages| GroupW
    
    DE -->|exposes| WB
    WB -->|talks to| PY
    PY -->|serves| JS
```

### What is the data flow in the render pipeline?

```mermaid
sequenceDiagram
    participant User
    participant FastSense
    participant Downsample as Downsample<br/>Kernel
    participant GPU as GPU<br/>Graphics
    participant Cache as Pyramid<br/>Cache

    User->>FastSense: addLine(x, y)
    FastSense->>FastSense: Validate X (sorted)
    FastSense->>Cache: Build L0 pyramid<br/>(full data)
    
    User->>FastSense: render()
    FastSense->>Downsample: Binary search visible [XMin, XMax]
    Downsample->>Downsample: Locate data indices [lo, hi]
    Downsample->>Cache: Query L1/L2 levels
    Cache-->>Downsample: ~4K MinMax pairs
    Downsample->>GPU: sendPoints(x, y, colors)
    GPU->>User: Frame displayed
    
    User->>FastSense: Zoom/Pan (new XLim)
    FastSense->>FastSense: onXLimChanged callback
    FastSense->>Downsample: Binary search new [XMin, XMax]
    Downsample->>Cache: Query appropriate pyramid level
    Cache-->>Downsample: ~4K points for new viewport
    Downsample->>GPU: sendPoints(x, y) update
    GPU->>User: Frame displayed<br/>(4.7ms latency = 212 FPS)
```

**Key insight:** Downsampling always targets ~4K screen pixels regardless of input size. A 100M-point dataset becomes ~4K points in a few milliseconds via pyramid lookup + SIMD comparison. No GPU memory exhaustion, no stalls.

See [Architecture](wiki/Architecture.md) for design rationale and [Performance](wiki/Performance.md) for bottleneck analysis.

### How does state-dependent threshold resolution work?

```mermaid
graph LR
    subgraph Input["Input"]
        D["Sensor Data<br/>X, Y"]
        SC["State Channels<br/>machine, zone"]
        TR["Threshold Rules<br/>condition structs"]
    end
    
    subgraph Segment["Segment Boundary<br/>Detection"]
        SCT["StateChannel<br/>transition times"]
        SCM["Merge all<br/>timestamps"]
        SEG["Sort unique<br/>→ segments"]
    end
    
    subgraph Evaluation["Per-Segment<br/>Evaluation"]
        EVAL["Check condition<br/>at segment start"]
        ACTIVE["Collect active<br/>segments"]
    end
    
    subgraph Violation["Vectorized<br/>Violation Detection"]
        BSEARCH["Binary search<br/>sensor indices"]
        COMPARE["SIMD compare<br/>Y vs threshold"]
        VIOL["Collect violation<br/>indices"]
    end
    
    Input --> Segment
    Segment --> Evaluation
    Evaluation --> Violation
    Violation --> Output["Output<br/>Violations + Thresholds"]
    
    style Segment fill:#e1f5ff
    style Evaluation fill:#f3e5f5
    style Violation fill:#e8f5e9
```

**Example:**
```
Data: 1M points, X=[0..1000]
States: machine in [1, 2, 1] at times [0, 100, 500]
Rules: machine==1 → upper threshold 50
       machine==2 → upper threshold 70

Segments created: [0, 100], [100, 500], [500, 1000]
  Segment 1 (0–100): machine==1 ✓ active, threshold=50
  Segment 2 (100–500): machine==2 ✓ active, threshold=70
  Segment 3 (500–1000): machine==1 ✓ active, threshold=50

Violations detected:
  Segment 1: Y > 50 → 145 violation points (indexed relative to segment)
  Segment 2: Y > 70 → 89 violation points
  Segment 3: Y > 50 → 201 violation points

Result: 435 violations from 1M points, computed in ~50ms (MEX) vs 5s (old O(N*R) approach)
```

See [Sensor Threshold Optimization](docs/plans/2026-03-09-sensor-threshold-optimization-design.md) for full algorithm and MEX implementation details.

### How do I run the test suite?

**MATLAB:**
```matlab
cd /path/to/FastSense
run('tests/run_all_tests.m')
```

**Octave:**
```bash
cd /path/to/FastSense
octave --eval "run('tests/run_all_tests.m')"
```

**GitHub Actions (CI):**
- Every push/PR runs Octave tests (fast, 5 min)
- Weekly schedule runs MATLAB tests (slower, 30 min) with coverage reporting

See [tests/run_all_tests.m](tests/run_all_tests.m) and `.github/workflows/tests.yml` for details.

### Where can I find examples of using FastSense?

80+ examples are included in the `examples/` directory covering:

| Category | Examples |
|----------|----------|
| **Basic** | `example_basic.m`, `example_multi.m`, `example_nan_gaps.m` |
| **Dashboards** | `example_dashboard.m`, `example_dashboard_9tile.m`, `example_dashboard_engine.m` |
| **Sensors/Thresholds** | `example_sensor_registry.m`, `example_sensor_threshold.m`, `example_sensor_todisk.m` |
| **Event Detection** | `example_event_detection_live.m`, `example_event_viewer_from_file.m` |
| **Live Mode** | `example_dashboard_live.m`, `example_live_pipeline.m` |
| **Datetime** | `example_datetime.m`, `example_sensor_detail_datetime.m` |
| **Disk Storage** | `example_disk_storage.m`, `example_dock_disk.m` |
| **Stress Tests** | `example_100M.m`, `example_stress_test.m` |
| **Widgets** | `example_widget_*.m` (fastsense, number, gauge, status, table, etc.) |

Run all examples at once:
```matlab
run('examples/run_all_examples.m')
```

See [Examples](wiki/Examples.md) for full index with descriptions.

---

## Troubleshooting & Support

### MEX compilation fails — what should I do?

```
Error: No MEX compiler found / compiler not supported
```

**Solution:** FastSense works without MEX using pure-MATLAB fallbacks. Continue using the library normally — performance will be ~3–10x slower on downsampling but still usable for datasets up to ~10M points.

To enable MEX:
1. Install a C compiler:
   - **Windows:** Microsoft Visual C++ 2019+ or MinGW (GCC 9+)
   - **macOS:** Xcode Command Line Tools (`xcode-select --install`)
   - **Linux:** GCC 9+ (usually pre-installed)

2. Tell MATLAB/Octave to use it:
   ```matlab
   mex -setup c  % MATLAB: select compiler
   ```

3. Re-run `build_mex`

See [Installation](wiki/Installation.md) for compiler-specific guidance.

### Zoom is slow on my 50M-point dataset — why?

**Most likely:** Downsampling factor is too aggressive, or MEX is not compiled.

1. **Check if MEX is compiled:**
   ```matlab
   which binary_search_mex
   ```
   If empty, compile: `build_mex`

2. **Check downsampling factor:**
   ```matlab
   defs = FastSenseDefaults();
   fprintf('DownsampleFactor = %.2f\n', defs.DownsampleFactor);
   ```
   If > 1, reduce to 0.5 or 1.0 for faster downsampling (fewer pixels per bucket).

3. **Profile the render:**
   ```matlab
   profile on
   fp.render()
   profile off
   profview
   ```
   Look for bottlenecks in `minmax_downsample` or `binary_search`. If not MEX, those are the culprits.

4. **Use disk storage:**
   ```matlab
   s = Sensor('X', t, 'Y', y, 'StorageMode', 'disk');
   ```

### My Octave code has different behavior than MATLAB — what's incompatible?

| Feature | MATLAB | Octave | Workaround |
|---------|--------|--------|-----------|
| `datetime` objects | ✓ | ✗ | Use `datenum` instead |
| Listener-based event callbacks | ✓ | Limited | Use manual `LinkGroup` for linking |
| Figure undocking | ✓ | ✗ | Create separate figure |
| MEX compilation | ✓ | ✓ | Octave uses GCC, same SIMD support |
| `categorical` arrays | ✓ | Limited | Use cell string arrays |
| `table` arrays | ✓ | Limited | Use struct arrays instead |

All plotting, sensor, dashboard, and event detection functionality is fully compatible on Octave 7.0+.

### Where can I get help or report bugs?

- **GitHub Issues:** Report bugs and feature requests at [FastSense/issues](https://github.com/HanSur94/FastSense/issues)
- **Discussions:** Ask questions and share ideas at [FastSense/discussions](https://github.com/HanSur94/FastSense/discussions)
- **Wiki:** Comprehensive documentation at [wiki/Home.md](wiki/Home.md)
- **Examples:** 80+ runnable examples in `examples/` directory

---

## Quick Links

- **Getting Started:** [Getting-Started.md](wiki/Getting-Started.md)
- **API Reference:** [API-Reference:-FastSense.md](wiki/API-Reference:-FastSense.md)
- **Dashboard Guide:** [Dashboard-Engine-Guide.md](wiki/Dashboard-Engine-Guide.md)
- **Event Detection:** [Event-Detection-Guide.md](wiki/Event-Detection-Guide.md)
- **Performance Tuning:** [Performance.md](wiki/Performance.md)
- **Architecture Overview:** [Architecture.md](wiki/Architecture.md)
- **Examples Index:** [Examples.md](wiki/Examples.md)
