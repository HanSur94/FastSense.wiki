# FastSense API Reference

FastSense is a pure-MATLAB high-performance time-series plotting and sensor monitoring platform with optional C/SIMD acceleration. This API reference documents all public classes, functions, and methods across five integrated libraries.

```mermaid
graph TB
    A["FastSense<br/>Core Plotting"] -->|renders| B["Dashboard<br/>Widgets & Layouts"]
    A -->|monitors| C["SensorThreshold<br/>Tag-Based Domain Model"]
    C -->|detects| D["EventDetection<br/>Event Pipeline"]
    B -->|exposes via| E["WebBridge<br/>REST/WebSocket API"]
    style A fill:#fff9c4
    style B fill:#f0f4c3
    style C fill:#e1bee7
    style D fill:#ffccbc
    style E fill:#b3e5fc
```

---

## Library 1: FastSense (Core Plotting)

### FastSense Class

High-performance time-series plotting engine with dynamic downsampling, multi-resolution caching, and interactive zoom/pan.

#### Constructor

```matlab
fp = FastSense(varargin)
```

**Parameters:**
- `'Theme'` (char|struct) — Theme preset name ('default', 'dark', 'light', 'industrial', 'scientific', 'ocean') or custom struct
- `'DownsampleMethod'` (char) — 'minmax' or 'lttb' (default: 'minmax')
- `'StorageMode'` (char) — 'auto', 'memory', or 'disk' (default: 'auto')
- `'MemoryLimit'` (double) — Threshold in MB for auto disk-offload (default: 512)
- `'Title'` (char) — Figure title
- `'Parent'` (axes) — Parent axes (default: creates new figure)

**Returns:** `FastSense` handle with initialized properties but no graphics created until `render()`.

**Example:**
```matlab
fp = FastSense('Theme', 'dark', 'DownsampleMethod', 'lttb', 'StorageMode', 'disk', 'MemoryLimit', 256);
```

#### Data Methods

**`addLine(X, Y, varargin)`**

Add a time-series line to the plot.

**Parameters:**
- `X` (1×N or N×1 numeric) — Timestamps or indices (must be monotonically increasing)
- `Y` (1×N or M×N numeric) — Signal values (row vector or matrix with N columns)
- `'Color'` (1×3 numeric) — RGB color, defaults to auto-cycled palette
- `'DisplayName'` (char) — Legend label
- `'DownsampleMethod'` (char) — Override per-line downsampling
- `'LineWidth'` (double) — Line width in points
- `'LineStyle'` (char) — '-', '--', ':', '-.' (default: '-')

**Returns:** Line handle (opaque, used for `updateData`)

**Example:**
```matlab
x = linspace(0, 2*pi, 1e6);
y = sin(x) + 0.1*randn(size(x));
h = fp.addLine(x, y, 'DisplayName', 'Signal', 'Color', [0 0.5 1]);
```

**`addThreshold(value, varargin)`** or **`addThreshold(X, Y, varargin)`**

Add a scalar or time-varying threshold line.

**Parameters:**
- `value` (scalar) — Constant threshold height
- `X`, `Y` (1×K arrays) — Time-varying threshold knots (step-function interpolation)
- `'Direction'` (char) — 'upper' (default, y > threshold) or 'lower' (y < threshold)
- `'ShowViolations'` (logical) — Display violation markers (default: true)
- `'Color'` (1×3 numeric) — Line color
- `'LineStyle'` (char) — Line appearance
- `'Label'` (char) — Threshold name for legend/tooltips
- `'Criticality'` (char) — 'low', 'medium', 'high', 'safety' (affects styling)

**Returns:** Threshold handle (opaque).

**Example:**
```matlab
fp.addThreshold(0.8, 'Direction', 'upper', 'Label', 'High Alarm', 'ShowViolations', true);
fp.addThreshold([0 50 100], [0.5 0.8 1.0], 'Direction', 'upper', 'Label', 'Ramp Target');
```

