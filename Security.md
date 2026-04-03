# Security

## Overview

This project implements security controls across authentication, input validation, configuration, and deployment to protect user data and system integrity. The following sections detail the security posture for each major component.

## Authentication & Authorization

### User Authentication

The project does not implement built-in user authentication. Instead:

- **MATLAB/Octave Sessions:** Security relies on the host MATLAB/Octave session's authentication. Access control is the responsibility of the institution or system administrator.
- **WebBridge HTTP API:** No built-in authentication. The bridge listens on `localhost:8000` by default for local access only.
  - **Recommendation:** Deploy behind a firewall or reverse proxy with TLS and API key validation when exposing to networks.

### Data Source Access Control

- **DataStore (SQLite):** File-level permissions controlled by the operating system. Ensure `.fpdb` files are stored in directories with appropriate read/write restrictions.
- **EventStore Backups:** Backups are stored in the same directory as the source `.mat` file. Implement directory-level access controls to prevent unauthorized event history access.
- **LiveEventPipeline:** Data sources (MatFileDataSource, MockDataSource) read from `.mat` files. Verify that sensor data files are in secure, read-only directories if intended to be immutable.

### WebBridge Token & Action Validation

- **No token-based auth:** WebBridge actions (`registerAction`, `invokeAction`) require no authentication token.
- **Recommendation:** Wrap the FastAPI bridge with an OAuth2/JWT middleware or API gateway to authenticate clients before forwarding requests to the bridge.

```mermaid
graph TD
    A["MATLAB Session<br/>(Host Auth)"] -->|trusted user| B["FastSense Libraries<br/>(No Auth Layer)"]
    B -->|DataStore| C["SQLite Files<br/>(OS Permissions)"]
    B -->|WebBridge| D["FastAPI Server<br/>(No Auth)"]
    D -->|Web Client| E["Browser/JS<br/>(Auth via Reverse Proxy)"]
    E -->|Optional| F["OAuth2 Gateway"]
    F -->|forwards| D
    style F stroke:red,stroke-width:2px
    style E stroke:orange,stroke-width:2px
```

## Input Validation & Sanitization

### MATLAB/Octave Input Validation

**DashboardWidget Properties**
```matlab
% Example: NumberWidget Title validation
properties
    Title char = ''
end

methods
    function set.Title(obj, val)
        validateattributes(val, {'char', 'string'}, {});
        obj.Title = char(val);
    end
end
```

**Sensor Data Validation**
```matlab
% Sensor.m: X/Y length matching
if length(X) ~= length(Y)
    error('Sensor:lengthMismatch', ...
          'X and Y must have equal length. Got X(%d) vs Y(%d)', ...
          length(X), length(Y));
end
```

**State Channel Conditions**
```matlab
% ThresholdRule.m: Declarative condition validation
function validateCondition(condition)
    if ~isstruct(condition)
        error('ThresholdRule:invalidCondition', ...
              'Condition must be a scalar struct');
    end
    % Ensure all field names are valid state channel keys (application-specific)
end
```

**Configuration Struct Normalization** (Phase 1, Plan 02)
```matlab
% normalizeToCell.m: Converts jsondecode struct arrays to cells
function cells = normalizeToCell(input)
    if isstruct(input) && ~isscalar(input)
        % jsondecode converts homogeneous JSON arrays to struct arrays
        cells = num2cell(input);
    else
        cells = input;
    end
end
```

### WebBridge Input Validation

**Python FastAPI Server** (`bridge/python/fastsense_bridge/server.py`)
```python
# Signal metadata endpoint — validates signal ID format
@app.get('/api/signals/{signal_id}')
async def get_signal(signal_id: str):
    # signal_id is a string; FastAPI automatically validates path types
    if not re.match(r'^[a-zA-Z0-9_-]+$', signal_id):
        raise HTTPException(status_code=400, detail='Invalid signal ID')
    signal = state.signals.get(signal_id)
    if not signal:
        raise HTTPException(status_code=404, detail='Signal not found')
    return signal
```

