# 开发与构建

当前正式基准见 [BASELINE](../BASELINE.md)，macOS 13+，仅 Apple Silicon（arm64）。发行门槛见 [分发流程](DISTRIBUTION.md)。[1.0.8 / Build 55](https://github.com/wivnelo/Nivlet/releases/tag/v1.0.8) 是最后一个 Intel 版本；历史资产保留，后续停止 Intel 构建、发行与支持。

1.0.9 / Build 56 是未发布的历史候选；其构建、签名、公证和本机测试记录仅对应当时的产物。2.0.1 / Build 61 已完成独立的最终包验收；后续构建仍须重新验证，不能沿用旧包结论。

## 隔离 Release 构建

使用完整 Xcode、Python 3、固定 Runtime 与 Sparkle 2.10.0。首次使用 `sh scripts/fetch-runtime.sh` 准备 Runtime，已有目录不自动覆盖。不要为发行自动升级依赖。

Release 入口先检查当前仓库与 Git author/committer，再把源码和依赖复制到新的中性临时目录构建，避免复用个人目录的对象文件。仅将 App 和匹配 dSYM 复制回指定输出目录；已有输出拒绝覆盖。

```sh
python3 tests/privacy.py
python3 scripts/check-privacy.py --repo .
version=$(cat VERSION); build=<新 Build>
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer NIVLET_ARCH=arm64 NIVLET_BUILD_NUMBER=$build NIVLET_DERIVED_DATA_PATH="$PWD/build/release-$version-build$build/arm64/DerivedData" sh scripts/build-release.sh
```

构建不会自动安装。正式签名、公证、ZIP/DMG 和更新源使用 [DISTRIBUTION](DISTRIBUTION.md) 的后续流程；`scripts/package-local.sh` 只生成本地验证包，不表示公证发行。

## 架构与体积

- 本次及后续正式包只构建 arm64。主程序、system-probe 和全部内嵌 Mach-O 必须具有且仅保留 arm64 切片；缺少切片时停止。
- Release 主程序去除调试符号前，必须验证外部 dSYM 的 UUID 匹配；保留导出符号。dSYM 不进入 ZIP/DMG。
- 发行副本在签名前裁剪明确的框架开发 Headers、PrivateHeaders、Modules 及对应顶层符号链接，保留运行库、Resources、版本链接、XPC、更新器和许可证。源码依赖保持完整。
- 关于页 PNG 使用 160 × 160 资源；品牌图、Dock 和菜单栏资源保持原样。不为缩小体积删除 Nivlet 的功能。
- `scripts/trim-runtime.py` 在签名前移除 Nivlet 无法访问的 Hammerspoon 扩展（相机、定位、语音、HID/USB/MIDI、IPC 与 `hs` 命令行、HTTP 服务器、文档浏览器等），并把 API 文档 `docs.json`/`lua.json` 清空为 `[]`（核心启动时会把 `docs.json` 路径传给 Lua，文件必须存在），共约 16.3 MB。动态加载的 network、window 子模块及其依赖（spaces、spaces.watcher、plist、redshift）保留。只删除脚本中明确列出的路径，任一路径缺失或剩余 Mach-O 链接被删 dylib 即停止；未列出的模块一律保留。`tests/runtime_trim.py` 确保 Toolkit 不引用被删模块。新增 Toolkit 功能需用到被删模块时，先从列表移除再使用。
- 最终体积以同架构 ZIP 与 App 实测比较为准；停止打 Intel 包与单个 ARM 包的压缩收益分别说明。

## 截图辅助程序

- `Native/capture/*.swift` 编译为 `Toolkit/capture-helper`，与 `system-probe` 一样由 `scripts/build-dev.sh` 生成，签名脚本会自动发现并签名。不改 Hammerspoon 运行时补丁。
- `Toolkit/modules/capture.lua` 在截图模块开启时启动它并保持常驻，以便按键后约 80 ms 显示冻结画面；关闭模块或退出 Nivlet 时通过关闭标准输入让它退出。协议为每行一个 JSON：命令 `config` / `capture` / `quit`，事件 `ready` / `shown` / `copied` / `saved` / `color` / `cancelled` / `permission` / `error`。
- 屏幕录制权限归属 Nivlet（辅助程序由 Nivlet 启动）。未授权时辅助程序请求一次授权后退出，下次按键由 Lua 重新启动。
- 复制时写入 PNG 和标记类型 `dev.nivlet.capture`，剪贴板历史据此把图片标为截图来源；TIFF 只在粘贴方请求时生成。
- 识别文字与二维码用系统 Vision 在本机完成，识别对象是带标注的导出图，马赛克和涂黑下的文字不会被识别出来。文字识别只用精确模式（快速模式会把中日文识别成乱码）。每个新编译的可执行文件第一次文字识别约需 30 秒（系统为它准备模型），之后约 0.3 秒；辅助程序启动后，若本版本尚未预热，会以低优先级启动一次性子进程 `capture-helper --prewarm` 完成预热后退出，并在 `~/Library/Caches/dev.local.DesktopToolkit/` 记录标记；常驻进程因此保持约 9 MB，模型只在真正识别时载入（约 40 MB）。面板在等待超过 1.5 秒时提示“首次使用需要准备识别模型”。
- 自检：`swiftc -D NIVLET_SELFTEST …` 编译的测试版支持 `{"cmd":"selftest","path":…}`，自动选区、画出每种标注并导出 PNG，用来核对渲染；正式构建不包含这段代码。

## 应用与菜单栏图标

- 应用图标源文件为 `assets/nivlet-icon.png`（1254 × 1254，带透明通道）。构建时 `scripts/prepare-icon.py` 用 `sips` 生成 AppIcon 各尺寸，`scripts/build-dev.sh` 另生成 160 px 的 `Toolkit/nivlet-icon.png` 供设置窗口与“关于”页使用。
- 当前图标为石墨灰底板配柔和青蓝色的折带 N：由此前蓝色图标（`b90166a` 中的同名文件）经色调映射生成，底板转为石墨灰，N 保留约 45% 饱和度的原色。
- 官网图标 `docs/assets/nivlet-icon.webp`（512 px）与 `docs/assets/favicon.png`（64 px）均从同一源文件缩放；README 直接引用源文件。
- 菜单栏图标 `Toolkit/assets/nivlet-menu.svg` / `.png`（18 pt，72 px 模板图，纯黑加透明）与应用图标同为折带造型，斜带与竖笔间留细缝表现折叠；由系统按深浅色着色，不随应用图标换色。
- 更换图标后需重新生成截图与 GIF（见[公开截图](SCREENSHOTS.md)），以免媒体中仍显示旧图标。

## DMG 安装窗口

- 正式 DMG 打开后是定制的 Finder 窗口：660 × 400 pt，青蓝中间调背景，左侧 Nivlet、右侧“应用程序”快捷方式，中间弧形箭头和“拖到‘应用程序’即可安装”的中英提示；隐藏工具栏、侧栏、路径栏与状态栏，图标 128 pt。
- 设计资源在 `assets/dmg/`：`background.svg` 为背景源文件，`background.tiff` 含 660 × 400 与 1320 × 800 两档（由无头 Chrome 按 1x、2x 渲染后用 `tiffutil -cathidpicheck` 合成），`dmg-settings.py` 为窗口与图标坐标。改背景箭头位置时须同步图标坐标。
- 背景取中间亮度：Finder 图标下的文件名在浅色模式为黑字、深色模式为白字且不可更改，两者在此背景上都可读。
- `scripts/make-dmg.py` 调用 [dmgbuild](https://pypi.org/project/dmgbuild/) 写入窗口布局（不需要脚本控制 Finder），随后只读挂载复验 `.DS_Store`、背景、`Applications` 链接与 App 严格签名。dmgbuild 版本固定在 `scripts/requirements-dmg.txt`，安装到被忽略的 `build/dmg-venv`：

```sh
python3 -m venv build/dmg-venv && build/dmg-venv/bin/pip install -r scripts/requirements-dmg.txt
```

- 不要设置 dmgbuild 的 `hide_extensions`：它会在 App 包上写 Finder 信息，导致 `codesign --verify --strict` 失败。
- `scripts/package-local.sh` 的本地 ad-hoc 包仍用普通 `hdiutil` 窗口并附说明文本，不使用此设计。

## 回归与隐私检查

```sh
sh scripts/check-runtime.sh
sh scripts/run-tests.sh
git diff --check
```

`run-tests.sh` 运行全部 Lua、Python（`updates.py` 需发行产物，单独运行）、非 UI 的 JS 测试和隐私扫描。`check-runtime.sh` 按 `patches/series` 在临时工作树重建运行时并与 `vendor/hammerspoon` 比对；不一致时 `build-dev.sh` 停止，需移走旧目录后重新运行 `scripts/fetch-runtime.sh`。补丁顺序只在 `patches/series` 维护。GitHub Actions（`.github/workflows/tests.yml`）在每次推送和 PR 时重建运行时并运行上述测试及四语言 × 深浅色设置页 UI 回归。只改文档时跳过它，改由 `docs.yml` 在 Linux 上检查版本引用和隐私；两个文件中的文档路径须保持一致。

原生文件路径探针只处理隔离测试文件，不打开用户文件或修改默认应用。UI 回归应使用合成配置，实机测试不得覆盖用户草稿。完整验收状态按最终候选记录，不能把旧包或其他架构的结果用于本次。

构建、打包与 feed 生成均检查个人 home 路径、常见凭据和敏感文件，失败只输出文件与问题类型。仅精确放行已核对的 Runtime 文档示例路径；这不替代截图检查、完整历史审计或未知凭据识别。公证和更新私钥留 Keychain。

## 历史 Intel 构建示例（不用于后续发行）

以下记录保留历史构建命令，不表示 2.0.0 继续支持 Intel。

Intel 本地候选包沿用 1.0.0 功能，使用 Build 33，要求 macOS 13.0+；与已发布 Build 32 arm64 包分开，不能视为已经在 Intel 真机通过验收。

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer NIVLET_ARCH=x86_64 NIVLET_BUILD_NUMBER=33 NIVLET_DERIVED_DATA_PATH="$PWD/build/intel-1.0.0-build33/DerivedData" sh scripts/build-release.sh
NIVLET_BUILD_CONFIGURATION=Release NIVLET_DERIVED_DATA_PATH="$PWD/build/intel-1.0.0-build33/DerivedData" sh scripts/package-local.sh
```


以上为 1.0.0 / Build 33 历史证据。1.0.8 / Build 55 是最后 Intel 发行；后续新 feed 仅含受 arm64 硬件限制的项。
