# Security - FastSense

## Overview

FastSense is a **data visualization and sensor monitoring library for MATLAB/Octave** designed for local scientific computing and industrial monitoring workflows. This security documentation covers the library's authentication, data validation, configuration, and operational security posture.

**Key Principle:** FastSense has **no network-exposed services by default**. Authentication, authorization, and input validation are relevant only when:
1. Using optional WebBridge to expose data via TCP/REST/WebSocket
2. Processing untrusted configuration files (JSON dashboards, saved thresholds)
3. Running event detection on user-supplied sensor data

---

## Authentication & Authorization

### Local-Only Model (Default)

FastSense operates as a **pure MATLAB/Octave library**—no user accounts, no login, no role-based access control.

- **Single-user assumption:** All code runs in the same MATLAB process under one operating system user
- **File-level isolation:** Rely on OS file permissions (Unix: `.mat` files owned by running UID)
- **No secrets management:** No API keys, tokens, or encrypted credentials

### WebBridge (Optional, Experimental)

When using the experimental `WebBridge` class to expose a dashboard via TCP:

```mermaid
graph TB
    A["MATLAB Process<br/>FastSense App"] -->|"TCP Server<br/>NDJSON"| B["Python Bridge<br/>FastAPI"]
    B -->|"REST/WebSocket"| C["Web Client<br/>Browser"]
    style A fill:#fff9c4
    style B fill:#e0f2f1
    style C fill:#f3e5f5
```

**Security Properties:**
- **No authentication layer:** WebBridge uses NDJSON over TCP with no credentials
- **Same-host deployment:** Designed for localhost-only or same-network intranet use
- **Firewall responsibility:** Users must firewall the TCP port (typically 8000) if deployed in untrusted networks
- **No encryption:** Traffic is unencrypted; do NOT expose to WAN without additional TLS proxy

**Recommended Deployment:**
```matlab
% Start WebBridge on localhost only
bridge = WebBridge(dashboard, 'Host', '127.0.0.1', 'Port', 8000);
bridge.serve();
% Access only from http://localhost:8000
```

If WAN exposure is needed, deploy behind an **nginx/Apache reverse proxy** with TLS termination:
```nginx
server {
    listen 443 ssl http2;
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    location / {
        proxy_pass http://127.0.0.1:8000;
    }
}
```

---

## Input Validation & Sanitization

### Trusted vs. Untrusted Data

| Source | Trust Level | Validation |
|--------|-----------|-----------|
| User-supplied sensor data (X/Y arrays) | **High** | Type-checked (numeric) but not bounds-checked |
| Configuration files (JSON dashboards) | **Medium** | Structure validated; file paths checked |
| External sensor data (.mat files) | **Medium** | Format validated; size limits enforced |
| User-supplied thresholds/conditions | **High** | Validation per class contract |

### Input Validation Patterns

**1. Numeric Data (Core Responsibility)**

FastSense assumes **valid numeric time-series input** (sorted X, matching-length Y):

```matlab
function obj = addLine(obj, x, y, varargin)
    % Validation:
    % - x and y must be numeric (double/single)
    % - numel(x) == numel(y)
    % - x must be monotonically increasing (assumed, not checked)
    % - NaN and Inf allowed (IEEE 754 semantics preserved)
    
    if ~isvector(x) || ~isnumeric(x)
        error('FastSense:invalidX', 'X must be a numeric vector');
    end
    if ~isvector(y) || ~isnumeric(y)
        error('FastSense:invalidY', 'Y must be a numeric vector');
    end
    if numel(x) ~= numel(y)
        error('FastSense:lengthMismatch', 'X and Y must have matching length');
    end
end
```

**2. Configuration File Validation (Dashboard JSON)**

