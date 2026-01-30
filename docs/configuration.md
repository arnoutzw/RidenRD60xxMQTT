# Configuration Reference

This document describes all configuration options for the RidenRD60xxMQTT bridge and GUI applications.

## Configuration File Location

### Bridge

The bridge looks for configuration in:
```
./config/config.ini
```

On first run, it copies `config_example.ini` to `config/config.ini`.

### GUI

The GUI uses platform-specific configuration directories:

| Platform | Location |
|----------|----------|
| Linux | `~/.config/riden_psu_gui/config.ini` |
| macOS | `~/Library/Application Support/riden_psu_gui/config.ini` |
| Windows | `%APPDATA%\riden_psu_gui\config.ini` |

## Configuration Sections

### [MQTT] Section

MQTT broker connection settings.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| hostname | string | `localhost` | MQTT broker hostname or IP |
| port | int | `1883` | MQTT broker port |
| client_id | string | `rd60xx_bridge` | MQTT client identifier |
| username | string | (empty) | MQTT authentication username |
| password | string | (empty) | MQTT authentication password |
| ca_cert | string | (empty) | Path to CA certificate for TLS |
| client_cert | string | (empty) | Path to client certificate for mTLS |
| client_key | string | (empty) | Path to client private key for mTLS |
| insecure | bool | `no` | Allow insecure TLS (skip hostname verification) |

#### TLS Configuration Examples

**Standard TLS (server verification only)**:
```ini
[MQTT]
hostname = broker.example.com
port = 8883
ca_cert = /path/to/ca.crt
```

**Mutual TLS (client certificate)**:
```ini
[MQTT]
hostname = broker.example.com
port = 8883
ca_cert = /path/to/ca.crt
client_cert = /path/to/client.crt
client_key = /path/to/client.key
```

**Self-signed certificate (insecure)**:
```ini
[MQTT]
hostname = 192.168.1.100
port = 8883
ca_cert = /path/to/self-signed-ca.crt
insecure = yes
```

### [GENERAL] Section

Application behavior settings.

#### Common Options (Bridge and GUI)

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| log_level | string | `info` | Logging level (debug, info, warning, error, critical) |
| mqtt_base_topic | string | `riden_psu` | Base topic prefix for all MQTT messages |
| mqtt_reconnect_delay_secs | float | `5` | Delay between MQTT reconnection attempts |

#### Bridge-Only Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| log_file | string | (stdout) | Path to log file (omit for stdout) |
| ip_to_identity_cache_timeout_secs | float | `21600` | Cache timeout for IP-to-identity mapping (seconds) |
| set_clock_on_connection | bool | `yes` | Synchronize PSU clock on connection |
| default_update_period | float | `60` | Default automatic state query period (0=disabled) |
| mqtt_discovery_enabled | bool | `yes` | Enable Home Assistant MQTT Discovery |
| mqtt_discovery_prefix | string | `homeassistant` | Home Assistant discovery topic prefix |

#### GUI-Only Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| update_period | float | `0.25` | GUI state display refresh interval (seconds) |
| mqtt_probe_delay_secs | float | `1` | Delay between PSU availability probes |

### [PSUS] Section

Maps PSU identities to friendly names.

**Format**:
```ini
[PSUS]
{model}_{serial} = Friendly Name
```

**Example**:
```ini
[PSUS]
60181_12345 = Desk 18A
60062_67890 = Lab Bench Supply
60125_11111 = RD6012P High Precision
```

The identity is constructed from:
- Model number (register 0)
- Serial number (registers 1-2 combined)

## Complete Example Configuration

### Bridge Configuration

```ini
# Bridge configuration for RidenRD60xxMQTT
# config/config.ini

[MQTT]
# MQTT broker connection
hostname = mqtt.local
port = 1883
client_id = rd60xx_bridge

# Authentication (optional)
username = bridge_user
password = secret_password

# TLS settings (optional)
# ca_cert = /etc/ssl/certs/ca.crt
# client_cert = /etc/ssl/certs/client.crt
# client_key = /etc/ssl/private/client.key
# insecure = no

[GENERAL]
# Logging
log_level = info
log_file = /var/log/rd60xx_bridge.log

# MQTT settings
mqtt_base_topic = riden_psu
mqtt_reconnect_delay_secs = 5

# PSU settings
ip_to_identity_cache_timeout_secs = 21600
set_clock_on_connection = yes
default_update_period = 60

# Home Assistant integration
mqtt_discovery_enabled = yes
mqtt_discovery_prefix = homeassistant

[PSUS]
# PSU identity to friendly name mapping
# Format: {model}_{serial} = Friendly Name
60181_12345 = Workshop PSU
60062_67890 = Desk Supply
60125_11111 = Precision Supply
```

