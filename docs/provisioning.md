# Wi-Fi Provisioning Guide

This document describes how to configure the Wi-Fi settings on RuiDeng RD60xx power supplies using ESP-Touch provisioning.

## Overview

Newer RD60xx power supplies include Wi-Fi connectivity via an Ai Thinker ESP-12F module (based on ESP8266). The ESP-Touch protocol allows configuring Wi-Fi credentials without a direct connection to the device.

## How ESP-Touch Works

ESP-Touch uses a clever technique to transmit configuration data:

1. The ESP8266 enters promiscuous mode, listening to all Wi-Fi traffic
2. The provisioning device sends UDP packets with data encoded in packet lengths
3. The ESP8266 decodes the packet lengths to extract SSID, password, and endpoint IP
4. The PSU connects to the specified Wi-Fi network and endpoint

This allows provisioning without any physical connection to the device.

## Prerequisites

- RD60xx PSU with Wi-Fi module
- Computer connected to the same Wi-Fi network
- Python 3.x installed
- Bridge running and accessible on the network

## Provisioning Script

Location: `provisioning/provision.py`

### Usage

```bash
cd provisioning
python3 provision.py '<SSID>' '<PASSWORD>' '<ENDPOINT_IP>' [--adapter_ip <IP>]
```

### Arguments

| Argument | Description |
|----------|-------------|
| SSID | Wi-Fi network name |
| PASSWORD | Wi-Fi network password |
| ENDPOINT_IP | IP address of the bridge (where PSU should connect) |
| --adapter_ip | (Optional) IP of network adapter to use for broadcasting |

### Example

```bash
# Configure PSU to connect to "HomeWiFi" and connect to bridge at 192.168.1.10
python3 provision.py 'HomeWiFi' 'MyWiFiPassword123' '192.168.1.10'
```

## Provisioning Process

### Step 1: Prepare the Bridge

Ensure the bridge is running and accessible:

```bash
# Start bridge
cd ../bridge
python3 main.py

# Or with Docker
docker run -d -p 8080:8080 -v ./config.ini:/app/config/config.ini pgreenland/riden_psu_mqtt_bridge
```

Verify port 8080 is listening:
```bash
netstat -tlnp | grep 8080
```

### Step 2: Put PSU in Provisioning Mode

1. Power on the PSU
2. Navigate to system settings
3. Select Wi-Fi configuration
4. Enable provisioning/SmartConfig mode
5. The display should show "Waiting for connection" or similar

### Step 3: Run Provisioning Script

```bash
python3 provision.py 'YourSSID' 'YourPassword' '192.168.1.10'
```

### Step 4: First Phase (IP Address)

The script enters the first phase, broadcasting the endpoint IP address:

```
Starting phase 1: Broadcasting endpoint IP address
Press Enter when PSU shows "Connecting wifi"...
```

Wait until the PSU display changes to indicate it's connecting to Wi-Fi, then press Enter.

### Step 5: Second Phase (Password)

The script enters the second phase, broadcasting the Wi-Fi password:

```
Starting phase 2: Broadcasting Wi-Fi password
Press Enter when PSU shows "Connecting server"...
```

Wait until the PSU display shows it's connecting to the server, then press Enter.

### Step 6: Verify Connection

The PSU should connect to:
1. Your Wi-Fi network
2. The bridge on port 8080

Check the bridge logs:
```bash
docker logs rd60xx-bridge | tail -20
```

You should see:
```
INFO: PSU connected from 192.168.1.x
INFO: PSU identified as 60181_12345
```

## Troubleshooting

### "No response from PSU"

**Possible causes**:
- PSU not in provisioning mode
- PSU too far from Wi-Fi router
- Firewall blocking UDP port 7001

**Solutions**:
- Re-enter provisioning mode on PSU
- Move PSU closer to router
- Check firewall allows UDP broadcast

### "PSU connects to Wi-Fi but not bridge"

**Possible causes**:
- Wrong endpoint IP
- Bridge not running
- Firewall blocking port 8080

**Solutions**:
- Verify endpoint IP is correct
- Ensure bridge is running: `netstat -tlnp | grep 8080`
- Check firewall: `sudo iptables -L | grep 8080`

### "Connection drops after provisioning"

**Possible causes**:
- PSU firmware issue
- Network instability
- Incorrect password

**Solutions**:
- Re-run provisioning
- Check Wi-Fi signal strength
- Verify password is correct

### "Multiple network adapters"

If your computer has multiple network interfaces:

```bash
# List network interfaces
ip addr

# Use specific adapter
python3 provision.py 'SSID' 'Password' '192.168.1.10' --adapter_ip 192.168.1.5
```

## Technical Details

### Protocol Implementation

The provisioning script implements ESP-Touch protocol:

```python
class EspTouchCRC:
    """CRC-8/MAXIM implementation for packet checksums"""

class ESPTouchDataCode:
    """Encodes data with checksum and index for transmission"""
```

### Packet Structure

Data is encoded in UDP packet lengths:
- Packet length = data byte + prefix
- Multiple packets sent per byte for redundancy
- CRC checksum included for verification

### Broadcast Details

- Protocol: UDP
- Destination: 255.255.255.255:7001 (broadcast)
- Encoding: Packet length modulation

## Alternative Configuration Methods

### Manual Configuration via PSU Menu

If ESP-Touch doesn't work:

1. Navigate to PSU settings
2. Select Wi-Fi
3. Select "Manual" or "Station" mode
4. Enter SSID manually using keypad
5. Enter password
6. Enter endpoint IP and port

### Serial Configuration

Some PSUs support configuration via serial/USB:

1. Connect USB cable
2. Use terminal at 115200 baud
3. Send AT commands to configure Wi-Fi

## Security Notes

### Wi-Fi Password Transmission

- Password is transmitted over the air via packet lengths
- Not encrypted, but obfuscated
- Minimize provisioning time
- Don't provision in public spaces

### Network Recommendations

- Use WPA2/WPA3 encryption
- Consider IoT VLAN for PSU
- Limit PSU network access to bridge only

## Packet Decoder

For debugging, use the packet decoder utility:

```bash
cd support/decode
python3 decode.py captured_packets.json
```

This decodes ESP-Touch packets captured with Wireshark:
1. Capture on Wi-Fi interface
2. Filter: `udp.port == 7001`
3. Export as JSON
4. Run decoder

## See Also

- [Deployment Guide](deployment.md)
- [Configuration Reference](configuration.md)
- [Architecture Overview](architecture-overview.md)
