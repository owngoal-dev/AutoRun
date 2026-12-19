# AutoRun

[now-on-havoc]: https://havoc.app/package/autorun

[<img width="150" src="https://docs.havoc.app/img/badges/get_square.svg" />][now-on-havoc]

让常用的 App 随时就绪。

每次 iPhone 重启后，AutoRun 按你设定的顺序打开 App 和 URL、运行快捷指令，还能让你离不开的 App 在后台一直保持运行。

[English](README.md)

## 兼容性

- iOS 14.0 至 17.0
- 通过巨魔（TrollStore）安装

## 启动项

最多可添加 100 个启动项，iPhone 启动后按顺序执行：

- **打开 App**：打开一个 App。打开“后台打开”后，App 在后台启动，不会切到前台。
- **打开 URL**：打开一个 URL，需包含 scheme，例如 `https://` 或 `shortcuts://`。
- **运行快捷指令**：运行你的一条快捷指令。
- **暂停**：在两个启动项之间等待，最长 60 秒。

可以选择某个启动项失败时继续执行还是停止。随时轻点“运行”，即可手动执行整个启动序列。

## 自启动

重启后，AutoRun 会在 5 分钟内自动执行一次启动序列，每次开机最多一次。多种启动方式互为备份，至少要保留一种：

- **VoIP**：重启后触发。
- **Hotspot Helper**：iPhone 连接 Wi-Fi 时触发。
- **小组件**：AutoRun 小组件刷新时触发。请把小组件保留在主屏幕上。

iOS 的调度仍可能让某种启动方式没有触发，所以多种方式一起工作。

如果 iPhone 设有锁屏密码，请在重启后尽快解锁。AutoRun 无法输入或绕过你的锁屏密码。

## 后台保活

让重要的 App 在启动之后也一直运行。对以后台方式打开的 App 打开“保活”：AutoRun 大约每 15 分钟检查一次，App 退出后会重新把它拉起。

## 自动越狱

当启动项是 Relaxin.app、Dopamine.app、Taurine.app 或 unc0ver.app 时，AutoRun 提供自动越狱插件。用 TrollFools 或类似工具把插件注入越狱 App，每次重启后 iPhone 就会自动重新越狱。

## 工具

- **重启设备**：重新启动 iPhone。已启用的启动项可能在重启后执行。
- **重启用户空间**：关闭所有 App 并重新加载系统服务。本次开机已执行过的启动项不会再次执行。
- **管理 Hotspot Helper**：把声明了 Hotspot Helper 的巨魔 App 导入 AutoRun。导入后会关闭该 App 自身的 Hotspot Helper，并把它添加为后台启动项。更新该 App 可能会恢复它的 Hotspot Helper。

## 启动记录与问题诊断

- **启动记录**保留最近 30 次执行，以及每个启动项的结果。
- **问题诊断**显示 iPhone 上哪些执行能力和启动方式可用，以及本次开机发生的事件。

## 购买

AutoRun 在 [Havoc][now-on-havoc] 上架销售。在 AutoRun 中选择“通过 Havoc 登录”即可验证购买。如果已经购买却没被认出来，请用购买时使用的 Havoc 账户登录后再试一次。还不行的话，请通过 Havoc 页面上的联系方式找我们。

## 隐私

- 验证购买时会把这台设备的标识和型号发送给 Havoc。
- “显示 App Store 图标”默认关闭。打开后，AutoRun 会根据 App 的 Bundle ID 和你所在的地区，从 Apple 下载缺失的 App 图标。
