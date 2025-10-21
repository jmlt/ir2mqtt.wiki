# iR2mqtt

![Logo](https://sys1823.pt/ir2mqtt/files/logo.png)

**A lightweight bridge application connecting iRacing telemetry to MQTT for Home Assistant integration.**

Built on open-source foundations using [`pyirsdk`](https://github.com/kutu/pyirsdk) for telemetry reading and [`paho-mqtt`](https://github.com/eclipse/paho.mqtt.python) for MQTT communication.

---

## Features

✅ **Real-time telemetry** - Read live data directly from iRacing  
✅ **MQTT publishing** - Publish telemetry to any MQTT broker  
✅ **Home Assistant ready** - Full compatibility with Home Assistant and MQTT platforms  
✅ **Donation features** - Unlock additional telemetry with optional donation key  
✅ **Auto-update checker** - Stay current with automatic GitHub release notifications  
✅ **Lightweight & fast** - Minimal resource usage with maximum performance  
✅ **Easy to use** - Simple graphical interface with intuitive controls

---

## Telemetry Data

<img width="1579" height="614" alt="ir4" src="https://github.com/user-attachments/assets/98b84a74-c084-4cf5-8170-f301c10c0489" />

---

## Quick Start

Step-by-Step documentation: https://github.com/jmlt/ir2mqtt/wiki/Home-Assistant

---

## Donations

Support ongoing development and unlock premium telemetry features!

### How to Donate

**Donate via PayPal:**

[https://www.paypal.com/donate/?hosted_button_id=CYPAHB9LRC4TN](https://www.paypal.com/donate/?hosted_button_id=CYPAHB9LRC4TN)

**Or scan the QR code:**

![Donation QR Code](https://sys1823.pt/ir2mqtt/files/QR.png)

### Unlocked Features

Your donation unlocks:
- 🏁 **Active flags** (yellow, blue, checkered, white, green)
- 🛣️ **Pit road status** (on/off pit lane detection)
- 💥 **Incident tracking** (contact and off-track incident counts)
- 🚦 **Starting lights** (race start sequence data)

### Privacy Notice

- Only your **email address** is stored to associate your donation key with your total donated amount
- No other personal data or payment details are stored or handled by iR2mqtt
- Donation keys are **optional** and support ongoing development
- Keys are automatically generated and sent via email provided by PayPal
- **Check your SPAM folder** if you don't receive your key within 24 hours

### Donation Key Management

- Keys are cumulative-multiple donations increase your total support level
- One key per email address
- Keys never expire
- Contact me directly at https://sys1823.pt if you need assistance with your key

---

## Requirements

Before running iR2mqtt, ensure you have:

| Requirement | Details |
|-------------|---------|
| **Operating System** | Windows OS (Windows 10/11 recommended) |
| **MQTT Broker** | Local or cloud MQTT broker (Home Assistant Mosquitto add-on recommended) |
| **iRacing** | Active iRacing subscription and installation |
| **Network** | Network connectivity between iR2mqtt and MQTT broker |

**Recommended Setup:**
- Home Assistant with Mosquitto MQTT add-on
- Same machine running both iRacing and iR2mqtt
- Stable network connection

---

## Transparency

### Lite Python Version

A **Lite version** of iR2mqtt is available in the `/python` folder for transparency and educational purposes.

**Purpose:**
- Demonstrate donation key validation logic
- Show update checking implementation
- Provide code transparency

**What it includes:**
- Donation key validation (`main.py`)
- GitHub release update checker
- Configuration file handling

**What it does NOT include:**
- Telemetry reading (handled by [`pyirsdk`](https://github.com/kutu/pyirsdk))
- MQTT publishing (handled by [`paho-mqtt`](https://github.com/eclipse/paho.mqtt.python))
- Full GUI implementation

**Why provide this?**
- Transparency in donation key handling
- Educational resource for developers
- Open-source commitment

The Lite version demonstrates that iR2mqtt:
- Does not collect telemetry data beyond what iRacing SDK provides
- Only stores email addresses for donation key association
- Uses established open-source libraries for core functionality

---

## Legal Notice

### Disclaimers

⚠️ **iRacing Independence**

iR2mqtt is an **independent project** and is:
- **NOT affiliated** with iRacing, iRacing.com, or their affiliates
- **NOT endorsed** by iRacing, iRacing.com, or their affiliates
- **NOT sponsored** by iRacing, iRacing.com, or their affiliates

### Third-Party Software

This project uses the following open-source libraries:
- [`pyirsdk`](https://github.com/kutu/pyirsdk) - iRacing SDK Python wrapper
- [`paho-mqtt`](https://github.com/eclipse/paho.mqtt.python) - MQTT client library

### Ownership and Trademarks

- We do **not** claim ownership of iRacing software, telemetry data, or trademarks
- All iRacing-related rights belong to their respective owners
- iRacing® is a registered trademark of iRacing.com Motorsport Simulations, LLC

### Data Privacy

**What we collect:**
- Email addresses provided during PayPal donation (for key association only)

**What we DO NOT collect:**
- Personal telemetry data
- Racing statistics or performance data
- Payment details or financial information
- Any data beyond donation email addresses

**Payment processing:**
- All donations are processed securely via **PayPal**
- iR2mqtt does not handle or store payment information
- PayPal's privacy policy applies to all transactions

### Liability

**Use at your own risk.** The author(s) of iR2mqtt:
- Disclaim all liability for any damage or loss arising from use of this software
- Provide no warranties, express or implied
- Are not responsible for any issues with iRacing, Home Assistant, or MQTT brokers

### Open Source Commitment

- Core validation and update logic available in `/python` folder
- Transparent about data handling and privacy
- Built on trusted open-source foundations

---

## Support

### Get Help

Need assistance? Have questions? Found a bug?

**GitHub Issues:**
- [Report Application Issues](https://github.com/jmlt/ir2mqtt/issues)
- [Report Integration Issues](https://github.com/jmlt/ir2mqtt_integration/issues)

**Community Support:**
- [Home Assistant Community Forum Discussion](https://community.home-assistant.io/t/ir2mqtt-bring-iracing-live-telemetry-to-home-assistant/901589)

### Contributing

Contributions are welcome! Here's how you can help:
- Report bugs and issues
- Suggest new features
- Improve documentation
- Share your Home Assistant automations

---

## Useful Links

### Documentation & Guides
- [Application Configuration Guide](https://github.com/jmlt/ir2mqtt/blob/main/Guides/CONFIGURATION.md)
- [Home Assistant Integration Setup](https://github.com/jmlt/ir2mqtt/blob/main/Guides/HOME-ASSISTANT.md)
- [Automation Examples](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/automation-example.yaml)
- [Manual Sensor Configuration](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/sensors-example.yaml)

### Project Repositories
- [iR2mqtt Application](https://github.com/jmlt/ir2mqtt)
- [iR2mqtt Home Assistant Integration](https://github.com/jmlt/ir2mqtt_integration)

### Community
- [Home Assistant Community Discussion](https://community.home-assistant.io/t/ir2mqtt-bring-iracing-live-telemetry-to-home-assistant/901589)
- [Latest Releases](https://github.com/jmlt/ir2mqtt/releases)

### Related Resources
- [Home Assistant MQTT Integration](https://www.home-assistant.io/integrations/mqtt/)
- [Mosquitto MQTT Broker](https://github.com/home-assistant/addons/tree/master/mosquitto)
- [pyirsdk Documentation](https://github.com/kutu/pyirsdk)
- [Paho MQTT Python](https://github.com/eclipse/paho.mqtt.python)