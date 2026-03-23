# Configuration Page

## Overview

FastPlot is a highly configurable system with multiple layers of customization. This page documents every configuration option available across the five libraries: **FastSense**, **SensorThreshold**, **EventDetection**, **Dashboard**, and **WebBridge**.

---

## Configuration Layers

```mermaid
graph TD
    A["Global Defaults<br/>(FastSenseDefaults)"]
    B["Figure/Grid Level<br/>(Theme, Layout)"]
    C["Widget Level<br/>(Per-tile overrides)"]
    D["Line/Sensor Level<br/>(DisplayName, Color)"]
    E["Runtime Parameters<br/>(View modes, Limits)"]
    
    A --> B
    B --> C
    C --> D
    D --> E
```

Configuration is applied hierarchically, with lower levels overriding higher levels.

---

## FastSense Configuration

### Global Defaults (`FastSenseDefaults`)

**Type:** Function returning a configuration struct

**Location:** `libs/FastSense/FastSenseDefaults.m`

**Key Options:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `DefaultTheme` | char | `'default'` | Theme preset name ('default', 'dark', 'light', 'industrial', 'scientific', 'ocean') |
| `DefaultDownsampleMethod` | char | `'minmax'` | Default downsampling algorithm ('minmax' or 'lttb') |
| `MinPointsForDownsample` | double | `5000` | Disable downsampling below this point count |
| `DownsampleFactor` | double | `2` | Target points per pixel (min + max for MinMax) |
| `PyramidReduction` | double | `100` | Reduction factor per pyramid level |
| `DefaultStorageMode` | char | `'auto'` | Initial storage mode ('auto', 'memory', 'disk') |
| `MemoryLimitMB` | double | `500` | Threshold for auto disk-backing (megabytes) |
| `DashboardPadding` | double | `[10 10 10 10]` | Figure padding [left top right bottom] in pixels |
| `TilePadding` | double | `5` | Space between tiles in pixels |
| `TabBarHeight` | double | `30` | Height of tab bar in FastSenseDock (pixels) |
| `NavigatorHeight` | double | `80` | Height of navigator strip in SensorDetailPlot (pixels) |
| `LivePollIntervalMs` | double | `500` | File polling interval for live mode (milliseconds) |
| `GridAlpha` | double | `0.15` | Grid line transparency (0–1) |
| `GridStyle` | char | `':'` | Grid line style (':', '--', '-', '-.') |

**Environment Variable Override:**

Prefix key with `FASTSENSE_`:

```bash
export FASTSENSE_DefaultTheme=dark
export FASTSENSE_MemoryLimitMB=2000
export FASTSENSE_LivePollIntervalMs=1000
```

**Access in Code:**

```matlab
defaults = FastSenseDefaults();
theme_name = defaults.DefaultTheme;
```

**Reset to Defaults:**

```matlab
clearDefaultsCache();  % Clears persistent cache
```

---

### FastSense Constructor Options

**Type:** Name-value pairs in `FastSense()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Parent` | axes handle | `[]` | Target axes (empty = create new figure/axes) |
| `LinkGroup` | char | `''` | String ID for linked zoom/pan across multiple FastSense instances |
| `Theme` | char or struct | `'default'` | Theme name or custom theme struct from `FastSenseTheme()` |
| `StorageMode` | char | `'auto'` | Storage for data ('auto', 'memory', 'disk') |
| `MemoryLimit` | double | `500` | Memory threshold in MB for auto disk-backing |
| `DeferDraw` | logical | `false` | Skip `drawnow` during batch operations (e.g., multiple `addLine()` calls) |
| `ShowProgress` | logical | `true` | Display progress bar during long operations |

**Example:**

```matlab
fp = FastSense('Parent', ax, 'LinkGroup', 'sensors', 'Theme', 'dark', 'StorageMode', 'disk');
```

---

### FastSense Line Options (`addLine`)

**Type:** Name-value pairs in `fp.addLine(x, y, ...)`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `DisplayName` | char | `''` | Legend label for the line |
| `Color` | RGB or char | auto-cycled | Line color ([R G B] or 'r', 'b', etc.) |
| `LineWidth` | double | theme default | Line width in points |
| `LineStyle` | char | `'-'` | Line style ('-', '--', ':', '-.') |
| `Marker` | char | `'none'` | Marker style ('o', '+', '*', 'x', '^', etc.) |
| `MarkerSize` | double | `6` | Marker size in points |
| `DownsampleMethod` | char | `'minmax'` | Per-line override ('minmax' or 'lttb') |
| `XType` | char | `'numeric'` | X-axis type ('numeric' or 'datenum') |

**Example:**

