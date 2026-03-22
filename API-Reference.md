# FastSense API Reference

## Overview

FastSense is a high-performance MATLAB/Octave library for interactive time-series visualization of 1K–100M data points with dynamic downsampling, threshold detection, and optional SIMD acceleration. The system comprises five integrated libraries:

1. **FastSense** — Core plotting with zoom/pan/downsampling
2. **Dashboard** — Multi-widget grid-based dashboarding
3. **SensorThreshold** — Sensor models with state-dependent thresholds
4. **EventDetection** — Threshold violation detection and analysis
5. **WebBridge** — TCP/HTTP integration with web frontends

---

```mermaid
classDiagram
    class FastSense {
        +addLine(x, y, varargin)
        +addThreshold(value, varargin)
        +addSensor(sensor, varargin)
        +addBand(yLow, yHigh, varargin)
        +addShaded(x, y1, y2, varargin)
        +addFill(x, y, varargin)
        +addMarker(x, y, varargin)
        +render()
        +updateData(lineIdx, x, y)
        +setScale(axis, scaleType)
        +setTheme(theme)
    }
    class FastSenseGrid {
        +tile(row, col)
        +axes(row, col)
        +setTileTheme(row, col, theme)
        +setTileSpan(row, col, rowSpan, colSpan)
        +render()
    }
    class Sensor {
        +addStateChannel(sc)
        +addThresholdRule(condition, value, varargin)
        +resolve()
        +toDisk()
        +toMemory()
    }
    class StateChannel {
        +valueAt(t)
    }
    class ThresholdRule {
        +matchesState(st)
    }
    class DashboardEngine {
        +addWidget(type, varargin)
        +removeWidget(idx)
        +render()
        +startLive()
        +stopLive()
        +save(filename)
    }
    class DashboardWidget {
        +render(parentPanel)
        +refresh()
        +toStruct()
        +fromStruct(s)
    }
    class EventDetector {
        +detect(t, values, threshold, direction, label, sensor)
    }
    class EventConfig {
        +buildDetector()
        +runDetection()
        +addSensor(sensor, t, y)
    }
    class EventViewer {
        +update(events)
    }
    class WebBridge {
        +serve(port)
        +registerAction(name, fn)
        +notifyDataChanged(signalId)
    }

    FastSense --> FastSenseGrid
    DashboardWidget <|-- FastSenseWidget
    DashboardWidget <|-- NumberWidget
    DashboardWidget <|-- GaugeWidget
    DashboardEngine --> DashboardWidget
    Sensor --> StateChannel
    Sensor --> ThresholdRule
    EventDetector --> Event
    EventConfig --> EventDetector
    EventConfig --> Sensor
    EventViewer --> Event
    WebBridge --> DashboardEngine
```

---

## FastSense Module

Ultra-fast time-series plotter with automatic downsampling, threshold visualization, and interactive zoom/pan.

### FastSense Class

#### Constructor

```matlab
fs = FastSense(varargin)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `'Theme'` | char or struct | `'default'` | Theme name or custom struct |
| `'XScale'` | `'linear'` \| `'log'` | `'linear'` | X-axis scaling |
| `'YScale'` | `'linear'` \| `'log'` | `'linear'` | Y-axis scaling |
| `'DeferDraw'` | logical | `false` | Suppress `drawnow()` until `render()` |
| `'DownsampleFactor'` | double | `2.0` | Target downsampling overhead |
| `'DefaultDownsampleMethod'` | `'minmax'` \| `'lttb'` | `'minmax'` | Default algorithm |
| `'StorageMode'` | `'auto'` \| `'memory'` \| `'disk'` | `'auto'` | Data storage backend |
| `'MemoryLimit'` | double | `1e9` | Bytes before auto disk storage |

**Usage:**

```matlab
% Basic plot
fs = FastSense('Theme', 'dark');
fs.addLine(x, y);
fs.render();

