# Configuration

FastSense and its companion libraries provide comprehensive configuration options for controlling performance, visual styling, data handling, and operational behavior. This page documents all available configuration options, their defaults, and how to override them.

## Overview

Configuration in FastSense follows a layered approach:

1. **Environment Variables** — Override defaults at startup (prefixed `FASTSENSE_`)
2. **FastSenseDefaults.m** — Project-wide settings cached per session
3. **FastSenseTheme.m** — Visual styling presets and customization
4. **Per-instance Properties** — Class-level properties on FastSense, DashboardEngine, Sensor, etc.
5. **Method Parameters** — Fine-grained control passed to specific operations

---

## FastSense Configuration

### Core Properties

| Property | Type | Default | Description | Environment Variable |
|---|---|---|---|---|
| `DownsampleFactor` | double | `100` | Target points per screen pixel for initial view | `FASTSENSE_DOWNSAMPLE_FACTOR` |
| `DefaultDownsampleMethod` | char | `'minmax'` | Initial downsampling algorithm (`'minmax'`, `'lttb'`, `'none'`) | `FASTSENSE_DOWNSAMPLE_METHOD` |
| `PyramidReduceFactor` | double | `100` | Reduction ratio per pyramid level (pre-computed levels) | `FASTSENSE_PYRAMID_REDUCE` |
| `BinarySearchChunkSize` | integer | `10000` | Points per chunk for binary search operations | `FASTSENSE_BSEARCH_CHUNK` |
| `Theme` | char \| struct | `'default'` | Color scheme and visual styling | `FASTSENSE_THEME` |
| `Scale` | char | `'linear'` | Y-axis scaling (`'linear'`, `'log'`) | `FASTSENSE_SCALE` |
| `StorageMode` | char | `'auto'` | Data storage (`'auto'`, `'memory'`, `'disk'`) | `FASTSENSE_STORAGE_MODE` |
| `MemoryLimit` | double | `2e9` (2 GB) | Max bytes before auto-offload to disk | `FASTSENSE_MEMORY_LIMIT` |
| `DeferDraw` | logical | `false` | Suppress `drawnow` calls (batch mode) | `FASTSENSE_DEFER_DRAW` |
| `ShowProgress` | logical | `true` | Display progress bar during long operations | `FASTSENSE_SHOW_PROGRESS` |
| `LiveInterval` | double | `1.0` | Live polling interval in seconds | `FASTSENSE_LIVE_INTERVAL` |
| `LinkGroup` | char | `''` | Shared axes group for linked zoom/pan | `FASTSENSE_LINK_GROUP` |
| `XType` | char | `'numeric'` | X-axis type (`'numeric'`, `'datenum'`) | `FASTSENSE_XTYPE` |

### Rendering Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Background` | [R G B] | `[1 1 1]` | Figure background color (overridden by Theme) |
| `XLabel` | char | `'X'` | Horizontal axis label |
| `YLabel` | char | `'Y'` | Vertical axis label |
| `Title` | char | `''` | Plot title |
| `GridVisible` | logical | `true` | Show grid lines (from theme) |
| `LegendVisible` | logical | `true` | Show legend box (togglable via toolbar) |
| `AspectRatio` | char | `'auto'` | Axis aspect ratio control |

### Performance Tuning

| Property | Type | Default | Description | Notes |
|---|---|---|---|---|
| `ViolationCullPixels` | integer | `1` | Min pixels per violation marker (culling threshold) | Reduces over-plotting; increase for sparse violation display |
| `ViewportBuffer` | double | `0.1` | Extra % of data loaded outside xlim | Enables smooth panning without immediate re-downsample |
| `MaxLiveHistoryPoints` | integer | `1e6` | Max points retained in live mode before trimming | Prevents unbounded memory growth |
| `ZoomUpdateDebounce` | double | `0.05` | Seconds between zoom callback re-evaluation | Prevents excessive callbacks during rapid zoom |

### Example Configuration

