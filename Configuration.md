# Configuration Page

## Overview

This page documents all configuration options available in the FastSense project. Options can be specified via:
- Configuration structs passed at object construction
- Name-value pair arguments
- Environment variables (where supported)
- Global defaults via `FastSenseDefaults`

---

## FastSense Core Configuration

### FastSense Class Properties

| Key | Type | Default | Description | Env Variable |
|-----|------|---------|-------------|--------------|
| `XType` | `'numeric'` \| `'datenum'` | `'numeric'` | X-axis type: numeric values or datenum timestamps for datetime formatting | `FASTSENSE_XTYPE` |
| `DownsampleFactor` | double | `1.0` | Global downsampling reduction ratio; >1 applies extra aggressive downsampling | `FASTSENSE_DOWNSAMPLE_FACTOR` |
| `DownsampleMethod` | `'minmax'` \| `'lttb'` | `'minmax'` | Algorithm for dynamic point reduction: MinMax (preserves extrema) or LTTB (visual shape) | `FASTSENSE_DOWNSAMPLE_METHOD` |
| `DeferDraw` | logical | `false` | If `true`, skip `drawnow()` calls; caller must manage `drawnow()` explicitly for headless workflows | `FASTSENSE_DEFER_DRAW` |
| `ShowProgress` | logical | `true` | Display `ConsoleProgressBar` during data loading and processing operations | `FASTSENSE_SHOW_PROGRESS` |
| `StorageMode` | `'auto'` \| `'memory'` \| `'disk'` | `'auto'` | Memory management: auto (switch to disk >500MB), force memory, or force disk | `FASTSENSE_STORAGE_MODE` |
| `MemoryLimit` | double | `5e8` | Threshold in bytes for auto disk-spillover (default 500 MB); ignored if `StorageMode` is explicit | `FASTSENSE_MEMORY_LIMIT` |
| `PyramidReduction` | double | `100` | Pyramid level reduction factor per level; higher = coarser zoom-out performance | `FASTSENSE_PYRAMID_REDUCTION` |
| `Theme` | struct \| char | `'default'` | Theme configuration: preset name or custom struct from `FastSenseTheme()` | `FASTSENSE_THEME` |
| `GridVisible` | logical | `false` | Show grid lines on axes | `FASTSENSE_GRID_VISIBLE` |
| `LegendVisible` | logical | `false` | Show legend panel with line names and colors | `FASTSENSE_LEGEND_VISIBLE` |
| `LinkGroup` | char | `''` | Group name for linked zoom/pan across multiple FastSense instances | `FASTSENSE_LINK_GROUP` |
| `ViewMode` | `'normal'` \| `'follow'` \| `'reset'` | `'normal'` | X-axis behavior in live mode: preserve zoom, auto-follow new data, or reset to full range | `FASTSENSE_VIEW_MODE` |
| `LiveInterval` | double | `1.0` | Polling interval in seconds for live `.mat` file updates | `FASTSENSE_LIVE_INTERVAL` |
| `ViolationsVisible` | logical | `true` | Show/hide threshold violation marker dots on the plot | `FASTSENSE_VIOLATIONS_VISIBLE` |

---

## FastSenseDefaults Configuration

The `FastSenseDefaults()` function returns a struct with global configuration defaults. Call `clearDefaultsCache()` to reload from disk.

### Default Settings Structure

```matlab
defaults = FastSenseDefaults();
defaults.Theme                  % char: default preset ('default', 'dark', 'light', 'industrial', 'scientific', 'ocean')
defaults.ColorPalette           % char: color set ('vibrant', 'muted', 'colorblind')
defaults.DownsampleFactor       % double: default reduction ratio
defaults.DownsampleMethod       % char: 'minmax' or 'lttb'
defaults.PyramidReduction       % double: multi-level downsampling factor
defaults.GridVisible            % logical: grid on/off
defaults.LegendVisible          % logical: legend on/off
defaults.LiveInterval           % double: polling interval (seconds)
defaults.LiveViewMode           % char: 'normal', 'follow', or 'reset'
defaults.StorageMode            % char: 'auto', 'memory', or 'disk'
defaults.MemoryLimit            % double: threshold for disk spillover
defaults.ConsoleProgressBar     % logical: show progress bars
defaults.ShowProgressInLiveMode % logical: verbose live-mode status
```

