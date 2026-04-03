# FastSense Advanced Dashboard — API Reference

```mermaid
classDiagram
    class DashboardEngine {
        -hFigure
        -hAxes
        -Widgets cell
        -Pages cell
        -ActivePage int
        -LiveTimer timer
        -Theme struct
        -Layout DashboardLayout
        +render()
        +addWidget(type, varargin)
        +addPage(name)
        +switchPage(pageIdx)
        +save(filename)
        +load(filename)
        +startLive(interval, filePath)
        +stopLive()
    }
    
    class DashboardWidget {
        -Title char
        -Position 1x4
        -Description char
        -Sensor Sensor
        -UseGlobalTime logical
        +render(parentPanel)
        +refresh()
        +getType() char
        +toStruct() struct
        +fromStruct() DashboardWidget
    }
    
    class DashboardLayout {
        -hFigure
        -CanvasRatio double
        -VisibleRows 1x2
        -DetachCallback function_handle
        +getPosition(col, row, w, h)
        +reflow()
        +realizeWidget(widget)
        +addDetachButton(widget)
        +addInfoIcon(widget)
    }
    
    class DetachedMirror {
        -hFigure
        -hPanel
        -Widget DashboardWidget
        -RemoveCallback function_handle
        +tick()
        +isStale() logical
        +cloneWidget(original) DashboardWidget
    }
    
    class GroupWidget {
        -Mode string
        -Label char
        -Collapsed logical
        -Children cell
        -Tabs cell
        -ActiveTab char
        +addChild(widget, tabName)
        +removeChild(idx)
        +collapse()
        +expand()
        +switchTab(name)
    }
    
    class FastSenseWidget {
        -FastSenseObj FastSense
        -YLimits 1x2
        +update()
        +refresh()
    }
    
    class DashboardPage {
        -Name char
        -Widgets cell
        +addWidget(widget)
        +toStruct()
    }
    
    DashboardEngine --> DashboardWidget
    DashboardEngine --> DashboardLayout
    DashboardEngine --> DashboardPage
    DashboardEngine --> DetachedMirror
    DashboardLayout --> DashboardWidget
    DashboardWidget <|-- GroupWidget
    DashboardWidget <|-- FastSenseWidget
    GroupWidget --> DashboardWidget
    DetachedMirror --> DashboardWidget
```

---

## Module: Dashboard Engine & Orchestration

### `DashboardEngine`

Top-level dashboard orchestrator managing a 24-column grid, multiple widget types, multi-page navigation, live refresh, toolbar controls, and save/load persistence.

#### Constructor

```matlab
d = DashboardEngine()
d = DashboardEngine('Name', 'My Dashboard', 'Theme', 'dark', 'LiveInterval', 5)
```

**Parameters:**
- `Name` (char) — Display title; defaults to `'Untitled'`
- `Theme` (char) — Theme preset: `'default'`, `'dark'`, `'light'`, `'industrial'`, `'scientific'`, `'ocean'`; defaults to `'default'`
- `LiveInterval` (double) — Live update polling interval in seconds; defaults to `5`
- `InfoFile` (char) — Path to Markdown documentation file; defaults to `''`

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | char | `'Untitled'` | Dashboard display name |
| `Theme` | struct/char | `'default'` | Theme struct or preset name |
| `LiveInterval` | double | `5` | Polling interval in seconds (live mode) |
| `Widgets` | cell | `{}` | Array of DashboardWidget objects on active page |
| `Pages` | cell | `{}` | Array of DashboardPage objects (multi-page mode) |
| `ActivePage` | uint32 | `1` | Current page index (1-based) |
| `IsLive` | logical | `false` | True when live mode timer is running |
| `InfoFile` | char | `''` | Path to dashboard info Markdown file |
| `FilePath` | char | `''` | Path to last saved JSON file (updated on save/load) |

#### Public Methods

##### `render(hFigure)`
Render dashboard into a new or existing MATLAB figure window.

```matlab
d.render()                    % Create new figure
d.render(existing_fig)        % Render into existing figure
```

**Behavior:**
- Creates or clears the figure
- Initializes DashboardLayout, DashboardToolbar, DashboardBuilder
- Calls `render()` on all widgets on the active page
- Sets up live timer (not started automatically; call `startLive()`)
- Wires DetachCallback, SetTimeRangeCallback, theme application

**Exceptions:**
- Errors if `hFigure` is not a valid figure handle

---

##### `addWidget(type, varargin)`
Add a widget to the active page (or specified page).