```matlab
% Via properties
fp = FastSense(...);
fp.DownsampleFactor = 50;              % More aggressive downsampling
fp.DefaultDownsampleMethod = 'lttb';   % Preserve shape over extrema
fp.Theme = FastSenseTheme('dark', 'ColorPalette', 'muted');
fp.StorageMode = 'disk';               % Force SQLite storage
fp.MemoryLimit = 5e9;                  % 5 GB before auto-offload
fp.ShowProgress = false;               % Suppress progress bar

% Via environment variables (before MATLAB starts)
setenv('FASTSENSE_DOWNSAMPLE_FACTOR', '75');
setenv('FASTSENSE_THEME', 'industrial');
setenv('FASTSENSE_STORAGE_MODE', 'memory');
setenv('FASTSENSE_SHOW_PROGRESS', '0');
```

---

## Dashboard Engine Configuration

### Properties

| Property | Type | Default | Description | Environment Variable |
|---|---|---|---|---|
| `Title` | char | `'Dashboard'` | Dashboard window title | `FASTSENSE_DASHBOARD_TITLE` |
| `Theme` | char \| struct | `'dark'` | Dashboard theme (`'dark'`, `'light'`, `'industrial'`, `'scientific'`) | `FASTSENSE_DASHBOARD_THEME` |
| `GridColumns` | integer | `24` | Responsive grid column count | `FASTSENSE_GRID_COLUMNS` |
| `LiveMode` | logical | `false` | Enable/disable periodic updates | `FASTSENSE_LIVE_MODE` |
| `LiveInterval` | double | `5.0` | Live polling interval in seconds | `FASTSENSE_LIVE_INTERVAL` |
| `EditMode` | logical | `false` | Enable drag-and-drop widget editing | — |
| `InfoFile` | char | `''` | Path to markdown documentation for Info button | — |
| `FontSize` | integer | `10` | Base font size (scales with theme) | `FASTSENSE_DASHBOARD_FONTSIZE` |

### Widget Grid Defaults

| Property | Type | Default | Description |
|---|---|---|---|
| `DefaultRowHeight` | double | `100` | Height of one grid row in pixels |
| `DefaultGapWidth` | double | `10` | Horizontal spacing between widgets in pixels |
| `DefaultGapHeight` | double | `10` | Vertical spacing between widgets in pixels |
| `AutoCompact` | logical | `true` | Move widgets up to fill gaps automatically |

### Example Configuration

```matlab
% Dashboard with custom theme and live mode
d = DashboardEngine('Title', 'Process Monitor', ...
                     'Theme', 'industrial', ...
                     'LiveMode', true, ...
                     'LiveInterval', 2.0);

d.addWidget(FastSenseWidget(...), 'Position', [1, 1, 12, 3]);
d.addWidget(NumberWidget(...), 'Position', [13, 1, 6, 1]);
d.render();
```

---

## Sensor & Threshold Configuration

### Sensor Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Key` | char | `''` | Unique sensor identifier (used by registry) |
| `Name` | char | `''` | Display name (defaults to Key) |
| `Units` | char | `''` | Physical units (e.g., `'°C'`, `'bar'`) |
| `ID` | char | `''` | Hardware/channel identifier |
| `Source` | char | `''` | Data source description |
| `X` | double array | `[]` | Time or x-coordinate data |
| `Y` | double array | `[]` | Measured values |
| `StorageMode` | char | `'memory'` | `'memory'`, `'disk'`, or `'auto'` |

### Threshold Rule Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Condition` | struct | `struct()` | State conditions (empty = always active) |
| `Value` | double | `NaN` | Threshold level |
| `Direction` | char | `'upper'` | `'upper'` (>) or `'lower'` (<) |
| `Label` | char | `'Threshold'` | Display name in legend |
| `Color` | [R G B] | `[]` | Line color (auto-selected if empty) |
| `LineStyle` | char | `'-'` | MATLAB line style (`'-'`, `'--'`, `':'`, `'-.'`) |
| `ShowViolations` | logical | `true` | Display violation markers |
| `LineWidth` | double | `2.0` | Threshold line width |