### Custom Defaults File Location

Place a `fastsense_defaults.m` file in a `+fastsense` package directory on the MATLAB path:

```matlab
% +fastsense/fastsense_defaults.m
function d = fastsense_defaults()
    d = struct();
    d.Theme = 'dark';
    d.ColorPalette = 'colorblind';
    d.DownsampleFactor = 1.5;
    d.LiveInterval = 0.5;
end
```

The loader checks this path before falling back to built-in defaults.

---

## FastSenseTheme Configuration

### Theme Preset Names

| Preset | Description | Best For |
|--------|-------------|----------|
| `'default'` | Light background, dark text, blue/green/red lines | General use, presentations |
| `'dark'` | Dark background, light text, vibrant lines | Night monitoring, eye comfort |
| `'light'` | White background, black text, muted lines | Printing, formal reports |
| `'industrial'` | Gray background, safety colors (yellow, red, orange) | Industrial control rooms |
| `'scientific'` | White/light background, publication-ready colors | Academic papers, publications |
| `'ocean'` | Blue background, cyan/teal lines, white text | Aesthetic dashboards, web |

### Theme Property Structure

Each theme struct contains:

```matlab
theme = FastSenseTheme('dark');

% Figure/axes properties
theme.FigureColor               % 1x3 RGB: background
theme.AxesColor                 % 1x3 RGB: plot area background
theme.AxesTextColor             % 1x3 RGB: axis labels, tick labels
theme.GridColor                 % 1x3 RGB: grid lines
theme.GridAlpha                 % double [0,1]: grid transparency

% Line rendering
theme.LineColors                % Nx3 RGB matrix: color palette
theme.LineWidth                 % double: default line width
theme.LineStyle                 % char: default line style ('-', '--', ':', '-.')
theme.LineColorCycle            % cell array: color palette names ('vibrant', 'muted', 'colorblind')

% Thresholds and violations
theme.ThresholdLineStyle        % char: '--' or '-' for threshold lines
theme.ThresholdLineWidth        % double: threshold line width
theme.ThresholdColor            % 1x3 RGB: default threshold color (if not specified per threshold)
theme.ThresholdAlpha            % double [0,1]: threshold line transparency
theme.ViolationMarkerStyle      % char: 'o' or '.' for violation dots
theme.ViolationMarkerSize       % double: marker size in points
theme.ViolationMarkerFaceColor  % 1x3 RGB: violation marker fill
theme.ViolationMarkerEdgeColor  % 1x3 RGB: violation marker outline

% Bands and shaded regions
theme.BandAlpha                 % double [0,1]: transparency for addBand() shading
theme.ShadedAlpha               % double [0,1]: transparency for addShaded() envelopes
theme.FillAlpha                 % double [0,1]: transparency for addFill() areas

% Font and typography
theme.FontName                  % char: font family ('Helvetica', 'Arial', 'FixedWidth')
theme.FontSize                  % double: default axis label font size
theme.FontColor                 % 1x3 RGB: text color
theme.TitleFontSize             % double: figure title font size
theme.LegendFontSize            % double: legend font size

% Status colors (used by dashboard widgets)
theme.StatusOkColor             % 1x3 RGB: green (OK / normal)
theme.StatusWarnColor           % 1x3 RGB: orange (warning)
theme.StatusAlarmColor          % 1x3 RGB: red (critical alarm)
theme.StatusInactiveColor       % 1x3 RGB: gray (inactive / unknown)
```

### Theme Customization via Name-Value Pairs

```matlab
% Override specific fields on construction
fp = FastSense('Theme', 'dark', ...
    'ThemeOverride', struct('LineWidth', 2.0, 'ThresholdLineStyle', '-'));

% Or merge manually
custom = FastSenseTheme('dark');
custom.LineWidth = 2.0;
custom.ThresholdLineStyle = '-';
fp = FastSense('Theme', custom);
```

### Color Palette Options

| Palette | Suitable For | Description |
|---------|-------------|-------------|
| `'vibrant'` | General use | High-contrast, saturated colors (red, blue, green, orange) |
| `'muted'` | Print, publications | Desaturated, earthy tones (rust, sage, slate) |
| `'colorblind'` | Accessibility | Designed for deuteranopia and protanopia (orange, blue, black) |