```matlab
% Add to active page
w = d.addWidget('fastsense', 'Position', [1, 1, 12, 3], 'Sensor', temp_sensor);
w = d.addWidget('number', 'Title', 'RPM', 'Position', [13, 1, 6, 1]);
w = d.addWidget('group', 'Mode', 'collapsible', 'Label', 'Details');

% Add to specific page
w = d.addWidget(2, 'fastsense', 'Position', [1, 1, 12, 3]);
```

**Parameters:**
- `type` (char) — Widget type: `'fastsense'`, `'number'`, `'gauge'`, `'status'`, `'text'`, `'table'`, `'rawaxes'`, `'timeline'`, `'group'`, `'heatmap'`, `'barchart'`, `'histogram'`, `'scatter'`, `'image'`, `'multistatus'`, `'divider'`
- Remaining args are name-value pairs forwarded to widget constructor
- Optional first positional arg (after `type`): page index (if integer) to add to a non-active page

**Returns:** Newly created widget object

**Exceptions:**
- `'DashboardEngine:unknownType'` if `type` not recognized
- Propagates widget constructor exceptions

---

##### `removeWidget(idx)`
Remove a widget from the active page by index.

```matlab
d.removeWidget(3)             % Remove 3rd widget on active page
d.removeWidget(2, 5)          % Remove 5th widget from page 2
```

**Exceptions:**
- `'DashboardEngine:indexOutOfRange'` if index exceeds widget count

---

##### `addPage(name)`
Add a new page to the dashboard (multi-page mode).

```matlab
d.addPage('Overview')
d.addPage('Details')
```

**Parameters:**
- `name` (char) — Page title (used in tab label and page reference)

**Behavior:**
- Creates DashboardPage and appends to `Pages` cell array
- On first call: sets `ActivePage = 1`
- Subsequent calls: do not change `ActivePage`
- Renders updated PageBar on next `render()` or re-render

---

##### `switchPage(pageIdx)`
Switch active page and refresh visible widgets.

```matlab
d.switchPage(2)               % Switch to page 2
```

**Parameters:**
- `pageIdx` (uint32) — Page index (1-based)

**Behavior:**
- Sets `ActivePage = pageIdx`
- Hides all widgets from previous page
- Shows and refreshes widgets on new page
- Updates PageBar button highlighting
- Calls page-transition callbacks if registered

**Exceptions:**
- `'DashboardEngine:pageNotFound'` if index out of range

---

##### `setTimeRange(tStart, tEnd)`
Set global time range for all widgets (when `UseGlobalTime = true`).

```matlab
d.setTimeRange(100, 200)
d.setTimeRange(datenum('2024-01-01'), datenum('2024-01-02'))
```

**Parameters:**
- `tStart`, `tEnd` (double) — Time range in data units (numeric or datenum)

**Behavior:**
- Broadcasts to all widgets on active page via their `setTimeRange()` method
- Widgets with `UseGlobalTime = false` ignore the call
- FastSenseWidget updates axis limits if rendered

---

##### `save(filename)`
Save dashboard configuration to JSON file.

```matlab
d.save('my_dashboard.json')
```

**Parameters:**
- `filename` (char) — Output file path (`.json` extension required for JSON format; `.m` for MATLAB script export)

**Returns:** Nothing; modifies `d.FilePath` to `filename`

**Behavior:**
- Multi-page: serializes all pages + `ActivePage` index
- Single-page: serializes flat widget array (backward-compatible)
- Includes theme, live interval, info file path
- Resolves relative paths against current directory

---

##### `load(filename)`
Load dashboard configuration from JSON file.

```matlab
d = DashboardEngine.load('my_dashboard.json')
```

**Parameters:**
- `filename` (char) — Input file path (`.json` or `.m`)

**Returns:** Newly constructed `DashboardEngine` with all saved state

**Behavior:**
- Parses JSON or executes MATLAB script
- Reconstructs sensors via `SensorResolver` (requires pre-registered or external registry)
- Restores multi-page structure and active page
- Restores theme, live interval, info file
- Calls `render()` automatically
- Does not start live mode (call `startLive()` manually)

---

##### `exportScript(filename)`
Export dashboard to MATLAB script file (`.m`).

```matlab
d.exportScript('my_dashboard.m')
```

**Parameters:**
- `filename` (char) — Output file path (`.m` extension required)

