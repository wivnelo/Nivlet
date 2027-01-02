# Nivlet 3.0.1 · Build 76

macOS 13.0+ · Apple Silicon (arm64) only · Developer ID signed and Apple notarized.

## 简体中文

修复系统的“默认网页浏览器”列表里没有 Nivlet 的问题。

- 3.0.0 接管网页链接后，系统设置的列表里仍找不到 Nivlet，并显示成 Safari 等其他浏览器。现在 Nivlet 会正常列出。
- 浏览器分流新增支持本地 `.xhtml` 和 `.xht` 文件，与 `.html` 一样按规则打开。升级后，这类文件可能改由 Nivlet 打开。

设置、剪贴板历史和系统权限会保留。

## English

Fixes Nivlet missing from the Default web browser list in System Settings.

- With 3.0.0 handling web links, the list still left Nivlet out and showed another browser, such as Safari, as the default. Nivlet is now listed.
- Browser routing also opens local `.xhtml` and `.xht` files, by the same rules as `.html`. After the update, macOS may open these files with Nivlet.

Settings, clipboard history and system permissions are kept.

## Downloads / 下载

Choose either the DMG or ZIP. Both contain the same signed, stapled Build 76 app. Use the `.sha256` attachment to verify downloads. Version 1.0.8 / Build 55 remains the final Intel release; historical assets are retained.

## Verification / 验证

The core, settings page, app runtime, updater and text recognition tests and the privacy scan passed. The app and DMG passed notarization, stapling and Gatekeeper checks; all embedded Mach-O files are arm64. On one Apple Silicon Mac running macOS 27.3, Build 76 replaced Build 75: settings, clipboard history, permissions and the http and https defaults were unchanged, and rebuilding the browser menu with the system's own component and conditions listed Nivlet as the selected browser.

The System Settings window itself, an in-app update to Build 76, other Mac/macOS combinations, multi-display capture and Handoff from a real iPhone or iPad have not been claimed as tested.

## Source and artifacts / 源码与产物

3.0.1 is built from [wivnelo/nivlet-swift](https://github.com/wivnelo/nivlet-swift) at `44ce67f22e4d232b348b186bda8e05ce25a80925`; its `main` at `86bc1c4da2a4be8d5051d03b77e8f7083207566a` has the same file tree. The source archives GitHub attaches to this release contain this repository, not the 3.0.1 source.

3.0.1 由 [wivnelo/nivlet-swift](https://github.com/wivnelo/nivlet-swift) 的上述提交构建；GitHub 自动附带的源码压缩包是本仓库内容，不是 3.0.1 源码。

| Asset | SHA-256 |
| --- | --- |
| `Nivlet-3.0.1-build76-arm64.zip` | `5146a0340e924cad7373b654400d09054a4c47d894a1e178cfd2f59d53a2fe43` |
| `Nivlet-3.0.1-build76-arm64.dmg` | `1f8b79e464e7abda8dd3859014d47d649a205de6971ce8d19cf2d24586697298` |

ZIP: 1,298,262 bytes; DMG: 1,928,601 bytes.

[Release](https://github.com/wivnelo/Nivlet/releases/tag/v3.0.1) · [Installation](INSTALLATION.en.md) · [使用指南](USAGE.md)

Public verification: `v3.0.1` resolves to `1403c177a3898c04c0fc70a5df1795d09e09bf09`. All three public attachments were downloaded anonymously and match the accepted artifacts byte for byte; the downloaded app passes strict signing, stapling and Gatekeeper checks, and the ZIP matches the update feed signature. `releases/latest` points to `v3.0.1`.

公开回核：三份附件匿名下载与已验收产物逐字节一致，下载 App 的严格签名、票据与 Gatekeeper 通过，ZIP 与更新源签名相符。正式 tag 对应上述提交，`releases/latest` 指向 `v3.0.1`。
