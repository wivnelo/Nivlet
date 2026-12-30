# Nivlet 会话交接 · 2026-12-30

## 当前状态 · 3.0.0 / Build 75

Swift 原生重写版。后续开发、构建、测试与打包都在 [wivnelo/nivlet-swift](https://github.com/wivnelo/nivlet-swift)；本仓库只再更新官网、更新源、版本说明和下载。范围与公开资产见 [BASELINE](BASELINE.md) 和 [3.0.0 版本说明](documentation/RELEASE-v3.0.0.md)。

- 更新源由 nivlet-swift 的 `scripts/update-feed.py` 生成并签名，再提交到这里的 `docs/appcast.xml`。
- 停止推送某个版本时，把 `docs/appcast.xml` 恢复为上一版；已升级的 Mac 不会自动降级，需发布更高 Build 的修复版。
- 本仓库的 `VERSION`、测试和构建脚本对应 2.x，不用于 3.0.0。

## 历史 · 2.1.3 / Build 70

截图交互补丁版，不新增功能。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.1.3 版本说明](documentation/RELEASE-v2.1.3.md)。产品源码 `7c226c9`，仅 Apple Silicon；包含 2.1.2 的文字识别重试。

- 选区外的鼠标按下记为 `Drag.outside(start:reselect:)`：松开即 `cancel()`；拖动超过 4 pt 且无标注、无工具时改为重新框选，否则忽略；正在编辑文字时只提交文字。识别面板打开时同样直接退出。
- `Toolbar`、`PropertyBar`、`ResultPanel` 吞掉空白处的 `mouseDown`，避免点击穿透到浮层。二维码结果行为“打开链接（网址）· 复制 · 复制并关闭”，回车复制第一条并关闭；面板宽度 360。
- 自测版新增 `selftest-codes`（渲染二维码面板为 PNG），`selftest-clicks` 改为验证拖动重新框选、工具栏空白不影响、外部单击退出。Playwright 装在 `/tmp/claude-501/pw`，重启后需按发版 skill 重新安装。
- 发版前先 `git fetch` 并核对 GitHub 最新 Release 与 `VERSION`：本次曾误用已被另一会话发布的 2.1.2 / Build 69，未推送前已撤回。

## 历史 · 2.1.2 / Build 69

截图文字识别修复版，不新增功能。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.1.2 版本说明](documentation/RELEASE-v2.1.2.md)。产品源码 `4adffef`，仅 Apple Silicon。

- 现象：常驻 `capture-helper` 运行约 9 小时后，`VNRecognizeTextRequest` 每次立即抛错且不写系统日志，重启即恢复；同机同屏（Dell U2725QE，Display P3）的独立进程截屏加识别正常，排除系统与图像格式。根因未查明；失效时助手占用约 350 MB（峰值 870 MB），可作为后续线索。
- 修复：`Recognition.text` 失败后调用 `linesInFreshProcess`，以 `--recognize <界面语言>` 启动自身，PNG 走标准输入、JSON 行走标准输出；失败细节以 `recognitionError` 事件交给 `capture.lua` 打印到日志。二维码识别（`Recognition.codes`）未加同样的重试。
- 下次再出现时，在 Nivlet 日志里查 `Nivlet capture recognition error`，即可拿到原始 Vision 错误。

## 历史 · 2.1.1 / Build 68

翻译提速与卡片重排的补丁版，不新增功能。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.1.1 版本说明](documentation/RELEASE-v2.1.1.md)。产品源码 `9667db6`，仅 Apple Silicon。

- `Native/capture/TranslationPlan.swift`：合并折行、按权重截断（拉丁字符 1、中日韩 3，上限 600）、首句单独成段；`tests/translation_plan.py` 编译并运行 `tests/translation_plan.swift`。
- `SystemTranslator`：语言对可用性只查一次，翻译后 50 秒内每 4 秒翻译一个字母保持模型加载，之后停止；启动预热已删除。调研数据：系统翻译模型空闲约 5–8 秒卸载，冷启动 1.3–1.75 秒，热 0.36 秒，并行无收益。
- 翻译卡片分为顶部栏、内容区（原文浅色底块、译文可滚动）和底部操作栏；自测版（`-D NIVLET_SELFTEST`）有 `selftest-card` 命令把卡片渲染成 PNG，用于逐语言、深浅色检查。
- 通用规则（`011_Codes/AGENTS.md`）新增“代码不写注释”。发版及发布后收尾（官网、README、媒体、本机正式版、知识库、清理）见本机 skill `nivlet-release`。

