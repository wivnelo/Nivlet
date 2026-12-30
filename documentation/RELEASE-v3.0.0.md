# Nivlet 3.0.0 · Build 75

macOS 13.0+ · Apple Silicon (arm64) only · Developer ID signed and Apple notarized.

## 简体中文

Nivlet 改用 Swift 原生重写，不再内置 Hammerspoon 和 Lua。功能、设置项和快捷键与 2.1.3 保持一致。

- 体积更小：ZIP 从 8.2 MB 减到 1.3 MB，安装后从约 25.5 MB 减到约 3 MB。
- 从 2.1.3 可以直接升级，设置、剪贴板历史和系统权限会保留。
- “文件”和“帮助”菜单中有四项改用系统功能：“重新载入配置”会重新打开 Nivlet，“打开配置文件”在访达中显示设置文件，“控制台”打开系统的控制台，“Nivlet 帮助”打开官网。
- 启动时按住 ⌘⌥ 的重置提示支持四种语言，并注明会同时清空剪贴板历史。

## English

Nivlet is now a native Swift app and no longer embeds Hammerspoon and Lua. Features, settings and shortcuts match 2.1.3.

- Smaller: the ZIP goes from 8.2 MB to 1.3 MB, and the installed app from about 25.5 MB to about 3 MB.
- Upgrade directly from 2.1.3. Settings, clipboard history and system permissions are kept.
- Four File and Help commands now use system features: Reload Config reopens Nivlet, Open Config shows the settings file in Finder, Console opens the macOS Console, and Nivlet Help opens the website.
- The reset prompt shown when you hold Command and Option at launch is available in four languages, and says that the clipboard history is cleared too.

## Downloads / 下载

Choose either the DMG or ZIP. Both contain the same signed, stapled Build 75 app. Use the `.sha256` attachment to verify downloads. Version 1.0.8 / Build 55 remains the final Intel release; historical assets are retained.

## Verification / 验证

The core, settings page, updater and app runtime tests and the privacy scan passed. The app and DMG passed notarization, stapling and Gatekeeper checks; all embedded Mach-O files are arm64. An in-app update from 2.1.3 to a 3.0.0 candidate (Build 71) was completed on one Apple Silicon Mac running macOS 27.3 and kept settings, clipboard history and permissions. Build 75 was then installed on the same Mac by replacing the app.

Other Mac/macOS combinations, multi-display capture, Handoff from a real iPhone or iPad, and an in-app update directly from 2.1.3 to Build 75 have not been claimed as tested.

## Source and artifacts / 源码与产物

3.0.0 is built from [wivnelo/nivlet-swift](https://github.com/wivnelo/nivlet-swift) at `359cbef8ec40f16a735c7871f03c2f428128a5a0`; its `main` at `d0d9454b0d421b975bf209cba5a0343f849a431c` has the same file tree. This repository keeps the 2.x source, the website, the update feed and the releases. The source archives GitHub attaches to this release contain this repository, not the 3.0.0 source.

3.0.0 由 [wivnelo/nivlet-swift](https://github.com/wivnelo/nivlet-swift) 的上述提交构建。本仓库保留 2.x 源码、官网、更新源和各版本下载；GitHub 自动附带的源码压缩包是本仓库内容，不是 3.0.0 源码。

| Asset | SHA-256 |
| --- | --- |
| `Nivlet-3.0.0-build75-arm64.zip` | `f3b88dd911e5b907784c77be38f7d439d07caa79bd9b85966ccf8ba49f877572` |
| `Nivlet-3.0.0-build75-arm64.dmg` | `39a97ff52f50c82cf56df28b6299d6ed9f4780c7a97e27e3ba311adf10339f01` |

ZIP: 1,298,160 bytes (2.1.3: 8,195,393); DMG: 1,928,808 bytes (2.1.3: 9,371,355).

[Release](https://github.com/wivnelo/Nivlet/releases/tag/v3.0.0) · [Installation](INSTALLATION.en.md) · [使用指南](USAGE.md)

Public verification: `v3.0.0` resolves to `33965e0c6dcf83c32a731487cac91693303f5280`. All three public attachments were downloaded anonymously and match the accepted artifacts byte for byte; the downloaded app passes strict signing, stapling and Gatekeeper checks, and the ZIP matches the update feed signature. `releases/latest` points to `v3.0.0`.

公开回核：三份附件匿名下载与已验收产物逐字节一致，下载 App 的严格签名、票据与 Gatekeeper 通过，ZIP 与更新源签名相符。正式 tag 对应上述提交，`releases/latest` 指向 `v3.0.0`。
