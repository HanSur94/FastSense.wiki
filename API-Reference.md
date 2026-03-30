# API Reference

## Architecture Overview

```mermaid
graph TD
    A[FastSense] -->|renders| B[Graphics Pipeline]
    A -->|downsamples via| C[Pyramid Cache]
    A -->|queries| D[Binary Search]
    A -->|detects violations| E[Threshold Engine]
    
    F[Sensor] -->|stores| G[Time Series Data]
    F -->|evaluates| H[ThresholdRules]
    F -->|conditions| I[StateChannels]
    
    J[Dashboard Engine] -->|contains| K[DashboardWidgets]
    K -->|bind to| F
    K -->|render via| A
    
    L[EventDetection] -->|monitors| H
    L -->|produces| M[Events]
    M -->|visualized by| N[EventViewer]
    
    O[WebBridge] -->|serves| P[Web UI]
    P -->|queries| Q[REST API]
    Q -->|reads| R[SQLite DB]
```

---

## FastSense Module

Ultra-fast time-series plotting with dynamic downsampling, multi-level pyramid caching, and SIMD-accelerated graphics.

### FastSense (class)

Main plotting engine supporting 1K–100M data points with fluid zoom/pan interaction.

**Constructor:**
```matlab
fp = FastSense(varargin)
```

**Parameters:**
- `'Figure'` (handle) — Reuse existing figure; default: create new
- `'Axes'` (handle) — Reuse existing axes; default: create new within figure
- `'Theme'` (struct|char) — Theme preset ('default','dark','light','industrial','scientific','ocean') or custom struct; default: 'default'
- `'DownsampleMethod'` (char) — 'minmax' or 'lttb'; default: 'minmax'
- `'DownsampleFactor'` (double) — Reduction ratio (e.g., 100 for 100:1 reduction); default: 100
- `'PyramidReduction'` (double) — Level-to-level reduction in pyramid cache; default: 10
- `'StorageMode'` (char) — 'auto' (disk if >500MB), 'memory', 'disk'; default: 'auto'
- `'MemoryLimit'` (double) — Threshold (bytes) to trigger disk spillover; default: 500e6
- `'DeferDraw'` (logical) — Suppress automatic `drawnow()`; default: false
- `'ShowProgress'` (logical) — Show progress bar during rendering; default: false
- `'LinkGroup'` (char) — Sync zoom across plots with same LinkGroup name; default: ''

**Returns:** `FastSense` handle object

**Usage:**
```matlab
fp = FastSense('Theme', 'dark', 'DownsampleMethod', 'lttb');
fp.addLine(x, y, 'DisplayName', 'Temperature');
fp.addThreshold(85, 'Direction', 'upper', 'Label', 'Alarm');
fp.render();
```

---

### addLine (method)

Add a data line to the plot.

**Signature:**
```matlab
addLine(fp, x, y, varargin)
```

**Parameters:**
- `x` (1×N double) — X-axis values (time); must be monotonically increasing
- `y` (1×N double) — Y-axis values (data); NaN values create visual gaps
- `'DisplayName'` (char) — Legend label; default: auto-generated
- `'Color'` (1×3 double|char) — Line color [R G B] or named color; default: auto-cycle from theme
- `'LineWidth'` (double) — Line thickness; default: 1.5
- `'LineStyle'` (char) — '-' (solid), '--' (dashed), ':' (dotted), '-.' (dash-dot); default: '-'
- `'DownsampleMethod'` (char) — Override global 'minmax' or 'lttb'; default: inherited
- `'XType'` (char) — 'numeric' (default) or 'datenum' for datetime X-axis

**Errors:**
- X not sorted or non-monotonic → Error: "X must be monotonically increasing"
- X and Y length mismatch → Error: "X and Y must have the same length"
- Column vector input → Automatically transposed to row vector

**Returns:** None (modifies `FastSense` state)

**Usage:**
```matlab
fp.addLine(t, temperature, 'DisplayName', 'Sensor 1', 'Color', 'r');
fp.addLine(t, pressure, 'DisplayName', 'Sensor 2', 'Color', [0 0.5 1]);
```

---

### addThreshold (method)

Add a scalar or time-varying threshold line.

**Signature:**
```matlab
addThreshold(fp, varargin)
```