## 历史 · 2.1.0 / Build 67

功能版：截图（C3 S1 及贴图）与系统翻译（C6 T1、T2）随本版发布，并做了一轮速度与内存优化。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.1.0 版本说明](documentation/RELEASE-v2.1.0.md)。产品源码 `7e2577f`，仅 Apple Silicon。

- 原生辅助程序 `Native/capture`（Swift，`scripts/build-dev.sh` 编译为 `Toolkit/capture-helper`）由 `Toolkit/modules/capture.lua` 按需启动并经标准输入输出 JSON 通信，截图与翻译共用；首次文字识别的模型准备在一次性 `--prewarm` 子进程中完成。说明见 [开发与构建](documentation/DEVELOPMENT.md) 和 [CAPTURE-S0](documentation/CAPTURE-S0.md)、[TRANSLATE-T0](documentation/TRANSLATE-T0.md)。
- 剪贴板图片：只在写入历史文件前持有原图；菜单与设置页使用历史文件旁的 `.preview.png` 小图，记录保存尺寸与指纹；启动后空闲时分批准备图标、缩略图与菜单文字。
- 性能排查：启动时设置 `NIVLET_PROFILE=<文件>`（`open --env ... -a /Applications/Nivlet.app`）会记录启动、菜单与设置窗口各步耗时；默认关闭、无开销。Hammerspoon 计时器须保留引用，否则可能被回收而不触发。
- 未做：S2（椭圆、荧光笔、序号、重复上次区域、延时等）、T3（原位显示译文）；macOS 15–25 的翻译路径与多显示器截图未实测。发版流程见本机 skill `nivlet-release`。

## 历史 · 2.0.6 / Build 66

安装体验更新版，App 功能不变。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.0.6 版本说明](documentation/RELEASE-v2.0.6.md)。产品源码 `386f844`，仅 Apple Silicon。正式 DMG 由 `scripts/make-dmg.py` 生成定制安装窗口，依赖固定版本的 dmgbuild（`scripts/requirements-dmg.txt`，装在 `build/dmg-venv`），`sign-notarize.py` 缺少时在预检阶段停止；设计与注意事项见 [开发与构建](documentation/DEVELOPMENT.md) 的“DMG 安装窗口”。本地 ad-hoc 包仍为普通窗口。发版流程见本机 skill `nivlet-release`。

## 历史 · 2.0.5 / Build 65

图标更新版，功能不变。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.0.5 版本说明](documentation/RELEASE-v2.0.5.md)。产品源码 `2a60c55`，仅 Apple Silicon。应用图标为石墨灰底板配柔和青蓝色折带 N，由旧蓝色图标色调映射生成；菜单栏模板图标重绘为同款折带。图标来源与更换步骤见 [开发与构建](documentation/DEVELOPMENT.md) 的“应用与菜单栏图标”，截图与 GIF 重新生成方式见 [公开截图](documentation/SCREENSHOTS.md)。官网 `docs/` 重做为简洁风格，首屏按语言嵌入演示 GIF，样式与脚本带内容哈希避免缓存错配。发版流程见本机 skill `nivlet-release`。

## 历史 · 2.0.4 / Build 64

分流兜底修复版，功能不变。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.0.4 版本说明](documentation/RELEASE-v2.0.4.md)。产品源码 `b0c64e7`，仅 Apple Silicon。`browser.resolve()` 保持严格解析，兜底只在 `browser.open()`：解析被拒的 HTTP / HTTPS 链接不匹配规则，直接交给默认打开浏览器。运行时、补丁（10 个）与裁剪清单同 2.0.3。发版流程见本机 skill `nivlet-release`，CI 为 `.github/workflows/tests.yml`。同次审阅提出但未实施的建议（剪贴板文字与图片并存时的取舍、系统探针常驻化、设置页回传瘦身等）未进入代码；其中“文字优先”的剪贴板改动已按用户决定回滚。