```matlab
function obj = loadJSON(filepath)
    % Validation:
    % - File must exist
    % - Must be valid JSON
    % - Structure must match expected schema
    % - Widget types must be registered
    
    if ~isfile(filepath)
        error('DashboardSerializer:fileNotFound', ...
            'Dashboard file not found: %s', filepath);
    end
    
    try
        data = jsondecode(fileread(filepath));
    catch ME
        error('DashboardSerializer:invalidJSON', ...
            'Failed to parse JSON: %s', ME.message);
    end
    
    if ~isstruct(data) || ~isfield(data, 'version')
        error('DashboardSerializer:invalidSchema', ...
            'Dashboard must contain version field');
    end
end
```

**3. Sensor Data File Validation (DataStore)**

```matlab
function obj = FastSenseDataStore(numelMax, dataFile)
    % Validation:
    % - numelMax must be positive integer
    % - dataFile must be writable (when using disk mode)
    % - SQLite database schema validated on open
    
    if ~isnumeric(numelMax) || numelMax <= 0
        error('FastSenseDataStore:invalidSize', ...
            'numelMax must be positive integer');
    end
    
    % Check SQLite database structure
    try
        mksqlite(0, 'PRAGMA integrity_check');
    catch
        error('FastSenseDataStore:corruptedDB', ...
            'SQLite database corrupted: %s', dataFile);
    end
end
```

### Name/String Sanitization

**Dashboard file export sanitization** (prevents path traversal in .m scripts):

```matlab
function filename = defaultImageFilename(obj)
    % Sanitize dashboard name for filesystem
    % Remove: / \ : * ? " < > | and whitespace
    
    name = obj.Name;
    name = regexprep(name, '[/\\:*?"<>|\s]', '');
    if isempty(name)
        name = 'dashboard';
    end
    
    timestamp = datestr(now, 'yyyymmdd_HHMMSS');
    filename = sprintf('%s_%s.png', name, timestamp);
end
```

### Threshold Condition Validation

**State-dependent conditions** (struct field matching):

```matlab
function obj = addCondition(obj, conditionStruct, value)
    % Validation:
    % - conditionStruct fields must match StateChannel keys
    % - value must be numeric scalar
    % - No code injection risk (struct matching is pure data)
    
    if ~isstruct(conditionStruct)
        error('StateTag:invalidCondition', ...
            'Condition must be a struct');
    end
    if ~isnumeric(value) || numel(value) ~= 1
        error('StateTag:invalidValue', ...
            'Value must be a numeric scalar');
    end
end
```

---

## Configuration Security

### Sensitive Configuration

FastSense does **not** handle sensitive data in normal use:
- No API keys
- No authentication secrets
- No encryption keys
- No database credentials (SQLite is file-based, no network access)

### Configuration File Security

**1. Dashboard JSON Files**

Stored as plaintext JSON with no secrets. Example safe config:

```json
{
    "version": 2,
    "theme": "dark",
    "widgets": [
        {
            "type": "fastsense",
            "title": "Pressure Sensor",
            "tag": {
                "type": "sensor",
                "key": "chamber_p"
            }
        }
    ]
}
```

**Threat:** Accidental inclusion of file paths or host information
**Mitigation:** Store configs in user-only-readable directories (`chmod 700`)

**2. Sensor Data Files (.mat, .fpdb)**

Should be protected via OS file permissions:

```bash
# Store SQLite databases with user-only access
chmod 600 /path/to/data.fpdb

# Store thresholds and events in user-only directory
chmod 700 /path/to/sensors/
chmod 600 /path/to/sensors/*.mat
```

### Environment Variables

FastSense respects one environment variable:
- **`FASTSENSE_SKIP_BUILD`** — Skip MEX compilation during `install.m` (CI use)
  ```matlab
  if getenv('FASTSENSE_SKIP_BUILD')
      % Skip build, use pure-MATLAB fallback
  end
  ```

---

## Deployment Security

### Recommended Practices

#### 1. **Local/Single-User Development**

```matlab
% Safe by default
install;  % Compiles MEX, adds paths
fp = FastSense();
fp.render();  % Runs in MATLAB process only
```

