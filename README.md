# AutoRun

[now-on-havoc]: https://havoc.app/package/autorun

[<img width="150" src="https://docs.havoc.app/img/badges/get_square.svg" />][now-on-havoc]

Keep your everyday apps ready.

AutoRun opens apps and URLs and runs shortcuts in the order you choose, each time your iPhone restarts. It can also keep the apps you rely on running in the background.

[简体中文](README.zh-CN.md)

## Compatibility

- iOS 14.0 to 17.0
- Installed with TrollStore

## Startup Items

Add up to 100 startup items. They run in order after your iPhone starts up:

- **Open App**: Opens an app. Turn on **Open in Background** to start it without bringing it to the front.
- **Open URL**: Opens a URL, including its scheme, such as `https://` or `shortcuts://`.
- **Run Shortcut**: Runs one of your shortcuts.
- **Pause**: Waits between two items, for up to 60 seconds.

Choose whether the sequence keeps going or stops when an item fails. Tap **Run** to run the whole sequence by hand at any time.

## Autostart

After a restart, AutoRun runs the startup sequence automatically, at most once, within 5 minutes of restarting. Several startup methods back each other up, and at least one must stay on:

- **VoIP**: Triggers after a restart.
- **Hotspot Helper**: Triggers when your iPhone connects to Wi-Fi.
- **Widget**: Triggers when the AutoRun widget refreshes. Keep the widget on your Home Screen.

iOS scheduling can still keep a startup method from triggering, which is why several work together.

If your iPhone has a passcode, unlock it promptly after restarting. AutoRun can’t enter or bypass your passcode.

## Background Keep Alive

Keep essential apps running beyond startup. For an app opened in the background, turn on **Keep Alive**: AutoRun checks about every 15 minutes and reopens the app if it has quit.

## Auto Jailbreak

When Relaxin.app, Dopamine.app, Taurine.app or unc0ver.app is a startup item, AutoRun offers an Auto Jailbreak plugin. Inject it into the jailbreak app with TrollFools or a similar tool, and your iPhone jailbreaks again on its own after each restart.

## Tools

- **Restart Device**: Restarts your iPhone. Enabled startup items may run after it restarts.
- **Restart Userspace**: Closes all apps and reloads system services. Startup items already run during this boot won’t run again.
- **Manage Hotspot Helper**: Imports a TrollStore app that declares Hotspot Helper into AutoRun. Importing turns off the app’s own Hotspot Helper and adds it as a background startup item. Updating that app may restore its Hotspot Helper.

## Startup History and Troubleshooting

- **Startup History** keeps the 30 most recent runs, with the result of every item.
- **Troubleshooting** shows which actions and startup methods work on your iPhone, and what happened during this boot.

## Purchase

AutoRun is sold on [Havoc][now-on-havoc]. Sign in with Havoc in AutoRun to verify your purchase. If you’ve bought it but it isn’t recognized, sign in with the Havoc account you bought it with and try again. If that doesn’t help, reach us through the contact options on the Havoc page.

## Privacy

- Verifying your purchase sends this device’s identifier and model to Havoc.
- **Show App Store Icons** is off by default. When it’s on, AutoRun downloads missing app icons from Apple using each app’s bundle identifier and your region.
