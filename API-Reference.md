# API Reference — FastPlot

Complete public API documentation for all FastPlot libraries with signatures, parameters, return types, and usage examples.

```mermaid
classDiagram
    class FastSense {
        +addLine(x, y, varargin)
        +addThreshold(value, varargin)
        +addBand(yLow, yHigh, varargin)
        +addShaded(x, y1, y2, varargin)
        +addFill(x, y, varargin)
        +addMarker(x, y, varargin)
        +addSensor(sensor, varargin)
        +render()
        +updateData(lineIndex, x, y)
        +setViolationsVisible(visible)
        +setScale(axis, scale)
        +LinkGroup string
        +Theme struct
        +StorageMode char
        +MemoryLimit double
        +ViewMode char
    }

    class Sensor {
        +X double
        +Y double
        +Key char
        +Name char
        +Units char
        +addStateChannel(stateChannel)
        +addThresholdRule(condition, value, direction, label)
        +resolve()
        +getThresholdsAt(time)
        +toDisk(varargin)
        +toMemory()
        +isOnDisk() logical
        +ResolvedThresholds struct
        +ResolvedViolations struct
    }

    class StateChannel {
        +X double
        +Y double
        +KeyName char
        +valueAt(times)
    }

    class ThresholdRule {
        +Value double
        +Direction char
        +Label char
        +Color RGB
        +LineStyle char
        +matchesState(stateStruct) logical
    }

    class FastSenseGrid {
        +tile(n) FastSense
        +axes(n) axes
        +render()
        +renderAll()
        +setTileSpan(n, span)
        +setTileTheme(n, theme)
        +setTileTitle(n, title)
        +setTileXLabel(n, label)
        +setTileYLabel(n, label)
    }

    class FastSenseDock {
        +addTab(name) FastSenseGrid
        +removeTab(name)
        +switchTab(name)
        +renderAll()
    }

    class DashboardEngine {
        +addWidget(type, varargin)
        +removeWidget(widgetId)
        +setWidgetPosition(widgetId, position)
        +render()
        +setLive(enabled, interval)
        +save(filename)
        +load(filename) DashboardEngine
        +preview()
        +Theme struct
        +LiveInterval double
    }

    class DashboardWidget {
        #render()
        #refresh()
        #getType() char
        #toStruct() struct
        +Title char
        +Description char
        +Position int32
    }

    class FastSenseWidget {
        +addLine(x, y, varargin)
        +addThreshold(value, varargin)
        +updateData(x, y)
        +SensorObj Sensor
        +XData double
        +YData double
    }

    class NumberWidget {
        +value double
        +units char
        +trend char
        +ValueFcn function_handle
        +StaticValue double
    }

    class GaugeWidget {
        +value double
        +Range double
        +Style char
        +ShowNormalFit logical
    }

    class EventDetector {
        +detect(t, y, threshold, direction, label, sensor) Event
        +MinDuration double
        +OnEventStart function_handle
        +MaxCallsPerEvent uint32
    }

    class Event {
        +StartTime double
        +EndTime double
        +Duration double
        +SensorName char
        +ThresholdLabel char
        +ThresholdValue double
        +Direction char
        +PeakValue double
        +NumPoints uint32
        +MinValue double
        +MaxValue double
        +MeanValue double
        +RmsValue double
        +StdValue double
    }

    class EventConfig {
        +addSensor(sensor, t, y)
        +setColor(label, rgb)
        +runDetection() Event
        +MinDuration double
        +AutoOpenViewer logical
    }

    class EventViewer {
        +update(events)
        +Events Event
    }

    class WebBridge {
        +serve(port, varargin)
        +registerAction(name, fcn)
        +notify(dataChange)
        +stop()
        +DashboardEngine DashboardEngine
    }

    FastSense --> StateChannel: uses
    FastSense --> ThresholdRule: uses
    Sensor --> StateChannel: contains
    Sensor --> ThresholdRule: contains
    FastSenseGrid --> FastSense: manages
    FastSenseDock --> FastSenseGrid: contains
    DashboardEngine --> DashboardWidget: manages
    FastSenseWidget --> FastSense: wraps
    FastSenseWidget --> Sensor: binds
    EventDetector --> Event: produces
    EventConfig --> EventDetector: configures
    EventViewer --> Event: displays
    WebBridge --> DashboardEngine: exposes
```

---

## FastSense — Core Plotting

### `FastSense` — Main Class

