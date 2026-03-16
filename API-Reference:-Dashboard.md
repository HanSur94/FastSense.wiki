# API Reference: Dashboard

Layout managers and interactive toolbar for multi-panel visualizations.

---

## FastPlotFigure

Tiled grid layout manager. Each tile contains a FastPlot instance. Supports configurable spacing, per-tile theme overrides, tile spanning, and synchronized live mode across all tiles.

**Superclass:** `handle`

### Constructor

```matlab
fig = FastPlotFigure(rows, cols);
fig = FastPlotFigure(rows, cols, 'Theme', 'dark');
fig = FastPlotFigure(rows, cols, 'Name', 'Dashboard', 'Position', [100 100 1400 800]);
fig = FastPlotFigure(rows, cols, 'ParentFigure', existingFigHandle);
```

### Constructor Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `rows` | double | *(required)* | Number of tile rows |
| `cols` | double | *(required)* | Number of tile columns |
| `Theme` | char, struct, or FastPlotTheme | from `getDefaults()` | Theme preset name (e.g. `'dark'`), custom struct, or FastPlotTheme object |
| `ParentFigure` | handle | `[]` | Use existing figure instead of creating a new one |

Any additional name-value pairs (e.g. `'Name'`, `'Position'`) are forwarded to the MATLAB `figure()` call.

### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Grid` | 1x2 double | `[rows cols]` | Grid dimensions `[rows, cols]` |
| `Theme` | struct | from `getDefaults()` | FastPlotTheme struct applied to all tiles |
| `hFigure` | handle | *(auto)* | Figure handle (created or from `ParentFigure`) |
| `ParentFigure` | handle | `[]` | External figure handle; when set, skips figure creation |
| `ContentOffset` | 1x4 double | `[0 0 1 1]` | Normalized content area `[left bottom width height]` within the figure |
| `LiveViewMode` | char | `''` | View mode for live updates: `'preserve'`, `'follow'`, or `'reset'` |
| `LiveFile` | char | `''` | Path to `.mat` file for live polling |
| `LiveUpdateFcn` | function_handle | `[]` | Callback `@(fig, data)` invoked when live data changes |
| `LiveIsActive` | logical | `false` | Whether live polling is currently running |
| `LiveInterval` | double | from `getDefaults()` (default `2.0`) | Polling interval in seconds |
| `MetadataFile` | char | `''` | Path to metadata `.mat` file |
| `MetadataVars` | cell | `{}` | Variable names to extract from metadata file |
| `MetadataLineIndex` | double | `1` | Line index within the target tile for metadata attachment |
| `MetadataTileIndex` | double | `1` | Which tile to attach metadata to |
| `ShowProgress` | logical | `true` | Show console progress bar during `renderAll` |
| `Padding` | 1x4 double | from `getDefaults()` (default `[0.06 0.04 0.01 0.02]`) | Normalized padding `[left bottom right top]`. Also accepts scalar for uniform padding. |
| `GapH` | double | from `getDefaults()` (default `0.03`) | Horizontal gap between tiles (normalized) |
| `GapV` | double | from `getDefaults()` (default `0.06`) | Vertical gap between tiles (normalized) |

### Private Properties (read-only)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Tiles` | cell | `{}` | Cell array of FastPlot instances (one per tile slot) |
| `TileAxes` | cell | `{}` | Cell array of axes handles (one per tile slot) |
| `TileSpans` | cell | `{}` | Cell array of `[rowSpan, colSpan]` per tile (default `[1 1]`) |
| `TileThemes` | cell | `{}` | Cell array of per-tile theme override structs |
| `IsRendered` | logical | `false` | Whether `renderAll` has been called |
| `LiveTimer` | timer or `[]` | `[]` | Internal timer object for live polling |
| `LiveFileDate` | double | `0` | Last known datenum of `LiveFile` |
| `MetadataFileDate` | double | `0` | Last known datenum of `MetadataFile` |

### Methods

#### tile(n)

Get or create the FastPlot instance for tile `n`. Tiles are numbered in row-major order (left-to-right, top-to-bottom). On first access, creates the axes and FastPlot instance with the merged figure+tile theme.

```matlab
fp = fig.tile(n);
```

**Input:**
- `n` -- tile index (1 to `rows*cols`)

**Output:**
- `fp` -- FastPlot instance for the requested tile

**Errors:** `FastPlotFigure:outOfBounds` if `n` is out of range.

---

#### setTileSpan(n, span)

Make tile `n` span multiple rows and/or columns. If the tile's axes already exist, their position is immediately recomputed.

```matlab
fig.setTileSpan(1, [1 2]);  % Tile 1 spans 2 columns
fig.setTileSpan(3, [2 1]);  % Tile 3 spans 2 rows
fig.setTileSpan(1, [2 2]);  % Tile 1 spans 2x2
```

**Inputs:**
- `n` -- tile index (1 to `rows*cols`)
- `span` -- `[rowSpan, colSpan]`, e.g. `[2 1]` for 2 rows, 1 column

**Errors:** `FastPlotFigure:outOfBounds` if `n` is out of range.

---

#### setTileTheme(n, themeOverrides)

Store per-tile theme overrides. When the tile is created or re-themed, these overrides are merged on top of the figure-level theme.

```matlab
fig.setTileTheme(2, struct('Background', [0.1 0.1 0.2], 'LineWidth', 2));
```

**Inputs:**
- `n` -- tile index (1 to `rows*cols`)
- `themeOverrides` -- struct with theme fields to override

**Errors:** `FastPlotFigure:outOfBounds` if `n` is out of range.

---

#### tileTitle(n, str)

Set the axes title for tile `n`. Uses the figure theme's `TitleFontSize` and `ForegroundColor`.

```matlab
fig.tileTitle(1, 'Pressure Monitor');
```

**Inputs:**
- `n` -- tile index
- `str` -- title string

---

#### tileXLabel(n, str)

Set the X-axis label for tile `n`. Uses the figure theme's `ForegroundColor`.

```matlab
fig.tileXLabel(1, 'Time (s)');
```

**Inputs:**
- `n` -- tile index
- `str` -- label string

---

#### tileYLabel(n, str)

Set the Y-axis label for tile `n`. Uses the figure theme's `ForegroundColor`.

```matlab
fig.tileYLabel(1, 'Pressure (bar)');
```

**Inputs:**
- `n` -- tile index
- `str` -- label string

---

#### renderAll(parentProgressBar)

Render all tiles that haven't been rendered yet. Each tile is rendered with `DeferDraw=true` and a per-tile `ConsoleProgressBar`. Already-rendered tiles are skipped. Makes the figure visible and calls `drawnow` unless called from a parent context (dock).

