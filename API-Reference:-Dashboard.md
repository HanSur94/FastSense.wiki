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

## See Also

- [[API Reference: FastPlot]] -- Core plotting class
- [[API Reference: Themes]] -- Theme presets and customization
- [[API Reference: Sensors]] -- Sensor configuration and registry
