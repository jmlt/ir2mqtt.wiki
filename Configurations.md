# Using the app

ir2mqtt lives in the system tray. Its window has four tabs: Status, Settings, Donation key and About. Closing the window does not stop the app: it keeps sending from the tray. To quit, use **Quit** in the tray menu or **Quit ir2mqtt** at the bottom of the About tab.

For the first setup see [Home Assistant step by step](Home-Assistant).

## Tray icon

Right-click the icon next to the clock:

| Item | What it does |
| --- | --- |
| Open | Opens the window |
| Pause sending / Resume sending | Stops or restarts publishing |
| Quit | Closes the app |

## Status

![Status tab](https://raw.githubusercontent.com/jmlt/ir2mqtt/main/assets/screenshots/status-light.png)

- Chips at the top right: whether iRacing is running and whether MQTT is connected. A "Demo mode" chip shows when the app runs with simulated data. A "New version" chip shows when an update is available.
- The top card shows speed, gear, RPM, fuel and lap. The second shows driver, team, session, state, session time and time left.
- The third card shows the start lights, incidents, on pit road and the flag bar. When several flags are active, the bar shows the most important one, with "+1", "+2" and so on next to it. Hover it to see the others.
- **Pause sending** stops publishing until you choose **Resume sending**.
- **Log** shows the latest messages of the app.

Without a [donation key](Donation-Key), the lights, incidents, pit road and flags stay empty and the app says so under the cards.

## Settings

![MQTT settings](https://raw.githubusercontent.com/jmlt/ir2mqtt/main/assets/screenshots/settings-mqtt.png)

### MQTT connection

| Setting | Meaning |
| --- | --- |
| Server, Port | Address and port of the broker, usually 1883 (8883 with TLS) |
| Username, Password | Login of the broker. Leave the password empty to keep the saved one |
| Topic prefix | Root of all topics. Default `iracing`, so the telemetry goes to `iracing/telemetry` and the online state to `iracing/status` |
| Secure connection (TLS) | Encrypts the connection. Turn it on whenever the broker is not on your own network |
| Test connection | Connects with the values on screen and shows the result |

### General

| Setting | Meaning |
| --- | --- |
| Interval (ms) | How often the values are sent. Default 1000, from 100 to 60000. Flags, lights, incidents and pit road are sent the moment they change |
| Speed unit | m/s, km/h or mph |
| Start sending on launch | Starts publishing as soon as the app starts |
| Start with Windows | Adds the app to your start-up programs |
| Start in the tray | Starts without opening the window |
| Check for updates automatically | Asks GitHub for the latest release. Turn it off to stop the check |

### Appearance

Theme (Light or Dark) and Language (English or Português).

### Home Assistant

| Setting | Meaning |
| --- | --- |
| Create the entities without the integration | The app publishes the entities through MQTT discovery. Leave it off if the old integration is still installed |
| Delete the entities created by the app | Removes the entities the app created |

### Buttons

**Save** applies the changes. **Import settings** reads a `config.json` from version 3.x, including its donation key. **Reset settings** restores the defaults and keeps your donation key.

## Donation key

See [Donation key](Donation-Key).

## About

Shows the version, the links, **Check for updates**, **Download logs** and the legal notice. When a new version is found, **Update now** downloads it, verifies its signature and runs the installer. An installer that does not match is refused. **Download logs** saves a text file you can attach to an issue. It has no passwords, donation key, host names or e-mail addresses.

## Files

| What | Where |
| --- | --- |
| Settings | `%APPDATA%\ir2mqtt` |
| Logs | `%APPDATA%\ir2mqtt\logs` (rotated automatically) |
| MQTT password and donation key | Windows Credential Manager |

Uninstalling leaves these in place, so a reinstall keeps your setup.

## Command line

Run `ir2mqtt.exe` with an option:

| Option | Meaning |
| --- | --- |
| `--demo` | Publishes simulated telemetry, useful to test Home Assistant without the game |
| `--show` | Opens the window even if "Start in the tray" is on |
| `--minimized` | Starts in the tray without opening the window |
| `--no-tray` | Runs without the tray icon |
