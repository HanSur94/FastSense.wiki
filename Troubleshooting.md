# Troubleshooting Guide

## Common Issues and Solutions

```mermaid
graph TD
    A[Problem] --> B{Category?}
    B -->|Installation| C[Installation Issues]
    B -->|Runtime| D[Runtime Issues]
    B -->|Performance| E[Performance Issues]
    B -->|Data| F[Data & Plotting Issues]
    B -->|Integration| G[Integration Issues]
    
    C --> C1["MEX Compilation<br/>Path Setup<br/>Octave Compatibility"]
    D --> D1["Memory Errors<br/>Graphics Issues<br/>Crashes"]
    E --> E1["Slow Zoom/Pan<br/>High Memory Usage<br/>Large Datasets"]
    F --> F1["NaN Handling<br/>Datetime Issues<br/>Thresholds Not Showing"]
    G --> G1["Dashboard Issues<br/>Sensor Integration<br/>Event Detection"]
```

---

## Installation Issues

### MEX Compilation Fails

**Symptom:**
```
Error using mex
Compilation of mex_src/minmax_core_mex.c failed. 
Compiler not found or compiler options invalid.
```

**Likely Causes:**
- C compiler not installed or not on PATH
- MATLAB MEX configuration missing
- Incompatible compiler flags for architecture

**Solution:**

1. **Install compiler:**
   - **macOS:** Xcode Command Line Tools: `xcode-select --install`
   - **Windows:** Microsoft Visual Studio C++ compiler or MinGW
   - **Linux:** GCC: `sudo apt-get install build-essential` (Ubuntu/Debian)

2. **Configure MATLAB MEX:**
   ```matlab
   mex -setup C   % Interactively select compiler
   ```

3. **Rebuild MEX files with fallback:**
   ```matlab
   build_mex();   % Auto-detects architecture, tries AVX2, falls back to SSE2
   ```

4. **Verify fallback:**
   ```matlab
   % If MEX fails, FastSense still works (slower, pure MATLAB)
   fp = FastSense();
   fp.addLine(x, y);
   fp.render();  % Will run without MEX, no errors
   ```

**Still stuck?** Run `build_mex()` with debug output:
```matlab
dbstop if error
build_mex()
```

---

### install.m Doesn't Add Paths

**Symptom:**
```
Undefined function or variable 'FastSense'.
```

**Likely Causes:**
- `install.m` not run from project root
- Paths not saved to startup
- Octave vs MATLAB path handling differences

**Solution:**

1. **Run install from project root:**
   ```matlab
   cd /path/to/FastPlot
   install;
   ```

2. **Verify paths added:**
   ```matlab
   which FastSense     % Should show full path to FastSense.m
   which Sensor        % Should show full path to Sensor.m
   ```

3. **Manually add if needed:**
   ```matlab
   addpath('/path/to/FastPlot/libs/FastSense');
   addpath('/path/to/FastPlot/libs/SensorThreshold');
   addpath('/path/to/FastPlot/libs/EventDetection');
   addpath('/path/to/FastPlot/libs/Dashboard');
   addpath('/path/to/FastPlot/libs/WebBridge');
   ```

4. **For Octave (different syntax):**
   ```matlab
   addpath('/path/to/FastPlot/libs/FastSense');
   % Octave uses ~ for home, no savepath() in recent versions
   ```

---

### "Cannot Find Private Function"

**Symptom:**
```
Undefined function 'binary_search' in namespace.
```

**Likely Causes:**
- Private function path not on MATLAB path (MATLAB R2025b change)
- FastSense.m not finding `private/` subdirectory

**Solution:**

The test suite auto-handles this via `add_fastsense_private_path.m`:

```matlab
% In tests/add_fastsense_private_path.m
if ~isempty(regexp(version, 'R2025b', 'once'))
    % Create proxy directory for private functions
    privateDir = tempdir;
    % Copy private/*.m to proxy, add proxy to path
else
    addpath('private');
end
```

