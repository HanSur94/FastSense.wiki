# FastSense Configuration Reference

This document provides comprehensive configuration options for the FastSense project across all supported languages (C, C++, JavaScript, MATLAB/Octave, Python).

## Configuration Architecture

```mermaid
graph TB
    A["FastSense Configuration System"]
    A --> B["MATLAB Runtime Settings"]
    A --> C["MEX Compilation Options"]
    A --> D["Python Bridge Config"]
    A --> E["JavaScript Frontend"]
    A --> F["Environment Variables"]
    
    B --> B1["FastSenseDefaults.m"]
    B --> B2["DashboardTheme Presets"]
    B --> B3["Live Mode Parameters"]
    
    C --> C1["build_mex.m"]
    C --> C2["SIMD Architecture Selection"]
    C --> C3["Compiler Detection"]
    
    D --> D1["fastsense_bridge/__main__.py"]
    D --> D2["server.py FastAPI Routes"]
    D --> D3["TCP/WebSocket Protocol"]
    
    E --> E1["browser/config in app.js"]
    E --> E2["Chartlib Parameters"]
    
    F --> F1["MATLAB_PATH Override"]
    F --> F2["MEX_ARCH Forcing"]
    F --> F3["PYTHON_BRIDGE Port Config"]
```

---

## MATLAB/Octave Configuration

### FastSenseDefaults.m

Central configuration for the FastSense plotting engine. All settings are globally accessible via `FastSenseDefaults()` and cached persistently within a session.

| Key | Type | Default | Range/Values | Description | Environment Override |
|-----|------|---------|--------------|-------------|----------------------|
| `Theme` | string | `'default'` | `'default'`, `'dark'`, `'light'`, `'industrial'`, `'scientific'`, `'ocean'` | Default visual theme preset | `FASTSENSE_THEME` |
| `DownsampleMethod` | string | `'minmax'` | `'minmax'`, `'lttb'` | Algorithm for point reduction on zoom | `FASTSENSE_DOWNSAMPLE` |
| `PyramidReduction` | integer | `10` | 2–100 | Compression ratio for multi-level pyramid caching | `FASTSENSE_PYRAMID` |
| `MaxPointsPerTile` | integer | `4000` | 100–50000 | Maximum rendered points before downsampling triggers | `FASTSENSE_MAX_POINTS` |
| `MemoryLimit` | integer | `512` | 64–8192 (MB) | Threshold for automatic disk-backing via FastSenseDataStore | `FASTSENSE_MEMLIMIT` |
| `LivePollInterval` | double | `1.0` | 0.1–60.0 (seconds) | Time between file checks in live mode | `FASTSENSE_LIVE_POLL` |
| `LiveUpdateTimeout` | double | `5.0` | 0.5–30.0 (seconds) | Maximum time for a single live update cycle before warning | `FASTSENSE_LIVE_TIMEOUT` |
| `UseGPUIfAvailable` | logical | `true` | `true`, `false` | Enable MATLAB GPU graphics when available (R2022b+) | `FASTSENSE_GPU` |
| `ShowProgressBar` | logical | `false` | `true`, `false` | Print progress indicator during long operations | `FASTSENSE_PROGRESS` |
| `VerboseLogging` | logical | `false` | `true`, `false` | Print debug messages to console | `FASTSENSE_VERBOSE` |
| `CacheDir` | string | `tempdir` | Valid writable path | Directory for pyramid and temporary files | `FASTSENSE_CACHEDIR` |
| `GridStyle` | string | `'auto'` | `'auto'`, `'on'`, `'off'` | Axes grid visibility in plots | `FASTSENSE_GRID` |
| `MarkerSize` | double | `4` | 1–12 | Default violation marker size | `FASTSENSE_MARKER_SIZE` |
| `LineWidth` | double | `1` | 0.5–3 | Default data line width | `FASTSENSE_LINE_WIDTH` |

**Usage:**