**Behavior:**
- Generates MATLAB function that reconstructs the dashboard
- For multi-page: emits `addPage()` calls, then per-page `switchPage()` + `addWidget()` calls
- For single-page: emits flat `addWidget()` calls
- Includes sensor creation or registry lookups
- Final lines call `render()` and optionally `startLive()`

---

##### `startLive(interval, filePath)`
Start live data polling from a `.mat` or `.fpdb` file.

```matlab
d.startLive()                 % Use default interval
d.startLive(2, 'data.mat')    % Poll 'data.mat' every 2 seconds
d.startLive([], 'live.fpdb')  % Poll disk-backed DataStore
```

**Parameters:**
- `interval` (double, optional) — Update interval in seconds; defaults to `LiveInterval` property
- `filePath` (char, optional) — File to poll; defaults to last loaded JSON's directory + `'live.mat'`

**Behavior:**
- Starts `LiveTimer` if not already running
- Timer callback calls `onLiveTick()` at specified interval
- Loads data from file, updates sensors, refreshes dashboard widgets

**Exceptions:**
- `'DashboardEngine:liveAlreadyRunning'` if timer already active

---

##### `stopLive()`
Stop live data polling.

```matlab
d.stopLive()
```

**Behavior:**
- Stops and deletes `LiveTimer` if running
- `IsLive` set to `false`
- Dashboard widgets remain displayed; manual updates possible

---

##### `showInfo()`
Open the linked info Markdown file in the system browser.

```matlab
d.showInfo()
```

**Behavior:**
- Reads `InfoFile` (resolves relative path against `FilePath` or `pwd`)
- Converts Markdown to HTML using `MarkdownRenderer`
- Writes temp HTML file
- Opens in MATLAB `web()` browser (or system browser on Octave)

**Exceptions:**
- `'DashboardEngine:fileNotFound'` if `InfoFile` not readable

---

##### `detachWidget(widget)`
Pop a widget out as a standalone figure window.

```matlab
d.detachWidget(w)  % w is a DashboardWidget from d.Widgets
```

**Parameters:**
- `widget` (DashboardWidget) — Widget to detach

**Behavior:**
- Creates `DetachedMirror` with cloned widget
- Registers mirror in `DetachedMirrors` cell array
- Registers `CloseRequestFcn` to remove mirror on window close
- Mirror is live-synced via `onLiveTick()`

**Exceptions:**
- Propagates clone errors if widget type unsupported

---

### `DashboardPage`

Lightweight container for a named collection of widgets in multi-page mode.

#### Constructor

```matlab
page = DashboardPage('Overview')
page = DashboardPage('Details', {w1, w2, w3})
```

**Parameters:**
- `name` (char) — Page name
- `widgets` (cell, optional) — Initial widgets; defaults to `{}`

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | char | (required) | Page display name |
| `Widgets` | cell | `{}` | Array of DashboardWidget objects |

#### Public Methods

##### `addWidget(widget)`
Add a widget to this page.

```matlab
page.addWidget(gauge_widget)
```

---

##### `toStruct()`
Serialize page to struct (used by DashboardSerializer).

```matlab
s = page.toStruct()
% s.name = 'Overview'
% s.widgets = {...}  % cell array of widget structs
```

**Returns:** Struct with `name` (char) and `widgets` (cell) fields

---

### `DashboardLayout`

Grid-based layout engine that computes widget positions and handles reflow, viewport culling, and overlay injection.

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `DetachCallback` | function_handle | `[]` | Callback fired when detach button clicked: `@(widget) ...` |
| `OnScrollCallback` | function_handle | `[]` | Callback fired on scroll: `@(topRow, bottomRow) ...` |

#### Public Methods

##### `getPosition(col, row, width, height)`
Convert grid coordinates to normalized figure coordinates.

```matlab
[x, y, w, h] = layout.getPosition(1, 1, 12, 3)  % [0.0, 0.8, 0.5, 0.15] (example)
```

**Parameters:**
- `col`, `row` (uint32) — Grid column (1-based, 1-24) and row
- `width`, `height` (uint32) — Span in grid units

**Returns:** `[x, y, w, h]` — Normalized position [0, 1]

---

##### `reflow()`
Re-run overlap resolution and layout recomputation.

```matlab
layout.reflow()
```

**Behavior:**
- Called automatically by `GroupWidget.collapse()` and `expand()`
- Re-runs `resolveOverlap()` to compact empty space
- Re-renders all widgets (refreshing graphics handles)
- Used when dashboard structure changes (collapse/expand, resize)

---

##### `realizeWidget(widget)`
Render a widget and inject chrome (info icon, detach button).