**Security checklist:**
- ✅ No network exposure
- ✅ No untrusted input
- ✅ OS file permissions inherited from MATLAB process

#### 2. **Shared Lab Workstation (Multiple Users)**

```bash
# Install globally in shared toolbox location
/opt/fastsense/

# Each user has own dashboard, sensor data
/home/user1/.fastsense/dashboards/
/home/user1/.fastsense/data/

# Protect shared library from modification
chmod 755 /opt/fastsense/  # read-only for non-admin
```

#### 3. **Industrial Monitoring (Live Event Pipeline)**

```matlab
% Trusted environment only
% - Same physical network
% - Firewall blocks external access
% - EventViewer accessed from authorized terminals

config = EventConfig();
config.addSensor(pressureSensor);
config.EventFile = '/var/log/fastsense/events.mat';  % user-only readable
config.MaxBackups = 30;  % rotate daily logs

pipeline = LiveEventPipeline(config);
pipeline.start();  % Runs in background timer
```

**Security checklist:**
- ✅ Event file in `/var/log/` with `chmod 600`
- ✅ Notification email uses local `sendmail` (no external SMTP)
- ✅ Snapshots stored in `/tmp/` with auto-cleanup (7-day retention)
- ✅ No persistent sensor credentials in code

#### 4. **Web Dashboard (WebBridge)**

```matlab
% Intranet-only deployment
bridge = WebBridge(dashboardEngine, ...
    'Host', '192.168.1.100',  % internal IP only
    'Port', 8000);
bridge.serve();

% nginx reverse proxy with TLS (separate configuration)
% - Verify proxy runs on same host or trusted network
% - Do NOT expose port 8000 directly to untrusted networks
```

**Security checklist:**
- ✅ Firewall rule: `iptables -A INPUT -i eth0 -p tcp --dport 8000 -j DROP`
- ✅ Proxy TLS certificate pinned in web client (if automated)
- ✅ No sensitive data in dashboard titles or labels
- ✅ Access logs monitored for anomalies

### Secure Operation Patterns

#### **Periodic Validation**

```matlab
% Weekly check of event store integrity
es = EventStore.load('/var/log/fastsense/events.mat');
assert(numel(es.events) > 0, 'Event store empty or corrupted');

% Check disk usage doesn't exceed policy
s = dir('/var/log/fastsense/');
total_mb = sum([s.bytes]) / 1e6;
assert(total_mb < 5000, 'Disk usage exceeds 5 GB limit');
```

#### **Log Rotation**

```matlab
% Daily backup + cleanup (cron job)
system('cp /var/log/fastsense/events.mat /var/log/fastsense/events_$(date +%Y%m%d).mat');
system('find /var/log/fastsense -name "*.mat" -mtime +30 -delete');
```

#### **Audit Trail**

```matlab
% Log all dashboard changes (if using CI/Git)
% Git history naturally audits who changed which dashboard config
system('git log --oneline dashboards/my_dashboard.json');

% Event detection audit
fprintf('Events since Monday:\n');
es = EventStore.load(eventFile);
since_time = now - 7;  % Last week
relevant = [es.events.StartTime] >= since_time;
disp(es.events(relevant));
```

---

## Cryptographic Considerations

### What FastSense Does NOT Do

- ❌ No encryption of stored data (except via OS-level full-disk encryption)
- ❌ No digital signatures on configurations
- ❌ No password hashing (no passwords at all)
- ❌ No TLS/SSL (handled by external reverse proxy if needed)

### Recommended Addition (User's Responsibility)

If storing sensitive industrial data:

```matlab
% Use OS-level encryption before FastSense writes
% Linux: LUKS full-disk or eCryptfs per-file
% macOS: FileVault full-disk
% Windows: BitLocker full-disk

% Sensitive data should be cleared from memory after use
clear X Y sensitiveData;  % Remove from workspace
```

---

## Dependency Security

### Third-Party Components

