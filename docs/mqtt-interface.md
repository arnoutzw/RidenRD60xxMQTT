# MQTT Interface

This document describes the MQTT topics and message formats used by RidenRD60xxMQTT.

## Overview

The bridge publishes PSU state and subscribes to control commands via MQTT. All topics are prefixed with a configurable base topic (default: `riden_psu`).

## Topic Hierarchy

```
{base_topic}/
├── bridge/
│   └── status                    # Bridge online/offline status (LWT)
└── psu/
    ├── list                      # Published: Available PSU list
    ├── list/get                  # Subscribed: Request PSU list
    └── {identity}/
        ├── state                 # Published: PSU state
        ├── state/get             # Subscribed: Request state query
        └── state/set             # Subscribed: Modify PSU state
```

## Topics Reference

### Bridge Status

**Topic**: `{base_topic}/bridge/status`

**Direction**: Published by bridge

**Purpose**: Indicates bridge online/offline status using MQTT Last Will and Testament (LWT).

**Payload**:
| Value | Description |
|-------|-------------|
| `online` | Bridge is connected and operational |
| `offline` | Bridge disconnected (LWT message) |

**Example**:
```
Topic: riden_psu/bridge/status
Payload: online
```

### PSU List

**Topic**: `{base_topic}/psu/list`

**Direction**: Published by bridge

**Purpose**: Lists all known PSUs with their connection status.

**Payload**: JSON array of PSU objects

**PSU Object Format**:
```json
{
    "identity": "60181_12345",
    "friendly_name": "Desk 18A",
    "connected": true
}
```

**Example**:
```json
[
    {
        "identity": "60181_12345",
        "friendly_name": "Desk 18A",
        "connected": true
    },
    {
        "identity": "60062_67890",
        "friendly_name": "Desk 6A",
        "connected": false
    }
]
```

### PSU List Request

**Topic**: `{base_topic}/psu/list/get`

**Direction**: Subscribed by bridge

**Purpose**: Triggers the bridge to publish the PSU list.

**Payload**: Any (payload is ignored)

**Example**:
```
Topic: riden_psu/psu/list/get
Payload: (empty)
```

### PSU State

**Topic**: `{base_topic}/psu/{identity}/state`

**Direction**: Published by bridge

**Purpose**: Reports current PSU state including all measurements and settings.

**Payload**: JSON object with state fields

**State Fields**:
| Field | Type | Unit | Description |
|-------|------|------|-------------|
| model | int | - | PSU model number (e.g., 60181) |
| serial_number | int | - | PSU serial number |
| firmware_version | int | - | Firmware version number |
| temp_deg_c | float | °C | Internal temperature |
| temp_deg_f | float | °F | Internal temperature |
| output_voltage_set | float | V | Voltage setpoint |
| output_current_set | float | A | Current setpoint |
| output_voltage_disp | float | V | Measured output voltage |
| output_current_disp | float | A | Measured output current |
| output_power_disp | float | W | Calculated output power |
| input_voltage | float | V | Input voltage |
| protection_status | string | - | "normal", "ovp", or "ocp" |
| output_mode | string | - | "cv" or "cc" |
| output_enable | bool | - | Output enabled state |
| preset | int | - | Active preset (0-9) |
| current_range | string | - | "low" or "high" |
| battery_mode | bool | - | Battery mode enabled |
| battery_voltage | float | V | Battery cutoff voltage |
| ext_temp_deg_c | float | °C | External probe temperature |
| ext_temp_deg_f | float | °F | External probe temperature |
| batt_ah | float | Ah | Battery amp-hours |
| batt_wh | float | Wh | Battery watt-hours |
| presets | array | - | M0-M9 preset configurations |
| update_period | float | s | Automatic update period |

**Preset Object Format**:
```json
{
    "voltage": 12.0,
    "current": 5.0,
    "ovp": 13.0,
    "ocp": 5.5
}
```