Access a palette via the theme's `LineColors` property or specify it during construction:

```matlab
fp = FastSense('Theme', FastSenseTheme('default', 'ColorPalette', 'colorblind'));
```

---

## Dashboard Engine Configuration

### DashboardEngine Properties

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Name` | char | `'Dashboard'` | Display title shown in figure and exported scripts |
| `Theme` | struct | `FastSenseTheme('default')` | Global theme applied to all widgets; per-widget overrides cascade |
| `LiveInterval` | double | `1.0` | Seconds between live-mode data refresh cycles |
| `LiveMode` | logical | `false` | Enable/disable automatic polling via background timer |
| `InfoFile` | char | `''` | Path to Markdown file linked via Info button (resolved relative to saved dashboard location or `pwd`) |
| `ToolbarVisible` | logical | `true` | Show toolbar with live/edit/save/export buttons |
| `TimeControlsVisible` | logical | `true` | Show time-range slider panels |

### Widget Default Positions

| Widget Type | Default Position | Description |
|-------------|-----------------|-------------|
| `'fastsense'` | `[1, 1, 12, 3]` | Spans 12 columns (half width), 3 rows |
| `'number'` | `[1, 1, 6, 1]` | Spans 6 columns (quarter width), 1 row (compact KPI) |
| `'gauge'` | `[1, 1, 6, 2]` | Spans 6 columns, 2 rows (vertical gauge) |
| `'status'` | `[1, 1, 4, 1]` | Spans 4 columns, 1 row (compact indicator) |
| `'table'` | `[1, 1, 12, 4]` | Spans 12 columns, 4 rows (scrollable table) |
| `'text'` | `[1, 1, 24, 1]` | Full width, 1 row (header/label) |
| `'rawaxes'` | `[1, 1, 12, 3]` | Spans 12 columns, 3 rows (custom plot) |
| `'timeline'` | `[1, 1, 12, 2]` | Spans 12 columns, 2 rows (event timeline) |

---

## Sensor & Threshold Configuration

### Sensor Properties

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Key` | char | `''` | Unique identifier for registry lookup and serialization |
| `Name` | char | `''` | Display name shown in plots and dashboards |
| `Units` | char | `''` | Unit label (°C, bar, m/s, etc.) shown on axes and KPI widgets |
| `ID` | double | `[]` | Numeric ID for external system integration |
| `MatFile` | char | `''` | Path to `.mat` file containing X and Y data |
| `KeyName` | char | `'X'` | Field name for X (time) array in MatFile or DataStore |
| `Source` | char | `'MatFile'` | Data source type: 'MatFile', 'DataStore', or 'Memory' |

### Sensor Data Assignment

```matlab
sensor = Sensor('Key', 'temp_1', 'Name', 'Reactor Temperature', 'Units', '°C');
sensor.X = t_data;          % 1xN time vector
sensor.Y = y_data;          % 1xN measurement vector
```

### ThresholdRule Configuration

| Property | Type | Description |
|----------|------|-------------|
| `Condition` | struct | State condition (e.g., `struct('machine', 1)`) for conditional activation; empty `struct()` is always active |
| `Value` | double | Threshold numeric value |
| `Direction` | `'upper'` \| `'lower'` | Violation direction: above (`'upper'`) or below (`'lower'`) threshold |
| `Label` | char | Display label for legend and events (e.g., 'Critical Hi', 'Warn Lo') |
| `Color` | 1x3 double | RGB color for threshold line and violation markers |
| `LineStyle` | char | MATLAB line style: `'-'`, `'--'`, `':'`, `'-.'` |

### StateChannel Configuration

| Property | Type | Description |
|----------|------|-------------|
| `X` | 1xM double | Time points where state transitions occur |
| `Y` | 1xM double or cell | State values (numeric or string); forward-fill between transitions |
| `KeyName` | char | State channel identifier (e.g., 'machine_mode', 'zone') referenced in ThresholdRule conditions |

---

## Event Detection Configuration

