# Privacy Policy for Sports Transcriber

**Effective date: September 2, 2026**

This privacy statement describes how David Galindo ("we") handles your information when you use the Sports Transcriber app on iPhone or iPad.

The short version: **nothing reaches us. Your voice is processed on your device and never recorded. Match data stays on your device unless you connect others — and then it only goes to them, directly.**

## Collection and Use

We do not collect, store or transmit any personal information. Sports Transcriber has no user accounts, no analytics, no advertising and no tracking of any kind. It needs no internet connection to work, and makes no requests to any server of ours.

## Your Voice

Sports Transcriber uses Apple's on-device speech recognition to turn what you say into text. Audio is processed in real time by the Speech framework on your device and is never recorded, stored or sent anywhere — not to us, not to Apple's servers, and not to the other devices in a session. Only the text that comes out of speech recognition is kept, and only as part of the action log.

Microphone access is used only while you are actively recording a match. The app does not listen in the background.

## Your Match Data

The sports you configure, the teams and players you create, and the actions logged during a match are stored only on your device, inside the app's own storage. Nothing is uploaded.

Your data is included in your device's own encrypted backups if you have those switched on. Those backups are between you and Apple; we have no access to them.

## Multi-Device Sessions

When you connect several devices to record or watch a match together, action data is sent directly between them over Wi-Fi and Bluetooth using Apple's MultipeerConnectivity framework. What is exchanged between connected devices is:

- the device name, so people can tell which recorder is which;
- the actions logged during the match: player, action, zone, result, and timestamp;
- deletions, so removing an action on one device removes it on all of them.

Nothing is exchanged with any device that has not joined with the QR code. Nothing goes through the internet or through us.

**Only connect devices you trust.** Anyone who can scan the QR code on the hosting device's screen can join the session and will receive the match data.

## The Camera

Camera access is used only to scan the QR code that joins a multi-device session. Frames are analysed on your device to look for a code and are not recorded, stored or transmitted.

## Local Network and Bluetooth

Sports Transcriber asks for local network and Bluetooth access so it can find nearby devices running the app and exchange match data with them. This is used only during multi-device sessions and nothing is exchanged with devices that have not joined.

## The Extra Sport List

Sports Transcriber makes exactly one network request, and only when you open **Configuration → More sports**. It downloads a public, static file from this project's wiki containing extra sport definitions to choose from.

That request sends nothing about you: no match data, no account, no device or advertising identifier. It is an ordinary download of a public file, so GitHub — who host it — see the request the same way they would if you opened the wiki in a browser, including your IP address. If you never open that screen, the app makes no network requests at all.

The downloaded list is only a set of names, actions and zones. Nothing is created in your app until you pick a sport and tap Add.

## Children

Sports Transcriber has no accounts, no messaging and no content from anyone else. It logs the actions you call out, on the devices you connect.

## Sharing Your Information

We do not share your information with any third parties, because we never have it in the first place.

## Changes to This Policy

If this policy changes, the new version will be published on this page with an updated effective date.

## Contact

Questions about this policy are welcome at [info@nowhereman.eu](mailto:info@nowhereman.eu). See also the [Conditions of Use](Conditions).
