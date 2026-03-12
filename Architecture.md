# Architecture

## Overview

FastPlot uses a render-once, re-downsample-on-zoom architecture. Instead of pushing millions of points to the GPU, it maintains a lightweight cache and re-downsamples only the visible range on every interaction.

## Project Structure

```
FastPlot/
├── setup.m                        # Path setup + MEX compilation
├── libs/
│   ├── FastPlot/                  # Core plotting engine
│   │   ├── FastPlot.m             # Main class
│   │   ├── FastPlotFigure.m       # Dashboard layout
│   │   ├── FastPlotDock.m         # Tabbed container
│   │   ├── FastPlotToolbar.m      # Interactive toolbar
│   │   ├── FastPlotTheme.m        # Theme system
│   │   ├── FastPlotDataStore.m    # SQLite-backed chunked storage
│   │   ├── SensorDetailPlot.m     # Sensor detail view with state bands
│   │   ├── NavigatorOverlay.m     # Minimap zoom navigator
│   │   ├── mksqlite.c             # SQLite3 MEX interface
│   │   └── private/               # Internal algorithms + MEX sources
│   ├── SensorThreshold/           # Sensor and threshold system
│   │   ├── Sensor.m
│   │   ├── StateChannel.m
│   │   ├── ThresholdRule.m
│   │   ├── SensorRegistry.m
│   │   └── private/               # Resolution algorithms
│   ├── EventDetection/            # Event detection and viewer
│   │   ├── Event.m
│   │   ├── EventDetector.m
│   │   ├── EventViewer.m
│   │   ├── LiveEventPipeline.m
│   │   ├── NotificationService.m
│   │   └── private/               # Violation grouping
│   └── Dashboard/                 # Dashboard engine (serializable)
│       ├── DashboardEngine.m
│       ├── DashboardLayout.m
│       ├── DashboardSerializer.m
│       └── ...
├── examples/                      # 30+ runnable examples
└── tests/                         # 30+ test suites
```

## Render Pipeline

1. User calls `render()`
2. Create figure/axes if not parented
3. Validate all data (X monotonic, dimensions match)
4. Allocate downsampling buffers based on axes pixel width
5. For each line: initial downsample of full range, create graphics object
6. Create threshold, band, shading, marker objects
7. Install XLim PostSet listener for zoom/pan events
8. Set axis limits, disable auto-limits
9. `drawnow` to display

## Zoom/Pan Callback

When the user zooms or pans:

1. XLim listener fires
2. Compare new XLim to cached value (skip if unchanged)
3. For each line:
   - Binary search visible X range — O(log N)
   - Select pyramid level with sufficient resolution
   - Build pyramid level lazily if needed
   - Downsample visible range to ~4,000 points
   - Update hLine.XData/YData (dot notation for speed)
4. Recompute violation markers (fused SIMD with pixel culling)
5. If LinkGroup active: propagate XLim to linked plots
6. `drawnow limitrate` (caps display at 20 FPS)

## Downsampling Algorithms

### MinMax (default)
For each pixel bucket, keep the minimum and maximum Y values. Preserves signal envelope and extreme values. Fast O(N/bucket) per bucket.

### LTTB (Largest Triangle Three Buckets)
Visually optimal downsampling that preserves signal shape by maximizing triangle area between consecutive buckets. Better visual fidelity but slightly slower.

Both algorithms handle NaN gaps by segmenting contiguous non-NaN regions independently.

## Lazy Multi-Resolution Pyramid

Problem: At full zoom-out with 50M+ points, scanning all data is O(N).

Solution: Pre-computed MinMax pyramid with configurable reduction factor (default 100x per level):

```
Level 0: Raw data         (50,000,000 points)
Level 1: 100x reduction   (   500,000 points)
Level 2: 100x reduction   (     5,000 points)
```

On zoom, the coarsest level with sufficient resolution is selected. Full zoom-out reads level 2 (5K points) and downsamples to ~4K in under 1ms.

Levels are built lazily on first access — the first zoom-out pays a one-time build cost (~70ms with MEX), subsequent queries are instant.

## MEX Acceleration

Optional C MEX functions with SIMD intrinsics (AVX2 on x86_64, NEON on arm64):

| Function | Speedup | Description |
|----------|---------|-------------|
| binary_search_mex | 10-20x | O(log n) visible range lookup |
| minmax_core_mex | 3-10x | Per-pixel MinMax reduction |
| lttb_core_mex | 10-50x | Triangle area computation |
| violation_cull_mex | significant | Fused detection + pixel culling |
| compute_violations_mex | significant | Batch violation detection for resolve() |
| resolve_disk_mex | significant | SQLite disk-based sensor resolution |
| build_store_mex | 2-3x | Bulk SQLite writer for DataStore init |
| mksqlite | — | SQLite3 interface with typed BLOB support |

All share a common `simd_utils.h` abstraction layer. If MEX is unavailable, pure-MATLAB implementations are used with identical behavior.

## Sensor Threshold Resolution

The `Sensor.resolve()` algorithm is segment-based:

1. Collect all state-change timestamps from all StateChannels
2. For each segment between state changes:
   - Evaluate which ThresholdRules match the current state
   - Group rules with identical conditions
3. Assign threshold values per segment
4. Detect violations using SIMD-accelerated comparison

Complexity: O(S x R) where S = state segments and R = rules, instead of O(N x R) per-point evaluation.

## Disk-Backed Data Storage

For datasets exceeding available memory (100M+ points), `FastPlotDataStore` provides SQLite-backed chunked storage:

1. Data is split into chunks (~10K-500K points each, auto-tuned)
2. Each chunk stored as a pair of typed BLOBs (X and Y) with X range metadata
3. On zoom/pan, only chunks overlapping the visible range are loaded
4. Pre-computed L1 MinMax pyramid for instant zoom-out

The bulk write path uses `build_store_mex` — a single C call that writes all chunks with SIMD-accelerated Y min/max computation, replacing ~20K mksqlite round-trips.

If SQLite is unavailable, a binary file fallback is used automatically.

## Theme Inheritance

```
Element override  >  Tile theme  >  Figure theme  >  'default' preset
```

Each level fills in only the fields it specifies; unspecified fields cascade from the next level.
