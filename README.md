# AutoRun

[now-on-havoc]: https://havoc.app/package/autorun

[<img width="150" src="https://docs.havoc.app/img/badges/get_square.svg" />][now-on-havoc]

Keep your everyday apps ready.

[简体中文](README.zh-CN.md)

## Compatibility

- iOS 14.0 to 17.0
- TrollStore

## Features

- **Startup items**: Open apps and URLs, run shortcuts, and pause between them, in your chosen order each time your iPhone restarts.
- **Autostart**: VoIP, Hotspot Helper and the widget back each other up to run the startup sequence after a restart.
- **Keep Alive**: Reopens apps opened in the background if they quit.
- **Auto Jailbreak**: Inject the plugin into your jailbreak app with TrollFools to jailbreak again after each restart.
- **Tools**: Restart Device, Restart Userspace, and Manage Hotspot Helper.
- **Startup History** and **Troubleshooting**.

If your iPhone has a passcode, unlock it after restarting. AutoRun can’t enter or bypass it.

## AutoRun Lite

For devices without TrollStore.

- iOS 16.4 to 27.x
- Sign it with your own developer certificate. The provisioning profile must include a valid App Group.
- Autostart: the widget on iOS 16, 17 and 18; VoIP as well on iOS 26 and 27.
- Sandbox access is based on [worse_query](https://github.com/forcequitOS/worse_query) and [hotd0g](https://github.com/lostfnm/hotd0g).