```matlab
fig.renderAll();
fig.renderAll(parentProgressBar);  % Nested context (suppresses figure show)
```

**Input:**
- `parentProgressBar` -- *(optional)* truthy value indicating nested render context (e.g. from `FastPlotDock.renderAll`). Suppresses figure visibility toggle and drawnow.

---

#### render()

Alias for `renderAll()`.

```matlab
fig.render();
```

---

#### reapplyTheme()

Re-apply the current theme to the figure background and propagate to all rendered tiles. Per-tile theme overrides (from `setTileTheme`) are merged on top of the figure-level theme before propagation.

```matlab
fig.Theme = FastPlotTheme('industrial');
fig.reapplyTheme();
```

---

#### startLive(filepath, updateFcn, ...)

Start live polling across all tiles. Creates a timer that polls `filepath` for changes. When the file's datenum changes, loads the `.mat` file and calls `updateFcn(fig, data)`. Sets the view mode on all tiles. Also monitors the metadata file if configured.

```matlab
fig.startLive('data.mat', @myUpdateFcn);
fig.startLive('data.mat', @myUpdateFcn, 'Interval', 1, 'ViewMode', 'follow');
fig.startLive('data.mat', @myUpdateFcn, ...
    'MetadataFile', 'meta.mat', ...
    'MetadataVars', {'unit', 'sensor_id'}, ...
    'MetadataLineIndex', 1, ...
    'MetadataTileIndex', 2);
```

**Inputs:**
- `filepath` -- path to the `.mat` data file to poll
- `updateFcn` -- `@(fig, data)` callback invoked when data changes

**Name-Value Options:**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Interval` | double | `obj.LiveInterval` | Poll period in seconds |
| `ViewMode` | char | `'preserve'` | `'preserve'`, `'follow'`, or `'reset'` |
| `MetadataFile` | char | `obj.MetadataFile` | Path to metadata `.mat` file |
| `MetadataVars` | cell | `obj.MetadataVars` | Variable names to extract from metadata |
| `MetadataLineIndex` | double | `obj.MetadataLineIndex` | Line index for metadata |
| `MetadataTileIndex` | double | `obj.MetadataTileIndex` | Tile index for metadata |

**Notes:**
- If live mode is already active, it is stopped first before restarting.
- On MATLAB, uses a `timer` object with `fixedSpacing` execution mode.
- On Octave (which lacks `timer`), use `runLive()` for a blocking poll loop.
- Installs a `DeleteFcn` on the figure to auto-stop polling on close.

---

#### stopLive()

Stop live polling. Stops and deletes the internal timer, sets `LiveIsActive` to `false`. Safe to call when not active.

```matlab
fig.stopLive();
```

---

#### refresh()

Manual one-shot data reload. Loads `LiveFile`, calls `LiveUpdateFcn(fig, data)`, and reloads the metadata file if configured.

```matlab
fig.refresh();
```

**Errors:** `FastPlotFigure:noLiveSource` if no live source has been configured via `startLive()`.

**Warnings:** `FastPlotFigure:fileNotFound` if `LiveFile` does not exist.

---

#### setViewMode(mode)

Set the live view mode on the figure and propagate to all tiles.

```matlab
fig.setViewMode('follow');
```

**Input:**
- `mode` -- `'preserve'` (keep current view), `'follow'` (scroll to latest data), or `'reset'` (reset to full range)

---

#### runLive()

Blocking poll loop for Octave compatibility. On MATLAB, this is a no-op if the timer is already running. On Octave, enters a `while` loop that polls `LiveFile` at `LiveInterval`. The loop exits when `LiveIsActive` becomes `false` or the figure is closed. An `onCleanup` guard calls `stopLive()`.

```matlab
fig.startLive('data.mat', @myUpdateFcn);
fig.runLive();  % Blocks until Ctrl+C or figure close
```

---

#### computeTilePosition(n) *(Hidden)*

Calculate the normalized `[x y w h]` position for tile `n`, accounting for grid position, `Padding`, `GapH`, `GapV`, tile spanning (`TileSpans`), and `ContentOffset`. Tiles are numbered in row-major order with top-left origin, then converted to MATLAB's bottom-left coordinate system.

```matlab
pos = fig.computeTilePosition(n);
```

**Input:**
- `n` -- tile index (1 to `rows*cols`)

**Output:**
- `pos` -- `[x, y, w, h]` in normalized figure coordinates

---

### Usage Example -- 2x2 Dashboard

```matlab
x = linspace(0, 100, 1e7);

fig = FastPlotFigure(2, 2, 'Theme', 'dark', 'Name', 'Plant Monitor');
fig.setTileSpan(1, [1 2]);  % Top tile spans full width

% Tile 1: Pressure with alarm bands
fp1 = fig.tile(1);
fp1.addLine(x, sin(x) * 50 + 50, 'DisplayName', 'Pressure');
fp1.addBand(90, 100, 'FaceColor', [1 0 0], 'FaceAlpha', 0.12, 'Label', 'HH');
fp1.addBand(80, 90, 'FaceColor', [1 0.6 0], 'FaceAlpha', 0.10, 'Label', 'H');
fp1.addThreshold(95, 'Direction', 'upper', 'ShowViolations', true, 'Label', 'Alarm');
fig.tileTitle(1, 'Pressure');
fig.tileYLabel(1, 'bar');

% Tile 2: Temperature
fp2 = fig.tile(2);
fp2.addLine(x, cos(x) * 20 + 60, 'DisplayName', 'Temperature');
fig.tileTitle(2, 'Temperature');
fig.tileYLabel(2, 'deg C');

% Tile 3: Vibration
fp3 = fig.tile(3);
fp3.addLine(x, randn(size(x)), 'DisplayName', 'Vibration');
fig.tileTitle(3, 'Vibration');
fig.tileYLabel(3, 'g');

fig.renderAll();
tb = FastPlotToolbar(fig);
```

### Usage Example -- 3x3 Grid

```matlab
fig = FastPlotFigure(3, 3, 'Theme', 'industrial', 'Name', '9-Channel Monitor');
signals = {'Pressure', 'Temperature', 'Flow', 'Vibration', 'Torque', ...
           'Speed', 'Current', 'Voltage', 'Power'};
for i = 1:9
    fp = fig.tile(i);
    fp.addLine(x, randn(size(x)), 'DisplayName', signals{i});
    fig.tileTitle(i, signals{i});