```matlab
% Read defaults
defaults = FastSenseDefaults();
fprintf('Theme: %s\n', defaults.Theme);
fprintf('Max Points: %d\n', defaults.MaxPointsPerTile);

% Modify and reload (for current session)
defaults.Theme = 'dark';
defaults.MemoryLimit = 1024;
clearDefaultsCache();  % Forces reload on next call

% Create custom configuration
custom_config = FastSenseDefaults();
custom_config.DownsampleMethod = 'lttb';
custom_config.PyramidReduction = 20;
```

**Environment Variable Naming Convention:**

All MATLAB config environment variables follow the pattern `FASTSENSE_<SETTING>` (uppercase). When a variable is set, it overrides the corresponding default on module load:

```bash
# Bash/Linux/macOS
export FASTSENSE_THEME=dark
export FASTSENSE_DOWNSAMPLE=lttb
export FASTSENSE_PYRAMID=20
export FASTSENSE_MEMLIMIT=1024
export FASTSENSE_VERBOSE=true

matlab -batch "addpath('.')"
```

```powershell
# PowerShell/Windows
$env:FASTSENSE_THEME = "dark"
$env:FASTSENSE_DOWNSAMPLE = "lttb"
$env:FASTSENSE_PYRAMID = "20"

matlab.exe -batch "addpath('.')"
```

---

### DashboardTheme Presets

Dashboard theming is configured through the `DashboardTheme()` function, which returns a struct merging a named preset with optional overrides.

| Preset | Use Case | Key Color Palette |
|--------|----------|-------------------|
| `'default'` | General-purpose, light background | Blue accent, green ok, orange warning, red alarm |
| `'dark'` | Dark-mode dashboards | Light text on dark background; same accent/status colors |
| `'light'` | High-contrast light | White background, bold text |
| `'industrial'` | Heavy machinery / process control | Muted earth tones, high readability at distance |
| `'scientific'` | Data analysis / research | Professional grayscale with accent colors; inverted active/inactive tab colors for legibility |
| `'ocean'` | Environmental / water systems | Blues/cyans, white text |

**Theme Properties:**

| Property | Type | Example (default) | Description |
|----------|------|-------------------|-------------|
| `BackgroundColor` | 1×3 RGB | `[1 1 1]` | Main figure background |
| `AxesColor` | 1×3 RGB | `[0.98 0.98 0.98]` | Axes background within plots |
| `TextColor` | 1×3 RGB | `[0 0 0]` | Default text color |
| `SecondaryTextColor` | 1×3 RGB | `[0.4 0.4 0.4]` | Lighter text for labels |
| `WidgetBorderColor` | 1×3 RGB | `[0.8 0.8 0.8]` | Widget panel borders |
| `ToolbarColor` | 1×3 RGB | `[0.94 0.94 0.94]` | Toolbar background |
| `StatusOkColor` | 1×3 RGB | `[0.1 0.8 0.1]` | Green status indicator |
| `StatusWarnColor` | 1×3 RGB | `[1 0.65 0]` | Orange warning indicator |
| `StatusAlarmColor` | 1×3 RGB | `[1 0.1 0.1]` | Red alarm indicator |
| `AccentColor` | 1×3 RGB | `[0 0.5 1]` | Highlight and interactive elements |
| `GridColor` | 1×3 RGB | `[0.9 0.9 0.9]` | Axes grid lines |
| `FontName` | string | `'Helvetica'` | Default font family |
| `FontSize` | integer | `11` | Base font size (widgets scale adaptively) |
| `LineColorOrder` | N×3 RGB | (vibrant palette) | Automatic line colors for multi-line plots |
| `ThresholdLineStyle` | string | `'--'` | Default threshold line style (can be `'-'`, `'--'`, `':'`, `'-.'`) |
| `ViolationMarkerSize` | double | `6` | Violation marker size in points |

**Usage:**

```matlab
% Load preset
theme_dark = DashboardTheme('dark');

% Load preset + override
theme_custom = DashboardTheme('dark', 'AccentColor', [1 0.5 0], 'FontSize', 12);

% Apply to FastSense
fp = FastSense();
fp.setTheme(theme_custom);

% Apply to dashboard
d = DashboardEngine('Theme', theme_custom);
```

---

### Live Mode Configuration

Live data polling is configured via properties on `FastSense` and `FastSenseGrid`, and via parameters in `LiveEventPipeline`.