### GUI Configuration

```ini
# GUI configuration for RidenRD60xxMQTT
# ~/.config/riden_psu_gui/config.ini

[MQTT]
hostname = mqtt.local
port = 1883
client_id = rd60xx_gui
username = gui_user
password = gui_password

[GENERAL]
log_level = info
mqtt_base_topic = riden_psu
mqtt_reconnect_delay_secs = 5
update_period = 0.25
mqtt_probe_delay_secs = 1

[PSUS]
60181_12345 = Workshop PSU
60062_67890 = Desk Supply
```

## Configuration Options Details

### log_level

Controls the verbosity of log output.

| Level | Description |
|-------|-------------|
| debug | All messages including detailed diagnostics |
| info | Normal operation messages (default) |
| warning | Warnings and errors only |
| error | Errors only |
| critical | Critical errors only |

### ip_to_identity_cache_timeout_secs

When a PSU connects, the bridge queries its model and serial number to determine identity. This requires the PSU keypad to be unlocked during the query.

By caching the IP-to-identity mapping, subsequent reconnections from the same IP can skip the identity query (useful if keypad is locked).

**Default**: 21600 seconds (6 hours)

**Set to 0** to disable caching (always query identity).

### set_clock_on_connection

When enabled, the bridge synchronizes the PSU's real-time clock with the system time when the PSU connects.

**Default**: `yes`

**Disable** if you want to manage PSU time manually or if time synchronization causes issues.

### default_update_period

Controls automatic state querying:
- **0**: Disabled - only query state on explicit request
- **>0**: Query state every N seconds automatically

**Default**: 60 seconds

**Lower values** increase network traffic but provide more real-time monitoring.
**Higher values** reduce traffic but state updates less frequently.

### mqtt_discovery_enabled

When enabled, the bridge publishes Home Assistant MQTT Discovery configuration for each connected PSU.

**Default**: `yes`

**Disable** if not using Home Assistant or if you prefer manual entity configuration.

### mqtt_discovery_prefix

The topic prefix for Home Assistant MQTT Discovery.

**Default**: `homeassistant`

Only change if you've configured Home Assistant to use a different discovery prefix.

## Environment Variables

The applications do not currently read environment variables. All configuration is via INI files.

To use environment variables in Docker, map them to a configuration file:

```bash
# Generate config from environment
cat > config.ini << EOF
[MQTT]
hostname = ${MQTT_HOST:-localhost}
port = ${MQTT_PORT:-1883}
username = ${MQTT_USER:-}
password = ${MQTT_PASS:-}

[GENERAL]
mqtt_base_topic = ${MQTT_TOPIC:-riden_psu}
log_level = ${LOG_LEVEL:-info}
EOF

docker run -v ./config.ini:/app/config/config.ini ...
```

## Configuration Validation

Both applications validate configuration on startup:

| Validation | Action on Failure |
|------------|-------------------|
| Missing config file | Copy example config, exit with message |
| Invalid INI syntax | Exit with error |
| Missing required section | Use defaults |
| Invalid option value | Use default, log warning |
| Missing MQTT hostname | Exit with error |

## Troubleshooting

### "Config file not found"

The application creates a default config from the example on first run. Check:
- Correct working directory
- Write permissions for config directory

### "MQTT connection failed"

Check:
- Hostname and port are correct
- Broker is running and accessible
- Credentials are correct (if authentication enabled)
- TLS certificates are valid (if TLS enabled)

### "PSU not appearing"

Check:
- PSU is connected to Wi-Fi
- PSU endpoint IP matches bridge host
- Port 8080 is accessible from PSU
- No firewall blocking connection

### "Discovery not working"

Check:
- `mqtt_discovery_enabled = yes`
- `mqtt_discovery_prefix` matches Home Assistant configuration
- Home Assistant MQTT integration is configured

## See Also

- [Deployment Guide](deployment.md)
- [Bridge Component](bridge-component.md)
- [GUI Component](gui-component.md)
