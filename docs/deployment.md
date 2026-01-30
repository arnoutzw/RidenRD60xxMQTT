# Deployment Guide

This document provides instructions for deploying the RidenRD60xxMQTT bridge and GUI applications.

## Bridge Deployment

The bridge can be deployed using Docker (recommended) or directly with Python.

### Docker Deployment (Recommended)

#### Using Pre-built Image

```bash
# Pull the image from Docker Hub
docker pull pgreenland/riden_psu_mqtt_bridge

# Create configuration file
cp config_example.ini config.ini
# Edit config.ini with your settings

# Run the container
docker run -d \
  --name rd60xx-bridge \
  --restart unless-stopped \
  -p 8080:8080 \
  -v $(pwd)/config.ini:/app/config/config.ini:ro \
  pgreenland/riden_psu_mqtt_bridge
```

#### Building Your Own Image

```bash
# Clone the repository
git clone https://github.com/pgreenland/RidenRD60xxMQTT.git
cd RidenRD60xxMQTT/bridge

# Build the image
docker build -t riden_psu_mqtt_bridge .

# Run with your configuration
docker run -d \
  --name rd60xx-bridge \
  --restart unless-stopped \
  -p 8080:8080 \
  -v $(pwd)/config.ini:/app/config/config.ini:ro \
  riden_psu_mqtt_bridge
```

#### Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  rd60xx-bridge:
    image: pgreenland/riden_psu_mqtt_bridge
    container_name: rd60xx-bridge
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./config.ini:/app/config/config.ini:ro
      - ./logs:/var/log
    environment:
      - TZ=America/New_York
```

Run with:
```bash
docker-compose up -d
```

#### Dockerfile Details

```dockerfile
FROM python:3.14-alpine

# Create application directory
WORKDIR /app

# Copy source files
COPY *.py ./
COPY requirements.txt ./
COPY config_example.ini ./

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Create config directory
RUN mkdir -p config

# Expose TCP port for PSU connections
EXPOSE 8080

# Run the bridge
CMD ["python3", "main.py"]
```

### Native Python Deployment

#### Requirements

- Python 3.9 or higher
- Network access to MQTT broker
- Port 8080 accessible from PSU network

#### Installation

```bash
# Clone repository
git clone https://github.com/pgreenland/RidenRD60xxMQTT.git
cd RidenRD60xxMQTT/bridge

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

#### Configuration

```bash
# Create config directory
mkdir -p config

# Copy and edit configuration
cp config_example.ini config/config.ini
nano config/config.ini
```

#### Running

```bash
# Activate virtual environment
source venv/bin/activate

# Run the bridge
python3 main.py
```

#### Running as a Systemd Service

Create `/etc/systemd/system/rd60xx-bridge.service`:

```ini
[Unit]
Description=RidenRD60xx MQTT Bridge
After=network.target mosquitto.service

[Service]
Type=simple
User=rd60xx
Group=rd60xx
WorkingDirectory=/opt/rd60xx-bridge
ExecStart=/opt/rd60xx-bridge/venv/bin/python3 main.py
Restart=always
RestartSec=10

# Logging
StandardOutput=append:/var/log/rd60xx-bridge.log
StandardError=append:/var/log/rd60xx-bridge.log

# Security
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable rd60xx-bridge
sudo systemctl start rd60xx-bridge
```

Check status:
```bash
sudo systemctl status rd60xx-bridge
sudo journalctl -u rd60xx-bridge -f
```

## GUI Deployment

### Windows

#### From Source

```bash
# Clone repository
git clone https://github.com/pgreenland/RidenRD60xxMQTT.git
cd RidenRD60xxMQTT/gui

# Create virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run
python main.py
```

#### Building Executable

```bash
# Install PyInstaller
pip install pyinstaller pillow

# Build single executable
pyinstaller --onefile --windowed --icon ruideng.png main.py

# Output: dist\main.exe
```

