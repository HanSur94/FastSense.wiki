# Configuration

FastSense is a configuration-light library designed for immediate use without complex setup. However, several **optional** runtime parameters allow users to customize behavior, performance, and appearance.

## Configuration Overview

FastSense provides configuration at three levels:

1. **Global defaults** — Set once per MATLAB session via `FastSenseDefaults()`
2. **Figure/Grid level** — Applied to all tiles in a FastSenseGrid or dock
3. **Per-tile/Per-plot level** — Individual FastSense instance overrides

All configuration uses **name-value pairs** and hierarchical merging, with lower levels (per-tile) taking precedence over higher levels (global).

---

## Global Configuration: `FastSenseDefaults()`

Returns a struct of project-wide settings applied to all new FastSense instances.

### Structure

```matlab
defaults = FastSenseDefaults();

% Theme & appearance
defaults.Theme = 'default'          % char: preset name or 'custom'
defaults.ColorPalette = 'vibrant'   % char: 'vibrant'|'muted'|'colorblind'
defaults.CustomThemePath = ''       % char: directory of custom .m theme files

% Performance
defaults.DownsampleMethod = 'auto'  % char: 'minmax'|'lttb'|'auto'
defaults.MaxLiveUpdateHz = 30       % double: max redraw frequency during live mode
defaults.ShowProgress = true        % logical: display ConsoleProgressBar during batch ops
defaults.DeferDraw = false          % logical: skip drawnow() during render for speed
defaults.UseMex = true              % logical: use compiled MEX if available

% Memory & storage
defaults.MemoryLimit = 50e6         % double: bytes; exceeding triggers disk storage
defaults.PyramidReductionFactor = 100 % double: downsampling ratio between pyramid levels

% Live mode
defaults.LivePollingInterval = 5    % double: seconds between .mat file polls
defaults.LiveViewMode = 'follow'    % char: 'preserve'|'follow'|'reset'

% Axis scaling
defaults.YAxisScale = 'linear'      % char: 'linear'|'log'|'symlog'
defaults.XAxisType = 'numeric'      % char: 'numeric'|'datenum'|'duration'

% Dashboard/Grid layout
defaults.TileGapX = 0.02            % double: normalized gap between tile columns
defaults.TileGapY = 0.02            % double: normalized gap between tile rows
defaults.TileEdgePadding = 0.05     % double: normalized margin around tile grid

% Navigator overlay (for SensorDetailPlot)
defaults.NavigatorHeight = 0.25     % double: normalized height of navigator panel
defaults.NavigatorVisible = true    % logical: show navigator by default

% Verbosity
defaults.Verbose = false            % logical: print detailed status messages
```

### Usage

```matlab
% Set global defaults (persists for session)
FastSenseDefaults('Theme', 'dark', 'DownsampleMethod', 'lttb', 'UseMex', false);

% Retrieve current defaults
d = FastSenseDefaults();
disp(d.Theme);  % 'dark'

% Reset to built-in factory defaults
clearDefaultsCache();
```

### Precedence Rules

1. **Per-tile/Per-plot** (highest priority) — `FastSense(..., 'Theme', 'light')` overrides everything
2. **Figure/Grid level** — `fig.setTheme('dark')` on FastSenseGrid
3. **Global defaults** — `FastSenseDefaults('Theme', 'dark')`
4. **Factory defaults** (lowest) — Hardcoded in source

---

## Figure-Level Configuration: FastSenseGrid

The `FastSenseGrid` class provides configuration for all tiles in a grid.

### Constructor Parameters

```matlab
fig = FastSenseGrid(rows, cols, ...
    'Theme', 'dark', ...
    'ColorPalette', 'vibrant', ...
    'TileGapX', 0.03, ...
    'TileGapY', 0.03, ...
    'TileEdgePadding', 0.05, ...
    'DownsampleMethod', 'auto', ...
    'ShowProgress', false);
```

### Key Methods