**Parameters (scalar threshold):**
- `value` (double) — Constant threshold value
- `'Direction'` (char) — 'upper' (above threshold) or 'lower' (below); default: 'upper'
- `'Label'` (char) — Display label; default: empty
- `'Color'` (1×3 double|char) — Line color; default: theme default
- `'LineStyle'` (char) — '--' (dashed), ':' (dotted), etc.; default: '--'
- `'LineWidth'` (double) — Default: 2
- `'ShowViolations'` (logical) — Render violation markers; default: true

**Parameters (time-varying threshold):**
- `thX` (1×K double) — X-axis knot points (times where threshold changes)
- `thY` (1×K double) — Threshold values at each knot; forms step function
- Same options as scalar threshold

**Errors:**
- Cannot call after `render()` → Error: "Cannot add thresholds after render()"
- `thX` not sorted → Error: "Threshold X must be monotonically increasing"

**Returns:** None

**Usage:**
```matlab
% Scalar threshold
fp.addThreshold(85, 'Direction', 'upper', 'Label', 'Alarm', 'Color', 'r');

% Time-varying threshold (state-dependent)
tTh = [0, 100, 500];
valTh = [70, 90, 70];  % threshold varies by time segment
fp.addThreshold(tTh, valTh, 'Direction', 'upper', 'Label', 'Dynamic Limit');
```

---

### addShaded (method)

Add a filled region between two curves.

**Signature:**
```matlab
addShaded(fp, x, y1, y2, varargin)
```

**Parameters:**
- `x` (1×N double) — X-axis values
- `y1` (1×N double) — Lower bound (e.g., confidence interval low)
- `y2` (1×N double) — Upper bound (e.g., confidence interval high)
- `'Label'` (char) — Legend label; default: empty
- `'FaceColor'` (1×3 double|char) — Fill color; default: [0.7 0.7 0.7]
- `'FaceAlpha'` (double) — Transparency 0–1; default: 0.3
- `'EdgeColor'` (1×3 double|char) — Border color; default: 'none'

**Errors:**
- After `render()` → Error: "Cannot add shaded regions after render()"
- X not monotonic → Error: "X must be monotonically increasing"

**Returns:** None

**Usage:**
```matlab
% Confidence envelope
y_mean = sin(t);
y_std = 0.1 * ones(size(t));
fp.addShaded(t, y_mean - y_std, y_mean + y_std, 'Label', '±1σ');
fp.addLine(t, y_mean, 'DisplayName', 'Mean');
```

---

### addBand (method)

Add a background shaded region (e.g., alarm zone).

**Signature:**
```matlab
addBand(fp, yMin, yMax, varargin)
```

**Parameters:**
- `yMin` (double) — Lower Y limit
- `yMax` (double) — Upper Y limit
- `'Label'` (char) — Legend label; default: empty
- `'Color'` (1×3 double|char) — Fill color; default: [1 0 0]
- `'FaceAlpha'` (double) — Transparency; default: 0.1

**Errors:**
- After `render()` → Error: "Cannot add bands after render()"

**Returns:** None

**Usage:**
```matlab
fp.addBand(80, 100, 'Label', 'Alarm Zone', 'Color', 'r', 'FaceAlpha', 0.15);
fp.addBand(0, 20, 'Label', 'Safe Zone', 'Color', 'g', 'FaceAlpha', 0.1);
```

---

### addFill (method)

Add area-under-curve fill.

**Signature:**
```matlab
addFill(fp, x, y, varargin)
```

**Parameters:**
- `x` (1×N double) — X values
- `y` (1×N double) — Y values
- `'Baseline'` (double) — Y-axis baseline; default: 0
- `'Label'` (char) — Default: empty
- `'Color'` (1×3 double|char) — Fill color; default: theme color
- `'FaceAlpha'` (double) — Default: 0.3

**Errors:**
- After `render()` → Error: "Cannot add fills after render()"

**Returns:** None

**Usage:**
```matlab
fp.addFill(t, power, 'Baseline', 0, 'Color', 'b', 'Label', 'Energy');
```

---

### addMarker (method)

Add event markers (points) to the plot.

**Signature:**
```matlab
addMarker(fp, x, y, varargin)
```

**Parameters:**
- `x` (1×M double) — X coordinates of markers
- `y` (1×M double) — Y coordinates of markers
- `'Marker'` (char) — 'o' (circle), 's' (square), '^' (triangle), '*' (star), 'x', '+'; default: 'o'
- `'MarkerSize'` (double) — Default: 6
- `'MarkerEdgeColor'` (1×3 double|char) — Default: theme color
- `'MarkerFaceColor'` (1×3 double|char) — Default: theme color
- `'Label'` (char) — Legend label; default: empty