end
fig.renderAll();
```

---

## FastPlotDock

Tabbed container for multiple FastPlotFigure dashboards in a single window. Each tab has its own uipanel, tab button, close button, and undock button. Supports lazy and eager rendering, tab switching, undocking to standalone figures, and hierarchical progress display.

**Superclass:** `handle`

### Constructor

```matlab
dock = FastPlotDock();
dock = FastPlotDock('Theme', 'dark');
dock = FastPlotDock('Theme', 'dark', 'Name', 'Analysis Hub', 'Position', [50 50 1400 800]);
```

### Constructor Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `Theme` | char, struct, or FastPlotTheme | from `getDefaults()` | Theme preset name, custom struct, or FastPlotTheme object |

Any additional name-value pairs (e.g. `'Name'`, `'Position'`) are forwarded to the MATLAB `figure()` call.

### Public Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Theme` | struct | from `getDefaults()` | FastPlotTheme struct applied to all tabs |
| `hFigure` | handle | *(auto)* | Shared figure handle for the dock window |
| `ShowProgress` | logical | `true` | Show console progress bar during `renderAll` |
| `TabBarHeight` | double | from `getDefaults()` (default `0.03`) | Normalized height of the tab bar |

### Private Properties (read-only)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Tabs` | struct array | `[]` | Array with fields: `Name` (char), `Figure` (FastPlotFigure), `Panel` (uipanel handle), `IsRendered` (logical) |
| `Toolbar` | FastPlotToolbar or `[]` | `[]` | Shared toolbar instance, rebound on tab switch |
| `ActiveTab` | double | `0` | Index of currently visible tab |
| `hTabButtons` | cell | `{}` | Cell array of tab button (uitoggletool) handles |
| `hCloseButtons` | cell | `{}` | Cell array of close button (uipushbutton) handles |
| `hUndockButtons` | cell | `{}` | Cell array of undock button (uipushbutton) handles |

### Methods

#### addTab(fig, name)

Register a FastPlotFigure as a tab. Redirects the figure's `ParentFigure` and `hFigure` to the dock's shared figure. Creates a uipanel for the tab's content, offset below the tab bar. If the dock has already been rendered (i.e. `ActiveTab >= 1`), the new tab is rendered immediately and its buttons are added.

```matlab
dock.addTab(fig, 'Overview');
```

**Inputs:**
- `fig` -- FastPlotFigure instance to dock
- `name` -- display name for the tab button

---

#### render()

Lazy render: renders only the first tab, creates the tab bar, attaches a shared FastPlotToolbar, selects tab 1, and makes the figure visible. Subsequent tabs are rendered on-demand when `selectTab` is called.

```matlab
dock.render();
```

---

#### renderAll()

Eager render: renders every tab upfront with hierarchical console progress (tab headers + per-tile progress bars). After all tabs are rendered, creates the tab bar, shared toolbar, and selects tab 1. Unlike `render()`, this pays the full cost upfront for smoother tab switching at runtime.

```matlab
dock.renderAll();
```

---

#### selectTab(n)

Switch to tab `n`. Hides the currently active tab, renders tab `n` lazily if it hasn't been rendered yet, rebinds the shared toolbar to the new tab's FastPlotFigure, and shows tab `n`.

```matlab
dock.selectTab(2);
```

**Input:**
- `n` -- tab index (1 to `numel(Tabs)`)

**Errors:** `FastPlotDock:outOfBounds` if `n` is out of range.

---

#### removeTab(n)

Close and remove tab `n`. Stops live mode on the tab's figure, deletes its panel and UI buttons, removes it from all internal arrays, and rebuilds the tab bar. If the removed tab was active, the nearest remaining tab is selected. If no tabs remain, the toolbar is also deleted.

```matlab
dock.removeTab(2);
```

**Input:**
- `n` -- tab index (1 to `numel(Tabs)`)

---

#### undockTab(n)

Pop tab `n` out into its own standalone figure. Creates a new figure, stops live mode, reparents all tile axes from the dock panel to the new figure, recomputes tile positions for standalone layout, creates a fresh FastPlotToolbar, and removes the tab from the dock. The remaining dock tabs are reindexed and the tab bar is rebuilt.

```matlab
dock.undockTab(1);
```

**Input:**
- `n` -- tab index (1 to `numel(Tabs)`)

---

#### recomputeLayout()

Recalculate and reposition all tab, undock (`^`), and close (`x`) button positions based on the current number of tabs. Called automatically on figure `SizeChangedFcn` and after `addTabButton`/`rebuildTabBar`.

```matlab
dock.recomputeLayout();
```

---

#### reapplyTheme()

Re-apply the theme to the dock figure background, re-style all tab/undock/close buttons, update panel backgrounds, and propagate the theme to every tab's FastPlotFigure (calling `reapplyTheme` on rendered figures).

```matlab
dock.Theme = FastPlotTheme('scientific');
dock.reapplyTheme();
```

---

#### delete()

Clean up the dock: stop live mode on every tab, delete the shared toolbar, and close the figure window. Called automatically when the object is destroyed.

---

### Usage Example -- Lazy Rendering

```matlab
dock = FastPlotDock('Theme', 'dark', 'Name', 'Plant Analysis');

% Tab 1: Overview dashboard
fig1 = FastPlotFigure(2, 2, 'Theme', 'dark');
fp = fig1.tile(1); fp.addLine(x, sin(x), 'DisplayName', 'P1');
fp = fig1.tile(2); fp.addLine(x, cos(x), 'DisplayName', 'T1');
fp = fig1.tile(3); fp.addLine(x, randn(size(x)), 'DisplayName', 'V1');
fp = fig1.tile(4); fp.addLine(x, sin(3*x), 'DisplayName', 'F1');
dock.addTab(fig1, 'Overview');

% Tab 2: Detail view
fig2 = FastPlotFigure(3, 1, 'Theme', 'dark');
fp = fig2.tile(1); fp.addLine(x, sin(x), 'DisplayName', 'Pressure Detail');
fp = fig2.tile(2); fp.addLine(x, cos(x), 'DisplayName', 'Temp Detail');
fp = fig2.tile(3); fp.addLine(x, randn(size(x)), 'DisplayName', 'Vib Detail');
dock.addTab(fig2, 'Details');

dock.render();      % Lazy: only first tab rendered
dock.selectTab(2);  % Renders tab 2 on demand
```

### Usage Example -- Eager Rendering

```matlab
dock = FastPlotDock('Theme', 'dark', 'Name', 'Plant Analysis');
dock.addTab(fig1, 'Overview');
dock.addTab(fig2, 'Details');
dock.renderAll();   % Render all tabs eagerly with progress display
dock.selectTab(1);  % Instant switch (already rendered)
```

---

## FastPlotToolbar

Interactive toolbar that attaches to a FastPlot or FastPlotFigure. Provides data cursor, crosshair, grid/legend toggles, Y-axis autoscale, PNG export, live mode controls, metadata display, violation markers toggle, and a theme selector popup. Integrates with MATLAB's built-in `datacursormode` for enhanced tooltips.