**`addBand(yLower, yUpper, varargin)`**

Add a shaded region between two Y values.

**Parameters:**
- `yLower` (scalar) — Lower bound
- `yUpper` (scalar) — Upper bound
- `'FaceColor'` (1×3 numeric) — Fill color (default: from theme)
- `'FaceAlpha'` (0–1) — Transparency (default: 0.15)
- `'DisplayName'` (char) — Legend label

**Returns:** Patch handle (opaque).

**Example:**
```matlab
fp.addBand(0.5, 1.0, 'FaceColor', [0.2 0.8 0.2], 'FaceAlpha', 0.2, 'DisplayName', 'Safe Zone');
```

**`addShaded(X, Y1, Y2, varargin)`** or **`addFill(X, Y, varargin)`**

Add a confidence envelope (between two curves) or area fill (curve to baseline).

**Parameters:**
- `X`, `Y1`, `Y2` (arrays) — X coordinates and upper/lower Y
- `'FaceColor'` (1×3 numeric) — Fill color
- `'FaceAlpha'` (0–1) — Transparency

**Returns:** Patch handle (opaque).

**Example:**
```matlab
mu = sin(x);
sigma = 0.1 * ones(size(x));
fp.addShaded(x, mu - sigma, mu + sigma, 'FaceColor', [0.5 0.5 1], 'FaceAlpha', 0.2);
```

**`addMarker(X, Y, varargin)`**

Add point markers at specific coordinates.

**Parameters:**
- `X`, `Y` (arrays) — Coordinates to mark
- `'Color'` (1×3 numeric) — Marker color
- `'Marker'` (char) — 'o', 's', '^', 'v', 'd' (default: 'o')
- `'Size'` (double) — Marker size in points
- `'Labels'` (cellstr) — Optional text labels on each marker

**Returns:** Marker handle (opaque).

**Example:**
```matlab
peaks_idx = [100, 500, 1000];
fp.addMarker(x(peaks_idx), y(peaks_idx), 'Color', [1 0 0], 'Marker', 'o', 'Size', 8, ...
    'Labels', {'Peak 1', 'Peak 2', 'Peak 3'});
```

**`addTag(tag, varargin)`**

Add a Tag-based sensor or derived signal (v2.0 API).

**Parameters:**
- `tag` (Tag subclass) — SensorTag, StateTag, MonitorTag, or CompositeTag
- Additional theme/display overrides via name-value pairs

**Returns:** Line handle (opaque, same as `addLine`).

**Raises:** `FastSense:invalidTag` if tag is not a Tag subclass.

**Example:**
```matlab
st = SensorTag('pressure', 'X', x, 'Y', y, 'Units', 'psi');
mt = MonitorTag('pressure_hi', st, @(x,y) y > 70);
fp.addTag(st, 'DisplayName', 'Raw Pressure');
fp.addTag(mt, 'DisplayName', 'High Pressure Alarm');
```

#### Rendering & Updates

**`render()`**

Create or refresh figure/axes graphics. Must be called before zoom/pan interactions.

**Returns:** Figure handle.

**Raises:** `FastSense:alreadyRendered` if called twice without `clear()`.

**Example:**
```matlab
fp.render();
```

**`updateData(lineHandle, X, Y)`**

Incrementally update a line's data in-place (for live refresh without full rerender).

**Parameters:**
- `lineHandle` (opaque handle) — Returned from `addLine()`
- `X`, `Y` (arrays) — New data

**Raises:** `FastSense:notRendered` if `render()` not yet called.

**Example:**
```matlab
for i = 1:100
    newX = linspace(0, 100, 1000 + i*100);
    newY = sin(newX);
    fp.updateData(h, newX, newY);
    drawnow;
end
```

**`refresh()`**

Re-downsample and re-render all lines (use after zoom/pan to update visible data).

**Example:**
```matlab
fp.refresh();
```

**`clear()`**