Ultra-fast time series visualization with dynamic downsampling, themes, and interactive zoom/pan.

**Constructor Signatures:**

```matlab
fp = FastSense()
fp = FastSense('Parent', axes_handle)
fp = FastSense('LinkGroup', 'group_id', 'Theme', 'dark')
fp = FastSense('Parent', ax, 'StorageMode', 'disk', 'MemoryLimit', 1e9)
```

**Parameters:**
- `Parent` (axes handle, optional) — Target axes; if empty, creates new figure/axes
- `LinkGroup` (string, optional) — Identifier for synchronized zoom/pan with other FastSense instances in same group
- `Theme` (string or struct, optional) — Theme preset ('default', 'dark', 'light', 'industrial', 'scientific', 'ocean') or custom theme struct
- `StorageMode` (char, optional) — Data storage: 'memory' (default), 'disk' (SQLite), or 'auto' (switches at MemoryLimit)
- `MemoryLimit` (double, optional) — Bytes threshold for auto disk-backing (default 500e6)
- `XType` (char, optional) — 'numeric' (default) or 'datenum' for datetime X-axis formatting
- `ViewMode` (char, optional) — 'preserve' (zoom center), 'follow' (auto-scroll), 'reset' (full range) for live updates

**Methods:**

#### `addLine(x, y, varargin)` — Add time series line

Adds a single data line to the plot. Data is not copied until `render()` (copy-on-write).

```matlab
fp.addLine(x, y)
fp.addLine(x, y, 'DisplayName', 'Sensor1', 'Color', 'b', 'LineWidth', 1.5)
fp.addLine(x, y, 'DownsampleMethod', 'lttb')
fp.addLine(t, data, 'XType', 'datenum', 'ShowViolations', true)
```

**Parameters:**
- `x` (1×N or N×1 double) — Monotonically increasing time/X values; NaN not allowed in X
- `y` (1×N or N×1 double) — Data values; NaN allowed (rendered as gaps)
- `DisplayName` (string) — Legend label for this line
- `Color` (RGB vector or char) — Line color, e.g., [0.2 0.4 0.8] or 'r'
- `LineWidth` (double) — Line width in points (default 1)
- `LineStyle` (char) — '-' (solid), '--' (dashed), ':' (dotted), '-.' (dash-dot)
- `DownsampleMethod` (char) — 'minmax' (default) or 'lttb' (shape-preserving)
- `XType` (char) — 'numeric' or 'datenum'; overrides FastSense default
- `Marker` (char) — 'o', 's', '^', etc. for scatter overlay; '' for line only

**Returns:** none

**Examples:**
```matlab
% Basic usage
fp = FastSense();
fp.addLine(linspace(0, 100, 1e7), sin(linspace(0, 100, 1e7)));
fp.render();

% With datetime
t_datenum = datenum(datetime(2024, 1, 1):hours(1):datetime(2024, 1, 31));
fp.addLine(t_datenum, randn(size(t_datenum)), 'XType', 'datenum', 'DisplayName', 'Jan 2024');
fp.render();

% Multiple lines with distinct colors
for i = 1:3
    fp.addLine(x, y(:, i), 'DisplayName', sprintf('Ch%d', i), 'Color', colors(i, :));
end
```

**Errors:**
- Non-monotonic X (not strictly increasing) → error
- Length mismatch between X and Y → error
- NaN values in X → error
- Data added after `render()` → error (call `updateData()` instead)

---

#### `addThreshold(value, varargin)` — Add horizontal threshold line

Adds a constant or time-varying threshold line with optional violation markers.

```matlab
fp.addThreshold(4.5, 'Direction', 'upper', 'Label', 'High Alarm')
fp.addThreshold([2 4], 'Direction', 'lower', 'Color', [0.8 0.2 0.2], 'ShowViolations', true)
fp.addThreshold(thX, thY, 'Direction', 'upper')  % time-varying
```

**Parameters:**
- **Scalar threshold:** `value` (double) — constant threshold level
- **Time-varying:** `value` (1×K double X knots), `varargin` contains 'Y' with 1×K double Y knots for step-function representation
- `Direction` (char) — 'upper' (violation if Y > threshold) or 'lower' (violation if Y < threshold)
- `ShowViolations` (logical, default true) — Render scatter markers at crossing points
- `Label` (string) — Threshold name for legend and event detection (e.g., 'warning', 'critical')
- `Color` (RGB or char) — Line color; default inherited from theme
- `LineStyle` (char) — '-', '--', ':', '-.' (default '-')
- `LineWidth` (double) — Threshold line width; default from theme

