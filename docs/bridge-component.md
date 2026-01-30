# Bridge Component

The bridge is the core component of RidenRD60xxMQTT, responsible for connecting power supplies to the MQTT broker.

## Overview

The bridge application:
- Acts as a TCP server on port 8080, accepting connections from PSUs
- Communicates with PSUs using Modbus RTU over TCP
- Publishes PSU state to MQTT topics
- Receives commands from MQTT and sends them to PSUs
- Supports Home Assistant MQTT Discovery for automatic integration

## File Structure

```
bridge/
├── main.py                           # Entry point
├── rd60xx_to_mqtt.py                 # Main orchestrator class
├── bridge.py                         # Per-PSU bridge handler
├── rd60xx.py                         # Modbus client wrapper
├── async_modbus_reverse_tcp_client.py # Reverse TCP implementation
├── psu_state.py                      # State persistence
├── mqtt_discovery.py                 # Home Assistant discovery
├── requirements.txt                  # Python dependencies
├── Dockerfile                        # Container configuration
├── config_example.ini                # Configuration template
└── README.md                         # Component documentation
```

## Module Details

### main.py - Entry Point

**Purpose**: Application initialization and configuration loading.

**Responsibilities**:
- Creates config directory if it doesn't exist
- Copies example config on first run
- Parses INI configuration file
- Initializes logging
- Creates and runs `RD60xxToMQTT` instance

**Key Functions**:

```python
def main():
    """Main entry point that:
    1. Sets up config directory
    2. Loads configuration from config/config.ini
    3. Configures logging based on log_level setting
    4. Creates RD60xxToMQTT instance
    5. Runs the async event loop
    """
```

### rd60xx_to_mqtt.py - Orchestrator

**Class**: `RD60xxToMQTT`

**Purpose**: Central coordinator managing PSU connections, MQTT communication, and message routing.

**Constructor Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| mqtt_client | aiomqtt.Client | MQTT client instance |
| mqtt_base_topic | str | Base topic for all MQTT messages |
| mqtt_reconnect_delay_secs | float | Delay between MQTT reconnection attempts |
| ip_to_identity_cache_timeout_secs | float | Cache timeout for IP-to-identity mapping |
| psu_identities | dict | Mapping of identity to friendly names |
| set_clock_on_connection | bool | Whether to sync PSU clock on connect |
| default_update_period | float | Default polling interval |
| mqtt_discovery_enabled | bool | Enable Home Assistant discovery |
| mqtt_discovery_prefix | str | Home Assistant discovery topic prefix |

**Key Methods**:

#### `async run()`
Main service loop that:
1. Creates TCP server on port 8080
2. Starts MQTT inbound task
3. Starts PSU onboarding task
4. Waits indefinitely

#### `psu_connected(client, transport)`
Callback invoked when a PSU connects:
- Stores client reference
- Queues PSU for identity resolution

#### `psu_disconnected(client)`
Callback invoked when a PSU disconnects:
- Cancels associated Bridge task
- Removes from active PSU list
- Updates MQTT PSU list

#### `async _mqtt_inbound()`
MQTT connection and subscription loop:
- Connects to MQTT broker
- Publishes "online" status
- Subscribes to control topics
- Routes incoming messages to appropriate handlers

#### `async _psu_task()`
PSU onboarding loop:
- Dequeues pending PSU connections
- Queries model and serial number
- Creates identity string: `{model}_{serial}`
- Creates Bridge instance
- Publishes discovery configuration
- Queues initial state query

#### `async _mqtt_outbound(identity, state)`
Publishes PSU state to MQTT:
- Topic: `{base_topic}/psu/{identity}/state`
- Payload: JSON-encoded state object

#### `async _send_psu_list()`
Publishes list of available PSUs:
- Topic: `{base_topic}/psu/list`
- Payload: JSON array of PSU objects

**Internal State**:
- `_psus`: Dict mapping identity to Bridge instances
- `_pending_state_gets`: Set of identities with pending state queries
- `_psu_states`: PSUStates object for persistence

### bridge.py - Per-PSU Handler

