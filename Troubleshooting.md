# Troubleshooting

**Welcome to the FastSense Troubleshooting Guide.** This page helps you diagnose and fix common problems across the FastSense project (C, C++, JavaScript, MATLAB/Octave, Python).

If your issue isn't listed here, scroll to [**Still stuck?**](#still-stuck) for community resources.

---

```mermaid
graph TD
    A["Issue Occurred"] --> B{What symptom?}
    B -->|Won't install| C["Installation Issues"]
    B -->|Code errors| D["Runtime Issues"]
    B -->|Slow performance| E["Performance Issues"]
    B -->|Network/data| F["Connectivity & Data Issues"]
    B -->|Config problems| G["Configuration Issues"]
    C --> C1["Check MATLAB/Octave version"]
    C --> C2["Verify compiler for MEX"]
    C --> C3["Run install.m"]
    D --> D1["Enable verbose logging"]
    D --> D2["Isolate to specific function"]
    D --> D3["Check file paths"]
    E --> E1["Profile hot functions"]
    E --> E2["Check data size"]
    E --> E3["Verify MEX availability"]
    F --> F1["Test connectivity"]
    F --> F2["Validate file formats"]
    G --> G1["Check config.json"]
    G --> G2["Verify env vars"]
```

---

## Installation Issues

### Problem: `Error: MATLAB version R2020b or newer required`

**Symptom:**  
```
Error using install (line 12)
MATLAB version R2020b or newer required
```

**Likely cause:** Using MATLAB R2020a or older.

**Solution:**
1. Check your MATLAB version:
   ```matlab
   version
   ```
   Look for version number ≥ 9.9 (R2020b).
2. Upgrade MATLAB to R2020b or later, or use **GNU Octave 7.0+** instead:
   ```bash
   octave --version
   ```
3. After upgrade, re-run `install.m`:
   ```matlab
   install
   ```

---

### Problem: `Error: MEX compilation failed; falling back to pure MATLAB`

**Symptom:**
```
Building MEX binaries...
Error in build_mex>compile_mex (line 156)
Compiler not found or MEX setup incomplete
Falling back to pure MATLAB for binary_search, minmax_core, lttb_core
```

**Likely causes:**
- No C compiler installed
- MEX not configured
- Compiler/SIMD flags incompatible with architecture

**Solution:**

1. **Install a C compiler:**
   - **MATLAB (Windows):** Use Microsoft Visual C++ 2019 or GCC via MinGW
   - **MATLAB (Linux):** `sudo apt-get install build-essential`
   - **MATLAB (macOS):** Install Xcode Command Line Tools: `xcode-select --install`
   - **Octave:** Compiler usually bundled; verify with `mex -v`

2. **Configure MEX (MATLAB only):**
   ```matlab
   mex -setup C
   ```

3. **Retry compilation:**
   ```matlab
   addpath(pwd)
   build_mex
   ```

4. **Verify MEX is working:**
   ```matlab
   % If successful, this returns ~10 compiled files:
   ls libs/FastSense/private/*.mex*
   ls libs/SensorThreshold/private/*.mex*
   ```

**Workaround:** Pure MATLAB fallback is slower (3–10× less throughput) but fully functional. For small datasets (<1M points), performance is acceptable.

---

### Problem: `Error: Failed to add path — file not found`

**Symptom:**
```
Error in install (line 34)
Failed to add library path: libs/FastSense (file not found)
```

**Likely cause:** Running `install.m` from wrong directory.

**Solution:**
1. Verify you're in the repository root:
   ```matlab
   pwd
   % Should end in /fastsense or similar
   ```
2. Navigate to repo root:
   ```matlab
   cd /path/to/fastsense
   install
   ```

---

## Runtime Issues

### Problem: `Error: Class 'FastSense' not found`

**Symptom:**
```
Error using FastSense
Undefined function or variable 'FastSense'
```