## 历史 · 2.0.3 / Build 63

运行时瘦身版，功能不变。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.0.3 版本说明](documentation/RELEASE-v2.0.3.md)。产品源码 `bc13904`，仅 Apple Silicon。补丁顺序只在 `patches/series`（10 个）；`scripts/check-runtime.sh` 在构建前比对 vendor，`scripts/trim-runtime.py` 按明确清单裁剪，`docs.json` 必须保留为 `[]`。发版流程见本机 skill `nivlet-release`，CI 为 `.github/workflows/tests.yml`。P2（常驻采集进程）实测总 CPU 未降低，已放弃，代码保留在 `backup/p2-streaming-probe` 分支。

## 历史 · 2.0.2 / Build 62

性能优化版，无新功能。范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.0.2 版本说明](documentation/RELEASE-v2.0.2.md)。产品源码 `b9db871`，仅 Apple Silicon。本地 `vendor/hammerspoon` 曾落后于当前补丁，本次正式包在中性临时目录按 `fetch-runtime.sh` 重建运行时后构建；下次构建前先核对或重建 vendor。

## 历史 · 2.0.1 / Build 61

当前范围、源码、验证与公开资产见 [BASELINE](BASELINE.md) 和 [2.0.1 版本说明](documentation/RELEASE-v2.0.1.md)。产品源码 `9ddcbf9`，仅 Apple Silicon；本次不改变 2.0.0 已确认的其他功能。知识库另行同步，不复制内部测试记录或用户数据。

## 历史 · 2.0.0 / Build 57 已正式发布