Close figure and release all graphics (reset to post-construction state).

**Example:**
```matlab
fp.clear();
fp = FastSense('Theme', 'dark');  % Reuse object
```

#### Properties

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `Title` | char | '' | Figure title |
| `Theme` | struct | FastSenseTheme() | Current theme colors/fonts |
| `DownsampleMethod` | char | 'minmax' | Per-line downsampling algorithm |
| `StorageMode` | char | 'auto' | 'memory', 'disk', or 'auto' |
| `MemoryLimit` | double | 512 | MB threshold for disk offload |
| `XLim` | [xMin xMax] | auto | Current axis bounds |
| `YLim` | [yMin yMax] | auto | Current Y-axis bounds |
| `XType` | char | 'numeric' | 'numeric' or 'datenum' for tick labels |
| `XScale` | char | 'linear' | 'linear' or 'log' |
| `YScale` | char | 'linear' | 'linear' or 'log' |
| `ShowGrid` | logical | true | Display gridlines |
| `ShowLegend` | logical | true | Display legend |
| `ViolationsVisible` | logical | true | Show/hide all violation markers |
| `Lines` | cell array | {} | Array of added line handles (read-only) |
| `Thresholds` | cell array | {} | Array of threshold handles (read-only) |

#### Setters & Callbacks

**`setScale(axis, method)`**

Set axis scaling (linear or logarithmic).

**Parameters:**
- `axis` (char) — 'x' or 'y'
- `method` (char) — 'linear' or 'log'

**Example:**
```matlab
fp.setScale('y', 'log');
```

**`setViewMode(mode)`**

Set zoom/pan behavior mode.

**Parameters:**
- `mode` (char) — 'zoom', 'pan', 'follow' (auto-scroll on live update), 'reset'

**Example:**
```matlab
fp.setViewMode('follow');  % Auto-follow new data in live mode
```

**`setViolationsVisible(visible)`**

Toggle visibility of all violation markers.

**Parameters:**
- `visible` (logical) — true to show, false to hide

**Example:**
```matlab
fp.setViolationsVisible(false);
```

---

### FastSenseGrid Class

Responsive grid layout for multiple FastSense plots (or raw MATLAB axes).

#### Constructor

```matlab
grid = FastSenseGrid(nRows, nCols, varargin)
```

**Parameters:**
- `nRows`, `nCols` (positive integers) — Grid dimensions
- `'Theme'` (struct) — Theme for all tiles (overridable per tile)
- `'Parent'` (figure) — Parent figure (default: creates new)
- `'TileGap'` (double) — Spacing between tiles, normalized (default: 0.02)
- `'TileMargin'` (double) — Outer margin, normalized (default: 0.05)

**Returns:** `FastSenseGrid` handle.

**Example:**
```matlab
grid = FastSenseGrid(2, 3, 'Theme', 'dark', 'TileGap', 0.03);
```

#### Methods

**`tile(index)`**

Access or create a FastSense instance at grid position.

**Parameters:**
- `index` (1–nRows*nCols) — Linear tile index

**Returns:** FastSense handle. Lazy-created on first access.

**Example:**
```matlab
fp1 = grid.tile(1);
fp1.addLine(x, sin(x), 'DisplayName', 'Sin');
fp2 = grid.tile(2);
fp2.addLine(x, cos(x), 'DisplayName', 'Cos');
```

**`axes(index)`**

Create or access a raw MATLAB axes at grid position (for custom plotting).

**Parameters:**
- `index` (1–nRows*nCols) — Linear tile index

**Returns:** Raw axes handle (created via `axes()`). Mutually exclusive with `tile()` at same index.

**Example:**
```matlab
ax = grid.axes(3);
bar(ax, 1:10, randn(1, 10));
title(ax, 'Custom Bar Chart');
```

**`setTileTitle(index, title)`**

Set title for a tile.

**Parameters:**
- `index` (integer) — Tile index
- `title` (char) — Title string