**Class**: `Bridge`

**Purpose**: Manages interaction with a single connected PSU.

**Constructor Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| psu | RD60xx | Modbus client for PSU |
| identity | str | PSU identity string |
| psu_state | PSUState | Persistent state container |
| set_clock_on_connection | bool | Sync clock on connect |
| default_update_period | float | Default polling interval |
| publish_callback | callable | Callback for publishing state |

**Key Methods**:

#### `queue_state_get()`
Queues a state query request. Non-blocking, uses `put_nowait()`.

#### `queue_state_set(request: dict)`
Queues a state modification request with the parameters to change.

#### `async _psu_task_func()`
Main worker coroutine:
- Runs continuously while PSU is connected
- Processes queue with timeout for periodic queries
- Handles Modbus exceptions

#### `async _psu_task_loop_step() -> bool`
Single iteration of the worker loop:
1. Calculates timeout based on update period
2. Waits for queue item or timeout
3. Processes state get/set requests
4. Returns True to continue, False on cancellation

#### `async _set_clock()`
Synchronizes PSU clock with system time:
- Reads current local time
- Writes to PSU date/time registers

#### `async _set_state(msg: dict)`
Applies state changes from MQTT message:
- Parses message into `RD60xxStateSet`
- Validates parameters
- Writes to PSU via Modbus
- Delays 0.5 seconds, then queries and publishes state

#### `async _get_state()`
Queries full PSU state and publishes:
- Calls `psu.get_state()` for all registers
- Transforms to JSON format
- Invokes publish callback

**State Transformation**:
The bridge transforms `RD60xxStateGet` to JSON with the following mappings:

| Field | Register Value | JSON Value |
|-------|---------------|------------|
| protection_status | 0, 1, 2 | "normal", "ovp", "ocp" |
| output_mode | 0, 1 | "cv", "cc" |
| output_enable | 0, 1 | false, true |
| current_range | 0, 1 | "low", "high" |
| battery_mode | 0, 1 | false, true |

### rd60xx.py - Modbus Client

**Classes**:

#### `RD60xxStateGet` (dataclass)
Read-only state from PSU with all queryable parameters:

```python
@dataclass
class RD60xxStateGet:
    model: int                    # PSU model number (e.g., 60062)
    serial_number: int            # Serial number
    firmware_version: int         # Firmware version
    temp_deg_c: float            # Internal temperature in Celsius
    temp_deg_f: float            # Internal temperature in Fahrenheit
    output_voltage_set: float     # Configured voltage setpoint
    output_current_set: float     # Configured current setpoint
    output_voltage_disp: float    # Actual output voltage
    output_current_disp: float    # Actual output current
    output_power_disp: float      # Actual output power
    input_voltage: float          # Input voltage
    protection_status: int        # 0=normal, 1=ovp, 2=ocp
    output_mode: int              # 0=CV, 1=CC
    output_enable: int            # 0=off, 1=on
    preset: int                   # Current preset (0-9)
    current_range: int            # 0=low, 1=high
    battery_mode: int             # 0=off, 1=on
    battery_voltage: float        # Battery cutoff voltage
    ext_temp_deg_c: float        # External probe temperature
    ext_temp_deg_f: float        # External probe temperature
    batt_ah: float               # Battery capacity (Ah)
    batt_wh: float               # Battery energy (Wh)
    presets: list                 # M0-M9 preset configurations
```

#### `RD60xxStateSet` (dataclass)
Write-only state with optional fields (all Optional[T]):

```python
@dataclass
class RD60xxStateSet:
    output_voltage_set: Optional[float]
    output_current_set: Optional[float]
    output_enable: Optional[int]
    preset: Optional[int]
    current_range: Optional[int]
    m0_ovp: Optional[float]
    m0_ocp: Optional[float]
    update_period: Optional[float]
```

#### `RD60xxRegisters` (Enum)
Modbus register addresses:

| Register | Address | Description |
|----------|---------|-------------|
| MODEL | 0 | PSU model number |
| SERIAL_HI | 1 | Serial number high word |
| SERIAL_LO | 2 | Serial number low word |
| FIRMWARE | 3 | Firmware version |
| TEMP_DEG_C_SIGN | 4 | Temperature sign (0=positive) |
| TEMP_DEG_C_VALUE | 5 | Temperature value |
| OUTPUT_VOLTAGE_SET | 8 | Voltage setpoint |
| OUTPUT_CURRENT_SET | 9 | Current setpoint |
| OUTPUT_VOLTAGE_DISP | 10 | Measured voltage |
| OUTPUT_CURRENT_DISP | 11 | Measured current |
| OUTPUT_POWER_DISP_HI | 12 | Power high word |
| OUTPUT_POWER_DISP_LO | 13 | Power low word |
| INPUT_VOLTAGE | 14 | Input voltage |
| PROTECTION_STATUS | 16 | Protection state |
| OUTPUT_MODE | 17 | CV/CC mode |
| OUTPUT_ENABLE | 18 | Output on/off |
| PRESET | 19 | Active preset |
| CURRENT_RANGE | 20 | Current range |
| ... | ... | (see full list in modbus-protocol.md) |

#### `RD60xx` (class)
**Extends**: `AsyncModbusReverseTcpClient`

**Purpose**: PSU-specific Modbus wrapper with scaling and protocol handling.

**Key Methods**:

##### `async get_state() -> RD60xxStateGet`
Reads all registers and returns state object:
1. Reads registers 0-20 in batch
2. Reads battery registers 32-41
3. Reads presets from cache
4. Applies model-specific scaling
5. Returns populated `RD60xxStateGet`

##### `async set_state(new_state: RD60xxStateSet)`
Writes state changes to PSU:
1. Iterates over non-None fields in `new_state`
2. Applies inverse scaling
3. Writes to appropriate registers
4. Handles special cases (e.g., OVP/OCP go to M0)

##### `async set_clock(year, month, day, hour, minute, second)`
Sets PSU real-time clock.

##### `async _read_presets() -> list`
Reads M0-M9 preset configurations with caching:
- Only refreshes if > 5 seconds since last read
- Returns list of 10 preset dictionaries

**Scaling Configuration**:

```python
# Model-specific scales (divides register value)
_SCALE_MODEL = {
    60062: 100.0,   # RD6006
    60065: 1000.0,  # RD6006P
    60120: 100.0,   # RD6012
    60125: 1000.0,  # RD6012P
    60180: 100.0,   # RD6018
    # ... etc
}
```

### async_modbus_reverse_tcp_client.py - Reverse TCP

**Class**: `AsyncModbusReverseTcpClient`

**Extends**: `ModbusBaseClient`, `asyncio.Protocol`

**Purpose**: Implements reverse TCP pattern where PSU connects to bridge.

**Key Features**:
- Acts as TCP server accepting connections
- Implements asyncio.Protocol for event-driven I/O
- Configures TCP keepalive for connection health
- Supports model-specific transaction handling

**Protocol Methods**:

##### `connection_made(transport)`
Called when PSU connects:
- Stores transport reference
- Configures socket options (SO_KEEPALIVE)
- Sets platform-specific keepalive parameters
- Invokes connection callback

##### `data_received(data)`
Called when data arrives:
- Passes to pymodbus for processing
- Handles framing and CRC validation

##### `connection_lost(exc)`
Called when connection drops:
- Cleans up resources
- Invokes disconnection callback

**Keepalive Configuration** (Linux):
```python
TCP_KEEPIDLE = 5      # Start probes after 5s idle
TCP_KEEPINTVL = 2     # Probe every 2 seconds
TCP_KEEPCNT = 10      # Give up after 10 probes
TCP_USER_TIMEOUT = 15 # Total timeout 15 seconds
```

### psu_state.py - State Persistence

**Classes**:

#### `PSUState`
Container for single PSU state:
```python
class PSUState:
    update_period: Optional[float]  # Polling interval
```

#### `PSUStates`
Collection manager for PSU states:
```python
class PSUStates:
    def get(self, identity: str) -> PSUState
    def set(self, identity: str, state: PSUState)
```

