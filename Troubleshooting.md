# Troubleshooting Guide

## Common Installation Issues

### Symptom: `install.m` fails with "MEX compilation error"

**Likely Cause:**  
Your C/C++ compiler is not installed or not properly configured for MATLAB/Octave.

**Solution:**
1. **Check compiler availability:**
   ```matlab
   cc = mex.getCompilerConfigurations('C');
   if isempty(cc)
       error('No C compiler configured. Install Microsoft Visual Studio (Windows) or Xcode/GCC (macOS/Linux).');
   end
   ```

2. **Install compiler:**
   - **MATLAB R2020b+ (Windows):** Install [Microsoft Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) (free) with C++ workload
   - **MATLAB R2020b+ (macOS):** Install [Xcode Command Line Tools](https://developer.apple.com/download/all/) (`xcode-select --install`)
   - **MATLAB R2020b+ (Linux):** Install GCC (`sudo apt-get install build-essential` on Ubuntu/Debian)
   - **Octave:** Uses system compiler (usually pre-installed); if missing, install via package manager

3. **Rerun install:**
   ```matlab
   install;  % Will now skip past MEX compilation if compiler present
   ```

### Symptom: `Can't find mksqlite` or tests fail with "Undefined function 'mksqlite'"

**Likely Cause:**  
MEX files were not compiled, or the compiled binary is not on the path.

**Solution:**

```matlab
% Force MEX rebuild (skip cached version)
setenv('FASTSENSE_SKIP_BUILD', '0');
build_mex();

% Verify compilation succeeded
if exist('mksqlite', 'file') == 3
    disp('mksqlite MEX compiled successfully');
else
    disp('mksqlite MEX not found - falling back to pure MATLAB');
end

% Run tests to confirm
tests/run_all_tests.m;
```

If `mksqlite` is still missing after `build_mex()`:
- **MATLAB on Windows:** Check `libs/FastSense/*.mexw64` files exist
- **MATLAB on macOS/Linux:** Check `libs/FastSense/*.mexmaci64` or `.mexa64` files exist
- **Octave:** Check for `.mex` files in same directory

### Symptom: `Path addition failed` or "libs/ not found"

**Likely Cause:**  
You ran `install.m` from the wrong directory.

**Solution:**
```matlab
cd /path/to/FastSense/repo;  % Change to repo root
install;  % Then run install
```

The `install.m` script expects to run from the project root (where `libs/`, `examples/`, `tests/` directories are visible).

---

## Runtime Issues

### Symptom: FastSense plot is slow or unresponsive during zoom/pan

**Likely Cause:**  
Downsampling algorithm is not optimal for your data, or MEX acceleration is disabled.

**Solution:**

1. **Verify MEX acceleration is available:**
   ```matlab
   fp = FastSense();
   fp.addLine(randn(1, 1e7), 'DownsampleMethod', 'minmax');  % Force minmax
   tic; fp.render(); toc;  % Should be <1 second for 10M points
   ```

2. **Switch downsampling method:**
   ```matlab
   fp.DownsampleMethod = 'lttb';  % Try LTTB (preserves shape)
   % vs.
   fp.DownsampleMethod = 'minmax';  % MinMax (preserves peaks)
   ```

3. **Enable MEX (if available):**
   - Check that `mksqlite` and SIMD kernels are compiled: `which mksqlite`
   - If not found, rerun `build_mex()` as described above

4. **Reduce data size for testing:**
   ```matlab
   fp.addLine(randn(1, 100000), 'DownsampleMethod', 'minmax');
   fp.render();  % Should be instant (~10ms)
   ```

### Symptom: Dashboard widgets not updating during live mode

**Likely Cause:**  
Live polling interval is too long, or file path is invalid.

**Solution:**

```matlab
d = DashboardEngine('Name', 'Live Dashboard');
d.LiveInterval = 1;  % Poll every 1 second (default 5)
d.startLive();

% Check that widgets have valid data sources:
for i = 1:numel(d.Widgets)
    w = d.Widgets{i};
    disp([w.Title, ': ', class(w)]);
end

d.stopLive();
```

### Symptom: `Error: SensorTag constructor requires 'X' and 'Y'`

**Likely Cause:**  
Missing required data arrays in SensorTag construction.

**Solution:**
```matlab
% WRONG:
st = SensorTag('pressure');  % Error: no X, Y

% CORRECT:
x = linspace(0, 100, 1000);
y = 50 + 5*sin(x);
st = SensorTag('pressure', 'X', x, 'Y', y, 'Units', 'psi');
```

---

## Data & Storage Issues

### Symptom: "DataStore file too large" or out-of-memory errors

**Likely Cause:**  
FastSenseDataStore SQLite file is growing without bounds.

**Solution:**

```matlab
% Check DataStore file size
d = FastSenseDataStore('pressure_data.fpdb');
disp(['NumPoints: ', num2str(d.NumPoints)]);
disp(['Approx size: ', num2str(d.NumPoints * 24 / 1e9), ' GB']);  % ~24 bytes per point + overhead

% Clean old data (if applicable)
% Manual: delete the .fpdb file and reconstruct from raw data

% Limit data retention by downsampling old chunks
% (not yet automated; manual cleanup recommended)
```

### Symptom: `Error reading from disk-backed sensor` or corrupted data

**Likely Cause:**  
SQLite database file is corrupt or chunks were written incompletely.

**Solution:**

```matlab
% Rebuild from raw data
clear all;  % Free handles

% Delete corrupted file
if exist('pressure_data.fpdb', 'file') == 2
    delete('pressure_data.fpdb');
end

% Recreate with fresh data
x = linspace(0, 100, 1e6);
y = randn(1, 1e6);
d = FastSenseDataStore('pressure_data.fpdb', x, y);

% Verify
[x_out, y_out] = d.getRange(0, 100);
assert(numel(x_out) == 1e6, 'Rebuild failed');
```

---

## Debugging & Diagnostic Information

### Enable Verbose Logging

```matlab
% Add logging to FastSense render pipeline
fp = FastSense('Theme', 'dark');
fp.DeferDraw = false;  % Force immediate drawing (slower but shows progress)
fp.ShowProgress = true;  % Print progress bar

fp.addLine(randn(1, 1e7));
tic; fp.render(); toc;  % Will show downsampling progress
```

### Collect Diagnostic Information for Bug Reports

If you encounter an error, gather this information before opening an issue:

```matlab
%% 1. FastSense version and environment
disp('=== ENVIRONMENT ===');
disp(['MATLAB/Octave: ', version]);
disp(['FastSense root: ', which('FastSense')]);

%% 2. Verify installation
disp('=== INSTALLATION CHECK ===');
fprintf('libraries present:\n');
for lib = {'FastSense', 'SensorThreshold', 'EventDetection', 'Dashboard', 'WebBridge'}
    p = which([lib{1} '.m']);
    if isempty(p)
        fprintf('  %s: NOT FOUND\n', lib{1});
    else
        fprintf('  %s: %s\n', lib{1}, fileparts(p));
    end
end

%% 3. MEX compilation status
disp('=== MEX ACCELERATION ===');
mex_files = {'binary_search_mex', 'minmax_core_mex', 'lttb_core_mex', 'mksqlite'};
for mex = mex_files
    if exist(mex{1}, 'file') == 3
        fprintf('%s: AVAILABLE\n', mex{1});
    else
        fprintf('%s: NOT COMPILED (will use pure-MATLAB fallback)\n', mex{1});
    end
end

%% 4. Your code snippet (minimal reproducible example)
% Paste your failing code here and run it

%% 5. Full error output
% Copy the complete error message and stack trace
```

**Share this diagnostic output with your issue report.**

---

## Advanced Troubleshooting: Memory & Performance Profiling

### Identify Memory Bottlenecks

```matlab
profile on;  % Start MATLAB's built-in profiler
fp = FastSense();
fp.addLine(randn(1, 1e7));
fp.render();
profile off;

profile viewer;  % View results interactively (MATLAB only)
```

### Benchmark Your System

```matlab
% Run the official benchmark suite
scripts/run_ci_benchmark();

% Or manually profile a simple case
x = linspace(0, 100, 1e7);
y = sin(x) + 0.01*randn(size(x));

fp = FastSense();
tic;
fp.addLine(x, y);
fp.render();
t_render = toc;

tic;
setXLim(fp.Axes, [50, 51]);  % Zoom in
drawnow;
t_zoom = toc;

fprintf('Render: %.1f ms, Zoom: %.1f ms\n', 1000*t_render, 1000*t_zoom);
```

---

## Still Stuck?

1. **Check the [[Examples]]** — 80+ runnable scripts demonstrating every feature
2. **Search the [[API-Reference:-FastSense]]** for your method or property
3. **Browse [[Getting-Started]]** for step-by-step tutorials
4. **Open a GitHub issue** with:
   - The diagnostic output from "Collect Diagnostic Information" above
   - Minimal reproducible code (10–20 lines that trigger the bug)
   - Expected vs actual behavior
   - Your MATLAB/Octave version and OS

5. **Community channels:**
   - GitHub Issues (recommended)
   - GitHub Discussions (for general questions)
   - Email maintainer (contact info in README)