**Likely cause:** Library paths not added; `install.m` not run.

**Solution:**
1. Run installation:
   ```matlab
   addpath(pwd)
   install
   ```
2. Verify library is on path:
   ```matlab
   which FastSense.m
   ```
   Should return: `/path/to/fastsense/libs/FastSense/FastSense.m`

---

### Problem: `Error: Undefined property 'X' — Sensor not initialized`

**Symptom:**
```
Error using Sensor/get.X (line 156)
Property 'X' cannot be read before initialization
```

**Likely cause:** Accessing sensor data before assignment.

**Solution:**
```matlab
% Wrong — X not set yet
sensor = Sensor('Pressure');
plot(sensor.X);  % ERROR!

% Correct — assign X and Y first
sensor = Sensor('Pressure');
sensor.X = (0:1000)';
sensor.Y = randn(1001,1);
plot(sensor.X, sensor.Y);
```

---

### Problem: `Error: Invalid dimension in subsindex assignment`

**Symptom:**
```
Error using ThresholdRule
Invalid index into struct array (expected numeric or logical index)
```

**Likely cause:** Passing scalar struct instead of cell array when multiple rules expected.

**Solution:**
```matlab
% Wrong — should be cell array
rule1 = struct('condition', struct('state1', 1), 'value', 100);
sensor.addRule(rule1);  % ERROR!

% Correct — use cell array for multiple rules
rule1 = struct('condition', struct('state1', 1), 'value', 100);
sensor.addRule({rule1});
```

---

### Problem: `Error: Unrecognized function or variable 'startLive'`

**Symptom:**
```
Error: Unrecognized function or variable 'startLive'
```

**Likely cause:** Using deprecated live-mode API; method renamed in v1.0.

**Solution:**

| Old API (v0.x) | New API (v1.0+) |
|---|---|
| `plot.startLive()` | `plot.IsLive = true` |
| `plot.stopLive()` | `plot.IsLive = false` |
| `plot.LiveUpdateFcn = @fn` | (same) |

```matlab
% Old code (broken)
p = FastSense();
p.addLine(X, Y);
p.render();
p.startLive();  % ERROR!

% New code (fixed)
p = FastSense();
p.addLine(X, Y);
p.render();
p.IsLive = true;  % v1.0+ syntax
```

---

### Problem: `Error: Octave error: 'isrunning' is not a function`

**Symptom:**
```
Error: 'isrunning' is not a function (MATLAB function)
```

**Likely cause:** `isrunning()` is MATLAB-only; not available in Octave.

**Solution:**
- Replace `isrunning(obj)` with Octave-compatible check:
  ```matlab
  % Works on both MATLAB and Octave:
  isRunning = strcmp(get(obj, 'Running'), 'on');
  ```

---

### Problem: `Warning: Function not found in database — caching disabled`

**Symptom:**
```
Warning: Function 'generateEventSnapshot' not found in database
Caching disabled for this session
Warning ID: MATLAB:builtinsdatabase:UnknownFunction
```

**Likely cause:** Function was recently added; MATLAB's built-in index not refreshed.

**Solution:**
```matlab
% Clear MATLAB's function cache
clear all
% or restart MATLAB
```

This is a harmless warning; functionality is unaffected.

---

## Performance Issues

### Problem: `Zoom is jerky — 5–10 FPS instead of 30+ FPS`

**Symptom:**
- Zoom/pan visibly lags
- Console shows frame times >100 ms
- Works fine with <1M points but slow with >10M points

**Likely causes:**
1. MEX binaries not compiled
2. Downsampling method set to LTTB (slower than MinMax for large data)
3. Display hardware rendering disabled
4. Too many lines overlapping

**Solution:**

1. **Verify MEX is available:**
   ```matlab
   which binary_search_mex
   which minmax_core_mex
   which lttb_core_mex
   ```
   If empty, compile:
   ```matlab
   build_mex
   ```