For normal usage, private functions are resolved automatically when called from `FastSense.m`.

---

## Runtime Issues

### Out of Memory on Large Datasets

**Symptom:**
```
Error: Out of memory. Type "help memory" for your options.
Data size: 100M points, ~1600 MB for single double array.
```

**Likely Causes:**
- Dataset exceeds available RAM
- No disk-backed storage enabled
- Multiple copies of data in memory (redundant downsampling buffers)

**Solution:**

1. **Enable disk-backed storage:**
   ```matlab
   fp = FastSense();
   fp.addLine(x, y, 'StorageMode', 'auto', 'MemoryLimit', 500e6);  % 500 MB limit
   ```
   
   On first render, if line exceeds 500 MB, data is automatically moved to disk:
   ```matlab
   fp.render();  % Creates SQLite FastSenseDataStore transparently
   ```

2. **Check storage mode:**
   ```matlab
   isOnDisk = fp.isDataOnDisk(1);  % true = disk-backed, false = memory
   ```

3. **Force disk storage:**
   ```matlab
   fp.addLine(x, y, 'StorageMode', 'disk');  % Always use disk
   fp.render();
   ```

4. **Check memory usage:**
   ```matlab
   memstat = memory;
   fprintf('Available: %.1f GB\n', memstat.MemAvailableAllArrays / 1e9);
   ```

5. **If still OOM, use chunked reads:**
   ```matlab
   % Load and plot in chunks
   chunkSize = 5e6;  % 5M points per chunk
   for i = 1:chunkSize:numel(x)
       idx = i:min(i+chunkSize-1, numel(x));
       if i == 1
           fp = FastSense();
           fp.addLine(x(idx), y(idx));
       else
           fp.Lines(1).X = [fp.Lines(1).X x(idx)];
           fp.Lines(1).Y = [fp.Lines(1).Y y(idx)];
       end
   end
   fp.render();
   ```

---

### Graphics Errors on Render

**Symptom:**
```
Error using graphics.internal.updateGraphicsFromUDD
Invalid XData for Line object. XData must not contain NaN...
```

**Likely Causes:**
- NaN values in X or Y not properly handled
- X is not monotonically increasing
- Threshold line construction created NaN batching error

**Solution:**

1. **Check for NaN in X (fatal):**
   ```matlab
   if any(isnan(x))
       error('X contains NaN. NaN allowed only in Y (data gaps).');
   end
   ```

2. **Check monotonicity:**
   ```matlab
   if ~all(diff(x) > 0)
       [x, idx] = sort(x);
       y = y(idx);
       warning('X was not monotonic. Auto-sorted.');
   end
   ```

3. **Validate line properties:**
   ```matlab
   fp.addLine(x, y);
   % Check stored data
   disp(fp.Lines(1));  % Inspect stored line struct
   ```

4. **Use clean data:**
   ```matlab
   % Remove points with NaN in either X or Y
   valid = ~isnan(x) & ~isnan(y);
   x = x(valid);
   y = y(valid);
   fp.addLine(x, y);
   ```

---

### Octave Compatibility Issues

**Symptom:**
```
Error: 'datetime' is undefined.
Error: PostSet listeners not supported.
```

**Likely Causes:**
- Code uses MATLAB-only features
- Octave version < 7.0
- Missing octave-finance or octave-statistics package

**Solution:**

1. **Check Octave version:**
   ```matlab
   version  % Should be 7.0+
   ```

2. **For datetime (MATLAB-only):**
   - Octave supports `datenum` but not `datetime` objects
   - Workaround: convert to `datenum` manually
   ```matlab
   % MATLAB: datetime objects auto-convert
   x_dt = datetime('2024-01-01') + hours(0:1e6);
   % Octave: use datenum directly
   x_dn = datenum('2024-01-01') + (0:1e6) / 24;
   fp.addLine(x_dn, y);
   ```

