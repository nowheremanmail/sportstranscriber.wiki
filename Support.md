# Sports Transcriber Support

Need a hand, found a bug, or have an idea? Get in touch:

- **Email:** [info@nowhereman.eu](mailto:info@nowhereman.eu)
- **Issues:** [github.com/nowheremanmail/sportstranscriber/issues](https://github.com/nowheremanmail/sportstranscriber/issues)

When reporting a problem, please include your app version, which devices were involved, and what you were doing when it happened.

## Quick Start

1. **Pick a sport.** The first time you open the app, choose from the built-in list or tap *More sports online* to download more.
2. **Create a team.** Go to **Configuration → Teams**, create a team linked to your sport, and add the players with their names or shirt numbers.
3. **Start a match.** On the **Matches** tab, create a new match, pick the home and away teams, and choose which side you are transcribing.
4. **Call the play.** Press play to start. Speak naturally — zone, player, action, result — and the app logs each action as it recognises it. You can pause and resume at any time.
5. **Review.** The action log fills in as you go. Swipe to delete a misheard entry. Open the match summary for a breakdown by player and action.

## Multi-Device Sessions

One device hosts the match and shows a QR code; the others scan it to join as **recorders** (can speak and log actions) or **viewers** (see the log in real time, read-only).

1. On the host, open the match and tap **⋯ → Share Session (QR)**.
2. On each other device, tap **⋯ → Join Session (Scan QR)** and point the camera at the code.
3. Choose your role: Recorder or Viewer.
4. Every action logged by any recorder appears on every screen.

All the devices need the app open, Wi-Fi and Bluetooth switched on, and local network access allowed. Nothing goes through the internet.

## Frequently Asked Questions

**Do I need an internet connection?**
No. Speech recognition runs on your device and multi-device sessions use local Wi-Fi and Bluetooth. The only network request is downloading extra sports from the wiki, and only when you ask for it — see the [Privacy Policy](Privacy-Policy).

**The app does not recognise what I say.**
The speech recogniser uses the language set in the sport's locale (e.g. es-ES for Spanish, en-US for English). Make sure it matches the language you are speaking. You can change it in **Configuration → Sports → [your sport] → Locale**. The app uses fuzzy matching, so close pronunciations work, but a completely different language will not.

**Nothing is found when I try to join a session.**
All the devices need the app open and awake, Wi-Fi and Bluetooth switched on, and local network access allowed (**Settings → Sports Transcriber**). Aeroplane mode stops it working.

**Can several people record at the same time?**
Yes. Each recorder's actions are sent to the host and relayed to everyone. Duplicates are filtered automatically.

**My sport is not in the list.**
Open **Configuration → More sports** to download extra definitions from the wiki. If it still is not there, you can create one from scratch in **Configuration → Sports** — add the actions, zones and effectivity keywords your sport uses, and set the locale for speech recognition. Tell us about it so we can add it to the wiki for others.

**Can I edit a sport after adding it?**
Yes. **Configuration → Sports → [your sport]** lets you rename actions, add or remove zones, change effectivity keywords, and update the locale.

**What does "effectivity" mean?**
Each sport defines words that mean success (e.g. "good", "point", "goal") and words that mean failure (e.g. "fault", "out", "missed"). When you say one of those after calling an action, the app marks it as successful or failed.

**An action was logged wrong.**
Swipe it in the action list to delete it. You can also pause, fix things, and resume — the parser resets cleanly.

**Where is my data stored?**
On your device only, in the app's own storage. Deleting the app removes everything — see the [Privacy Policy](Privacy-Policy).

**What language is the app in?**
The app interface follows your device language. Speech recognition uses the locale configured for each sport, which can be different — you can transcribe a match in Spanish while the app interface is in English.

## Support the project

Sports Transcriber is free, with no ads and no tracking. If it is useful to you, a donation goes towards keeping it maintained:

[![Donate with PayPal button](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif "PayPal - The safer, easier way to pay online!")](https://www.paypal.com/donate/?hosted_button_id=W48JKCX5UXTBN)
