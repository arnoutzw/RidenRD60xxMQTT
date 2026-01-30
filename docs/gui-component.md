# GUI Component

The GUI application provides a desktop interface for controlling and monitoring RuiDeng RD60xx power supplies through MQTT.

## Overview

The GUI application:
- Connects to an MQTT broker to communicate with the bridge
- Displays a list of available power supplies
- Shows real-time PSU status (voltage, current, power, etc.)
- Allows control of PSU parameters
- Provides a visual interface mimicking the PSU display

## Technology Stack

- **FreeSimpleGUI**: Cross-platform GUI framework (PySimpleGUI fork)
- **aiomqtt**: Async MQTT client
- **platformdirs**: Cross-platform configuration directories
- **asyncio**: Asynchronous I/O with threading integration

## File Structure

```
gui/
├── main.py              # Entry point and configuration
├── model_control.py     # MQTT controller (Model)
├── model_control_intfc.py # Model interface definition
├── view.py              # PySimpleGUI interface (View)
├── view_intfc.py        # View interface definition
├── requirements.txt     # Python dependencies
└── README.md            # Component documentation
```

## Architecture

The GUI follows a Model-View-Controller (MVC) pattern with the controller merged into the model:

```
┌─────────────────────────────────────────────────────────────┐
│                        GUI Application                       │
│                                                             │
│  ┌─────────────────────┐    ┌─────────────────────────────┐ │
│  │   RidenPSUView      │    │  RidenPSUModelControl       │ │
│  │   (view.py)         │◄───│  (model_control.py)         │ │
│  │                     │    │                             │ │
│  │  - PySimpleGUI      │    │  - MQTT Connection          │ │
│  │  - User Events      │───►│  - State Management         │ │
│  │  - Display Updates  │    │  - Command Publishing       │ │
│  └─────────────────────┘    └──────────────┬──────────────┘ │
│                                            │                 │
│                                            │ MQTT            │
│                                            ▼                 │
│                              ┌─────────────────────────────┐ │
│                              │        MQTT Broker          │ │
│                              └─────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Module Details

### main.py - Entry Point

**Purpose**: Application initialization, configuration, and thread management.

**Key Functions**:

#### `main()`
Entry point that:
1. Creates config directory using platformdirs
2. Copies default config if first run
3. Parses configuration
4. Initializes logging
5. Sets up asyncio event loop in background thread
6. Creates Model and View instances
7. Links Model and View
8. Runs the application

**Threading Setup**:

```python
# Create event loop for async operations
loop = asyncio.new_event_loop()

# Start background thread for async MQTT
def run_loop():
    asyncio.set_event_loop(loop)
    loop.run_forever()

thread = threading.Thread(target=run_loop, daemon=True)
thread.start()

# Create model with loop reference
model = RidenPSUModelControl(mqtt_client, ..., loop=loop)

# Create view with model reference
view = RidenPSUView(model)

# Link model to view
model.set_view(view)

# Run (blocks on GUI event loop)
model.run()
view.run()
```

**Windows-Specific Handling**:
```python
if sys.platform == 'win32':
    asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