3. **For linked axes (MATLAB R2020b+):**
   - Octave < 9.0 doesn't support `PostSet` property listeners
   - Workaround: manual zoom synchronization
   ```matlab
   % Instead of LinkGroup, manually link axes
   ax1 = axes; ax2 = axes;
   linkaxes([ax1 ax2], 'x');  % Octave-compatible
   ```

4. **For live mode:**
   - Octave doesn't support `drawnow limitrate`
   - Workaround: use `pause()` for frame capping
   ```matlab
   tic;
   drawnow;
   elapsed = toc;
   if elapsed < 0.05
       pause(0.05 - elapsed);  % Target 20 FPS
   end
   ```

---

## Performance Issues

### Zoom/Pan Sluggish on Large Datasets

**Symptom:**
```
Zooming 50M-point dataset at full zoom-out takes 5+ seconds.
FPS drops below 10.
```

**Likely Causes:**
- Full-dataset MinMax downsampling on every zoom (O(N) per frame)
- Pyramid cache not built yet (first zoom-out trigger)
- MEX not compiled (pure MATLAB fallback slower)

**Solution:**

1. **Check pyramid cache status:**
   ```matlab
   hasPyramid = ~isempty(fp.Lines(1).Pyramid);
   disp(['Pyramid cached: ' mat2str(hasPyramid)]);
   ```

2. **Trigger pyramid build during first zoom-out:**
   ```matlab
   fp.render();
   % First zoom-out (~70ms with MEX, ~500ms pure MATLAB) builds level 1
   ax = fp.hAxes;
   ax.XLim = [ax.XLim(1) ax.XLim(1) + (ax.XLim(2) - ax.XLim(1)) / 100];  % Zoom to 1%
   pause(1);  % Wait for pyramid build
   % Second zoom-out at same level is instant
   ```

3. **Verify MEX compilation:**
   ```matlab
   exist('minmax_core_mex', 'file')  % Should be 3 (MEX file)
   ```
   If 0, rebuild:
   ```matlab
   build_mex();
   ```

4. **Reduce data with LTTB instead of MinMax:**
   ```matlab
   % LTTB better preserves shape at extreme zoom-out, uses pre-built pyramid
   fp.addLine(x, y, 'DownsampleMethod', 'lttb');
   ```

5. **Increase downsampling factor (lose detail):**
   ```matlab
   % Default: 2 points per pixel (min + max), reduces to 4K on 1920px screen
   % Increase to 1 point per pixel for extreme zoom-out
   FastSenseDefaults().DownsampleFactor = 1;
   ```

---

### High Memory Usage During Rendering

**Symptom:**
```
Creating FastSense for 10M points uses 300+ MB (80 MB expected).
```

**Likely Causes:**
- Downsampling buffers allocated per line (not pooled)
- Extra copies of data during upsampling on zoom-in
- Theme/graphics handle overhead

**Solution:**

1. **Monitor downsampling buffer overhead:**
   ```matlab
   % Buffers allocated once per line at render() time
   % Size = 2 * DOWNSAMPLE_FACTOR * pixelWidth * 8 bytes
   % = 2 * 2 * 1920 * 8 ≈ 61 KB per line
   % For 100 lines ≈ 6 MB — negligible
   ```

2. **Check for data duplication:**
   ```matlab
   whos  % List all variables and sizes
   % Look for multiple copies of x, y arrays
   ```

3. **Verify graphics handle efficiency:**
   ```matlab
   % Each line gets ONE graphics object (reused on zoom)
   numel(fp.Lines(1).hLine)  % Should be 1 handle, not multiple
   ```

4. **Reduce color palette overhead:**
   ```matlab
   % Themes cache color orders; each plot gets LineColorOrder copy
   % Not a memory issue (<100 KB per figure)
   ```

---

### Startup Slow After install.m

**Symptom:**
```
First FastSense() call takes 3+ seconds.
Subsequent calls fast.
```

