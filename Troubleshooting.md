# Troubleshooting

FastSense is a complex MATLAB/Octave library for ultra-fast time-series visualization and sensor monitoring. This page helps diagnose and fix common issues.

## Installation & Setup

### Problem: MEX files fail to compile

**Symptom:** `build_mex()` exits with compiler errors; MEX functions show as unavailable.

**Likely Cause:** Missing C compiler, incompatible SIMD flags for your CPU, or compiler not in system PATH.

**Solution:**

1. **Verify a compiler is installed:**
   - MATLAB: Run `mex -setup c`. Choose "Microsoft Visual C++" (Windows) or Xcode (macOS) or GCC (Linux).
   - Octave: Run `mkoctfile --version`. If missing, install via package manager (e.g., `apt-get install build-essential` on Ubuntu).

2. **Check CPU SIMD support:**
   ```matlab
   cpuinfo = cpufeatures;  % MATLAB R2021b+
   % Check 'AVX2', 'SSE2', 'NEON' availability
   ```

3. **Rebuild with fallback flags:**
   ```matlab
   cd /path/to/FastSense
   build_mex('FallbackToSSE2', true)  % Forces SSE2 instead of AVX2
   ```

4. **Verify install completed:**
   ```matlab
   which binary_search_mex  % Should return path, not "not found"
   ```

If MEX files remain unavailable, FastSense automatically uses pure-MATLAB implementations with identical results but slower performance (typically 3–10× slower for downsampling).

---

### Problem: Path conflicts with other plotting libraries

**Symptom:** `addLine()` error: "Unrecognized function or variable 'fastSense'"; conflicting `plot()` behavior.

**Likely Cause:** Older `FastPlot` or `FastSense` versions already in MATLAB path; installation did not cleanly replace them.

**Solution:**

1. **Clear old paths:**
   ```matlab
   rmpath(genpath('/old/FastPlot/location'));
   savepath();
   ```

2. **Reinstall cleanly:**
   ```matlab
   cd /new/FastSense/location
   install()  % Adds all five libraries to path
   ```

3. **Verify:** `which FastSense` should return the new location.

---

## Runtime Issues

### Problem: Out of memory on large datasets

**Symptom:** MATLAB crashes or freezes when plotting >100M points; "Maximum variable size exceeded" error.

**Likely Cause:** Entire dataset loaded into memory instead of using disk-backed storage.

**Solution:**

1. **Enable automatic disk spillover:**
   ```matlab
   fp = FastSense('MemoryLimit', 500e6);  % Spill to disk after 500 MB
   fp.addLine(x, y);  % Automatically uses SQLite if y size > limit
   ```

2. **Force disk mode explicitly:**
   ```matlab
   fp.addLine(x, y, 'StorageMode', 'disk');
   ```

3. **Monitor memory usage:**
   ```matlab
   whos  % See variable sizes
   memory  % MATLAB only: see available RAM
   ```

4. **Reduce display range for exploration:**
   ```matlab
   % Instead of full 500M points, plot a 1M-point subset first
   idx = 1:500:numel(x);
   fp.addLine(x(idx), y(idx));
   ```

**Prevention:** Use `FastSenseDataStore` directly for datasets >1GB:
```matlab
ds = FastSenseDataStore(x, y, 'MemoryLimit', 500e6);
fp.addLine(ds);  % DataStore handles chunking internally
```

---

### Problem: Zoom/pan is slow or laggy

**Symptom:** 2–5 second delay when dragging zoom box or panning; FPS counter shows <10 FPS instead of expected 100+ FPS.

**Likely Cause:** MEX acceleration unavailable; downsampling inefficient; rendering too many violation markers; or GPU overloaded.

**Solution:**

1. **Verify MEX is compiled and used:**
   ```matlab
   which minmax_core_mex  % Should return full path, not "not found"
   ```

2. **Check active downsampling method:**
   ```matlab
   fp = FastSense();
   disp(fp.DefaultDownsampleMethod);  % Should be 'minmax' or 'lttb'
   ```

3. **Reduce downsampling factor for faster response (at visual cost):**
   ```matlab
   fp.DownsampleFactor = 0.5;  % More aggressive reduction → faster zoom
   ```

4. **Disable violations if not needed:**
   ```matlab
   fp.setViolationsVisible(false);  % Skips marker rendering
   ```

