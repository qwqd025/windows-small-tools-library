# Windows 实用小工具档案库

持续发现、核验并归档 Windows 桌面应用、工具、脚本、自动化、开发组件、插件、HTML/Web 应用及跨平台 Windows 软件；是否适合商业化仅作参考，不作为收录门槛。

## 每日目标与收录范围（2026-12-01 起生效）

- 每天实际新增至少 **100 个** Windows 软件相关项目；100 指 JSON/CSV 主表成功写入并复读核验的项目数。
- 收录范围包括 Windows 桌面应用、便携软件、Windows 命令行工具、脚本、自动化、开发组件、插件、HTML/网页本地工具、跨平台 Windows 应用及 Windows 软件资源目录。
- 不再设置许可证白名单、Stars、GUI、商业化、依赖完整审计等收录门槛。许可证及依赖风险只作资料记录，不作为排除条件。
- 仍须确认项目真实存在、仓库可访问、确实与 Windows 软件有关；不得编造项目或功能。

## 排序与中文说明规则

1. 原始 README/官方文档主要为简体中文的项目优先；不得把翻译后的内容误标为原始简体中文。
2. HTML、CSS、JavaScript、静态网页工具和 WebView 项目优先靠前展示。
3. 其他项目按 Windows 相关性、实用性和资料完整度排序。
4. 功能介绍、分类、用途、推荐理由、日报和网站可读文案统一整理为简体中文；项目名、作者、代码、技术标识、许可证名称和 URL 保留原文。
5. 每条记录区分原始语言与是否原始简体中文，并尽量记录技术栈、展示优先级和项目类型。

## 数据文件

- `data/projects.json`：正式项目主数据源。
- `data/projects.csv`：与 JSON 一一对应的表格。
- `data/search_history.json`：查询、分页、候选ID、核验状态、排除原因和待续位置。
- `reports/YYYY-MM-DD.md`：每日执行报告。
- `index.html`：静态档案网站；`dashboard/index.html`：兼容跳转入口。

每条项目记录包含名称、仓库地址、repository ID、功能、分类、Windows 支持证据、主体许可证及原文位置、第三方核查状态与备注、主要语言、Stars、更新时间、复杂度、产品化方向、首次发现日期和查重结果。Stars/更新时间无法可靠取得时留空，不得编造。

## 2026-11-30 本轮入库

本轮实际新增 **20** 个项目，达到每日最低目标 20 个。