### State Channel Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `KeyName` | char | `''` | State variable name (e.g., `'machine_mode'`) |
| `X` | double array | `[]` | Timestamps of state transitions |
| `Y` | double \| cell array | `[]` | State values (numeric or string) |

### Example Configuration

```matlab
% Create sensor with multi-state thresholds
s = Sensor('Key', 'reactor_temp', 'Name', 'Reactor Temperature', 'Units', '°C');

% Add state channel (machine mode)
sc = StateChannel('KeyName', 'machine_mode');
sc.X = [0, 100, 500];                    % Transition times
sc.Y = [1, 2, 1];                        % States: idle=1, running=2
s.addStateChannel(sc);

% Add state-dependent thresholds
s.addThresholdRule(struct('machine_mode', 1), 60, ...   % Idle: warn at 60°C
                   'Direction', 'upper', 'Label', 'Idle Warn Hi');
s.addThresholdRule(struct('machine_mode', 2), 80, ...   % Running: warn at 80°C
                   'Direction', 'upper', 'Label', 'Running Warn Hi');
s.addThresholdRule(struct('machine_mode', 2), 95, ...   % Running: alarm at 95°C
                   'Direction', 'upper', 'Label', 'Running Alarm Hi');

% Load data and resolve thresholds
s.X = linspace(0, 500, 5000);
s.Y = 70 + 5*sin(2*pi*s.X/200);
resolved = s.resolve();  % Computes violations, state-dependent
```

---

## Event Detection Configuration

### EventConfig Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `MinDuration` | double | `0.0` | Minimum event duration (debounce in seconds) |
| `MaxCallsPerEvent` | integer | `1` | Max times `OnEventStart` fires per event |
| `OnEventStart` | function_handle | `[]` | Callback on event detection |
| `AutoOpenViewer` | logical | `false` | Auto-open EventViewer after detection |
| `EscalateSeverity` | logical | `true` | Escalate events to highest triggered threshold |
| `EventFile` | char | `''` | Path to .mat file for persistent storage |
| `MaxBackups` | integer | `5` | Number of backup files to retain |

### EventDetector Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `MinDuration` | double | `0.0` | Filter events shorter than this (seconds) |
| `OnEventStart` | function_handle | `[]` | Callback: `f(event)` |
| `MaxCallsPerEvent` | integer | `1` | Callback invocation limit |

### LiveEventPipeline Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `Enabled` | logical | `true` | Start/stop polling |
| `Interval` | double | `15.0` | Data fetch interval in seconds |
| `MaxOpenDuration` | double | `3600.0` | Auto-close events after this many seconds |
| `NotifyOnNew` | logical | `true` | Trigger notifications for new events |
| `NotifyOnClose` | logical | `false` | Trigger notifications when events close |

### Example Configuration

```matlab
% Create event detection pipeline
config = EventConfig();
config.MinDuration = 5;                         % 5-second debounce
config.MaxCallsPerEvent = 3;                    % Fire callback 3 times
config.OnEventStart = eventLogger();            % Console logging
config.AutoOpenViewer = true;                   % Show EventViewer
config.EventFile = fullfile(pwd, 'events.mat'); % Persistent storage
config.MaxBackups = 10;                         % Keep 10 backup files

% Detect and store events
events = config.runDetection();
```

---

## Web Bridge Configuration

### WebBridge Properties

| Property | Type | Default | Description | Environment Variable |
|---|---|---|---|---|
| `TcpPort` | integer | `9999` | MATLAB TCP server port | `FASTSENSE_BRIDGE_PORT` |
| `HttpPort` | integer | `8000` | Python HTTP/WebSocket server port | `FASTSENSE_BRIDGE_HTTP_PORT` |
| `AllowRemote` | logical | `false` | Accept connections outside localhost | `FASTSENSE_BRIDGE_ALLOW_REMOTE` |
| `MaxClients` | integer | `10` | Max concurrent web clients | `FASTSENSE_BRIDGE_MAX_CLIENTS` |
| `BroadcastInterval` | double | `1.0` | Data update broadcast interval (seconds) | `FASTSENSE_BRIDGE_BROADCAST_INTERVAL` |

