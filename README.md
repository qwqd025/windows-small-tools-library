# Windows 实用小工具档案库

用于持续发现、筛选、核验适合开发为 Windows 桌面软件的开源项目，并维护可追溯的历史档案。

## 严格收录标准

- 必须是 Windows 桌面 GUI 软件，或明确支持 Windows 桌面的跨平台 GUI 软件。
- 面向普通 Windows 用户，功能清晰，适合独立小工具开发。
- Windows 支持必须有官方文档、发布页、构建配置或 CI 等证据。
- 必须检查仓库 LICENSE 原文；仅接受已核实的 MIT、Apache-2.0、BSD-2-Clause、BSD-3-Clause、ISC、Zlib。
- 排除 GPL、AGPL、LGPL、MPL、无 LICENSE/许可证不明、纯网站/SaaS/服务器、纯 Linux/macOS、游戏、开发框架/SDK、复杂大型平台。
- 第三方依赖、字体、图标、素材、模型许可必须单独核查。主体许可证合格不代表全部组件自动合规；未核实不得宣称完全商用安全。

## 去重规则

- 首要依据 GitHub repository ID。
- 辅以标准化仓库 URL、仓库改名/迁移关系、Fork 上游关系。
- 同一仓库改名或迁移后不得重复；重复 Fork 排除；独立仓库即使功能相似也可分别收录。
- 历史档案只追加，不删除；纠错应保留更正记录。

## 数据结构

- `data/projects.json`：主数据源。
- `data/projects.csv`：表格数据。
- `reports/YYYY-MM-DD.md`：每日执行报告。
- `index.html`：GitHub Pages 网站首页。
- `dashboard/index.html`：兼容旧入口，跳转至网站首页。

每条项目记录应包含名称、仓库地址、repository ID、功能、分类、Windows 支持证据、许可证及原文位置、第三方组件核查状态、语言、Stars、更新时间、复杂度、产品化收费方向、首次发现日期、查重结果和备注。不得编造字段；关键证据不完整的项目不得列为合格项目。

## 2026-11-30 运行统计

- 去重后的候选仓库：29
- Windows 桌面 GUI 证据初筛通过：7
- 主体 LICENSE 原文成功读取：4
- 主体与第三方许可链全部核验通过：0
- 历史重复排除：0
- 最终新增：0

本次严格执行第三方组件许可核查。已发现至少一个候选项目的依赖清单包含 AGPL 组件；其他若干候选的第三方依赖、素材或构建工具许可尚未完成核验，因此均不进入合格新增清单。明细见 `reports/2026-11-30.md`。

## 网站功能

网站直接读取 `data/projects.json`，提供关键词搜索、分类筛选、排序、统计和项目详情。数据为空时展示空状态，不生成虚构项目。网站为静态前端，不需要服务器、数据库或 API 密钥。

## GitHub Pages 发布

仓库公开地址：`https://github.com/qwqd025/windows-small-tools-library`

预期网站地址：`https://qwqd025.github.io/windows-small-tools-library/`

首次发布请在 GitHub 仓库进入 **Settings → Pages**，在 **Build and deployment** 中选择 **Deploy from a branch**，Branch 选择 `main`，目录选择 `/(root)`，然后保存。等待 Pages 部署完成后，使用上述网站地址访问。后续提交到 main 的网页和数据更新会自动发布。

## 每日流程

1. 先读取完整历史档案。
2. 搜索候选并核验 Windows GUI 支持及许可证原文。
3. 按 repository ID、URL、改名/迁移和 Fork 关系查重。
4. 只追加全部条件均满足的新项目。
5. 同步更新 JSON、CSV、每日报告和网站数据。
6. 报告搜索数、核验数、合格数、重复数、许可证排除数、其他排除数、新增数、GitHub 写入状态、邮件发送状态。
7. 推荐最值得开发的 5 个；不足 5 个则按实际数量展示。目标至少 20 个，但不足时绝不降低标准。

## 邮件

收件人：`sangkl@163.com`。仅发送已完成核验、查重并成功写入 GitHub 的合格新增项目。若当天没有合格新增项目，邮件正文只写：

> 今日没有发现符合全部条件的新项目，没有新增项目可供添加。

GitHub 写入失败时不得发送项目清单。

## 公开仓库提示

本仓库为 Public，提交内容对所有人公开。不得写入账号凭据、访问令牌、个人隐私或其他秘密信息。