**Superclass:** `handle`

### Constructor

```matlab
tb = FastPlotToolbar(fp);     % Single FastPlot
tb = FastPlotToolbar(fig);    % FastPlotFigure (all tiles)
```

**Input:**
- `target` -- a FastPlot or FastPlotFigure instance

**Errors:** `FastPlotToolbar:invalidTarget` if target is neither FastPlot nor FastPlotFigure.

**Notes:** When used with a FastPlotDock, the dock creates the toolbar automatically and rebinds it on tab switch. The toolbar is not constructed directly with a dock target.

### Public Properties (read-only)

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `MetadataEnabled` | logical | `false` | Whether metadata fields are shown in data cursor tooltips |

### Private Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Target` | FastPlot or FastPlotFigure | *(from constructor)* | The bound target |
| `hFigure` | handle | *(resolved)* | Figure handle |
| `hToolbar` | handle | *(created)* | `uitoolbar` handle |
| `FastPlots` | cell | `{}` | Cell array of all managed FastPlot instances |
| `Mode` | char | `'none'` | Current interactive mode: `'none'`, `'cursor'`, or `'crosshair'` |
| `hCursorBtn` | handle | `[]` | `uitoggletool` handle for data cursor |
| `hCrosshairBtn` | handle | `[]` | `uitoggletool` handle for crosshair |
| `hCrosshairH` | handle | `[]` | Horizontal crosshair line handle |
| `hCrosshairV` | handle | `[]` | Vertical crosshair line handle |
| `hCrosshairTxt` | handle | `[]` | Crosshair coordinate text annotation |
| `hCursorDot` | handle | `[]` | Data cursor marker dot handle |
| `hCursorTxt` | handle | `[]` | Data cursor text box handle |
| `SavedCallbacks` | struct | `struct()` | Saved figure callbacks to restore on mode exit |
| `hLiveBtn` | handle | `[]` | `uitoggletool` handle for live mode |
| `hRefreshBtn` | handle | `[]` | `uipushtool` handle for refresh |
| `hMetadataBtn` | handle | `[]` | `uitoggletool` handle for metadata |
| `hThemeBtn` | handle | `[]` | `uipushtool` handle for theme selector |
| `hViolationsBtn` | handle | `[]` | `uitoggletool` handle for violations toggle |

### Toolbar Buttons

| Button | Type | Tooltip | Description |
|--------|------|---------|-------------|
| Data Cursor | uitoggletool | `'Data Cursor'` | Click to snap cursor to nearest data point. Shows value readout with line color marker. Disables zoom while active. |
| Crosshair | uitoggletool | `'Crosshair'` | Hover tracking with horizontal/vertical lines and coordinate display. Disables zoom while active. |
| Grid | uipushtool | `'Toggle Grid'` | Toggle grid lines on/off. Targets the axes under the mouse, or all axes if mouse is outside. |
| Legend | uipushtool | `'Toggle Legend'` | Toggle legend visibility. Targets the axes under the mouse, or all axes if mouse is outside. |
| Autoscale Y | uipushtool | `'Autoscale Y'` | Fit Y-axis range to visible data (within current X limits, 5% padding). Targets the axes under mouse, or all axes. |
| Export PNG | uipushtool | `'Export PNG'` | Save current view at 150 DPI. Opens a file dialog (`uiputfile`). |
| Refresh | uipushtool | `'Refresh Data'` | Manual one-shot data reload (calls `target.refresh()`). |
| Live Mode | uitoggletool | `'Live Mode'` | Toggle file polling on/off. Restarts with current settings when toggled on. |
| Metadata | uitoggletool | `'Metadata'` | Show/hide metadata fields in data cursor tooltips and MATLAB datacursormode tips. |
| Violations | uitoggletool | `'Toggle Violations'` | Toggle violation marker visibility on all managed FastPlot instances. Default state is `'on'`. |
| Theme | uipushtool | `'Change Theme'` | Opens a modal popup listing all built-in and custom themes. Active theme has a checkmark prefix. Selecting a theme applies it to the target (and parent dock if applicable). |

### Public Methods

#### toggleGrid()

Toggle grid visibility on all managed axes.

```matlab
tb.toggleGrid();
```

---

#### toggleLegend()

Toggle legend visibility on all managed axes.

```matlab
tb.toggleLegend();
```

---

#### autoscaleY()

Fit Y-axis limits to visible data on all managed axes. Uses binary search to find the Y range within the current X limits, with 5% padding.

```matlab
tb.autoscaleY();
```

---

#### exportPNG(filepath)

Save the figure as a PNG image at 150 DPI. If no filepath is provided, opens a file dialog.

```matlab
tb.exportPNG();                    % Opens file dialog
tb.exportPNG('/path/to/out.png');  % Saves directly
```

**Input:**
- `filepath` -- *(optional)* output file path

---

#### setCrosshair(on)

Enable or disable crosshair tracking mode. When enabled, disables zoom and installs mouse-move/click handlers. When disabled, cleans up crosshair graphics and restores previous callbacks.

```matlab
tb.setCrosshair(true);   % Enable crosshair mode
tb.setCrosshair(false);  % Disable crosshair
```

**Input:**
- `on` -- logical

**Notes:** Double-clicking in crosshair mode opens a loupe view on the active tile (calls `fp.openLoupe()`).

---

#### setCursor(on)

Enable or disable data cursor snap mode. When enabled, disables zoom and installs a click handler that snaps to the nearest data point. When disabled, cleans up cursor graphics and restores previous callbacks.

```matlab
tb.setCursor(true);   % Enable data cursor mode
tb.setCursor(false);  % Disable data cursor
```

**Input:**
- `on` -- logical

**Notes:** Double-clicking in cursor mode opens a loupe view on the active tile (calls `fp.openLoupe()`).

---

#### refresh()

Trigger a manual data refresh by calling `target.refresh()`.

```matlab
tb.refresh();
```

---

#### toggleLive()

Toggle live mode on/off. If active, stops polling. If inactive, restarts with current `LiveFile`, `LiveUpdateFcn`, `LiveInterval`, `LiveViewMode`, and metadata settings.

```matlab
tb.toggleLive();
```

---

#### setMetadata(on)

Enable or disable metadata display in data cursor tooltips. Stores the state in figure AppData for dock compatibility and refreshes existing data cursors.

```matlab
tb.setMetadata(true);   % Enable metadata display
tb.setMetadata(false);  % Disable
```

**Input:**
- `on` -- logical

---

#### setViolationsVisible(on)