2. **Check downsampling method:**
   ```matlab
   plot.DownsampleMethod  % should be 'minmax' for speed
   plot.DownsampleMethod = 'minmax';  % switch if needed
   ```

3. **Profile frame rendering:**
   ```matlab
   profile on
   % zoom/pan 3 times
   profile off
   profview
   ```
   Look for hot spots in `updateLines()` or `downloadSample()`.

4. **Enable graphics acceleration (MATLAB):**
   ```matlab
   opengl software off  % or 'on' depending on GPU
   ```

5. **Reduce line count:**
   - Combine related lines into a single overlay
   - Hide low-priority lines (set `Visible = 'off'`)

---

### Problem: `Memory usage climbing — 1 GB+ for 10M-point dataset`

**Symptom:**
```
% After plotting 10M points:
memory  % shows ~1.2 GB used
% Expected: ~200 MB
```

**Likely causes:**
1. Disk backing disabled; all data kept in RAM
2. Pyramid cache too large
3. Multiple copies of raw data

**Solution:**

1. **Enable disk-backed storage (automatic):**
   ```matlab
   plot.StorageMode = 'auto';  % default
   plot.MemoryLimit = 100e6;   % 100M points = ~800 MB
   ```
   Data > 100M points automatically moves to SQLite.

2. **Force disk mode:**
   ```matlab
   plot.StorageMode = 'disk';
   ```

3. **Verify memory reclamation:**
   ```matlab
   % Before:
   whos
   % After forced disk storage:
   plot.StorageMode = 'disk';
   % Re-render if needed
   whos  % memory should drop
   ```

4. **Clear unused data:**
   ```matlab
   clear plot  % releases all graphics objects
   ```

---

### Problem: `EventDetection running slowly — threshold violation detection takes 10+ seconds`

**Symptom:**
```
% Detecting violations on 100M-point sensor:
tic; violations = detector.detect(sensor); toc
% Elapsed time is 12.345 seconds.
% Expected: ~0.5–1.0 seconds
```

**Likely causes:**
1. MEX violation detection not compiled
2. Full-array re-detection on incremental updates (IncrementalEventDetector)
3. Too many threshold rules (quadratic complexity)

**Solution:**

1. **Compile MEX violation detection:**
   ```matlab
   build_mex
   % Check:
   which compute_violations_mex
   which violation_cull_mex
   ```

2. **Use IncrementalEventDetector for streaming:**
   ```matlab
   detector = IncrementalEventDetector();
   % First batch:
   events = detector.process(sensor);
   % Subsequent batches: only NEW events detected, not re-detection
   events = detector.process(sensor);
   % 2nd call is 10–100× faster
   ```

3. **Reduce rule count:**
   - Combine redundant rules
   - Use multi-field conditions instead of separate rules

4. **Profile detection:**
   ```matlab
   profile on
   violations = detector.detect(sensor);
   profile off
   profview
   ```

---

## Configuration Issues

### Problem: `Error: Unable to read config file — malformed JSON`

**Symptom:**
```
Error using DashboardSerializer.load (line 78)
Unable to parse JSON: unexpected character at line 45, column 12
```

**Likely cause:** JSON syntax error (missing comma, trailing comma, unescaped quote, etc.).

**Solution:**

1. **Validate JSON online:**
   - Copy your dashboard JSON to https://jsonlint.com/
   - Fix reported syntax errors

2. **Common JSON errors:**
   ```json
   // WRONG — trailing comma
   "widgets": [
     {"type": "fastsense"},
     {"type": "number"},  // <- remove this comma
   ]

   // WRONG — unescaped quote
   "description": "Line 4 "Process" Dashboard"

   // CORRECT
   "description": "Line 4 \"Process\" Dashboard"
   ```