**Example**:
```json
{
    "model": 60181,
    "serial_number": 12345,
    "firmware_version": 141,
    "temp_deg_c": 32.5,
    "temp_deg_f": 90.5,
    "output_voltage_set": 12.0,
    "output_current_set": 3.0,
    "output_voltage_disp": 11.98,
    "output_current_disp": 2.15,
    "output_power_disp": 25.76,
    "input_voltage": 24.5,
    "protection_status": "normal",
    "output_mode": "cv",
    "output_enable": true,
    "preset": 0,
    "current_range": "high",
    "battery_mode": false,
    "battery_voltage": 10.5,
    "ext_temp_deg_c": 0.0,
    "ext_temp_deg_f": 32.0,
    "batt_ah": 0.0,
    "batt_wh": 0.0,
    "presets": [
        {"voltage": 12.0, "current": 3.0, "ovp": 13.0, "ocp": 3.5},
        {"voltage": 5.0, "current": 2.0, "ovp": 6.0, "ocp": 2.5},
        ...
    ],
    "update_period": 60.0
}
```

### PSU State Request

**Topic**: `{base_topic}/psu/{identity}/state/get`

**Direction**: Subscribed by bridge

**Purpose**: Triggers a state query for the specified PSU.

**Payload**: Any (payload is ignored)

**Example**:
```
Topic: riden_psu/psu/60181_12345/state/get
Payload: (empty)
```

### PSU State Set

**Topic**: `{base_topic}/psu/{identity}/state/set`

**Direction**: Subscribed by bridge

**Purpose**: Modifies PSU parameters.

**Payload**: JSON object with fields to modify (only include fields to change)

**Settable Fields**:
| Field | Type | Unit | Range | Description |
|-------|------|------|-------|-------------|
| output_voltage_set | float | V | 0-60 | Voltage setpoint |
| output_current_set | float | A | 0-max | Current setpoint |
| output_enable | bool/int | - | true/false | Enable/disable output |
| preset | int | - | 0-9 | Load preset |
| current_range | int | - | 0=low, 1=high | Set current range |
| m0_ovp | float | V | 0-62 | Over-voltage protection |
| m0_ocp | float | A | 0-max | Over-current protection |
| update_period | float | s | 0-60 | Auto-update period (0=disabled) |

**Examples**:

Set voltage to 12V:
```json
{"output_voltage_set": 12.0}
```

Enable output:
```json
{"output_enable": true}
```

Set multiple parameters:
```json
{
    "output_voltage_set": 5.0,
    "output_current_set": 2.0,
    "output_enable": true
}
```

Set protection limits:
```json
{
    "m0_ovp": 13.0,
    "m0_ocp": 3.5
}
```

Change update period:
```json
{"update_period": 30}
```

Disable automatic updates:
```json
{"update_period": 0}
```

## Home Assistant MQTT Discovery

When enabled, the bridge publishes discovery configuration for automatic Home Assistant integration.

### Discovery Topic Format

```
{discovery_prefix}/{component}/{node_id}/{object_id}/config
```

Where:
- `discovery_prefix`: Configurable (default: `homeassistant`)
- `component`: Entity type (`sensor`, `switch`, `number`, `button`, `binary_sensor`)
- `node_id`: PSU identity
- `object_id`: Entity identifier

### Example Discovery Topics

```
homeassistant/sensor/60181_12345/output_voltage/config
homeassistant/switch/60181_12345/output_enable/config
homeassistant/number/60181_12345/set_voltage/config
homeassistant/button/60181_12345/request_state/config
homeassistant/binary_sensor/60181_12345/connection_status/config
```

### Discovery Payload Structure

**Sensor Example** (Output Voltage):
```json
{
    "name": "Output Voltage",
    "unique_id": "60181_12345_output_voltage",
    "state_topic": "riden_psu/psu/60181_12345/state",
    "value_template": "{{ value_json.output_voltage_disp }}",
    "unit_of_measurement": "V",
    "device_class": "voltage",
    "state_class": "measurement",
    "availability": [
        {
            "topic": "riden_psu/bridge/status",
            "payload_available": "online",
            "payload_not_available": "offline"
        },
        {
            "topic": "riden_psu/psu/list",
            "value_template": "{{ 'online' if value_json | selectattr('identity', 'eq', '60181_12345') | selectattr('connected', 'eq', true) | list | count > 0 else 'offline' }}"
        }
    ],
    "availability_mode": "all",
    "device": {
        "identifiers": ["60181_12345"],
        "name": "Desk 18A",
        "manufacturer": "RuiDeng",
        "model": "RD6018",
        "sw_version": "1.41"
    }
}
```