Toggle violation markers on all managed FastPlot instances. Syncs the toolbar toggle button state.

```matlab
tb.setViolationsVisible(true);   % Show violation markers
tb.setViolationsVisible(false);  % Hide
```

**Input:**
- `on` -- logical

---

#### rebind(target)

Switch the toolbar to a new target without recreating HG objects. Cleans up any active interactive mode, updates target and figure references, collects FastPlot instances, syncs toggle button states (live, violations), and reinstalls the datacursor callback.

```matlab
tb.rebind(newFig);
```

**Input:**
- `target` -- FastPlot or FastPlotFigure instance

---

#### buildCursorLabel(fp, sx, sy, lineIdx)

Build the text label for the data cursor marker. Returns coordinate text, plus metadata fields (separated by `'--------'`) when metadata display is enabled.

```matlab
label = tb.buildCursorLabel(fp, sx, sy, lineIdx);
```

**Inputs:**
- `fp` -- FastPlot instance containing the data
- `sx` -- snapped X coordinate
- `sy` -- snapped Y coordinate
- `lineIdx` -- index of the matched line in `fp.Lines`

**Output:**
- `label` -- formatted string with coordinates and optional metadata

---

#### snapToNearest(fp, xClick, yClick)

Find the closest data point to a click position across all lines in a FastPlot. Uses binary search on X and a normalized distance metric (normalized by current axis ranges).

```matlab
[sx, sy, lineIdx] = tb.snapToNearest(fp, xClick, yClick);
```

**Inputs:**
- `fp` -- FastPlot instance to search
- `xClick` -- X coordinate of click
- `yClick` -- Y coordinate of click

**Outputs:**
- `sx` -- snapped X coordinate (or `[]` if no data)
- `sy` -- snapped Y coordinate (or `[]` if no data)
- `lineIdx` -- index of the closest line (or `[]` if no data)

---

### Static Methods

#### FastPlotToolbar.makeIcon(name)

Generate a 16x16x3 RGB icon for toolbar buttons. Uses a persistent cache to avoid regeneration.

```matlab
icon = FastPlotToolbar.makeIcon('cursor');
```

**Input:**
- `name` -- icon name: `'cursor'`, `'crosshair'`, `'grid'`, `'legend'`, `'autoscale'`, `'export'`, `'refresh'`, `'live'`, `'metadata'`, `'violations'`, or `'theme'`

**Output:**
- `icon` -- 16x16x3 double array (RGB, values 0-1)

---

#### FastPlotToolbar.initIcons()

Pre-warm the icon cache by calling `makeIcon` for all toolbar button names.

```matlab
FastPlotToolbar.initIcons();
```

---

#### FastPlotToolbar.formatX(xVal, xType)

Format an X value based on its type.

```matlab
s = FastPlotToolbar.formatX(xVal, 'datenum');   % 'Jan 01 12:00:00'
s = FastPlotToolbar.formatX(xVal, 'numeric');    % '1234.56'
```

**Inputs:**
- `xVal` -- numeric X value
- `xType` -- `'datenum'` (formats with `datestr`) or `'numeric'` (formats with `sprintf('%.6g', ...)`)

**Output:**
- `s` -- formatted string

---

### Usage Example

```matlab
% Attach toolbar to dashboard
fig = FastPlotFigure(2, 2, 'Theme', 'dark');
fp = fig.tile(1); fp.addLine(x, sin(x), 'DisplayName', 'Signal');
fp = fig.tile(2); fp.addLine(x, cos(x), 'DisplayName', 'Ref');
fig.renderAll();
tb = FastPlotToolbar(fig);

% Programmatic control
tb.toggleGrid();
tb.autoscaleY();
tb.setCrosshair(true);
tb.exportPNG('dashboard.png');
```

---

---

## DashboardEngine

Top-level dashboard orchestrator with a 24-column responsive grid, global time controls, live mode, and JSON persistence. Uses DashboardLayout for positioning, DashboardTheme for styling, and DashboardToolbar for interactive controls. Each widget is a DashboardWidget subclass rendered inside a uipanel.

**Superclass:** `handle`

**Source:** `libs/Dashboard/DashboardEngine.m`

### Constructor

```matlab
d = DashboardEngine('My Dashboard');
d = DashboardEngine('My Dashboard', 'Theme', 'dark', 'LiveInterval', 2);
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | char | `''` | Dashboard display name (shown in title bar) |
| `'Theme'` | char | `'light'` | Theme preset name |
| `'LiveInterval'` | double | `5` | Live refresh interval in seconds |

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | char | `''` | Dashboard display name |
| `Theme` | char | `'light'` | Theme preset name (passed to DashboardTheme) |
| `LiveInterval` | double | `5` | Live mode polling interval in seconds |
| `Widgets` | cell | `{}` | Cell array of DashboardWidget subclass instances |
| `hFigure` | handle | `[]` | Figure handle (created by render) |
| `Layout` | DashboardLayout | *(auto)* | Grid layout manager |
| `Toolbar` | DashboardToolbar | `[]` | Toolbar instance (created by render) |
| `IsLive` | logical | `false` | Whether live mode is active |

### Methods

#### addWidget(type, ...)

Add a widget to the dashboard. The type string determines the widget class. All additional name-value pairs are forwarded to the widget constructor.

```matlab
d.addWidget('fastplot', 'Title', 'Temperature', 'Position', [1 1 12 4], 'Sensor', sTemp);
d.addWidget('number', 'Title', 'Pressure', 'Position', [13 1 6 1], 'Sensor', sPress);
d.addWidget('gauge', 'Title', 'Flow', 'Position', [1 5 8 4], 'Range', [0 100]);
```

| Type | Widget Class | Description |
|------|-------------|-------------|
| `'fastplot'` | FastPlotWidget | Time series plot bound to Sensor, DataStore, inline data, or MAT file |
| `'number'` | NumberWidget | Big number display with trend arrow |
| `'status'` | StatusWidget | Colored dot indicator with sensor value |
| `'text'` | TextWidget | Static text label or section header |
| `'gauge'` | GaugeWidget | Arc/donut/bar/thermometer gauge |
| `'table'` | TableWidget | Tabular data display (uitable) |
| `'rawaxes'` | RawAxesWidget | User-supplied plot function on raw MATLAB axes |
| `'timeline'` | EventTimelineWidget | Event bars on a timeline |

Position is specified as `[col, row, width, height]` in grid units (24-column grid, row 1 = top). Overlap is resolved automatically by pushing widgets down.

#### removeWidget(idx)

Remove the widget at a given index from the Widgets cell array and delete its graphics.

```matlab
d.removeWidget(2);
```

#### render()

Create the figure, toolbar, time panel, layout panels, and render all widgets. If the figure already exists, this is a no-op.

```matlab
d.render();
```

#### startLive() / stopLive()

Start or stop live mode. In live mode, a timer calls `refresh()` on every widget at the configured `LiveInterval`, updates the global time range, and refreshes the time panel.

```matlab
d.startLive();
% ... later
d.stopLive();
```

#### save(filepath)

Serialize the dashboard to a JSON file via DashboardSerializer.

```matlab
d.save('dashboard.json');
```

#### exportScript(filepath)

Generate a readable `.m` script from the current dashboard configuration.

```matlab
d.exportScript('rebuild_dashboard.m');
```

#### setWidgetPosition(idx, pos)

Change the grid position of a widget by index.

```matlab
d.setWidgetPosition(1, [1 1 24 6]);
```

#### rerenderWidgets()

Delete all widget panels and recreate them. Useful after changing positions or themes.

#### updateGlobalTimeRange()

Scan all widgets for data time bounds and update the time control sliders.

#### broadcastTimeRange(tStart, tEnd)

Push a time range to all widgets that have `UseGlobalTime = true`.

#### resetGlobalTime()

Re-attach all widgets to global time control and apply the current slider positions.

### Static Methods

#### DashboardEngine.load(filepath)

Load a dashboard from a JSON file and reconstruct all widgets.

```matlab
d = DashboardEngine.load('dashboard.json');
d.render();
```

Optional name-value pair `'SensorResolver'` accepts a function handle `@(name)` that returns a Sensor object by name, enabling Sensor rebinding on load.

```matlab
d = DashboardEngine.load('dashboard.json', 'SensorResolver', @(n) SensorRegistry.get(n));
```

### Usage Example

```matlab
d = DashboardEngine('Process Monitor');
d.Theme = 'dark';