3. **Re-save from MATLAB:**
   ```matlab
   % If JSON is corrupted, export as .m and re-save:
   engine = load('dashboard.json');  % will error
   % Instead:
   engine = run('dashboard.m');  % try .m export
   engine.save('dashboard.json');  % re-save, auto-validates
   ```

---

### Problem: `Error: Unknown widget type 'custom_widget'`

**Symptom:**
```
Error using DashboardSerializer/configToWidgets (line 156)
Unknown widget type: 'custom_widget'
Register the widget in the switch statement at line 150
```

**Likely cause:** Widget type not supported or custom widget not registered.

**Solution:**

Supported widget types (v1.0):
- `'fastsense'` — FastSenseWidget
- `'number'` — NumberWidget
- `'gauge'` — GaugeWidget
- `'status'` — StatusWidget
- `'text'` — TextWidget
- `'table'` — TableWidget
- `'rawaxes'` — RawAxesWidget
- `'timeline'` — EventTimelineWidget
- `'group'` — GroupWidget
- `'heatmap'` — HeatmapWidget
- `'barchart'` — BarChartWidget
- `'histogram'` — HistogramWidget
- `'scatter'` — ScatterWidget
- `'image'` — ImageWidget
- `'multistatus'` — MultiStatusWidget
- `'divider'` — DividerWidget

If your saved dashboard has an unrecognized type, either:
1. Remove the widget from the JSON, or
2. Manually edit the `type` field to a supported type

---

### Problem: `Error: Environment variable 'DATABASE_URL' not set`

**Symptom:**
```
Error in WebBridge (line 34)
Environment variable 'DATABASE_URL' required for WebBridge
```

**Likely cause:** WebBridge configured but env var not set.

**Solution:**

Set environment variable **before** starting MATLAB/Octave:

**Linux/macOS:**
```bash
export DATABASE_URL="sqlite:///path/to/data.db"
matlab -nodisplay
```

**Windows (PowerShell):**
```powershell
$env:DATABASE_URL = "sqlite:///C:/data/data.db"
matlab -nodisplay
```

**Windows (CMD):**
```cmd
set DATABASE_URL=sqlite:///C:/data/data.db
matlab -nodisplay
```

**MATLAB code (temporary):**
```matlab
setenv('DATABASE_URL', 'sqlite:///path/to/data.db');
bridge = WebBridge();
```

---

## Connectivity & Data Issues

### Problem: `Error: Cannot read file — permission denied`

**Symptom:**
```
Error in load (line 45)
Cannot open file '/data/sensor.mat': Permission denied
```

**Likely causes:**
1. File locked by another process (Excel, another MATLAB session)
2. Directory not readable
3. File doesn't exist

**Solution:**

1. **Close other processes holding the file:**
   ```bash
   # Linux/macOS: find processes holding file
   lsof /data/sensor.mat
   kill -9 <PID>
   
   # Windows: file explorer → right-click file → Properties → Security
   ```

2. **Check directory permissions:**
   ```bash
   ls -la /data/  # should show r-x for your user
   ```

3. **Verify file exists:**
   ```matlab
   exist('/data/sensor.mat', 'file')  % returns 0 if not found
   ```

---

### Problem: `Error: WebBridge connection refused — could not reach server`

**Symptom:**
```
Error connecting to WebBridge at localhost:8000
Connection refused (http.ClientConnectException)
```

**Likely causes:**
1. WebBridge server not running
2. Port 8000 in use by another service
3. Firewall blocking

**Solution:**

1. **Verify server is running:**
   ```matlab
   bridge = WebBridge();
   bridge.serve()  % starts TCP + HTTP server
   ```
   Console should show:
   ```
   WebBridge listening on tcp://localhost:8000
   HTTP server ready at http://localhost:8000
   ```

2. **Check port availability:**
   ```bash
   # Linux/macOS
   lsof -i :8000
   
   # Windows
   netstat -ano | findstr :8000
   ```
   If port 8000 in use, specify alternate port:
   ```matlab
   bridge.serve('Port', 8001)
   ```