**Switch Example** (Output Enable):
```json
{
    "name": "Output Enable",
    "unique_id": "60181_12345_output_enable",
    "state_topic": "riden_psu/psu/60181_12345/state",
    "value_template": "{{ 'ON' if value_json.output_enable else 'OFF' }}",
    "command_topic": "riden_psu/psu/60181_12345/state/set",
    "payload_on": "{\"output_enable\": true}",
    "payload_off": "{\"output_enable\": false}",
    "device": { ... }
}
```

**Number Example** (Set Voltage):
```json
{
    "name": "Set Voltage",
    "unique_id": "60181_12345_set_voltage",
    "state_topic": "riden_psu/psu/60181_12345/state",
    "value_template": "{{ value_json.output_voltage_set }}",
    "command_topic": "riden_psu/psu/60181_12345/state/set",
    "command_template": "{\"output_voltage_set\": {{ value }}}",
    "min": 0,
    "max": 60,
    "step": 0.01,
    "unit_of_measurement": "V",
    "device": { ... }
}
```

**Button Example** (Request State):
```json
{
    "name": "Request State",
    "unique_id": "60181_12345_request_state",
    "command_topic": "riden_psu/psu/60181_12345/state/get",
    "payload_press": "",
    "device": { ... }
}
```

### Discovered Entities

| Entity Type | Entity | Description |
|-------------|--------|-------------|
| sensor | Model | PSU model number |
| sensor | Serial Number | PSU serial number |
| sensor | Firmware Version | Firmware version |
| sensor | Internal Temp | Internal temperature (°C) |
| sensor | External Temp | External probe temperature (°C) |
| sensor | Output Voltage | Measured output voltage (V) |
| sensor | Output Current | Measured output current (A) |
| sensor | Output Power | Output power (W) |
| sensor | Input Voltage | Input voltage (V) |
| sensor | Protection Status | Normal/OVP/OCP |
| sensor | Output Mode | CV/CC mode |
| sensor | Current Range | High/Low range |
| sensor | Battery Mode | Battery mode status |
| sensor | Battery Voltage | Battery cutoff voltage (V) |
| sensor | Battery Ah | Battery amp-hours |
| sensor | Battery Wh | Battery watt-hours |
| binary_sensor | Connection Status | PSU online/offline |
| switch | Output Enable | Turn output on/off |
| number | Set Voltage | Voltage setpoint (0-60V) |
| number | Set Current | Current setpoint (0-max A) |
| number | OVP | Over-voltage protection (0-62V) |
| number | OCP | Over-current protection (0-max A) |
| number | Update Period | Auto-update interval (0-60s) |
| button | Request State | Manual state refresh |

## Message Flow Examples

### Reading PSU State

```
1. Client subscribes: riden_psu/psu/60181_12345/state
2. Client publishes:  riden_psu/psu/60181_12345/state/get
3. Bridge queries PSU via Modbus
4. Bridge publishes:  riden_psu/psu/60181_12345/state
   Payload: {"output_voltage_disp": 12.0, ...}
```

### Setting Voltage

```
1. Client publishes:  riden_psu/psu/60181_12345/state/set
   Payload: {"output_voltage_set": 5.0}
2. Bridge writes Modbus register
3. Bridge waits 0.5 seconds
4. Bridge queries PSU state
5. Bridge publishes:  riden_psu/psu/60181_12345/state
   Payload: {"output_voltage_set": 5.0, "output_voltage_disp": 4.98, ...}
```

### Toggling Output

```
1. Client publishes:  riden_psu/psu/60181_12345/state/set
   Payload: {"output_enable": true}
2. Bridge writes OUTPUT_ENABLE register
3. PSU enables output
4. Bridge queries and publishes new state
```

## QoS and Retention

| Topic | QoS | Retained | Notes |
|-------|-----|----------|-------|
| bridge/status | 1 | Yes | LWT message |
| psu/list | 1 | Yes | Updated on PSU connect/disconnect |
| psu/{id}/state | 0 | Yes | Latest state always available |
| psu/{id}/state/get | 0 | No | Request only |
| psu/{id}/state/set | 0 | No | Command only |

## Error Handling

### Invalid JSON
Messages with invalid JSON are logged and ignored.

### Unknown Fields
Unknown fields in state/set messages are ignored.

### Invalid Values
Values outside valid ranges may be rejected by the PSU or cause errors.

### PSU Offline
Commands to offline PSUs are queued by the MQTT broker if using QoS > 0.

## See Also

- [Architecture Overview](architecture-overview.md)
- [Bridge Component](bridge-component.md)
- [Configuration Reference](configuration.md)