```matlab
fp.addLine(x, y, 'DisplayName', 'Temperature', 'Color', 'r', 'LineWidth', 1.5, 'DownsampleMethod', 'lttb');
```

---

### FastSense Threshold Options (`addThreshold`)

**Type:** Name-value pairs in `fp.addThreshold(value, ...)`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Direction` | char | `'upper'` | Threshold mode ('upper' = y > value, 'lower' = y < value) |
| `ShowViolations` | logical | `false` | Display violation markers at threshold crossings |
| `Color` | RGB or char | auto | Threshold line color |
| `LineStyle` | char | `'--'` | Threshold line style ('-', '--', ':', '-.') |
| `LineWidth` | double | theme default | Threshold line width |
| `Label` | char | `''` | Threshold legend label |

**Example:**

```matlab
fp.addThreshold(100, 'Direction', 'upper', 'ShowViolations', true, 'Color', 'r', 'Label', 'Upper Limit');
```

---

### FastSense Render Options (`render`)

**Type:** Name-value pairs in `fp.render(...)`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Position` | [L T W H] | auto | Figure position [left top width height] in pixels |
| `Name` | char | `'FastSense'` | Figure window title |
| `Visible` | char | `'on'` | Figure visibility ('on' or 'off') |

**Example:**

```matlab
fp.render('Position', [100 100 1400 800], 'Name', 'Sensor Dashboard', 'Visible', 'on');
```

---

### FastSense Live Mode Options

**Type:** Properties on FastSense instance

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `MatFile` | char | `''` | Path to .mat file for live polling |
| `MatFileVarX` | char | `'X'` | Variable name for X (time) in .mat file |
| `MatFileVarY` | char | `'Y'` | Variable name for Y (data) in .mat file |
| `LivePollIntervalMs` | double | `500` | Polling interval in milliseconds |
| `ViewMode` | char | `'preserve'` | View behavior on update: 'preserve' (keep zoom), 'follow' (track latest), 'reset' (zoom to fit) |
| `MetadataFile` | char | `''` | Optional metadata .mat file for line labels and colors |

**Example:**

```matlab
fp.MatFile = 'sensor_data.mat';
fp.ViewMode = 'follow';
fp.startLive();
```

---

## SensorThreshold Configuration

### Sensor Constructor Options

**Type:** Name-value pairs in `Sensor()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Key` | char | `''` | Unique sensor identifier |
| `Name` | char | `''` | Human-readable sensor name |
| `ID` | double | `[]` | Numeric sensor ID |
| `Units` | char | `''` | Physical units (e.g., 'bar', '°C', 'mm/s') |
| `MatFile` | char | `''` | Path to .mat file with sensor data |
| `Source` | char | `'memory'` | Data source ('memory', 'file', 'external') |
| `KeyName` | char | auto | Derived name for state channel key generation |

**Example:**

```matlab
s = Sensor('chamber_p', 'Name', 'Chamber Pressure', 'Units', 'bar');
```

---

### ThresholdRule Constructor Options

**Type:** Name-value pairs in `ThresholdRule()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Value` | double | `[]` | Threshold numeric value |
| `Direction` | char | `'upper'` | Violation mode ('upper' or 'lower') |
| `Condition` | struct | `struct()` | State matching condition (e.g., `struct('mode', 1)`) |
| `Label` | char | `''` | Display label for threshold |
| `Color` | RGB | auto | Threshold line color |
| `LineStyle` | char | `'--'` | Line style for visualization |

**Example:**

```matlab
rule = ThresholdRule('Value', 80, 'Direction', 'upper', 'Condition', struct('mode', 1), 'Label', 'Running High');
```

---

### StateChannel Constructor Options

**Type:** Name-value pairs in `StateChannel()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Key` | char | `''` | State variable name (e.g., 'machine_mode') |
| `KeyName` | char | auto | Derived key name |
| `MatFile` | char | `''` | Path to .mat file with state data |

**Example:**

```matlab
sc = StateChannel('machine_mode');
sc.X = [0 30 60 80];    % timestamps
sc.Y = [0 1 2 1];       % state values
```

---

## EventDetection Configuration

### EventConfig Constructor Options

**Type:** Name-value pairs in `EventConfig()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `MinDuration` | double | `0` | Minimum event duration in seconds (debounce) |
| `MaxCallsPerEvent` | double | `1` | Max times callback fires for same event |
| `AutoOpenViewer` | logical | `false` | Auto-launch EventViewer after detection |
| `EventFile` | char | `''` | Path to .mat file for event persistence |
| `MaxBackups` | double | `5` | Number of backup event files to retain |
| `EscalateSeverity` | logical | `true` | Auto-escalate event level based on peak value |

**Example:**

```matlab
cfg = EventConfig('MinDuration', 0.5, 'AutoOpenViewer', true, 'EventFile', 'events.mat');
```

---

### EventDetector Constructor Options

**Type:** Name-value pairs in `EventDetector()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `MinDuration` | double | `0` | Minimum event duration (seconds) |
| `OnEventStart` | function handle | `[]` | Callback invoked on new event: `@(event) ...` |
| `MaxCallsPerEvent` | double | `1` | Max callback invocations per event |