**Errors:**
- After `render()` → Error: "Cannot add markers after render()"

**Returns:** None

**Usage:**
```matlab
fault_times = [123, 456, 789];
fault_values = [75, 92, 88];
fp.addMarker(fault_times, fault_values, 'Marker', 'x', 'Color', 'r', 'Label', 'Faults');
```

---

### addSensor (method)

Add a Sensor object with automatic threshold visualization.

**Signature:**
```matlab
addSensor(fp, sensor, varargin)
```

**Parameters:**
- `sensor` (Sensor) — Sensor object containing X, Y, ThresholdRules, StateChannels
- `'DisplayName'` (char) — Override sensor name; default: sensor.Name
- `'ShowThresholds'` (logical) — Render thresholds; default: true
- `'LineColor'` (1×3 double|char) — Line color; default: auto

**Errors:**
- Sensor has no X/Y data → Error: "Sensor must have X and Y data"

**Returns:** None

**Usage:**
```matlab
sensor = Sensor('Key', 'T-401');
sensor.X = temperature_time;
sensor.Y = temperature_data;
sensor.addThresholdRule(struct('mode', 1), 85, 'Direction', 'upper', 'Label', 'Warn');
fp.addSensor(sensor, 'ShowThresholds', true);
```

---

### render (method)

Create figure/axes and draw all lines, thresholds, violations, bands, and markers.

**Signature:**
```matlab
render(fp)
```

**Parameters:** None

**Behavior:**
- Creates figure and axes if not already created
- Generates multi-level pyramid caches for all lines
- Downsamples visible data based on current axis limits
- Creates line graphics handles, threshold lines, violation markers
- Installs zoom/pan callbacks
- Prevents double-render (subsequent calls ignored unless data updated)

**Errors:**
- No lines added → Warning: "No lines to render"

**Returns:** None

**Usage:**
```matlab
fp.addLine(x1, y1);
fp.addLine(x2, y2);
fp.addThreshold(80);
fp.render();
grid on; legend('show');
```

---

### updateData (method)

Replace data for an existing line without full re-render.

**Signature:**
```matlab
updateData(fp, lineIdx, newX, newY)
```

**Parameters:**
- `lineIdx` (int) — Index of line to update (1-based)
- `newX` (1×N double) — New X data
- `newY` (1×N double) — New Y data

**Behavior:**
- Rebuilds pyramid cache for the updated line
- Re-downsamples to current view
- Updates line graphics without destroying axes
- Significantly faster than full re-render for large datasets

**Errors:**
- `lineIdx` out of range → Error: "Line index out of range"
- Not yet rendered → Error: "Must render() before updateData()"

**Returns:** None

**Usage:**
```matlab
fp.render();
% ... later, new data arrives ...
new_time = [old_time, new_time_chunk];
new_values = [old_values, new_values_chunk];
fp.updateData(1, new_time, new_values);
```

---

### setScale (method)

Toggle logarithmic Y-axis scaling.

**Signature:**
```matlab
setScale(fp, mode)
```

**Parameters:**
- `mode` (char) — 'linear' or 'log'; default: 'linear'

**Returns:** None

**Usage:**
```matlab
fp.setScale('log');  % Use log scale for exponential data
fp.setScale('linear');  % Switch back
```

---

### setViewMode (method)

Configure how the X-axis behaves during live updates.

**Signature:**
```matlab
setViewMode(fp, mode)
```

**Parameters:**
- `mode` (char) — One of:
  - `'preserve'` — Keep current xlim when data updates (zoom out if data exceeds limits)
  - `'follow'` — Auto-scroll to show latest data (right edge always at newest point)
  - `'reset'` — Reset to full data range on each update

**Returns:** None

**Usage:**
```matlab
fp.setViewMode('follow');  % Live monitoring mode
```

---

### setViolationsVisible (method)

Toggle visibility of violation markers.

**Signature:**
```matlab
setViolationsVisible(fp, visible)
```

**Parameters:**
- `visible` (logical) — true = show markers, false = hide

**Returns:** None

**Usage:**
```matlab
fp.setViolationsVisible(false);  % Hide clutter for presentation
fp.setViolationsVisible(true);   % Show for analysis
```

