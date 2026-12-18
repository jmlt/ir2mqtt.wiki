# Home Assistant step by step

You need an MQTT broker in Home Assistant and the ir2mqtt app on the PC that runs iRacing. The app creates the entities in Home Assistant itself. The separate integration is closed and only kept for people who already have it.

## 1. MQTT broker

If you already have a broker, skip to step 2.

1. In Home Assistant open Settings, Add-ons, Add-on Store, install **Mosquitto broker** and start it.
2. Create a user for MQTT under Settings, People, Users. You will enter this login in the app.
3. Add the MQTT integration: [![Open the MQTT integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=mqtt)

## 2. Install the app

1. Download `ir2mqtt-<version>-setup.exe` from the [latest release](https://github.com/jmlt/ir2mqtt/releases/latest) and run it. It needs Windows 10 or 11, 64-bit, and does not need administrator rights.
2. At the end of the installer leave "Launch ir2mqtt" ticked.
3. The **First setup** window asks for the broker: Server (the address of Home Assistant), Port (1883 by default), Username and Password (the user from step 1).
4. Tick **Create the entities in Home Assistant from this app**.
5. Choose **Test connection**, then **Finish**.

The window then shows the Status tab. The chip "MQTT connected" at the top right turns green when the broker accepts the login. "iRacing not running" changes to "iRacing connected" when the game runs.

![Status tab with live data](https://raw.githubusercontent.com/jmlt/ir2mqtt/main/assets/screenshots/status-live.png)

## 3. The entities

The app publishes the entities through MQTT discovery. In Home Assistant they appear in Settings, Devices & services, MQTT, as one device named **iRacing Telemetry** (manufacturer iR2mqtt, model iR2mqtt Data Feed). The entities show as unavailable until the game runs.

![The iRacing Telemetry device in Home Assistant](https://raw.githubusercontent.com/jmlt/ir2mqtt/main/assets/screenshots/ha-device.png)

You can change this later in the app, under Settings, Home Assistant.

![Home Assistant settings](https://raw.githubusercontent.com/jmlt/ir2mqtt/main/assets/screenshots/settings-home-assistant.png)

### If you already use the integration

The [integration](https://github.com/jmlt/ir2mqtt_integration) is closed and gets no more updates, but it keeps working with 4.0 with the same entity IDs, so your automations are safe. Leave **Create the entities without the integration** off while it is installed, or the entities appear twice. To switch to the app-created entities, remove the integration, then turn the option on and save. The names and unique IDs are the same, so the entity IDs should match. Check one automation afterwards.

## 4. Check

Start iRacing and open a session. The Status tab shows speed, gear, RPM, fuel, lap, driver, session values and the flag bar. In Home Assistant open Developer tools, States, and search for `iracing_telemetry_ir2mqtt`.

Flags, start lights, incidents and pit road need a [donation key](Donation-Key).

## Automations

[automation-example.yaml](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/automation-example.yaml) drives one RGB light from the flags. When several flags are active, it shows the most important one (for example red before blue). The order and colours are in a list at the top that you can edit.

[sensors-example.yaml](https://github.com/jmlt/ir2mqtt/blob/main/Guides/yaml/sensors-example.yaml) shows manual MQTT sensors. You do not need it, because the app creates the entities.

## Problems

See [Troubleshooting](Troubleshooting).