5. **Lower pyramid reduction to skip fewer levels:**
   ```matlab
   fp.PyramidReduction = 2;  % Finer-grained pre-computed levels
   ```

6. **Check for GPU saturation** (MATLAB):
   ```matlab
   gpuDevice;  % Returns current GPU state and memory
   ```

If still slow, profile the code:
```matlab
profiler on;
% ... perform zoom/pan ...
profiler off;
profview;  % Shows which function took most time
```

---

### Problem: Threshold violations not detected or displayed

**Symptom:** No violation markers appear even though data clearly exceeds threshold; threshold line is visible but no red dots.

**Likely Cause:** Threshold added after rendering; violations computed incorrectly due to NaN or monotonicity issues; or violations are culled off-screen.

**Solution:**

1. **Ensure threshold is added before render:**
   ```matlab
   fp = FastSense();
   fp.addLine(x, y);
   fp.addThreshold(80, 'Direction', 'upper');
   fp.render();  % Add threshold BEFORE render
   ```

2. **Check data monotonicity:**
   ```matlab
   % X must be strictly increasing
   assert(all(diff(x) > 0), 'X not monotonic');
   ```

3. **Check for NaN/Inf values:**
   ```matlab
   badIdx = isnan(y) | isinf(y);
   disp(['NaN count: ' num2str(sum(badIdx))]);
   % FastSense skips NaN comparisons; they don't violate
   ```

4. **Verify threshold comparison direction:**
   ```matlab
   % For 'upper' violations, data must exceed threshold
   exceedIdx = find(y > 80);
   disp(['Points exceeding 80: ' num2str(numel(exceedIdx))]);
   ```

5. **Check if violations are culled to 1-per-pixel:**
   ```matlab
   % Violations are downsampled to 1 marker per pixel column
   % for visual clarity. If data is zoomed far out, many are culled.
   % Zoom in to see more markers.
   ```

6. **Toggle violations visibility to confirm they exist:**
   ```matlab
   fp.setViolationsVisible(true);
   fp.setViolationsVisible(false);
   % Toggle on/off to see marker count change
   ```

---

### Problem: NaN gaps in data cause rendering artifacts

**Symptom:** Lines jump across NaN regions instead of breaking; thresholds show spurious values in gaps.

**Likely Cause:** NaN handling not enabled or threshold interpolation across gaps.

**Solution:**