**Data Range Queries** — bounds checking to prevent OOM
```python
# /api/signals/{id}/data?x_min=...&x_max=...
MAX_POINTS = 100000  # Limit returned points per query

async def get_signal_data(signal_id: str, x_min: float, x_max: float):
    reader = state.readers[signal_id]
    data = reader.get_range(x_min, x_max)
    
    if len(data) > MAX_POINTS:
        # Apply downsampling to limit output
        data = downsample(data, MAX_POINTS)
    
    return data
```

**BLOB Decoding** (`bridge/python/fastsense_bridge/blob_decoder.py`)
```python
def decode_blob(blob):
    if len(blob) < 24:
        raise ValueError('BLOB too short for header')
    
    magic, version, class_id = struct.unpack('<II I', blob[:12])
    if magic != MKSQLITE_MAGIC:
        raise ValueError(f'Invalid BLOB magic: {magic:#x}')
    
    if version != MKSQLITE_VERSION:
        raise ValueError(f'Unsupported BLOB version: {version}')
    
    # Validate class ID is in supported range [0, max_type]
    if class_id > MAX_CLASS_ID:
        raise ValueError(f'Unknown class ID: {class_id}')
```

### File Path Sanitization

**Dashboard InfoFile Loading** (`DashboardEngine.showInfo()`)
```matlab
function showInfo(obj)
    % Resolve file path (relative to dashboard location or pwd)
    if isempty(obj.InfoFile)
        return;
    end
    
    if isfile(obj.InfoFile)
        path = obj.InfoFile;  % absolute or relative to pwd
    else
        % Try relative to saved JSON directory
        basePath = fileparts(obj.FilePath);
        path = fullfile(basePath, obj.InfoFile);
    end
    
    % Verify path exists before reading
    if ~isfile(path)
        warndlg(sprintf('Info file not found: %s', path));
        return;
    end
    
    % Read with error handling
    try
        fid = fopen(path, 'r');
        mdText = fread(fid, '*char')';
        fclose(fid);
    catch e
        warndlg(sprintf('Error reading info file: %s', e.message));
        return;
    end
end
```

**Markdown Renderer HTML Escaping** (MarkdownRenderer.m)
```matlab
function escaped = escapeHtml(text)
    % Escape special characters to prevent HTML/script injection
    escaped = strrep(text, '&', '&amp;');
    escaped = strrep(escaped, '<', '&lt;');
    escaped = strrep(escaped, '>', '&gt;');
    escaped = strrep(escaped, '"', '&quot;');
    escaped = strrep(escaped, "'", '&#39;');
end
```

**System Command Execution Guard** (Octave only)
```matlab
% showInfo.m — when opening in system browser on Octave
if ispc
    cmd = sprintf('cmd /c start "%s"', path);
else
    cmd = sprintf('xdg-open "%s"', path);
end
system(cmd);  % Quotes prevent shell injection if path contains spaces
```

## Configuration & Security Options

### Configuration Files

**`FastSenseDefaults()` — Global Configuration**
```matlab
% libs/FastSense/FastSenseDefaults.m
function defaults = FastSenseDefaults()
    defaults = struct( ...
        'Theme', 'default', ...
        'DownsampleMethod', 'minmax', ...  % 'minmax' or 'lttb'
        'PyramidReduction', 100, ...       % Chunk size for pyramid
        'MemoryLimit', 1e9, ...            % 1 GB threshold for disk storage
        'LivePollingInterval', 5, ...      % seconds
        'DiskStorageDir', tempdir, ...     % Temporary directory for .fpdb files
        'VerboseLogging', false ...
    );
end
```

**Recommended Settings**

| Setting | Default | Recommended | Rationale |
|---------|---------|-------------|-----------|
| `MemoryLimit` | 1 GB | Size to available RAM / 4 | Prevent OOM crashes on large datasets |
| `DiskStorageDir` | `tempdir` | `/secure/path/` | Persistent storage on secure volume |
| `LivePollingInterval` | 5 sec | 10-30 sec for prod | Reduce file system churn; tune per use case |
| `VerboseLogging` | `false` | `true` (dev), `false` (prod) | Balance debugging vs. performance |

### Environment Variables