```matlab
% Theme control
fig.setTheme('scientific');                    % Apply to all tiles
fig.setTileTheme(2, 'light');                  % Override single tile

% Performance tuning
fig.setDownsampleMethod('minmax');
fig.setLivePollingInterval(2);                 % 2 seconds between polls

% Layout adjustment
fig.setTileSpan(1, [1 1 2 2]);                % Span tile 1 across 2×2 grid cells
fig.setTileLabel(1, 'Temperature Monitor');

% Live mode
fig.startLive('PollingInterval', 3);
fig.stopLive();
```

---

## Per-Plot Configuration: FastSense

Individual `FastSense` instances accept extensive name-value options at construction and via property setters.

### Constructor

```matlab
fp = FastSense(...
    'Theme', 'dark', ...
    'FigureHandle', fig, ...
    'AxesHandle', ax, ...
    'DownsampleMethod', 'lttb', ...
    'StorageMode', 'auto', ...
    'YAxisScale', 'log', ...
    'MaxLiveUpdateHz', 20, ...
    'ShowProgress', true, ...
    'Visible', 'on');
```

### Key Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `Theme` | char | `'default'` | Preset name or custom struct |
| `DownsampleMethod` | char | `'auto'` | `'minmax'` \| `'lttb'` \| `'auto'` |
| `StorageMode` | char | `'auto'` | `'memory'` \| `'disk'` \| `'auto'` |
| `MemoryLimit` | double | `50e6` | Byte limit before disk offload |
| `YAxisScale` | char | `'linear'` | `'linear'` \| `'log'` \| `'symlog'` |
| `XAxisType` | char | `'numeric'` | `'numeric'` \| `'datenum'` |
| `ViewMode` | char | `'preserve'` | `'preserve'` \| `'follow'` \| `'reset'` (live mode) |
| `ShowProgress` | logical | `true` | Display progress bar during batch operations |
| `DeferDraw` | logical | `false` | Skip `drawnow()` during batch render |

### Example

```matlab
fp = FastSense('Theme', 'scientific', 'StorageMode', 'disk', 'MemoryLimit', 100e6);

% Modify after construction
fp.setScale('log');                    % Log Y-axis
fp.setDownsampleMethod('minmax');

% Query current state
scale = fp.getScale();
method = fp.getDownsampleMethod();
```

---

## Theme Configuration

Themes control colors, fonts, line widths, grid styling, and violation marker appearance.

### Built-In Presets

```matlab
% All equivalent:
fp = FastSense('Theme', 'dark');
fp = FastSense('Theme', FastSenseTheme('dark'));
fp = FastSense('Theme', struct('Name', 'dark'));
```

**Available presets:**
- `'default'` — Professional neutral
- `'dark'` — Dark background (AMOLED-friendly)
- `'light'` — Light background
- `'industrial'` — Engineering aesthetic (grays, bold grid)
- `'scientific'` — Publication-ready (serif fonts, minimal grid)
- `'ocean'` — Cool blues and teals

### Color Palettes

Applied to automatic line coloring:

```matlab
fp = FastSense('Theme', 'dark', 'ColorPalette', 'colorblind');
```

**Palettes:**
- `'vibrant'` — High-contrast, 8 colors (default)
- `'muted'` — Desaturated, 10 colors
- `'colorblind'` — Deuteranopia-safe, 8 colors

### Custom Themes

Define your own theme as a `.m` file returning a struct:

```matlab
% File: my_themes/corporate.m
function theme = corporate()
    theme = FastSenseTheme('dark');  % Start from preset
    theme.LineColorPalette = [
        0.2 0.6 0.9;  % Custom blue
        0.9 0.2 0.2;  % Custom red
        0.2 0.9 0.2;  % Custom green
    ];
    theme.FigureBackgroundColor = [0.95 0.95 0.95];
    theme.AxesLabelFontSize = 14;
    theme.TitleFontSize = 16;
end

% Use in FastSense
fp = FastSense('Theme', 'corporate');
```

### Runtime Theme Switching

```matlab
% Reapply theme to rendered plot
fp.reapplyTheme('light');

% Globally reapply to all open figures
reapplyTheme(gcf, 'light');

% Inspect current theme
t = fp.getTheme();
disp(t.LineColorPalette);
```

---

## Performance Tuning