| Class/Method | Property | Type | Default | Description | Env Override |
|--------------|----------|------|---------|-------------|--------------|
| `FastSense` | `LiveFile` | string | `''` | Path to .mat file to poll | `FASTSENSE_LIVE_FILE` |
| `FastSense` | `LiveUpdateFcn` | function_handle | `[]` | Custom callback on each live update | N/A |
| `FastSense` | `ViewMode` | `'preserve'` / `'follow'` / `'reset'` | `'preserve'` | X-axis behavior on new data | `FASTSENSE_VIEW_MODE` |
| `FastSenseGrid` | `LiveFile` | string | `''` | .mat file (applies to all tiles) | `FASTSENSE_LIVE_FILE` |
| `FastSenseGrid` | `LiveInterval` | double | `2.0` | Seconds between poll checks | `FASTSENSE_LIVE_INTERVAL` |
| `DashboardEngine` | `LiveInterval` | double | `5.0` | Seconds between live updates | `FASTSENSE_DASHBOARD_INTERVAL` |
| `LiveEventPipeline` | `PollInterval` | double | `15.0` | Seconds between data source checks | `FASTSENSE_EVENT_POLL` |
| `LiveEventPipeline` | `MaxFailures` | integer | `3` | Retries before sensor marked failed | `FASTSENSE_MAX_FAILURES` |

**Example Configuration:**

```matlab
% Configure live plotting
fp = FastSense();
fp.addLine([1:1e6], randn(1, 1e6));
fp.LiveFile = 'sensor_data.mat';  % Poll this file
fp.ViewMode = 'follow';            % Auto-scroll right as new data arrives
fp.startLive(2);                    % Check every 2 seconds

% Configure dashboard live mode
d = DashboardEngine();
d.addWidget('fastsense', 'LiveFile', 'data.mat', 'Position', [1 1 24 6]);
d.LiveInterval = 5;  % Update every 5 seconds
d.render(figure);
d.startLive();

% Configure event pipeline
pipeline = LiveEventPipeline();
pipeline.addSensor(sensor_obj, dataSource);
pipeline.PollInterval = 10;        % Check data source every 10 seconds
pipeline.MaxFailures = 5;           % Increase retry threshold
pipeline.start();
```

---

## Python Bridge Configuration

### fastsense_bridge Package

Python command-line tool configuration is controlled via command-line arguments and environment variables.

```bash
fastsense-bridge [OPTIONS]
```

| Option | Env Variable | Type | Default | Description |
|--------|--------------|------|---------|-------------|
| `--matlab-port` | `FASTSENSE_MATLAB_PORT` | int | `9000` | TCP port to listen for MATLAB connection |
| `--web-port` | `FASTSENSE_WEB_PORT` | int | `8000` | HTTP/WebSocket port for web clients |
| `--host` | `FASTSENSE_WEB_HOST` | string | `'127.0.0.1'` | Bind address (use `'0.0.0.0'` for remote access) |
| `--timeout` | `FASTSENSE_TIMEOUT` | float | `30.0` | Seconds to wait for MATLAB init message |
| `--max-points` | `FASTSENSE_MAX_POINTS` | int | `10000` | Max points returned per `/api/signals/{id}/data` query |
| `--downsample` | `FASTSENSE_DOWNSAMPLE` | bool | `true` | Apply minmax downsampling to large ranges |
| `--log-level` | `FASTSENSE_LOG_LEVEL` | string | `'INFO'` | Logging verbosity (`'DEBUG'`, `'INFO'`, `'WARNING'`, `'ERROR'`) |
| `--verify-ssl` | `FASTSENSE_VERIFY_SSL` | bool | `true` | Validate SSL certificates for HTTPS queries |

**Example Configuration:**

```bash
# Linux/macOS
export FASTSENSE_MATLAB_PORT=9001
export FASTSENSE_WEB_PORT=8080
export FASTSENSE_MAX_POINTS=20000
export FASTSENSE_LOG_LEVEL=DEBUG

fastsense-bridge

# Or inline:
fastsense-bridge --matlab-port 9001 --web-port 8080 --log-level DEBUG
```

