# Security

## Authentication & Authorization

FastSense is a **client-side MATLAB/Octave library** with **no built-in authentication** beyond operating system file access controls. Security relies on:

1. **Filesystem Permissions** — Access to `.mat`, `.fpdb` (SQLite), and `.m` files is governed by the OS user account running MATLAB/Octave
2. **Network Isolation** — WebBridge (optional TCP/HTTP component) defaults to `localhost` only; no remote access without explicit configuration
3. **No Credentials** — FastSense stores no passwords, API keys, or sensitive data in code or configuration files

```mermaid
graph TD
    A["MATLAB/Octave Process<br/>(User Account)"] -->|File I/O| B["Data Files<br/>mat/fpdb/csv"]
    A -->|Optional| C["WebBridge<br/>TCP Server"]
    C -->|localhost:8000| D["Web Client<br/>(Same Machine)"]
    E["OS File Permissions"] -->|Controls| B
    E -->|Controls| A
    style E fill:#ff9999
    style A fill:#99ccff
```

### WebBridge Security (Optional)

If using WebBridge to expose dashboard data to a web UI:

- **Default:** Server binds to `127.0.0.1:8000` (localhost only)
- **Explicit opt-in:** User calls `WebBridge.serve()` to start the server
- **No authentication:** Assumes same-machine access; production deployments must add a reverse proxy with auth

**Recommended deployment pattern:**

```
[MATLAB WebBridge] --localhost-TCP--> [Python FastAPI]
                                          |
                                          ↓
                                    [nginx + OAuth2]
                                          |
                                          ↓
                                   [Web Clients]
```

---

## Input Validation & Sanitization

### Core Plotting (FastSense)

- **X/Y Data:** Numeric arrays only (double, single). Type-checked at `addLine()`.
- **NaN/Inf Handling:** Passed through as-is (IEEE 754 semantics). Binary search and downsampling skip NaN correctly.
- **Threshold Values:** Numeric scalars or time-varying (X/Y) arrays. Validated for monotonic X, length matching.
- **String Inputs:** Line names, labels, legend text — no HTML/script injection risk (MATLAB figures are native, not web-based).

**Example validation (FastSense.addLine):**

```matlab
function addLine(obj, x, y, varargin)
    % Validate input
    assert(isnumeric(x) && isnumeric(y), 'X and Y must be numeric');
    assert(isvector(x) && isvector(y), 'X and Y must be vectors');
    assert(numel(x) == numel(y), 'X and Y length mismatch');
    assert(issorted(x, 'rows'), 'X must be monotonically increasing');
    % ... rest of function
end
```

### Sensor & Thresholds (SensorThreshold)

- **State Condition Structs:** Field names validated against StateChannel keys. Invalid keys rejected.
- **Threshold Values:** Must be numeric. Direction validated against `{'upper', 'lower'}`.
- **StateChannel Values:** Numeric or string/cell allowed; no eval or dynamic code execution.

**Example (ThresholdRule):**

```matlab
function obj = ThresholdRule(condition, value, varargin)
    assert(isstruct(condition), 'Condition must be a struct');
    assert(isnumeric(value), 'Threshold value must be numeric');
    
    % Validate direction
    d = obj.Direction;
    assert(ismember(d, {'upper', 'lower'}), ...
        'Direction must be "upper" or "lower"');
end
```

### EventDetection

- **Sensor Names, Labels:** String metadata; no SQL or shell injection risk (stored in `.mat` files, not databases with SQL escaping needed).
- **Event Statistics:** Computed numerically from validated sensor data; no external input.

### DataStore (SQLite)

- **SQL Injection Prevention:** Uses parameterized queries via `mksqlite` typed BLOB API. All data is serialized as binary BLOBs, never interpolated into SQL strings.
- **File Paths:** User-provided paths to `.fpdb` (SQLite) or `.mat` files are checked with `isfile()` before opening.

**Example (FastSenseDataStore.getRange):**

```matlab
% Uses SQLite's type-safe BLOB interface
% SELECT y_min, y_max FROM chunks WHERE x_min >= ? AND x_max <= ?
% Parameters are bound, not string-interpolated
```

### WebBridge (Python)

- **REST API Parameter Validation:** Range queries (`x_min`, `x_max`) are parsed as floats, validated to be finite and within data bounds.
- **Signal Keys:** Validated against registered signals (case-sensitive). Unknown signals return HTTP 404.
- **No File Upload:** Bridge only reads pre-generated SQLite files; no multipart upload endpoints.

