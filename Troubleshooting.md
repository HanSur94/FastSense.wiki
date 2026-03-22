# Troubleshooting

## Overview

FastSense and related libraries are designed to be robust across MATLAB and Octave platforms. This page provides solutions for common issues organized by category.

**Use the navigation below to find your problem:**

```mermaid
graph TD
    A["🔧 Troubleshooting Guide"] --> B["Installation & Setup"]
    A --> C["Runtime Errors"]
    A --> D["Performance Issues"]
    A --> E["Visualization Problems"]
    A --> F["Data & Storage"]
    A --> G["Dashboard & UI"]
    
    B --> B1["MEX Compilation Fails"]
    B --> B2["Path/Library Not Found"]
    B --> B3["Octave Compatibility"]
    
    C --> C1["Out of Memory"]
    C --> C2["Segmentation Fault"]
    C --> C3["Class/Function Not Found"]
    
    D --> D1["Slow Rendering"]
    D --> D2["Zoom/Pan Lags"]
    D --> D3["Downsampling Issues"]
    
    E --> E1["Thresholds Not Showing"]
    E --> E2["Axes Labels Wrong"]
    E --> E3["Colors/Themes Not Applied"]
    
    F --> F1["File I/O Errors"]
    F --> F2["Data Corruption"]
    F --> F3["SQLite Issues"]
    
    G --> G1["Dashboard Won't Open"]
    G --> G2["Widgets Not Rendering"]
    G --> G3["Live Mode Not Updating"]
```

---

## Installation & Setup

### MEX Compilation Fails

**Symptom:**
```
Error: mex failed. Check the compiler settings and that the MEX file name is properly specified.
Error: "simd_utils.h: No such file or directory"
```

**Likely Causes:**
- Compiler not installed or misconfigured
- Source directory path contains spaces or special characters
- SIMD instruction set not supported on your CPU

**Solution:**

1. **Verify compiler is installed:**
   - **MATLAB:** `mex -setup C` should list a configured compiler
   - **Octave:** `which mkoctfile` should return a path

2. **Check CPU SIMD support:**
   - **Windows/Linux/Mac (x86_64):** Run `cat /proc/cpuinfo | grep avx2` (Linux) or equivalent. Most modern CPUs support AVX2 (2013+)
   - **ARM64:** NEON should be available on all ARM64 processors

3. **Force fallback compilation:**
   ```matlab
   % Edit build_mex.m line ~40:
   flags = [baseFlags, ' -DUSE_SCALAR_ONLY'];  % Compile without SIMD
   install()  % Re-run build
   ```

4. **Clean and rebuild:**
   ```matlab
   % Delete old MEX files
   delete('libs/FastSense/private/*.mexw64');      % Windows
   delete('libs/FastSense/private/*.mex*64');     % Linux
   delete('libs/FastSense/private/*.mexmaca64');  % Mac
   
   % Rebuild
   install()
   ```

5. **Check for path issues:**
   - Ensure FastSense repo path does **not** contain spaces: `'/Users/My Name/FastSense'` → move to `'/Users/myname/FastSense'`
   - Use absolute paths in `build_mex.m` if relative paths fail

6. **Enable verbose output:**
   ```matlab
   % In build_mex.m, change compile line:
   eval(sprintf('%s -v %s', compiler_cmd, src_files));  % -v for verbose
   ```

