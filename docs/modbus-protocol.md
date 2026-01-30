# Modbus Protocol

This document describes the Modbus protocol implementation for RuiDeng RD60xx power supplies.

## Overview

The RD60xx power supplies communicate using Modbus RTU protocol over TCP. Unlike traditional Modbus TCP which uses a different framing format, the PSU uses the same UART-based RTU framing over the TCP connection.

## Reverse TCP Pattern

Standard Modbus devices act as servers, waiting for client connections. The RD60xx PSUs use a **reverse pattern** where:

- The PSU acts as a TCP **client**
- The bridge acts as a TCP **server** on port 8080
- The PSU initiates the connection to the bridge

This enables the PSU to work behind NAT/firewalls without port forwarding.

## Protocol Details

| Parameter | Value |
|-----------|-------|
| TCP Port | 8080 (configurable on PSU) |
| Modbus Address | 1 |
| Framing | RTU over TCP |
| Byte Order | Big Endian |
| Word Order | Big Endian |

## Register Map

### System Registers (0-7)

| Address | Name | R/W | Description | Scale |
|---------|------|-----|-------------|-------|
| 0 | MODEL | R | PSU model number (e.g., 60181 for RD6018) | 1 |
| 1 | SERIAL_HI | R | Serial number high word | 1 |
| 2 | SERIAL_LO | R | Serial number low word | 1 |
| 3 | FIRMWARE | R | Firmware version | 1 |
| 4 | TEMP_DEG_C_SIGN | R | Temperature sign (0=positive, 1=negative) | - |
| 5 | TEMP_DEG_C_VALUE | R | Temperature value in °C | 1 |
| 6 | TEMP_DEG_F_SIGN | R | Temperature sign for °F | - |
| 7 | TEMP_DEG_F_VALUE | R | Temperature value in °F | 1 |

### Output Control Registers (8-20)

| Address | Name | R/W | Description | Scale* |
|---------|------|-----|-------------|--------|
| 8 | OUTPUT_VOLTAGE_SET | R/W | Voltage setpoint | Model-specific |
| 9 | OUTPUT_CURRENT_SET | R/W | Current setpoint | Model-specific |
| 10 | OUTPUT_VOLTAGE_DISP | R | Measured output voltage | Model-specific |
| 11 | OUTPUT_CURRENT_DISP | R | Measured output current | Model-specific |
| 12 | OUTPUT_POWER_DISP_HI | R | Output power high word | - |
| 13 | OUTPUT_POWER_DISP_LO | R | Output power low word | Model-specific |
| 14 | INPUT_VOLTAGE | R | Input DC voltage | 100.0 |
| 16 | PROTECTION_STATUS | R | Protection state (see below) | - |
| 17 | OUTPUT_MODE | R | Output mode (see below) | - |
| 18 | OUTPUT_ENABLE | R/W | Output enable (0=off, 1=on) | - |
| 19 | PRESET | R/W | Active preset (0-9) | - |
| 20 | CURRENT_RANGE | R/W | Current range (0=low, 1=high) | - |

*Scale values vary by model - see Model-Specific Scaling section.

### Protection Status Values

| Value | Meaning |
|-------|---------|
| 0 | Normal operation |
| 1 | Over-Voltage Protection (OVP) triggered |
| 2 | Over-Current Protection (OCP) triggered |

### Output Mode Values

| Value | Meaning |
|-------|---------|
| 0 | Constant Voltage (CV) mode |
| 1 | Constant Current (CC) mode |

### Battery Registers (32-41)

| Address | Name | R/W | Description | Scale |
|---------|------|-----|-------------|-------|
| 32 | BATTERY_MODE | R/W | Battery mode enable (0=off, 1=on) | - |
| 33 | BATTERY_VOLTAGE | R/W | Battery cutoff voltage | Model-specific |
| 34 | EXT_TEMP_DEG_C_SIGN | R | External temp sign | - |
| 35 | EXT_TEMP_DEG_C_VALUE | R | External temp value °C | 1 |
| 36 | EXT_TEMP_DEG_F_SIGN | R | External temp sign °F | - |
| 37 | EXT_TEMP_DEG_F_VALUE | R | External temp value °F | 1 |
| 38 | BATT_AH_HI | R | Battery Ah high word | - |
| 39 | BATT_AH_LO | R | Battery Ah low word | 1000.0 |
| 40 | BATT_WH_HI | R | Battery Wh high word | - |
| 41 | BATT_WH_LO | R | Battery Wh low word | 1000.0 |

### Date/Time Registers (48-53)