**Example (bridge/python/fastsense_bridge/server.py):**

```python
@app.get("/api/signals/{signal_id}/data")
async def get_signal_data(signal_id: str, x_min: float, x_max: float):
    # Validate signal exists
    if signal_id not in state.signals:
        raise HTTPException(status_code=404, detail="Signal not found")
    
    # Validate x range
    assert math.isfinite(x_min) and math.isfinite(x_max), "Invalid range"
    assert x_min < x_max, "x_min must be < x_max"
    
    # Safe query (no interpolation)
    return reader.getRange(signal_id, x_min, x_max)
```

---

## Security-Related Configuration

### Recommended Settings

| Setting | Value | Reason |
|---------|-------|--------|
| **WebBridge Host** | `127.0.0.1` (default) | Localhost-only; no network exposure |
| **WebBridge Port** | `8000` (default) | Non-privileged; no admin escalation |
| **Storage Mode** | `'memory'` or `'auto'` | Avoid unintended disk writes; auto uses temp folders |
| **DataStore File Location** | User-writable directory (not `/tmp` on shared systems) | Prevent data leakage across users |
| **EventStore Backup Location** | Private user directory (e.g., `~/events/`) | Backups should not be readable by other users |

### File Permissions (Linux/macOS)

If storing sensitive sensor data:

```bash
# Restrict .fpdb (SQLite) files
chmod 600 sensor_data.fpdb

# Restrict EventStore backups
chmod 700 ~/events/
chmod 600 ~/events/*.mat

# Restrict MATLAB workspace (WebBridge)
umask 077  # New files created with 600 (rw-------)
```

### Windows

Use **NTFS ACLs** to restrict access:

```powershell
# Grant user permission only
icacls "C:\Data\sensor_data.fpdb" /grant:r "%USERNAME%:(F)" /inheritance:d
```

---

## Secure Deployment Practices

### 1. Live Event Detection

**Risk:** Long-running `LiveEventPipeline` polling for data changes. If a `.mat` file is corrupted or replaced with malicious content, it could crash MATLAB.

**Mitigation:**

```matlab
% In LiveEventPipeline.onTimer():
try
    % Fetch new data from source
    [isNew, t, y, state] = source.fetchNew();
    
    % Validate data
    assert(isnumeric(y), 'Data must be numeric');
    assert(~any(isinf(y)), 'Data contains Inf');
    
    % Process
    events = detector.process(t, y, state);
catch ex
    % Log error, skip this cycle, continue
    warning('LiveEventPipeline:dataError', ...
        'Data fetch failed: %s. Skipping cycle.', ex.message);
    return;
end
```

### 2. WebBridge Reverse Proxy (Production)

```yaml
# nginx.conf example
server {
    listen 443 ssl;
    server_name dashboard.example.com;
    
    ssl_certificate /etc/nginx/certs/cert.pem;
    ssl_certificate_key /etc/nginx/certs/key.pem;
    
    # OAuth2 authentication (via auth_request)
    location / {
        auth_request /oauth2/auth;
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    location /oauth2/auth {
        proxy_pass http://oauth2-proxy:4180;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 3. DataStore Encryption (SQLite)

SQLite databases can be encrypted using **SQLCipher**:

```matlab
% Future feature (not yet implemented)
% ds = FastSenseDataStore('sensor_data.fpdb', 'Encrypted', true, 'Password', 'secret');
```

Currently unsupported; consider storing `.fpdb` files on encrypted filesystem.

### 4. Sensor Registry Sandboxing

```matlab
% DO NOT do this:
eval(fileread('user_provided_config.m'));  % UNSAFE

% DO this:
config = load('user_provided_config.mat');  % Type-safe
sensors = ExternalSensorRegistry();
for key = config.sensorKeys
    sensors.register(Sensor('Key', key{1}));
end
```

---

## Reporting Security Vulnerabilities

**FastSense is not a security-critical system** (educational/industrial monitoring library, not authentication/cryptography). However, if you discover a security issue:

1. **Do NOT open a public GitHub issue**
2. **Email:** `hannessuhr@fastense.dev` (placeholder; adjust to actual contact)
3. **Include:**
   - Description of vulnerability
   - Steps to reproduce
   - Suggested fix (if known)
   - CVSS score estimate (if severity is high)

---

## Data Handling Best Practices

### Sensor Data Retention

- **In-Memory:** RAM is cleared when MATLAB/Octave exits
- **Disk (.fpdb/.mat):** Persists until explicitly deleted. Use `clear persistent` or `delete()` to remove old files
- **EventStore Backups:** Automated rotation via `MaxBackups` property (default: 5 backup files retained)

### Metadata Handling

StateChannels and ThresholdRules store operational parameters (not passwords). Example:

```matlab
% Safe: operational context
s.addStateChannel('machine_mode', StateChannel([0 100 500], [0 1 0]));
s.addThresholdRule(struct('machine_mode', 1), 50, 'Label', 'Running High');