| Component | Usage | Security Status |
|-----------|-------|-----------------|
| **SQLite3** | Bundled (amalgamation v3.x) | ✅ Well-maintained, no network access |
| **MATLAB/Octave** | Runtime | User's responsibility to update |
| **Python (WebBridge)** | Optional bridge server | Separate Python security model |
| **uPlot (vendored)** | Browser charting | Vendored copy, no auto-updates |

### MEX Binary Security

- **Source available:** All C/MEX source in `libs/FastSense/private/mex_src/`
- **Reproducible builds:** `build_mex.m` compiles from source (no pre-built binaries shipped)
- **No obfuscation:** Human-readable SIMD code with inline comments

---

## Reporting Security Issues

### Coordinated Disclosure

If you discover a security vulnerability:

1. **Do NOT open a public GitHub issue**
2. **Email:** [security contact email if provided in CITATION.cff]
3. **Include:**
   - Vulnerability description
   - Affected version(s)
   - Proof-of-concept code (non-malicious)
   - Suggested fix (if available)

### Expected Timeline

- **Day 1:** Acknowledge receipt
- **Day 7:** Initial assessment and mitigation plan
- **Day 30:** Public disclosure (after patch release)

---

## Compliance & Standards

### MATLAB/Octave Platform Security

FastSense inherits security properties from its host:
- **MATLAB R2020b+**: Follow MathWorks Security Center guidance
- **GNU Octave 7+**: Follow GNU Octave project security updates

### No Specific Compliance

FastSense is **not** certified for:
- ❌ HIPAA (medical data)
- ❌ PCI-DSS (payment data)
- ❌ FedRAMP (government use)
- ❌ ISO 27001

**If required for your use case:** Implement additional controls externally (OS hardening, network segmentation, data classification).

---

## Testing & Validation

### Security Test Suite

Run automated tests to detect common issues:

```matlab
% Run full test suite (includes input validation tests)
tests/run_all_tests.m

% Specific input validation tests
results = runtests('tests/suite/TestComputeViolations.m');
results = runtests('tests/suite/TestDatastore.m');
```

### Manual Security Checks

```bash
# Check for hardcoded secrets
grep -r "password\|secret\|key\|token" libs/ --include="*.m"

# Check for path traversal vulnerabilities
grep -r "eval\|system\|exec" libs/ --include="*.m"
# (All legitimate uses should be documented)

# Verify file permissions on sensitive paths
ls -l ~/.fastsense/
ls -l /var/log/fastsense/
```

---

## Summary & Quick Reference

```mermaid
graph TB
    A["FastSense Security Posture"] --> B["Authentication"]
    A --> C["Data Protection"]
    A --> D["Operations"]
    A --> E["Incident Response"]
    
    B --> B1["None by default<br/>WebBridge: firewall-based"]
    C --> C1["OS file permissions<br/>No encryption built-in<br/>Input validation on configs"]
    D --> D1["Local-only recommended<br/>Reverse proxy for web<br/>Event log rotation"]
    E --> E1["Coordinate with maintainers<br/>No SLA"]
    
    style A fill:#fff9c4
    style B1 fill:#fff3e0
    style C1 fill:#f3e5f5
    style D1 fill:#e0f2f1
    style E1 fill:#ffebee
```

| What | Mitigation |
|------|-----------|
| **Unauthorized access to dashboards** | Firewall (WebBridge port), OS file permissions |
| **Malicious input in sensor data** | Type validation + bounds checking (user's responsibility) |
| **Leaked event logs** | `chmod 600` + periodic backup/deletion |
| **WebBridge exposure** | localhost-only by default + reverse proxy + TLS |
| **Corrupted configurations** | Schema validation on JSON load |
| **Compromised MATLAB process** | Assume full compromise (local-only design) |

---

**Last Updated:** 2026-04-17
**Scope:** FastSense v2.0+
**Audience:** System administrators, security engineers, users deploying in regulated environments