```powershell
# Windows PowerShell
$env:FASTSENSE_MATLAB_PORT = "9001"
$env:FASTSENSE_WEB_PORT = "8080"
$env:FASTSENSE_MAX_POINTS = "20000"

python -m fastsense_bridge
```

**MATLAB Integration:**

```matlab
% Start the bridge from MATLAB
bridge = WebBridge('MatlabPort', 9001, 'WebPort', 8080);
bridge.serve();

% Or with environment setup
setenv('FASTSENSE_WEB_PORT', '8080');
bridge.serve();
```

---

### server.py Route Configuration

FastAPI server behavior is controlled via `server.py` configuration and environment variables.

| Setting | Env Variable | Type | Default | Description |
|---------|--------------|------|---------|-------------|
| `MAX_POINTS` | `FASTSENSE_MAX_POINTS` | int | `10000` | Limit on `/api/signals/{id}/data` output size |
| `DOWNSAMPLE_THRESHOLD` | `FASTSENSE_DOWNSAMPLE_THRESHOLD` | int | `20000` | Apply downsampling when query returns > this many points |
| `CHUNK_SIZE` | `FASTSENSE_CHUNK_SIZE` | int | `1000000` | SQLite chunk size for efficient queries |
| `CACHE_TTL` | `FASTSENSE_CACHE_TTL` | int | `300` | Signal list cache lifetime (seconds) |
| `CORS_ORIGINS` | `FASTSENSE_CORS_ORIGINS` | string (comma-separated) | `'http://localhost:3000'` | Allowed cross-origin domains |

---

### TCP/NDJSON Protocol Configuration

The protocol between MATLAB and Python uses NDJSON (newline-delimited JSON) over TCP.

| Message Type | Direction | Field | Type | Example | Notes |
|--------------|-----------|-------|------|---------|-------|
| `init` | MATLAB → Python | `signals` | array | `[{id: 'temp', name: 'Temperature', units: '°C'}]` | Sent on connection |
| `init` | MATLAB → Python | `dashboard` | object | `{title: 'My Dashboard', theme: 'dark'}` | Dashboard metadata |
| `data_changed` | MATLAB → Python | `signal_id` | string | `'temp'` | Signal ID that changed |
| `data_changed` | MATLAB → Python | `new_range` | `[min, max]` | `[20.1, 35.8]` | New data range |
| `config_changed` | MATLAB → Python | `key` | string | `'theme'` | Config field updated |
| `action_request` | Python → MATLAB | `action` | string | `'export'` | Action name to invoke |
| `action_result` | MATLAB → Python | `success` | bool | `true` | Execution result |
| `shutdown` | Either | (none) | — | — | Graceful shutdown signal |
| `bridge_ready` | Python → MATLAB | (none) | — | — | Bridge server online |

**Example Message Flow:**

```json
{"type": "init", "signals": [{"id": "temp", "name": "Temperature", "units": "C"}], "dashboard": {"title": "Reactor Monitor"}}
{"type": "bridge_ready"}
{"type": "data_changed", "signal_id": "temp", "new_range": [20.5, 45.2]}
{"type": "action_request", "action": "export", "format": "csv"}
{"type": "action_result", "success": true, "message": "Exported to /tmp/export.csv"}
```

---

## JavaScript Frontend Configuration

### app.js Client Configuration

Browser-side configuration is set in `bridge/web/js/app.js` and uses `fetch()` to query server configuration.

| Setting | Default | Type | Description |
|---------|---------|------|-------------|
| `SERVER_URL` | `window.location.origin` | URL | FastAPI server root (auto-detects for same-origin) |
| `WS_URL` | `ws://localhost:8000` | URL | WebSocket endpoint for live updates |
| `CHART_MAX_POINTS` | `10000` | int | Max points displayed per signal (apply downsampling if exceeded) |
| `CHART_UPDATE_INTERVAL` | `500` | int (ms) | Throttle chart redraws to this interval |
| `RECONNECT_INTERVAL` | `3000` | int (ms) | Attempt WebSocket reconnection every N ms |
| `RECONNECT_BACKOFF` | `1.5` | float | Exponential backoff multiplier (3s → 4.5s → 6.75s...) |
| `MAX_RECONNECT_DELAY` | `30000` | int (ms) | Cap reconnection wait at 30 seconds |
| `TOAST_TIMEOUT` | `5000` | int (ms) | Auto-dismiss notifications after N ms |