```matlab
layout.realizeWidget(w)
```

**Behavior:**
- Calls `widget.render(hPanel)`
- Calls `addInfoIcon(widget)` if `widget.Description` non-empty and `InfoCallback` set
- Calls `addDetachButton(widget)` if `DetachCallback` set

---

##### `addInfoIcon(widget)`
Inject info icon and popup functionality.

```matlab
layout.addInfoIcon(widget)
```

**Behavior:**
- Creates small `uicontrol` button in widget header
- On click: opens popup with rendered `widget.Description` (Markdown to HTML)
- Popup dismissible via Escape or outside click

---

##### `addDetachButton(widget)`
Inject detach button for pop-out window.

```matlab
layout.addDetachButton(widget)
```

**Behavior:**
- Creates small `uicontrol` button (caret "^" or icon) in widget header
- On click: calls `DetachCallback(widget)` (wired to `DashboardEngine.detachWidget()`)

---

### `DashboardToolbar`

Toolbar panel with buttons for Live mode, Edit, Save, Export, Info, and time range controls.

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `IsEditMode` | logical | `false` | Whether edit mode is active |
| `IsLive` | logical | `false` | Whether live timer is running |

#### Public Methods

##### `toggleEditMode()`
Switch edit mode on/off.

```matlab
toolbar.toggleEditMode()
```

**Behavior:**
- Activates/deactivates `DashboardBuilder` overlay
- Updates Edit button appearance

---

##### `setLastUpdateTime(tStr)`
Update the last-refresh timestamp label.

```matlab
toolbar.setLastUpdateTime('14:32:05')
```

**Parameters:**
- `tStr` (char) — Time string to display (e.g., from `datestr(now, 'HH:MM:SS')`)

---

## Module: Widget Base Class & Serialization

### `DashboardWidget`

Abstract base class for all dashboard widget types. Subclasses must implement `render()`, `refresh()`, and `getType()`.

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Title` | char | `''` (or Sensor.Name) | Display title; cascades to Sensor name if bound |
| `Position` | 1x4 double | widget-specific | `[col, row, width, height]` in grid units |
| `Description` | char | `''` | Tooltip text shown via info icon on hover |
| `Sensor` | Sensor | `[]` | Bound sensor object (optional) |
| `UseGlobalTime` | logical | `true` | Follow global time slider when true |
| `ThemeOverride` | struct | `struct()` | Per-widget theme customization |
| `Dirty` | logical | `true` | Marks widget as needing refresh during live ticks |
| `Realized` | logical | `false` | True after first successful `render()` |

#### Abstract Methods (subclasses must implement)

##### `render(hPanel)`
Render widget contents into a parent uipanel.

```matlab
% Subclass implementation
function render(obj, hPanel)
    obj.hAxes = axes('Parent', hPanel);
    plot(obj.hAxes, obj.Sensor.X, obj.Sensor.Y);
    obj.Realized = true;
end
```

**Parameters:**
- `hPanel` (uipanel handle) — Parent panel created by layout engine

**Behavior:**
- Create graphics objects (axes, lines, patches, tables, etc.)
- Store handles as instance properties
- Set `Realized = true` at the end
- Must be idempotent (safe to call multiple times; should recreate handles, not append)

---

##### `refresh()`
Update widget display after data change (full rebuild).

```matlab
% Subclass implementation
function refresh(obj)
    if ~obj.Realized, return; end
    cla(obj.hAxes);
    plot(obj.hAxes, obj.Sensor.X, obj.Sensor.Y);