### Downsampling Method Selection

```matlab
% Auto-select per zoom level (recommended)
fp.setDownsampleMethod('auto');     % MinMax at 50%+ zoom, LTTB at deep zoom

% Force MinMax (fast, preserves peaks)
fp.setDownsampleMethod('minmax');

% Force LTTB (slower, preserves shape)
fp.setDownsampleMethod('lttb');
```

### Memory Management

```matlab
% Configure memory limit
fp.MemoryLimit = 100e6;             % 100 MB threshold

% Manually trigger disk storage
fp.toDisk();

% Return to memory
fp.toMemory();

% Check current mode
mode = fp.StorageMode;              % 'memory' or 'disk'
```

### Live Mode Frequency

```matlab
% Limit update rate to avoid over-rendering
fp.MaxLiveUpdateHz = 20;            % Max 20 redraws per second

% Or via grid-level configuration
fig.setLivePollingInterval(2);      % Poll .mat file every 2 seconds
```

---

## Dashboard Configuration

The `DashboardEngine` class manages multi-widget dashboards with additional configuration options.

### Constructor

```matlab
d = DashboardEngine('Name', 'Process Monitor', ...
    'Theme', 'industrial', ...
    'GridColumns', 24, ...
    'ToolbarVisible', true, ...
    'EditMode', false);
```

### Key Configuration Methods

```matlab
% Theme and appearance
d.setTheme('dark');
d.setTitle('My Dashboard');

% Widget management
d.addWidget('fastsense', 'Title', 'Pressure', ...
    'GridPosition', [1 1 6 2], 'Sensor', sensor_obj);

% Multi-page setup
d.addPage('Overview');
d.addPage('Details');
d.switchPage(1);

% Live mode
d.startLive('Interval', 5);         % 5-second polling

% Serialization
d.save('my_dashboard.json');
d.load('my_dashboard.json');

% Export
d.exportScript('my_dashboard.m');   % Save as .m function
d.exportImage('dashboard.png');     % Export as PNG

% Toolbar & info
d.setTitle('My Dashboard');
d.setInfoFile('dashboard_help.md'); % Link Markdown documentation
```

---

## Environment Variables

FastSense respects the following environment variables for CI/testing:

```bash
# Skip MEX compilation (use pure MATLAB)
export FASTSENSE_SKIP_BUILD=1

# Override default theme
export FASTSENSE_THEME=dark

# Disable progress bars (non-interactive environments)
export FASTSENSE_SHOW_PROGRESS=0

# Set memory limit (bytes)
export FASTSENSE_MEMORY_LIMIT=100000000

# Run in Octave compatibility mode
export FASTSENSE_OCTAVE_MODE=1
```

---

## Example: Complete Configuration

```matlab
% Global session defaults
FastSenseDefaults(...
    'Theme', 'dark', ...
    'DownsampleMethod', 'auto', ...
    'ShowProgress', true, ...
    'LivePollingInterval', 5);

% Create grid with custom layout
fig = FastSenseGrid(2, 2, 'Theme', 'dark', 'TileGapX', 0.05);

% Configure tile 1 with per-tile overrides
fp1 = fig.tile(1);
fp1.addLine(x, y1, 'DisplayName', 'Sensor A');
fp1.setDownsampleMethod('minmax');
fp1.setScale('log');
fig.setTileTheme(1, 'scientific');

% Configure tile 2 with different theme
fp2 = fig.tile(2);
fp2.addLine(x, y2, 'DisplayName', 'Sensor B');
fig.setTileTheme(2, 'light');

% Apply global theme to remaining tiles (default)
fig.setTheme('dark');

% Render and enable live mode
fig.renderAll();
fig.startLive('PollingInterval', 3);
```

---

## See Also

- **[[Getting-Started]]** — Guided tutorial with configuration examples
- **[[API-Reference:-FastSense]]** — Complete property and method reference
- **[[API-Reference:-Themes]]** — Detailed theme struct documentation
- **[[Performance]]** — Optimization guidance and tuning recommendations
- **[[Dashboard-Engine-Guide]]** — Dashboard-specific configuration