% Large dataset with disk storage
fs = FastSense('StorageMode', 'disk');
fs.addLine(x_50M, y_50M);
fs.render();
```

#### Methods

##### addLine

```matlab
fs.addLine(x, y, varargin)
```

Add a data line to the plot.

| Parameter | Type | Description |
|---|---|---|
| `x` | double 1×N | X-axis values (must be monotonically increasing) |
| `y` | double 1×N | Y-axis values |
| `'Color'` | RGB or char | Line color (auto-cycled if omitted) |
| `'DisplayName'` | char | Legend label |
| `'DownsampleMethod'` | `'minmax'` \| `'lttb'` | Override default algorithm |

**Errors:**
- Non-monotonic X values
- Mismatched X/Y lengths
- Invalid color specification

**Example:**

```matlab
fs.addLine(time, temperature, 'Color', 'red', 'DisplayName', 'Sensor 1');
fs.addLine(time, temperature2, 'DownsampleMethod', 'lttb');
```

##### addThreshold

```matlab
fs.addThreshold(value, varargin)  % scalar threshold
fs.addThreshold(thX, thY, varargin)  % time-varying threshold
```

Add a horizontal or time-varying threshold line.

| Parameter | Type | Description |
|---|---|---|
| `value` | double | Threshold Y value (scalar) |
| `thX, thY` | double 1×K | Step-function X/Y knots (time-varying) |
| `'Direction'` | `'upper'` \| `'lower'` | Violation sense (default: `'upper'`) |
| `'Label'` | char | Threshold label for violations |
| `'Color'` | RGB or char | Line color |
| `'LineStyle'` | char | `'-'` \| `'--'` \| `':'` \| `'-.'` |
| `'ShowViolations'` | logical | Render violation markers (default: `true`) |

**Errors:**
- Added after `render()` called
- Non-monotonic time-varying X values

**Example:**

```matlab
fs.addThreshold(100, 'Direction', 'upper', 'Label', 'Warning');
fs.addThreshold(120, 'Direction', 'upper', 'Label', 'Alarm', 'Color', 'red');
% Time-varying threshold based on operating mode
fs.addThreshold(t_mode_change, threshold_values, 'Label', 'Mode-dependent limit');
```

##### addSensor

```matlab
fs.addSensor(sensor, varargin)
```

Add a Sensor object with automatic threshold resolution and violation rendering.

| Parameter | Type | Description |
|---|---|---|
| `sensor` | Sensor | Sensor object with resolved thresholds |
| `'ShowThresholds'` | logical | Render threshold lines (default: `true`) |
| `'ShowViolations'` | logical | Render violation markers (default: `true`) |

**Example:**

```matlab
sensor = Sensor('Key', 'temp', 'X', t, 'Y', T);
sensor.addThresholdRule(struct('mode', 1), 80, 'Direction', 'upper');
sensor.resolve();
fs.addSensor(sensor, 'ShowThresholds', true);
```

##### addBand

```matlab
fs.addBand(yLow, yHigh, varargin)
```

Add a filled Y-axis band (e.g., confidence interval, alarm zone).

| Parameter | Type | Description |
|---|---|---|
| `yLow` | double 1×N | Lower band boundary |
| `yHigh` | double 1×N | Upper band boundary |
| `'Color'` | RGB or char | Fill color |
| `'FaceAlpha'` | double | Opacity 0–1 (default: `0.2`) |
| `'Label'` | char | Legend label |

**Errors:**
- Added after `render()` called
- Mismatched lengths between `yLow` and `yHigh`

**Example:**

```matlab
fs.addBand(T_min, T_max, 'Color', 'yellow', 'FaceAlpha', 0.3, 'Label', '95% CI');
```

##### addShaded / addFill

```matlab
fs.addShaded(x, y1, y2, varargin)
fs.addFill(x, y, varargin)  % convenience: y2 = 0
```

Add filled region between two curves or under a curve.

| Parameter | Type | Description |
|---|---|---|
| `x` | double 1×N | X coordinates |
| `y1, y2` | double 1×N | Y boundaries |
| `'Color'` | RGB or char | Fill color |
| `'FaceAlpha'` | double | Opacity (default: `0.3`) |
| `'Label'` | char | Legend label |

**Example:**

```matlab
fs.addShaded(time, signal - std_dev, signal + std_dev, 'Color', 'blue');
fs.addFill(time, power_output, 'Color', 'green', 'FaceAlpha', 0.5);
```

##### addMarker

```matlab
fs.addMarker(x, y, varargin)
```

Add point markers at specific locations.

| Parameter | Type | Description |
|---|---|---|
| `x` | double 1×M | X coordinates |
| `y` | double 1×M | Y coordinates |
| `'Marker'` | char | Marker style: `'o'` \| `'s'` \| `'^'` \| `'v'` (default: `'o'`) |
| `'Color'` | RGB or char | Marker color |
| `'Size'` | double | Marker size (default: `8`) |
| `'Label'` | char | Legend label |

**Example:**

```matlab
fs.addMarker(anomaly_times, anomaly_values, 'Marker', 's', 'Color', 'red', 'Label', 'Anomalies');
```

##### render

```matlab
fs.render(varargin)
```

Create figure, axes, and render all data with downsampling.

| Parameter | Type | Description |
|---|---|---|
| `'Figure'` | figure handle | Use existing figure (default: new figure) |
| `'Axes'` | axes handle | Use existing axes (default: new axes) |

**Errors:**
- `render()` called twice on same instance

**Example:**

```matlab
fs.render();  % creates new figure
% OR
fig = figure('Name', 'Dashboard');
fs.render('Figure', fig);
```

##### updateData

```matlab
fs.updateData(lineIdx, x, y)
```

Replace data for a specific line in-place (preserves zoom/pan state).

| Parameters | Type | Description |
|---|---|---|
| `lineIdx` | double | Line index (from `addLine` order) |
| `x` | double 1×N | New X values |
| `y` | double 1×N | New Y values |

**Example:**

```matlab
fs.updateData(1, t_new, T_new);  % update first line with new data
fs.updateData(2, [], T_updated);  % update Y only, keep X
```

##### setScale

```matlab
fs.setScale(axis, scaleType)
```

Change axis scaling (linear ↔ log).

| Parameter | Type | Values |
|---|---|---|
| `axis` | char | `'x'` \| `'y'` |
| `scaleType` | char | `'linear'` \| `'log'` |

**Example:**

```matlab
fs.setScale('y', 'log');  % logarithmic Y-axis
```

##### setTheme

```matlab
fs.setTheme(theme)
```

Apply or change theme.

| Parameter | Type | Description |
|---|---|---|
| `theme` | char or struct | Theme name or struct |

**Built-in presets:** `'default'`, `'dark'`, `'light'`, `'industrial'`, `'scientific'`, `'ocean'`

**Example:**

```matlab
fs.setTheme('dark');
fs.setTheme(struct('Background', [0.1 0.1 0.1], 'GridColor', [0.3 0.3 0.3]));
```

### FastSenseGrid Class

Tiled dashboard layout combining multiple FastSense plots or raw MATLAB axes.

#### Constructor

```matlab
grid = FastSenseGrid(rows, cols, varargin)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `rows`, `cols` | double | — | Grid dimensions |
| `'Theme'` | char or struct | `'default'` | Dashboard theme |
| `'Spacing'` | double | `0.02` | Gap between tiles (normalized) |
| `'ShowMetadata'` | logical | `false` | Display metadata on tiles |