**Configuration in app.js:**

```javascript
// Override defaults before initialization
const CONFIG = {
    SERVER_URL: 'http://sensor-dashboard.local:8000',
    WS_URL: 'ws://sensor-dashboard.local:8000/ws',
    CHART_MAX_POINTS: 20000,
    CHART_UPDATE_INTERVAL: 1000,
    RECONNECT_INTERVAL: 5000,
};

// Initialize app with config
initDashboard(CONFIG);
```

**Browser local storage configuration:**

Users can customize dashboard appearance via browser DevTools Console:

```javascript
// Set preferred theme (persists across sessions)
localStorage.setItem('fastsense_theme', 'dark');

// Set chart update rate
localStorage.setItem('fastsense_update_interval', '1000');

// Reload page to apply
location.reload();
```

---

## MEX Compilation Configuration

### build_mex.m Options

Compiling optimized C/C++ MEX functions requires compiler selection and SIMD architecture targeting.

| Option | Type | Default | Description | Env Override |
|--------|------|---------|-------------|--------------|
| `Architecture` | string | auto-detect | `'x86_64'`, `'arm64'`, `'i386'` | `FASTSENSE_ARCH` |
| `SimdFlags` | string | auto-detect | `'-mavx2'`, `'-msse2'`, `'-mfpu=neon'` | `FASTSENSE_SIMD_FLAGS` |
| `Compiler` | string | auto-detect | `'gcc'`, `'clang'`, `'msvc'` | `FASTSENSE_COMPILER` |
| `OptimizationLevel` | string | `'-O3'` | `'-O0'` (debug), `'-O2'`, `'-O3'` (max speed) | `FASTSENSE_OPT_LEVEL` |
| `Verbose` | logical | `false` | Print compiler invocations and warnings | `FASTSENSE_MEX_VERBOSE=1` |
| `FallbackOnError` | logical | `true` | Use pure-MATLAB fallback if MEX compilation fails | `FASTSENSE_MEX_FALLBACK=0` |

**Usage:**

```matlab
% Default auto-detection
build_mex();

% Custom SIMD targeting
build_mex('Architecture', 'arm64', 'SimdFlags', '-mfpu=neon');

% Debug build with verbosity
build_mex('OptimizationLevel', '-O0', 'Verbose', true);

% Force fallback (useful for cross-compilation)
build_mex('FallbackOnError', true);
```

**Environment-based Configuration:**

```bash
# Linux/macOS: Force AVX2 on x86_64
export FASTSENSE_ARCH=x86_64
export FASTSENSE_SIMD_FLAGS="-mavx2"
export FASTSENSE_COMPILER=gcc
export FASTSENSE_MEX_VERBOSE=1

matlab -batch build_mex

# Windows: MSVC compiler with SSE2 fallback
set FASTSENSE_COMPILER=msvc
set FASTSENSE_SIMD_FLAGS=-D_M_X64
cd fastsense && matlab -batch build_mex
```

---

### Platform-Specific SIMD Targets

```mermaid
graph LR
    A["Platform Detection"] --> B["x86_64"]
    A --> C["ARM64"]
    A --> D["ARM32"]
    
    B --> B1["AVX2 Primary<br/>-mavx2"]
    B1 --> B2["SSE2 Fallback<br/>-msse2"]
    
    C --> C1["NEON<br/>-mfpu=neon"]
    
    D --> D1["NEON<br/>-mfpu=neon"]
    D1 --> D2["Generic ARM<br/>-march=armv7-a"]
```

| Architecture | Primary Flag | Fallback Flag | Performance (vs. scalar) |
|--------------|--------------|---------------|-------------------------|
| x86_64 | `-mavx2` (256-bit vectors) | `-msse2` (128-bit vectors) | 3–8× faster |
| ARM64 (NEON) | `-mfpu=neon` | `-march=armv8-a` | 2–4× faster |
| ARM32 | `-mfpu=neon` | `-march=armv7-a` | 2–3× faster |
| Fallback (scalar) | N/A | Pure C loops | 1× baseline |