### EventDetector Properties

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `MinDuration` | double | `0` | Minimum event duration in time units; violations shorter than this are discarded |
| `OnEventStart` | function_handle | `[]` | Callback function `f(event)` fired when a new event is detected |
| `MaxCallsPerEvent` | double | `1` | Maximum times the `OnEventStart` callback fires for a single ongoing event |

### EventConfig Properties

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Sensors` | cell array | `{}` | Cell array of `Sensor` objects to monitor |
| `MinDuration` | double | `0` | Passed to `EventDetector` for debounce filtering |
| `MaxCallsPerEvent` | double | `1` | Callback rate limiting |
| `OnEventStart` | function_handle | `[]` | Callback function |
| `AutoOpenViewer` | logical | `false` | Automatically open `EventViewer` after detection |
| `EscalateSeverity` | logical | `true` | Escalate events to higher thresholds if peak exceeds them |
| `ThresholdColors` | containers.Map | empty | Maps threshold labels to `[R G B]` colors for Gantt visualization |

### LiveEventPipeline Configuration

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `Interval` | double | `15` | Processing cycle interval in seconds |
| `MinDuration` | double | `0` | Event debounce filter |
| `EscalateSeverity` | logical | `true` | Severity escalation enable |
| `MaxCallsPerEvent` | double | `1` | Callback rate limit |
| `DataSourceMap` | DataSourceMap | empty | Maps sensor keys to `DataSource` instances |
| `EventStore` | EventStore | empty | Persistent event storage with backup rotation |
| `NotificationService` | NotificationService | empty | Email notification dispatcher |

---

## WebBridge Configuration

### WebBridge Server Properties

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `MatlabPort` | double | `9000` | TCP port for MATLAB tcpserver |
| `HttpHost` | char | `'127.0.0.1'` | HTTP/WebSocket server bind address (localhost only by default) |
| `HttpPort` | double | `8000` | HTTP/WebSocket server bind port |
| `DataPollInterval` | double | `1.0` | Seconds between automatic dashboard data broadcasts |
| `MaxConnectedClients` | double | `10` | Maximum concurrent WebSocket connections |
| `EnableSSL` | logical | `false` | Use HTTPS/WSS (requires certificate files) |

### WebBridge NDJSON Message Types

| Message Type | Direction | Payload |
|---|---|---|
| `init` | MATLAB → Web | Dashboard config, widget list, action definitions, signal metadata |
| `data_changed` | MATLAB → Web | Updated signal data with x/y arrays and timestamp |
| `config_changed` | MATLAB → Web | Dashboard configuration refresh (theme, layout, widgets) |
| `action` | Web → MATLAB | User action invocation (name, parameters) |
| `action_result` | MATLAB → Web | Action result (success/error status, return value) |
| `bridge_ready` | Web → MATLAB | Handshake confirmation of bridge connection |
| `shutdown` | MATLAB → Web | Graceful shutdown signal |

---

## Environment Variable Naming Convention

All FastSense configuration options support environment variable overrides following the pattern:

```
FASTSENSE_<SECTION>_<OPTION>
```

Where:
- `<SECTION>` = component name (empty for core FastSense, `DASHBOARD` for DashboardEngine, `SENSOR` for Sensor, `EVENT` for EventDetection)
- `<OPTION>` = property name in UPPER_SNAKE_CASE

### Examples

```bash
# FastSense core
export FASTSENSE_DOWNSAMPLE_METHOD="lttb"
export FASTSENSE_STORAGE_MODE="disk"
export FASTSENSE_THEME="dark"

# Dashboard
export FASTSENSE_DASHBOARD_THEME="industrial"
export FASTSENSE_DASHBOARD_LIVE_INTERVAL="2.0"

# Event detection
export FASTSENSE_EVENT_MIN_DURATION="5.0"
export FASTSENSE_EVENT_ESCALATE_SEVERITY="true"