d.addWidget('fastplot', 'Position', [1 1 16 8], 'Sensor', sTemp);
d.addWidget('number', 'Title', 'Temperature', 'Position', [17 1 8 2], ...
    'Sensor', sTemp, 'Units', 'degF');
d.addWidget('gauge', 'Title', 'Pressure', 'Position', [17 3 8 6], ...
    'Sensor', sPress, 'Range', [0 100], 'Units', 'psi');

d.render();
d.save('my_dashboard.json');
```

---

## DashboardBuilder

Edit mode overlay for the dashboard GUI. Provides drag/resize overlays, a widget palette sidebar, and a properties panel. Activated via the Edit button in DashboardToolbar.

**Superclass:** `handle`

**Source:** `libs/Dashboard/DashboardBuilder.m`

### Constructor

```matlab
builder = DashboardBuilder(engine);
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `engine` | DashboardEngine | The engine instance to edit |

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `IsActive` | logical | `false` | Whether edit mode is currently active |
| `SelectedIdx` | double | `0` | Index of the currently selected widget |

### Methods

#### enterEditMode()

Activate edit mode. Creates palette sidebar, properties panel, and per-widget drag/resize overlays.

```matlab
builder.enterEditMode();
```

#### exitEditMode()

Deactivate edit mode. Removes sidebars, overlays, and restores the layout.

```matlab
builder.exitEditMode();
```

#### addWidget(type)

Add a new widget of the given type via the palette. Finds the next available grid slot and creates the widget.

```matlab
builder.addWidget('number');
```

Available types in the palette: `'fastplot'`, `'number'`, `'status'`, `'text'`, `'gauge'`, `'table'`, `'rawaxes'`, `'timeline'`.

#### selectWidget(idx)

Select a widget by index. Highlights the overlay and populates the properties panel.

#### deleteWidget(idx) / deleteSelected()

Remove a widget by index or remove the currently selected widget.

#### applyProperties()

Apply changes from the properties panel (title, position, axis labels, data source) to the selected widget and re-layout.

### Edit Mode Features

- **Palette sidebar** (left): click buttons to add new widgets
- **Properties panel** (right): edit title, position (col/row/width/height), axis labels, and data source (None/Sensor/MAT File/Static)
- **Drag handles**: drag widgets to reposition them on the grid
- **Resize handles**: resize widgets by dragging the bottom-right corner
- **Ghost preview**: translucent rectangle shows the target position during drag

---

## DashboardWidget (Base Class)

Abstract base class for all dashboard widgets.

**Superclass:** `handle`

**Source:** `libs/Dashboard/DashboardWidget.m`

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Title` | char | `''` | Widget title displayed in header |
| `Position` | 1x4 double | `[1 1 6 2]` | `[col, row, width, height]` in grid units |
| `ThemeOverride` | struct | `struct()` | Per-widget theme overrides (merged on top of dashboard theme) |
| `UseGlobalTime` | logical | `true` | Whether this widget responds to global time controls |
| `Description` | char | `''` | Optional tooltip text |
| `SensorObj` | Sensor or `[]` | `[]` | Sensor object for data binding |
| `Type` | char | *(dependent)* | Widget type string (from `getType()`) |

### Abstract Methods

All subclasses must implement:

| Method | Description |
|--------|-------------|
| `render(parentPanel)` | Create graphics objects inside the panel |
| `refresh()` | Update data/display (called by live timer) |
| `configure()` | Open properties UI for edit mode |
| `getType()` | Return widget type string |

### Shared Methods

| Method | Description |
|--------|-------------|
| `toStruct()` | Serialize widget to a struct for JSON export |
| `setTimeRange(tStart, tEnd)` | Override in subclasses for global time |
| `getTimeRange()` | Override in subclasses to report data bounds |

---

## FastPlotWidget

Dashboard widget wrapping a FastPlot instance. Supports Sensor binding, DataStore binding, inline data, and MAT file loading.

**Source:** `libs/Dashboard/FastPlotWidget.m`

### Constructor

```matlab
w = FastPlotWidget('Sensor', sensorObj);
w = FastPlotWidget('DataStore', dsObj);
w = FastPlotWidget('XData', x, 'YData', y);
w = FastPlotWidget('File', 'data.mat', 'XVar', 'x', 'YVar', 'y');
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `SensorObj` | Sensor | `[]` | Sensor for data binding (thresholds apply automatically) |
| `DataStoreObj` | FastPlotDataStore | `[]` | Disk-backed data store |
| `XData` | double | `[]` | Inline X data |
| `YData` | double | `[]` | Inline Y data |
| `File` | char | `''` | Path to MAT file |
| `XVar` | char | `''` | X variable name in MAT file |
| `YVar` | char | `''` | Y variable name in MAT file |
| `XLabel` | char | `''` | X-axis label (auto-set from Sensor) |
| `YLabel` | char | `''` | Y-axis label (auto-set from Sensor) |
| `Thresholds` | char | `'auto'` | Threshold display mode |