3. **Test connectivity:**
   ```bash
   curl http://localhost:8000/api/status
   ```
   Should return JSON status.

---

### Problem: `Error: Sensor data mismatch — X and Y lengths differ`

**Symptom:**
```
Error in Sensor/resolve (line 156)
X and Y must have same length
X: 1000 points
Y: 999 points
```

**Likely cause:** Data loading error or indexing mistake.

**Solution:**

1. **Verify data lengths:**
   ```matlab
   sensor.X = load('timestamps.mat');  % 1000 points
   sensor.Y = load('values.mat');      % 999 points (oops!)
   
   % Check
   length(sensor.X)   % 1000
   length(sensor.Y)   % 999 (mismatch!)
   ```

2. **Fix alignment:**
   ```matlab
   % Trim to match
   n = min(length(X), length(Y));
   sensor.X = X(1:n);
   sensor.Y = Y(1:n);
   
   % Or load both columns from same file
   data = load('data.mat');  % contains columns [time, value]
   sensor.X = data(:, 1);
   sensor.Y = data(:, 2);
   ```

3. **Validate after fix:**
   ```matlab
   assert(length(sensor.X) == length(sensor.Y), 'X/Y length mismatch');
   ```

---

## Verbose Logging

Enable detailed diagnostics for troubleshooting.

### MATLAB/Octave

```matlab
% Global verbosity flag
FastSenseDefaults().Verbose = true;

% Per-object verbosity
plot = FastSense('Verbose', true);
plot.addLine(X, Y, 'Verbose', true);

% Dashboard
engine = DashboardEngine('Verbose', true);
engine.startLive();  % prints data-change logs

% Event detection
pipeline = LiveEventPipeline();
pipeline.Verbose = true;
pipeline.start();  % prints violation detections
```

**Log output example:**
```
[FastSense] Rendering 2 lines, 1 threshold
[FastSense] Downsampling line 1: 10000 → 1234 points (12% reduction)
[FastSense] Threshold violations: 5 points exceed upper limit
[DashboardEngine] Widget 3 marked dirty; refreshing
[LiveEventPipeline] New violation detected: sensor=Pressure, threshold=High, peak=105.3
```

### Python Bridge

```python
# Python logging
import logging
logging.basicConfig(level=logging.DEBUG)

# FastAPI/Uvicorn
uvicorn main:app --log-level debug
```

### JavaScript

```javascript
// Browser console (F12 → Console tab)
// Enable debug logging in app.js:
const DEBUG = true;

// Watch WebSocket messages:
ws.addEventListener('message', (e) => {
  console.log('[WS] Received:', e.data);
});
```

---

## Diagnostic Information for Bug Reports

When reporting an issue, provide this information to help developers reproduce and fix it.

### 1. System Information

```matlab
% Run this in MATLAB:
disp(sprintf('MATLAB Version: %s', version('-release')))
disp(sprintf('OS: %s', computer))
disp(sprintf('Processor: %s', feature('numcores')))
```

**Example output:**
```
MATLAB Version: (R2023a) Update 2
OS: MACA64
Processor: 8 cores
```

### 2. FastSense Configuration

```matlab
defaults = FastSenseDefaults();
disp(defaults)
```

Output structure shows theme, downsampling settings, storage config.

### 3. Library Paths

```matlab
which FastSense.m
which Sensor.m
which DashboardEngine.m
```

Verify all libraries are found and versions match.

### 4. MEX Availability

```matlab
which binary_search_mex
which minmax_core_mex
which compute_violations_mex
```

If empty, MEX not compiled; note in bug report.

### 5. Error Stack Trace

```matlab
% Run problematic code with full error capture:
try
    % your code here
catch ME
    fprintf('Error: %s\n', ME.message)
    fprintf('Stack trace:\n')
    for i=1:length(ME.stack)
        fprintf('  %s (line %d)\n', ME.stack(i).name, ME.stack(i).line)
    end
end
```

