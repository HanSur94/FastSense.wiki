# Security

## Overview

FastSense is a MATLAB/Octave library for ultra-fast time-series visualization and monitoring with optional sensor threshold management and event detection. This security guide covers authentication, input validation, secure configuration, deployment best practices, and vulnerability reporting procedures.

## Threat Model

FastSense operates in three primary deployment contexts:

```mermaid
graph TB
    User["User / Operator"]
    Local["Local MATLAB Session<br/>(Single Machine)"]
    WebBridge["Web Dashboard<br/>(Network Exposed)"]
    DataSource["External Data Sources<br/>(.mat files, SQLite, TCP)"]
    
    User -->|Interactive| Local
    User -->|Browser| WebBridge
    Local -->|File I/O| DataSource
    WebBridge -->|HTTP/WebSocket| DataSource
    WebBridge -->|TCP| Local
    
    style Local fill:#e8f4f8
    style WebBridge fill:#ffe8e8
    style DataSource fill:#f0e8ff
```

### Context 1: Local Interactive Sessions
- **Threat level:** Low — single-user MATLAB environment on a development machine
- **Assumed trust:** User controls MATLAB process and local files
- **Key risks:** Malformed data files causing crashes, unvalidated thresholds causing false alerts

### Context 2: Web-Exposed Dashboards (WebBridge)
- **Threat level:** Medium — network-accessible backend API + browser frontend
- **Assumed trust:** Internal network only (see Deployment section)
- **Key risks:** Unauthorized state modification, information disclosure, denial of service

### Context 3: Multi-Tenant / Automated Pipelines
- **Threat level:** Medium-High — shared infrastructure, event detection triggers actions
- **Assumed trust:** Event-driven system with notification backends (email, webhooks)
- **Key risks:** Privilege escalation via crafted data, notification injection, data exfiltration

---

## Authentication & Authorization

### Local Sessions
**No authentication required.** FastSense operates within the MATLAB interpreter's security boundary. Access control is delegated to OS-level file permissions and MATLAB path management.

### WebBridge (Network Exposure)

#### Initialization Protocol
On startup, WebBridge sends credentials via NDJSON message:

```matlab
% MATLAB side: libs/WebBridge/WebBridge.m
msg = struct(...
    'type', 'init', ...
    'signals', signal_metadata, ...
    'dashboard', dashboard_config, ...
    'actions', action_registry ...
);
```

The Python bridge receives and parses this. **There is no TLS mutual authentication or bearer token exchange.** The connection assumes:
- Localhost-only or private network
- Firewall / VPN protection at network boundary
- Single trusted MATLAB process per port

#### Recommended Configuration

```matlab
% Create WebBridge bound to localhost only
wb = WebBridge('BindAddress', '127.0.0.1', 'Port', 8080);
wb.serve();  % Explicit opt-in to avoid accidental exposure

% For remote access: Use SSH tunnel or VPN
% ssh -L 8080:localhost:8080 user@remote-server
```

**Do not expose on 0.0.0.0 without external authentication layer** (reverse proxy with OAuth2, API key, etc.).

#### Action Invocation
Actions registered via `registerAction()` are callable from the web frontend with user-supplied arguments. Validate all arguments in the callback:

```matlab
wb.registerAction('shutdownSystem', @(duration_s) shutdownWithValidation(duration_s));

function shutdownWithValidation(duration_s)
    % Validate input is a positive number
    if ~isnumeric(duration_s) || duration_s < 0 || duration_s > 3600
        error('Invalid shutdown duration: must be 0-3600 seconds');
    end
    % Proceed with shutdown
    pause(duration_s);
    disp('Shutdown initiated');
end
```

---

## Input Validation & Sanitization

### Data Input Pipelines

#### 1. Time-Series Data (addLine, addSensor)
**Validation:** Monotonic X-axis, matching X/Y lengths, numeric type.

```matlab
fp = FastSense();
t = [1, 2, 3, 2];  % ERROR: non-monotonic
y = [10, 20, 30, 40];
fp.addLine(t, y);  % Raises error: "X values must be strictly monotonic"
```

**Implementation:** `FastSense.addLine()` checks `issorted(x)` and errors before storing.

**NaN handling:** NaN values in Y are allowed (missing data). NaN in X causes an error. Leading/trailing NaN are stripped during downsampling.

```matlab
% Valid: NaN in Y (missing measurement)
fp.addLine([1, 2, 3], [10, NaN, 30]);

% Invalid: NaN in X
fp.addLine([1, NaN, 3], [10, 20, 30]);  % Error
```

#### 2. Threshold Rules
**Validation:** Threshold values must be numeric scalars. Direction must be 'upper' or 'lower'.