```

### model_control.py - MQTT Controller

**Class**: `RidenPSUModelControl`

**Purpose**: Manages MQTT communication and state synchronization.

**Constructor Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| mqtt_client | aiomqtt.Client | MQTT client instance |
| mqtt_base_topic | str | Base topic for messages |
| mqtt_reconnect_delay_secs | float | Reconnection delay |
| mqtt_probe_delay_secs | float | Probe interval |
| loop | asyncio.AbstractEventLoop | Async event loop |

**Key Methods**:

#### Control Methods (called by View)

##### `set_psu(identity: str)`
Selects which PSU to monitor:
- Unsubscribes from previous PSU state topic
- Subscribes to new PSU state topic
- Requests initial state

##### `set_update(enabled: bool, period: float = None)`
Enables/disables automatic updates:
- Publishes update period to PSU
- Period of 0 disables automatic updates

##### `set_voltage(value: float)`
Sets output voltage setpoint:
```python
await self._publish_state_set({"output_voltage_set": value})
```

##### `set_current(value: float)`
Sets output current setpoint:
```python
await self._publish_state_set({"output_current_set": value})
```

##### `set_ovp(value: float)`
Sets over-voltage protection threshold:
```python
await self._publish_state_set({"m0_ovp": value})
```

##### `set_ocp(value: float)`
Sets over-current protection threshold:
```python
await self._publish_state_set({"m0_ocp": value})
```

##### `set_preset(index: int)`
Loads a preset (M1-M9):
```python
await self._publish_state_set({"preset": index})
```

##### `toggle_output_enable()`
Toggles output on/off:
```python
current = self._last_state.get("output_enable", False)
await self._publish_state_set({"output_enable": not current})
```

#### Internal Methods

##### `async _mqtt_inbound()`
MQTT connection and message handling loop:
```python
while True:
    try:
        async with self._mqtt_client as mqtt:
            # Subscribe to PSU list
            await mqtt.subscribe(f"{self._base_topic}/psu/list")

            # Request PSU list
            await mqtt.publish(f"{self._base_topic}/psu/list/get", "")

            # Process messages
            async for message in mqtt.messages:
                await self._handle_message(message)
    except MqttError:
        await asyncio.sleep(self._reconnect_delay)
```

##### `async _mqtt_outbound()`
Periodic availability probing:
```python
while True:
    if self._selected_psu:
        # Send probe to check PSU availability
        await self._probe_psu()
    await asyncio.sleep(self._probe_delay)
```

##### `async _subscribe_to_psu(identity: str)`
Subscribes to a PSU's state topic:
```python
await mqtt.subscribe(f"{self._base_topic}/psu/{identity}/state")
await mqtt.publish(f"{self._base_topic}/psu/{identity}/state/get", "")
```

##### `async _on_state_message(identity: str, payload: dict)`
Updates view when state arrives:
```python
self._last_state = payload

# Update all view fields
self._view.set_output_voltage_set(payload.get("output_voltage_set", 0))
self._view.set_output_current_set(payload.get("output_current_set", 0))
self._view.set_output_voltage_disp(payload.get("output_voltage_disp", 0))
# ... etc for all fields
```

##### `async _publish_state_set(params: dict)`
Publishes state change command:
```python
topic = f"{self._base_topic}/psu/{self._selected_psu}/state/set"
payload = json.dumps(params)
await self._mqtt.publish(topic, payload)
```

**Thread Safety**:
All public methods use `call_soon_threadsafe()`:
```python
def set_voltage(self, value: float):
    self._loop.call_soon_threadsafe(
        lambda: asyncio.ensure_future(
            self._set_voltage_async(value),
            loop=self._loop
        )
    )
```

**Unique Client IDs**:
```python
# Append timestamp for unique ID
client_id = f"{base_client_id}_{int(time.time())}"
```

### model_control_intfc.py - Model Interface

**Class**: `RidenPSUModelControlIntfc` (Abstract)

**Purpose**: Defines the contract between View and Model.

**Abstract Methods**:
```python
class RidenPSUModelControlIntfc(ABC):
    @abstractmethod
    def set_psu(self, identity: str) -> None:
        """Select PSU to control"""
        pass

    @abstractmethod
    def set_update(self, enabled: bool, period: float = None) -> None:
        """Enable/disable automatic updates"""
        pass

    @abstractmethod
    def set_voltage(self, value: float) -> None:
        """Set output voltage"""
        pass

    @abstractmethod
    def set_current(self, value: float) -> None:
        """Set output current"""
        pass

    @abstractmethod
    def set_ovp(self, value: float) -> None:
        """Set over-voltage protection"""
        pass

    @abstractmethod
    def set_ocp(self, value: float) -> None:
        """Set over-current protection"""
        pass

    @abstractmethod
    def set_preset(self, index: int) -> None:
        """Load preset M1-M9"""
        pass

    @abstractmethod
    def toggle_output_enable(self) -> None:
        """Toggle output on/off"""
        pass