#### Methods

##### tile

```matlab
fs = grid.tile(row, col)
```

Get or create a FastSense instance at grid position.

**Returns:** FastSense object (lazy-created)

**Example:**

```matlab
grid = FastSenseGrid(2, 2, 'Theme', 'dark');
fs_top_left = grid.tile(1, 1);
fs_top_left.addLine(x1, y1);
fs_bottom_right = grid.tile(2, 2);
fs_bottom_right.addLine(x2, y2);
grid.render();
```

##### axes

```matlab
ax = grid.axes(row, col)
```

Get raw MATLAB axes for custom plotting.

**Returns:** axes handle

**Example:**

```matlab
ax = grid.axes(1, 2);
bar(ax, categories, values);
```

##### setTileTheme

```matlab
grid.setTileTheme(row, col, theme)
```

Override global theme for a specific tile.

**Example:**

```matlab
grid.setTileTheme(1, 1, 'light');  % light theme for top-left
```

##### render

```matlab
grid.render()
```

Render all tiles into a single figure.

---

## SensorThreshold Module

Time-series sensor models with state-dependent threshold rules.

### Sensor Class

Bundles time-series data with discrete states and threshold rules for condition-based alerting.

#### Constructor

```matlab
s = Sensor(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'Key'` | char | Unique identifier |
| `'Name'` | char | Display name |
| `'Units'` | char | Y-axis units (default: `''`) |
| `'X'` | double 1×N | Time vector |
| `'Y'` | double 1×N | Data values |
| `'ID'` | double | Numeric ID |
| `'Source'` | char | Data source info |

