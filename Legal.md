# Legal notice

## Independence from iRacing

ir2mqtt is an independent project made by one person. It is not affiliated with, sponsored by, approved by or endorsed by iRacing.com Motorsport Simulations, LLC ("iRacing").

iRacing and its logos are trademarks of iRacing. The name is used here only to say which game ir2mqtt works with. ir2mqtt does not use iRacing logos, artwork, cars, tracks or any other iRacing content, and it does not distribute any of it.

## What the program does and does not do

- It reads telemetry from the iRacing software development kit (SDK), on your own PC, while you run the game under your own subscription.
- It sends that telemetry only to the MQTT broker you configure.
- It does not modify, patch or inject code into the game or its files, does not read the network traffic of the game, and does not connect to iRacing servers.
- It does not give any advantage in a race. It publishes values that the SDK makes available, for home automation and dashboards.

## Your responsibility towards iRacing

You need your own valid iRacing account. Your use of iRacing, and of any tool that works with it, is governed by the [iRacing Terms of Use and End User License Agreement](https://www.iracing.com/terms-use-eula/) and by iRacing's other policies. You are responsible for following them. iRacing can change the SDK or its terms at any time, and the author cannot promise that ir2mqtt will keep working or stay permitted. If iRacing asks for a change, ir2mqtt will follow it.

## Donations and the donation key

Donations are voluntary and support the development of ir2mqtt. A donation key unlocks extra features of the ir2mqtt program only. Nothing from iRacing is sold, resold or unlocked: no access to the game, no content and no in-game items. The donation key and the extra features are provided as they are and may change or end. Donations are processed by PayPal. They are gifts and are not refundable, except where the law says otherwise.

## Licence

You may use ir2mqtt free of charge. The terms are in [LICENSE.txt](https://github.com/jmlt/ir2mqtt/blob/main/LICENSE.txt). You may not modify or reverse engineer the program, or remove or bypass the donation key check. The old Home Assistant integration is under the MIT licence.

## No warranty and liability

The software is provided as is, without warranty of any kind. You use it at your own risk. To the extent the law allows, the author is not liable for any damage or loss arising from its use, including to game accounts, equipment, data or home automations. Do not use ir2mqtt for safety-critical functions, such as anything where a failure could injure someone or damage property. Your rights as a consumer under the law that applies to you are not affected.

## Personal data

The author, contactable through [sys1823.pt](https://sys1823.pt), is the controller of the data described here.

| Data | Why | Kept |
| --- | --- | --- |
| E-mail address, donation amount, currency, date and PayPal transaction ID | To create your donation key, send it to you and recover it | While the donation key exists, and as long as accounting rules require the donation record |
| Donation key | To validate it | Same as above |
| E-mail address, only when you use "I lost my donation key" | To send a one-time code | The code expires after 15 minutes |
| IP address | Protection against abuse. Rate limiting uses a keyed hash. Console and licence events in the server log also record the IP address | Limited time |

The program sends no telemetry, usage data or advertising identifiers. Your telemetry goes only to your own MQTT broker. The update check contacts GitHub. Your card or PayPal account details never reach ir2mqtt.

Under the GDPR you can ask for access, correction or deletion of your data. Write through [sys1823.pt](https://sys1823.pt) from the e-mail address you donated with. Deleting your data removes your donation key.

## Third-party software

ir2mqtt is built with open-source components. Their licences and notices are included with the installer. iRacing SDK access uses the public SDK interface. MQTT support uses the paho-mqtt library.