- 最终产品源码冻结于 `9c96dc0955198270d48e6dbc6ec1346acb835b3d`，输出 `build/release-2.0.0-build57-r2/`。仅支持 Apple Silicon（arm64）、macOS 13.0+；[v1.0.8 / Build 55](https://github.com/wivnelo/Nivlet/releases/tag/v1.0.8) 是最后 Intel 版本，历史资产保留。
- 构建、26 源资源、101 arm64 Mach-O、四语菜单、dSYM/权限、Developer ID 签名、App/DMG Apple 公证、票据/Gatekeeper、ZIP 和只读挂载 DMG 核对通过。App submission `015a8cae-4ae5-49d2-9993-560bff521959`；DMG submission `dea1bf91-5951-4e20-922c-1c3e25041229`。实际大小与 SHA-256 见 VALIDATION 顶部及本轮 `final-asset-review.json`。
- 本地更新签名、篡改拒绝与 Intel 不匹配检查通过；发行说明已去 DRAFT，线上 feed 与公开 ZIP 的版本、签名及架构限制已回核。本轮未执行 Sparkle 实际安装。**GitHub v2.0.0 已正式发布并完成公开下载回核**；tag 为 `9937af75694e2784815f23ce5c01e34690f15984`，产品源码保持 `9c96dc0`。三份公开附件 SHA-256 与最终产物一致，下载 App 的严格签名/Gatekeeper 通过，旧版全部附件保持原样。线上 arm64 appcast、Pages 与新版媒体均已核验通过；知识库维护另行同步并记录。
- 普通注释清理为 295 条、占用 296 行；13 条 shebang、25 条 Python docstring、1 条测试边界和 2 条原生工具文档保留，第三方、法律声明、指令与字面量不动。独立审阅和等价验证通过；7 文件 vendor 同步无 reset。四语言 × 深浅色 UI **256/256**、Lua 33 项及 Python 12 个入口通过。证据在 `build/comment-audit/`。
- 不再接管 App。最终包静态等价审阅通过，沿用历史原生验收时保留 `97cc58f` HTML、`32d3395` UI/保存/预览与用户人工菜单关闭复测的来源；不声称新包进行了全部真机验收。历史失败和测试偏好恢复事实保持。
- 当前文档记录正式 Release 与公开下载回核通过；官网源文件两个主下载入口已指向 v2.0.0，Intel v1.0.8 入口保留。线上官网、16 张 JPG、两份 GIF 与 appcast 已逐字节回核，共 22 个文件一致；README 媒体仍为合成数据和模拟原生回执的前端演示。

## 历史未发布候选 1.0.9 / Build 56：菜单调查与用户复测

- **2026-11-02 最新用户人工复测**：用户手工关闭所有共享并退出、重开 Nivlet 后，菜单栏入口和快捷键入口均可由 Esc 或外部点击正常关闭。此次菜单阻断解除；这不是自动化验证，也不扩展为其他菜单场景或完整原生回归。证据支持远程控制/共享状态干扰的判断，尚未定位具体组件或机制。不新增菜单代码补丁，不接管 App；主任务继续核对产品源码、包及安装与 `32d3395` 一致，并完成其余发布门槛。
- 历史失败反馈：实体 ⌘⇧V 能打开剪贴板菜单，但 Esc 和外部点击不能正常关闭，用户报告只有选择条目才会消失；随后补充菜单栏入口同样有问题。两张截图已实际查看，分别为系统信息和剪贴板原生菜单。调查期间冻结发布、本机替换、回滚及运行 App 上的试错。反馈后未改产品源码、未再次替换，没有待执行的签名或安装审批。
- 历史只读证据：实际安装 338 个文件／符号链接与 `32d3395` 的已公证 r2 完全一致；新旧 101 个运行二进制路径相同，菜单、事件、快捷键、窗口和 WebView 的代码段一致。自动化附着具有按键和 AppKitDefined 事件过滤能力，但该证据本身不能证明事件被丢弃；SDK 差异也未证明有因果关系。代理未停止监听、用户进程或保活；关闭共享与重开由用户手工完成。
- 继续以原正式版 **1.0.8 / Build 55** 为行为基线，不因环境中的一次异常重构或改变 UI/功能。此前拟定的菜单关闭、Esc 最小修复现不实施；重复按快捷键切换菜单从未实现，本次不新增。复制、粘贴、预览、失焦与生命周期等未在此次用户对照中检查的场景，不据此标为通过。
- 语言/外观测试偏好已全部恢复：两项均跟随系统且保存成功；`build/release-1.0.9-build56-r2/settings-restored-language-test.json` 与 `settings-before-save-test.json` 的 8 项哈希精确一致。文档任务未操作偏好，正式发布仍取决于其余检查完成。

## 历史未发布候选状态 · 2026-11-01

本节取代下方历史记录中的“当前”；历史日期、发行与验收事实原样保留。

- 当前开发候选为 **1.0.9 / Build 56**：八页侧边栏、本地 HTML/HTM、跨页保存全部修改、繁体中文（台湾用语）与日语，以及确定的稳定性修复。香港使用繁中回退，不是独立港式本地化。
- **最新发布顺序**：用户已明确授权所有必要测试通过后直接正式发布 GitHub，不再等待一次看图确认。`32d3395` 的 r2 候选已编译、公证并本地替换运行；原生验收与更新检查仍须完成，不能以发布授权跳过失败或未完成门槛。当前尚未发布，真实进展见 [BASELINE](BASELINE.md)。
- 后续只提供 Apple Silicon（arm64）包；[1.0.8 / Build 55](https://github.com/wivnelo/Nivlet/releases/tag/v1.0.8) 为最后 Intel 版，历史资产保留，不再构建或支持 Intel。没有 Intel 真机测试声明。
- 新 tag 必须指向最终源码提交，不移动 v1.0.8 或覆盖其附件；新 feed 仅包含受 arm64 硬件限制的项。保留 Git author/committer 双 noreply 身份，不覆盖原工作区已有未提交内容。
- 用户新增范围：保存栏正常态 60px；只删主图标开关下说明与剪贴板菜单使用说明折叠区；菜单快捷键改固定 ⌘⇧V 启用开关（新装/缺配置默认开、显式关闭保留、旧自定义仅在实际切换保存时改绑）；移除独立暂停/恢复，仅保留历史记录总开关；图片预览去关闭按钮、Nivlet 窗口内图片框外点击关闭，保留 Esc/焦点/防点穿。隐私排除、复制/Option 粘贴和原有历史保留不变。
- 原生菜单四语言资源跟随 macOS 启动语言，Toolkit 语言偏好不强制 AppKit/Sparkle 即时切换。旧内存暂停状态不能跨进程推断；本机替换前检查，若暂停先关闭历史总开关并保存，显式 legacy paused 字段启动迁移为关闭。
- 不扩系统权限、其他快捷键与业务规则。未知文件/协议不默认交回系统浏览器，避免递归。发行包精简仅限已确认不参与运行的开发文件，实测后记录体积收益。
- **97cc58f 之后的最新界面修改仅在 `Toolkit/settings.html`**：剪贴板总开关改为独立卡片；快捷键显示为 `⌘⇧ + V`，实际绑定与旧配置兼容规则不变；删除用户指定的三处剪贴板说明；移除独立预览按钮，点击缩略图或聚焦后按 Enter / Space 打开预览；修复异步历史刷新后的焦点恢复。记录、保留期限与隐私排除的实际功能不因这些界面改动变化。
- 最新界面修改的 **192 项 UI 检查与独立 4 项回归通过**。r2 已从 `32d3395` 重新构建，App/DMG 的 Apple 公证均 Accepted，票据、Gatekeeper 与严格签名通过；本机已替换并启动，26 项 Toolkit 源资源一致，设置未变化。ZIP 329 个普通文件及 9 个符号链接与签后 App 一致，101 个 Mach-O 均为 arm64，四套原生语言资源和 81 份依赖许可证保留。这些包级证据不代替尚在进行的原生功能验收。
- 原生进展：八页、英文/日语/繁中与深浅色代表页已查看；通用＋系统信息两页从关于页全局保存成功，仅 dirty 两项写入，测试后 8 项偏好精确恢复。设置页图片点击/键盘打开、框内外判断、防点穿和焦点恢复通过。菜单栏和 ⌘⇧V 入口在用户关闭共享、重开 App 后通过 Esc/外部关闭人工复测，以顶部记录限定范围；语言/外观临时值已恢复并通过 8 项哈希复核，r2 本地 HTML 冒烟及更新检查仍未完成。16 张新版截图与两份 28 秒 GIF 已核验；README 明确为真实前端配合合成数据及模拟原生回执，非原生端到端录像。
- 远端只读复核：最新正式版仍为 v1.0.8，v1.0.9 tag/release 不存在，GitHub main 为 `b538e1f`；main 无分支保护或 ruleset 强制检查，仅配置 Pages 部署工作流。当时拟发布 1.0.9 / Build 56；该计划已由用户新的 2.0.0 / Build 57 决定取代。最终提交、tag、feed 与发布由主任务统一执行；`github` 才是 GitHub 远端，`origin` 指向原本地仓库。
- 保活功能目前仅为设计咨询，尚未实现，不属于 1.0.9 的已实现功能或发行范围。


## 历史状态 · 2026-10-29

本节取代下方历史记录中的“当前”，旧记录保留原日期。

- 当前发行与开发基准为 **1.0.8 / Build 55**，于 2026-10-29（Asia/Manila）在既有 GitHub Release v1.0.8 新增六附件；Build 54 附件保留，tag 仍解引用至 `0772475`。
- Shortcuts 和 AppleScript 不再能执行 Lua；localhost、单标签主机名和 IPv6 链接可打开。主 App 使用 `Native/Nivlet.entitlements`。
- 双架构 Developer ID 签名、Apple 公证、附加票据及 Gatekeeper 检查通过。feed 发布于 `338adfb`；`NIVLET_BUILD_NUMBER=55` 更新测试通过。
- 单台 Apple Silicon Mac 经本地测试 feed 完成正式 54 → 55 Sparkle 升级，EdDSA 与安装后 CDHash 核对通过。Intel 无运行环境，仅完成签名、公证、lipo、spctl、stapler 检查。
- 测试机辅助功能需重授，推测与此前 ad-hoc 开发版的 cdhash requirement 有关；正式 54/55 的 designated requirement 相同，但两次 Developer ID 正式发行间的权限延续尚未验证。
- 正式包：`build/release-1.0.8-build55/dist/`；构建使用 `NIVLET_BUILD_NUMBER=55`。后续 PR 观察项：`NSAllowsArbitraryLoads=true`（考虑 `NSAllowsLocalNetworking`）及麦克风请求缺少 audio-input entitlement（54 已存在）。详见 VALIDATION；A15 仍未开始。

## 当前状态 · 2026-10-28

本节取代下方历史记录中的“当前”“等待确认”，旧记录保留原日期。

- 正式版及本机安装元数据均为 **1.0.8 / Build 54**。GitHub Latest 于今日发布，六附件齐全；tag 指向 `0772475`，发布后的 main 为 `6568a6d`（更新 feed 和发行测试）。
- Issue #1 已关闭。`6cfa035` 修复 FinalShell `st` 等无点号 Bundle ID 被拒绝的问题，统一规则保存、前端检查和应用刷新校验。不是尚待诊断的问题。
- 同步前本地 main 与 GitHub main 一致；本地 codex/screenshot 为 main 祖先，落后 27 个提交且无独有提交。远端无该分支，保持原状。
- 本轮重跑全部 Lua、四项相关 JS 和双架构更新测试；复核正式 App 代码签名、App/DMG 公证票据及六附件服务端 digest，全部通过。未将检查扩展为真实升级、回滚、Intel 真机或完整 UI 验收。
- 知识库已迁移为 GitHub 标准 Markdown 工作流，不再依赖 Obsidian；仅更新 Nivlet 项目摘要，保留其他项目未提交修改。
- 下一建议仍为 A15 导入摘要预览，未开始；V01、A19、V02 继续按 ROADMAP 收集证据。本轮不新增功能或替换应用，不改个人配置和系统权限。

## 历史：独立任务恢复 · 2026-10-26

- **项目与目标**：Nivlet 是独立的免费开源 macOS 菜单栏工具，集中提供剪贴板、窗口管理、应用快捷启动、输入法切换与浏览器分流等操作。仓库为 [wivnelo/Nivlet](https://github.com/wivnelo/Nivlet)，本地路径为 `本地 Nivlet 项目目录`；不与其他项目混用开发上下文。
- **已完成**：本轮完成项目身份、路径、交接与远端状态盘点。GitHub Latest 仍为 [1.0.7 / Build 53](https://github.com/wivnelo/Nivlet/releases/tag/v1.0.7)；本地 main 与远端最新提交均为 [`823ae44`](https://github.com/wivnelo/Nivlet/commit/823ae4488d0e27a2a980c767cb98bbf7a12e21fb)。本轮已只读核对本机安装版本元数据为 1.0.7 / 53。既有发行与测试证据沿用下文及 VALIDATION，不视为本轮复测。
- **当前状态：等待确认**。尚未接到新的开发任务；没有正在执行的代码开发、修复或发布。外部 [Issue #1](https://github.com/wivnelo/Nivlet/issues/1) 仍开放，报告添加 FinalShell 输入法规则后无法保存；[评论](https://github.com/wivnelo/Nivlet/issues/1#issuecomment-6368291282) 提供 bundle ID 为 `st`、无点号的线索。此为外部报告，尚未复现或确认根因，也不代表用户已授权修复。
- **下一步建议／待用户确认**：先选择优先级：诊断 Issue #1 的保存问题，或继续 ROADMAP 中未开始的 A15 配置导入摘要预览。功能或设计改动须先说明影响，再由用户决定；本轮不启动任一开发项。
- **协作与保护边界**：主对话用于任务调度，具体工作留在 Nivlet 独立任务。按需整理交接，保留历史，不擅自停止运行中的工作。`website/` 仍是独立本地仓库，保持不动，线上官网来源仍为 `docs/`。本轮仅更新本交接摘要，不改代码、不操作前台 UI 或模拟器、不提交或推送发布；未运行测试。

## 当前状态（2026-10-23 交接记录）

- 当前正式版：**1.0.7 / Build 53**，macOS 13+，Apple Silicon / Intel，旧正式版 1.0.6 / Build 49 保留。
- 双架构 App 已 Developer ID 签名、Apple 公证并附加票据；正式 DMG 也已公证、附加票据并通过 Gatekeeper。ZIP/DMG 内容、源码一致性、校验值、双架构更新签名和篡改拒绝均通过。六附件已公开重新下载，逐个 SHA-256 相同；官网与 appcast 和源码逐字节相同。
- 本机当前为 **1.0.7 / Build 53**：2026-10-23 只读核对安装包版本元数据；Build 52 的 General 权限、“重新检测”和 About 验收属于历史记录，不扩展为 Build 53 全功能验收。
- 以 1.0.7 / Build 53 作为后续开发、验收和文档的统一基准。相较 Build 52 本地候选，Build 53 的主要交付是将 Apple Developer ID 正式签名与 Apple 公证纳入 1.0.7 公开发行及双架构分发流程，沿用已验收的权限修复，不新增业务功能。Build 52 已有签名、公证候选验收记录，保留为历史，不作为当前版本。
- `website/` 是独立本地仓库，保持不动；真正 GitHub Pages 来源是本仓库 main 的 `docs/`。

- [v1.0.7](https://github.com/wivnelo/Nivlet/releases/tag/v1.0.7) 已发布为 Latest，tag 指向 `5137915`；main 后续只补发布验收与交接记录。官网 GitHub Pages 已部署。2026-10-21 本机 Build 52 手动检查曾发现 1.0.7，说明显示正确，选择稍后提醒，当时未安装；2026-10-23 已核对本机为 Build 53。
- 个人知识库的 Nivlet 项目笔记、项目说明与首页索引已同步，备份与核对清单位于本地证据目录；未复制凭据、代码或安装包。

## 本轮最终变更

1. 正式启用 Developer ID 签名与 Apple 公证，双架构 App/DMG 都附加票据。Sparkle Ed25519 继续校验 ZIP 完整性。
2. 修复权限误报：同进程 trust API 为 false，但 Finder AXWindows 成功、用户确认窗口快捷键可用。现在通过实际跨应用访问核实状态，明确 API disabled 仍拒绝；不以 AXRole 读取成功推断全部能力。
3. 统一窗口设置、配置导入、直接粘贴与页面判断；权限变化回调、回到 App 及“重新检测”共同刷新。移除中途多加的退出按钮及无依据的退出重开提示，原界面布局保留。
4. 同步中英文 README、安装/使用/分发/开发文档、官网、版本说明与推广用语。首次旧 ad-hoc → Developer ID 可能需重授一次；后续稳定身份通常可沿用，公证不是权限本身，不作绝对免重授承诺。

## 验证与证据

- 所有 Lua、相关 JS、隐私、第三方声明及真实中英文 WebView 回归通过；WebView 包括权限刷新、草稿保留和普通退出保护。
- Build 53 复用 Build 49 原生程序及匹配 dSYM，只更新已验收的 Build 52 Toolkit 和版本元数据后重签名；不是原生全新编译。
- 证据：本地 `build/release-1.0.7-build53/`；此前安装与同进程诊断记录在 `build/permission-recovery52/` 和 VALIDATION。旧安装副本、正式包、dSYM 保留，不做额外清理。
- 最新包尚未重复 Intel 真机、再一轮系统权限开关和 Option 粘贴；历史 Intel 用户反馈与本轮包级验证分开记录。

## 续开发

先读 BASELINE.md、ROADMAP.md、documentation/VALIDATION.md，并检查实际 Git 与本机安装状态。本轮结束后等待用户新任务，不自动开发。下一建议仍是 A15 配置导入摘要预览，未开始；温度、原生重写、GPL、捐赠与后台自动更新均未实施。

保护个人配置、剪贴板、默认浏览器、系统权限和个人 Hammerspoon。不要把 build/、私钥、公证凭据或知识库内容提交到公开仓库。证书/公证/更新私钥留本机 Keychain，不导出。无需重新生成证书或重复存储公证密码。

个人知识库只同步项目状态、决策与入口，不复制代码、安装包或凭据。后续新聊天以本文件及实时核验为准。
