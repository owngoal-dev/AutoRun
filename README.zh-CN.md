# AutoRun

[now-on-havoc]: https://havoc.app/package/autorun

[<img width="150" src="https://docs.havoc.app/img/badges/get_square.svg" />][now-on-havoc]

让常用的 App 随时就绪。

[English](README.md)

## 兼容性

- iOS 14.0 至 17.0
- 巨魔（TrollStore）

## 功能

- **启动项**：每次 iPhone 重启后，按你设定的顺序打开 App 和 URL、运行快捷指令，并可在其间暂停。
- **自启动**：VoIP、Hotspot Helper 与小组件互为备份，重启后执行启动序列。
- **保活**：后台打开的 App 退出后自动重新拉起。
- **自动越狱**：用 TrollFools 把插件注入越狱 App，每次重启后自动重新越狱。
- **工具**：重启设备、重启用户空间、管理 Hotspot Helper。
- **启动记录**与**问题诊断**。

如果 iPhone 设有锁屏密码，重启后请手动解锁。AutoRun 无法输入或绕过锁屏密码。

## AutoRun Lite

适用于没有巨魔的设备。

- iOS 16.4 至 27.x
- 需要用你自己的开发者证书签名，描述文件中须包含有效的 App Group。
- 自启动：iOS 16、17、18 支持小组件；iOS 26、27 另外支持 VoIP。
- 沙盒访问参考了 [worse_query](https://github.com/forcequitOS/worse_query) 与 [hotd0g](https://github.com/lostfnm/hotd0g)。

## 致谢

AutoRun：

- [TrollStore](https://github.com/opa334/TrollStore)，作者 Lars Fröder（[@opa334](https://github.com/opa334)）：安装与特权辅助程序
- [RebootTools](https://github.com/DevelopCubeLab/RebootTools)，作者 [@DevelopCubeLab](https://github.com/DevelopCubeLab)：重启设备与用户空间（Apache 2.0）

AutoRun Lite：

- [hotd0g](https://github.com/lostfnm/hotd0g)，作者 lost（[@lostfnm](https://github.com/lostfnm)）：沙盒访问技术
- [worse_query](https://github.com/forcequitOS/worse_query)，作者 Taj（[@forcequitOS](https://github.com/forcequitOS)）：沙盒访问技术
- [Facet](https://github.com/huami1314/Facet)，作者 huami（[@huami1314](https://github.com/huami1314)）：沙盒访问参考

两者共用：

- [SDWebImage](https://github.com/SDWebImage/SDWebImage)，作者 SDWebImage 团队：App Store 图标（MIT）