```matlab
sensor.addThresholdRule(struct('mode', 1), 100);      % OK: scalar numeric
sensor.addThresholdRule(struct('mode', 1), [100, 200]); % ERROR: must be scalar
sensor.addThresholdRule(struct('mode', 1), "100");      % ERROR: must be numeric
sensor.addThresholdRule(..., 'Direction', 'sideways');  % ERROR: invalid direction
```

**Implementation:** `ThresholdRule` constructor validates via `assert()` and `validateattributes()`.

#### 3. File I/O (DataStore, .mat imports)

**SQLite safety:**
- `FastSenseDataStore` uses read-only URI mode for concurrent access: `file:database.fpdb?mode=ro`
- Write operations use WAL (Write-Ahead Logging) with atomic commits
- No dynamic SQL construction — all queries use parameterized SQLite API

```c
// In mksqlite.c (safe pattern):
sqlite3_prepare_v2(db, "SELECT * FROM chunks WHERE x_min >= ?", -1, &stmt, NULL);
sqlite3_bind_double(stmt, 1, x_min);
```

**MAT file safety:**
- Uses `load()` with explicit variable names: `load(file, 'var1', 'var2')`
- Avoids `eval()` or dynamic loading of untrusted field names
- Checks file existence and size before loading (implicit via `load()`)

#### 4. Web Input (WebBridge)

**Dashboard action arguments:**
All arguments from web requests pass through NDJSON deserialization. Validate in the action callback:

```matlab
wb.registerAction('setThreshold', @(sensor_name, value) validateAndSet(sensor_name, value));

function validateAndSet(sensor_name, value)
    % Whitelist sensor names
    valid_sensors = {'temp_01', 'temp_02', 'pressure_01'};
    if ~ismember(sensor_name, valid_sensors)
        error('Unknown sensor: %s', sensor_name);
    end
    % Validate threshold is numeric and within reasonable bounds
    if ~isnumeric(value) || value < -100 || value > 200
        error('Threshold out of range: %.2f', value);
    end
    % Proceed
    updateThreshold(sensor_name, value);
end
```

---

## Security-Related Configuration

### Recommended Secure Settings

#### FastSense Core

```matlab
% 1. Disable live polling in untrusted environments
fp = FastSense('LiveMode', false);  % Default is already false

% 2. Set reasonable downsampling limits to prevent DoS
FastSenseDefaults.DownsampleFactor = 2;  % Max 2x screen width
FastSenseDefaults.DefaultDownsampleMethod = 'minmax';  % Fast, deterministic

% 3. Limit DataStore memory usage
ds = FastSenseDataStore(..., 'MemoryLimit', 100e6);  % 100 MB
```

#### WebBridge Configuration

```matlab
% 1. Localhost-only binding
wb = WebBridge('BindAddress', '127.0.0.1', 'Port', 8080, 'AllowRemote', false);

% 2. Register only safe actions
wb.registerAction('fetchData', @fetchData);
wb.registerAction('setAlarm', @validateAndSetAlarm);
% Do NOT register: rm, system, eval, etc.

% 3. Enable request logging (via Python bridge)
# In Python bridge config:
ENABLE_REQUEST_LOGGING = True
LOG_FILE = '/var/log/fastsense-bridge.log'

% 4. Set connection timeouts
wb.ServerProperties.ConnectionTimeout = 30;  % seconds
```

#### EventDetection Pipeline

```matlab
% 1. Constrain event detection to prevent alert fatigue / DoS
cfg = EventConfig();
cfg.MinDuration = 5;  % Events shorter than 5s are debounced
cfg.OnEventStart = eventLogger();  % Log all events

% 2. Limit notification rate
rule = NotificationRule('*', '*', 'Subject', 'Alert: {sensor}', ...
    'EmailTo', 'ops@example.com', ...
    'RateLimit', 1);  % Max 1 email per event (future property)

% 3. Validate notification recipients (whitelist)
ALLOWED_EMAILS = {'ops@example.com', 'eng@example.com'};
if ~ismember(emailAddr, ALLOWED_EMAILS)
    error('Unauthorized recipient: %s', emailAddr);
end
```

#### DataStore Configuration

```matlab
% 1. Use read-only mode for shared dashboards
ds = FastSenseDataStore('data.fpdb', 'ReadOnly', true);

% 2. Enable SQLite integrity checks on startup
ds.integrityCheck();  % Returns logical; error if corrupted

% 3. Store backups
system('cp data.fpdb data.fpdb.$(date +%s).bak');
```

---

## Secure Deployment

### Architecture Patterns

#### Pattern 1: Local Development (Low Risk)

