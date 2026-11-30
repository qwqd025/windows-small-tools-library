# Windows 实用小工具档案库

持续发现、核验并归档适合普通用户使用、可作为独立 Windows 桌面小工具产品化的开源项目。

## 每日目标

- 每天实际新增至少 **20 个**符合核心条件的新项目；20 指 JSON/CSV 主表成功写入并复读核验的项目数。
- 不足 20 个必须继续扩大领域、关键词、Topics、技术栈、搜索入口和分页；不能因候选达到 20 或第三方依赖暂时未知而停止。
- 不得为了凑数编造项目或降低核心条件。若 API 限流、连接器或运行时长造成阻塞，必须记录未达标和待续进度。

## 核心收录条件

1. 必须是真实、可访问的 GitHub 项目，面向普通用户的 Windows 桌面 GUI，或有明确 Windows 桌面支持证据的跨平台 GUI。
2. 功能清晰、实用，适合独立小工具产品化；排除纯网站/SaaS/服务器、纯 Linux/macOS、游戏、大型平台、框架/SDK。
3. 必须读取项目自身 LICENSE 原文；仅接受 MIT、Apache-2.0、BSD-2-Clause、BSD-3-Clause、ISC、Zlib。主体许可证不合格、缺失或无法读取原文的项目不得进入主表。
4. 核验 Windows 支持证据：README/官方文档、Windows Release、构建配置或 CI。
5. 使用 repository ID、标准化 URL、改名/迁移关系及 Fork 上游关系去重。repository ID 为主键；同一仓库改名/迁移不重复，重复 Fork 排除。
6. 功能、仓库地址、repository ID、Windows 证据、主体许可证原文位置为必填字段。

## 第三方依赖与素材风险分级

第三方依赖、字体、图标、图片、模型、编解码器及其他素材不再要求在收录前完成全部依赖树审计。不得把未知自动视为冲突。

- **normal**：已检查可见主要依赖/素材，未发现明确冲突。
- **review_needed**：主体许可证和核心条件合格，但部分依赖/素材许可未知或尚未完整审计。允许收录；必须列出具体待核查范围，不得宣称整体完全商用安全。
- **conflict_found**：已发现明确 GPL/AGPL/LGPL/MPL 或其他不兼容许可、禁止商业使用条款或明显授权冲突。排除，不进入主表。
- 主体许可证不合格仍必须排除，不受第三方分级政策影响。
- 后续每日继续补审 review_needed 项目；查明兼容后更新为 normal，发现明确冲突则更正状态并记录原因，不静默删除历史。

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

1. 确认唯一仓库 `qwqd025/windows-small-tools-library` 存在、Public、默认分支 main，且连接账号有 push 权限。
2. 读取完整历史主表、CSV、搜索历史、日报和网页源文件。
3. 多领域、多关键词、多技术栈、多入口搜索并翻页，跨查询按 repository ID 合并。
4. 先核验桌面 GUI、Windows 证据、主体 LICENSE 原文和去重，再分级记录第三方风险。
5. 符合核心条件的项目及时写入，不等待所有第三方审计完成；review_needed 必须透明标记。
6. JSON/CSV 仅追加；同步日报和搜索历史；网页兼容新字段。
7. 写入后复读并核对 JSON 可解析、CSV 行数与 JSON 项目数一致、repository ID 无重复、字段一致。
8. 达到 20 个实际新增且复读成功后才算目标完成；否则报告实际新增数、差额和待续进度。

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