### Python Bridge Properties (fastsense-bridge)

| Property | Type | Default | Environment Variable |
|---|---|---|---|
| `matlab_port` | integer | `9999` | MATLAB TCP port `FASTSENSE_BRIDGE_PORT` |
| `http_host` | string | `'127.0.0.1'` | Listen address `FASTSENSE_BRIDGE_HTTP_HOST` |
| `http_port` | integer | `8000` | HTTP/WebSocket port `FASTSENSE_BRIDGE_HTTP_PORT` |
| `max_points` | integer | `10000` | Max points returned per API request | `FASTSENSE_BRIDGE_MAX_POINTS` |
| `downsample_method` | string | `'minmax'` | Auto-downsampling: `'minmax'` or `'lttb'` | `FASTSENSE_BRIDGE_DOWNSAMPLE` |
| `enable_cors` | boolean | `true` | Enable Cross-Origin requests | `FASTSENSE_BRIDGE_ENABLE_CORS` |

### Example Configuration

```matlab
% MATLAB side
d = DashboardEngine('Title', 'Live Monitor');
% ... add widgets ...

% Start web server
bridge = WebBridge(d);
bridge.registerAction('pause_pump', @pausePump);
bridge.registerAction('resume_pump', @resumePump);
bridge.serve('Port', 9999);  % Blocks until stopped

% Environment variable: override port
setenv('FASTSENSE_BRIDGE_PORT', '10000');
bridge.serve();  % Listens on port 10000
```

```bash
# Python side (separate terminal)
export FASTSENSE_BRIDGE_PORT=9999
export FASTSENSE_BRIDGE_HTTP_PORT=8000
export FASTSENSE_BRIDGE_MAX_POINTS=5000
python -m fastsense_bridge
```

---

## Theme Configuration

### FastSenseTheme Presets

| Preset | Description | Best For |
|---|---|---|
| `'default'` | Light background, standard colors | General use, presentations |
| `'dark'` | Dark background, high contrast | Eyes-friendly, 24/7 monitoring |
| `'light'` | Minimal, clean white background | Printing, publication |
| `'industrial'` | Bold colors, grid-heavy | Factory floor displays |
| `'scientific'` | Grayscale with subtle accents | Technical papers |
| `'ocean'` | Blue/teal palette | Climate, water system data |

### Theme Properties

| Property | Type | Description |
|---|---|---|
| `Background` | [R G B] | Figure background |
| `ForegroundColor` | [R G B] | Text and axis labels |
| `GridColor` | [R G B] | Grid line color |
| `GridAlpha` | double | Grid transparency (0-1) |
| `GridLineStyle` | char | Grid line style |
| `AxesBackground` | [R G B] | Plot area background |
| `ColorPalette` | Nx3 array | Line colors for multi-line plots |
| `LineWidth` | double | Default line width |
| `ThresholdLineWidth` | double | Threshold line width |
| `FontName` | char | Font family |
| `FontSize` | integer | Base font size |
| `FontColor` | [R G B] | Text color |
| `ViolationMarkerSize` | double | Marker point size |
| `ViolationMarkerColor` | [R G B] | Marker color |
| `BandAlpha` | double | Shaded region transparency |

### Color Palettes

| Palette | Colors | Use Case |
|---|---|---|
| `'vibrant'` | 8 saturated hues | Distinct line differentiation |
| `'muted'` | 8 desaturated hues | Print-friendly, accessible |
| `'colorblind'` | 8 CVD-friendly hues (Okabe-Ito) | Color-vision deficiency accessibility |

### Example Theme Configuration

```matlab
% Load a preset theme
th = FastSenseTheme('dark');

% Override specific properties
th.GridAlpha = 0.3;
th.ViolationMarkerSize = 8;
th.FontSize = 12;

% Custom theme from scratch
customTheme = struct( ...
    'Background', [0.95 0.95 0.95], ...
    'AxesBackground', [1 1 1], ...
    'ForegroundColor', [0 0 0], ...
    'GridColor', [0.8 0.8 0.8], ...
    'ColorPalette', [ ...
        0.1 0.3 0.7;  % Blue
        0.7 0.1 0.1;  % Red
        0.1 0.7 0.1;  % Green
        0.7 0.7 0.1   % Yellow
    ]);

% Apply to FastSense
fp = FastSense('Theme', customTheme);
```