1. **Ensure data contains NaN at gap locations (don't remove gap points):**
   ```matlab
   x = [1:100, nan, 200:300];  % Gap between 100 and 200
   y = [signal1, nan, signal2];
   fp.addLine(x, y);  % Correctly breaks line at nan
   ```

2. **For thresholds, use time-varying steps if threshold doesn't apply in gaps:**
   ```matlab
   % Scalar threshold across entire range
   fp.addThreshold(80, 'Direction', 'upper');
   
   % Time-varying threshold: inactive in gap
   thX = [1, 100, 200, 300];  % Inactive in [100, 200]
   thY = [80, 80, nan, nan, 80];  % NaN in gap
   fp.addThreshold(thX, thY, 'Direction', 'upper');
   ```

3. **Use `addMarker()` to annotate recovery points:**
   ```matlab
   % Mark where signal returns after NaN gap
   recovery_idx = 201;
   fp.addMarker(x(recovery_idx), y(recovery_idx), ...
                'Marker', 'o', 'Label', 'Recovery');
   ```

---

## Configuration & Theming

### Problem: Colors don't match expected theme

**Symptom:** Applied 'dark' theme but colors are bright; custom color ignored; or colors don't change on zoom.

**Likely Cause:** Theme applied too late (after render); theme field name typo; or color array has wrong shape.

**Solution:**

1. **Apply theme before rendering:**
   ```matlab
   fp = FastSense('Theme', 'dark');  % Correct: set at construction
   fp.addLine(x, y);
   fp.render();
   
   % Avoid:
   fp = FastSense();
   fp.addLine(x, y);
   fp.render();
   fp.setTheme('dark');  % Too late; may not apply correctly
   ```

2. **Use built-in preset names exactly:**
   ```matlab
   % Correct presets:
   % 'default', 'dark', 'light', 'industrial', 'scientific', 'ocean'
   fp = FastSense('Theme', 'dark');
   
   % Wrong:
   fp = FastSense('Theme', 'Dark');  % Capitalization
   fp = FastSense('Theme', 'darkmode');  % Not a valid preset
   ```

3. **Check color array shape:**
   ```matlab
   % Colors must be 1x3 RGB [0-1] or [0-255]
   myTheme = FastSenseTheme('default');
   myTheme.BackgroundColor = [0.2, 0.2, 0.2];  % Correct: 1x3
   
   % Wrong:
   myTheme.BackgroundColor = [0.2; 0.2; 0.2];  % Column vector
   myTheme.BackgroundColor = 0.2;  % Scalar
   ```

4. **Reapply theme after modifying:**
   ```matlab
   myTheme = FastSenseTheme('dark');
   myTheme.LineColor(1, :) = [1, 0, 0];  % Modify red color
   fp.setTheme(myTheme);  % Reapply to update axes
   ```

---

### Problem: Datetime X-axis not formatting correctly

**Symptom:** X-axis tick labels show numeric values like "7.3456e+05" instead of dates like "Jan 15 10:00".

**Likely Cause:** `XType` not set to `'datenum'`; or datetime input not recognized.

**Solution:**

1. **Explicitly declare datenum X data:**
   ```matlab
   x_datenum = datenum(datetime_obj);  % Convert datetime to datenum
   fp.addLine(x_datenum, y, 'XType', 'datenum');
   fp.render();
   ```

2. **Verify XType is set:**
   ```matlab
   disp(fp.XType);  % Should be 'datenum', not 'numeric'
   ```

3. **Zoom to trigger format update:**
   Tick format updates automatically on zoom/pan. If still numeric:
   ```matlab
   % Manually update tick formatter
   ax = gca();
   ax.XTickLabelRotation = 45;  % Better readability
   ```

4. **Check datenum values are in valid range:**
   ```matlab
   % datenum for Jan 1, 1900 is 1; Jan 1, 2000 is ~36526
   assert(x_datenum(1) > 36000 && x_datenum(1) < 100000, ...
          'X values do not look like datenum');
   ```

---

## Sensor & Threshold Issues

### Problem: State-dependent thresholds not activating

**Symptom:** Violations detected at times when sensor state doesn't match threshold condition; threshold always active or always inactive.

**Likely Cause:** State channel not attached to sensor; condition struct doesn't match state values; or wrong condition syntax.

**Solution:**

1. **Verify state channel is attached:**
   ```matlab
   s = Sensor('machine_mode', ...);
   s.addStateChannel(StateChannel(mode_t, mode_values, 'KeyName', 'machine'));
   
   % Check:
   disp(s.StateChannels);  % Should list attached channels
   ```

2. **Ensure condition field names match state KeyName:**
   ```matlab
   % If StateChannel has KeyName='machine', condition must reference 'machine'
   s.addThresholdRule(struct('machine', 1), 50, ...);  % Correct
   s.addThresholdRule(struct('mode', 1), 50, ...);     % Wrong: KeyName != 'mode'
   ```

3. **Check state values in condition are exact:**
   ```matlab
   % If state values are [0, 1, 2] with enum-like meaning:
   % Use exact values, not ranges
   s.addThresholdRule(struct('machine', 1), 50, ...);  % 1 exactly
   s.addThresholdRule(struct('machine', [1,2]), 50, ...);  % Wrong: array not supported
   ```

4. **Debug state lookup at a specific time:**
   ```matlab
   t_query = x(1000);  % Time of interest
   state_at_t = s.StateChannels(1).valueAt(t_query);
   disp(['State at t=' num2str(t_query) ': ' num2str(state_at_t)]);
   ```

5. **Resolve and inspect threshold structure:**
   ```matlab
   s.resolve();
   resolved_th = s.ResolvedThresholds;
   % Should have non-NaN threshold values for active segments
   disp(resolved_th);
   ```

---

### Problem: Sensor registry key not found

**Symptom:** `SensorRegistry.get('unknown_key')` error: "Key not found in registry".

**Likely Cause:** Sensor registered under different key; typo in key name; or sensor not registered.

**Solution:**

1. **List available sensors:**
   ```matlab
   SensorRegistry.printTable();  % Displays all registered sensors with keys
   ```

2. **Register sensor if missing:**
   ```matlab
   s = Sensor('temperature', ...);
   SensorRegistry.register('temp_sensor_01', s);
   ```

3. **Use exact key (case-sensitive):**
   ```matlab
   % If registered as 'Temp_Sensor_01', use exactly that
   s = SensorRegistry.get('Temp_Sensor_01');
   
   % Wrong:
   s = SensorRegistry.get('temp_sensor_01');  % Case mismatch
   ```

4. **Check sensor was registered in private catalog:**
   If using the built-in catalog (defined in `SensorRegistry.m`'s private `catalog()` method), verify the key is listed there. For custom sensors, use `register()` explicitly.

---

## Dashboard Issues

### Problem: Dashboard widgets don't update in live mode

**Symptom:** `DashboardEngine` renders initial state but widgets stay frozen; even though sensor data changes, values don't update.

**Likely Cause:** Live mode not enabled; sensor not properly bound; or refresh callback failing silently.

**Solution:**

1. **Enable live mode:**
   ```matlab
   eng = DashboardEngine('LiveInterval', 1);  % Refresh every 1 second
   eng.startLive();  % Starts timer
   ```

2. **Verify sensor binding:**
   ```matlab
   w = eng.addWidget('number', 'SensorObj', sensor_obj);
   disp(w.SensorObj);  % Should print the sensor, not empty
   ```

3. **Check sensor has valid data:**
   ```matlab
   disp(['Sensor X: ' num2str(numel(sensor.X)) ' points']);
   disp(['Sensor Y: ' num2str(numel(sensor.Y)) ' points']);
   % Both should be non-empty
   ```

4. **Trigger manual refresh to debug:**
   ```matlab
   w.refresh();  % If this errors, problem is in widget's refresh logic
   ```

5. **Check timer state:**
   ```matlab
   timerfind  % List all active timers
   % Live timer should appear with name ~'dashboard_live_*'
   ```

---

### Problem: JSON save/load loses widget data

**Symptom:** `DashboardEngine.save('config.json')` succeeds, but `load('config.json')` produces dashboard with empty/default widgets.

**Likely Cause:** Sensor references not preserved; data source not resolvable; or widget-specific fields missing from JSON.

**Solution:**

1. **Save with SensorResolver mapping:**
   ```matlab
   % Create a map of sensor key → Sensor object for reload
   sr = containers.Map();
   sr('temp_01') = sensor1;
   sr('temp_02') = sensor2;
   
   eng.save('config.json', 'SensorResolver', sr);
   ```

2. **Load with same resolver:**
   ```matlab
   eng2 = DashboardEngine.load('config.json', 'SensorResolver', sr);
   ```

3. **Check saved JSON for widget config:**
   ```matlab
   fid = fopen('config.json');
   json_text = fread(fid, '*char')';
   fclose(fid);
   
   % Search for widget SensorObj key
   assert(contains(json_text, 'SensorObj') || contains(json_text, 'sensorObj'), ...
          'Sensor references not saved');
   ```

4. **Inspect widget toStruct output:**
   ```matlab
   % Before save, check what the widget serializes
   w = eng.Widgets(1);
   s = w.toStruct();
   disp(s);  % Should contain all widget fields
   ```

---

### Problem: Edit mode overlay doesn't respond to clicks

**Symptom:** DashboardBuilder edit mode shows overlay but dragging/resizing doesn't work; clicking buttons has no effect.

**Likely Cause:** Edit mode not entered; figure callback conflict; or overlay visibility set to 'off'.

**Solution:**

1. **Verify edit mode is active:**
   ```matlab
   eng = DashboardEngine(...);
   eng.render();
   eng.edit();  % Enters edit mode
   % Edit UI should now be visible with drag handles
   ```

2. **Check figure is not in rotate/zoom mode:**
   ```matlab
   ax = gca();
   % Ensure no pan/zoom tools are active
   % Use toolbar button to disable rotation or zoom
   ```

3. **Inspect overlay panels are visible:**
   ```matlab
   % Edit mode creates overlay panels with visible='on'
   % If they're off, edit mode didn't fully initialize
   ```

4. **Exit edit mode properly:**
   ```matlab
   eng.edit();  % Toggle off; should restore normal callbacks
   ```

---

## Event Detection Issues

### Problem: Events detected but not saved to file

**Symptom:** `EventConfig.runDetection()` finds events, but `EventStore` file is not created or remains empty.

**Likely Cause:** EventStore not created or not passed to EventConfig; file permissions issue; or path doesn't exist.

**Solution:**

1. **Provide explicit EventStore:**
   ```matlab
   store = EventStore('/tmp/events.mat');
   cfg = EventConfig('EventStore', store);
   cfg.addSensor(s);
   events = cfg.runDetection();
   ```

2. **Check file was created:**
   ```matlab
   assert(isfile('/tmp/events.mat'), 'EventStore file not created');
   load('/tmp/events.mat');  % Should contain 'Events' variable
   ```

3. **Verify file permissions:**
   ```matlab
   % Linux/macOS: check directory is writable
   [status, msg] = fileattrib('/tmp');
   disp(msg);  % Should show 'w' (write permission)
   ```

4. **Check EventStore configuration:**
   ```matlab
   store.Path  % Display file path
   store.MaxBackups  % Should be positive (default 5)
   ```

---

### Problem: EventViewer doesn't display event timeline

**Symptom:** EventViewer figure opens but timeline area is blank or "No events" message displayed.

**Likely Cause:** Events array is empty; sensor name or threshold label filters are too restrictive; or event data lacks required fields.

**Solution:**

1. **Verify events were detected:**
   ```matlab
   disp(['Events detected: ' num2str(numel(events))]);
   if numel(events) > 0
       disp(events(1));  % Print first event to see fields
   end
   ```

2. **Check event fields are populated:**
   ```matlab
   % Required: StartTime, EndTime, SensorName, ThresholdLabel, Direction, PeakValue
   assert(~isnan(events(1).StartTime), 'StartTime is NaN');
   assert(~isempty(events(1).SensorName), 'SensorName is empty');
   ```

3. **Disable sensor/label filters:**
   ```matlab
   viewer = EventViewer(events);
   % Manually set filter dropdowns to 'All' or remove filters
   % If viewer has filter UI, clear selections to show all events
   ```

4. **Increase marker visibility:**
   If timeline renders but bars are too small:
   ```matlab
   % Expand EventViewer figure height or data time range
   ```

---

## Web Bridge Issues

### Problem: WebBridge connection refused or timeout

**Symptom:** `.serve()` starts bridge but web client cannot connect; TCP connection error or timeout.

**Likely Cause:** MATLAB tcpserver not listening; port already in use; or firewall blocking.

**Solution:**

1. **Check tcpserver is listening:**
   ```matlab
   % Inside MATLAB where bridge is running:
   clients = gcp().connected_clients;  % Connection status
   ```

2. **Verify port is free:**
   ```matlab
   % Linux/macOS:
   netstat -an | grep 9999  % Check if port 9999 in use
   
   % Windows PowerShell:
   Get-NetTCPConnection -LocalPort 9999  % Should be empty
   ```

3. **Use alternate port if needed:**
   ```matlab
   eng = DashboardEngine(...);
   eng.serve('Port', 9998);  % Try different port
   ```

4. **Check firewall allows localhost:**
   ```matlab
   % WebBridge only listens on 127.0.0.1 (localhost)
   % If accessing from same machine, firewall usually allows
   % If accessing remotely, open port in firewall:
   % - Windows: Settings → Firewall → Allow app through firewall
   % - macOS: System Preferences → Security & Privacy
   % - Linux: sudo ufw allow 9999
   ```

---

### Problem: Web dashboard data doesn't update

**Symptom:** Web UI loads initial dashboard config but data remains stale; refresh buttons don't trigger updates.

**Likely Cause:** Python bridge server not running; MATLAB tcpserver connection dropped; or live mode not enabled.

**Solution:**

1. **Verify Python bridge is running:**
   ```bash
   # Terminal: check if Python server process is alive
   ps aux | grep fastsense_bridge
   # Or: curl -X GET http://localhost:8000/api/signals
   # Should return JSON list of signals
   ```

2. **Check MATLAB tcpserver is connected:**
   Inside MATLAB:
   ```matlab
   % Enable verbose logging (if available)
   % Run: eng.serve('Verbose', true);
   ```

3. **Enable live mode in MATLAB:**
   ```matlab
   eng = DashboardEngine('LiveInterval', 1);
   eng.startLive();  % Pushes data changes to web clients
   ```

4. **Check browser console for errors:**
   ```javascript
   // In web browser, press F12 → Console
   // Look for WebSocket connection errors or API response errors
   ```

---

## Debugging & Logging

### Enable verbose logging for MEX functions

Some MEX functions can output diagnostic information when compiled with `-DDEBUG_MEX`:

```matlab
% Rebuild with debug flags:
build_mex('DebugFlags', '-DDEBUG_MEX');
```

### Enable profiling to find bottlenecks

```matlab
profile on;
% ... run slow operation ...
profile off;
profview;  % Opens interactive viewer
```

### Collect diagnostic information for bug reports

When reporting issues, collect:

1. **MATLAB version:**
   ```matlab
   version  % Full version info including OS
   ```

2. **FastSense installation:**
   ```matlab
   which FastSense  % Location
   which minmax_core_mex  % MEX availability
   ```

3. **Data summary:**
   ```matlab
   disp(['X size: ' num2str(size(x))]);
   disp(['Y size: ' num2str(size(y))]);
   disp(['X range: [' num2str(min(x)) ', ' num2str(max(x)) ']']);
   disp(['Y range: [' num2str(min(y)) ', ' num2str(max(y)) ']']);
   disp(['NaN count: ' num2str(sum(isnan(y)))]);
   ```

4. **Minimal reproducible example:**
   ```matlab
   % Simplify to ~10 lines that triggers the issue
   % Include: construction, data, method calls, expected vs actual output
   ```

### Generate error trace for crash issues

```matlab
try
    % ... code that crashes ...
catch ME
    % Print full stack trace
    disp(ME.getReport('extended'));
    % ME.message, ME.stack(i).name, ME.stack(i).line
end
```

---

## Still Stuck?

### Resources

- **GitHub Issues**: [FastSense Issues](https://github.com/HanSur94/FastSense/issues)
  - Search for similar issue first
  - Include reproduction code and version info in new issues

- **Discussion Forum**: [GitHub Discussions](https://github.com/HanSur94/FastSense/discussions)
  - For questions, design discussions, and feature requests
  - More conversational than formal issues

- **Documentation**: [Wiki Home](https://github.com/HanSur94/FastSense/wiki)
  - `Getting-Started.md` — tutorial walkthrough
  - `API-Reference-*.md` — detailed class/method docs
  - `Performance.md` — optimization guides

- **Examples**: `examples/` directory in repo
  - 80+ runnable demos covering all features
  - Good starting point for feature exploration

### Community Support

Post in GitHub Discussions with:
1. Clear problem description (symptom + context)
2. Minimal code to reproduce
3. MATLAB/Octave version, OS, FastSense version
4. Error messages or diagnostic output (from above)

### Reporting Bugs

Before opening an issue, verify:
- [x] Problem reproducible with latest version
- [x] MEX compiled if expected (or fallback used)
- [x] Data values reasonable (not Inf/-Inf where unexpected)
- [x] No conflicting path entries from old FastSense versions

---

```mermaid
graph TD
A["FastSense Issue"] --> B{Installation?}
B -->|MEX compile error| C["Check compiler via mex -setup<br/>Rebuild with -FallbackToSSE2"]
B -->|Path conflict| D["Clear old paths<br/>Reinstall via install.m"]
B -->|OK| E{Runtime Issue?}
E -->|Out of memory| F["Enable disk spillover<br/>MemoryLimit = 500e6"]
E -->|Slow zoom| G["Verify MEX compiled<br/>Check DownsampleFactor<br/>Profile code"]
E -->|No violations| H["Check NaN/monotonicity<br/>Add threshold pre-render<br/>Check direction"]
E -->|Theme colors wrong| I["Apply theme pre-render<br/>Verify preset name<br/>Check RGB shape"]
E -->|OK| J{Configuration Issue?}
J -->|State-dependent threshold| K["Attach StateChannel<br/>Verify KeyName match<br/>Debug state values"]
J -->|Sensor not found| L["List via printTable<br/>Register if missing<br/>Check key exactly"]
J -->|Live mode not updating| M["Enable live mode<br/>Check timer active<br/>Verify refresh callback"]
J -->|OK| N["See GitHub Issues<br/>Post diagnostic info<br/>Include reproduction code"]
```
