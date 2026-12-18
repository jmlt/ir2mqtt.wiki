# Donation key

Everything in ir2mqtt works without a donation key. A donation key unlocks four extra features:

- Flags
- Start lights
- Incidents
- On pit road

## Get a donation key

Donate through [PayPal](https://www.paypal.com/donate/?hosted_button_id=CYPAHB9LRC4TN) or scan the QR code. The donation key is sent to the e-mail address you used in PayPal. If it does not arrive, check your spam folder.

<img src="https://raw.githubusercontent.com/jmlt/ir2mqtt/main/assets/QR.png" alt="Donation QR code" width="180">

Open the **Donation key** tab in the app, paste the donation key and choose **Validate and save**.

![Donation key tab](https://raw.githubusercontent.com/jmlt/ir2mqtt/main/assets/screenshots/donation-key.png)

When it is accepted, the tab shows "Donation key active". The donation key then stays on this computer and is not shown again.

## Keys from earlier versions

Donation keys from 3.x work in 4.0 as they are. On the first start the app imports the donation key together with your 3.x settings (see [Upgrading from 3.x](Upgrading-from-3.x)). If the import does not find it, paste it in the Donation key tab, or recover it as described below.

## Lost your donation key

1. In the Donation key tab choose **I lost my donation key**.
2. Enter the e-mail address you donated with and choose **Send code**.
3. Enter the 6-digit code from the e-mail and choose **Recover key**. The code is valid for 15 minutes.

The donation key is recovered and activated in the app. If there is no donation key for that address, no e-mail is sent, and the app answers the same way in both cases. If the code does not arrive, check your spam folder, then write through [sys1823.pt](https://sys1823.pt) from the address you donated with.

## Use another donation key

The donation key cannot be viewed or changed while one is active. Choose **Remove donation key** (click again to confirm), then paste the new one.

## How it is checked

The app validates the donation key against the server in the background. If the server cannot be reached, the app keeps using the last validation for up to 30 days.

## Privacy

What the licence server stores: your e-mail address, your donation keys, the amount, currency and date of each donation, and the PayPal transaction ID. It never receives your card or PayPal account details. Requests are rate limited by a keyed hash of the IP address, and console and licence events in the server log also record the IP address.

What the app sends: the donation key for validation, and your e-mail address only if you use recovery. It sends no telemetry and no usage data. Telemetry goes only to the MQTT broker you configured. The full text is in the [legal notice](Legal).