### macOS

#### From Source

```bash
# Clone repository
git clone https://github.com/pgreenland/RidenRD60xxMQTT.git
cd RidenRD60xxMQTT/gui

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run
python3 main.py
```

#### Building App Bundle

```bash
pip install pyinstaller pillow

pyinstaller --onefile --windowed --icon ruideng.png main.py

# Output: dist/main.app
```

### Linux

#### From Source

```bash
# Clone repository
git clone https://github.com/pgreenland/RidenRD60xxMQTT.git
cd RidenRD60xxMQTT/gui

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Install tkinter if needed
# Ubuntu/Debian: sudo apt-get install python3-tk
# Fedora: sudo dnf install python3-tkinter

# Run
python3 main.py
```

#### Desktop Entry

Create `~/.local/share/applications/rd60xx-gui.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=RidenRD60xx Control
Comment=Control RuiDeng RD60xx Power Supplies
Exec=/opt/rd60xx-gui/venv/bin/python3 /opt/rd60xx-gui/main.py
Icon=/opt/rd60xx-gui/ruideng.png
Terminal=false
Categories=Utility;Electronics;
```

## Network Configuration

### Firewall Rules

The bridge requires port 8080 to be accessible from the PSU network.

#### UFW (Ubuntu)
```bash
sudo ufw allow 8080/tcp comment "RD60xx PSU Bridge"
```

#### firewalld (RHEL/CentOS/Fedora)
```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

#### iptables
```bash
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
```

### Network Topology

```
┌────────────────────────────────────────────────────────────────┐
│                        Home Network                             │
│                                                                 │
│  ┌──────────────┐                      ┌────────────────────┐  │
│  │    PSU       │───────────────────── │  Bridge Host       │  │
│  │ (Wi-Fi)      │    TCP:8080          │  (Docker/Python)   │  │
│  │              │                      │                    │  │
│  │ Endpoint IP: │                      │  IP: 192.168.1.10  │  │
│  │ 192.168.1.10 │                      │  Port: 8080        │  │
│  └──────────────┘                      └─────────┬──────────┘  │
│                                                  │              │
│                                                  │ MQTT         │
│                                                  ▼              │
│                                        ┌────────────────────┐  │
│                                        │   MQTT Broker      │  │
│  ┌──────────────┐                      │   (Mosquitto)      │  │
│  │    GUI       │──────────────────────│                    │  │
│  │ Application  │    MQTT:1883         │   192.168.1.5:1883 │  │
│  └──────────────┘                      └────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### PSU Configuration

Configure your PSU's Wi-Fi settings:
1. Set Wi-Fi SSID and password
2. Set endpoint IP to the bridge host IP
3. Set endpoint port to 8080 (default)

See [Provisioning Guide](provisioning.md) for ESP-Touch provisioning.

## MQTT Broker Setup

### Mosquitto (Recommended)

#### Docker
```bash
docker run -d \
  --name mosquitto \
  -p 1883:1883 \
  -p 9001:9001 \
  -v mosquitto-data:/mosquitto/data \
  -v mosquitto-log:/mosquitto/log \
  eclipse-mosquitto
```

#### Native Installation

Ubuntu/Debian:
```bash
sudo apt-get install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

### Mosquitto Configuration

Create `/etc/mosquitto/conf.d/rd60xx.conf`:

```
# Allow anonymous connections (development only)
allow_anonymous true

# Or configure authentication
# password_file /etc/mosquitto/passwd
# allow_anonymous false

# Listener
listener 1883

# Persistence
persistence true
persistence_location /var/lib/mosquitto/

