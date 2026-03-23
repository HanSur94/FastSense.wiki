# Security

FastPlot is an open-source MATLAB/Octave data visualization and sensor monitoring library designed for trusted computing environments. This security page documents the project's security posture, recommended deployment practices, and vulnerability reporting procedures.

## Authentication and Authorization

### Design Philosophy

FastPlot does not implement authentication or authorization mechanisms because it is designed for **local use within trusted environments**:

- **Single-user workstations**: Engineers, researchers, and operators running MATLAB/Octave on their own computers
- **Closed internal networks**: Research institutions, manufacturing plants, and laboratories with restricted physical and network access
- **Interactive research tools**: Not intended for multi-user SaaS or public-facing deployments

### WebBridge (Optional TCP Server)

When using the optional `WebBridge` component for web-based visualization:

```mermaid
graph LR
    MATLAB["MATLAB<br/>DashboardEngine"]
    BRIDGE["WebBridge<br/>Python Server"]
    WEB["Web Browser<br/>HTTP/WebSocket"]
    NETWORK["Network Boundary"]
    
    MATLAB -->|TCP NDJSON| NETWORK
    NETWORK -->|Trusted LAN| BRIDGE
    BRIDGE -->|HTTP REST<br/>WebSocket| WEB
    
    style NETWORK fill:#ffcccc
```

**Critical:** `WebBridge` provides **no authentication**. Deployment assumptions:

1. **Network isolation**: TCP server (default port 5000, configurable) listens only on localhost or private network interfaces
2. **Firewall rules**: No port forwarding to untrusted networks
3. **Manual access control**: Users must physically restrict network access at infrastructure level
4. **No sensitive data exposure**: Dashboards contain only operational time-series data, not credentials or personal information

**Recommended WebBridge Security Practices:**

```matlab
% Listen only on localhost (default, secure)
bridge = WebBridge('Host', '127.0.0.1', 'Port', 5000);

% Or explicitly bind to private network interface only
bridge = WebBridge('Host', '192.168.1.100', 'Port', 5000);

% Do NOT expose to public internet without external authentication layer
```

## Input Validation and Sanitization

### Data Validation

All user-provided numerical data undergoes basic validation:

```matlab
classdef FastSense < handle
    methods
        function addLine(obj, x, y, varargin)
            %ADDLINE Validate and add time-series data.
            
            % Monotonicity check on X axis
            if ~issorted(x, 'strictascend')
                error('FastSense:InvalidX', ...
                    'X values must be monotonically increasing');
            end
            
            % Length matching
            if length(x) ~= length(y)
                error('FastSense:LengthMismatch', ...
                    'X and Y must have equal length');
            end
            
            % Type coercion (accepts row/column vectors)
            if iscolumn(x), x = x'; end
            if iscolumn(y), y = y'; end
            
            % NaN is allowed (gap representation)
            % Inf is allowed (extreme values)
            % Both preserved through visualization pipeline
        end
    end
end
```

### Threshold Rule Conditions

State-dependent threshold rules use struct-based conditions (not function handles) for introspection and validation:

```matlab
% Safe: struct conditions are validated
rule = ThresholdRule(struct('machine_state', 1), 75.0, ...
    'Direction', 'upper', 'Label', 'Running Alarm');

% Fields are validated against registered StateChannel keys
if ~ismember(fieldnames(condition), obj.KnownStateKeys)
    warning('Unknown state field: %s', fieldname);
end
```

### SQLite Database Access

Disk-backed storage uses SQLite in read-only URI mode for concurrent safety:

```matlab
% FastSenseDataStore opens .fpdb files in read-only mode
% SQLITE_OPEN_URI | SQLITE_OPEN_READONLY flags
% Prevents accidental writes during visualization
db = sqlite(filename, 'read_only');
```

WAL (Write-Ahead Logging) mode allows safe concurrent reads while MATLAB writes:

```matlab
ds = FastSenseDataStore('data.fpdb');
ds.enableWAL();  % Enables SQLite WAL mode for concurrent access
```

### Web Bridge Protocol

NDJSON messages over TCP are validated:

```python
# bridge/python/fastsense_bridge/tcp_client.py
async def receive_message(self):
    """Receive and parse NDJSON message with validation."""
    line = await self.reader.readline()
    
    try:
        msg = json.loads(line)
        
        # Required fields validation
        assert 'type' in msg, "Missing 'type' field"
        assert msg['type'] in ['init', 'data', 'config'], \
            f"Unknown message type: {msg['type']}"
        
        # Payload structure validation per message type
        if msg['type'] == 'action':
            assert 'name' in msg, "Action missing 'name'"
            assert 'params' in msg, "Action missing 'params'"
        
        return msg
    except json.JSONDecodeError as e:
        logger.error(f"Invalid JSON in NDJSON stream: {e}")
        raise
    except AssertionError as e:
        logger.error(f"Invalid message structure: {e}")
        raise
```