**Returns:** none

**Examples:**
```matlab
% Simple upper alarm
fp.addThreshold(100, 'Direction', 'upper', 'Label', 'Over 100', 'Color', 'r');

% Lower alarm with custom styling
fp.addThreshold(10, 'Direction', 'lower', 'Label', 'Below 10', ...
    'Color', [1 0.5 0.5], 'LineStyle', '--', 'ShowViolations', false);

% Time-varying threshold (ramp from 50 to 80)
thX = [0 50 100];
thY = [50 65 80];
fp.addThreshold(thX, 'Y', thY, 'Direction', 'upper', 'Label', 'Dynamic Limit');
```

**Errors:**
- Invalid Direction (not 'upper' or 'lower') → error
- Time-varying requires monotonic X knots → error
- Threshold added after `render()` → error

---

#### `addBand(yLow, yHigh, varargin)` — Add horizontal band fill

Shades a horizontal region (constant Y bounds, spans full X range) to highlight operating ranges or alarm zones.

```matlab
fp.addBand(80, 100, 'FaceColor', [1 0.9 0.9], 'FaceAlpha', 0.2, 'Label', 'Alarm Zone')
fp.addBand(20, 40)  % Default styling from theme
```

**Parameters:**
- `yLow` (double) — Bottom of band
- `yHigh` (double) — Top of band
- `FaceColor` (RGB or char) — Fill color; default theme-dependent
- `FaceAlpha` (double, 0–1) — Transparency; default 0.1
- `EdgeColor` (char or RGB) — Border color; 'none' for no border
- `Label` (string) — Legend entry

**Returns:** none

**Examples:**
```matlab
% Alarm zone (red background)
fp.addBand(90, 110, 'FaceColor', [1 0 0], 'FaceAlpha', 0.1, 'Label', 'Alarm');

% Safe operating window (green background)
fp.addBand(50, 70, 'FaceColor', [0 1 0], 'FaceAlpha', 0.05, 'Label', 'Safe');
```

---

#### `addShaded(x, y1, y2, varargin)` — Add shaded region between curves

Fills area between two curves, resampled on zoom/pan for visual clarity.

```matlab
fp.addShaded(x, y_upper, y_lower, 'FaceColor', [0 0.5 1], 'FaceAlpha', 0.2, 'Label', '±1σ')
fp.addShaded(x, y_center + std_dev, y_center - std_dev)
```

**Parameters:**
- `x` (1×N double) — X coordinates (monotonically increasing)
- `y1` (1×N double) — Upper or lower curve
- `y2` (1×N double) — Lower or upper curve (order irrelevant)
- `FaceColor` (RGB or char) — Fill color
- `FaceAlpha` (double) — Transparency (default 0.15)
- `EdgeColor` (char) — Border; 'none' (default) or RGB
- `Label` (string) — Legend entry

**Returns:** none

**Examples:**
```matlab
% Confidence interval shading
mean_signal = sin(x);
std_dev = 0.1;
fp.addShaded(x, mean_signal + std_dev, mean_signal - std_dev, ...
    'FaceColor', [0.5 0.7 1], 'FaceAlpha', 0.2, 'Label', '±1 SD');
```

---

#### `addFill(x, y, varargin)` — Add area fill to baseline

Fills area under/over a curve from a specified baseline (default Y=0).

```matlab
fp.addFill(x, y, 'BaselineValue', 0, 'FaceColor', 'cyan', 'FaceAlpha', 0.15)
fp.addFill(x, y)  % Baseline=0 by default
```

**Parameters:**
- `x` (1×N double) — X coordinates
- `y` (1×N double) — Y values
- `BaselineValue` (double) — Y value to fill to (default 0)
- `FaceColor` (RGB or char) — Fill color
- `FaceAlpha` (double) — Transparency

**Returns:** none

---

#### `addMarker(x, y, varargin)` — Add scatter event markers

Overlays scatter markers at specified (X, Y) coordinates for annotating events or anomalies.

```matlab
fp.addMarker([10 25 40], [50 55 48], 'Color', 'g', 'Size', 100, 'Label', 'Peak Events')
fp.addMarker(event_times, event_values, 'Marker', 's', 'Size', 80)
```