Default position: `[1 1 12 3]`.

Responds to global time via `setTimeRange()` (sets xlim). Manual zoom/pan detaches from global time automatically.

---

## GaugeWidget

Gauge with arc, donut, bar, and thermometer display styles.

**Source:** `libs/Dashboard/GaugeWidget.m`

### Constructor

```matlab
w = GaugeWidget('Title', 'Pressure', 'ValueFcn', @() getPressure(), ...
    'Range', [0 100], 'Units', 'bar');
w = GaugeWidget('Sensor', mySensor, 'Style', 'donut');
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ValueFcn` | function_handle | `[]` | Callback returning a scalar value |
| `Range` | 1x2 double | `[0 100]` | Display range `[min max]` (auto-derived from Sensor thresholds if bound) |
| `Units` | char | `''` | Unit label (auto-derived from Sensor if bound) |
| `StaticValue` | double | `[]` | Fixed value (no callback needed) |
| `Style` | char | `'arc'` | Display style: `'arc'`, `'donut'`, `'bar'`, `'thermometer'` |
| `SensorObj` | Sensor | `[]` | Sensor binding (uses `Y(end)` as current value) |

Default position: `[1 1 6 4]`.

Data priority: SensorObj > ValueFcn > StaticValue.

Color is derived from Sensor threshold rules when bound, otherwise uses fractional position in range.

---

## NumberWidget

Big number display with label and trend indicator.

**Source:** `libs/Dashboard/NumberWidget.m`

### Constructor

```matlab
w = NumberWidget('Title', 'Temp', 'ValueFcn', @() readTemp(), 'Units', 'degC');
w = NumberWidget('Sensor', mySensor, 'Units', 'psi', 'Format', '%.0f');
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `ValueFcn` | function_handle | `[]` | Callback returning scalar or struct with `value`, `unit`, `trend` fields |
| `Units` | char | `''` | Unit label string (auto-derived from Sensor) |
| `Format` | char | `'%.1f'` | sprintf format string |
| `StaticValue` | double | `[]` | Fixed value |
| `SensorObj` | Sensor | `[]` | Sensor binding (uses `Y(end)`, computes trend from recent data) |

Default position: `[1 1 6 1]`.

Layout: horizontal `[Title | Value+Trend | Units]` with adaptive font sizes based on panel height.

---

## StatusWidget

Colored dot indicator showing sensor health.

**Source:** `libs/Dashboard/StatusWidget.m`

### Constructor

```matlab
w = StatusWidget('Sensor', sensorObj);
w = StatusWidget('Title', 'Pump 1', 'StatusFcn', @() 'ok');
w = StatusWidget('Title', 'Valve', 'StaticStatus', 'warning');
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `StatusFcn` | function_handle | `[]` | Callback returning `'ok'`, `'warning'`, or `'alarm'` |
| `StaticStatus` | char | `''` | Fixed status string |
| `SensorObj` | Sensor | `[]` | Sensor binding (status derived from threshold rules) |

Default position: `[1 1 4 1]`.

When Sensor-bound, status is automatically derived by checking the latest data point against all threshold rules. The dot color reflects the worst violation (green=ok, amber=warning, red=alarm).

---

## TextWidget

Static text label or section header.

**Source:** `libs/Dashboard/TextWidget.m`

### Constructor

```matlab
w = TextWidget('Title', 'Section A', 'Content', 'Description text');
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Content` | char | `''` | Body text |
| `FontSize` | double | `0` | Font size (0 = auto from panel height) |
| `Alignment` | char | `'left'` | Text alignment: `'left'`, `'center'`, `'right'` |

Default position: `[1 1 6 1]`.

---

## TableWidget

Tabular data display using uitable.

**Source:** `libs/Dashboard/TableWidget.m`

### Constructor

```matlab
w = TableWidget('Title', 'Data', 'DataFcn', @() getData());
w = TableWidget('Title', 'Static', 'Data', {{'A',1;'B',2}}, 'ColumnNames', {'Name','Value'});
w = TableWidget('Sensor', sensorObj);
w = TableWidget('Sensor', sensorObj, 'Mode', 'events', 'EventStoreObj', store);
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `DataFcn` | function_handle | `[]` | Callback returning cell array of table data |
| `Data` | cell | `{}` | Static table data |
| `ColumnNames` | cell | `{}` | Column header names |
| `Mode` | char | `'data'` | `'data'` (sensor X/Y rows) or `'events'` (event log rows) |
| `N` | double | `10` | Number of rows to display |
| `EventStoreObj` | EventStore | `[]` | EventStore for event mode |
| `SensorObj` | Sensor | `[]` | Sensor binding (last N data rows) |

Default position: `[1 1 8 2]`.

---

## RawAxesWidget

User-supplied plot function on raw MATLAB axes.

**Source:** `libs/Dashboard/RawAxesWidget.m`

### Constructor

```matlab
w = RawAxesWidget('Title', 'Histogram', ...
    'PlotFcn', @(ax) histogram(ax, randn(1,1000)));
w = RawAxesWidget('Sensor', sensorObj, ...
    'PlotFcn', @(ax, sensor) plot(ax, sensor.X, sensor.Y));
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `PlotFcn` | function_handle | `[]` | Plot function: `@(ax)`, `@(ax, sensor)`, or `@(ax, sensor, tRange)` |
| `DataRangeFcn` | function_handle | `[]` | `@()` returning `[tMin tMax]` for global time range detection |
| `SensorObj` | Sensor | `[]` | Sensor binding (passed to PlotFcn) |

Default position: `[1 1 8 2]`.

When bound to a Sensor, the `PlotFcn` receives `(ax, sensor)` or `(ax, sensor, timeRange)` depending on its nargin. Without a Sensor, it receives `(ax)` or `(ax, timeRange)`.

---

## EventTimelineWidget

Displays events as colored bars on a horizontal timeline with sensor lanes.

**Source:** `libs/Dashboard/EventTimelineWidget.m`

### Constructor

