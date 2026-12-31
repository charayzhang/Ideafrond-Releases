# 思绘 · Ideafrond — 版本发布

[Ideafrond（思绘）](https://ruirui.work/ideafrond/) 是一款本地优先、兼容 XMind 的 Windows 桌面思维导图软件：7 种结构、8 套主题，支持 LaTeX 公式、主题插图、局部富文本、像 XMind 一样的多文档标签，以及通过本地 MCP 让 OpenCode、ChatGPT 桌面版、Codex 等 AI 客户端直接读写导图。

- 官网与下载页：<https://ruirui.work/ideafrond/>
- 最新版本：<https://github.com/charayzhang/Ideafrond-Releases/releases/latest>
- 源码仓库（私人）：`charayzhang/Ideafrond`

## 下载与安装

- 仅提供 **Windows 安装版**：`Ideafrond-<version>-Setup.exe`（Windows 10 / 11 x64）。
- 双击安装即可创建桌面与开始菜单快捷方式（「思绘思维导图」）；升级时保留本地导图、标签页与设置。
- 从旧品牌「枝间 · Veylo」升级到 v1.4.0 时，首次启动会自动把 `%APPDATA%\枝间思维导图` 的数据迁移到 `%APPDATA%\思绘思维导图`。
- 安装包暂未做商业代码签名；首次运行若 Windows SmartScreen 提示“已保护你的电脑”，请点“更多信息 → 仍要运行”。

> 历史版本（v1.3.0 及更早）仍保留旧品牌「枝间 · Veylo」与旧文件名 `Veylo-<version>-Setup.exe`，GitHub 旧仓库链接会自动跳转到这里。

## 近期版本

- **v1.4.0**（2026-12-31）品牌焕新为「思绘 · Ideafrond」：安装包更名为 `Ideafrond-1.4.0-Setup.exe`，数据目录自动迁移，MCP 工具前缀更新为 `ideafrond_*`。
- **v1.3.0**（2026-12-30）多文档标签：编辑器底部标签栏同时打开多张导图，各自保留撤销历史与画布视图。
- **v1.2.0**（2026-12-29）AI 接入（本地 MCP）：14 个工具，默认「修改前确认」，支持 OpenCode、ChatGPT 桌面版与 Codex。
- **v1.1.0**（2026-12-29）LaTeX 公式、主题插图、局部富文本、可拖动关联线标签、检查更新与浅色标题栏。

完整更新说明见每个 Release 页面；本仓库只公开安装包与更新说明，源码不公开。