% UNSAFE (do not do this):
% config with embedded API key or secret
s.addThresholdRule(struct('api_key', 'sk-1234...'), 50);
```

### Error Messages

Debug messages may leak file paths or data ranges. In production, use generic error messages:

```matlab
try
    data = load(filePath);
catch ex
    % Generic for user-facing logs
    disp('Data file could not be loaded.');
    
    % Detailed error logged internally
    warning('FastSense:FileError', ...
        'Failed to load %s: %s', filePath, ex.message);
end
```

---

## Performance & Denial-of-Service

### Resource Limits

| Scenario | Default Limit | Configurable |
|----------|---------------|--------------|
| **Max DataStore Chunk Size** | 100,000 points | `chunkSize` in `build_store_mex` |
| **Max Live Poll Interval** | Unlimited | `Interval` in `LiveEventPipeline` (min 0.1s) |
| **WebBridge Max Query Range** | Unlimited | Can timeout at 30s (nginx default) |
| **EventDetector Max Events/Cycle** | Unlimited | `MaxCallsPerEvent` throttles callbacks |

### Memory Safety

- **MATLAB/Octave:** No buffer overflows (managed memory). MEX functions use `mxMalloc()` with proper bounds checking.
- **Python Bridge:** Uses numpy arrays with shape validation; `mksqlite` BLOB parser validates header before dereferencing.

---

## Compliance & Standards

FastSense does **not** implement:
- **HIPAA** (health data encryption)
- **PCI-DSS** (payment processing)
- **GDPR** (user consent/deletion)
- **IEC 61508** (functional safety)

**Suitable for:**
- Research and development
- Industrial process monitoring (non-critical control loops)
- Educational demonstrations
- Prototyping and simulation

**Not suitable for:**
- Real-time safety-critical systems
- Healthcare data handling
- Financial transaction logging
- Regulated environment monitoring

---

## Testing & Validation

Security-related test cases:

```matlab
% test_input_validation.m
function test_input_validation()
    fp = FastSense();
    
    % Invalid data types
    assertError(fp.addLine([1 'a' 3], [1 2 3]), ...
        'FastSense:InvalidData', 'String in X');
    
    % Non-monotonic X
    assertError(fp.addLine([1 3 2], [1 2 3]), ...
        'FastSense:NonMonotonicX', 'Non-increasing X');
    
    % Length mismatch
    assertError(fp.addLine([1 2], [1 2 3]), ...
        'FastSense:LengthMismatch', 'X/Y length mismatch');
    
    % Invalid threshold direction
    assertError(ThresholdRule(struct(), 50, 'Direction', 'sideways'), ...
        'ThresholdRule:InvalidDirection', 'Invalid direction');
end
```

---

## Security Checklist

- [ ] **File Access:** All file reads validated with `isfile()` or `exist()`
- [ ] **Numeric Input:** All user-provided numbers checked with `isnumeric()` and bounds validated
- [ ] **String Input:** String metadata checked for length; no `eval()` or dynamic code execution
- [ ] **WebBridge:** Default to localhost; production requires reverse proxy + auth
- [ ] **DataStore:** Use NTFS ACLs or Linux chmod to restrict access to `.fpdb` files
- [ ] **EventStore Backups:** Stored in user-private directories; automatic rotation enabled
- [ ] **Error Handling:** Generic user messages, detailed logs for debugging
- [ ] **Dependencies:** MEX sources audit for buffer overflows (use `mxMalloc()`, validate array bounds)

---

## Additional Resources

- **MATLAB File I/O Security:** [MathWorks: File I/O Best Practices](https://www.mathworks.com/help/matlab/ref/load.html)
- **SQLite Security:** [SQLite: How To Corrupt An SQLite Database File](https://www.sqlite.org/howtocorrupt.html)
- **Web Security (WebBridge):** [OWASP Top 10](https://owasp.org/www-project-top-ten/)