**Example:**

```matlab
s = Sensor('Key', 'temp_01', 'Name', 'Reactor Temp', 'Units', '°C', ...
           'X', time_array, 'Y', temperature_array);
```

#### Methods

##### addStateChannel

```matlab
s.addStateChannel(stateChannel)
```

Attach a discrete state signal for conditioning thresholds.

| Parameter | Type | Description |
|---|---|---|
| `stateChannel` | StateChannel | State variable (e.g., machine mode) |

**Example:**

```matlab
% Create state channel: machine mode (1=idle, 2=running, 3=fault)
sc = StateChannel('X', t_transitions, 'Y', [1 2 1], 'KeyName', 'mode');
s.addStateChannel(sc);
```

##### addThresholdRule

```matlab
s.addThresholdRule(condition, value, varargin)
```

Define a conditional threshold rule.

| Parameter | Type | Description |
|---|---|---|
| `condition` | struct | State match conditions (e.g., `struct('mode', 1)`) |
| `value` | double | Threshold value |
| `'Direction'` | `'upper'` \| `'lower'` | Violation sense |
| `'Label'` | char | Threshold name |
| `'Color'` | RGB | Display color |
| `'LineStyle'` | char | `'-'` \| `'--'` \| `':'` |

**Example:**

```matlab
% Different thresholds for idle vs running
s.addThresholdRule(struct('mode', 1), 30, 'Direction', 'upper', 'Label', 'Idle High');
s.addThresholdRule(struct('mode', 2), 80, 'Direction', 'upper', 'Label', 'Running High');
s.addThresholdRule(struct('mode', 2), 20, 'Direction', 'lower', 'Label', 'Running Low');
```

##### resolve

```matlab
resolved = s.resolve()
```

Precompute all threshold lines and violations based on current state channels.

**Returns:** struct with fields:
- `Thresholds` — array of threshold structs (X, Y, Label, Direction, Color, LineStyle)
- `Violations` — array of violation structs (X, Y, Label, Direction, RuleIdx)

**Example:**

```matlab
s.resolve();
% Now thresholds and violations are cached for fast plotting
% Add to FastSense with automatic rendering
fs.addSensor(s);
```

##### toDisk

```matlab
s.toDisk(varargin)
```

Move sensor data to disk-backed SQLite storage (for large datasets).

| Parameter | Type | Description |
|---|---|---|
| `'MemoryLimit'` | double | Switch threshold (bytes, default: 1GB) |

**Example:**

```matlab
s.toDisk();  % auto if X/Y exceed 1GB
```

##### isOnDisk

```matlab
onDisk = s.isOnDisk()
```

Check if data is disk-backed.

---

### StateChannel Class

Represents a discrete or continuous state variable with piecewise-constant values.

#### Constructor

```matlab
sc = StateChannel('X', t, 'Y', values, varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'X'` | double 1×M | Transition timestamps |
| `'Y'` | double or cell 1×M | State values (numeric or strings) |
| `'KeyName'` | char | State variable name (e.g., `'mode'`) |

**Example:**

```matlab
% Numeric state
sc = StateChannel('X', [0, 100, 500], 'Y', [1, 2, 1], 'KeyName', 'mode');

% Categorical state
sc = StateChannel('X', [0, 200, 600], 'Y', {'idle', 'running', 'fault'}, ...
                  'KeyName', 'status');
```

#### Methods

##### valueAt

```matlab
val = sc.valueAt(t)  % single value
vals = sc.valueAt(t_array)  % vectorized
```

Look up state value at time(s) using forward-fill interpolation.

| Parameter | Type | Description |
|---|---|---|
| `t` | double | Time(s) to query |

**Returns:** Scalar or array of state values at requested times

**Example:**

```matlab
mode_at_100s = sc.valueAt(100);  % e.g., 2
modes_over_time = sc.valueAt([50, 150, 250]);  % e.g., [1 2 2]
```

### ThresholdRule Class

Pairs a state condition with a threshold value and violation direction.

#### Constructor