# WebBridge
export FASTSENSE_WEBBRIDGE_HTTP_PORT="8080"
export FASTSENSE_WEBBRIDGE_HTTP_HOST="0.0.0.0"
```

At runtime, `FastSenseDefaults()` and widget constructors check these variables and merge them into configuration structs with environment variables taking precedence over built-in defaults.

---

## Complete Example Configuration File

Create `+fastsense/fastsense_config.m` in a package directory on your MATLAB path:

```matlab
function cfg = fastsense_config()
    %FASTSENSE_CONFIG Complete FastSense configuration with all sections.
    
    cfg = struct();
    
    % ===== CORE FASTSENSE OPTIONS =====
    cfg.FastSense = struct();
    cfg.FastSense.DownsampleMethod = 'minmax';          % 'minmax' or 'lttb'
    cfg.FastSense.DownsampleFactor = 1.0;               % global reduction ratio
    cfg.FastSense.PyramidReduction = 100;               % multi-level downsampling
    cfg.FastSense.StorageMode = 'auto';                 % 'auto', 'memory', or 'disk'
    cfg.FastSense.MemoryLimit = 5e8;                    % 500 MB threshold
    cfg.FastSense.DeferDraw = false;                    % skip drawnow() for batch processing
    cfg.FastSense.ShowProgress = true;                  % console progress bars
    cfg.FastSense.ViewMode = 'normal';                  % 'normal', 'follow', or 'reset' in live mode
    cfg.FastSense.LiveInterval = 1.0;                   % polling interval (seconds)
    cfg.FastSense.ViolationsVisible = true;             % show/hide violation markers
    
    % ===== THEME OPTIONS =====
    cfg.Theme = struct();
    cfg.Theme.Preset = 'dark';                          % 'default', 'dark', 'light', 'industrial', 'scientific', 'ocean'
    cfg.Theme.ColorPalette = 'vibrant';                 % 'vibrant', 'muted', 'colorblind'
    cfg.Theme.GridVisible = false;                      % show grid lines
    cfg.Theme.LegendVisible = false;                    % show legend
    cfg.Theme.LineWidth = 1.5;                          % default line width
    cfg.Theme.ThresholdLineStyle = '--';                % '--' or '-'
    cfg.Theme.ViolationMarkerStyle = '.';               % 'o' or '.' (dot for performance)
    
    % ===== DASHBOARD ENGINE OPTIONS =====
    cfg.Dashboard = struct();
    cfg.Dashboard.Theme = 'dark';                       % inherit from FastSense or override
    cfg.Dashboard.LiveInterval = 1.0;                   % refresh interval (seconds)
    cfg.Dashboard.LiveMode = false;                     % default on/off
    cfg.Dashboard.ToolbarVisible = true;
    cfg.Dashboard.TimeControlsVisible = true;
    cfg.Dashboard.GridColumns = 24;                     % dashboard grid width
    cfg.Dashboard.DefaultWidgetWidth = 12;              % default widget span
    cfg.Dashboard.DefaultWidgetHeight = 3;
    
    % ===== SENSOR & THRESHOLD OPTIONS =====
    cfg.Sensor = struct();
    cfg.Sensor.AutoDetectDatetime = true;               % auto-convert MATLAB datetime → datenum
    cfg.Sensor.DefaultUnits = '';                       % default units for sensors without explicit Units
    cfg.Sensor.DefaultStorageMode = 'auto';             % default for new sensors
    
    % ===== EVENT DETECTION OPTIONS =====
    cfg.EventDetection = struct();
    cfg.EventDetection.MinDuration = 0;                 % debounce filter (time units)
    cfg.EventDetection.MaxCallsPerEvent = 1;            % callback rate limit
    cfg.EventDetection.EscalateSeverity = true;         % escalate to higher thresholds
    cfg.EventDetection.AutoOpenViewer = false;
    cfg.EventDetection.BackupMaxCount = 10;             % EventStore backup rotation
    cfg.EventDetection.NotifyOnEvent = false;           % email notifications
    
    % ===== LIVE EVENT PIPELINE OPTIONS =====
    cfg.LivePipeline = struct();
    cfg.LivePipeline.Interval = 15;                     % processing cycle interval (seconds)
    cfg.LivePipeline.HistoryWindow = 3600;              % data history to keep (seconds)
    cfg.LivePipeline.AutoStartOnFirstData = true;       % auto-start when sensors receive data
    
    % ===== WEBBRIDGE OPTIONS =====
    cfg.WebBridge = struct();
    cfg.WebBridge.MatlabPort = 9000;                    % MATLAB tcpserver port
    cfg.WebBridge.HttpHost = '127.0.0.1';               % localhost only by default
    cfg.WebBridge.HttpPort = 8000;                      % HTTP/WebSocket port
    cfg.WebBridge.DataPollInterval = 1.0;               % data broadcast interval
    cfg.WebBridge.MaxConnectedClients = 10;
    cfg.WebBridge.EnableSSL = false;
    