**Example:**
```matlab
grid.setTileTitle(1, 'Pressure Monitor');
```

**`setTileSpan(index, rowSpan, colSpan)`**

Make a tile span multiple rows/columns.

**Parameters:**
- `index` (integer) — Tile index
- `rowSpan`, `colSpan` (positive integers) — Span dimensions

**Example:**
```matlab
grid.setTileSpan(1, 2, 2);  % Tile 1 spans 2×2
```

**`setTileTheme(index, theme)`**

Override theme for a single tile.

**Parameters:**
- `index` (integer) — Tile index
- `theme` (struct) — Custom theme

**Example:**
```matlab
customTheme = FastSenseTheme('dark');
customTheme.GridColor = [0.5 0 0];  % Red grid for tile 2
grid.setTileTheme(2, customTheme);
```

**`renderAll()`**

Render all tiles with progress display.

**Example:**
```matlab
grid.renderAll();
```

**`startLive(pollInterval)`** / **`stopLive()`**

Enable live data polling from `.mat` files.

**Parameters:**
- `pollInterval` (double, seconds) — Poll interval (default: 5)

**Example:**
```matlab
grid.startLive(3);  % Poll every 3 seconds
% ... external process writes data ...
grid.stopLive();
```

**`reapplyTheme(newTheme)`**

Update theme for all tiles (inherited or overridden).

**Parameters:**
- `newTheme` (char|struct) — Theme name or struct

**Example:**
```matlab
grid.reapplyTheme('light');
```

---

### FastSenseToolbar Class

Interactive toolbar for FastSense figures and grids.

#### Constructor

```matlab
tb = FastSenseToolbar(fastSenseOrGrid)
```

**Parameters:**
- `fastSenseOrGrid` (FastSense or FastSenseGrid) — Target

**Returns:** Toolbar handle with 11 buttons (cursor, crosshair, grid, legend, autoscale Y, export PNG, export CSV, export MAT, live mode, violations toggle, info).

**Example:**
```matlab
fp = FastSense('Theme', 'dark');
fp.addLine(x, y);
fp.render();
tb = FastSenseToolbar(fp);
```

#### Methods

**`toggleGrid()`** / **`toggleLegend()`**

Toggle grid and legend visibility.

**`autoscaleY()`**

Auto-scale Y-axis to current visible data range.

**`setCrosshair(enabled)`** / **`setCursor(enabled)`**

Enable interactive crosshair or data cursor mode.

**Parameters:**
- `enabled` (logical) — true/false

---

### FastSenseTheme Function

Retrieve or customize a theme struct.

**Signature:**
```matlab
theme = FastSenseTheme(presetName, varargin)
```

**Parameters:**
- `presetName` (char) — 'default', 'dark', 'light', 'industrial', 'scientific', 'ocean'
- Name-value overrides for any theme field

**Returns:** Theme struct with all required fields (colors, fonts, line widths, grid style, violation markers).

**Example:**
```matlab
theme = FastSenseTheme('dark');
theme.GridColor = [0.3 0.3 0.3];
fp = FastSense('Theme', theme);
```

---

### Utility Functions

**`binary_search(X, values, mode)`**

Efficient binary search on sorted arrays.

**Parameters:**
- `X` (sorted 1×N numeric) — Search domain
- `values` (1×M numeric) — Query values
- `mode` (char) — 'left' (lower-bound, first index ≥ value) or 'right' (upper-bound, last index ≤ value)

**Returns:** 1×M indices (1-based, clamped to [1, N]).

**Example:**
```matlab
x = 1:1000;
idx = binary_search(x, [50.5, 500.5], 'left');  % [51, 501]
```

---

## Library 2: SensorThreshold (Tag-Based Domain Model)

### Tag Abstract Base Class

Foundation for the unified domain model. All concrete sensor and derived signal classes inherit from `Tag`.

#### Constructor

```matlab
tag = Tag(key, varargin)
```

