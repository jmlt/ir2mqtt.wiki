# Upgrading from 3.x

Run the 4.0 installer. It installs for your user and does not need administrator rights.

- On the first start the app looks for the 3.x `config.json` next to the program, in the folder it was started from, or in the parent folder. If it finds one, it imports the MQTT settings, the iRacing settings, the general options and the donation key. If it finds none, use **Import settings** at the bottom of the Settings tab and choose the file.
- Entities, names, units and topics are the same as in 3.5.3, so your automations keep working.
- The MQTT password and the donation key move to the Windows Credential Manager. Settings now live in `%APPDATA%\ir2mqtt`.
- The Home Assistant integration is closed. If you have it, leave it as it is: it keeps working with 4.0 and your automations are not affected. The app can create the same entities itself, with the same IDs. See [Home Assistant step by step](Home-Assistant).

## Your donation key

Donation keys from earlier versions work in 4.0. If you no longer have yours, open the Donation key tab and choose **I lost my donation key**. See [Donation key](Donation-Key).

## Going back

Version 3.x is still available in the `legacy-3.x` branch and in the older releases.