| Address | Name | R/W | Description |
|---------|------|-----|-------------|
| 48 | YEAR | R/W | Year (2-digit) |
| 49 | MONTH | R/W | Month (1-12) |
| 50 | DAY | R/W | Day (1-31) |
| 51 | HOUR | R/W | Hour (0-23) |
| 52 | MINUTE | R/W | Minute (0-59) |
| 53 | SECOND | R/W | Second (0-59) |

### Calibration Registers (54-62)

| Address | Name | R/W | Description |
|---------|------|-----|-------------|
| 54 | OV_CAL_REG | R/W | Output voltage calibration |
| 55 | OC_CAL_REG | R/W | Output current calibration |
| 56 | OV_ZERO | R/W | Output voltage zero calibration |
| 57 | OC_ZERO | R/W | Output current zero calibration |
| 58 | BV_CAL_REG | R/W | Back voltage calibration |
| 59 | BC_CAL_REG | R/W | Back current calibration |
| 60 | BV_ZERO | R/W | Back voltage zero |
| 61 | BC_ZERO | R/W | Back current zero |
| 62 | IV_CAL_REG | R/W | Input voltage calibration |

### Settings Registers (66-72)

| Address | Name | R/W | Description |
|---------|------|-----|-------------|
| 66 | BOOT_POWER | R/W | Power-on output state |
| 67 | BUZZER | R/W | Buzzer enable |
| 68 | LOGO | R/W | Boot logo display |
| 69 | LANGUAGE | R/W | Display language |
| 70 | BACKLIGHT | R/W | Backlight level |

### Preset Registers (80-119)

Each preset (M0-M9) uses 4 consecutive registers:

| Offset | Name | Description |
|--------|------|-------------|
| +0 | VOLTAGE | Preset voltage setpoint |
| +1 | CURRENT | Preset current setpoint |
| +2 | OVP | Preset over-voltage protection |
| +3 | OCP | Preset over-current protection |

**Preset Base Addresses**:
| Preset | Base Address | Registers |
|--------|--------------|-----------|
| M0 | 80 | 80-83 |
| M1 | 84 | 84-87 |
| M2 | 88 | 88-91 |
| M3 | 92 | 92-95 |
| M4 | 96 | 96-99 |
| M5 | 100 | 100-103 |
| M6 | 104 | 104-107 |
| M7 | 108 | 108-111 |
| M8 | 112 | 112-115 |
| M9 | 116 | 116-119 |

## Model-Specific Scaling

Different PSU models use different scaling factors for voltage and current registers.

### Voltage Scaling

| Model | Scale Factor | Resolution |
|-------|--------------|------------|
| RD6006 (60062) | 100.0 | 0.01V |
| RD6006P (60065) | 1000.0 | 0.001V |
| RD6012 (60120) | 100.0 | 0.01V |
| RD6012P (60125) | 1000.0 | 0.001V |
| RD6018 (60180) | 100.0 | 0.01V |
| RD6018W (60181) | 100.0 | 0.01V |
| RD6024 (60241) | 100.0 | 0.01V |

### Current Scaling

| Model | Scale Factor | Max Current |
|-------|--------------|-------------|
| RD6006 | 1000.0 | 6.0A |
| RD6006P | 10000.0 | 6.0A |
| RD6012 | 100.0 | 12.0A |
| RD6012P | 10000.0 | 12.0A |
| RD6018 | 100.0 | 18.0A |
| RD6018W | 100.0 | 18.0A |
| RD6024 | 100.0 | 24.0A |

### Power Scaling

Power is calculated from two 16-bit registers (high and low words):

```python
power_raw = (power_hi << 16) | power_lo
power_watts = power_raw / power_scale
```

| Model | Power Scale |
|-------|-------------|
| RD6006 | 100.0 |
| RD6006P | 1000.0 |
| RD6012 | 100.0 |
| RD6012P | 1000.0 |
| RD6018 | 100.0 |
| RD6024 | 100.0 |

### Current Range Adjustment (RD6012P)

The RD6012P has two current ranges that affect the current scale:

| Range | Value | Current Scale | Max Current |
|-------|-------|---------------|-------------|
| Low | 0 | 10000.0 | 6.0A |
| High | 1 | 1000.0 | 12.0A |

**Important**: When switching current ranges on RD6012P, there may be an issue with OCP values. The workaround is to re-set the OCP value after changing ranges.

## Reading Data

### Reading Single Registers

Use Modbus function code 3 (Read Holding Registers):

```python
# Read model number
response = await client.read_holding_registers(
    address=0,  # MODEL register
    count=1,
    slave=1
)
model = response.registers[0]
```

### Reading Multiple Registers

Read consecutive registers in batches for efficiency:

```python
# Read main state (registers 0-20)
response = await client.read_holding_registers(
    address=0,
    count=21,
    slave=1
)
```

### Reading 32-bit Values

For serial number, power, battery Ah/Wh:

```python
# Read serial number (registers 1-2)
response = await client.read_holding_registers(
    address=1,
    count=2,
    slave=1
)
serial = (response.registers[0] << 16) | response.registers[1]

# Read power (registers 12-13)
response = await client.read_holding_registers(
    address=12,
    count=2,
    slave=1
)
power_raw = (response.registers[0] << 16) | response.registers[1]
power = power_raw / power_scale
```

### Temperature Handling

Temperature uses sign-magnitude encoding:

```python
# Read temperature
sign = response.registers[4]  # 0=positive, 1=negative
value = response.registers[5]

temp_c = value if sign == 0 else -value
```

## Writing Data

### Writing Single Registers

Use Modbus function code 6 (Write Single Register):

```python
# Set voltage to 12V (assuming scale=100)
voltage_raw = int(12.0 * 100)
await client.write_register(
    address=8,  # OUTPUT_VOLTAGE_SET
    value=voltage_raw,
    slave=1
)
```

### Writing Multiple Registers

Use Modbus function code 16 (Write Multiple Registers):

```python
# Set voltage and current together
v_raw = int(12.0 * v_scale)
i_raw = int(3.0 * i_scale)
await client.write_registers(
    address=8,
    values=[v_raw, i_raw],
    slave=1
)
```

### Setting Date/Time

```python
from datetime import datetime
now = datetime.now()

await client.write_registers(
    address=48,
    values=[
        now.year % 100,  # 2-digit year
        now.month,
        now.day,
        now.hour,
        now.minute,
        now.second
    ],
    slave=1
)
```

### Modifying Presets

Write to preset registers:

```python
# Modify M0 preset
# Address: 80 (M0_V), 81 (M0_C), 82 (M0_OVP), 83 (M0_OCP)
await client.write_registers(
    address=80,
    values=[
        int(12.0 * v_scale),   # Voltage
        int(3.0 * i_scale),    # Current
        int(13.0 * v_scale),   # OVP
        int(3.5 * i_scale)     # OCP
    ],
    slave=1
)
```

## Connection Management

### TCP Keepalive

To prevent connection drops through firewalls/NAT, configure TCP keepalive:

```python
import socket

sock.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)

# Linux-specific options
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPIDLE, 5)
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPINTVL, 2)
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPCNT, 10)
```

### Transaction Timeout

Use a reasonable timeout for Modbus transactions:

```python
client = AsyncModbusReverseTcpClient(
    framer=ModbusRtuFramer,
    timeout=1.0  # 1 second timeout
)
```

### Handling Disconnections

When connection drops:
1. Cancel ongoing transactions
2. Clean up client resources
3. Wait for PSU to reconnect
4. Re-initialize state

## Error Handling

### Common Errors

| Error | Cause | Resolution |
|-------|-------|------------|
| Timeout | PSU not responding | Check connection, retry |
| CRC Error | Data corruption | Retry transaction |
| IllegalAddress | Invalid register | Check register address |
| IllegalValue | Value out of range | Validate before writing |

### Retry Strategy

```python
MAX_RETRIES = 3
RETRY_DELAY = 0.5

for attempt in range(MAX_RETRIES):
    try:
        response = await client.read_holding_registers(...)
        break
    except ModbusException:
        if attempt < MAX_RETRIES - 1:
            await asyncio.sleep(RETRY_DELAY)
        else:
            raise
```

## Implementation Notes

### Preset Caching

To reduce Modbus traffic, cache preset values:

```python
class RD60xx:
    def __init__(self):
        self._preset_cache = None
        self._preset_cache_time = 0
        self._preset_cache_ttl = 5.0  # 5 seconds

    async def _read_presets(self):
        now = time.time()
        if self._preset_cache and (now - self._preset_cache_time) < self._preset_cache_ttl:
            return self._preset_cache

        # Read presets from registers 80-119
        response = await self._read_holding_registers(80, 40)
        self._preset_cache = self._parse_presets(response.registers)
        self._preset_cache_time = now
        return self._preset_cache
```

### State Query Delay

After writing state, wait before querying to allow PSU to update:

```python
async def set_and_read_state(self, new_state):
    await self.set_state(new_state)
    await asyncio.sleep(0.5)  # Wait for PSU to process
    return await self.get_state()
```

## See Also

- [Bridge Component](bridge-component.md)
- [Architecture Overview](architecture-overview.md)
- [support/registers.md](../support/registers.md) - Original register reference