**Parameters:**
- `key` (char, required) — Unique identifier
- `'Name'` (char) — Display name (defaults to key)
- `'Units'` (char) — Physical units (default: '')
- `'Description'` (char) — Documentation string
- `'Labels'` (cellstr) — Tags for filtering/grouping
- `'Metadata'` (struct) — Open-ended metadata dict
- `'Criticality'` (char) — 'low', 'medium', 'high', 'safety' (default: 'medium')
- `'SourceRef'` (char) — External reference (e.g., historian ID)

**Raises:** `Tag:invalidKey` if key is empty; `Tag:invalidCriticality` if not in enum.

**Example:**
```matlab
tag = Tag('sensor_01', 'Name', 'Main Pump', 'Units', 'psi', 'Criticality', 'high');
```

#### Abstract Methods (throw-from-base pattern)

All subclasses must override these:

**`[X, Y] = getXY(tag)`**

Return time-series data (X = timestamps, Y = values, aligned to common grid).

**Returns:** 1×N and M×N arrays (M ≥ 1 for multivariate).

**`value = valueAt(tag, t)`**

Query value at specific time(s) using zero-order-hold (step function) semantics.

**Parameters:**
- `t` (scalar or array) — Query time(s)

**Returns:** Scalar or array of interpolated values.

**`[tMin, tMax] = getTimeRange(tag)`**

Query time extent of data.

**Returns:** Scalar start and end times.

**`kind = getKind(tag)`**

Return subclass kind identifier (used for polymorphic dispatch).

**Returns:** Char ('sensor', 'state', 'monitor', 'composite', etc.).

**`s = toStruct(tag)`**

Serialize to struct (for JSON, dashboards, persistence).

**Returns:** Struct with 'type', 'key', and subclass-specific fields.

**`tag = Tag.fromStruct(s)`**

Deserialize from struct (static method, called by TagRegistry Pass 1).

**Parameters:**
- `s` (struct) — Serialized state

**Returns:** New Tag instance (possibly with placeholder values, resolved in Pass 2).

#### Properties

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `Key` | char | — | Unique identifier (required) |
| `Name` | char | Key | Display name |
| `Units` | char | '' | Physical units |
| `Description` | char | '' | Documentation |
| `Labels` | cellstr | {} | Filter/grouping tags |
| `Metadata` | struct | struct() | Open metadata dict |
| `Criticality` | char | 'medium' | Importance level |
| `SourceRef` | char | '' | External reference |

#### Methods

**`addManualEvent(startTime, endTime, eventCategory, varargin)`**

Create a manual annotation event (v2.0 only, requires EventStore property).

**Parameters:**
- `startTime`, `endTime` (datenum) — Event time window
- `eventCategory` (char) — User-defined category name
- Name-value options for extra metadata

**Returns:** Event handle.

**Raises:** `Tag:noEventStore` if EventStore property not set.

**Example:**
```matlab
tag = SensorTag('temp', ...);
tag.EventStore = EventStore('/path/to/events.mat');
ev = tag.addManualEvent(datenum('2026-04-16 10:00:00'), datenum('2026-04-16 10:05:00'), 'operator_note');
```

**`eventsAttached = eventsAttached(tag)`**

Query events bound to this tag via EventBinding.

**Returns:** Cell array of Event handles.

**Example:**
```matlab
events = tag.eventsAttached();
fprintf('Tag has %d attached events\n', numel(events));
```

---

### SensorTag Class

Composition wrapper for time-series sensor data (replaces legacy Sensor class).

#### Constructor

```matlab
tag = SensorTag(key, varargin)
```

**Parameters:**
- `key` (char) — Unique identifier
- `'X'` (array) — Timestamps (optional at construction, can be set via `updateData()`)
- `'Y'` (array) — Signal values
- Tag base class parameters (`'Name'`, `'Units'`, etc.)
- `'DataStore'` (FastSenseDataStore) — Optional disk storage handle
- `'ID'` (char) — External sensor ID
- `'Source'` (char) — Data source name

