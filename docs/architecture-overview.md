# Architecture Overview

This document provides a comprehensive overview of the RidenRD60xxMQTT project architecture.

## Project Purpose

RidenRD60xxMQTT is a Python application suite that enables remote control and monitoring of RuiDeng Riden RD60xx family of bench-top power supplies via MQTT. The project leverages the Wi-Fi adapter built into newer Riden units to communicate over the network.

## Key Innovation: Reverse TCP Pattern

The RD60xx power supplies use a novel communication pattern where the PSU acts as a **TCP client** (connecting to a server) rather than the traditional Modbus TCP pattern where the device acts as a server. The Wi-Fi adapter uses UART framing instead of standard TCP framing for Modbus communication.

This reverse pattern offers several advantages:
- PSU can initiate connections through firewalls and NAT
- No need to configure port forwarding on the network
- Bridge can be deployed in the cloud or on any accessible server

## Project Components

The project is organized into four main directories:

```
RidenRD60xxMQTT/
├── bridge/          # Core MQTT bridge application
├── gui/             # Desktop GUI application
├── provisioning/    # Wi-Fi provisioning scripts
└── support/         # Utility scripts and documentation
```

### Bridge Application

The bridge is the core component that:
- Accepts incoming TCP connections from PSUs on port 8080
- Communicates with PSUs using Modbus RTU over TCP
- Publishes PSU state to MQTT topics
- Receives commands from MQTT and sends them to PSUs
- Supports Home Assistant MQTT Discovery

### GUI Application

A PySimpleGUI-based desktop application that:
- Connects to the MQTT broker
- Displays available PSUs
- Shows real-time PSU status
- Allows control of PSU parameters (voltage, current, etc.)

### Provisioning Tools

Scripts for configuring PSU Wi-Fi connectivity using ESP-Touch protocol.

### Support Utilities

Documentation of Modbus registers and debugging tools.

## High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Network                                      │
│                                                                       │
│  ┌───────────┐     TCP:8080      ┌─────────────────────────────────┐ │
│  │   PSU 1   │─────────────────→ │                                 │ │
│  │ (RD6006)  │  Modbus RTU/TCP   │                                 │ │
│  └───────────┘                   │                                 │ │
│                                  │     MQTT Bridge                 │ │
│  ┌───────────┐     TCP:8080      │   (rd60xx_to_mqtt.py)           │ │
│  │   PSU 2   │─────────────────→ │                                 │ │
│  │ (RD6012P) │  Modbus RTU/TCP   │                                 │ │
│  └───────────┘                   └──────────────┬──────────────────┘ │
│                                                  │                   │
│                                                  │ MQTT              │
│                                                  ▼                   │
│                                  ┌─────────────────────────────────┐ │
│                                  │         MQTT Broker             │ │
│                                  │      (Mosquitto, etc.)          │ │
│                                  └──────────────┬──────────────────┘ │
│                                                  │                   │
│                          ┌───────────────────────┼───────────────┐   │
│                          │                       │               │   │
│                          ▼                       ▼               ▼   │
│               ┌─────────────────┐    ┌─────────────────┐  ┌─────────┐│
│               │   Desktop GUI   │    │  Home Assistant │  │ Other   ││
│               │   (gui/main.py) │    │    Discovery    │  │ Clients ││
│               └─────────────────┘    └─────────────────┘  └─────────┘│
└─────────────────────────────────────────────────────────────────────┘
```

## Data Flow

### PSU to User (Read Flow)

1. PSU connects to bridge on TCP port 8080 (reverse connection)
2. Bridge identifies PSU by reading model and serial number via Modbus
3. Bridge periodically queries PSU state (if update period configured)
4. Bridge transforms register values to JSON format
5. Bridge publishes state to MQTT topic: `{base_topic}/psu/{identity}/state`
6. GUI/Home Assistant subscribes and displays the data

### User to PSU (Write Flow)

1. User modifies a parameter in GUI or Home Assistant
2. GUI publishes command to MQTT topic: `{base_topic}/psu/{identity}/state/set`
3. Bridge receives the MQTT message
4. Bridge parses JSON and converts to Modbus register values
5. Bridge writes registers to PSU via Modbus
6. PSU applies the changes
7. Bridge queries updated state and publishes confirmation

## Technology Stack

| Component | Technology |
|-----------|------------|
| Bridge | Python 3.x, asyncio, pymodbus, aiomqtt |
| GUI | Python 3.x, PySimpleGUI (FreeSimpleGUI), aiomqtt |
| Provisioning | Python 3.x, ESP-Touch protocol |
| Communication | Modbus RTU over TCP, MQTT |
| Deployment | Docker, Alpine Linux |

## Threading and Concurrency Model

### Bridge (Pure Asyncio)

The bridge uses a single-threaded asyncio event loop with multiple concurrent tasks:

```
Main Thread:
  └─ asyncio.run(mqtt_bridge.run())
     ├─ Task: _mqtt_inbound()      # MQTT connection and message handling
     ├─ Task: _psu_task()          # PSU onboarding
     └─ Task: Bridge._psu_task_func()  # One per connected PSU