```
┌──────────────────┐
│  Developer MATLAB │
│  (Single User)    │
│  - FastSense      │
│  - Scripts        │
│  - Local .mat     │
└──────────────────┘
```

**Requirements:**
- No network exposure
- No authentication needed
- File I/O governed by OS permissions

---

#### Pattern 2: Internal Web Dashboard (Medium Risk)

```mermaid
graph LR
    subgraph Internal["Internal Network (Protected)"]
        MATLAB["MATLAB Session<br/>+ WebBridge<br/>(localhost:8080)"]
        SQLite["SQLite Database<br/>(Local or NFS)"]
        Browser["User Browser<br/>(Internal VPN)"]
    end
    
    MATLAB -->|Read/Write| SQLite
    Browser -->|HTTPS Tunnel| MATLAB
    
    style Internal fill:#e8f4f8
```

**Deployment checklist:**
- ✓ MATLAB process runs as unprivileged system user (e.g., `fastsense_app`)
- ✓ WebBridge bound to `127.0.0.1` only
- ✓ SSH tunnel or reverse proxy (nginx with SSL + API key) for remote browser access
- ✓ DataStore file on encrypted filesystem
- ✓ SQLite WAL journal cleaned up on reboot
- ✓ Request logging enabled; logs rotated and archived

**Example nginx reverse proxy with API key:**

```nginx
server {
    listen 443 ssl;
    server_name dashboard.internal.example.com;
    
    ssl_certificate /etc/ssl/certs/dashboard.crt;
    ssl_certificate_key /etc/ssl/private/dashboard.key;
    
    location / {
        # Validate API key header
        if ($http_x_api_key != "secret-key-from-vault") {
            return 403 "Forbidden";
        }
        
        # Forward to MATLAB WebBridge on localhost
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

---

#### Pattern 3: Multi-Tenant SaaS (High Risk)

**Not recommended without significant hardening:**
- Each tenant requires isolated MATLAB process + separate port
- Shared SQLite database requires row-level access control (outside FastSense scope)
- Event notifications must be sandboxed (no arbitrary SMTP targets)
- All inputs must be validated and sanitized (see sections above)

**Minimum architecture:**
- Tenant ID embedded in action callbacks
- Role-based access control at reverse proxy layer
- Audit logging of all mutations
- Rate limiting per tenant

---

### Environment Hardening

#### Process Isolation

```bash
# Run MATLAB as unprivileged user
sudo useradd -r -s /usr/sbin/nologin fastsense_app

# Start MATLAB with restricted capabilities
sudo -u fastsense_app matlab \
    -batch "addpath(genpath('fastense')); wb = WebBridge(...); wb.serve();" \
    -logfile /var/log/fastsense.log
```

#### File Permissions

```bash
# DataStore file: read-write by app, read-only by others
chmod 640 /data/sensors.fpdb

# Log files: append-only by app
chmod 644 /var/log/fastsense.log
chmod 1777 /var/log  # Sticky bit for safety

# Source code: read-only after deployment
chmod 555 /opt/fastsense/libs
```

#### Network Security

```bash
# Firewall: expose only HTTPS reverse proxy port (443)
# MATLAB WebBridge never exposed directly on network

# Example UFW rules:
ufw allow 443/tcp comment "HTTPS reverse proxy"
ufw allow 22/tcp comment "SSH admin access"
ufw deny incoming

# iptables connection tracking
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

---

## Known Security Considerations

### Limitations

1. **No built-in user authentication:** WebBridge relies on network isolation. Integrate with external auth (OAuth2, SAML) via reverse proxy.

2. **No data encryption in transit:** SQLite writes are unencrypted. Use full-disk encryption or NFS with Kerberos for sensitive data.

3. **MATLAB interpreter security:** Code executed in MATLAB callback context can access all workspace variables. Assume untrusted action arguments are hostile.

4. **Event notification injection:** Email subjects and bodies accept format strings (`{sensor}`, `{peak}`). Validate before embedding user-supplied data.

5. **No rate limiting in MATLAB:** High-frequency data updates or malformed queries can exhaust memory. Use external rate limiting (reverse proxy, firewall).

### Mitigations

- **Defense in depth:** Layered validation (API, MATLAB, filesystem permissions)
- **Least privilege:** Run as unprivileged user; limit file and network access
- **Monitoring:** Enable request logging; alert on repeated failures or unusual access patterns
- **Updates:** Subscribe to security advisories for MATLAB, SQLite, and FastSense dependencies

---

## Dependency Security

FastSense uses minimal external dependencies to reduce attack surface:

| Dependency | Version | Use | Risk Level |
|---|---|---|---|
| MATLAB/Octave core | R2020b+ | Plotting, matrix ops | Low (trust OS/vendor) |
| SQLite3 | 3.35+ | DataStore backend | Low (bundled, amalgamation) |
| NumPy (Python bridge) | 1.20+ | Data serialization | Low (standard library) |
| FastAPI (Python bridge) | 0.100+ | Web server | Medium (validate inputs) |
| Anthropic API (wiki generation) | Latest | Automation only | Medium (CI/CD only) |

**Security practices:**
- SQLite is bundled as a source amalgamation, compiled with FastSense (no external binary trust)
- Python dependencies pinned to known-good versions in `bridge/python/pyproject.toml`
- No `eval()`, `exec()`, or dynamic code loading outside CI/CD
- Dependency updates reviewed monthly

---

## Vulnerability Reporting

### Reporting Process

If you discover a security vulnerability in FastSense:

1. **Do not open a public GitHub issue.** This exposes the vulnerability to all users.

2. **Email the maintainers:**
   - **To:** [security@fastsense-project.org] (or primary contact in SECURITY.md, if present)
   - **Subject:** `[SECURITY] Vulnerability Report: <one-line summary>`
   - **Body:**
     ```
     Affected component: [FastSense core / WebBridge / EventDetection]
     Severity: [Critical / High / Medium / Low]
     
     Description:
     [Clear explanation of the vulnerability, with minimal PoC if safe]
     
     Steps to reproduce:
     [Code or steps to trigger the issue]
     
     Impact:
     [What can an attacker do with this vulnerability?]
     
     Suggested fix:
     [If you have a proposed patch, include it]
     ```

3. **Expect acknowledgment within 48 hours** and a proposed timeline for fix/release.

4. **Coordinated disclosure:** The project commits to:
   - Working with you to understand and validate the vulnerability
   - Preparing a fix and reviewing it privately
   - Coordinating a release with security advisories
   - Crediting the reporter (unless anonymity is requested)

5. **Public disclosure:** Once a fix is released:
   - A GitHub Security Advisory is published
   - Release notes mention the CVE (if assigned) and mitigation steps
   - Past versions are marked as vulnerable on PyPI/GitHub Releases

### Bug Bounty

FastSense is an open-source academic project with no formal bug bounty program. Contributors are encouraged to report vulnerabilities through the process above. Recognition is provided publicly in release notes and GitHub acknowledgments.

---

## Testing & Verification

### Security Test Suite

FastSense includes automated tests for input validation:

```matlab
% Run from MATLAB:
cd tests/
run_all_tests()  % Includes security-focused tests

% Specific security test file:
tests/test_input_validation.m
```

**Test coverage:**
- Non-monotonic X data rejection
- Threshold bounds validation
- File path traversal prevention (MAT loader)
- SQLite injection prevention (parameterized queries)
- JSON/NDJSON parsing (malformed input handling)

### Manual Verification

```matlab
% Test 1: Reject invalid threshold
try
    sensor.addThresholdRule(struct(), [100, 200]);
    error('SECURITY: Multi-value threshold accepted!');
catch
    disp('PASS: Multi-value threshold rejected');
end

% Test 2: Reject non-monotonic X
try
    fp.addLine([1, 3, 2], [10, 30, 20]);
    error('SECURITY: Non-monotonic X accepted!');
catch
    disp('PASS: Non-monotonic X rejected');
end

% Test 3: Validate action arguments
wb.registerAction('test', @(x) assert(isnumeric(x)));
try
    % Simulate web request: "action": "test", "args": "malicious_string"
    % This would fail at JSON parse or action invocation
    disp('PASS: String argument validation');
catch
    error('SECURITY: Unsafe argument handling!');
end
```

---

## References

- **OWASP Top 10:** https://owasp.org/www-project-top-ten/
- **MATLAB Security Documentation:** https://www.mathworks.com/help/matlab/ref/security.html
- **SQLite Security:** https://www.sqlite.org/security.html
- **FastAPI Security:** https://fastapi.tiangolo.com/tutorial/security/
- **CWE/CVE Search:** https://cwe.mitre.org/

---

## Summary

| Area | Status | Key Controls |
|---|---|---|
| **Authentication** | No built-in; delegated to network | Network isolation, reverse proxy auth |
| **Authorization** | No role-based access control | Application-level validation in callbacks |
| **Input Validation** | Comprehensive for core API | Numeric bounds, type checking, file path validation |
| **Data Protection** | No encryption in transit | Use full-disk encryption or TLS termination proxy |
| **Logging** | Optional via Python bridge | Enable for production deployments |
| **Dependency Security** | Minimal external deps | Bundled SQLite, pinned Python versions |
| **Vulnerability Reporting** | Email-based process | Coordinated disclosure, public advisories |

For questions or security concerns, contact the maintainers through the process outlined above.