**Returns:** SensorTag handle.

**Example:**
```matlab
st = SensorTag('pressure', ...
    'X', linspace(0, 100, 1e6), ...
    'Y', randn(1, 1e6) * 10 + 50, ...
    'Units', 'psi', ...
    'DataStore', datastore_handle);
```

#### Methods

**`[X, Y] = getXY(tag)`**

Return current time-series data.

**`updateData(tag, X, Y)`**

Update data in-place (triggers listener invalidation for dependent MonitorTag/CompositeTag).

**`tag.toDisk(fpdbPath)`** / **`tag.toMemory()`**

Switch storage mode between SQLite and RAM.

**`isOnDisk = isOnDisk(tag)`**

Check current storage mode.

---

### StateTag Class

Discrete (categorical or numeric) state signal with zero-order-hold semantics.

#### Constructor

```matlab
tag = StateTag(key, varargin)
```

**Parameters:**
- `key` (char) — Unique identifier
- `'X'` (array) — State change times (required)
- `'Y'` (numeric or cellstr) — State values (numeric code or category names)
- Tag base class parameters

**Returns:** StateTag handle.

**Example:**
```matlab
% Numeric state (machine mode: 0=idle, 1=heating, 2=cooling)
st = StateTag('machine_mode', ...
    'X', [0, 10, 20, 50, 100], ...
    'Y', [0, 1, 2, 1, 0], ...
    'Units', 'mode_id');

% Categorical state (recipe phase names)
st = StateTag('recipe_phase', ...
    'X', [0, 15, 30, 45], ...
    'Y', {'setup', 'deposition', 'etch', 'cleanup'}, ...
    'Units', 'phase_name');
```

#### Methods

**`value = valueAt(tag, t)`**

Return state value at time(s) using zero-order-hold (last-value-carry-forward).

**Returns:** Numeric array or cellstr depending on Y type.

**Example:**
```matlab
mode_at_t30 = st.valueAt(30);  % Returns 2 (cooling)
```

---

### MonitorTag Class

Lazy-evaluated derived signal: binary 0/1 alarm output from a parent sensor and condition function.

#### Constructor

```matlab
tag = MonitorTag(key, parentTag, conditionFn, varargin)
```

**Parameters:**
- `key` (char) — Unique identifier
- `parentTag` (SensorTag or StateTag) — Data source
- `conditionFn` (function_handle) — @(X, Y) logical mask (true = alarm)
- `'AlarmOffConditionFn'` (function_handle) — Hysteresis off-condition (default: ~conditionFn)
- `'MinDuration'` (double, seconds) — Debounce (ignore alarms shorter than this)
- `'EventStore'` (EventStore) — Optional auto-emit events on 0→1 transitions
- Tag base class parameters
- `'Name'` defaults to key; other Tag fields inherited from parent if unspecified

**Returns:** MonitorTag handle.

**Raises:** `MonitorTag:invalidParent` if parent not a Tag; `MonitorTag:invalidCondition` if conditionFn not callable.

**Example:**
```matlab
st = SensorTag('pressure', 'X', x, 'Y', y, 'Units', 'psi');

% Simple upper-limit alarm
mt_high = MonitorTag('pressure_hi', st, @(x,y) y > 70, ...
    'MinDuration', 5, ...
    'AlarmOffConditionFn', @(x,y) y < 65);  % Hysteresis

% Bind to event store for auto-emit
es = EventStore('/path/to/events.mat');
mt_high.EventStore = es;
```

#### Methods

**`[X, Y] = getXY(tag)`**

Compute and cache binary alarm signal (lazy-memoized).

**Returns:** X (timestamps aligned to parent), Y (0/1 binary mask).

**`value = valueAt(tag, t)`**

Query alarm state at time(s).

**Returns:** 0 or 1.

**`appendData(tag, newX, newY)`**

Incremental streaming update for live detection (Phase 1007).