```matlab
w = EventTimelineWidget('Title', 'Events', 'EventStoreObj', store);
w = EventTimelineWidget('Title', 'Events', 'EventFcn', @() getEvents());
w = EventTimelineWidget('Title', 'Events', 'Events', eventArray);
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `EventStoreObj` | EventStore | `[]` | EventStore handle (primary data source) |
| `Events` | struct array or Event array | `[]` | Static events |
| `EventFcn` | function_handle | `[]` | Callback returning events |
| `FilterSensors` | cell | `{}` | Cell array of sensor names to filter |
| `ColorSource` | char | `'event'` | `'event'` (use event color field) or `'theme'` (use theme colors) |

Default position: `[1 1 24 2]` (full width).

Events must be a struct array with fields: `startTime`, `endTime`, `label`, `color` (optional). When bound to EventStoreObj, Event objects are automatically converted to the struct format. When static Event objects are provided, they are also auto-converted.

Data source priority: EventStoreObj > EventFcn > Events (static).

---

## DashboardSerializer

JSON load/save and `.m` script export for dashboard configurations.

**Source:** `libs/Dashboard/DashboardSerializer.m`

### Static Methods

#### save(config, filepath)

Write a dashboard config struct to a JSON file.

```matlab
config = DashboardSerializer.widgetsToConfig(name, theme, liveInterval, widgets);
DashboardSerializer.save(config, filepath);
```

#### load(filepath)

Read a dashboard config from a JSON file. Returns a struct with fields: `name`, `theme`, `liveInterval`, `grid`, `widgets`.

```matlab
config = DashboardSerializer.load('dashboard.json');
```

#### widgetsToConfig(name, theme, liveInterval, widgets)

Build a config struct from widget objects. Each widget is serialized via its `toStruct()` method.

```matlab
config = DashboardSerializer.widgetsToConfig('My Dashboard', 'dark', 5, widgets);
```

#### configToWidgets(config, resolver)

Create widget objects from a config struct. Optional `resolver` is a function handle `@(name)` that returns a Sensor object by name.

```matlab
widgets = DashboardSerializer.configToWidgets(config);
widgets = DashboardSerializer.configToWidgets(config, @(n) SensorRegistry.get(n));
```

#### exportScript(config, filepath)

Generate a readable `.m` script that rebuilds the dashboard from the config.

```matlab
DashboardSerializer.exportScript(config, 'rebuild.m');
```

---

## DashboardLayout

Manages 24-column responsive grid positioning with scrollable canvas.

**Source:** `libs/Dashboard/DashboardLayout.m`

### Constructor

```matlab
layout = DashboardLayout();
```

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Columns` | double | `24` | Number of grid columns |
| `TotalRows` | double | `4` | Total number of rows (auto-calculated from widgets) |
| `ContentArea` | 1x4 double | `[0 0 1 1]` | Normalized content area `[x y w h]` |
| `Padding` | 1x4 double | `[0.02 0.02 0.02 0.02]` | Edge padding `[left bottom right top]` |
| `GapH` | double | `0.008` | Horizontal gap between cells |
| `GapV` | double | `0.015` | Vertical gap between cells |
| `RowHeight` | double | `0.22` | Height of one grid row (auto-tuned to square cells) |
| `ScrollbarWidth` | double | `0.015` | Width of the scrollbar when needed |

### Methods

| Method | Description |
|--------|-------------|
| `computePosition(gridPos)` | Convert `[col row width height]` to normalized canvas coordinates |
| `createPanels(hFigure, widgets, theme)` | Create viewport, canvas, scrollbar, and widget panels |
| `resolveOverlap(pos, existingPositions)` | Push a new widget down to avoid overlap |
| `calculateMaxRow(widgets)` | Find the maximum row extent |
| `overlaps(posA, posB)` | Check if two grid positions overlap |

When content exceeds the viewport height, a scrollbar is automatically created and mouse wheel scrolling is enabled.

---

## DashboardTheme

Returns a theme struct with all FastPlotTheme fields plus dashboard-specific styling.

**Source:** `libs/Dashboard/DashboardTheme.m` (function, not a class)

### Usage

```matlab
theme = DashboardTheme();              % default preset
theme = DashboardTheme('dark');        % named preset
theme = DashboardTheme('dark', 'DashboardBackground', [0.1 0.1 0.2]);
```

### Dashboard-Specific Fields

| Field | Type | Description |
|-------|------|-------------|
| `DashboardBackground` | 1x3 double | Figure background color |
| `WidgetBackground` | 1x3 double | Widget panel background |
| `WidgetBorderColor` | 1x3 double | Widget border color |
| `WidgetBorderWidth` | double | Widget border width (default 1) |
| `ToolbarBackground` | 1x3 double | Toolbar background color |
| `ToolbarFontColor` | 1x3 double | Toolbar text color |
| `DragHandleColor` | 1x3 double | Edit mode drag handle color |
| `DropZoneColor` | 1x3 double | Edit mode drop zone color |
| `GridLineColor` | 1x3 double | Edit mode grid overlay color |
| `HeaderFontSize` | double | Dashboard header font size (14) |
| `WidgetTitleFontSize` | double | Widget title font size (11) |
| `StatusOkColor` | 1x3 double | Green `[0.31 0.80 0.64]` |
| `StatusWarnColor` | 1x3 double | Amber `[0.91 0.63 0.27]` |
| `StatusAlarmColor` | 1x3 double | Red `[0.91 0.27 0.38]` |
| `GaugeArcWidth` | double | Gauge arc line width (8) |
| `KpiFontSize` | double | KPI/number font size (28) |

Supported presets: `'default'`, `'dark'`, `'light'`, `'industrial'`, `'scientific'`, `'ocean'`.

---

## DashboardToolbar

Global toolbar for dashboard controls. Sits at the top of the dashboard figure.

**Source:** `libs/Dashboard/DashboardToolbar.m`

### Constructor

```matlab
toolbar = DashboardToolbar(engine, hFigure, theme);
```

Created automatically by `DashboardEngine.render()`.

### Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Height` | double | `0.04` | Normalized height of the toolbar |
| `Engine` | DashboardEngine | *(from constructor)* | The engine this toolbar controls |
| `Builder` | DashboardBuilder | `[]` | Builder instance (created on first Edit click) |

### Toolbar Controls

| Control | Type | Description |
|---------|------|-------------|
| Title | edit text | Editable dashboard name (updates `Engine.Name`) |
| Sync | pushbutton | Reset all widgets to global time range |
| Live | togglebutton | Toggle live mode on/off |
| Edit | pushbutton | Enter/exit edit mode (toggles DashboardBuilder) |
| Save | pushbutton | Save dashboard to JSON (opens file dialog) |
| Export | pushbutton | Export as `.m` script (opens file dialog) |
| Last update | text | Shows timestamp of last live update |

### Methods

| Method | Description |
|--------|-------------|
| `setLastUpdateTime(t)` | Update the last-update label with a datenum timestamp |
| `getContentArea()` | Return the content area below the toolbar |

---

## See Also

- [[API Reference: FastPlot]] -- Core plotting class
- [[API Reference: Themes]] -- Theme presets and customization
- [[API Reference: Sensors]] -- Sensor configuration and registry
- [[Dashboard Engine Guide]] -- Step-by-step guide to building dashboards