end
```

Load and apply this configuration:

```matlab
% In your initialization script
cfg = fastsense_config();
apply_fastsense_config(cfg);

function apply_fastsense_config(cfg)
    % Apply cfg.FastSense options to FastSenseDefaults
    defaults = FastSenseDefaults();
    if isfield(cfg, 'FastSense')
        fs_opts = cfg.FastSense;
        if isfield(fs_opts, 'DownsampleMethod')
            defaults.DownsampleMethod = fs_opts.DownsampleMethod;
        end
        if isfield(fs_opts, 'StorageMode')
            defaults.StorageMode = fs_opts.StorageMode;
        end
        % ... etc for other fields
    end
end
```

---

## Architecture Diagram: Configuration Cascade

```mermaid
flowchart TD
    A["Environment Variables<br/>(FASTSENSE_*)"] -->|highest priority| B["Constructor Arguments<br/>(name-value pairs)"]
    B -->|override| C["Object Properties<br/>(runtime mutations)"]
    C -->|fallback| D["FastSenseDefaults()<br/>(global config file)"]
    D -->|fallback| E["Hardcoded Defaults<br/>(built-in values)"]
    
    F["FastSenseTheme<br/>(preset or custom)"] -->|applies| C
    G["DashboardTheme<br/>(extends FastSenseTheme)"] -->|applies| C
    
    C -.->|stored in| H["Sensor Object<br/>(state-dependent rules)"]
    C -.->|stored in| I["DashboardEngine<br/>(live mode config)"]
    C -.->|stored in| J["EventConfig<br/>(detection rules)"]
    
    style A fill:#ff9999
    style B fill:#ffcc99
    style C fill:#ffff99
    style D fill:#ccffcc
    style E fill:#ccccff
```

---

## Data Flow: Configuration to Runtime

```mermaid
sequenceDiagram
    participant User as User Code
    participant FastSense
    participant Theme as FastSenseTheme
    participant Render as Renderer
    
    User->>FastSense: Constructor with options
    FastSense->>FastSense: Merge env vars + defaults
    FastSense->>Theme: Resolve theme name/struct
    Theme-->>FastSense: Complete theme struct
    FastSense->>FastSense: Apply theme colors
    User->>FastSense: addLine(x, y, 'Color', [R G B])
    FastSense->>FastSense: Store line config
    User->>FastSense: render()
    FastSense->>Render: Create figure/axes
    Render->>Render: Apply theme colors
    Render->>Render: Create line graphics
    Render-->>FastSense: Rendered handles
    User->>FastSense: setTimeRange(t1, t2)
    FastSense->>Render: Update xlim (respects theme grid)
    User->>FastSense: addThreshold(80, 'Label', 'Warn')
    FastSense->>FastSense: Resolve threshold line style from theme
    FastSense->>Render: Draw threshold line
```

---

## Troubleshooting Configuration Issues

### Check Current Configuration

```matlab
% Print all active defaults
defaults = FastSenseDefaults();
disp(defaults);

% Check environment variables
getenv('FASTSENSE_DOWNSAMPLE_METHOD')
getenv('FASTSENSE_STORAGE_MODE')

% Inspect a FastSense instance's configuration
fp = FastSense();
fp.DownsampleMethod
fp.StorageMode
fp.Theme
```

### Reset to Factory Defaults

```matlab
% Clear persistent cache and reload defaults
clearDefaultsCache();
defaults = FastSenseDefaults();

% Reset a FastSense instance
fp = FastSense('Theme', 'default', 'StorageMode', 'auto');
```

### Verify Theme Application

```matlab
% Create with explicit theme
theme = FastSenseTheme('dark', 'LineWidth', 2.5);
fp = FastSense('Theme', theme);

% Check applied theme
currentTheme = fp.Theme;
disp(currentTheme.LineWidth);  % should print 2.5
```