```matlab
rule = ThresholdRule(condition, value, varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `condition` | struct | State field matches (empty = always active) |
| `value` | double | Threshold Y value |
| `'Direction'` | `'upper'` \| `'lower'` | Violation sense (default: `'upper'`) |
| `'Label'` | char | Display label (default: `''`) |
| `'Color'` | RGB | Threshold line color |
| `'LineStyle'` | char | Line style (default: `'-'`) |

#### Methods

##### matchesState

```matlab
matches = rule.matchesState(stateStruct)
```

Check if a state struct satisfies the rule's condition.

**Example:**

```matlab
rule = ThresholdRule(struct('mode', 2, 'phase', 1), 50);
matches = rule.matchesState(struct('mode', 2, 'phase', 1));  % true
matches = rule.matchesState(struct('mode', 1, 'phase', 1));  % false
```

---

## Dashboard Module

Widget-based dashboard orchestration system.

### DashboardEngine Class

Top-level orchestrator for multi-widget dashboards.

#### Constructor

```matlab
db = DashboardEngine(varargin)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `'Name'` | char | `'Dashboard'` | Window title |
| `'Theme'` | char or struct | `'dark'` | Global theme |
| `'LiveInterval'` | double | `1` | Update interval (seconds) |

**Example:**

```matlab
db = DashboardEngine('Name', 'Industrial Monitor', 'Theme', 'industrial');
```

#### Methods

##### addWidget

```matlab
w = db.addWidget(type, varargin)
```

Add a widget to the dashboard.

| Parameter | Type | Values | Description |
|---|---|---|---|
| `type` | char | `'fastsense'` \| `'number'` \| `'gauge'` \| `'status'` \| `'table'` \| `'text'` \| `'rawaxes'` \| `'timeline'` | Widget type |
| `'Title'` | char | — | Display title |
| `'Position'` | 1×4 double | — | `[col, row, width, height]` in 24-column grid |
| `'Sensor'` | Sensor | — | Primary data binding (for most widget types) |
| `'Theme'` | struct | — | Per-widget theme override |

**Returns:** Widget object

**Example:**

```matlab
% FastSense plot
w1 = db.addWidget('fastsense', 'Title', 'Temperature', 'Position', [1 1 12 3], ...
                  'Sensor', temp_sensor);

% Big number
w2 = db.addWidget('number', 'Title', 'Current', 'Position', [13 1 6 1], ...
                  'Sensor', current_sensor);

% Status indicator
w3 = db.addWidget('status', 'Title', 'Pump Status', 'Position', [19 1 6 1], ...
                  'Sensor', pump_sensor);

db.render();
```

##### removeWidget

```matlab
db.removeWidget(idx)
```

Remove widget by index.

##### render

```matlab
db.render()
```

Create figure and render all widgets into the grid layout.

##### startLive

```matlab
db.startLive(varargin)
```

Start live update timer.

| Parameter | Type | Description |
|---|---|---|
| `'Interval'` | double | Update interval (override constructor default) |

##### stopLive

```matlab
db.stopLive()
```

Stop live update timer.

##### save

```matlab
db.save(filename)
```

Save dashboard configuration to JSON file.

##### load

```matlab
db = db.load(filename)
```

Load dashboard from JSON.

---

### DashboardWidget (Abstract Base Class)

Base class for all widget types.

#### Properties

| Property | Type | Description |
|---|---|---|
| `Title` | char | Display title |
| `Position` | 1×4 double | `[col, row, width, height]` |
| `Sensor` | Sensor | Primary data binding |
| `Theme` | struct | Widget-level theme overrides |
| `TimeRange` | 1×2 double | `[tStart, tEnd]` for global time sync |
| `Description` | char | Optional tooltip text |

#### Methods

##### render

```matlab
render(parentPanel)
```

Create graphics inside parent panel.

##### refresh

```matlab
refresh()
```

Update display with latest data.

##### toStruct

```matlab
s = toStruct()
```

Serialize widget to struct for JSON export.

##### fromStruct

```matlab
[w, resolver] = fromStruct(s)
```

Deserialize widget from struct.

---

### FastSenseWidget

Time-series plot widget wrapping FastSense.

#### Constructor

```matlab
w = FastSenseWidget(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'Sensor'` | Sensor | Primary data (auto-thresholds) |
| `'Title'` | char | Widget title |
| `'Position'` | 1×4 double | Grid position |

**Example:**

```matlab
w = FastSenseWidget('Sensor', temp_sensor, 'Title', 'Reactor Temp', ...
                    'Position', [1 1 12 3]);
```

---

### NumberWidget

Display a single numeric value with trend indicator.

#### Constructor