**Example:**

```matlab
det = EventDetector('MinDuration', 1.0, 'OnEventStart', eventLogger(), 'MaxCallsPerEvent', 3);
```

---

### LiveEventPipeline Constructor Options

**Type:** Name-value pairs in `LiveEventPipeline()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `PollIntervalSec` | double | `15` | Data polling interval in seconds |
| `DryRun` | logical | `false` | Dry-run mode (no emails, no file writes) |
| `SaveDir` | char | `''` | Directory for event file storage |

**Example:**

```matlab
pipeline = LiveEventPipeline('PollIntervalSec', 10, 'SaveDir', '/tmp/events');
pipeline.start();
```

---

## Dashboard Configuration

### DashboardEngine Constructor Options

**Type:** Name-value pairs in `DashboardEngine()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Name` | char | `'Dashboard'` | Window title |
| `Theme` | char or struct | `'default'` | Theme name or struct |
| `LiveInterval` | double | `5` | Live update interval in seconds (0 = off) |
| `Position` | [L T W H] | auto | Figure position [left top width height] |
| `InfoFile` | char | `''` | Path to Markdown info/about file |

**Example:**

```matlab
eng = DashboardEngine('Name', 'Process Monitor', 'Theme', 'dark', 'LiveInterval', 5);
```

---

### DashboardEngine Widget Options

**Type:** Name-value pairs in `eng.addWidget(...)`

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Title` | char | `''` | Widget display title |
| `Position` | [col row width height] | `[1 1 4 2]` | Grid position (24-column layout) |
| `Sensor` | Sensor | `[]` | Bound sensor object (auto-populates value/units/thresholds) |
| `Type` | char | `'fastsense'` | Widget type (fastsense, number, gauge, status, table, text, timeline, heatmap, barchart, histogram, scatter, image, multistatus) |

**Example:**

```matlab
eng.addWidget('fastsense', 'Title', 'Temperature', 'Position', [1 1 8 2], 'Sensor', temp_sensor);
```

---

### DashboardWidget Base Properties

**Type:** Properties on all widget subclasses

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Title` | char | `''` | Display title |
| `Description` | char | `''` | Tooltip/help text |
| `Position` | [col row width height] | `[1 1 4 2]` | Grid position |
| `SensorObj` | Sensor | `[]` | Bound sensor |
| `Theme` | struct | `[]` | Per-widget theme override |

---

### FastSenseWidget Options

**Type:** Widget-specific options via struct

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `XData` | double array | `[]` | Inline X data (if no Sensor) |
| `YData` | double array | `[]` | Inline Y data (if no Sensor) |
| `ShowThresholds` | logical | `true` | Display sensor threshold rules |
| `LinkGroup` | char | `''` | Linked axis group ID |

---

### NumberWidget Options

**Type:** Widget-specific options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Format` | char | `'%.2f'` | Number format specifier |
| `StaticValue` | double | `[]` | Fixed value (if no Sensor/callback) |
| `ShowTrend` | logical | `true` | Display trend arrow (up/down/flat) |

---

### GaugeWidget Options

**Type:** Widget-specific options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Style` | char | `'arc'` | Gauge style ('arc', 'donut', 'bar', 'thermometer') |
| `Range` | [min max] | auto | Value range for gauge scaling |
| `Units` | char | `''` | Units label |

---

### StatusWidget Options

**Type:** Widget-specific options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `IconStyle` | char | `'dot'` | Icon shape ('dot', 'square', 'circle') |
| `ShowLabel` | logical | `true` | Display status text label |

---

### TableWidget Options

**Type:** Widget-specific options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `ColumnNames` | cell | auto | Table column headers |
| `RowLimit` | double | `20` | Max rows to display |
| `FontSize` | double | `9` | Table font size |

---

## WebBridge Configuration

### WebBridge Constructor Options

**Type:** Name-value pairs in `WebBridge()` constructor

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Engine` | DashboardEngine | required | Dashboard engine to serve |
| `MatlabPort` | double | `9000` | MATLAB TCP server port |
| `HttpHost` | char | `'127.0.0.1'` | HTTP server bind address |
| `HttpPort` | double | `3000` | HTTP server port |
| `UpdateInterval` | double | `0.5` | Data polling interval in seconds |

**Example:**

```matlab
bridge = WebBridge('Engine', eng, 'MatlabPort', 9000, 'HttpPort', 3000);
bridge.start();
```