### 6. Data Sample

For data-related bugs, provide a minimal reproducible example (MRE):

```matlab
% Minimal data that triggers the bug
X = (0:999)';
Y = randn(1000, 1);
Y(400:420) = 1000;  % artificial spike

plot = FastSense();
plot.addLine(X, Y);
plot.render();
% Now describe what went wrong
```

### 7. Browser Console (for WebBridge issues)

```javascript
// Open browser developer tools (F12)
// Go to Console tab
// Paste and run:
fetch('/api/signals')
  .then(r => r.json())
  .then(d => console.log('Signals:', d))
  .catch(e => console.error('Error:', e));
```

---

## Still Stuck?

### Community Resources

| Channel | Best for | Response time |
|---------|----------|---|
| **GitHub Issues** | Bug reports, feature requests | 1–7 days |
| **Discussions** | Questions, how-tos, advice | 1–3 days |
| **Wiki** | API reference, tutorials | Always available |
| **Examples** | Working code samples | (in repo) |

**Report a bug:**
1. Check [GitHub Issues](https://github.com/HanSur94/FastSense/issues) for duplicates
2. Provide minimal reproducible example (see above)
3. Include system info + error stack trace
4. Click **New Issue**

**Ask a question:**
1. Use [GitHub Discussions](https://github.com/HanSur94/FastSense/discussions)
2. Browse existing answers first
3. Title: "How to..." or "Question: ..."
4. Body: detailed context + what you've tried

**Check the wiki:**
- **API Reference** — complete method signatures + examples
- **Getting Started** — tutorial from first plot to dashboards
- **Architecture** — design overview + data flow diagrams
- **Examples** — 80+ runnable scripts

### Submitting a Detailed Bug Report

```markdown
**Title:** [Library] Symptom — expected vs. actual

**System:**
- MATLAB R2023a (or Octave 8.2)
- Windows 11 (or Linux/macOS version)
- 8 cores, 16 GB RAM

**Minimal reproducible example:**
\`\`\`matlab
X = linspace(0, 100, 10000)';
Y = sin(X/10) + 0.1*randn(size(X));
plot = FastSense();
plot.addLine(X, Y);
plot.render();
% ... what went wrong?
\`\`\`

**Expected:** 
- Zoom response < 50 ms per frame

**Actual:**
- Zoom hangs for 5+ seconds
- Frame rate drops to 1 FPS

**Error message (if applicable):**
\`\`\`
Error in FastSense/updateLines (line 1245)
Undefined variable 'hLines'
\`\`\`

**MEX status:**
- binary_search_mex: ✓ available
- minmax_core_mex: ✗ not found
- lttb_core_mex: ✗ not found

**Additional context:**
Happens on large datasets (>5M points) but not small (<100K).
Works fine on Linux but slow on Windows.
```

---

## Glossary of Error Messages

| Error | Meaning | First step |
|-------|---------|-----------|
| `Undefined function or variable 'FastSense'` | Library not on path | Run `install.m` |
| `MATLAB version R2020b or newer required` | Old MATLAB | Upgrade or use Octave 7+ |
| `MEX compilation failed` | C compiler missing | Install compiler (Visual Studio, GCC, Clang) |
| `Cannot open file: Permission denied` | File locked or no read access | Close file elsewhere; check chmod |
| `X and Y must have same length` | Data alignment error | Trim both to `min(length(X), length(Y))` |
| `Unknown widget type 'foo'` | Unsupported widget in JSON | Edit JSON to use supported type or remove widget |
| `Environment variable not set` | WebBridge missing config | Set `DATABASE_URL` before starting MATLAB |
| `Connection refused — WebBridge` | Server not running | Call `bridge.serve()` |

---

**Last updated:** 2026-04-03  
**Version:** FastSense v1.0  
**Maintainers:** FastSense Team