**Still failing?** See [Collecting Diagnostic Info](#collecting-diagnostic-information) and open an issue with the full compiler output.

---

### Path/Library Not Found

**Symptom:**
```
Undefined function or variable 'FastSense'.
Undefined function or variable 'Sensor'.
```

**Likely Causes:**
- `install.m` not run after cloning
- Path corrupted (old FastSense path still referenced)
- Working directory is wrong

**Solution:**

1. **Run installation:**
   ```matlab
   cd /path/to/FastSense
   install()  % Adds all paths, compiles MEX
   ```

2. **Verify paths were added:**
   ```matlab
   which FastSense   % Should return path/to/libs/FastSense/FastSense.m
   which Sensor      % Should return path/to/libs/SensorThreshold/Sensor.m
   ```

3. **Clear stale paths:**
   ```matlab
   rmpath('/old/path/to/FastSense')  % Remove old installations
   restoredefaultpath                 % Reset to factory defaults
   install()                          % Fresh install
   ```

4. **Check `savepath` state (MATLAB only):**
   ```matlab
   % If paths don't persist after restart:
   savepath  % Save paths to userpath
   ```

5. **For Octave**, edit `~/.octaverc` to add:
   ```octave
   addpath('/path/to/FastSense/libs/FastSense');
   addpath('/path/to/FastSense/libs/Dashboard');
   addpath('/path/to/FastSense/libs/EventDetection');
   addpath('/path/to/FastSense/libs/SensorThreshold');
   addpath('/path/to/FastSense/libs/WebBridge');
   ```

---

### Octave Compatibility

**Symptom:**
- MATLAB code runs fine, Octave throws `error: ...`
- `PostSet` listeners not working
- Datetime objects don't exist

**Likely Causes:**
- Feature not available in GNU Octave (older syntax or missing class)
- Octave version < 6.0

**Solution:**

1. **Check Octave version:**
   ```octave
   version  % Should be >= 6.0
   ```

2. **Disable MATLAB-only features:**
   ```matlab
   if ~isempty(ver('octave'))
       % Running in Octave
       % Disable: PostSet listeners, datetime objects, newer graphics features
       use_postset = false;
   else
       use_postset = true;
   end
   ```

3. **Datetime workaround (Octave):**
   ```matlab
   % Instead of:
   x = datetime(2024, 1, 1):hours(1):datetime(2024, 1, 2);
   
   % Use datenum:
   x = datenum([2024 1 1 0 0 0]):hours(1)/24:datenum([2024 1 2 0 0 0]);
   ```

4. **Run Octave tests separately:**
   ```matlab
   % In Octave, run:
   run_all_tests()  % Auto-detects Octave and runs function-based tests
   ```

---

## Runtime Errors

### Out of Memory

**Symptom:**
```
Error: Out of memory. Type 'help memory' for usage information.
```

**Likely Causes:**
- Dataset larger than available RAM
- Multiple large FastSense plots loaded simultaneously
- Pyramid cache / downsampling buffers not cleaned up

**Solution:**

1. **Enable disk-backed storage for large datasets:**
   ```matlab
   fp = FastSense();
   fp.addLine(X, Y, 'StorageMode', 'disk', 'MemoryLimit', 2e9);  % 2 GB limit
   fp.render();
   ```
   This routes data > 2 GB to SQLite automatically.

2. **Use `FastSenseDataStore` directly:**
   ```matlab
   store = FastSenseDataStore('my_large_data.mat', 'X', 't', 'Y', 'signal');
   fp = FastSense();
   fp.addLine(store);
   fp.render();
   ```

3. **Process in chunks (for 100M+ points):**
   ```matlab
   chunk_size = 1e6;  % 1M points per chunk
   for i = 1:chunk_size:numel(X)
       idx = i:min(i+chunk_size-1, numel(X));
       % Process X(idx), Y(idx)
   end
   ```

4. **Clear unused variables:**
   ```matlab
   % After creating FastSense/Sensor, you can free original arrays
   clear X Y       % Original data now owned by FastSense
   fp.render();    % Only visible points in memory during render
   ```

5. **Monitor memory during live mode:**
   ```matlab
   % In FastSenseDefaults.m or before startLive():
   FastSenseDefaults.LiveMemoryLimit = 1e9;  % 1 GB max
   ```

**Verification:**
```matlab
memory  % MATLAB: show memory usage
ps aux | grep octave  % Octave: monitor process size
```

---

### Segmentation Fault

**Symptom:**
```
Segmentation violation detected at ... PC ...
Octave encountered a fatal error and exited.
```

**Likely Causes:**
- MEX function accessing invalid memory (heap corruption, out-of-bounds access)
- Octave crash in a subprocess during testing
- Graphics handle use-after-free (deleting figure while FastSense still references it)

**Solution:**

1. **Identify the failing MEX function:**
   ```matlab
   % Disable MEX, use pure MATLAB:
   edit libs/FastSense/build_mex.m
   % Comment out all mex() calls
   % This forces fallback to pure-MATLAB implementations
   ```

2. **Isolate the crash with a minimal script:**
   ```matlab
   % Try with increasing data size:
   x = linspace(0, 10, 1e6);
   y = sin(x) + randn(size(x)) * 0.1;
   
   fp = FastSense();
   fp.addLine(x, y);
   fp.render();  % Does this crash?
   
   % If yes, try without MEX:
   % ... (disable MEX as above)
   ```

3. **Check for double-free in dashboard code:**
   ```matlab
   % Make sure you're not deleting figures while widgets are active:
   de = DashboardEngine('Name', 'Test');
   w = FastSenseWidget('Sensor', mySensor);
   de.addWidget(w);
   de.render();
   
   pause(5);
   % Don't do this:
   close(de.hFigure);   % Deletes while widgets still reference children
   
   % Do this instead:
   de.delete();  % Proper cleanup
   ```

4. **Run Octave tests with crash resilience:**
   ```matlab
   % tests/run_all_tests.m already isolates tests in subprocesses
   % If a test crashes, others continue:
   run_all_tests()
   ```

5. **Enable debug symbols for MEX:**
   ```matlab
   % In build_mex.m:
   CFLAGS = [CFLAGS, ' -g'];  % Add debug symbols
   % Then rebuild and use a debugger (lldb, gdb)
   ```

**Report with debug info:**
```matlab
% Collect detailed crash info:
system('ulimit -c unlimited');  % Enable core dump
% ... reproduce crash ...
system('gdb -c core -ex bt');  % Get backtrace
```

---

### Class/Function Not Found

**Symptom:**
```
Undefined function or variable 'Sensor'.
Undefined function or variable 'Threshold'.
Error: class definition required for superclass 'handle'
```

**Likely Causes:**
- Private functions not on path (tested files call `addpath('private')`)
- Class syntax not recognized (Octave < 5.0 doesn't support `classdef`)
- Name collision with MATLAB built-in functions

**Solution:**

1. **Check MATLAB/Octave version:**
   ```matlab
   ver                % Show version info
   version -release   % Show release year
   ```
   Minimum: MATLAB R2018b, Octave 5.0

2. **For private functions in tests:**
   ```matlab
   % tests/add_fastsense_private_path.m does this automatically:
   addpath(genpath('libs/FastSense/private'));  % Exposes private functions for tests
   ```

3. **Check for name collisions:**
   ```matlab
   which -all Sensor   % Show all definitions
   which Sensor        % Show which one is used
   
   % If collision:
   clear all           % Clear workspace
   close all           % Close figures
   % Reload paths with proper priority
   ```

4. **Verify class definition:**
   ```matlab
   % Sensor.m should start with:
   classdef Sensor < handle
       properties
           ...
       end
   end
   
   % If syntax error, check file encoding (should be UTF-8)
   ```

---

## Performance Issues

### Slow Rendering

**Symptom:**
- First `render()` call takes 10+ seconds on 1M points
- Downsampling appears to hang
- MEX functions not being called

**Likely Causes:**
- MEX not compiled (falling back to slow pure-MATLAB)
- `DownsampleFactor` set too high (forcing full-size pyramids)
- Bad downsampling algorithm choice (LTTB vs MinMax)

**Solution:**

1. **Verify MEX is loaded:**
   ```matlab
   % Check MEX compilation status:
   which binary_search_mex
   which minmax_core_mex
   which lttb_core_mex
   
   % If empty, MEX not compiled. Compile:
   install()
   ```

2. **Check downsampling method:**
   ```matlab
   fp = FastSense('DefaultDownsampleMethod', 'minmax');  % Fast
   % vs
   fp = FastSense('DefaultDownsampleMethod', 'lttb');    % Slower but better shape
   
   % For interactive plots:
   fp.DownsampleFactor = 2;  % MinMax is fine, zoom out quickly
   
   % For publication quality:
   fp.DownsampleFactor = 0.5;  % LTTB, full detail preserved
   ```

3. **Enable progress reporting:**
   ```matlab
   fp = FastSense('ShowProgress', true, 'DeferDraw', false);
   fp.addLine(X, Y);
   fp.render();  % Console shows downsampling progress
   ```

4. **Profile the bottleneck:**
   ```matlab
   profile on
   fp = FastSense();
   fp.addLine(X, Y);
   fp.render();
   profile off
   profview  % Show timing breakdown
   ```

5. **Benchmark rendering time:**
   ```matlab
   % Run benchmarks:
   cd benchmarks/
   benchmark  % Full suite
   % or individual:
   run('benchmark.m')  % Compare FastSense vs plot()
   run('benchmark_zoom.m')  % Zoom performance
   ```

---

### Zoom/Pan Lags

**Symptom:**
- Zooming causes 1-2 second freezes
- Pan is jittery
- Frame rate drops below 30 FPS during zoom

**Likely Causes:**
- Viewport re-downsampling is slow (O(N) work per zoom)
- Graphics rendering saturated (too many violation markers)
- Live mode timer interfering with zoom callbacks

**Solution:**

1. **Reduce rendered violations per threshold:**
   ```matlab
   % Default: all violations are marked
   fp.addThreshold(80, 'Direction', 'upper', 'ShowViolations', true);
   
   % Better: cull to screen resolution
   fp.addThreshold(80, 'Direction', 'upper', 'ShowViolations', true, 'CullToPixels', true);
   
   % Or disable markers for non-critical thresholds:
   fp.addThreshold(80, 'Direction', 'upper', 'ShowViolations', false);  % Just the line
   ```

2. **Use MinMax downsampling for zoom performance:**
   ```matlab
   fp = FastSense('DefaultDownsampleMethod', 'minmax');  % Faster zoom
   fp.addLine(X, Y, 'DownsampleMethod', 'minmax');
   ```

3. **Pause live mode during zoom:**
   ```matlab
   % In your app, before user zooms:
   fp.stopLive();
   % User zooms/pans interactively...
   pause(5);
   fp.startLive();  % Resume polling after interaction
   ```

4. **Measure zoom latency:**
   ```matlab
   % Enable frame rate display:
   toolbar = FastSenseToolbar(fp);
   % (Shows FPS during zoom in toolbar)
   ```

---

### Downsampling Issues

**Symptom:**
- Visual artifacts when zoomed out (missed peaks/spikes)
- Downsampling seems to skip important features
- LTTB and MinMax produce very different results

**Likely Causes:**
- `DownsampleFactor` set too aggressively (forcing extreme reduction)
- Pyramid level selection wrong (using coarse level instead of fine level)
- LTTB parameters not tuned for signal characteristics

**Solution:**

1. **Understand downsampling trade-offs:**
   ```
   MinMax:  Preserves extrema (peaks, valleys) — best for finding spikes
   LTTB:    Preserves overall shape — best for trend visualization
   ```

2. **Check downsampling ratio:**
   ```matlab
   % View the current downsampling applied:
   fp = FastSense();
   fp.addLine(X, Y);
   fp.render();
   
   % In zoom callback or after render:
   fprintf('Downsampled to %d points (ratio: %.2f)\n', ...
       numel(fp.Lines(1).PlotX), numel(X) / numel(fp.Lines(1).PlotX));
   ```

3. **Adjust downsampling aggressiveness:**
   ```matlab
   % More aggressive (fewer points retained):
   fp.DownsampleFactor = 4;  % Keep ~numel(X)/4 points
   
   % Less aggressive (more points, higher quality):
   fp.DownsampleFactor = 0.5;  % Keep ~2*numel(X) points (no downsampling if already small)
   ```

4. **Compare side-by-side:**
   ```matlab
   % benchmarks/example_lttb_vs_minmax.m does this:
   % Shows 50M-point sinusoid with both methods
   run('examples/example_lttb_vs_minmax.m')
   ```

5. **Verify pyramid cache:**
   ```matlab
   % Check if MultiResolutionPyramid is being used:
   if isprop(fp.Lines(1), 'PyramidX') && ~isempty(fp.Lines(1).PyramidX)
       fprintf('Pyramid cache active (%d levels)\n', numel(fp.Lines(1).PyramidX));
   end
   ```

---

## Visualization Problems

### Thresholds Not Showing

**Symptom:**
- `addThreshold()` or `addSensor()` called, but no lines/markers visible
- Threshold resolution appears to have no effect

**Likely Causes:**
- Thresholds added but `render()` not called yet
- Threshold value outside current axis range
- `ShowViolations` disabled for all thresholds

**Solution:**

1. **Call render() after adding thresholds:**
   ```matlab
   fp = FastSense();
   fp.addLine(X, Y);
   fp.addThreshold(80, 'Direction', 'upper', 'Label', 'High Alarm');
   fp.render();  % Must call this!
   ```

2. **Check threshold visibility:**
   ```matlab
   % Query thresholds after render:
   thresholds = fp.Thresholds;  % struct array
   fprintf('Thresholds: %d\n', numel(thresholds));
   for i = 1:numel(thresholds)
       fprintf('  %s: value=%.2f, show_violations=%d\n', ...
           thresholds(i).Label, thresholds(i).Value, thresholds(i).ShowViolations);
   end
   ```

3. **Verify axis limits include threshold:**
   ```matlab
   ax = gca;
   ylim_current = get(ax, 'YLim');
   fprintf('Axis Y range: [%.2f, %.2f]\n', ylim_current(1), ylim_current(2));
   
   % If threshold is outside range:
   set(ax, 'YLim', [min(ylim_current(1), 80-10), max(ylim_current(2), 80+10)]);
   ```

4. **Toggle violations visibility:**
   ```matlab
   % If no markers are showing:
   fp.setViolationsVisible(true);
   
   % Or explicitly on each threshold:
   fp.Thresholds(1).ShowViolations = true;
   fp.updateViolations();  % Re-render markers
   ```

5. **For Sensor-based thresholds:**
   ```matlab
   sensor = Sensor('Key', 'my_sensor');
   sensor.X = X;
   sensor.Y = Y;
   sensor.addThresholdRule(struct('mode', 1), 80, 'Direction', 'upper', 'Label', 'Alarm');
   % Resolve BEFORE plotting:
   [thresholds, violations] = sensor.resolve();
   
   fp = FastSense();
   fp.addSensor(sensor);  % Sensor data + resolved thresholds
   fp.render();
   ```

---

### Axes Labels Wrong

**Symptom:**
- X-axis shows numbers instead of dates
- Y-axis label missing or wrong
- Tick formatting doesn't match data

**Likely Causes:**
- `XType` not set (or auto-detection failed)
- Axis labels not configured
- Datetime conversion error

**Solution:**

1. **Explicitly set XType for datetime data:**
   ```matlab
   x = datenum('2024-01-01'):1:datenum('2024-01-02');  % 86400 points
   y = sin((x - x(1)) * 2*pi/100) + randn(size(x))*0.1;
   
   fp = FastSense();
   fp.addLine(x, y, 'XType', 'datenum');  % Explicit
   fp.render();
   ```

2. **For MATLAB datetime objects (auto-conversion):**
   ```matlab
   t = datetime(2024, 1, 1):hours(1):datetime(2024, 1, 2);
   y = sin((1:numel(t))*2*pi/100) + randn(size(t))*0.1;
   
   x = datenum(t);  % Convert to datenum explicitly
   fp = FastSense();
   fp.addLine(x, y, 'XType', 'datenum');
   fp.render();
   ```

3. **Set Y-axis label from sensor:**
   ```matlab
   sensor = Sensor('Key', 'temperature');
   sensor.Units = '°C';
   sensor.X = X;
   sensor.Y = Y;
   
   fp = FastSense();
   fp.addSensor(sensor);
   fp.render();
   % Y label automatically set to sensor.Units
   ```

4. **Manual axis label configuration:**
   ```matlab
   fp = FastSense();
   fp.addLine(X, Y);
   fp.render();
   
   ax = gca;
   set(ax, 'XLabel', text('String', 'Time (UTC)'));
   set(ax, 'YLabel', text('String', 'Temperature (K)'));
   ```

5. **Check datetime tick formatter:**
   ```matlab
   % If datetime ticks look wrong on zoom:
   if isprop(fp, 'XType') && strcmp(fp.XType, 'datenum')
       % Formatter should auto-adjust on zoom
       % Verify it's installed:
       ax = gca;
       xtickformat = get(ax, 'XTickLabelMode');
       fprintf('XTickLabelMode: %s\n', xtickformat);
   end
   ```

---

### Colors/Themes Not Applied

**Symptom:**
- Custom theme colors not appearing
- Background color not changing
- Line colors still default despite theme

**Likely Causes:**
- Theme not passed to constructor or applied after render
- Per-line color override taking precedence
- Graphics handles invalidated on re-render

**Solution:**

1. **Pass theme to constructor:**
   ```matlab
   % Correct:
   fp = FastSense('Theme', 'dark');
   fp.addLine(X, Y);
   fp.render();
   
   % Wrong (theme ignored if set after render):
   fp = FastSense();
   fp.addLine(X, Y);
   fp.render();
   fp.Theme = 'dark';  % Too late!
   ```

2. **Re-apply theme after render:**
   ```matlab
   fp.render();
   fp.reapplyTheme('dark');  % Updates all graphics
   ```

3. **Check theme validity:**
   ```matlab
   themes = FastSenseDefaults().Themes;
   fprintf('Available themes: %s\n', strjoin(fieldnames(themes), ', '));
   
   % Verify theme structure:
   theme = FastSenseTheme('dark');
   disp(theme)  % Show all fields
   ```

4. **Override per-line color (takes precedence):**
   ```matlab
   % Theme color is overridden:
   fp.addLine(X, Y, 'Color', [1 0 0]);  % Red, ignores theme
   
   % To use theme color:
   fp.addLine(X, Y);  % Use color from theme
   ```

5. **For dashboards, apply to all widgets:**
   ```matlab
   de = DashboardEngine('Name', 'Test', 'Theme', 'dark');
   w1 = FastSenseWidget('Sensor', s1);
   w2 = NumberWidget('Sensor', s2);
   de.addWidget(w1);
   de.addWidget(w2);
   de.render();
   % All widgets inherit 'dark' theme
   ```

---

## Data & Storage

### File I/O Errors

**Symptom:**
```
Error reading file: File not found or permission denied.
Error: Cannot open database file.
```

**Likely Causes:**
- File path not found or typo
- Insufficient read/write permissions
- Database file locked (another process using it)

**Solution:**

1. **Verify file existence:**
   ```matlab
   filepath = 'data/sensor_data.mat';
   if isfile(filepath)
       fprintf('File found: %s\n', filepath);
   else
       fprintf('File NOT found: %s\n', filepath);
       % Check current directory:
       fprintf('Current dir: %s\n', pwd());
       % List files:
       dir('data/')
   end
   ```

2. **Use absolute paths:**
   ```matlab
   % Safer:
   filepath = fullfile(pwd(), 'data', 'sensor_data.mat');
   
   % Or:
   filepath = '/home/user/fastense/data/sensor_data.mat';
   ```

3. **Check file permissions:**
   ```matlab
   % MATLAB:
   fileattrib(filepath)  % Show read/write permissions
   
   % Octave / Unix:
   system(['ls -la ', filepath])
   ```

4. **For SQLite database locks:**
   ```matlab
   % Close any open connections first:
   clear store  % Delete FastSenseDataStore instance
   
   % Then try to re-open:
   store = FastSenseDataStore(filepath);
   ```

5. **For .mat files accessed by multiple processes:**
   ```matlab
   % Use file locking:
   fid = fopen('data/sensor_data.mat', 'r');
   if fid < 0
       error('Cannot open file (locked or permission denied)');
   end
   % Read data...
   fclose(fid);
   ```

---

### Data Corruption

**Symptom:**
- Values read from disk differ from original
- SQLite returns `NaN` or zeros when data was non-zero
- Threshold resolution produces wrong violations

**Likely Causes:**
- BLOB serialization/deserialization mismatch
- Endianness issue (big-endian vs little-endian)
- Incomplete writes to SQLite

**Solution:**

1. **Verify data integrity after write:**
   ```matlab
   % Original:
   original_X = 1:1000;
   original_Y = sin(original_X/100);
   
   % Write to disk:
   store = FastSenseDataStore('test.fpdb');
   store.addData(original_X, original_Y);
   
   % Read back:
   [read_X, read_Y] = store.getDataInRange(1, 1000);
   
   % Compare:
   assert(isequal(original_X, read_X), 'X mismatch!');
   assert(allclose(original_Y, read_Y, 1e-14), 'Y mismatch!');
   
   function result = allclose(a, b, tol)
       result = max(abs(a - b)) < tol;
   end
   ```

2. **Check BLOB encoding (mksqlite):**
   ```matlab
   % Test round-trip:
   data = rand(1, 100);
   % Store and retrieve:
   % (mksqlite internally handles endianness)
   
   % If reading from SQLite directly, check BLOB header:
   % Header format: [magic(4)] [class_id(1)] [ndim(1)] [dims(4*ndim)]
   ```

3. **Enable SQLite integrity checks:**
   ```matlab
   % After writing:
   db = sqlite3.open('test.fpdb');
   result = db.execute('PRAGMA integrity_check');
   if strcmp(result{1}, 'ok')
       fprintf('Database integrity verified\n');
   else
       fprintf('Database corruption detected: %s\n', result{1});
   end
   ```

4. **Force full re-write if corruption suspected:**
   ```matlab
   % Delete corrupted file:
   delete('test.fpdb');
   delete('test.fpdb-shm');
   delete('test.fpdb-wal');
   
   % Re-create:
   store = FastSenseDataStore('test.fpdb');
   store.addData(X, Y);
   ```

---

### SQLite Issues

**Symptom:**
```
Error: unable to open database file
Error: database table is locked
Error: attempt to write a readonly database
```

**Likely Causes:**
- Multiple processes accessing same database
- File system read-only (mounted read-only, insufficient permissions)
- SQLite journal/WAL files not cleaned up
- Disk full

**Solution:**

1. **Enable Write-Ahead Logging (WAL) for concurrency:**
   ```matlab
   store = FastSenseDataStore('my_data.fpdb');
   store.enableWAL(true);  % Allows concurrent reads during writes
   ```

2. **Check database write-ability:**
   ```matlab
   filepath = 'my_data.fpdb';
   if ~isfile(filepath)
       % Create empty test database:
       store = FastSenseDataStore(filepath);
       clear store;
   end
   
   % Check if writable:
   fid = fopen(filepath, 'a');
   if fid < 0
       error('Database file not writable (permissions or read-only filesystem)');
   end
   fclose(fid);
   ```

3. **Clean up WAL files if they accumulate:**
   ```matlab
   % After all writes are done:
   filepath = 'my_data.fp