---

## Environment Variable Reference

All configuration keys can be overridden via environment variables with the `FASTSENSE_` prefix:

```bash
# FastSense defaults
export FASTSENSE_DefaultTheme=dark
export FASTSENSE_DefaultDownsampleMethod=lttb
export FASTSENSE_MemoryLimitMB=1000
export FASTSENSE_LivePollIntervalMs=1000

# Dashboard
export FASTSENSE_DashboardPadding=[10 10 10 10]
export FASTSENSE_TabBarHeight=40

# Event detection
export FASTSENSE_MinEventDuration=0.5
```

**Access in MATLAB:**

```matlab
theme = getenv('FASTSENSE_DefaultTheme');
if ~isempty(theme)
    defaults.DefaultTheme = theme;
end
```

---

## Complete Example Configuration File

Create `my_config.m` in your project root:

```matlab
function defaults = my_config()
% Custom configuration for FastPlot
% Usage: cfg = my_config(); FastSenseDefaults() will use these settings

defaults = struct();

% ==================== FastSense Defaults ====================
% Theme and visual appearance
defaults.DefaultTheme = 'dark';           % Theme: 'default', 'dark', 'light', 'industrial', 'scientific', 'ocean'
defaults.GridAlpha = 0.12;                % Grid transparency (0-1)
defaults.GridStyle = ':';                 % Grid line style: ':', '--', '-', '-.'

% Performance and downsampling
defaults.DefaultDownsampleMethod = 'lttb';  % 'minmax' or 'lttb'
defaults.MinPointsForDownsample = 3000;     % Skip downsampling below N points
defaults.DownsampleFactor = 2;              % Points per pixel (min+max for MinMax)
defaults.PyramidReduction = 100;            % Reduction per pyramid level

% Storage (disk-backing for large datasets)
defaults.DefaultStorageMode = 'auto';       % 'auto', 'memory', 'disk'
defaults.MemoryLimitMB = 750;               % MB threshold for auto disk-backing

% Live mode
defaults.LivePollIntervalMs = 500;          % File polling interval (ms)

% ==================== Dashboard Defaults ====================
% Layout spacing
defaults.DashboardPadding = [15 15 15 15];  % [left top right bottom] padding (px)
defaults.TilePadding = 8;                   % Space between tiles (px)
defaults.TabBarHeight = 32;                 % Height of tab bar in FastSenseDock (px)
defaults.NavigatorHeight = 100;             % Height of navigator in SensorDetailPlot (px)

% ==================== Event Detection Defaults ====================
defaults.EventMinDuration = 0.5;            % Debounce: ignore events < N seconds
defaults.EventMaxBackups = 5;               % Backup event file rotation count

% ==================== WebBridge Defaults ====================
defaults.WebBridgeUpdateInterval = 1.0;    % Web client update interval (seconds)
defaults.WebBridgeHttpPort = 3000;         % HTTP server port
defaults.WebBridgeMatlabPort = 9000;       % MATLAB TCP server port

end
```

**Usage:**

```matlab
% In your script or class:
defaults = my_config();
fp = FastSense('Theme', defaults.DefaultTheme);
```

---

## Configuration Priority

Settings are applied in this order (highest priority wins):

1. **Runtime parameters** — Explicit function arguments in `addLine()`, `render()`, etc.
2. **Widget/instance properties** — Per-widget theme overrides, Position, Title
3. **Figure/Engine level** — FastSenseGrid/DashboardEngine theme, layout
4. **Environment variables** — `FASTSENSE_*` shell environment variables
5. **FastSenseDefaults()** — Global defaults (lowest priority)

**Example:** If you set `Theme` in `FastSense()` constructor, it overrides `FastSenseDefaults().DefaultTheme`.

---

## Troubleshooting Configuration

### Check Active Configuration

```matlab
defaults = FastSenseDefaults();
disp(defaults);  % Print all active settings
```

### Clear Cached Configuration

```matlab
clearDefaultsCache();  % Force reload from FastSenseDefaults.m
```

### View Environment Variable Overrides

```matlab
for key = {'DefaultTheme', 'MemoryLimitMB', 'LivePollIntervalMs'}
    env_key = ['FASTSENSE_' key{1}];
    val = getenv(env_key);
    if ~isempty(val)
        fprintf('%s = %s (from environment)\n', key{1}, val);
    end
end
```

---

## See Also

- [Getting Started](Getting-Started.md) — Tutorial with examples
- [API Reference: FastSense](API-Reference:-FastPlot.md) — Detailed method documentation
- [Dashboard Engine Guide](Dashboard-Engine-Guide.md) — Dashboard configuration
- [Performance](Performance.md) — Tuning for large datasets