| 项目 | 分类 | 主许可证 | 第三方状态 |
|---|---|---|---|
| [Clipboard Studio](https://github.com/peymanr34/clipboard-studio) | 剪贴板管理 | MIT（已读 LICENSE 原文） | review_needed |
| [Undoit](https://github.com/kobaltgit/Undoit) | 文件备份与版本管理 | MIT（已读 LICENSE 原文） | review_needed |
| [Wincy](https://github.com/1409114679/Wincy) | 剪贴板管理 | MIT（已读 LICENSE 原文） | review_needed |
| [Snipster for Windows](https://github.com/ramos1053/Snipster-Windows) | 文本效率工具 | MIT（已读 LICENSE 原文） | review_needed |
| [BetterClipboard](https://github.com/Nucs/BetterClipboard) | 剪贴板管理 | MIT（已读 LICENSE 原文） | review_needed |
| [Stackshot](https://github.com/rubenitx/stackshot) | 截图与录屏 | MIT（已读 LICENSE 原文） | review_needed |
| [Glimpse](https://github.com/cgranier/glimpse) | 截图与搜索 | MIT（已读 LICENSE 原文） | review_needed |
| [Crisp](https://github.com/shadesofdeath/Crisp) | 截图工具 | MIT（已读 LICENSE 原文） | normal |
| [Glyfo](https://github.com/LVXIAOLE/Glyfo) | OCR 与文档 | MIT（已读 LICENSE 原文） | review_needed |
| [iPrtSc](https://github.com/1tsok/iPrtSc) | 截图与 OCR | MIT（已读 LICENSE 原文） | review_needed |
| [FastSnip](https://github.com/louisho5/fastsnip) | OCR 与截图 | MIT（已读 LICENSE 原文） | review_needed |
| [WinCTS](https://github.com/HrEnZnAeTkTo/WinCTS) | 截图与翻译 | MIT（已读 LICENSE 原文） | review_needed |
| [DesktopOrganizer](https://github.com/saintose1/DesktopOrganizer) | 桌面整理 | MIT（已读 LICENSE 原文） | review_needed |
| [File Organizer Pro](https://github.com/Salmankbdev/file-organizer-pro) | 文件整理 | MIT（已读 LICENSE 原文） | review_needed |
| [Pandora](https://github.com/RedLynx101/Pandora) | 桌面效率 | MIT（已读 LICENSE 原文） | review_needed |
| [Taskbar Hide (thide)](https://github.com/amnweb/thide) | 系统增强 | MIT（已读 LICENSE 原文） | normal |
| [AppStack](https://github.com/cristiancastineiras/AppStack) | 启动器与桌面 | MIT（已读 LICENSE 原文） | review_needed |
| [MacBridgeWin](https://github.com/madscirick/MacBridgeWin) | 快捷键与桌面效率 | MIT（已读 LICENSE 原文） | review_needed |
| [RightClick+](https://github.com/aungkokomm/RightClickPlus) | 文件管理 | MIT（已读 LICENSE 原文） | review_needed |
| [jietuba](https://github.com/1003129155/jietuba) | 截图与效率 | MIT（已读 LICENSE 原文） | review_needed |

统计：正常 2；待核查 18；发现明确冲突并排除的候选另见日报。待核查项目不是完全商用安全结论。

## 每日流程

1. 确认唯一仓库 `qwqd025/windows-small-tools-library` 存在、Public、默认分支 main，且连接账号有写入权限。
2. 读取完整历史主表、CSV、搜索历史、日报和网页源文件。
3. 多领域、多关键词、多技术栈、多入口搜索并翻页，按 Repository ID 和仓库迁移关系去重。
4. 只要项目真实且与 Windows 软件有关即可纳入；许可证、依赖、Stars、商业化和项目规模作为参考资料，不设为收录门槛。
5. 将项目功能说明整理为简体中文，标注原始语言；原始简体中文优先，HTML/Web 技术项目其次。
6. JSON/CSV 追加并同步日报、搜索历史和网站展示。
7. 写入后复读并核对 JSON 可解析、CSV 行数与 JSON 项目数一致、Repository ID 无重复、字段对应正确。
8. 达到 100 个实际新增且复读成功后才算目标完成；否则报告实际新增数、差额和待续位置。

## 网站与部署

网站直接读取 `data/projects.json`，静态展示项目档案。数据变更后 GitHub Pages 可按仓库设置自动部署。只有在 GitHub Pages 构建成功并通过实际 URL 访问核验后，才可声称网站已上线。

预期地址：<https://qwqd025.github.io/windows-small-tools-library/>

## 邮件

收件人：`sangkl@163.com`。GitHub 写入成功并复读核验后发送。达到目标时列出当天全部新增和最多 10 个推荐；未达目标时主题必须标注“未达目标/待续”，报告实际新增与差额。写入失败不发送项目清单。

## 安全边界

唯一允许操作的仓库是 `qwqd025/windows-small-tools-library` 的 `main` 分支。严禁访问或修改 `qwqd025/ruanjiandinshi` 或其他仓库。Public 仓库不得写入凭据、Token、隐私或秘密。


## 2026-12-01 本轮执行状态

本轮实际新增 **0 / 20**，目标差额 **20**。唯一档案仓库的 Public、main、qwqd025 连接账号及 push/admin 权限均已核实。已读取历史主表、CSV、搜索历史、上一日报及网页源文件；主表保留 20 个项目，CSV 保留 20 条数据记录。

本轮没有访问任何候选项目仓库。原因是当前安全边界禁止读取任何其他仓库，而新项目核心核验又必须读取候选仓库自身的 README、Windows 支持证据和 LICENSE 原文。为遵守边界，没有进行新的候选仓库搜索或读取，也没有把未核验候选计入正式新增。上一轮搜索历史中遗留的 20 个候选已保留在 `data/search_history.json`，状态仍为待核验。

恢复条件：明确是否允许仅只读访问候选项目公开仓库进行 README、Windows 证据、LICENSE 和 Fork 关系核验；所有写入仍严格限定在本档案仓库 `main` 分支。

## 2026-12-01 新版规则执行结果

本轮按每日新增 100 个的新规则执行，实际新增 **13 个**，其中原始简体中文 **3 个**、HTML/Web 技术相关 **5 个**，距离目标还差 **87 个**。项目已按原始简体中文优先顺序写入主表；其余项目功能介绍均已整理为简体中文。搜索和核验受到本轮 GitHub 连接器调用及执行时长限制，未将未核验候选计入新增，待续查询与候选 ID 已保存至 `data/search_history.json`。


## 2026-12-01 继续补充入库

本轮继续新增 **8** 个项目；当日累计 **21 / 100**，仍差 **79** 个。新增项目已写入 JSON/CSV 主表。原始简体中文项目 3 个；HTML/Web 技术相关项目 5 个（ToolKnit 同时属于中文项目）；DeskBox 默认 README 为英文，另提供简体中文译本，按原始语言规则归入普通优先级。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [DeskBox](https://github.com/Tianyu199509/DeskBox) | Windows 10/11 桌面整理工具：通过真实文件夹格子管理桌面文件，并提供剪贴板历史、全局搜索、待办随记、天气音乐组件和自定义桌面小组件。 | 英文（另有简体中文译本） | GPL-3.0-only（另提供商业授权） |
| [Win顺（WinShun）](https://github.com/LingCore/WinShun) | Windows 文件搜索与快速启动器：双击 Ctrl 呼出搜索框，可搜索文件、文件内容、应用、系统设置和剪贴板历史，并支持拼音搜索与快捷操作。 | 简体中文 | MIT |
| [WinUtil CN](https://github.com/yasewang1337-svg/winutil-cn) | Windows 软件管理与系统维护工具，提供软件安装/升级/卸载清单、系统优化与恢复历史、Windows 更新配置以及 Windows 10/11 安装镜像制作。 | 简体中文 | MIT |
| [ToolKnit](https://github.com/YaoArmy/toolknit-desktop) | Windows 本地多功能桌面工具箱，整合音视频处理、图片转换压缩、PDF/文档处理、AI 对话和文本工具，主打本地处理与文件不上传。 | 简体中文 | MIT |
| [WinWidgets](https://github.com/beyluta/WinWidgets) | Windows 11 桌面小组件应用，允许使用 HTML、CSS 和 JavaScript 创建桌面 Widget，并可通过脚本响应原生系统事件。 | 英文 | GPL-3.0 |
| [WinXP（XP Desktop）](https://github.com/wieslawsoltes/WinXp) | 使用原生 HTML、CSS 和 JavaScript 在浏览器中重现 Windows XP 桌面，内含 56 个应用定义、虚拟文件系统、窗口管理器、媒体与辅助工具。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [webview-shell](https://github.com/arijumadi/webview-shell) | 将任意网址封装为轻量桌面应用，基于 Tauri 2 调用 Windows WebView2，不捆绑 Electron 或 Chromium，并可生成带独立名称、图标和应用标识的安装包。 | 英文 | MIT |
| [ZWebWrap](https://github.com/TheHolyOneZ/ZWebWrap) | 将网站封装成独立桌面窗口，提供站点隔离、每应用会话、代理、快捷键、自定义 CSS/JavaScript 和过滤规则；支持 Windows 与 Linux。 | 英文 | GPL-3.0-or-later |

注：许可证未知、依赖或素材尚未完整核查的项目均明确标记待补充，不作为收录门槛；WinXP 根目录未找到 LICENSE，ToolKnit 仓库上游/镜像关系待核实，ZWebWrap 暂无正式 Release。


## 2026-12-01 再次继续补充入库

本轮实际新增 **7** 个项目；当日累计新增 **28 / 100**，仍差 **72** 个。本轮新增包含 2 个原始简体中文项目（LucidDesk、YouBoard），1 个 HTML/Web 界面模拟项目（w11CSS）。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [LucidDesk](https://github.com/Yuch3nE/luciddesk) | Windows 桌面整理工具：通过桌面面板、标签页和自动分类规则整理图标与文件夹，支持 Everything 搜索、空格预览、布局备份恢复，并可与 AI Agent 联动。 | 简体中文 | MIT |
| [YouBoard](https://github.com/cloudxys/YouBoard) | Windows/macOS 剪贴板历史管理器：自动记录文本、图片、文件和网址，加密保存在本机；支持搜索、标签、收藏、桌面小组件、AI 就地处理和手机传输。 | 简体中文 | MIT |
| [4Dir](https://github.com/gkstmdahr/4Dir) | Windows 多窗格标签式文件管理器：最多20个窗格、每窗格独立标签页，支持文件名即时搜索、拖放、Windows 右键菜单及 Git/SVN 状态显示；提供便携版。 | 英文 | GPL-3.0 |
| [CopyNote](https://github.com/DiHard/CopyNote) | Windows/macOS 托盘文本片段管理器：保存常用邮件、地址、编号和模板，支持快速搜索复制、系统主题、登录启动及自动更新。 | 英文 | MIT |
| [Traydex](https://github.com/ipavlin98/traydex) | Windows 拖放暂存架：拖动文件时自动弹出面板，可临时收纳文件、文件夹、图片、文本和链接，再批量拖到目标文件夹或应用；支持便携版。 | 英文 | MIT |
| [Meshhessen Client](https://github.com/SMLunchen/mh_windowsclient) | Meshtastic 设备 Windows 客户端：支持消息收发、节点管理、无线链路分析、离线栅格/矢量地图、3D 地形、遥测面板和设备远程配置。 | 德文（附英文摘要） | GPL-3.0 |
| [Windows 11 CSS（w11CSS）](https://github.com/Laaouatni/w11CSS) | 基于原生 HTML、CSS 和 JavaScript 的 Windows 11 浏览器界面模拟项目，重现开始菜单、任务栏、小组件、窗口和桌面交互，可直接通过浏览器体验。 | 英文 | MIT |

注：w11CSS 是浏览器中的 Windows 11 界面模拟，不是原生 Windows 安装应用；Meshhessen Client 面向 Meshtastic 设备；第三方依赖和素材授权尚未逐项核查的情况已标记待补充。


## 2026-12-01 第三轮继续补充入库

本轮实际新增 **7** 个项目；当日累计新增 **35 / 100**，仍差 **65** 个。本轮新增 1 个原始简体中文项目（PetPhrase），其余为 Windows 文件预览、剪贴板、音频、托盘及设备配套工具。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [PetPhrase](https://github.com/chengbuilds/PetPhrase) | Windows 桌宠与常用语管理器：桌宠悬浮在桌面，点击后弹出短语面板，可一键复制客服话术、快捷回复、邮件模板和代码片段；支持自定义桌宠与短语分组。 | 简体中文 | MIT |
| [Rust Hover Preview](https://github.com/cosmokud/rust-hover-preview) | Windows 11 文件悬停预览工具：在资源管理器、打开/保存对话框和 Everything 搜索结果中悬停即可预览图片、视频、音频、PDF、Office 文档、代码、压缩包、字体和3D模型；支持空格键固定预览。 | 英文 | MIT |
| [AJAZZ Battery Tray](https://github.com/iSentinel/AJAZZ-Battery-Tray) | AJAZZ AJ179 APEX 与 AJ159 APEX 无线鼠标电池托盘工具：显示电量与设备状态，支持多设备监测、独立轮询间隔、通知、诊断和本地电池 API。 | 英文 | MIT |
| [TinyVolumeMixer](https://github.com/Marrkin/tiny-volume-mixer) | Windows 11 原生音量混合器：从系统托盘调整主输出音量和各应用独立音量，支持静音、关联滑块、横竖布局、浅色/深色/系统主题和快捷键。 | 葡萄牙语 | MIT |
| [TrayDir](https://github.com/SamuelSVD/TrayDir) | Windows 系统托盘文件快捷入口：将文件、文件夹、虚拟文件夹和程序放入托盘菜单，通过拖放快速添加，支持自定义参数和快捷访问。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [vPaste](https://github.com/Loxonl/vPaste-desktop) | Windows/macOS 可视化剪贴板管理器：将文本、图片、链接、颜色和文件保存为可搜索卡片，支持预览、快捷键粘贴及本机历史记录管理。 | 英文（另有简体中文译本） | GPL-3.0-only |
| [Clipboard History Manager](https://github.com/GrizziiBear/clipboard-history-manager) | Windows/macOS 桌面剪贴板历史管理器：本地保存最近50条唯一文本和图片记录，支持搜索、预览、删除、清空和重新复制，并提供 Electron Builder 打包。 | 英文 | MIT |

注：TrayDir 根目录未找到 LICENSE；TinyVolumeMixer 的 README 表示 Release 包尚未发布；AJAZZ Battery Tray 仍为 beta；其余第三方依赖和数据授权尚未逐项核查的情况已标记待补充。


## 2026-12-01 第四轮继续补充入库

本轮实际新增 **4** 个项目；当日累计新增 **39 / 100**，仍差 **61** 个。本轮新增 1 个原始简体中文项目（lw.Web2App），并补充 Windows 屏幕批注、后台音频管理和 Flutter 屏幕文字提取组件。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [Inkeys](https://github.com/Alan-CRL/Inkeys) | Windows 屏幕批注与自由白板工具：支持桌面随写、PPT 演示标注、鼠标/触控/数位笔输入、智能绘图、掌托擦除和多图层批注；兼容 Windows 7 SP1 及以上。 | 英文（另有简体中文译本） | GPL-3.0 |
| [lw.Web2App](https://github.com/lxw112190/lw.Web2App) | 网页应用打包工具：将 HTML、Vue、React、Vite 等网页产物或在线网址封装为 Windows 单文件桌面 EXE；无需目标电脑安装 Node.js、Rust、.NET 或 Electron，使用 WebView2 运行。 | 简体中文 | MIT |
| [Rust Background Muter](https://github.com/cosmokud/rust-bg-muter) | Windows 10/11 后台应用自动静音工具：跟踪当前前台窗口，通过原生 WASAPI 自动静音非活动/未聚焦应用，只保留当前前台应用声音；支持托盘运行、便携版和安装包。 | 英文 | MIT |
| [screen_text_extractor](https://github.com/lijy91-archives-repos/screen_text_extractor) | 跨平台屏幕文字提取 Flutter 插件：提供屏幕截图与 OCR 文字提取能力，README 列出 Linux、macOS 和 Windows 平台支持，并提供简体中文文档。 | 英文（另有简体中文译本） | MIT |

注：screen_text_extractor 是 Flutter 开发插件而非独立 Windows EXE；Inkeys 默认 README 为英文，另提供简体中文译本；第三方依赖和素材授权尚未逐项核查的情况已标记待补充。


## 2026-12-01 第五轮继续补充入库

本轮实际新增 **9** 个项目；当日累计新增 **48 / 100**，仍差 **52** 个。本轮新增 8 个原始简体中文项目，另有 1 个英文/中文双语项目。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [USBLink](https://github.com/cinitdev/USBLink) | 中文 Windows USB/IP 设备共享工具：为 USB/IP 提供图形界面，内置 EasyTier 加密组网，可在电脑和 Android 模块间共享、连接远程 USB 设备，支持多设备来源和安装包升级。 | 简体中文 | 未知（未找到根目录 LICENSE 文件） |
| [AI 搜索助手（AI Selection Assistant）](https://github.com/Lyrics-nju/ai-selection-assistant) | Windows 划词 AI 搜索助手：选中任意文本后点击悬浮按钮，选择讲解、总结、翻译、改写等模板，并将内容填入 DeepSeek、ChatGPT、Gemini、Claude、Kimi 等 AI 网站；支持知识卡片和历史管理。 | 英文/简体中文双语 | MIT |
| [Translate Flow（日语字幕翻译工具）](https://github.com/zxdeID/j2c-subtitler) | 日语音视频字幕转录与翻译工具：批量导入日语音频/视频，使用 faster-whisper 或 openai-whisper 本地识别，调用兼容 API 翻译成简体中文，支持字幕预览和 SRT 导出。 | 简体中文 | MIT |
| [NeteasePlaylistExporter](https://github.com/beiluoshimenxing/NeteasePlaylistExporter) | Windows 11 网易云音乐歌单元数据导出工具：扫码登录并读取可访问歌单，按原始顺序导出 CSV 和 JSON，保留歌曲元数据、缺失字段报告和导出校验信息。 | 简体中文 | MIT |
| [选读（Xuandu）](https://github.com/mpbfx/xuandu) | Windows/macOS 划词朗读工具：选中任意应用中的文字即可调用火山引擎豆包 Seed TTS 生成语音并流式播放，内置99种中文音色，支持长文本分段、托盘控制和全局快捷键。 | 简体中文 | 未知（未找到根目录 LICENSE 文件） |
| [翻译流（Translation Flow）](https://github.com/escaper74/translation-flow-open) | Windows 11 日语视频字幕翻译与画面处理工具：支持日语视频转录、中文字幕生成、去马、视频超分和观看美颜，支持批量添加、任务中断后续跑及成品预览。 | 简体中文 | Apache-2.0 |
| [划词助手（Huaci Assistant）](https://github.com/ybhuang995-dev/huaci-assistant) | Windows 划词 AI 助手：在任意应用复制文字后弹出悬浮窗，支持翻译、解释、总结、追问、图片识别和联网搜索；可切换多种模式、管理历史并连接自选模型服务。 | 简体中文 | MIT |
| [MT（Windows 桌面工具）](https://github.com/Hunlongyu/mt) | 中文 Windows 便携桌面工具箱：整合程序/文件/网址启动面板、剪贴板历史、鼠标手势和锁屏功能，提供单 EXE 免安装包，支持搜索、拖放、快捷键和分类管理。 | 简体中文 | MIT |
| [You2Bi](https://github.com/lhl1/You2Bi) | Windows YouTube 视频中文化与 Bilibili 投稿队列工具：下载视频、分离人声、语音识别、翻译、生成中文配音、混音和导出，支持频道监控、批量任务、断点续跑和投稿信息准备。 | 简体中文 | Apache-2.0 |

注：USBLink、选读根目录未找到 LICENSE；Translation Flow 当前仓库默认分支为 codex/source-review-20261004；部分项目依赖云端 AI、语音模型或平台接口，第三方许可和数据处理边界需继续核查。


## 2026-12-01 第六轮继续补充入库

本轮实际新增 **6** 个项目；当日累计新增 **54 / 100**，仍差 **46** 个。本轮新增 1 个原始简体中文项目（TaskFolder），并补充窗口管理、任务栏音频、托盘图标和快速启动工具。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [TaskFolder](https://github.com/xzyl4303/TaskFolder) | Windows 11 任务栏文件夹收纳工具：使用 Rust 与原生 Win32 API，将多个独立文件夹固定到任务栏，支持应用分组、2×2 动态封面、拖放添加、排序、快捷启动和低内存运行。 | 简体中文 | MIT |
| [Convenient Window](https://github.com/ximizhou/convenient_window_free) | Windows 11 窗口效率增强工具：支持窗口边缘隐藏、热区、鼠标手势、窗口布局、截图固定、窗口移动和调整大小，提供安装版与便携 ZIP。 | 英文（另有简体中文译本） | PolyForm Noncommercial 1.0.0 |
| [Windows Taskbar Audio](https://github.com/vinny/windows-taskbar-audio) | Windows 11 任务栏音频控制工具：在任务栏显示主音量和当前输出设备，提供快速切换输出设备与逐应用音量混合器；支持 x64/ARM64 单文件运行和自动更新。 | 英文 | MIT |
| [TrayReveal](https://github.com/TripleT3005/TrayReveal) | Windows 11 系统托盘图标显示工具：监视通知区域图标列表，可自动显示新托盘图标或按设置显示全部图标，并支持安装版、便携版和开机启动。 | 英文/德文双语 | MIT |
| [BetterVolume](https://github.com/machintrucbidule/BetterVolume) | Windows 11 音量面板增强工具：从系统托盘快速切换音频输出设备、调节主音量和逐应用音量，提供与 Windows 11 风格一致的紧凑面板、主题和设备切换提示。 | 英文 | MIT |
| [Flow Launcher](https://github.com/Flow-Launcher/Flow.Launcher) | Windows 快速启动器与文件搜索工具：通过快捷键呼出搜索框，搜索文件、应用、设置和网页，支持 Everything 索引及社区插件扩展，提供安装版和便携版。 | 英文 | MIT |

注：Convenient Window 使用 PolyForm Noncommercial 1.0.0 非商业许可；Flow Launcher 当前默认分支为 dev；其他第三方依赖和系统 API 行为仍需补充核查。


## 2026-12-01 第七轮继续补充入库

本轮实际新增 **5** 个项目；当日累计新增 **59 / 100**，仍差 **41** 个。本轮新增 Windows 图片查看、屏幕录制、视频悬停预览和音频路由/设备切换工具。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [Quick Picture Viewer](https://github.com/ModuleArt/quick-picture-viewer) | Windows 轻量图片查看器：用于快速浏览本地图片，作为 Windows 默认照片查看器的替代方案；提供独立桌面程序和 GitHub Releases 下载。 | 英文 | GPL-3.0 |
| [Quick Screen Recorder](https://github.com/ModuleArt/quick-screen-recorder) | Windows 轻量屏幕录制工具：使用 C# WinForms 构建，提供 Windows 7、8.1 和 10 安装包，适合快速录制桌面屏幕。 | 英文 | GPL-3.0 |
| [ExplorerVideoPreview](https://github.com/AleksaB98/ExplorerVideoPreview) | Windows 11 资源管理器视频悬停预览工具：鼠标悬停视频文件时在旁边播放可浏览整段视频的预览，支持设置预览大小、清晰度、帧步进速度、网络驱动器和缓存清理。 | 英文 | MIT |
| [Eario](https://github.com/ThomasDev-1/Eario) | Windows 应用音频路由托盘工具：将正在运行的应用拖放到不同音频输出设备卡片，记住每个应用的输出路由，支持设备主音量、默认设备切换和托盘隐藏项管理。 | 英文 | MIT |
| [AutoAudioSwitch](https://github.com/kimchiJJaguri/AutoAudioSwitch) | Windows 托盘音频输出切换工具：点击托盘图标即可轮换下一个输出设备，右键选择指定设备，并支持全局快捷键和自定义快捷键。 | 英文 | MIT（README 徽章声明；根目录未找到 LICENSE 文件） |

注：AutoAudioSwitch README 有 MIT 徽章，但根目录未找到 LICENSE 原文；Eario 使用未公开的 Windows 内部音频策略接口；第三方组件许可待补充。


## 2026-12-01 第八轮继续补充入库

本轮实际新增 **5** 个项目；当日累计新增 **64 / 100**，仍差 **36** 个。本轮新增多格式文件预览、HTML/CSS/WebView2 回收站界面、临时文件清理和跨平台取色工具。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [CursorPeek](https://github.com/lownamlee/CursorPeek) | Windows 10/11 原生文件快速预览工具：在资源管理器中快速预览图片、视频、音频、PDF、Office 文档、代码、HTML/CSS/JavaScript、压缩包和字体等文件，无需打开独立应用。 | 英文 | MIT OR Apache-2.0 |
| [Modern Recycle Bin](https://github.com/Dannyzzy/Modern-Recycle-Bin) | Windows 10/11 现代回收站界面：使用 HTML/CSS 和 WebView2 构建 Windows 11 风格窗口，支持搜索/筛选、文件预览、恢复到任意位置、复制文件和批量管理。 | 英文（另有简体中文译本） | MIT |
| [Windows Temp Cleaner](https://github.com/VihangaThathsara/windows-temp-cleaner) | Windows 临时文件清理 PowerShell 工具：扫描当前用户临时目录中的旧文件，默认先预览并显示待清理内容，用户确认后才删除；支持年龄阈值、WhatIf 和批处理启动器。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [TempSweeper](https://github.com/PantelisAndrianakis/TempSweeper) | Windows 临时文件夹清理桌面工具：按文件最后修改时间筛选旧文件，默认保留最近14天内容，先预览可释放空间，再由用户确认永久删除符合条件的文件和空目录。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [PlainColor](https://github.com/ModuleArt/plain-color) | 跨平台轻量取色器与调色板工具：支持屏幕取色、颜色代码管理和调色板导入/导出，可导出 JSON、CSS/SASS 变量和 JavaScript 对象，提供 Windows EXE 下载。 | 英文 | GPL-3.0 |

注：Windows Temp Cleaner 与 TempSweeper 根目录未找到 LICENSE；前者 README 说明源码尚未在 Windows 环境执行，删除操作不会进入回收站；Quick Color Picker 已过时，本轮归档其 README 推荐的新项目 PlainColor。


## 2026-12-01 第九轮继续补充入库

本轮实际新增 **4** 个项目；当日累计新增 **68 / 100**，仍差 **32** 个。本轮新增游戏配置、应用访问控制、快捷方式图标管理和文件整理工具。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [2plus Memory Tool](https://github.com/stupidstar9366-byte/2plus-memory-tool) | Windows《僵尸毁灭工程》客户端内存配置工具：备份、设置和恢复游戏启动器 Java 堆内存上限，支持 8–16 GB 预设、配置校验、自动备份和恢复。 | 英文/繁体中文说明 | MIT |
| [AppGuardian for Windows](https://github.com/themuslimteam2002/WinLock-Project) | Windows 应用访问控制工具：可使用 Windows Hello 或 PIN/密码锁定指定应用、隐藏应用窗口，并通过 Windows Job Objects 限制应用 CPU 使用；数据本地保存，不依赖云服务。 | 英文 | MIT |
| [SIR（Shortcut Icon Remover）](https://github.com/anes15/SAIR) | Windows 桌面快捷方式图标箭头管理工具：通过命令行修改 Windows 注册表，移除快捷方式箭头，并支持恢复系统默认图标样式和自动刷新 Explorer。 | 阿拉伯语/英文双语 | MIT |
| [FileGuardian](https://github.com/ByteForge-Labs-Official/FileGuardian) | Windows 桌面文件整理与管理工具：提供文件自动整理、文件夹管理、快速扫描和 WPF 桌面界面，项目采用 C# 与 .NET 技术栈。 | 英文 | 未知（未找到根目录 LICENSE 文件） |

注：FileGuardian 根目录未找到 LICENSE 且 README 内容较少；SIR 会修改 Windows 注册表并重启 Explorer；2plus Memory Tool 仅针对 Project Zomboid 客户端配置。


## 2026-12-01 第十轮继续补充入库

本轮实际新增 **6** 个项目；当日累计新增 **74 / 100**，仍差 **26** 个。本轮新增中文 OCR、HTML/Web 桌面模拟、文件夹备注、屏幕捕获标注、OCR 翻译和快捷截图工具。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [Umi-OCR](https://github.com/hiroi-sora/Umi-OCR) | 中文离线 OCR 文字识别工具：支持截图识别、批量导入图片、二维码识别、文本复制与导出，提供命令行和 HTTP 接口，可通过多种 OCR 引擎处理图像文字。 | 简体中文 | MIT |
| [Windows 11 Clone（浏览器版）](https://github.com/MANISH-DAS-19/Windows-11-clone) | 浏览器版 Windows 11 桌面界面模拟：使用 HTML、CSS 和 JavaScript 实现开始菜单、任务栏、系统托盘、时钟、小组件、通知和窗口最小化/最大化/关闭交互。 | 英文 | GPL-3.0 |
| [Windows Folder Remark](https://github.com/piratf/windows-folder-remark) | Windows 文件夹备注工具：通过 Desktop.ini 为文件夹添加自定义备注/评论，支持查看和编辑备注、多语言字符、中文/英文界面及 EXE 命令行使用。 | 英文/简体中文双语 | MIT |
| [Pointframe](https://github.com/dimitar-radenkov/Pointframe) | Windows 屏幕捕获、标注和录制工具：提供托盘桌面应用、CLI 和 MCP Server，可截屏、标注、录制并让 AI Agent 通过接口观察和操作桌面。 | 英文 | MIT |
| [Multilingual Overlay](https://github.com/joeryuhei/multilingual-overlay) | Windows OCR 翻译悬浮层原型：捕获用户指定窗口，使用 Tesseract 在本机识别英文/日文文字，再调用 DeepL 翻译并将译文覆盖显示在目标窗口附近。 | 日文 | 未知（未找到根目录 LICENSE 文件） |
| [QuickShot](https://github.com/venkey123456789/QuickShot) | Windows 系统托盘截图工具：按 F11 或点击托盘菜单即可保存屏幕截图，支持选择保存目录、记忆上次路径和 Windows x64 ZIP 便携运行。 | 英文 | MIT |

注：Multilingual Overlay 根目录未找到 LICENSE 且 README 将其描述为原型；Pointframe 同时提供桌面应用、MCP Server 和 CLI；Windows 11 Clone 是浏览器 Web 项目，不是原生 Windows 软件。


## 2026-12-01 第十一轮继续补充入库

本轮实际新增 **3** 个项目；当日累计新增 **77 / 100**，仍差 **23** 个。本轮新增 Snow Shot、QuickShot 截图标注版和 Snipping OCR，覆盖截图、录屏、OCR 与剪贴板图片识别。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [Snow Shot](https://github.com/mg-chao/snow-shot) | Windows/macOS 截图与屏幕录制工具：支持滚动截图、图像标注、OCR 文字提取、屏幕录制、置顶图片/剪贴板内容和屏幕内容固定，提供 Windows x64/ARM64 安装版与便携版。 | 英文（另有简体中文译本） | GPL-3.0-or-later |
| [QuickShot（截图标注版）](https://github.com/cclank/quickshot) | Windows/macOS 本地截图与标注工具：支持窗口/区域捕获、截图标注、美化、长图拼接和本机 OCR 文字提取；提供 Windows 10/11 x64 安装包。 | 英文（另有简体中文译本） | GPL-3.0 |
| [Snipping OCR](https://github.com/sangyuxiaowu/Snipping_OCR) | Windows 离线截图 OCR 工具：调用系统截图功能捕获图像，使用 SimdPaddleOCR 与 PP-OCRv6 tiny 模型识别中英文，支持剪贴板图片和离线识别。 | 英文（另有简体中文译本） | 未知（未找到根目录 LICENSE 文件） |

注：Snipping OCR 根目录未找到 LICENSE；Snow Shot README 许可徽章标注 GPL-3.0-or-later；cclank/quickshot 与 venkey123456789/QuickShot 是两个不同仓库。


## 2026-12-01 第十二轮继续补充入库

本轮实际新增 **6** 个项目；当日累计新增 **83 / 100**，仍差 **17** 个。本轮新增 AMD Radeon 驱动精简、Lenovo 键盘背光控制、USB 安全弹出、磁盘缓存预热、应用音量快捷键和 Windows 系统维护工具。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [Radeon Software Slimmer](https://github.com/GSDragoon/RadeonSoftwareSlimmer) | AMD Radeon 显卡驱动精简工具：选择 Radeon Software 安装包中的可选组件，移除不需要的功能和附加软件，减少驱动安装内容并控制后台组件。 | 英文 | GPL-3.0 |
| [Keyboard Backlight for Lenovo](https://github.com/SaltwaterC/KeyboardBacklightForLenovo) | 联想笔记本键盘背光控制工具：提供 Windows 系统托盘应用、命令行工具和后台服务，可设置关闭/低亮/高亮状态，并按启动、屏幕点亮等事件自动恢复背光状态。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [Hot Eject](https://github.com/yemikudaisi/hot-eject) | Windows USB 安全弹出快捷键工具：允许为安全弹出 USB 驱动器分配全局热键，并通过托盘/选项窗口显示可移除设备状态和弹出通知。 | 英文 | MIT（README 声明；根目录未找到 LICENSE 文件） |
| [HDD Cache Warmer](https://github.com/smile-plzz/HDDCacheWarmer-windows-software) | Windows 磁盘文件缓存预热工具：递归读取指定文件夹或磁盘中的文件，将常用文件数据预读到操作系统文件缓存；支持暂停/继续/取消、进度显示和资源管理器右键菜单。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [App Volume Keys](https://github.com/DopaLab/App-Volume-Keys) | Windows 应用音量快捷键工具：在系统托盘运行，可自定义键盘按钮控制电脑主音量或前台应用音量，支持开机启动和单文件 EXE 运行。 | 英文 | MIT |
| [Windows Senior](https://github.com/denfry/WindowsCleaner) | Windows 10/11 系统维护工具：提供磁盘清理、隐私与性能调整、健康检查和修复，包含约110项清理任务，并以 PowerShell 构建桌面界面和安装程序。 | 英文 | MIT |

注：Keyboard Backlight for Lenovo 与 HDD Cache Warmer 根目录未找到 LICENSE；HDD Cache Warmer README 说明尚未在 Windows 环境编译或运行；Hot Eject README 声明 MIT，但未找到根目录 LICENSE 原文。


## 2026-12-01 第十三轮继续补充入库

本轮实际新增 **4** 个项目；当日累计新增 **87 / 100**，仍差 **13** 个。本轮新增网页转桌面封装、Windows 虚拟桌面、热敏打印机配套和 PowerShell WinForms GUI 模板。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [Pake](https://github.com/tw93/Pake) | 网页转桌面应用工具：通过命令行将网站封装为轻量桌面应用，支持 Windows/macOS/Linux，提供快捷键、沉浸式窗口、拖放和样式定制，并有桌面图形界面。 | 英文（另有简体中文译本） | GPL-3.0 |
| [Windows Virtual Desktop Helper](https://github.com/dankrusi/WindowsVirtualDesktopHelper) | Windows 11 虚拟桌面增强工具：以轻量系统托盘应用显示当前虚拟桌面状态，补充桌面切换提示和快捷控制，并在 Windows Explorer 重启后自动恢复运行。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [iPrint Utility](https://github.com/Mywk/iPrintUtility) | Windows 便携迷你热敏打印机配套工具：为 GB01 等便携热敏打印机提供桌面控制界面，支持连接设备、打印内容和设备状态管理。 | 英文 | EUPL-1.2 |
| [PowerShell MiniApps](https://github.com/HerbsRy-Cyber/PowerShellMiniApps) | PowerShell WinForms 小应用模板：通过单个 PowerShell 脚本生成专业桌面 GUI，提供复选框、按钮和操作选择界面，可用于快速构建 Windows 清理和维护类小工具。 | 英文 | MIT |

注：Windows Virtual Desktop Helper 根目录未找到 LICENSE；iPrint Utility 使用 EUPL-1.2；PowerShell MiniApps 是 GUI 开发模板而非单一终端用户工具。


## 2026-12-01 第十四轮继续补充入库

本轮实际新增 **5** 个项目；当日累计新增 **92 / 100**，仍差 **8** 个。本轮新增 EShot、SnapTray、Shotera、DesktopTools 和 Tools3000，覆盖截图、标注、录屏、OCR 和综合桌面效率功能。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [EShot](https://github.com/Benoks/EShot) | Windows/Linux 截图与录屏工具：整合区域/窗口捕获、图像标注、OCR、视觉搜索、上传、图片置顶、GIF/MP4 录制和多显示器高 DPI 支持。 | 英文 | MIT |
| [SnapTray](https://github.com/victorfu/snap-tray) | Windows/macOS 截图标注与置顶工具：支持区域截图、箭头/形状/文字/马赛克标注、OCR、二维码识别、截图置顶和屏幕录制；提供托盘快捷操作。 | 英文（另有繁体中文译本） | MIT |
| [Shotera](https://github.com/mosuzo-studio/Shotera) | Windows 截图工作流工具：支持滚动截图、图像标注与遮挡、桌面置顶、屏幕录制/GIF、离线 OCR、AI 抠图和橡皮擦，提供多显示器支持。 | 英文（另有简体中文译本） | 未知（未找到根目录 LICENSE 文件） |
| [DesktopTools](https://github.com/vg2222/DesktopTools) | Windows 11 本地桌面效率工具箱：整合截图、录屏、演示、OCR、屏幕文字提取、快捷键和诊断工具，支持中文/日文离线 OCR、便携版及本地处理。 | 英文 | MIT |
| [Tools3000](https://github.com/yuan278501381/Tools3000) | Windows 原生多功能效率工具箱：整合文件/应用搜索、剪贴板历史、文本扩展、窗口管理、Alt+Tab、文件对话框搜索、OCR、截图标注、录屏、GIF/WebP 导出、鼠标手势和照片查看器，支持 Windows 10/11/Server x64/ARM64。 | 英文（另有简体中文译本） | GPL-3.0 |

注：Shotera 根目录未找到 LICENSE；Tools3000 与 DesktopTools 功能范围较广，第三方 OCR/AI/录屏依赖仍需逐项核查。


## 2026-12-01 第十五轮继续补充入库

本轮实际新增 **4** 个项目；当日累计新增 **96 / 100**，仍差 **4** 个。本轮新增 QuickLook、EarTrumpet、TranslucentTB 和 ExplorerPatcher，覆盖文件快速预览、应用音量、任务栏透明和桌面外壳定制。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [QuickLook](https://github.com/QL-Win/QuickLook) | Windows 文件快速预览工具：在资源管理器选中文件后按空格键即可预览图片、PDF、Office 文档、视频、音频、代码、HTML、CSS、JSON 和压缩包等内容，并支持插件扩展。 | 英文 | GPL-3.0（README 徽章声明；根目录未找到 LICENSE 文件） |
| [EarTrumpet](https://github.com/File-New-Project/EarTrumpet) | Windows 独立应用音量控制工具：在系统托盘显示各应用音量，支持逐应用音量调节、输入/输出设备选择和音频路由管理，改进 Windows 默认音量混合器。 | 英文 | MIT（附特定排除实体条款） |
| [TranslucentTB](https://github.com/TranslucentTB/TranslucentTB) | Windows 10/11 任务栏透明与外观定制工具：提供透明、模糊、亚克力和不透明样式，支持按窗口最大化、开始菜单、搜索和时间线状态动态切换任务栏外观。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher) | Windows 桌面外壳增强工具：恢复或切换 Windows 10 风格任务栏、开始菜单和 Alt+Tab，调整资源管理器及系统 UI 行为，支持 Intel/AMD x64 与 Snapdragon ARM64 安装包。 | 英文 | GPL-2.0 |

注：QuickLook README 标注 GPLv3 但根目录未找到 LICENSE；TranslucentTB 根目录未找到 LICENSE；EarTrumpet LICENSE 附特定排除实体条款；ExplorerPatcher 会修改 Explorer/系统 UI，需注意版本兼容和恢复。


## 2026-12-01 每日目标达成

**当日实际新增 101 / 100 个项目，已达到每日目标。** 本轮新增 Monitorian、Open-Shell、AutoHotkey、Rufus 和 Notepad++，覆盖多显示器亮度、经典开始菜单、自动化热键、USB 启动盘制作和代码编辑。

| 项目 | 功能介绍 | 原始语言 | 主体许可证 |
|---|---|---|---|
| [Monitorian](https://github.com/emoacht/Monitorian) | Windows 多显示器亮度控制工具：统一或分别调整内置/外接显示器亮度，支持环境光传感器、亮度与对比度范围配置、开机启动和 Winget/Microsoft Store 安装。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [Open-Shell](https://github.com/Open-Shell/Open-Shell-Menu) | Windows 经典开始菜单与外壳增强工具：恢复经典样式开始菜单，提供 Windows 资源管理器工具栏和经典复制界面，支持 Windows 7/8/8.1/10/11 及 ARM 设备。 | 英文 | MIT |
| [AutoHotkey](https://github.com/AutoHotkey/AutoHotkey) | Windows 自动化与热键脚本工具：使用专用脚本语言创建键盘快捷键、鼠标热键、窗口控制、文本替换和重复任务自动化脚本，支持 Win32 与 x64。 | 英文 | 未知（未找到根目录 LICENSE 文件） |
| [Rufus](https://github.com/pbatard/rufus) | Windows 可启动 USB 制作与格式化工具：将 ISO 镜像写入 USB 设备，创建 Windows/Linux 安装盘，支持分区方案、文件系统、UEFI/BIOS 启动和多种系统镜像。 | 英文 | GPL-3.0 |
| [Notepad++](https://github.com/notepad-plus-plus/notepad-plus-plus) | Windows 轻量源代码编辑器与记事本替代工具：支持多种编程语言语法高亮、标签页编辑、搜索替换、宏、插件和多语言文本处理。 | 英文 | GPL-3.0（含项目特别说明和例外条款） |

注：Monitorian 与 AutoHotkey 根目录未找到 LICENSE；未知许可证仍标记待补充，不作为收录门槛。Notepad++ 的 GPLv3 许可含项目特别说明/例外条款。


## 最终排序复核

当日新增 101 个项目的排序复核结果：原始简体中文项目 **20** 个，HTML/Web 技术优先项目 **17** 个，其他 Windows 相关项目 **64** 个。已将 Electron、Tauri 和 Svelte/WebView 前端项目纳入 HTML/Web 优先级；原生 Windows 应用即使支持预览 HTML 文件，也不因此自动归入 Web 项目。


## 2026-12-02 本轮执行结果

本轮实际新增 **100 / 100** 个项目，目标差额 **0**。主表由 121 条增加至 **221 条**。本轮新增项目中，原始简体中文项目 **8** 个；HTML/Web 优先级项目（不含已计入原始简体中文组的项目）**22** 个；其他语言项目 **70** 个。Repository ID 重复 **0** 个；新增项目均核验公开仓库元数据、README/说明及 Windows 关联证据，GitHub 元数据均显示非 Fork 且无 parent。

本轮重点补充文件管理、文件搜索、截图/OCR、PDF、格式转换、音频设备、剪贴板、系统监控、桌面增强、PowerShell 自动化、HTML/Web 开发框架、密码管理、软件包管理、远程桌面和终端工具。原始简体中文项目已置于本轮新增顺序前部，HTML/Web 项目紧随其后。许可证及第三方依赖只记录为资料；未读取许可证原文的位置保持空值，未知许可证和待核查依赖不构成排除理由。

### 本轮优先关注（最多 10 项）

1. [Filee](https://github.com/KnifeLemon/Filee) — Windows 10/11 离线多格式转换器，支持大量常见文档和媒体格式。
2. [RustDesk](https://github.com/rustdesk/rustdesk) — 自建远程桌面方案，跨平台覆盖面广。
3. [Alacritty](https://github.com/alacritty/alacritty) — 高性能跨平台终端模拟器。
4. [Yazi](https://github.com/sxyazi/yazi) — Rust 终端文件管理器，异步文件操作设计值得参考。
5. [System Informer](https://github.com/winsiderss/systeminformer) — Windows 系统资源监控与调试工具。
6. [Twinkle Tray](https://github.com/xanderfrangos/twinkle-tray) — Windows 托盘显示器亮度管理工具。
7. [MantisZip](https://github.com/mantis3d/MantisZip) — 原始简体中文 Windows 压缩解压工具，支持压缩包内预览。
8. [Hamster Archiver](https://github.com/CarlosZ16420/hamster-archiver) — 原始简体中文本地资源归档与批量校验工具。
9. [离线 PDF 工具集](https://github.com/wallechfox/offline-pdf-tools) — 原始简体中文单文件 HTML 离线 PDF 工具。
10. [快贴 KwikPaste](https://github.com/ManSanDADADA/KwikPaste) — 原始简体中文 Windows/macOS 本地优先剪贴板管理器。

### 新增项目分类

- 文件管理与搜索：多标签/双栏文件管理、元数据搜索、NTFS 索引、终端文件管理。
- OCR 与 PDF：Windows OCR、离线识别、PDF 工作台、浏览器本地 PDF 处理。
- 格式与媒体：批量文件转换、视频/音频处理、图像资源密度转换。
- 系统与效率：音频设备切换、剪贴板历史、系统监控、桌面与任务栏增强。
- 自动化与开发：PowerShell 脚本、Windows 配置、HTML/CSS/JavaScript 桌面框架和浏览器应用。
- 安全与连接：密码管理、软件包管理、远程桌面和终端工具。

写入核验完成后，JSON、CSV、README、搜索历史、日报和网页展示文件均应保持一致；网站筛选支持原始语言、技术栈、分类和项目类型。