---

## Environment Variable Naming Convention

All environment variables follow the pattern:

```
FASTSENSE_<SUBSYSTEM>_<PARAMETER>
```

| Subsystem | Parameters |
|---|---|
| (none) | `DOWNSAMPLE_FACTOR`, `DOWNSAMPLE_METHOD`, `PYRAMID_REDUCE`, `BSEARCH_CHUNK`, `THEME`, `SCALE`, `STORAGE_MODE`, `MEMORY_LIMIT`, `DEFER_DRAW`, `SHOW_PROGRESS`, `LIVE_INTERVAL`, `LINK_GROUP`, `XTYPE` |
| `DASHBOARD` | `TITLE`, `THEME`, `FONTSIZE`, `GRID_COLUMNS` |
| `BRIDGE` | `PORT`, `HTTP_PORT`, `HTTP_HOST`, `ALLOW_REMOTE`, `MAX_CLIENTS`, `BROADCAST_INTERVAL`, `DOWNSAMPLE`, `ENABLE_CORS`, `MAX_POINTS` |

### Setting Environment Variables

**MATLAB:**
```matlab
setenv('FASTSENSE_DOWNSAMPLE_METHOD', 'lttb');
setenv('FASTSENSE_DASHBOARD_THEME', 'industrial');
setenv('FASTSENSE_BRIDGE_PORT', '10000');
```

**Bash:**
```bash
export FASTSENSE_DOWNSAMPLE_METHOD=lttb
export FASTSENSE_DASHBOARD_THEME=industrial
export FASTSENSE_BRIDGE_PORT=10000
matlab
```

**Windows Command Prompt:**
```cmd
set FASTSENSE_DOWNSAMPLE_METHOD=lttb
set FASTSENSE_DASHBOARD_THEME=industrial
matlab
```

---

## Complete Example Configuration File

**File: `.config/fastsense_config.m`**

```matlab
%% FastSense Configuration
% This file sets up default configuration for the FastSense project
% Run this before creating plots or dashboards

%% Performance & Storage
setenv('FASTSENSE_DOWNSAMPLE_FACTOR', '50');      % More aggressive
setenv('FASTSENSE_DOWNSAMPLE_METHOD', 'lttb');    % Preserve shape
setenv('FASTSENSE_PYRAMID_REDUCE', '100');        % Multi-level caching
setenv('FASTSENSE_STORAGE_MODE', 'auto');         % Auto disk offload
setenv('FASTSENSE_MEMORY_LIMIT', '4e9');          % 4 GB threshold

%% Visual Defaults
setenv('FASTSENSE_THEME', 'industrial');          % Bold colors
setenv('FASTSENSE_DASHBOARD_THEME', 'dark');      % Dark dashboard
setenv('FASTSENSE_DASHBOARD_FONTSIZE', '11');     % Slightly larger

%% Live Mode & Updates
setenv('FASTSENSE_LIVE_INTERVAL', '2.0');         % 2-second polling
setenv('FASTSENSE_SHOW_PROGRESS', '1');           % Show progress bars

%% Web Bridge (optional)
setenv('FASTSENSE_BRIDGE_PORT', '9999');          % MATLAB TCP port
setenv('FASTSENSE_BRIDGE_HTTP_PORT', '8000');     % Python HTTP port
setenv('FASTSENSE_BRIDGE_MAX_POINTS', '10000');   % API limit
setenv('FASTSENSE_BRIDGE_DOWNSAMPLE', 'minmax');  % Fast downsampling

%% Clear cached defaults to pick up new env vars
clearDefaults();
```

**Usage:**
```matlab
run('.config/fastsense_config.m');  % Load configuration
fp = FastSense(...);                 % Uses configured defaults
```