**Likely Causes:**
- JIT compilation of large class files
- MEX initialization on first call
- Theme/graphics setup one-time cost

**Solution:**

This is expected on first MATLAB session run. Subsequent calls within same session are instant:
```matlab
tic; fp1 = FastSense(); toc;  % ~3 seconds first time
tic; fp2 = FastSense(); toc;  % ~0.1 seconds
```

No action needed — MATLAB JIT caches are persistent within session.

---

## Data & Plotting Issues

### NaN Gaps Not Rendering Correctly

**Symptom:**
```
NaN values in data shown as connected lines or markers,
not as visual gaps.
```

**Likely Causes:**
- Data not properly segmented on NaN boundaries
- Downsampling doesn't preserve NaN segment structure

**Solution:**

1. **Verify NaN in input:**
   ```matlab
   % Find NaN regions
   nanIdx = isnan(y);
   nanRuns = diff([0 nanIdx 0]);  % Detect 0→1 and 1→0 transitions
   fprintf('NaN regions: %d\n', sum(nanRuns == 1));
   ```

2. **NaN handling is automatic:**
   ```matlab
   % minmax_downsample.m explicitly handles NaN gaps
   % It splits on NaN, downsamples each segment, rejoin with NaN separators
   % No user action needed
   ```

3. **Check rendering:**
   ```matlab
   fp = FastSense();
   x = [1 2 3 NaN NaN 6 7 8];
   y = [1 2 3 NaN NaN 6 7 8];
   fp.addLine(x, y);
   fp.render();
   % Should show two disconnected line segments
   ```

4. **If still showing gap as line:**
   - Graphics object may need refresh
   ```matlab
   ax = fp.hAxes;
   ax.XLim = ax.XLim;  % Trigger update
   ```

---

### Thresholds Not Showing

**Symptom:**
```
addThreshold() called, but threshold lines don't appear after render().
```

**Likely Causes:**
- ShowViolations true but no violations exist in view
- Threshold line color matches background
- Axes limits exclude threshold value

**Solution:**

1. **Verify threshold added:**
   ```matlab
   disp(fp.Thresholds);  % Check struct array
   % Should show Value, Direction, Color, etc.
   ```

2. **Check threshold is in view:**
   ```matlab
   ax = fp.hAxes;
   thValue = 5.0;
   if thValue < ax.YLim(1) || thValue > ax.YLim(2)
       warning('Threshold %.2f outside Y view [%.2f, %.2f]', ...
           thValue, ax.YLim(1), ax.YLim(2));
       ax.YLim = [min(ax.YLim(1), thValue) max(ax.YLim(2), thValue)];
   end
   ```

3. **Check threshold color vs background:**
   ```matlab
   ax = fp.hAxes;
   fprintf('Axes color: [%.2f %.2f %.2f]\n', ax.Color(1), ax.Color(2), ax.Color(3));
   fprintf('Threshold color: [%.2f %.2f %.2f]\n', fp.Thresholds(1).Color(1), ...);
   % If similar, change threshold color
   fp.Thresholds(1).Color = [1 0 0];  % Red
   fp.render();  % Re-render with new color
   ```

4. **Check graphics object:**
   ```matlab
   % Threshold lines batched into single graphics object
   hTh = fp.hThreshLines;
   if isempty(hTh)
       disp('No threshold graphics object. Call render() first.');
   else
       disp(['XData points: ' num2str(numel(hTh.XData))]);
       disp(['YData points: ' num2str(numel(hTh.YData))]);
   end
   ```

---

### Violation Markers Missing on Zoom

**Symptom:**
```
Violation markers visible at full zoom-out,
disappear when zooming into specific region.
```

**Likely Causes:**
- Violation downsampling (pixel density culling) removes markers outside view
- Marker computation only runs for visible data range
- Binary search excludes boundary violations

**Solution:**

This is intentional — violation markers are downsampled to 1 per pixel for visual clarity:

```matlab
% To see all violations (may be cluttered):
fp = FastSense();
fp.addLine(x, y);
fp.addThreshold(thVal, 'Direction', 'upper', 'ShowViolations', true, ...
    'DownsampleViolations', false);  % Not a real parameter, but intent
```

Workaround: manually adjust `violation_cull` behavior in private function if needed:
```matlab
% Edit FastSense/private/downsample_violations.m
% Reduce pixelWidth to allow more markers per screen
```

---

### Datetime X-axis Labels Not Formatting

**Symptom:**
```
X-axis shows numeric values (733790.5) instead of dates (Jan 15 10:00).
```

**Likely Causes:**
- XType not set to 'datenum'
- Tick formatter not installed
- datenum input not recognized

**Solution:**

1. **Explicitly set XType:**
   ```matlab
   fp = FastSense();
   fp.addLine(x, y, 'XType', 'datenum');  % x contains datenum values
   fp.render();
   ```

2. **Auto-convert datetime:**
   ```matlab
   % MATLAB datetime auto-converts
   x_datetime = datetime('2024-01-01') + hours(0:1e6);
   fp.addLine(x_datetime, y);  % Automatically sets XType='datenum'
   ```

3. **Verify datenum format:**
   ```matlab
   x_sample = x(1);
   fprintf('First X value: %.6f\n', x_sample);
   % Should be ~733790 (days since Jan 1, 0000), not seconds or other unit
   
   % Convert to readable date
   datestr(x_sample, 'yyyy-mm-dd HH:MM:SS')
   ```

4. **Check tick formatter:**
   ```matlab
   ax = fp.hAxes;
   % XTickLabelInterpreter should be 'none' or 'tex'
   % XTickLabel should show formatted dates
   disp(ax.XTickLabel);
   ```

---

## Integration Issues

### Dashboard Widgets Not Updating

**Symptom:**
```
DashboardEngine widget created, but data not showing or not refreshing.
```

**Likely Causes:**
- Sensor not properly bound to widget
- Widget refresh() not called
- Live mode not started

**Solution:**

1. **Verify Sensor has data:**
   ```matlab
   sensor = SensorRegistry.get('pressure');
   if isempty(sensor.X) || isempty(sensor.Y)
       error('Sensor has no data. Call sensor.loadData() first.');
   end
   ```

2. **Check widget binding:**
   ```matlab
   widget = dashboard.addWidget('number', 1, 1, 6, 1, 'Sensor', sensor);
   % Verify sensor property set
   disp(widget.SensorObj);
   ```

3. **Manually refresh widget:**
   ```matlab
   widget.refresh();  % Force data update
   % Then check display
   ```

4. **Enable live mode:**
   ```matlab
   dashboard.setLiveMode(true);
   % Widgets refresh every 5 seconds (configurable)
   dashboard.setLiveInterval(2);  % 2 seconds instead
   ```

5. **Check widget render status:**
   ```matlab
   if ~isempty(widget.hPanel)
       disp('Widget rendered');
   else
       dashboard.render();  % Ensure dashboard rendered first
   end
   ```

---

### Event Detection Returns No Events

**Symptom:**
```
EventDetector.detect() returns empty array despite clear violations.
```

**Likely Causes:**
- Threshold never exceeded (direction mismatch)
- MinDuration filtering removing short events
- Violation data not passed to detector

**Solution:**

1. **Verify threshold and direction:**
   ```matlab
   % Check: are there points where data violates threshold?
   thVal = 5.0;
   violations_upper = y > thVal;
   violations_lower = y < thVal;
   
   fprintf('Upper violations: %d\n', sum(violations_upper));
   fprintf('Lower violations: %d\n', sum(violations_lower));
   ```

2. **Check detector configuration:**
   ```matlab
   det = EventDetector('MinDuration', 0.5);  % Debounce 0.5 seconds
   % If violations very brief, MinDuration filters them
   
   det = EventDetector('MinDuration', 0);  % Disable debounce for testing
   events = det.detect(t, y, thVal, 'upper', 'Test', 'TestSensor');
   disp(events);
   ```