**Parameters:**
- `x` (1×M double) — X coordinates of markers
- `y` (1×M double) — Y coordinates of markers
- `Color` (RGB or char) — Marker color
- `Size` (double) — Marker size in points (default 36)
- `Marker` (char) — 'o' (circle, default), 's' (square), '^' (triangle), etc.
- `Label` (string) — Legend entry

**Returns:** none

---

#### `addSensor(sensor, varargin)` — Add Sensor with threshold rules

Integrates a Sensor object, automatically adding its lines and optionally visualizing resolved thresholds and violations.

```matlab
fp.addSensor(sensor_obj)
fp.addSensor(sensor_obj, 'ShowThresholds', true, 'ShowViolations', true)
fp.addSensor(sensor_obj, 'DisplayName', 'Motor1')
```

**Parameters:**
- `sensor_obj` (Sensor handle) — Sensor with data (X, Y) and optional threshold rules
- `ShowThresholds` (logical, default false) — Render threshold lines from sensor's ResolvedThresholds
- `ShowViolations` (logical, default true) — Render violation markers
- `DisplayName` (string) — Override sensor's name in legend

**Returns:** none

**Examples:**
```matlab
% Create and plot a sensor with state-dependent thresholds
s = Sensor('temp', 'Name', 'Reactor Temp');
s.X = linspace(0, 100, 1e6);
s.Y = 300 + 10*randn(1, 1e6);
s.addThresholdRule([], 320, 'upper', 'Normal High');
s.addThresholdRule([], 350, 'upper', 'Alarm');
s.resolve();

fp = FastSense('Theme', 'dark');
fp.addSensor(s, 'ShowThresholds', true);
fp.render();
```

---

#### `render()` — Finalize and display plot

Creates figure/axes, renders all added lines, thresholds, and bands. Installs zoom/pan listeners and interactive toolbar.

```matlab
fp.render()
fp.render('ShowGrid', true, 'ShowLegend', true)
```

**Parameters:**
- `ShowGrid` (logical) — Display grid (default true if theme specifies)
- `ShowLegend` (logical) — Display legend (default true if any DisplayName)
- `XLabel` (string) — X-axis label (default '')
- `YLabel` (string) — Y-axis label (default '')
- `Title` (string) — Plot title

**Returns:** none

**Errors:**
- Mismatched X/Y lengths in any line → error (should have been caught in `addLine`)
- Non-monotonic X → error

---

#### `updateData(lineIndex, x, y)` — Replace line data in-place

Updates a line's data after `render()` without recreating graphics objects (efficient for live streaming).

```matlab
fp.updateData(1, t_new, y_new)  % Update first line
fp.updateData(2, x, y)          % Update second line
```

**Parameters:**
- `lineIndex` (uint32) — 1-based index of line to update (in add order)
- `x` (1×N double) — New X data (must be monotonically increasing)
- `y` (1×N double) — New Y data

**Returns:** none

**Notes:**
- Resets pyramid cache for the updated line
- Re-triggers downsampling on next zoom/pan
- Does NOT reset axis limits; use `axis auto` if needed

---

#### `setViolationsVisible(visible)` — Toggle violation markers

Shows or hides all violation markers across all thresholds without modifying threshold visibility.

```matlab
fp.setViolationsVisible(true)   % Show all violations
fp.setViolationsVisible(false)  % Hide all violations
```

**Parameters:**
- `visible` (logical) — true = show, false = hide

**Returns:** none

---

#### `setScale(axis, scale)` — Apply logarithmic or other scaling

Transforms the Y-axis (or X-axis) to logarithmic, square-root, or other scales for better visualization of wide-range data.

```matlab
fp.setScale('Y', 'log')    % Logarithmic Y-axis
fp.setScale('X', 'sqrt')   % Square-root X-axis
fp.setScale('Y', 'linear') % Reset to linear
```

**Parameters:**
- `axis` (char) — 'X' or 'Y'
- `scale` (char) — 'linear' (default), 'log', 'sqrt', 'log10', 'pow2'

**Returns:** none