```

### view.py - User Interface

**Class**: `RidenPSUView`

**Purpose**: Implements the graphical user interface.

**Constructor Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| model | RidenPSUModelControlIntfc | Model/Controller instance |

**Window Layout**:

```
┌─────────────────────────────────────────────────────────────┐
│  PSU Selection: [Dropdown ▼]        Status: ● Connected     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│     OUTPUT VOLTAGE          OUTPUT CURRENT                  │
│     ┌──────────────┐        ┌──────────────┐               │
│     │    12.00 V   │        │    1.500 A   │               │
│     └──────────────┘        └──────────────┘               │
│                                                             │
│     Set: [  12.00  ] V      Set: [  1.500  ] A             │
│                                                             │
│     OUTPUT POWER            INPUT VOLTAGE                   │
│     ┌──────────────┐        ┌──────────────┐               │
│     │   18.00 W    │        │    24.5 V    │               │
│     └──────────────┘        └──────────────┘               │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  OVP: [  62.0  ] V    OCP: [ 6.200  ] A                    │
│                                                             │
│  Preset: [M1 ▼]        Mode: [CV]  Protection: [OK]        │
│                                                             │
│  [    OUTPUT ON    ]   ☐ Auto Update  Period: [1.0] s      │
├─────────────────────────────────────────────────────────────┤
│  Temp: 32°C    Ext: --    Batt: 0.00 Ah / 0.00 Wh         │
└─────────────────────────────────────────────────────────────┘
```

**Key Methods**:

#### Display Setters

```python
def set_psu_list(self, psus: List[RidenPSUListEntry]):
    """Update PSU dropdown list"""

def set_connected(self, connected: bool):
    """Update connection status indicator"""

def set_output_voltage_set(self, value: float):
    """Update voltage setpoint display"""

def set_output_current_set(self, value: float):
    """Update current setpoint display"""

def set_output_voltage_disp(self, value: float):
    """Update measured voltage display"""

def set_output_current_disp(self, value: float):
    """Update measured current display"""

def set_output_power_disp(self, value: float):
    """Update power display"""

def set_input_voltage(self, value: float):
    """Update input voltage display"""

def set_protection_status(self, status: str):
    """Update protection status (normal/ovp/ocp)"""

def set_output_mode(self, mode: str):
    """Update output mode (cv/cc)"""

def set_output_enable(self, enabled: bool):
    """Update output enable button state"""

def set_preset(self, preset: int):
    """Update preset dropdown selection"""

def set_current_range(self, range: str):
    """Update current range indicator"""

def set_temp(self, temp_c: float):
    """Update internal temperature display"""

def set_ext_temp(self, temp_c: float):
    """Update external temperature display"""

def set_battery_ah(self, ah: float):
    """Update battery Ah display"""

def set_battery_wh(self, wh: float):
    """Update battery Wh display"""

def set_update_period(self, period: float):
    """Update auto-update period display"""
```

#### Event Handling

```python
def run(self):
    """Main GUI event loop"""
    while True:
        event, values = self._window.read(timeout=100)

        if event == sg.WIN_CLOSED:
            break
        elif event == '-PSU-':
            self._on_psu_selected(values['-PSU-'])
        elif event == '-SET-VOLTAGE-':
            self._on_set_voltage(values['-VOLTAGE-'])
        elif event == '-SET-CURRENT-':
            self._on_set_current(values['-CURRENT-'])
        elif event == '-SET-OVP-':
            self._on_set_ovp(values['-OVP-'])
        elif event == '-SET-OCP-':
            self._on_set_ocp(values['-OCP-'])
        elif event == '-PRESET-':
            self._on_preset_selected(values['-PRESET-'])
        elif event == '-OUTPUT-':
            self._on_output_toggle()
        elif event == '-AUTO-UPDATE-':
            self._on_auto_update_changed(values)
```

#### Event Handlers

```python
def _on_psu_selected(self, identity: str):
    """Handle PSU selection change"""
    self._model.set_psu(identity)

def _on_set_voltage(self, value_str: str):
    """Handle voltage set button"""
    try:
        value = float(value_str)
        self._model.set_voltage(value)
    except ValueError:
        self._show_error("Invalid voltage value")