3. **Verify Sensor.resolve() output:**
   ```matlab
   sensor.resolve();
   % Check ResolvedViolations field
   disp(sensor.ResolvedViolations);
   if isempty(sensor.ResolvedViolations)
       warning('Sensor has no resolved violations.');
   end
   ```

4. **Use detectEventsFromSensor() helper:**
   ```matlab
   % Simpler wrapper
   events = detectEventsFromSensor(sensor);
   disp(events);
   ```

---

### Sensor ThresholdRule Not Activating

**Symptom:**
```
StateChannel set up, ThresholdRule added with condition,
but violations not computed in expected state.
```

**Likely Causes:**
- Condition struct field names don't match StateChannel key names
- State value type mismatch (numeric vs string)
- resolve() not called after adding rules

**Solution:**

1. **Verify StateChannel key names:**
   ```matlab
   sensor = Sensor('temp');
   sc = StateChannel('machine_state');  % Key = 'machine_state'
   sc.X = [0 30 60];
   sc.Y = [0 1 2];
   sensor.addStateChannel(sc);
   
   % Rule condition must match key
   rule_condition = struct('machine_state', 1);  % Key MUST be 'machine_state'
   sensor.addThresholdRule(rule_condition, 50, 'Direction', 'upper');
   ```

2. **Check state value types:**
   ```matlab
   % Numeric state
   sc_num = StateChannel('mode');
   sc_num.X = [0 10 20];
   sc_num.Y = [0 1 2];  % Numeric values
   
   % String state
   sc_str = StateChannel('region');
   sc_str.X = [0 10 20];
   sc_str.Y = {'A', 'B', 'C'};  % Cell array of strings
   ```

3. **Call resolve() after setup:**
   ```matlab
   sensor.addStateChannel(sc);
   sensor.addThresholdRule(struct('machine_state', 1), thVal, 'Direction', 'upper');
   sensor.resolve();  % MUST call resolve() to compute violations
   ```

4. **Inspect ResolvedThresholds:**
   ```matlab
   disp(sensor.ResolvedThresholds);
   % For each threshold, check X_active (when rule is active)
   % Should have non-empty values only where condition matches
   ```

---

## Enabling Debug Logging

### FastSense Internal State

```matlab
% Add debugging to FastSense class
fp = FastSense();
fp.addLine(x, y);

% Inspect internal state before render
disp('=== Lines ===');
disp(fp.Lines);

disp('=== Thresholds ===');
disp(fp.Thresholds);

% Render with verbose output
fprintf('Rendering...\n');
fp.render();

disp('=== Rendered Handles ===');
fprintf('Figure: %s\n', mat2str(fp.hFigure));
fprintf('Axes: %s\n', mat2str(fp.hAxes));
fprintf('Lines (count): %d\n', numel([fp.Lines.hLine]));
```

### Zoom/Pan Callback Tracing

```matlab
% Manually trace updateLines() on zoom
ax = fp.hAxes;
oldXLim = ax.XLim;

fprintf('Old XLim: [%.4g, %.4g]\n', oldXLim(1), oldXLim(2));

% Simulate zoom
ax.XLim = [oldXLim(1) + 100, oldXLim(1) + 200];

newXLim = ax.XLim;
fprintf('New XLim: [%.4g, %.4g]\n', newXLim(1), newXLim(2));
fprintf('Visible range: %.4g points\n', newXLim(2) - newXLim(1));

% Check which downsampled data is displayed
hLine = fp.Lines(1).hLine;
fprintf('Line XData length: %d (downsampled)\n', numel(hLine.XData));
fprintf('Line YData length: %d\n', numel(hLine.YData));
```

### Sensor State Resolution Logging