end
```

**Behavior:**
- Assume `Realized == true` (called only if already rendered)
- Update graphics to reflect current data
- Called on live tick if widget is `Dirty`
- Set `Dirty = false` after update completes (done in `onLiveTick()`)

---

##### `getType()`
Return widget type identifier.

```matlab
type = w.getType()  % Returns 'fastsense', 'number', 'gauge', etc.
```

**Returns:** Char array identifying widget type (must match factory `case` in `DashboardEngine.addWidget()`)

---

#### Public Methods (base class provides)

##### `setTimeRange(tStart, tEnd)`
Update time range display (if applicable).

```matlab
w.setTimeRange(100, 200)
```

**Default implementation:** No-op. FastSenseWidget overrides to update axis limits.

---

##### `toStruct()`
Serialize widget to struct (for JSON/script export).

```matlab
s = w.toStruct()
% s.type = 'fastsense'
% s.title = 'Temperature'
% s.position = [1, 1, 12, 3]
% s.sensor = 'temp_sensor'  % sensor key or empty
% ... widget-specific fields ...
```

**Default implementation:** Base class provides common fields; subclasses call `s = toStruct@DashboardWidget(obj)` then add type-specific fields.

**Returns:** Struct ready for `jsonencode()`

---

##### `fromStruct(static)`
Deserialize widget from struct (used by DashboardSerializer).

```matlab
w = DashboardWidget.fromStruct(s)  % Dispatches to subclass
```

**Parameters:**
- `s` (struct) — Serialized widget with `type` field

**Default implementation:** Base class dispatches on `s.type` to subclass-specific `fromStruct()`. Subclasses implement static method to reconstruct from struct fields.

**Returns:** Instantiated widget object

---

## Module: Widget Types

### `FastSenseWidget`

Time-series plotting widget wrapping a `FastSense` instance.

#### Constructor

```matlab
w = FastSenseWidget()
w = FastSenseWidget('Sensor', temp_sensor, 'Position', [1, 1, 12, 3])
w = FastSenseWidget('XData', time, 'YData', values, 'Title', 'Flow Rate')
```

#### Public Properties (in addition to base class)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `FastSenseObj` | FastSense | `[]` | Wrapped FastSense instance (created in `render()`) |
| `XData` | 1×N double | `[]` | Inline X time data (if not bound to Sensor) |
| `YData` | 1×N double | `[]` | Inline Y value data (if not bound to Sensor) |
| `DataStore` | FastSenseDataStore | `[]` | Disk-backed data source (alternative to Sensor) |
| `XLabel` | char | `'Time'` | X-axis label |
| `YLabel` | char | `''` (Sensor.Units) | Y-axis label |
| `YLimits` | 1×2 double | `[]` | Fixed Y-axis range; empty = auto |
| `ShowThresholds` | logical | `true` | Render threshold lines from Sensor |

#### Public Methods

##### `render(hPanel)`
Create FastSense instance and render time-series plot.

```matlab
w.render(hPanel)
```

**Behavior:**
- Creates `FastSense` instance
- Loads data from Sensor, DataStore, or inline XData/YData
- Applies threshold rules if `ShowThresholds == true`
- Applies `YLimits` via `ylim()` if set
- Sets `Realized = true`

---

##### `update()`
Incremental data update (faster than `refresh()`).

```matlab
w.update()
```

**Behavior:**
- If `FastSenseObj.IsRendered`: calls `FastSenseObj.updateData(1, newX, newY)` to re-downsample
- Otherwise: calls `refresh()` for full rebuild
- Used in live mode when only data changed (not theme or structure)

**Returns:** Nothing

---

##### `refresh()`
Full rebuild of FastSense instance (called when theme/structure changes).

```matlab
w.refresh()
```

**Behavior:**
- Deletes `FastSenseObj` and axes
- Calls `render()` to rebuild
- Preserves zoom state via property storage (not yet implemented, TBD)

---

### `NumberWidget`

Display large numeric value with units and trend indicator.

#### Constructor

```matlab
w = NumberWidget('Sensor', pressure_sensor)
w = NumberWidget('Title', 'Pressure', 'StaticValue', 101.3, 'Units', 'kPa')
w = NumberWidget('ValueFcn', @() rand() * 100, 'Units', '%')
```

#### Public Properties (in addition to base class)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `StaticValue` | double | `[]` | Fixed numeric value (if not bound to Sensor) |
| `ValueFcn` | function_handle | `[]` | Callback returning `value` or `struct('value', ..., 'unit', ..., 'trend', ...)` |
| `Units` | char | `''` | Unit label (e.g., `'°C'`, `'kPa'`, `'RPM'`) |
| `FormatString` | char | `'%.2f'` | Format spec for `sprintf()` |
| `TrendThreshold` | double | `[]` | Slope threshold for trend detection; empty = auto |

#### Public Methods

##### `render(hPanel)`
Create number display with title, value, units, and trend arrow.

**Behavior:**
- Creates three `uicontrol` text elements: title (left), value (center), units/trend (right)
- Font sizes scale adaptively with panel height
- Trend computed from recent Y slope (▲ up, ▼ down, ► flat)

---

##### `refresh()`
Update displayed value and trend.

**Behavior:**
- Reads latest value from Sensor, ValueFcn, or StaticValue
- Re-computes trend from data slope
- Updates uicontrol `String` properties

---

### `GaugeWidget`

Render numeric value as interactive gauge (arc, donut, bar, or thermometer).

#### Constructor

```matlab
w = GaugeWidget('Sensor', temp_sensor, 'Style', 'arc')
w = GaugeWidget('StaticValue', 75, 'Range', [0, 100], 'Style', 'donut')
```

#### Public Properties (in addition to base class)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `StaticValue` | double | `[]` | Fixed value (if not Sensor-bound) |
| `ValueFcn` | function_handle | `[]` | Callback returning scalar value |
| `Range` | 1×2 double | `[]` | `[min, max]` for gauge scale; empty = auto from thresholds/data |
| `Style` | `'arc'` \| `'donut'` \| `'bar'` \| `'thermometer'` | `'arc'` | Gauge rendering style |
| `ShowZones` | logical | `true` | Color-code zones per threshold rules |

#### Public Methods

##### `render(hPanel)`
Create gauge visual.

**Behavior:**
- Axes configured for gauge (square aspect, no labels, custom limits)
- Renders background track + foreground fill + needle/pointer/bar
- Color zones derived from threshold rules (via `Sensor.ResolvedThresholds`)

---

### `StatusWidget`

Display status indicator (dot + label) with color from threshold violations.

#### Constructor

```matlab
w = StatusWidget('Sensor', motor_status_sensor)
w = StatusWidget('StatusFcn', @() sensor.currentStatus(), 'Title', 'Motor Status')
```

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `StatusFcn` | function_handle | `[]` | Callback returning `'ok'`, `'warning'`, or `'alarm'` |
| `StaticStatus` | char | `'ok'` | Fixed status (if not Sensor-bound) |

#### Public Methods

##### `render(hPanel)`
Create colored dot + label.

**Behavior:**
- Circular indicator colored by status (green=ok, yellow=warning, red=alarm)
- Text label next to dot showing status value and units

---

### `TextWidget`

Display static or formatted text (labels, section headers).

#### Constructor

```matlab
w = TextWidget('Content', 'Process Parameters')
w = TextWidget('Title', 'Section', 'Content', 'Detailed information...', 'FontSize', 16)
```

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Content` | char | `''` | Text to display |
| `FontSize` | double | `12` | Adaptive font size |
| `Alignment` | `'left'` \| `'center'` \| `'right'` | `'left'` | Text alignment |