# Logging
log_dest file /var/log/mosquitto/mosquitto.log
log_type all
```

## Home Assistant Integration

### MQTT Integration Setup

1. Go to Settings → Devices & Services
2. Add Integration → MQTT
3. Configure broker connection
4. Entities appear automatically via MQTT Discovery

### Manual Entity Configuration

If discovery is disabled, manually configure entities in `configuration.yaml`:

```yaml
mqtt:
  sensor:
    - name: "PSU Output Voltage"
      state_topic: "riden_psu/psu/60181_12345/state"
      value_template: "{{ value_json.output_voltage_disp }}"
      unit_of_measurement: "V"
      device_class: voltage

  switch:
    - name: "PSU Output Enable"
      state_topic: "riden_psu/psu/60181_12345/state"
      command_topic: "riden_psu/psu/60181_12345/state/set"
      value_template: "{{ 'ON' if value_json.output_enable else 'OFF' }}"
      payload_on: '{"output_enable": true}'
      payload_off: '{"output_enable": false}'

  number:
    - name: "PSU Set Voltage"
      state_topic: "riden_psu/psu/60181_12345/state"
      command_topic: "riden_psu/psu/60181_12345/state/set"
      value_template: "{{ value_json.output_voltage_set }}"
      command_template: '{"output_voltage_set": {{ value }}}'
      min: 0
      max: 60
      step: 0.01
      unit_of_measurement: "V"
```

## Monitoring

### Logs

**Docker**:
```bash
docker logs -f rd60xx-bridge
```

**Systemd**:
```bash
journalctl -u rd60xx-bridge -f
```

**Log file** (if configured):
```bash
tail -f /var/log/rd60xx-bridge.log
```

### Health Checks

Check bridge status via MQTT:
```bash
mosquitto_sub -h mqtt.local -t 'riden_psu/bridge/status'
```

Expected output: `online`

List connected PSUs:
```bash
mosquitto_sub -h mqtt.local -t 'riden_psu/psu/list' -C 1
```

### Metrics

The bridge doesn't expose native metrics, but you can monitor via:
- MQTT message rates
- Docker container stats
- System resource usage

## Troubleshooting

### PSU Not Connecting

1. **Check network**: Ensure PSU can reach bridge IP on port 8080
   ```bash
   # From a device on the same network as PSU
   nc -zv bridge-host 8080
   ```

2. **Check firewall**: Ensure port 8080 is open
   ```bash
   sudo iptables -L -n | grep 8080
   ```

3. **Check PSU settings**: Verify endpoint IP and port match bridge

4. **Check logs**: Look for connection attempts
   ```bash
   docker logs rd60xx-bridge | grep -i connect
   ```

### MQTT Not Working

1. **Check broker**: Ensure broker is running
   ```bash
   mosquitto_sub -h localhost -t '#'
   ```

2. **Check credentials**: Verify username/password in config

3. **Check TLS**: Ensure certificates are valid and paths correct

4. **Check logs**: Look for MQTT errors
   ```bash
   docker logs rd60xx-bridge | grep -i mqtt
   ```

### High CPU Usage

May occur if PSU disconnects improperly:
- Update to latest version (includes fix for infinite loop issue)
- Restart bridge container/service

### Discovery Not Working

1. **Check configuration**: Ensure `mqtt_discovery_enabled = yes`
2. **Check prefix**: Ensure `mqtt_discovery_prefix` matches HA config
3. **Check HA logs**: Look for discovery messages
4. **Manually trigger**: Publish to `{prefix}/status` with payload `online`

## Security Considerations

### Network Security

- Deploy bridge on same network as PSUs when possible
- Use VPN for remote access
- Don't expose port 8080 to the internet

### MQTT Security

- Enable authentication on MQTT broker
- Use TLS for MQTT connections
- Use separate credentials for bridge and GUI

### Container Security

```yaml
# docker-compose.yml with security options
services:
  rd60xx-bridge:
    image: pgreenland/riden_psu_mqtt_bridge
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp
    volumes:
      - ./config.ini:/app/config/config.ini:ro
```

## See Also

- [Configuration Reference](configuration.md)
- [Provisioning Guide](provisioning.md)
- [Architecture Overview](architecture-overview.md)
