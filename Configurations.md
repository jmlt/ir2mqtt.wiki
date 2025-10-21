# iR2mqtt Application

![Logo](https://sys1823.pt/ir2mqtt/files/logo.png)

Control and monitor all telemetry data in real-time from a single dashboard.

---

## [Simple Step-by-step Installation Instructions](https://github.com/jmlt/ir2mqtt/wiki/Home-Assistant)
https://github.com/jmlt/ir2mqtt/wiki/Home-Assistant

---

## Requirements

Before installing iR2mqtt, ensure you have the following:

- **MQTT broker** running (local or cloud-based)
- **iRacing** installed and running 

---

## MQTT Broker Setup

### Recommended: Mosquitto for Home Assistant

We recommend using the **official Mosquitto broker add-on** for Home Assistant:

1. Navigate to **Settings → Add-ons** in Home Assistant
2. Click **Add-on Store**
3. Search for **Mosquitto broker**
4. Install and start the add-on
5. Set up credentials under **Settings → People → Users**
6. Use these credentials in iR2mqtt configuration



---

## Initial Configuration

When you launch `iR2mqtt.exe` for the first time, the graphical interface opens automatically. All settings are saved in a `config.json` file.

### Donation Key (optional)

**Donate via PayPal:**

[https://www.paypal.com/donate/?hosted_button_id=CYPAHB9LRC4TN](https://www.paypal.com/donate/?hosted_button_id=CYPAHB9LRC4TN)

**Or scan the QR code:**

![Donation QR Code](https://sys1823.pt/ir2mqtt/files/QR.png)

**Unlocked Features:**
- `on_pit_road` status
- `active_flags` (yellow, blue, etc.)
- `incidents` tracking
- `starting_lights` data

#### Privacy Notice

- Only your **email address** is stored to associate donations with your key
- No personal data or telemetry is stored or shared
- Keys are automatically generated and sent via email (check SPAM folder)

---

### iRacing Settings

Configure how iR2mqtt detects and connects to iRacing:

| Setting | Description | Default |
|---------|-------------|---------|
| **Process name** | iRacing executable name | `iRacingSim64DX11.exe` |
| **Auto detect** | Automatically start publishing when iRacing is detected | ✅ Enabled |
| **Update interval** | Telemetry publish frequency (in milliseconds) | 1000 ms |

---

### MQTT Broker Settings

Configure your MQTT broker connection:

| Setting | Description | Example |
|---------|-------------|---------|
| **Host** | Broker IP address or hostname | `192.168.1.100` |
| **Port** | MQTT broker port | `1883` |
| **Username** | MQTT authentication username | (if required) |
| **Password** | MQTT authentication password | (if required) |
| **Topic prefix** | Root MQTT topic for all telemetry | `iracing` |

**Example topic structure:** `iracing/speed`, `iracing/rpm`, `iracing/gear`

---

### General Options

Customize application behavior:

- ✅ **Minimize to system tray on close** (enabled by default)
- ⬜ **Start with Windows** (disabled by default)
- ✅ **Auto start publishing when iRacing is detected** (enabled by default)

---

### Configuration Buttons

| Button | Function |
|--------|----------|
| 💾 **Save** | Store all settings to `config.json` |
| ♻️ **Reset** | Revert all options to default values |
| 🔌 **Test MQTT Connection** | Verify broker connectivity and credentials |

---

## Dashboard Overview

After saving your configuration, the **Dashboard** tab becomes your main control center.

### Controls Section

| Control | Description |
|---------|-------------|
| ▶️ **Start Publishing** | Begin telemetry publishing (auto-starts if auto-detect is enabled) |
| ❌ **Shutdown** | Close the application completely (not just to tray) |

### Status and Telemetry

The Dashboard provides real-time monitoring:

- 🟢 **iRacing Connection Status**  
  Displays whether iRacing is currently running and detected

- 📊 **Real-time Telemetry**  
  Shows current data values as they are sent to MQTT

- 📝 **System Log**  
  Real-time activity logs including:
  - Telemetry sent events
  - Connection errors
  - Broker status updates
  - General app activity

---

## Getting Started

Follow these steps to start publishing telemetry data:

### Step 1: Launch the Application

Run `iR2mqtt.exe` to open the graphical interface.

### Step 2: Configure Settings

Complete the [Initial Configuration](#initial-configuration) if this is your first time running the app.

### Step 3: Start Publishing

**Option A: Automatic (Recommended)**
- Ensure **Auto detect** is enabled in iRacing Settings
- Launch iRacing
- Telemetry publishing starts automatically

**Option B: Manual**
- Navigate to the **Dashboard** tab
- Click the **Start Publishing** button
- Telemetry begins streaming to your MQTT broker

### Step 4: Monitor Activity

Watch the Dashboard for:
- Connection status updates
- Real-time telemetry values
- System log entries

**Example MQTT topics published:**
- `iracing/speed`
- `iracing/rpm`
- `iracing/gear`
- `iracing/lap_number`
- And many more...

---

## Verifying Output

### Method 1: Home Assistant Mosquitto Logs

1. Navigate to **Settings → Add-ons → Mosquitto broker**
2. Click on the **Log** tab
3. Look for entries like:

```
172.30.32.1: Received PUBLISH from ir2mqtt (d0, q0, r0, m0, 'iracing/speed', ...)
```

### Method 2: MQTT Explorer

Use [MQTT Explorer](http://mqtt-explorer.com/) to visualize all published topics and values in real-time.

**Steps:**
1. Download and install MQTT Explorer
2. Connect to your broker using the same credentials
3. Browse the topic tree under your configured prefix (e.g., `iracing/`)

---

## Home Assistant Integration

To create Home Assistant sensors and automations from iR2mqtt telemetry:

📖 **Follow the complete integration guide:**  
[HOME-ASSISTANT](https://github.com/jmlt/ir2mqtt/wiki/Home-Assistant)

**Quick links:**
- [Automation Example YAML](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/automation-example.yaml)
- [Manual Sensor Configuration Example](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/sensors-example.yaml)

---

## Logging

All application activity is automatically logged for troubleshooting and monitoring.

| Property | Details |
|----------|---------|
| **Log file location** | `ir2mqtt.log` (same directory as executable) |
| **Logged events** | Connection events, telemetry data, errors, broker status, app activity |
| **Log rotation** | Automatic (prevents excessive file size) |

**Use logs to:**
- Debug connection issues
- Verify telemetry publishing
- Identify configuration problems
- Track app performance

---

## Troubleshooting

### iRacing Not Detected

**Symptoms:** Dashboard shows iRacing as disconnected despite the sim running.

**Solutions:**
- Verify the **process name** matches your iRacing executable
- Common alternatives: `iRacingSim64DX11.exe`, `iRacingService64.exe`
- Check if iRacing is fully loaded (not just the launcher)
- Restart both iRacing and iR2mqtt

---

### No Data on MQTT Broker

**Symptoms:** MQTT broker shows no incoming messages from iR2mqtt.

**Solutions:**
- Click **Test MQTT Connection** button to verify broker accessibility
- Confirm broker **host**, **port**, **username**, and **password** are correct
- Check firewall settings (allow port 1883 or your custom port)
- Verify MQTT broker is running and accepting connections
- Review `ir2mqtt.log` for connection errors

---

### App Closes Unexpectedly

**Symptoms:** Application crashes or closes without warning.

**Solutions:**
- Open `ir2mqtt.log` to review error messages
- Check Python version compatibility (3.7+ required for development version)
- Ensure iRacing SDK is accessible
- Verify no conflicting applications are using the same MQTT topics
- Try running as Administrator

---

### Telemetry Data Seems Incorrect

**Symptoms:** Values appear wrong or outdated.

**Solutions:**
- Verify **Update interval** is appropriate (default: 1000ms)
- Lower intervals may cause performance issues
- Check iRacing is not paused or in replay mode
- Restart publishing via Dashboard controls

---

## Useful Links

### Documentation & Guides
- [Home Assistant Integration Setup](https://github.com/jmlt/ir2mqtt_integration/blob/main/README.md)
- [Automation Example YAML](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/automation-example.yaml)
- [Manual Sensor Configuration](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/sensors-example.yaml)

### Project Repositories
- [iR2mqtt Application](https://github.com/jmlt/ir2mqtt)
- [iR2mqtt Home Assistant Integration](https://github.com/jmlt/ir2mqtt_integration)

### MQTT Resources
- [Home Assistant MQTT Integration](https://www.home-assistant.io/integrations/mqtt/)
- [Mosquitto Broker (Official HA Add-on)](https://github.com/home-assistant/addons/tree/master/mosquitto)
- [MQTT Explorer Tool](http://mqtt-explorer.com/)

### Development Resources
- [iRacing SDK (pyirsdk)](https://github.com/kutu/pyirsdk)
- [Paho MQTT Python Client](https://github.com/eclipse/paho.mqtt.python)

### Community & Support
- [Home Assistant Community Discussion](https://community.home-assistant.io/t/ir2mqtt-bring-iracing-live-telemetry-to-home-assistant/901589)
- [Report Issues - Application](https://github.com/jmlt/ir2mqtt/issues)
- [Report Issues - Integration](https://github.com/jmlt/ir2mqtt_integration/issues)