## Security-Related Configuration

### Recommended Configuration Values

#### FastSense Core

```matlab
% Default and recommended settings in FastSenseDefaults()
FastSenseDefaults.DownsampleFactor = 2;        % 2 points/pixel (safe for all displays)
FastSenseDefaults.MinPointsForDownsample = 5000; % Apply only to large datasets
FastSenseDefaults.DefaultDownsampleMethod = 'minmax'; % Shape-preserving
FastSenseDefaults.PyramidReduction = 100;      % Multi-res cache reduction per level
```

**Security implications:**

- **DownsampleFactor = 2**: Preserves visual fidelity while meeting performance targets. Lowering to 1 increases CPU/GPU usage; raising above 3 may miss important features.
- **MinPointsForDownsample = 5000**: Prevents unnecessary downsampling of small datasets, reducing CPU overhead.
- **DefaultDownsampleMethod = 'minmax'**: Shape-preserving MinMax algorithm recommended over LTTB (which requires parameter tuning and is slower).

#### Event Detection

```matlab
cfg = EventConfig();
cfg.MinDuration = 0.5;         % Debounce short glitches (0.5 sec minimum event)
cfg.MaxBackups = 10;           % Rotate event log files, keep last 10
cfg.SeverityEscalation = true; % Escalate brief spikes to highest threshold
```

**Security implications:**

- **MinDuration**: Filters spurious sub-second violations that could trigger false alarms.
- **MaxBackups = 10**: Prevents unbounded disk usage from event logging.
- **SeverityEscalation = true**: Correctly reports worst-case threshold when a spike exceeds multiple alarm levels.

#### WebBridge (if used)

```python
# bridge/python/fastsense_bridge/__main__.py
parser.add_argument('--host', default='127.0.0.1',
    help='HTTP server host (default: localhost only)')
parser.add_argument('--port', default=5000, type=int,
    help='HTTP server port')
parser.add_argument('--max-points', default=4000, type=int,
    help='Max points per data query response (prevents memory exhaustion)')
```

**Recommended values:**

- `--host 127.0.0.1`: Localhost-only (no external access)
- `--port 5000`: Non-standard port (reduces automated scanning)
- `--max-points 4000`: Prevents client from requesting unbounded data slices

### Unsafe Configuration Examples

```matlab
% ❌ DO NOT: Disable downsampling on huge datasets
fp.addLine(x_50M, y_50M, 'DownsampleMethod', 'none');
% Result: 50M points loaded into graphics, crashes

% ❌ DO NOT: Load untrusted function handles as conditions
load('untrusted_config.mat', 'threshold_fn');
rule = ThresholdRule(threshold_fn, 75.0);  % Function handles can execute arbitrary code
% Use struct conditions instead

% ❌ DO NOT: Serve WebBridge on 0.0.0.0 without authentication
bridge = WebBridge('Host', '0.0.0.0', 'Port', 80);
% Exposes all sensor data to entire network without credentials
```

## Best Practices for Secure Deployment

### Local Development (Safest)

```matlab
% Typical local workstation setup — no special configuration needed
install;  % Install libraries
run_all_tests();  % Verify integrity
example_basic;  % Run examples

% FastSense runs entirely locally, no network exposure
fp = FastSense('Theme', 'dark');
fp.addLine(x, y);
fp.render();  % Display in local MATLAB figure window
```

**Security checklist:**

- ✅ No network listeners by default
- ✅ All data stays in MATLAB process memory
- ✅ No external dependencies beyond MATLAB/Octave runtime
- ✅ File I/O restricted to user's working directory

### Closed-Network Dashboard (WebBridge on Private LAN)

If sharing dashboards within a trusted internal network:

```matlab
% MATLAB server (data provider)
dashboard = DashboardEngine(3, 3);
dashboard.addWidget(...);
dashboard.addWidget(...);
dashboard.renderAll();

% Start WebBridge on private network interface only
bridge = WebBridge();
bridge.setDashboard(dashboard);
bridge.serve('Host', '192.168.1.50', 'Port', 5000);  % Private IP
```

**Deployment architecture:**

```
[MATLAB Workstation]
  ↓ TCP NDJSON
[Private Network Switch]
  ↓ HTTP REST / WebSocket
[Browser on Trusted Computer]
  ↓ (firewall blocks external access)
[Internet (no exposure)]
```