def _on_output_toggle(self):
    """Handle output enable button"""
    self._model.toggle_output_enable()
```

### view_intfc.py - View Interface

**Classes**:

#### `RidenPSUListEntry`
Data structure for PSU list items:
```python
@dataclass
class RidenPSUListEntry:
    identity: str      # PSU identity (model_serial)
    friendly_name: str # Display name
    connected: bool    # Connection status
```

#### `RidenPSUViewIntfc` (Abstract)
Defines the contract for view implementation:

```python
class RidenPSUViewIntfc(ABC):
    @abstractmethod
    def set_psu_list(self, psus: List[RidenPSUListEntry]) -> None:
        pass

    @abstractmethod
    def set_connected(self, connected: bool) -> None:
        pass

    # ... 20+ more abstract methods for all display fields
```

## Threading Model

The GUI uses a hybrid threading model to combine blocking GUI operations with async MQTT:

```
┌──────────────────────────────────────────────────────────────┐
│                     GUI Application                          │
│                                                              │
│  Main Thread                     Background Thread (daemon)  │
│  ┌────────────────────┐         ┌────────────────────────┐  │
│  │  PySimpleGUI       │         │  asyncio event loop    │  │
│  │  Event Loop        │         │                        │  │
│  │                    │         │  ┌──────────────────┐  │  │
│  │  window.read()     │         │  │ _mqtt_inbound()  │  │  │
│  │      │             │         │  │ - Connection     │  │  │
│  │      ▼             │         │  │ - Subscription   │  │  │
│  │  Event dispatch    │         │  │ - Messages       │  │  │
│  │      │             │         │  └──────────────────┘  │  │
│  │      ▼             │         │                        │  │
│  │  model.set_xxx() ──┼────────►│  ┌──────────────────┐  │  │
│  │                    │  thread │  │ _mqtt_outbound() │  │  │
│  │  view.set_xxx() ◄──┼─────────┼──│ - Probing        │  │  │
│  │      │             │  safe   │  └──────────────────┘  │  │
│  │      ▼             │         │                        │  │
│  │  Window update     │         │  loop.run_forever()    │  │
│  └────────────────────┘         └────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

**Thread Safety Mechanism**:

```python
# Model method called from GUI thread
def set_voltage(self, value: float):
    # Schedule async operation on background loop
    self._loop.call_soon_threadsafe(
        lambda: asyncio.ensure_future(
            self._set_voltage_async(value),
            loop=self._loop
        )
    )

# Async operation runs in background thread
async def _set_voltage_async(self, value: float):
    payload = json.dumps({"output_voltage_set": value})
    await self._mqtt.publish(topic, payload)
```

## Configuration

The GUI uses the same configuration format as the bridge:

```ini
[MQTT]
hostname = localhost
port = 1883
client_id = rd60xx_gui
username = user
password = pass

[GENERAL]
log_level = info
mqtt_base_topic = riden_psu
mqtt_reconnect_delay_secs = 5
update_period = 0.25
mqtt_probe_delay_secs = 1

[PSUS]
60181_2317 = Desk 18A
60062_23024 = Desk 6A
```

**GUI-Specific Options**:
| Option | Description | Default |
|--------|-------------|---------|
| update_period | GUI state refresh interval | 0.25s |
| mqtt_probe_delay_secs | PSU availability probe interval | 1s |

## Packaging with PyInstaller

Create a standalone executable:

```bash
# Install dependencies
pip install pyinstaller pillow

# Build single-file executable
pyinstaller --onefile --windowed --icon ruideng.png main.py

# Output: dist/main (or dist/main.exe on Windows)
```

## Error Handling

### MQTT Connection Loss
- Automatic reconnection with delay
- UI shows disconnected status
- Continues running without crash

### Invalid User Input
- Validation before sending commands
- Error messages shown to user
- Values not sent if invalid

### PSU Unavailable
- Availability probing detects offline PSUs
- UI indicates connection status
- Commands queued until reconnection (by MQTT broker)

## See Also

- [Architecture Overview](architecture-overview.md)
- [MQTT Interface](mqtt-interface.md)
- [Configuration Reference](configuration.md)
