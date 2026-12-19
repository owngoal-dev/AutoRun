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

AutoRun Lite is a free edition of AutoRun for devices without TrollStore.

|  | AutoRun | AutoRun Lite |
| --- | --- | --- |
| Price | Paid, on Havoc | Free |
| iOS | 14.0 to 17.0 | 16.4 to 27.x |
| Install | TrollStore | Sign it with your own developer certificate. The provisioning profile must include a valid App Group. |
| Autostart | VoIP, Hotspot Helper and the widget | iOS 16, 17 and 18: the widget<br>iOS 26 and 27: the widget and VoIP |
| Startup items | Open apps and URLs, run shortcuts, pause | Same |
| Keep Alive | ✓ | ✓ |
| Auto Jailbreak | ✓ | ✓ |
| Restart Device and Restart Userspace | ✓ | – |
| Manage Hotspot Helper | ✓ | – |

### Re-signing

We recommend re-signing AutoRun Lite with [LCSign](https://sign.lc/install).

## Privacy

See the [Privacy Policy](PRIVACY.md).

## Credits

AutoRun:

- [TrollStore](https://github.com/opa334/TrollStore) by Lars Fröder ([@opa334](https://github.com/opa334)): installation and privileged helpers
- [RebootTools](https://github.com/DevelopCubeLab/RebootTools) by [@DevelopCubeLab](https://github.com/DevelopCubeLab): device and userspace restart (Apache 2.0)

AutoRun Lite:

- [hotd0g](https://github.com/lostfnm/hotd0g) by lost ([@lostfnm](https://github.com/lostfnm)): sandbox access technique
- [worse_query](https://github.com/forcequitOS/worse_query) by Taj ([@forcequitOS](https://github.com/forcequitOS)): sandbox access technique
- [Facet](https://github.com/huami1314/Facet) by huami ([@huami1314](https://github.com/huami1314)): sandbox access reference
- [WQFiles](https://github.com/kolbicz/WQFiles) by Christoph Kolbicz ([@kolbicz](https://github.com/kolbicz)): sandbox access and LaunchServices reference
- [SDWebImage](https://github.com/SDWebImage/SDWebImage) by the SDWebImage team: App Store icons (MIT)

hotd0g, worse_query, Facet and WQFiles are licensed under GPLv3. AutoRun Lite doesn’t use their code: it reimplements their techniques in a clean-room rewrite, so it isn’t open source.