```matlab
% Trace Sensor.resolve() decision tree
sensor = Sensor('test');
sensor.X = 0:99;
sensor.Y = randn(1, 100);

sc = StateChannel('state');
sc.X = [0 50];
sc.Y = [0 1];
sensor.addStateChannel(sc);

% Rule 1: active in state 0
sensor.addThresholdRule(struct('state', 0), 0.5, 'Direction', 'upper', 'Label', 'S0-HI');

% Rule 2: active in state 1
sensor.addThresholdRule(struct('state', 1), -0.5, 'Direction', 'lower', 'Label', 'S1-LO');

fprintf('=== Before resolve ===\n');
disp(sensor.ResolvedThresholds);

sensor.resolve();

fprintf('=== After resolve ===\n');
disp(sensor.ResolvedThresholds);

% Check which violations were found per rule
for i = 1:numel(sensor.ResolvedThresholds)
    th = sensor.ResolvedThresholds(i);
    nViol = sum(~isnan(th.Y) & th.Violations);
    fprintf('Rule %d (%s): %d violations\n', i, th.Label, nViol);
end
```

### Event Detection Tracing

```matlab
% Verbose event detection
det = EventDetector('MinDuration', 0.5);

% Instrument with callback
det.OnEventStart = @(event) fprintf(...
    '[EVENT] %s | %s (%s) | peak=%.2f | dur=%.2f\n', ...
    event.SensorName, event.ThresholdLabel, event.Direction, ...
    event.PeakValue, event.Duration);

events = det.detect(t, y, thVal, 'upper', 'MyThreshold', 'Sensor1');

fprintf('Total events: %d\n', numel(events));
for i = 1:numel(events)
    e = events(i);
    fprintf('Event %d: [%.2f, %.2f] → peak=%.4f\n', ...
        i, e.StartTime, e.EndTime, e.PeakValue);
end
```

---

## Collecting Diagnostic Information for Bug Reports

When reporting issues, include:

### 1. Environment

```matlab
%% environment_diagnostics.m
fprintf('=== MATLAB/Octave Version ===\n');
fprintf('%s\n', version);

fprintf('\n=== Computer Info ===\n');
fprintf('Architecture: %s\n', computer('arch'));
fprintf('Processor: %s\n', getenv('PROCESSOR_IDENTIFIER'));

fprintf('\n=== Memory ===\n');
m = memory;
fprintf('Available: %.2f GB\n', m.MemAvailableAllArrays / 1e9);
fprintf('Physical: %.2f GB\n', m.PhysicalMemory.Available / 1e9);

fprintf('\n=== Installed Compilers ===\n');
cc = mex.getCompilerConfigurations('C');
for i = 1:numel(cc)
    fprintf('%s: %s\n', cc(i).Name, cc(i).Location);
end

fprintf('\n=== FastPlot Paths ===\n');
which FastSense
which Sensor
which DashboardEngine
```

### 2. Minimal Reproducible Example

```matlab
%% minimal_repro.m
% Simplest code that triggers the issue
fp = FastSense();
x = linspace(0, 100, 1e7);
y = sin(x) + 0.1*randn(size(x));
fp.addLine(x, y);
fp.addThreshold(0.8, 'Direction', 'upper');

try
    fp.render();
catch ME
    fprintf('ERROR: %s\n', ME.message);
    fprintf('Stack:\n');
    for i = 1:numel(ME.stack)
        s = ME.stack(i);
        fprintf('  %s (line %d)\n', s.name, s.line);
    end
end
```

### 3. Data Characteristics

```matlab
%% data_diagnostics.m
fprintf('=== Data Info ===\n');
fprintf('Length: %d points\n', numel(x));
fprintf('X range: [%.4g, %.4g]\n', min(x), max(x));
fprintf('X monotonic: %s\n', mat2str(all(diff(x) > 0)));
fprintf('X NaN: %d\n', sum(isnan(x)));

fprintf('Y range: [%.4g, %.4g]\n', min(y), max(y));
fprintf('Y NaN: %d\n', sum(isnan(y)));
fprintf('Y
