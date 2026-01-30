# RidenRD60xxMQTT Documentation

Welcome to the RidenRD60xxMQTT documentation. This documentation provides comprehensive information about the architecture, implementation, and usage of the project.

## Overview

RidenRD60xxMQTT is a Python application suite that enables remote control and monitoring of RuiDeng Riden RD60xx family of bench-top power supplies via MQTT. It consists of:

- **Bridge**: TCP server that accepts PSU connections and bridges them to MQTT
- **GUI**: Desktop application for controlling PSUs via MQTT
- **Provisioning**: Wi-Fi configuration tools for PSUs

## Documentation Index

### Getting Started

| Document | Description |
|----------|-------------|
| [Architecture Overview](architecture-overview.md) | High-level system architecture and design patterns |
| [Deployment Guide](deployment.md) | Installation and deployment instructions |
| [Configuration Reference](configuration.md) | All configuration options explained |

### Component Documentation

| Document | Description |
|----------|-------------|
| [Bridge Component](bridge-component.md) | Detailed bridge implementation documentation |
| [GUI Component](gui-component.md) | Desktop GUI implementation documentation |
| [Provisioning Guide](provisioning.md) | Wi-Fi provisioning instructions |

### Protocol Documentation

| Document | Description |
|----------|-------------|
| [MQTT Interface](mqtt-interface.md) | MQTT topics and message formats |
| [Modbus Protocol](modbus-protocol.md) | Modbus registers and communication protocol |

## Quick Links

### For Users

- [How to deploy the bridge](deployment.md#bridge-deployment)
- [How to configure the applications](configuration.md)
- [How to provision PSU Wi-Fi](provisioning.md)
- [MQTT message format](mqtt-interface.md#topics-reference)

### For Developers

- [System architecture](architecture-overview.md)
- [Bridge internals](bridge-component.md)
- [GUI internals](gui-component.md)
- [Modbus register map](modbus-protocol.md#register-map)

### For Home Assistant Users

- [MQTT Discovery entities](mqtt-interface.md#home-assistant-mqtt-discovery)
- [Manual entity configuration](deployment.md#manual-entity-configuration)

## Project Structure

```
RidenRD60xxMQTT/
├── bridge/                    # MQTT bridge application
│   ├── main.py               # Entry point
│   ├── rd60xx_to_mqtt.py     # Main orchestrator
│   ├── bridge.py             # Per-PSU handler
│   ├── rd60xx.py             # Modbus client
│   ├── async_modbus_reverse_tcp_client.py
│   ├── psu_state.py          # State persistence
│   ├── mqtt_discovery.py     # Home Assistant discovery
│   ├── Dockerfile
│   └── requirements.txt
├── gui/                       # Desktop GUI application
│   ├── main.py               # Entry point
│   ├── model_control.py      # MQTT controller
│   ├── view.py               # PySimpleGUI interface
│   └── requirements.txt
├── provisioning/              # Wi-Fi provisioning
│   └── provision.py
├── support/                   # Utilities and references
│   ├── registers.md          # Register documentation
│   └── decode/               # Packet decoder
└── docs/                      # This documentation
```

## Key Concepts

### Reverse TCP Connection

Unlike traditional Modbus where devices act as servers, RD60xx PSUs act as TCP clients:

```
PSU (Client) ──────TCP:8080──────► Bridge (Server)
```

This allows PSUs to work behind NAT/firewalls without port forwarding.

### Modbus RTU over TCP

The PSU uses Modbus RTU framing over TCP (not standard Modbus TCP):

```
[Address][Function][Data][CRC16] over TCP socket
```

### State Flow

```
PSU ◄──Modbus──► Bridge ◄──MQTT──► GUI/Home Assistant
```

## Supported Models

| Model | Max Voltage | Max Current | Notes |
|-------|-------------|-------------|-------|
| RD6006 | 60V | 6A | Standard model |
| RD6006P | 60V | 6A | High precision |
| RD6012 | 60V | 12A | Standard model |
| RD6012P | 60V | 12A | High precision, dual range |
| RD6018 | 60V | 18A | Standard model |
| RD6018W | 60V | 18A | With Wi-Fi |
| RD6024 | 60V | 24A | High current |

## Requirements

### Bridge

- Python 3.9+
- Network access to MQTT broker
- Port 8080 accessible from PSU network

### GUI

- Python 3.9+
- Tkinter (usually included with Python)
- Network access to MQTT broker

### PSU

- Wi-Fi module (built-in or add-on)
- Firmware supporting Modbus over TCP

## Contributing

See the main [README](../README.md) in the project root for contribution guidelines.

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](../LICENCE) for details.