```matlab
w = NumberWidget(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'Sensor'` | Sensor | Data source (Y value = latest point) |
| `'Title'` | char | Widget title |
| `'Position'` | 1×4 double | Grid position |

**Example:**

```matlab
w = NumberWidget('Sensor', pressure_sensor, 'Title', 'Pressure', ...
                 'Position', [13 1 6 1]);
```

---

### GaugeWidget

Circular gauge with value and range.

#### Constructor

```matlab
w = GaugeWidget(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'Sensor'` | Sensor | Data source (Y value = latest) |
| `'Style'` | `'arc'` \| `'donut'` \| `'bar'` \| `'thermometer'` | Gauge style |
| `'Range'` | 1×2 double | `[min, max]` (auto-derived if omitted) |
| `'Title'` | char | Widget title |
| `'Position'` | 1×4 double | Grid position |

**Example:**

```matlab
w = GaugeWidget('Sensor', flow_sensor, 'Style', 'donut', ...
                'Range', [0, 100], 'Title', 'Flow Rate', ...
                'Position', [13 3 6 2]);
```

---

### StatusWidget

Colored indicator (OK / Warning / Alarm).

#### Constructor

```matlab
w = StatusWidget(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'Sensor'` | Sensor | Data source (status = worst violated threshold) |
| `'Title'` | char | Widget title |
| `'Position'` | 1×4 double | Grid position |

**Example:**

```matlab
w = StatusWidget('Sensor', pump_sensor, 'Title', 'Pump Health', ...
                 'Position', [19 1 6 1]);
```

---

### TableWidget

Tabular data display.

#### Constructor

```matlab
w = TableWidget(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'Data'` | cell array or table | Display data |
| `'ColumnNames'` | cell of char | Column headers |
| `'Title'` | char | Widget title |
| `'Position'` | 1×4 double | Grid position |

**Example:**

```matlab
data = {'Motor 1', 'OK'; 'Motor 2', 'Warning'; 'Motor 3', 'Alarm'};
w = TableWidget('Data', data, 'ColumnNames', {'Name', 'Status'}, ...
                'Title', 'Fleet Status', 'Position', [1 4 12 2]);
```

---

### TextWidget

Static text label or section header.

#### Constructor

```matlab
w = TextWidget(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'Content'` | char | Text to display |
| `'Title'` | char | Optional title |
| `'Position'` | 1×4 double | Grid position |

---

### RawAxesWidget

Custom MATLAB axes plot via callback.

#### Constructor

```matlab
w = RawAxesWidget(varargin)
```

| Parameter | Type | Description |
|---|---|---|
| `'PlotFcn'` | function_handle | Called with axes handle: `@(ax) plot(ax, ...)` |
| `'Title'` | char | Widget title |
| `'Position'` | 1×4 double | Grid position |

**Example:**

```matlab
w = RawAxesWidget('PlotFcn', @(ax) bar(ax, [1 2 3], [10 20 15]), ...
                  'Title', 'Production by Shift', 'Position', [13 4 12 2]);
```

---

## EventDetection Module

Real-time and historical threshold violation monitoring.

### EventDetector Class

Identifies threshold violations and groups them into discrete events.

#### Constructor

```matlab
ed = EventDetector(varargin)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `'MinDuration'` | double | `0` | Minimum event duration (seconds) |
| `'OnEventStart'` | function_handle | `[]` | Callback: `@(event)` |
| `'MaxCallsPerEvent'` | double | `1` | Max callback fires per event |

#### Methods

##### detect

```matlab
events = ed.detect(t, values, threshold, direction, label, sensorName)
```

Detect events from time-series data.

| Parameter | Type | Description |
|---|---|---|
| `t` | double 1×N | Time vector |
| `values` | double 1×N | Data values |
| `threshold` | double | Threshold value |
| `direction` | `'upper'` \| `'lower'` | Violation sense |
| `label` | char | Threshold label |
| `sensorName` | char | Sensor name (for event metadata) |

**Returns:** Event array (empty if no events)

**Example:**

```matlab
ed = EventDetector('MinDuration', 2, ...
                   'OnEventStart', @(e) fprintf('[EVENT] %s exceeds %.1f\n', e.ThresholdLabel, e.ThresholdValue));
events = ed.detect(time, temperature, 100, 'upper', 'Critical Temp', 'Reactor');
```

---

### Event Class (Value Class
