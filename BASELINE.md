# Nivlet 当前基准

更新日期：2027-01-02。

当前正式版本为 [3.0.1 / Build 76](https://github.com/wivnelo/Nivlet/releases/tag/v3.0.1)，macOS 13+、Apple Silicon（arm64），产品提交 `44ce67f`。它在 3.0.0 上声明并支持打开 XHTML，让 Nivlet 出现在系统的默认浏览器列表里，见 [3.0.1 版本说明](documentation/RELEASE-v3.0.1.md)。

上一版为 [3.0.0 / Build 75](https://github.com/wivnelo/Nivlet/releases/tag/v3.0.0)。3.0.0 用 Swift 原生重写，不再内置 Hammerspoon 与 Lua，功能与设置以 2.1.3 为准；源码在 [wivnelo/nivlet-swift](https://github.com/wivnelo/nivlet-swift)，产品提交 `359cbef`。Bundle ID、设置键、剪贴板历史目录、更新源地址和更新签名密钥不变，可从 2.1.3 直接升级。

后续开发在 nivlet-swift 进行。本仓库保留 2.x 源码（`VERSION` 仍为 2.1.3）、官网、更新源 `docs/appcast.xml` 和各版本下载。验证结果与未测试边界见 [3.0.0 版本说明](documentation/RELEASE-v3.0.0.md)。

最后的 2.x 版为 [2.1.3 / Build 70](https://github.com/wivnelo/Nivlet/releases/tag/v2.1.3)，macOS 13+、Apple Silicon（arm64）。产品源码 `7c226c9e8bfb2f2359db129c0cb02d3040b11975`；发行 tag 在该提交上增加公开说明，不把文档变动计为产品差异。

2.1.3 为截图交互补丁版，不新增功能：二维码结果新增“复制并关闭”（回车复制第一条并关闭），网址的“打开链接”移到左侧；单击选框外部退出截图（识别面板打开时也一样），拖动仍重新框选，编辑标注文字时只结束输入；工具栏、属性栏与识别面板的空白处不再让点击穿透。包含 2.1.2 的文字识别重试。设置项、配置格式与权限不变。ZIP 8.20 MB、DMG 9.37 MB。

65 项命令行回归本地与 CI 通过；37 组设置页 UI 测试在四语言 × 深浅色、980 与 620 点宽下通过。浮层自测确认外部单击退出、外部拖动重新框选、工具栏空白不影响选区；二维码面板在四语言 × 深浅色下渲染并逐张查看。候选包 Toolkit 与源码一致、67 个 Mach-O 均为 arm64、无个人路径、`docs.json` 为 `[]`、发行版助手不含自测命令。本机 Developer ID 签名副本替换安装后启动完成、菜单栏项创建、设置窗口获得键盘焦点。App/DMG 均已签名、公证、附加票据并通过 Gatekeeper；appcast 候选的版本、SHA-256、EdDSA 签名与篡改拒绝通过。正式 tag `v2.1.3` 指向 `245db2d05dcd3e7becfe99c31d1eee713f64de87`；三份公开附件已匿名下载并与已验收产物逐字节比对，下载 App 的签名、票据及 Gatekeeper 检查通过，arm64 appcast 已发布。未测试边界见[版本说明](documentation/RELEASE-v2.1.3.md)。

上一版 [2.1.2 / Build 69](https://github.com/wivnelo/Nivlet/releases/tag/v2.1.2) 修复常驻截图助手长时间运行后文字识别失效，记录见 [2.1.2 版本说明](documentation/RELEASE-v2.1.2.md)。

更早的 [2.1.1 / Build 68](https://github.com/wivnelo/Nivlet/releases/tag/v2.1.1) 为翻译提速与卡片重排，记录见 [2.1.1 版本说明](documentation/RELEASE-v2.1.1.md)。

更早的 [2.1.0 / Build 67](https://github.com/wivnelo/Nivlet/releases/tag/v2.1.0) 新增截图（标注、识别、贴图）与系统翻译，并大幅降低启动内存、加快菜单与设置窗口，记录见 [2.1.0 版本说明](documentation/RELEASE-v2.1.0.md)。

更早的 [2.0.6 / Build 66](https://github.com/wivnelo/Nivlet/releases/tag/v2.0.6) 为 DMG 安装窗口更新，记录见 [2.0.6 版本说明](documentation/RELEASE-v2.0.6.md)。

更早的 [2.0.5 / Build 65](https://github.com/wivnelo/Nivlet/releases/tag/v2.0.5) 更换应用与菜单栏图标并重做官网和 README，记录见 [2.0.5 版本说明](documentation/RELEASE-v2.0.5.md)。

更早的 [2.0.4 / Build 64](https://github.com/wivnelo/Nivlet/releases/tag/v2.0.4) 修复浏览器分流丢链接，记录见 [2.0.4 版本说明](documentation/RELEASE-v2.0.4.md)。

更早的 [2.0.3 / Build 63](https://github.com/wivnelo/Nivlet/releases/tag/v2.0.3) 为运行时瘦身（安装后 40.5 → 24.8 MB），并统一快捷键校验、合并运行时补丁、加入 CI，记录见 [2.0.3 版本说明](documentation/RELEASE-v2.0.3.md)。更早的 [2.0.2 / Build 62](https://github.com/wivnelo/Nivlet/releases/tag/v2.0.2) 为后台性能优化，记录见 [2.0.2 版本说明](documentation/RELEASE-v2.0.2.md)。

官网来源为 `docs/`，中英文媒体使用真实前端与合成数据，不代表原生录像。知识库由独立同步流程维护，不包含私人配置、凭据或安装包。历史 GitHub 发行保留；1.0.8 / Build 55 为最后 Intel 版。

## 历史：2.0.0



当时状态：**[2.0.0 / Build 57 已正式发布](https://github.com/wivnelo/Nivlet/releases/tag/v2.0.0)**，macOS 13+，仅 Apple Silicon（arm64）。最终产品源码为 `9c96dc0`，输出 `build/release-2.0.0-build57-r2/`。构建、Developer ID 签名、App/DMG Apple 公证、票据/Gatekeeper、最终资源/压缩包核对及本地更新签名、篡改拒绝和 Intel 不匹配检查通过。正式 tag 指向 `9937af75694e2784815f23ce5c01e34690f15984`，产品源码保持 `9c96dc0`。三份公开附件下载与最终本地产物一致，下载 App 的严格签名和 Gatekeeper 通过；线上 arm64 appcast、Pages 与新版媒体均已核验通过；知识库维护另行同步并记录。详见 [2.0.0 说明](documentation/RELEASE-v2.0.0.md) 及 [VALIDATION](documentation/VALIDATION.md)。

历史正式发行 **[v1.0.8 / Build 55](https://github.com/wivnelo/Nivlet/releases/tag/v1.0.8)**，Build 55 资产于 2026-10-29 发布。该 Release 保留 Build 54 与 Build 55 的双架构 ZIP、DMG 和 SHA-256；v1.0.8 tag 解引用至 `0772475f731ca887b23ca6ae49878d4e520c70c1`，未因新增 Build 55 资产而移动。本次 v2.0.0 使用独立 tag 与新资产；已核验旧版全部附件保持不变。

**1.0.8 / Build 55 为最后 Intel（x86_64）版本。** 由于缺少 Intel 真机验收条件，从 2.0.0 起不再构建、发布或支持 Intel；历史 Intel 发行资产保留。新更新源只提供有 `hardwareRequirements=arm64` 限制的 Apple Silicon 项，不能向 Intel 发送 arm64 包。

2.0.0 改动范围：八个设置页采用左侧导航与右侧内容；本地 `.html`/`.htm` 交给已配置的实际浏览器；“保存全部设置”处理所有 dirty 页面并保留未成功保存的草稿；修复审阅确认的稳定性缺陷。新增繁体中文（台湾用语）与日语，香港环境使用繁中回退，不宣称母语人工审校。剪贴板菜单快捷键采用固定 ⌘⇧V 启用开关，保留旧自定义配置直至实际切换并保存；移除独立暂停/恢复，只保留独立卡片中的历史总开关，关闭不清历史。点击缩略图或聚焦后按 Enter / Space 打开图片预览；支持 Nivlet 窗口内图片框外关闭，修复异步刷新后焦点恢复。保存栏正常态 60px，并精简用户指定的说明。权限、其他快捷键、规则、复制/Option 粘贴和历史保留期限不变。浏览器并非支持任意协议或文件格式，详见 [2.0.0 说明](documentation/RELEASE-v2.0.0.md)。

发行包仅移除明确不参与运行的框架开发文件，运行资源、许可证和 dSYM 保留。最终 ZIP 11,395,276 bytes、DMG 13,313,896 bytes、App 普通文件 41,733,870 bytes，磁盘占用 41,444 KiB；校验值和相对 1.0.8 Build55 的比较见 VALIDATION。新包证据独立于旧 1.0.9 产物，不改名套用。另清理 295 条普通自有注释，必要工具/法律/第三方内容保留；语义审阅、256 项隔离 UI 检查及静态实现等价核对通过，不扩大为新包全量真机验收。

历史未发布候选 1.0.9 / Build 56 r2（`32d3395`）已完成签名、公证及本机测试阶段；旧菜单关闭异常在用户手工停止共享并重开后恢复，没有菜单产品补丁，也不扩大为其他场景通过。该候选 ZIP 11,400,155 bytes、App 普通文件 41,741,328 bytes，仅保留为历史测量，详细证据见 VALIDATION。

历史 1.0.8 Build 55：双架构签名、公证、附加票据与 Gatekeeper 检查通过；单台 Apple Silicon Mac曾通过本地测试 feed 完成正式 Build 54 → 55 Sparkle 升级。Intel 仅完成包级检查，不能写成真机通过。完整历史证据见 [VALIDATION](documentation/VALIDATION.md)。

官网来源为本仓库 `docs/`；独立本地 `website/` 不纳入当前提交。不得覆盖原工作区已有未提交内容。知识库仅同步项目摘要、决策和入口，不复制安装包、私人配置或凭据。