---

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Figure` | handle | [] | Figure handle (set automatically on render) |
| `Axes` | handle | [] | Axes handle (set automatically) |
| `Theme` | struct | FastSenseTheme('default') | Color/style configuration |
| `DownsampleMethod` | char | 'minmax' | 'minmax' or 'lttb' |
| `DownsampleFactor` | double | 100 | Reduction ratio for downsampling |
| `PyramidReduction` | double | 10 | Level-to-level reduction |
| `StorageMode` | char | 'auto' | 'auto', 'memory', or 'disk' |
| `MemoryLimit` | double | 500e6 | Bytes; triggers disk spillover |
| `IsRendered` | logical (read-only) | false | true after render() called |
| `XType` | char | 'numeric' | 'numeric' or 'datenum' |
| `Lines` | struct array (read-only) | [] | Metadata for each added line |
| `Thresholds` | struct array (read-only) | [] | Threshold definitions |

---

### Errors & Exceptions

| Error | Condition | Resolution |
|-------|-----------|-----------|
| "X and Y must have same length" | addLine called with mismatched arrays | Ensure `numel(x) == numel(y)` |
| "X must be monotonically increasing" | X values not sorted | Sort X and reorder Y accordingly |
| "Cannot add ... after render()" | Called after render() | Add all lines/thresholds before render() |
| "Line index out of range" | updateData with invalid index | Check line count via `numel(fp.Lines)` |

---

## SensorThreshold Module

State-dependent threshold system with automatic violation detection.

### Sensor (class)

Container for time-series data, state channels, and threshold rules with batch evaluation.

**Constructor:**
```matlab
sensor = Sensor(varargin)
```

**Parameters:**
- `'Key'` (char) — Unique identifier; default: ''
- `'Name'` (char) — Display name; default: Key
- `'Units'` (char) — Unit label (e.g., '°C'); default: ''
- `'MatFile'` (char) — .mat file path to load X/Y data; default: empty
- `'MatFileVars'` (cell) — Variable names {'xVar', 'yVar'} in MatFile; default: {'X', 'Y'}

**Returns:** `Sensor` handle object

**Usage:**
```matlab
sensor = Sensor('Key', 'T-401', 'Name', 'Reactor Temp', 'Units', '°C');
sensor.X = time_vector;
sensor.Y = temperature_vector;
```

---

### addStateChannel (method)

Attach a time-indexed state variable for conditional thresholds.

**Signature:**
```matlab
addStateChannel(sensor, keyName, x, y)
```

**Parameters:**
- `keyName` (char) — State variable name (referenced in ThresholdRules); e.g., 'machine' or 'zone'
- `x` (1×M double) — Timestamps where state changes
- `y` (1×M double or cell array) — State values (numeric or string); must match x length

**Returns:** None

**Usage:**
```matlab
% Numeric state: 1=idle, 2=running, 3=maintenance
mode_times = [0, 100, 500, 600];
mode_states = [1, 2, 1, 3];
sensor.addStateChannel('machine', mode_times, mode_states);

% String state: 'idle', 'heating', 'cooling'
phase_times = [0, 200, 400];
phase_states = {'idle', 'heating', 'cooling'};
sensor.addStateChannel('phase', phase_times, phase_states);
```

---

### addThresholdRule (method)

Define a condition-dependent threshold with violation direction.

**Signature:**
```matlab
addThresholdRule(sensor, condition, value, varargin)
```

**Parameters:**
- `condition` (struct) — State matching criteria; e.g., `struct('machine', 1)` or `struct('machine', 1, 'zone', 2)` for AND logic. Empty `struct()` = always active.
- `value` (double) — Threshold value
- `'Direction'` (char) — 'upper' (y > value) or 'lower' (y < value); default: 'upper'
- `'Label'` (char) — Display label for violation reports; default: empty
- `'Color'` (1×3 double|char) — RGB or named color; used by threshold visualization and widgets; default: empty
- `'LineStyle'` (char) — '--', ':', etc.; default: '--'

**Errors:**
- Invalid Direction → Error: "Direction must be 'upper' or 'lower'"

**Returns:** None

**Usage:**
```matlab
% Threshold active when machine == 1
sensor.addThresholdRule(struct('machine', 1), 85, ...
    'Direction', 'upper', 'Label', 'Warn', 'Color', 'r');

% Threshold active when machine == 1 AND zone == 2
sensor.addThresholdRule(struct('machine', 1, 'zone', 2), 100, ...
    'Direction', 'upper', 'Label', 'Critical', 'Color', [1 0 0]);