**Security checklist:**

- ✅ Bind to private IP (192.168.x.x, 10.x.x.x, 172.16.x.x)
- ✅ Firewall blocks inbound from external networks
- ✅ VPN/SSH tunnel if remote access required
- ✅ No credentials transmitted (trust network isolation)
- ✅ HTTP only on trusted LAN (HTTPS not needed for private networks)
- ✅ Monitor connection logs for unexpected clients

### Secure Remote Access (if required)

If remote access to dashboards is necessary, implement security **outside** FastPlot:

```bash
# SSH tunnel (recommended)
ssh -L 5000:localhost:5000 user@matlab-server.example.com
# Then access http://localhost:5000 in local browser
# All traffic encrypted via SSH

# Or: VPN + private IP binding (more robust)
# - Deploy MATLAB server on private VPN network
# - Connect via corporate VPN before accessing WebBridge
# - Firewall restricts to VPN subnet only
```

**Do NOT:**

- ❌ Expose WebBridge port directly to internet
- ❌ Rely on WebBridge for access control (add authentication layer externally)
- ❌ Use HTTP for sensitive operational data without encryption

### Data Storage Security

#### Sensor Data Files (.mat)

```matlab
% Live pipeline writes event files atomically
eventFile = fullfile(tempdir, 'events_live.mat');
save(eventFile, 'events', 'sensorData', 'timestamp');  % Atomic write
movefile(eventFile, targetFile);  % Atomic rename on POSIX

% File permissions (user responsibility)
% On Linux/Mac:
% chmod 600 events_live.mat     % Read/write owner only
% chmod 700 /path/to/data/      % Directory access owner only

% On Windows: Use NTFS ACLs or folder permissions
```

#### SQLite Databases (.fpdb)

```matlab
% FastSenseDataStore uses SQLite with WAL mode for concurrency
ds = FastSenseDataStore('large_dataset.fpdb');
ds.enableWAL();

% SQLite integrity
ds.verifyDatabase();  % Check database structure and checksums

% File security (user responsibility)
% - Place in directories with restricted access
% - Encrypt filesystem if data is sensitive
% - Regular backups to offline storage
```

## Vulnerability Reporting

### Reporting a Vulnerability

**Do NOT** create a public GitHub issue for security vulnerabilities. Instead:

1. **Email the maintainers:**
   - Send detailed report to `security@fastsense-project.org` (if applicable)
   - Or use GitHub's private vulnerability reporting: https://github.com/[repo]/security/advisories

2. **Include in report:**
   - Description of vulnerability
   - Steps to reproduce (with minimal code example)
   - Affected versions
   - Suggested fix (if available)
   - Your name/affiliation (optional but appreciated)

3. **Expected timeline:**
   - Maintainers acknowledge within 48 hours
   - Investigation begins immediately
   - Patch released within 1-2 weeks for confirmed vulnerabilities
   - Security advisory published after patch is available

### Known Limitations

FastPlot is a **visualization and monitoring library**, not a security product. Known limitations:

| Limitation | Mitigation |
|---|---|
| No built-in authentication | Deploy on trusted networks only |
| No encryption in transit (WebBridge) | Use VPN/SSH tunnel for remote access |
| No audit logging | Implement OS-level monitoring for compliance |
| No data at rest encryption | Use filesystem encryption (BitLocker/FileVault) |
| No protection against code injection via untrusted .mat files | Only load data from trusted sources |
| Event detection debounce is heuristic, not cryptographic | Suitable for operational monitoring, not security events |

## Security by Design Principles

FastPlot follows these principles:

1. **Simplicity over complexity**: Pure MATLAB/Octave, minimal dependencies, no hidden network features
2. **Fail-safe defaults**: Localhost-only networking, strict data validation, conservative downsampling
3. **Trust the environment**: Assumes local or private-network deployment; does not attempt OS-level protection
4. **Data preservation**: Never silently discard or corrupt data; always emit warnings
5. **Testability**: All core functions covered by unit tests; security properties verified in CI

## References

- **MATLAB Best Practices**: https://www.mathworks.com/help/matlab/matlab_prog/code-security.html
- **OWASP Top 10**: https://owasp.org/www-project-top-ten/ (web components only)
- **CVE Reporting**: https://www.cve.org/ResourcesSupport/ReportingGuidance
- **SQLite Security**: https://www.sqlite.org/security.html

---

**Last updated:** 2026-03-19  
**Status:** Stable  
**Maintainers:** FastPlot Core Team