### mqtt_discovery.py - Home Assistant Discovery

**Function**: `publish_discovery_config()`

**Purpose**: Publishes Home Assistant MQTT Discovery configuration for automatic entity creation.

**Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| client | aiomqtt.Client | MQTT client |
| discovery_prefix | str | HA discovery topic prefix |
| base_topic | str | Bridge base topic |
| identity | str | PSU identity |
| friendly_name | str | Display name |
| model | int | PSU model number |
| serial_number | int | PSU serial number |
| firmware_version | int | Firmware version |

**Entities Created**:

| Entity Type | Name | Description |
|-------------|------|-------------|
| sensor | Model | PSU model number |
| sensor | Serial Number | PSU serial number |
| sensor | Firmware Version | Firmware version |
| sensor | Internal Temp | Internal temperature |
| sensor | External Temp | External probe temperature |
| sensor | Output Voltage | Measured output voltage |
| sensor | Output Current | Measured output current |
| sensor | Output Power | Calculated power |
| sensor | Input Voltage | Input voltage |
| sensor | Protection Status | Normal/OVP/OCP |
| sensor | Output Mode | CV/CC mode |
| sensor | Current Range | High/Low |
| sensor | Battery Mode | Battery mode status |
| sensor | Battery Voltage | Battery cutoff voltage |
| sensor | Battery Ah | Battery amp-hours |
| sensor | Battery Wh | Battery watt-hours |
| binary_sensor | Connection Status | Online/Offline |
| switch | Output Enable | Turn output on/off |
| number | Set Voltage | Voltage setpoint (0-60V) |
| number | Set Current | Current setpoint (0-max) |
| number | OVP | Over-voltage protection |
| number | OCP | Over-current protection |
| number | Update Period | Polling interval |
| button | Request State | Manual state query |

## Connection Lifecycle

### PSU Connection Sequence

```
1. PSU powers on with Wi-Fi configured
   └─ PSU initiates TCP connection to bridge:8080

2. Bridge accepts connection
   └─ AsyncModbusReverseTcpClient.connection_made()
   └─ psu_connected() callback
   └─ PSU queued in _pending_psus

3. _psu_task() processes queue
   └─ Reads MODEL register (0)
   └─ Reads SERIAL_HI/LO registers (1-2)
   └─ Generates identity: "{model}_{serial}"
   └─ Looks up friendly name from config
   └─ Creates Bridge instance
   └─ Publishes HA discovery config
   └─ Syncs clock (if enabled)
   └─ Queues initial state get

4. Bridge._psu_task_func() runs
   └─ Processes state queries
   └─ Publishes state to MQTT
   └─ Waits for next query or command
```

### PSU Disconnection Handling

```
1. TCP connection drops
   └─ AsyncModbusReverseTcpClient.connection_lost()
   └─ psu_disconnected() callback

2. Bridge cleanup
   └─ Cancels _psu_task
   └─ Removes from _psus dict

3. MQTT updates
   └─ Publishes updated PSU list
   └─ Connection status entity goes offline
```

## Error Handling

### Modbus Exceptions
```python
try:
    state = await self._psu.get_state()
except ModbusException as e:
    # Check if this is actually a cancellation
    if isinstance(e.__cause__, asyncio.CancelledError):
        raise asyncio.CancelledError()
    logger.error(f"Modbus error: {e}")
```

### MQTT Reconnection
```python
while True:
    try:
        async with client as mqtt:
            # Connected successfully
            await self._process_messages(mqtt)
    except MqttError:
        logger.warning("MQTT disconnected, reconnecting...")
        await asyncio.sleep(reconnect_delay)
```

### Queue Overflow
```python
try:
    self._queue.put_nowait(request)
except asyncio.QueueFull:
    logger.warning("Request queue full, dropping request")
```

## See Also

- [Architecture Overview](architecture-overview.md)
- [MQTT Interface](mqtt-interface.md)
- [Modbus Protocol](modbus-protocol.md)
- [Configuration Reference](configuration.md)