#### Public Methods

##### `render(hPanel)`
Create text uicontrol(s).

**Behavior:**
- Dual-column layout: title (left) and content (right) if both present
- Font sizes scale with panel height

---

### `TableWidget`

Display tabular data (static, sensor data, event store).

#### Constructor

```matlab
w = TableWidget('Title', 'Recent Events')
w = TableWidget('Data', table_data, 'ColumnNames', {'Time', 'Event', 'Value'})
w = TableWidget('Sensor', pressure_sensor, 'Rows', 10)
```

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Data` | cell/table | `{}` | Static table data |
| `DataFcn` | function_handle | `[]` | Callback returning table data |
| `ColumnNames` | cell | `{}` | Column header labels |
| `MaxRows` | uint32 | `20` | Maximum rows to display |
| `Sensor` | Sensor | `[]` | Bind to sensor for last-N-readings display |

#### Public Methods

##### `render(hPanel)`
Create `uitable` handle.

**Behavior:**
- Configures column widths, sorting, editing (disabled)
- Populates initial data

---

### `GaugeWidget`

See above.

---

### `RawAxesWidget`

Provide raw MATLAB axes for custom plotting via user-supplied function.

#### Constructor

```matlab
w = RawAxesWidget('PlotFcn', @(ax) plot(ax, x, y))
w = RawAxesWidget('Sensor', s, 'PlotFcn', @(ax, sensor) plot(ax, sensor.X, sensor.Y))
```

#### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `PlotFcn` | function_handle | `[]` (required) | Signature: `@(ax)` or `@(ax, sensor)` or `@(ax, sensor, timeRange)` |
| `DataRangeFcn` | function_handle | `[]` | Optional callback returning `[xMin, xMax, yMin, yMax]` for axis scaling |

#### Public Methods

##### `render(hPanel)`
Create axes and call `PlotFcn`.

**Behavior:**
- Creates uiaxes or regular axes depending on platform
- Calls `PlotFcn(obj.hAxes, obj.Sensor, ...)` based on `PlotFcn` signature arity

---

### `EventTimelineWidget`

Render timeline of detected threshold violation events.

#### Constructor

```matlab
w = EventTimelineWidget('EventStore', event_store)
w = EventTimelineWidget('EventFcn', @() load_events_