% Always-active threshold (no condition)
sensor.addThresholdRule(struct(), 50, 'Direction', 'lower', 'Label', 'Min');
```

---

### resolve (method)

Precompute all threshold violations given current state channels and data.

**Signature:**
```matlab
[thresholds, violations] = resolve(sensor)
```

**Returns:**
- `thresholds` (struct array) — Resolved threshold time series with fields:
  - `Label` (char) — Threshold label
  - `Direction` (char) — 'upper' or 'lower'
  - `X` (1×K double) — Time knots (sparse, only where threshold changes or active)
  - `Y` (1×K double) — Threshold values
  - `Color`, `LineStyle` — Rendering metadata
- `violations` (struct array) — Detected violations with fields:
  - `Label` (char) — Threshold label
  - `X` (1×M double) — Times where violations occur
  - `Y` (1×M double) — Data values at violations
  - `Direction` (char) — 'upper' or 'lower'

**Algorithm:**
Segment-based vectorized O(S×R) where S = state transitions, R = rules. Binary search + SIMD comparison within active segments. Falls back to pure-MATLAB vectorized `find()`.

**Usage:**
```matlab
[thresholds, violations] = sensor.resolve();
% Use thresholds for plotting threshold lines
% Use violations for violation markers
```

---

### getThresholdsAt (method)

Query active thresholds at a specific time.

**Signature:**
```matlab
activeThresholds = getThresholdsAt(sensor, t)
```

**Parameters:**
- `t` (double) — Query time

**Returns:** `activeThresholds` (struct array) — Threshold rules active at time t

**Usage:**
```matlab
rules = sensor.getThresholdsAt(250);  % What thresholds are active at t=250?
```

---

### toDisk (method)

Migrate sensor data to SQLite storage.

**Signature:**
```matlab
toDisk(sensor, varargin)
```

**Parameters:**
- `'Path'` (char) — Directory for SQLite .fpdb file; default: tempdir

**Behavior:**
- Creates FastSenseDataStore (SQLite) backend
- Transfers X/Y to database with chunk-based storage
- Clears in-memory X/Y to free RAM
- Subsequent resolve/plotting uses disk-backed queries

**Returns:** None

**Usage:**
```matlab
sensor.toDisk('Path', '/data');  % Offload 100M+ points to disk
[thresholds, violations] = sensor.resolve();  % Still works, querying disk
```

---

### isOnDisk (method)

Check if sensor data is stored on disk.

**Signature:**
```matlab
tf = isOnDisk(sensor)
```

**Returns:** `tf` (logical)

**Usage:**
```matlab
if ~sensor.isOnDisk()
    sensor.toDisk();  % Offload if memory gets tight
end
```

---

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Key` | char | '' | Unique sensor identifier |
| `Name` | char | Key | Display name |
| `Units` | char | '' | Unit label (°C, bar, etc.) |
| `X` | 1×N double | [] | Time-axis values |
| `Y` | 1×N double | [] | Data values |
| `StateChannels` | cell array | {} | StateChannel objects |
| `ThresholdRules` | struct array | [] | ThresholdRule objects |

---

### StateChannel (class)

Zero-order-hold (piecewise-constant) state variable with efficient lookup.

**Constructor:**
```matlab
sc = StateChannel(x, y, 'KeyName', keyName)
```

**Parameters:**
- `x` (1×M double) — Transition timestamps (sorted)
- `y` (1×M double or cell) — State values (numeric or string)
- `'KeyName'` (char) — Name for reference in conditions; default: 'state'

**Usage:**
```matlab
sc = StateChannel([0 100 500], [1 2 1], 'KeyName', 'machine');
```

---

### valueAt (method)

Look up state value at a given time (forward-fill semantics).

**Signature:**
```matlab
val = valueAt(sc, t)
```

**Parameters:**
- `t` (double|1×N double) — Query time(s)

**Returns:** `val` — State value (scalar or same size as `t`)

**Usage:**
```matlab
mode_at_250 = sc.valueAt(250);  % Returns state value at t=250
modes = sc.valueAt([100, 250, 400]);  % Batch query
```

---

### ThresholdRule (class)

Condition-value pair for state-dependent thresholds.

**Constructor:**
```matlab
rule = ThresholdRule(condition, value, varargin)
```

**Parameters:**
- `condition` (struct) — State matching; empty = always active
- `value` (double) — Threshold value
- (See addThresholdRule for options)

**Properties:**
- `Condition` (struct)
- `Value` (double)
- `Direction` (char)
- `Label` (char)
- `Color` (1×3 double)
- `LineStyle` (char)