---

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ParentAxes` | axes | [] | Target axes (empty = create new) |
| `LinkGroup` | string | '' | Synchronized zoom group ID |
| `Theme` | struct | default | Visual styling from FastSenseTheme |
| `IsRendered` | logical | false | True after `render()` |
| `StorageMode` | char | 'memory' | 'memory', 'disk', or 'auto' |
| `MemoryLimit` | double | 500e6 | Byte threshold for disk-backing |
| `XType` | char | 'numeric' | 'numeric' or 'datenum' |
| `ViewMode` | char | 'preserve' | 'preserve', 'follow', or 'reset' for live updates |
| `ShowProgress` | logical | false | Display progress bar during render |
| `DeferDraw` | logical | false | Skip drawnow during batch operations |

---

## SensorThreshold — Monitoring System

### `Sensor` — Time series container with threshold rules

Holds time-series data (X, Y) with optional discrete state channels and threshold rules that activate conditionally. Supports in-memory or disk-backed storage via FastSenseDataStore.

**Constructor:**

```matlab
s = Sensor('key1', 'Name', 'Sensor1')
s = Sensor('key2', 'MatFile', 'data.mat', 'KeyName', 'time_utc')
s = Sensor('key3', 'Source', dataSource)
```

**Parameters:**
- `key` (string) — Unique identifier for this sensor (first positional arg)
- `Name` (string) — Display name (default = key)
- `Units` (string) — Physical units (e.g., 'bar', '°C') for dashboards
- `MatFile` (string) — .mat file path; loads X from KeyName field, Y from key field
- `KeyName` (string) — Field name in MatFile for X data (default 'time')
- `Source` (DataSource) — External data source object (MatFileDataSource, etc.)

**Properties:**

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `X` | 1×N double | [] | Time/X values (monotonically increasing) |
| `Y` | 1×N double | [] | Data values (may contain NaN) |
| `Key` | string | — | Unique ID (read-only) |
| `Name` | string | Key | Display name |
| `Units` | string | '' | Physical units |
| `ID` | uint32 | [] | Numeric ID (optional) |
| `ResolvedThresholds` | struct | [] | Output of resolve() |
| `ResolvedViolations` | struct | [] | Violation events |
| `StateChannels` | StateChannel[] | [] | Discrete mode signals |
| `ThresholdRules` | ThresholdRule[] | [] | Conditional thresholds |

**Methods:**

#### `addStateChannel(stateChannel)` — Attach discrete state signal

Adds a StateChannel that models discrete system state (e.g., 'idle', 'running', 'shutdown') at different times. Used by ThresholdRules to condition threshold activation.

```matlab
sc = StateChannel('machine_mode');
sc.X = [0 30 60 90];
sc.Y = [0 1 1 0];  % 0=idle, 1=running
s.addStateChannel(sc);
```

**Parameters:**
- `stateChannel` (StateChannel handle) — State signal to attach

**Returns:** none

---

#### `addThresholdRule(condition, value, direction, label)` — Add threshold rule

Defines a conditional threshold that activates only when all state conditions match. Multiple rules can apply to the same threshold level (e.g., upper and lower limits in different states).

```matlab
s.addThresholdRule([], 100, 'upper', 'Unconditional High')  % Always active
s.addThresholdRule(struct('machine_mode', 1), 80, 'upper', 'Run High')  % Only when mode=1
s.addThresholdRule(struct('machine_mode', 1, 'zone', 'A'), 75, 'lower', 'Zone A Low')  % Multi-field AND
```

**Parameters:**
- `condition` (struct or []) — State conditions; empty [] = always active. Struct fields are state channel KeyNames; values are target state values (numeric or string)
- `value` (double) — Threshold numeric value
- `direction` (char) — 'upper' or 'lower'
- `label` (string) — Descriptive name (e.g., 'warning', 'critical')

**Returns:** none

---

#### `resolve()` — Precompute violations and thresholds

Evaluates all ThresholdRules across StateChannels to compute which thresholds are active at each time and which data points violate them. Results stored in `ResolvedThresholds` and `ResolvedViolations`.

```matlab
s.resolve()  % In-memory
s.resolve('UseMex', true)  % Force MEX path if available
```

**Parameters:**
- `UseMex` (logical, optional) — Force use of MEX implementation (default auto-detect)

**Returns:** none

**Performance:**
- In-memory: O(T·S·R) where T=data points, S=state channels, R=threshold rules. Typically <100ms for 1M points, <10s for 100M with MEX.
- Disk-backed: MEX-optimized SQL queries with early termination; <5s for 500M points.

---

#### `getThresholdsAt(time)` — Query active thresholds at a timestamp

Returns a struct of threshold values that are active at the specified time, accounting for all state conditions.

```matlab
th = s.getThresholdsAt(50.5)  % At time 50.5
% Returns: struct with fields for each active threshold (e.g., th.warning=80, th.critical=95)
```

**Parameters:**
- `time` (double) — Query time (must be within X range)

**Returns:** struct with fields named by ThresholdRule labels, values are numeric thresholds (empty struct if no rules active)

---

#### `toDisk()` — Move data to SQLite disk storage

Converts in-memory data to disk-backed FastSenseDataStore (SQLite with chunked BLOB storage) to conserve RAM on large datasets.

```matlab
s.toDisk()  % Auto-location in temp directory
s.toDisk('Location', '/data/sensors/cache')  % Custom path
s.toDisk('ChunkSize', 50000)  % Points per chunk (default 100K)
```

**Parameters:**
- `Location` (string) — Directory for SQLite files (default MATLAB tempdir)
- `ChunkSize` (uint32) — Points per chunk (default 100000)

**Returns:** none

**Notes:**
- Data is immutable after `toDisk()`; changes require `toMemory()` first
- Rebuilding pyramid cache happens automatically on first zoom after `toDisk()`

---

#### `toMemory()` — Restore from disk to RAM

Loads disk-backed data back into memory.

```matlab
s.toMemory()  % Restore to X/Y properties
```

**Returns:** none

---

#### `isOnDisk()` — Check storage mode

Returns true if data is currently disk-backed.

```matlab
isDisked = s.isOnDisk()  % logical
```

**Returns:** logical

---

### `StateChannel` — Discrete state signal

Models a piecewise-constant ("zero-order hold") state signal that changes at specific times. Used to condition threshold activation.

**Constructor:**

```matlab
sc = StateChannel('key1')
sc = StateChannel('key1', 'Name', 'Machine Mode')
sc = StateChannel('key1', 'MatFile', 'state.mat', 'KeyName', 'timestamps')
```

**Parameters:**
- `key` (string) — Unique identifier
- `Name` (string) — Display name (default = key)
- `MatFile` (string) — .mat file with state data
- `KeyName` (string) — Field name for X data in .mat file (default 'time')

**Properties:**

| Property | Type | Description |
|----------|------|-------------|
| `X` | 1×M double | Transition times (monotonically increasing) |
| `Y` | 1×M (numeric or cell string) | State values (numeric or string) |
| `KeyName` | string | Unique identifier |

**Methods:**

#### `valueAt(times)` — Query state at times

Returns state values at specified timestamps using forward-fill (last-observation-carry-forward) interpolation.

```matlab
state_at_50 = sc.valueAt(50.0)          % Scalar → scalar
states = sc.valueAt([10 20 30 40])      % Vector → vector
```

**Parameters:**
- `times` (double scalar or 1×M vector) — Query time(s)

**Returns:** 
- Scalar times → scalar state value (numeric or string)
- Vector times → 1×M state values (numeric vector or cell string array)

**Notes:**
- Times before first X return Y(1)
- Times after last X return Y(end)
- Uses binary search internally (O(log M) per query)

---

### `ThresholdRule` — Conditional threshold definition

Encodes a threshold value with optional state conditions, visual styling, and metadata.

**Constructor:**

```matlab
rule = ThresholdRule(struct('mode', 1), 100, 'upper', 'Run Limit')
rule = ThresholdRule([], 50, 'lower', 'Min')  % Unconditional
```

**Parameters:**
- `condition` (struct or []) — AND'd state conditions
- `value` (double) — Threshold level
- `direction` (char) — 'upper' or 'lower'
- `label` (string) — Display name

**Properties:**

| Property | Type | Default |
|----------|------|---------|
| `Condition` | struct | [] |
| `Value` | double | — |
| `Direction` | char | — |
| `Label` | string | — |
| `Color` | RGB | theme-dependent |
| `LineStyle` | char | '-' |
| `LineWidth` | double | theme-dependent |

**Methods:**

#### `matchesState(stateStruct)` — Test if rule applies

Evaluates whether a state struct matches this rule's condition.

```matlab
matches = rule.matchesState(struct('mode', 1))  % true if condition met
```

**Parameters:**
- `stateStruct` (struct) — State values keyed by StateChannel KeyName

**Returns:** logical

---

### `SensorRegistry` — Predefined sensor catalog

Static (singleton-like) class providing a global catalog of sensors for quick access and organization.

**Methods:**

#### `get(key)` — Retrieve sensor by key

```matlab
s = SensorRegistry.get('pressure_01')
```

**Parameters:**
- `key` (string) — Sensor key

**Returns:** Sensor handle or error if not found

---

#### `getMultiple(keys)` — Batch retrieve sensors
