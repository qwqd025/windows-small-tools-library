# Windows 实用小工具档案库

持续发现、核验并归档适合普通用户使用、可作为独立 Windows 桌面小工具产品化的开源项目。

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

收件人：`sangkl@163.com`。GitHub 写入成功并复读核验后发送。达到目标时列出当天全部新增和最多 5 个推荐；未达目标时主题必须标注“未达目标/待续”，报告实际新增与差额。写入失败不发送项目清单。

## 安全边界

唯一允许操作的仓库是 `qwqd025/windows-small-tools-library` 的 `main` 分支。严禁访问或修改 `qwqd025/ruanjiandinshi` 或其他仓库。Public 仓库不得写入凭据、Token、隐私或秘密。


## 2026-12-01 本轮执行状态

本轮实际新增 **0 / 20**，目标差额 **20**。唯一档案仓库的 Public、main、qwqd025 连接账号及 push/admin 权限均已核实。已读取历史主表、CSV、搜索历史、上一日报及网页源文件；主表保留 20 个项目，CSV 保留 20 条数据记录。

本轮没有访问任何候选项目仓库。原因是当前安全边界禁止读取任何其他仓库，而新项目核心核验又必须读取候选仓库自身的 README、Windows 支持证据和 LICENSE 原文。为遵守边界，没有进行新的候选仓库搜索或读取，也没有把未核验候选计入正式新增。上一轮搜索历史中遗留的 20 个候选已保留在 `data/search_history.json`，状态仍为待核验。

恢复条件：明确是否允许仅只读访问候选项目公开仓库进行 README、Windows 证据、LICENSE 和 Fork 关系核验；所有写入仍严格限定在本档案仓库 `main` 分支。

## 2026-12-01 新版规则执行结果

本轮按每日新增 100 个的新规则执行，实际新增 **13 个**，其中原始简体中文 **3 个**、HTML/Web 技术相关 **5 个**，距离目标还差 **87 个**。项目已按原始简体中文优先顺序写入主表；其余项目功能介绍均已整理为简体中文。搜索和核验受到本轮 GitHub 连接器调用及执行时长限制，未将未核验候选计入新增，待续查询与候选 ID 已保存至 `data/search_history.json`。