---

## Complete Example Configuration File

**`fastsense_config.m`** — A comprehensive reference configuration script that can be sourced before running examples:

```matlab
%% FastSense Configuration Reference
% This script demonstrates all configurable parameters across MATLAB, MEX,
% and dashboard subsystems. Modify and save as fastsense_config.m in your
% project root, then run: run('fastsense_config'); install;

%% 1. MATLAB Runtime Settings
% Modify FastSenseDefaults for the current session

defaults = FastSenseDefaults();

% Plotting engine
defaults.Theme = 'dark';                    % Theme preset: default|dark|light|industrial|scientific|ocean
defaults.DownsampleMethod = 'minmax';       % Point reduction: minmax|lttb
defaults.PyramidReduction = 10;             % Compression ratio (2-100)
defaults.MaxPointsPerTile = 4000;           % Trigger downsampling threshold

% Performance & Storage
defaults.MemoryLimit = 512;                 % MB before disk-backing
defaults.UseGPUIfAvailable = true;          % Enable GPU graphics (R2022b+)
defaults.CacheDir = tempdir;                % Pyramid cache location

% Live Mode
defaults.LivePollInterval = 1.0;            % Seconds between file checks
defaults.LiveUpdateTimeout = 5.0;           % Max time per update cycle
defaults.ViewMode = 'follow';               % preserve|follow|reset

% Visualization
defaults.GridStyle = 'on';                  % Axes grid: on|off|auto
defaults.MarkerSize = 4;                    % Violation marker size
defaults.LineWidth = 1;                     % Data line width

% Diagnostics
defaults.ShowProgressBar = true;            % Print progress during operations
defaults.VerboseLogging = false;            % Debug output to console

%% 2. MEX Compilation
% Configure compiler and SIMD optimization

% Linux/macOS with GCC
setenv('FASTSENSE_ARCH', 'x86_64');
setenv('FASTSENSE_SIMD_FLAGS', '-mavx2');
setenv('FASTSENSE_COMPILER', 'gcc');
setenv('FASTSENSE_OPT_LEVEL', '-O3');
setenv('FASTSENSE_MEX_VERBOSE', '1');

% For ARM64 (M1/M2 Macs, Raspberry Pi, etc.)
% setenv('FASTSENSE_ARCH', 'arm64');
% setenv('FASTSENSE_SIMD_FLAGS', '-mfpu=neon');

% Now compile
% build_mex();  % Uncomment to compile with above settings

%% 3. Dashboard Theme Configuration
% Define custom themes or override presets

% Load dark theme with custom accent
dashboard_theme = DashboardTheme('dark', ...
    'AccentColor', [0.2, 0.6, 1.0], ...     % Custom blue accent
    'StatusAlarmColor', [1.0, 0.2, 0.2], ...  % Custom alarm red
    'FontSize', 12);

%% 4. Live Mode Setup
% Configure live data polling

% Live event pipeline with custom intervals
pipeline = LiveEventPipeline();
pipeline.PollInterval = 15;                 % Check data every 15 seconds
pipeline.MaxFailures = 5;                   % Retry up to 5 times before marking failed

% Dashboard live mode
d = DashboardEngine('Theme', dashboard_theme);
d.LiveInterval = 5;                         % Update dashboard every 5 seconds
d.LiveFile = 'sensor_data.mat';            % Poll this .mat file

%% 5. Python Bridge Configuration
% Configure WebBridge TCP/HTTP parameters

setenv('FASTSENSE_MATLAB_PORT', '9000');    % MATLAB TCP listener port
setenv('FASTSENSE_WEB_PORT', '8000');       % Web server HTTP/WS port
setenv('FASTSENSE_WEB_HOST', '127.0.0.1');  % Bind address (use 0.0.0.0 for remote)
setenv('FASTSENSE_MAX_POINTS', '10000');    % Points per API query
setenv('FASTSENSE_LOG_LEVEL', 'INFO');      % Python logging: DEBUG|INFO|WARNING|ERROR

% To start the bridge:
% bridge = WebBridge('MatlabPort', 9000, 'WebPort', 8000);
% bridge.serve();

%% 6. Environment Variable Summary
% All overridable settings and their env var names:

env_vars = struct(...
    'FASTSENSE_THEME', 'default', ...
    'FASTSENSE_DOWNSAMPLE', 'minmax', ...
    'FASTSENSE_PYRAMID', '10', ...
    'FASTSENSE_MEMLIMIT', '512', ...
    'FASTSENSE_LIVE_POLL', '1.0', ...
    'FASTSENSE_VERBOSE', 'false', ...
    'FASTSENSE_ARCH', 'auto', ...
    'FASTSENSE_SIMD_FLAGS', 'auto', ...
    'FASTSENSE_COMPILER', 'auto', ...
    'FASTSENSE_MEX_VERBOSE', '0', ...
    'FASTSENSE_MATLAB_PORT', '9000', ...
    'FASTSENSE_WEB_PORT', '8000', ...
    'FASTSENSE_MAX_POINTS', '10000', ...
    'FASTSENSE_LOG_LEVEL', 'INFO');

disp('Environment Variable Reference:');
disp(env_vars);

fprintf('\nConfiguration loaded. Ready to:\n');
fprintf('  1. Call install.m to set up paths and compile MEX\n');
fprintf('  2. Run examples via run_all_examples.m\n');
fprintf('  3. Execute tests via run_all_tests.m\n');
```

