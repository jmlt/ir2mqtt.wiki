# About ir2mqtt

ir2mqtt publishes live iRacing telemetry to MQTT so Home Assistant can use it for lights, dashboards and automations. It reads the telemetry locally through the iRacing SDK and does not modify the game or connect to iRacing servers.

## Requirements

| What | Details |
| --- | --- |
| Operating system | Windows 10 or 11, 64-bit |
| MQTT broker | Local or remote. The Mosquitto add-on for Home Assistant is the usual choice |
| iRacing | Installed on the same PC as ir2mqtt |
| Network | Connection from the PC to the broker |

## What is published

38 entities: speed (m/s, km/h, mph), RPM, gear, fuel, lap, session and time values, driver and team, driving state, flags, start lights, incidents and pit road. Flags, start lights, incidents and pit road need a [donation key](Donation-Key).

## Source and transparency

The Windows app is distributed as an installer and is not open source. What it does with your data is documented on the [Donation key](Donation-Key#privacy) page and in the [security policy](https://github.com/jmlt/ir2mqtt/blob/main/SECURITY.md). Releases carry a SHA-256 hash and an Ed25519 signature, and the app verifies the signature before it runs an update. The old [Home Assistant integration](https://github.com/jmlt/ir2mqtt_integration) is closed, no longer updated, and stays available under the MIT licence for existing users.

Version 3.x, including its demonstration Python code, is kept in the `legacy-3.x` branch.

## Legal notice

ir2mqtt is an independent project, not affiliated with, sponsored by or endorsed by iRacing.com Motorsport Simulations, LLC. iRacing and its logos are trademarks of that company. Read the full [legal notice](Legal) for the rules on iRacing, donations, privacy and liability.

## Links

- [Repository and releases](https://github.com/jmlt/ir2mqtt)
- [Old Home Assistant integration (closed)](https://github.com/jmlt/ir2mqtt_integration)
- [Forum thread](https://community.home-assistant.io/t/ir2mqtt-bring-iracing-live-telemetry-to-home-assistant/901589)
- [iRacing SDK for Python (pyirsdk)](https://github.com/kutu/pyirsdk) and [paho-mqtt](https://github.com/eclipse/paho.mqtt.python) were used in version 3.x
