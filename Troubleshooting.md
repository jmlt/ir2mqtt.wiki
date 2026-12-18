# Troubleshooting

Before you open an issue, open the About tab and choose **Download logs**. The file has no passwords or donation keys.

## The window does not open

The app lives in the system tray, next to the clock. Right-click the icon and choose **Open**, or start ir2mqtt from the Start menu. If the setting "Start in the tray" is on, the app starts without a window on purpose.

The window is a local page, opened in an Edge app window when Edge is installed, or in your default browser if not.

## It shows "iRacing not running"

The chip changes to connected when the game is running and sending data. Start iRacing and enter a session. If it stays on "not running" with a session open, restart both iRacing and ir2mqtt and send the log.

To test without the game, run `ir2mqtt.exe --demo`. The Status tab shows simulated values and a "Demo mode" chip.

## MQTT does not connect

- In Settings choose **Test connection**.
- Check the server address, the port, the username and the password. Leave the password field empty to keep the saved one.
- If **Secure connection (TLS)** is on, the broker must accept TLS on that port. If the broker is plain, turn it off.
- Check that the Windows firewall and the broker allow the port.

## The entities are unavailable in Home Assistant

They stay unavailable until the game runs. If they stay unavailable during a session:

- The Status tab must show "MQTT connected".
- In Settings, Home Assistant, **Create the entities without the integration** must be on, unless the old integration is installed.
- In Home Assistant open Developer tools, MQTT, listen to `iracing/#` and check that messages arrive. If your topic prefix is not `iracing`, use yours.

## The entities appear twice

Both the old integration and the app created them. In Settings turn off **Create the entities without the integration**, choose **Delete the entities created by the app**, and save.

## Flags, lights, incidents or pit road stay empty

These need a [donation key](Donation-Key). The Status tab shows "Flags, lights, incidents and pit road need a donation key" until one is active. Open the Donation key tab and check that it shows "Donation key active".

## The Donation key tab says the donation key is not recognised

Check that you pasted all of it, without spaces. If you donated with an earlier version, the same donation key works. If you lost it, use **I lost my donation key**.

## Windows SmartScreen warns about the installer

SmartScreen warns about new files that few people have downloaded. Compare the file hash with the `.sha256` file of the release (`Get-FileHash <file> -Algorithm SHA256` in PowerShell), then choose More info, Run anyway.

## Still stuck

Open an [issue](https://github.com/jmlt/ir2mqtt/issues) with your version, your Windows version, what you did and the log, or ask in the [forum thread](https://community.home-assistant.io/t/ir2mqtt-bring-iracing-live-telemetry-to-home-assistant/901589).