```

### GUI (Hybrid Threading)

The GUI uses two threads to handle both the blocking GUI event loop and async MQTT:

```
Main Thread:
  └─ view.run()                    # Blocking PySimpleGUI event loop

Background Thread (daemon):
  └─ asyncio.run_forever()
     ├─ Task: _mqtt_inbound()      # MQTT connection
     └─ Task: _mqtt_outbound()     # Availability probing
```

Thread safety is maintained using `loop.call_soon_threadsafe()` for cross-thread operations.

## Design Patterns

### 1. Reverse Client/Server Pattern

Traditional IoT devices act as servers, but RD60xx PSUs act as clients. The bridge acts as a TCP server waiting for PSU connections.

### 2. Model-View-Controller (GUI)

- **Model**: `RidenPSUModelControl` - MQTT communication logic
- **View**: `RidenPSUView` - UI rendering and event handling
- **Controller**: Combined with Model in `RidenPSUModelControl`

### 3. State Transformation Pattern

State is transformed between three representations:
- **Register Level**: Raw Modbus register values with model-specific scaling
- **Python Objects**: `RD60xxStateGet` and `RD60xxStateSet` dataclasses
- **MQTT Level**: JSON with human-readable values and units

### 4. Async/Await Pattern

All I/O operations use asyncio for non-blocking execution, allowing efficient handling of multiple PSUs and MQTT communication concurrently.

### 5. Configuration as Code

INI-format configuration files allow operators to customize behavior without code changes. Sensible defaults are provided for all options.

## Error Handling and Resilience

### MQTT Connection Loss
- Automatic reconnection with configurable delay
- Last Will and Testament (LWT) publishes "offline" status on disconnect

### PSU Disconnection
- Immediate task cancellation
- PSU list updates published
- Reconnection handled automatically when PSU reconnects

### Modbus Communication Errors
- Exception handling with proper task cancellation detection
- Graceful degradation on communication failures

## Performance Optimizations

### Preset Caching
Preset values (M1-M9) are cached and only refreshed every 5 seconds to reduce Modbus traffic.

### Rate Limiting
Optional minimum delay between state changes prevents overwhelming the PSU.

### IP Identity Caching
Optional caching of IP-to-identity mapping reduces initial query time on reconnections.

### TCP Keepalive
OS-level TCP keepalive configured to detect and handle dead connections:
- Linux: 5s idle, 2s probe interval, 10 probes
- macOS: 5s keepalive interval
- Windows: 5s idle, 2s probe interval

## See Also

- [Bridge Component](bridge-component.md) - Detailed bridge documentation
- [GUI Component](gui-component.md) - Detailed GUI documentation
- [MQTT Interface](mqtt-interface.md) - MQTT topics and message formats
- [Modbus Protocol](modbus-protocol.md) - Register map and protocol details
- [Configuration Reference](configuration.md) - Configuration file options
- [Deployment Guide](deployment.md) - Docker and deployment instructions