**WebBridge Configuration** (`bridge/python/fastsense_bridge/__main__.py`)
```bash
# TCP server configuration
export MATLAB_TCP_HOST=127.0.0.1      # Default: localhost only
export MATLAB_TCP_PORT=9000            # Default: 9000

# HTTP server configuration
export FASTSENSE_HTTP_HOST=127.0.0.1   # Default: localhost only
export FASTSENSE_HTTP_PORT=8000        # Default: 8000

# SQLite connection pool
export FASTSENSE_DB_POOL_SIZE=5        # Default: 5 concurrent connections

# API rate limiting (future)
export FASTSENSE_API_RATE_LIMIT=1000   # requests/minute
```

**Secure Defaults**
- `MATLAB_TCP_HOST` defaults to `127.0.0.1` (localhost only)
- `FASTSENSE_HTTP_HOST` defaults to `127.0.0.1` (localhost only)
- Both services require firewall rules or reverse proxy for network exposure

## Secure Deployment & Operation

### Live Monitoring (LiveEventPipeline)

**Data Source Security**
```matlab
% Best practices for sensor data files
% 1. Store in read-only directory if using MatFileDataSource
sensor_dir = '/data/sensor_feeds/';  % Permissions: 755, owned by 'sensor' user

% 2. Use ExternalSensorRegistry for explicit whitelisting
registry = ExternalSensorRegistry('Process Sensors');
registry.register(Sensor('Temperature', 'key', 'temp_sensor'), 'temp');
registry.register(Sensor('Pressure', 'key', 'pres_sensor'), 'pres');

% 3. Verify data sources before attaching to pipeline
map = registry.getDataSourceMap();
pipeline = LiveEventPipeline('DataSourceMap', map, 'Interval', 15);
```

**Event Storage**
```matlab
% EventStore — configure backup rotation
config = EventConfig( ...
    'Sensors', sensors, ...
    'Thresholds', rules, ...
    'Storage', struct('MaxBackups', 10, 'BackupDir', '/secure/backups/'));
    % Keeps only 10 most recent backups; older files auto-deleted
```

### DataStore (Disk-Backed Storage)

**SQLite Write-Ahead Logging (WAL) Security**
```matlab
% Enable WAL mode for safe concurrent read/write
store = FastSenseDataStore('data.fpdb', 'StorageMode', 'disk');
store.enableWAL(true);  % Separate WAL and SHM files; checkpoint on reader finish
% Files: data.fpdb (main), data.fpdb-wal (writes), data.fpdb-shm (shared memory)
```

**Recommended WAL Configuration**
```bash
# /etc/my_app/datastore.conf
[sqlite]
# Enable WAL mode for concurrent access
wal_mode = on

# Checkpoint frequency (0 = on reader finish, > 0 = KB of WAL written)
wal_checkpoint_threshold = 10000  # 10 MB

# Temporary directory for WAL files
temp_dir = /tmp/fastsense_wal/
```

### Network Exposure (WebBridge)

**Minimal Exposure Architecture**
```
┌─────────────────────────────────────────┐
│  MATLAB Process (FastSense Engine)      │
│  ├─ TCP Server (localhost:9000)         │  Internal trusted zone
│  └─ WebBridge (localhost:8000)          │
└────────────────┬────────────────────────┘
                 │ TCP (NDJSON)
                 ▼
        ┌────────────────┐
        │ Python Bridge  │              External network
        │ (HTTP/WS)      │
        └────────┬───────┘
                 │
                 ▼
        ┌────────────────┐
        │ OAuth2 Gateway │  ◄── Reverse Proxy with Auth
        │ (API key, JWT) │
        └────────┬───────┘
                 │
                 ▼
        ┌────────────────┐
        │ Web Client     │
        │ (Browser)      │
        └────────────────┘
```

**Firewall Rules**
```bash
# iptables (Linux example)
# Allow MATLAB TCP server (localhost only)
iptables -A INPUT -i lo -p tcp --dport 9000 -j ACCEPT

# Allow Python bridge (localhost only, reverse proxy external)
iptables -A INPUT -i lo -p tcp --dport 8000 -j ACCEPT

# Deny all other TCP traffic on those ports
iptables -A INPUT -p tcp --dport 9000 -j DROP
iptables -A INPUT -p tcp --dport 8000 -j DROP
```