---

### matchesState (method)

Check if a state struct satisfies this rule's condition.

**Signature:**
```matlab
tf = matchesState(rule, stateStruct)
```

**Parameters:**
- `stateStruct` (struct) — State values; e.g., `struct('machine', 1, 'zone', 2)`

**Returns:** `tf` (logical)

**Usage:**
```matlab
rule = ThresholdRule(struct('machine', 1), 85);
tf = rule.matchesState(struct('machine', 1));  % true
tf = rule.matchesState(struct('machine', 2));  % false
```

---

## Dashboard Module

Widget-based configurable dashboards with JSON persistence and live mode.

### DashboardEngine (class)

Top-level dashboard orchestrator managing widgets, layout, and live updates.

**Constructor:**
```matlab
engine = DashboardEngine(varargin)
```

**Parameters:**
- `'Name'` (char) — Dashboard name; default: 'Dashboard'
- `'Theme'` (struct|char) — Theme preset or custom struct; default: 'default'
- `'Interval'` (double) — Live update interval (seconds); default: 1.0
- `'Figure'` (handle) — Reuse existing figure; default: create new

**Returns:** `DashboardEngine` handle object

**Usage:**
```matlab
engine = DashboardEngine('Name', 'Process Monitor', 'Theme', 'dark', 'Interval', 2);
```

---

### addWidget (method)

Create and add a dashboard widget.

**Signature:**
```matlab
widget = addWidget(engine, type, varargin)
```

**Parameters:**
- `type` (char) — Widget type: 'fastsense', 'number', 'gauge', 'status', 'text', 'table', 'timeline', 'heatmap', 'barchart', 'histogram', 'scatter', 'image', 'multistatus', 'group'
- Widget-specific name-value pairs (see widget classes below)

**Returns:** `widget` (DashboardWidget) — Handle to created widget

**Common options (all widgets):**
- `'Title'` (char) — Widget title; default: auto from Sensor
- `'Position'` ([col, row, width, height]) — Grid position; default: auto-flow
- `'Sensor'` (Sensor) — Bind to sensor; default: empty

**Usage:**
```matlab
temp_widget = engine.addWidget('fastsense', 'Sensor', temp_sensor, ...
    'Title', 'Reactor Temp', 'Position', [1, 1, 12, 3]);
```

---

### setWidgetPosition (method)

Move or resize an existing widget.

**Signature:**
```matlab
setWidgetPosition(engine, widgetIdx, newPosition)
```

**Parameters:**
- `widgetIdx` (int) — Widget index (1-based)
- `newPosition` ([col, row, width, height]) — New grid position

**Returns:** None

**Usage:**
```matlab
engine.setWidgetPosition(1, [1, 1, 24, 4]);  % Move to top, full width
```

---

### removeWidget (method)

Delete a widget from the dashboard.

**Signature:**
```matlab
removeWidget(engine, widgetIdx)
```

**Parameters:**
- `widgetIdx` (int) — Widget index

**Returns:** None

**Usage:**
```matlab
engine.removeWidget(1);  % Remove first widget
```

---

### render (method)

Create figure and render all widgets.

**Signature:**
```matlab
render(engine)
```

**Behavior:**
- Creates figure and layout grid
- Renders all widgets into grid positions
- Installs callbacks for live mode, theme changes, resizing

**Returns:** None

**Usage:**
```matlab
engine.addWidget(...);
engine.addWidget(...);
engine.render();
```

---

### save (method)

Persist dashboard configuration to JSON file.

**Signature:**
```matlab
save(engine, filename)
```

**Parameters:**
- `filename` (char) — Path to .json file

**Returns:** None

**Usage:**
```matlab
engine.save('my_dashboard.json');
```

---

### load (static method)

Load and recreate a dashboard from JSON.

**Signature:**
```matlab
engine = DashboardEngine.load(filename)
```

**Parameters:**
- `filename` (char) — Path to .json file (previously saved via `save()`)

**Returns:** `engine` (DashboardEngine)

**Usage:**
```matlab
engine = DashboardEngine.load('my_dashboard.json');
engine.render();
```

---

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | char | 'Dashboard' | Display name |
| `Theme` | struct | DashboardTheme('default') | Color/style config |
| `Interval` | double | 1.0 | Live update interval (sec) |
| `Widgets` | cell array (read-only) | {} | Widget objects |
| `Figure` | handle (read-only) | [] | Figure handle after render |

---

### FastSense