---

## Architecture Diagram

```mermaid
graph TB
    subgraph "Config Layers (highest priority → lowest)"
        L1["Instance Properties<br/>(fp.Theme, d.LiveInterval)"]
        L2["Method Parameters<br/>(addLine(..., 'Color', 'r'))"]
        L3["Environment Variables<br/>(FASTSENSE_THEME=dark)"]
        L4["FastSenseDefaults.m<br/>(Cached per session)"]
        L5["FastSenseTheme Presets<br/>(Built-in defaults)"]
    end

    subgraph "Configuration Sources"
        ENV["Environment Variables<br/>FASTSENSE_*"]
        DEFAULTS["FastSenseDefaults.m<br/>getDefaults()"]
        THEME["FastSenseTheme()<br/>Custom Structs"]
        PROPS["Class Properties<br/>e.g., fp.DownsampleFactor"]
    end

    subgraph "Usage by Component"
        FS["FastSense<br/>addLine, render, zoom"]
        DB["DashboardEngine<br/>addWidget, render"]
        SENSOR["Sensor<br/>addThresholdRule, resolve"]
        EVENT["EventDetection<br/>EventDetector, EventConfig"]
    end

    L1 --> PROPS
    L2 --> PROPS
    L3 --> ENV
    L4 --> DEFAULTS
    L5 --> THEME

    ENV --> DEFAULTS
    DEFAULTS --> FS
    DEFAULTS --> DB
    DEFAULTS --> SENSOR
    DEFAULTS --> EVENT
    THEME -.-> FS
    THEME -.-> DB
    PROPS --> FS
    PROPS --> DB
    PROPS --> SENSOR
```

---

## Configuration Caching

FastSenseDefaults.m builds a persistent cache on first call:

```mermaid
sequenceDiagram
    participant User as User Code
    participant Cache as Persistent Cache
    participant Defaults as FastSenseDefaults.m
    participant Env as Environment

    User->>Cache: getDefaults()
    alt Cache is empty
        Cache->>Env: Get FASTSENSE_* vars
        Env-->>Cache: Environment values
        Cache->>Defaults: Call FastSenseDefaults()
        Defaults-->>Cache: Theme struct + settings
        Cache->>Cache: Merge env overrides
        Cache-->>User: Cached struct
    else Cache exists
        Cache-->>User: Cached struct (instant)
    end
```

**Clear cache and reload:**
```matlab
clearDefaults();            % Clears persistent cache
d = getDefaults();          % Re-reads environment & defaults
```

---

## Performance Tuning Recommendations

### For Large Datasets (10M+ points)

```matlab
setenv('FASTSENSE_DOWNSAMPLE_FACTOR', '25');    % Aggressive downsampling
setenv('FASTSENSE_DOWNSAMPLE_METHOD', 'lttb');  % Preserve shape
setenv('FASTSENSE_PYRAMID_REDUCE', '50');       % Finer pyramid levels
setenv('FASTSENSE_STORAGE_MODE', 'disk');       % Force SQLite
setenv('FASTSENSE_DEFER_DRAW', '1');            % Batch rendering
```

### For Real-Time Live Mode (20+ widgets)

```matlab
setenv('FASTSENSE_LIVE_INTERVAL', '1.0');       % Faster polling
setenv('FASTSENSE_SHOW_PROGRESS', '0');         % Disable progress
setenv('FASTSENSE_DEFER_DRAW', '1');            % Defer drawing
% Enable dirty-flag optimization (automatic)
```

### For Publication Quality

```matlab
setenv('FASTSENSE_THEME', 'light');             % Clean light theme
setenv('FASTSENSE_DOWNSAMPLE_METHOD', 'minmax');% Preserve extrema
% Disable LTTB which can introduce artifacts
```

---

## Backward Compatibility

Configuration is backward-compatible. If an environment variable or property is not set, the system falls back to hardcoded defaults in FastSenseDefaults.m and class constructors. Existing code that doesn't use configuration continues to work unchanged.