---

## Configuration Data Flow

```mermaid
sequenceDiagram
    participant User as User/CLI
    participant MATLAB as MATLAB Session
    participant Defaults as FastSenseDefaults<br/>Cache
    participant MEX as MEX Compiler
    participant Python as Python Bridge
    participant JS as JavaScript Client

    User->>MATLAB: Set env var FASTSENSE_THEME=dark
    User->>MATLAB: Run install.m
    
    MATLAB->>Defaults: FastSenseDefaults()
    Defaults-->>MATLAB: Load cached defaults
    MATLAB->>Defaults: Override from env: Theme='dark'
    MATLAB->>MEX: build_mex() detects SIMD from env
    MEX->>MEX: Compile with -mavx2 (from FASTSENSE_SIMD_FLAGS)
    MATLAB->>Python: Start WebBridge
    Python->>Python: Read FASTSENSE_WEB_PORT from env
    Python->>JS: Serve index.html + config
    JS->>JS: Apply localStorage overrides
    JS->>JS: Connect to WebSocket at WS_URL
```

---

## Configuration Validation Checklist

Before deploying FastSense in production, verify:

- [ ] **MATLAB Paths:** `install.m` successful, `FastSense` and `Dashboard` on path
- [ ] **MEX Compilation:** Optional but recommended; `build_mex()` completed without errors (or acceptable fallback to pure-MATLAB)
- [ ] **Memory Limits:** `MemoryLimit` set appropriately for your system RAM and dataset sizes
- [ ] **Theme Consistency:** `DashboardTheme` preset accessible and colors applied uniformly across widgets
- [ ] **Live Mode Polling:** `LivePollInterval` and `LiveUpdateTimeout` tuned for your data source latency
- [ ] **Python Bridge Ports:** `FASTSENSE_MATLAB_PORT` and `FASTSENSE_WEB_PORT` not in use by other services
- [ ] **Environment Variables:** All production env vars documented and version-controlled (e.g., in `.env.production`)
- [ ] **Logging:** `VerboseLogging` disabled in production (or sent to file) to minimize console overhead

---

## Troubleshooting Configuration Issues

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| Plots render slowly on large datasets | `DownsampleMethod` set to `'lttb'` or `MaxPointsPerTile` too high | Switch to `'minmax'`, reduce `MaxPointsPerTile` to 2000 |
| MEX compile errors on ARM64 | `FASTSENSE_ARCH` auto-detected as x86_64 | Explicitly set `FASTSENSE_ARCH=arm64` and `FASTSENSE_SIMD_FLAGS=-m