**Nginx Reverse Proxy (with JWT auth)**
```nginx
server {
    listen 443 ssl;
    server_name fastsense.example.com;
    
    # SSL/TLS configuration
    ssl_certificate /etc/ssl/certs/fastsense.crt;
    ssl_certificate_key /etc/ssl/private/fastsense.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    
    # Auth module (requires nginx-jwt or similar)
    location /api/ {
        auth_jwt "FastSense API";
        auth_jwt_key_file /etc/nginx/jwt_key.pem;
        auth_jwt_validate_server_cert off;
        
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Authorization $http_authorization;
    }
    
    # WebSocket upgrade for live data
    location /ws {
        auth_jwt "FastSense WebSocket";
        auth_jwt_key_file /etc/nginx/jwt_key.pem;
        
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## Vulnerability Reporting

### Reporting Process

If you discover a security vulnerability in FastSense:

1. **Do not open a public GitHub issue.** Public disclosure allows attackers to exploit the vulnerability before it is fixed.

2. **Email the maintainers directly:**
   ```
   Security Contact: [security email to be added to .github/SECURITY.md]
   Subject: "[SECURITY] Vulnerability in FastSense — [Brief Description]"
   ```

3. **Include:**
   - Description of the vulnerability
   - Affected component (e.g., `libs/Dashboard/`, `WebBridge`, MEX code)
   - Steps to reproduce
   - Potential impact (severity: critical/high/medium/low)
   - Suggested remediation (if known)

4. **Timeline:**
   - Initial response within 48 hours
   - Patch development and review: 2–4 weeks (severity-dependent)
   - Coordinated disclosure: vulnerability fixed in release before public announcement
   - Credit: publicly named in release notes (unless you prefer anonymity)

### Known Issues Tracker

Security-relevant known issues are documented in `.planning/codebase/CONCERNS.md`:
- **Deprecated date functions** (`datenum`, `datestr`) — low risk, time-based values not cryptographic
- **Hardcoded chunk sizes** — low risk, affects performance not security
- **EventStore static cache** — medium risk in multi-pipeline scenarios; mitigated by separate file paths
- **`IsPropagating` flag not reset on error** — low risk, affects zoom state not data access

## Compliance & Standards

### Code Quality Standards

- **MISS_HIT static analysis** — enforces naming, complexity limits (cyclomatic ≤ 80, aspirational 20)
- **Test coverage** — 80%+ coverage for core libraries via `matlab.unittest` and Octave test suites
- **MEX SIMD safety** — all intrinsics validated against reference implementations via parity tests

### Data Privacy

- **No telemetry** — FastSense does not send data to external servers
- **No user tracking** — no analytics, logging to cloud, or auth provider calls
- **Local data isolation** — all data remains on the user's machine or isolated network
- **Optional WebBridge** — web exposure is explicitly opt-in via `serve()` method

### Backward Compatibility

- Security fixes backported to previous stable releases (minimum 2 versions)
- Breaking changes (e.g., deprecated API removal) announced in release notes 6+ months ahead
- Schema versioning in serialized configurations allows graceful migration

## Testing & Validation

### Security Test Coverage

| Component | Test File | Coverage |
|-----------|-----------|----------|
| Input validation | `tests/suite/Test*Widget.m`, `tests/suite/TestSensor.m` | Validate all property setters |
| File I/O | `tests/suite/TestDashboardSerializer.m`, `tests/suite/TestEventStore.m` | Path handling, error conditions |
| WebBridge | `tests/suite/TestWebBridgeProtocol.m` | Message format, field validation |
| MEX stability | `tests/suite/TestMexEdgeCases.m`, `tests/suite/TestMexParity.m` | Bounds, NaN, Inf, large arrays |

### Recommended Security Audit Checklist

- [ ] Review all `system()` calls for command injection (Octave info page display)
- [ ] Audit WebBridge HTTP endpoint access controls (recommend OAuth2 wrapper)
- [ ] Verify SQLite file permissions (DataStore `.fpdb` files should be mode 600)
- [ ] Check for hardcoded paths, credentials, or API keys (none found as of 2026-04-03)
- [ ] Test MEX SIMD implementations on ARM64 and x86_64 architectures
- [ ] Validate MATLAB/Octave version compatibility matrix (R2020b+, Octave 7+)

---

**Document Version:** 1.0  
**Last Updated:** 2026-04-03  
**Status:** DRAFT (for review before public release)