**Parameters:**
- `newX`, `newY` (arrays) — New tail samples from parent

**Example:**
```matlab
% Live loop: parent updates, then monitor appends
for cycle = 1:N
    st.updateData(new_X, new_Y);
    mt.appendData(new_X, new_Y);  % Fast incremental path
    events = es.getEvents();      % Events auto-emitted on 0→1
end
```

---

### CompositeTag Class

Aggregates 1..N child MonitorTag or CompositeTag objects via one of seven aggregation modes.

#### Constructor

```matlab
tag = CompositeTag(key, varargin)
```

**Parameters:**
- `key` (char) — Unique identifier
- `'AggregateMode'` (char) — 'and', 'or', 'majority', 'count', 'worst', 'severity', 'user_fn'
- `'UserFn'` (function_handle) — Required if AggregateMode='user_fn'
- Tag base class parameters

**Returns:** CompositeTag handle.

**Example:**
```matlab
% AND aggregation: composite is 1 only if ALL children are 1
ct = CompositeTag('system_critical', 'AggregateMode', 'and');
ct.addChild(mt_pressure_hi);
ct.addChild(mt_temp_high);
ct.addChild(mt_vibration_alarm);
```

#### Methods

**`addChild(child, varargin)`**

Add a child MonitorTag or CompositeTag.

**Parameters:**
- `child` (MonitorTag|CompositeTag or char) — Child handle or registry key string
- `'Weight'` (double) — Optional weighting for weighted aggregations (default: 1)

**Raises:** `CompositeTag:invalidChildType` if child is SensorTag/StateTag; `CompositeTag:cycleDetected` if creates circular reference.

**Example:**
```matlab
ct.addChild('child_monitor_1');  % String key resolved via TagRegistry
ct.addChild(mon2, 'Weight', 2);  % Composite handle with weight
```

**`[X, Y] = getXY(tag)`**

Merge child time-series via streaming k-way merge-sort and aggregate per aggregation mode.

**Returns:** Union-of-timestamps grid with aggregated values.

**`value = valueAt(tag, t)`**

Query aggregated alarm state at time(s).

**Returns:** Aggregated binary or numeric value (depends on mode).

---

### TagRegistry Singleton

Global registry for all Tag instances with CRUD operations and two-phase deserialization.

#### Static Methods

**`register(key, tag)`**

Add a Tag to the registry.

**Parameters:**
- `key` (char) — Unique identifier
- `tag` (Tag subclass) — Instance to register

**Raises:** `TagRegistry:duplicateKey` if key already registered.

**Example:**
```matlab
st = SensorTag('temp', ...);
TagRegistry.register('temp', st);
```

**`tag = get(key)`**

Retrieve a registered Tag by key.

**Parameters:**
- `key` (char) — Tag identifier

**Returns:** Tag handle.

**Raises:** `TagRegistry:unknownKey` if not found.

**Example:**
```matlab
st = TagRegistry.get('temp');
```

**`unregister(key)`**

Remove a Tag from the registry (idempotent).

**Parameters:**
- `key` (char) — Tag identifier

**Example:**
```matlab
TagRegistry.unregister('temp');
```

**`clear()`**

Wipe entire registry (useful for test isolation).

**Example:**
```matlab
TagRegistry.clear();  % Reset for new test
```

**`tags = find(predicateFn)`**

Find all Tags matching a predicate function.

**Parameters:**
- `predicateFn` (function_handle) — @(tag) logical, e.g., `@(t) t.Criticality == "high"`

**Returns:** Cell array of matching Tag handles.

**Example:**
```matlab
critical_tags = TagRegistry.find(@(t) strcmp(t.Criticality, 'high'));
```

**`tags = findByLabel(labelStr)`**

Find all Tags with a specific label.

**Parameters:**
- `labelStr` (char) — Label to search in each tag's `Labels` property

**Returns:** Cell array of matching Tags.

**Example:**
```
