# API Reference: Dashboard

Layout and interaction classes for multi-panel dashboards.

## FastPlotFigure

Multi-panel tiled layout manager with tile spanning and per-tile theming.

### Constructor

```matlab
fig = FastPlotFigure(rows, cols);
fig = FastPlotFigure(rows, cols, 'Theme', 'dark');
fig = FastPlotFigure(rows, cols, 'Name', 'My Dashboard', 'Position', [100 100 1400 800]);
fig = FastPlotFigure(rows, cols, 'ParentFigure', existingFigHandle);
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| ShowProgress | logical | Console progress bar toggle |
| hFigure | handle | Underlying figure handle |
| Theme | struct | Figure-level theme |

### Methods

| Method | Description |
|--------|-------------|
| `fp = fig.tile(n)` | Get or create FastPlot for tile n |
| `fig.setTileSpan(n, [rows cols])` | Tile n spans multiple rows/cols |
| `fig.setTileTheme(n, themeStruct)` | Per-tile theme override |
| `fig.tileTitle(n, 'Title')` | Set tile title |
| `fig.tileXLabel(n, 'X Label')` | Set tile X label |
| `fig.tileYLabel(n, 'Y Label')` | Set tile Y label |
| `fig.renderAll()` | Render all tiles |
| `fig.render()` | Alias for renderAll |

### Example

```matlab
fig = FastPlotFigure(2, 2, 'Theme', 'dark', 'Name', 'Dashboard');
fig.setTileSpan(1, [1 2]);  % top tile spans both columns

fp1 = fig.tile(1);
fp1.addLine(x, pressure, 'DisplayName', 'Pressure');
fp1.addBand(85, 95, 'FaceColor', [1 0.3 0.3], 'FaceAlpha', 0.15);
fig.tileTitle(1, 'Pressure Monitor');

fp2 = fig.tile(2);
fp2.addLine(x, temperature, 'DisplayName', 'Temperature');
fig.tileTitle(2, 'Temperature');

fp3 = fig.tile(3);
fp3.addLine(x, vibration, 'DisplayName', 'Vibration');
fig.tileTitle(3, 'Vibration');

fig.renderAll();
```

---

## FastPlotDock

Tabbed container for multiple FastPlotFigure dashboards.

### Constructor

```matlab
dock = FastPlotDock();
dock = FastPlotDock('Theme', 'dark', 'Name', 'Analysis Hub', 'Position', [50 50 1400 800]);
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| ShowProgress | logical | Console progress bar toggle |
| hFigure | handle | Underlying figure handle |
| Theme | struct | Dock-level theme |

### Methods

| Method | Description |
|--------|-------------|
| `dock.addTab(fig, 'Tab Name')` | Register a FastPlotFigure tab |
| `dock.render()` | Render all tabs, create tab bar |
| `dock.selectTab(n)` | Switch to tab n |
| `dock.renderAll()` | Eager render of all tabs |
| `dock.recomputeLayout()` | Recalculate positions on resize |

### Example

```matlab
dock = FastPlotDock('Theme', 'dark', 'Name', 'Analysis Hub');

fig1 = FastPlotFigure(2, 2, 'Theme', 'dark');
% ... add lines to fig1 tiles ...
dock.addTab(fig1, 'Overview');

fig2 = FastPlotFigure(3, 1, 'Theme', 'dark');
% ... add lines to fig2 tiles ...
dock.addTab(fig2, 'Details');

dock.render();
dock.selectTab(1);
```

---

## FastPlotToolbar

Interactive toolbar with data cursor, crosshair, and utilities.

### Constructor

```matlab
tb = FastPlotToolbar(fp);     % Attach to single FastPlot
tb = FastPlotToolbar(fig);    % Attach to FastPlotFigure
tb = FastPlotToolbar(dock);   % Attach to FastPlotDock
```

### Programmatic Methods

| Method | Description |
|--------|-------------|
| `tb.toggleGrid()` | Toggle grid on all axes |
| `tb.toggleLegend()` | Toggle legend on all axes |
| `tb.autoscaleY()` | Fit Y to visible X range |
| `tb.exportPNG('out.png')` | Export at 150 DPI |
| `tb.setCrosshair(true/false)` | Enable/disable crosshair mode |
| `tb.setCursor(true/false)` | Enable/disable data cursor mode |

### Toolbar Buttons

- **Data Cursor** -- click to snap cursor to nearest data point with value readout
- **Crosshair** -- hover tracking with coordinate display
- **Toggle Grid** -- show/hide grid lines
- **Toggle Legend** -- show/hide legend
- **Autoscale Y** -- fit Y range to visible data
- **Export PNG** -- save current view at 150 DPI
- **Refresh Data** -- re-load and redraw
- **Live Mode** -- toggle file polling
- **Violations** -- toggle violation marker visibility
