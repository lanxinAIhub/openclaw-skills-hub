# OpenClaw 中文插件市场

<div align="center">

![OpenClaw](https://img.shields.io/badge/OpenClaw-Skills%20Hub-6B4EFF?style=for-the-badge)
[![GitHub stars](https://img.shields.io/github/stars/lanxinAIhub/openclaw-skills-hub?style=for-the-badge)](https://github.com/lanxinAIhub/openclaw-skills-hub/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**收录整理 OpenClaw 社区 Skills，帮助用户发现、安装和使用各类插件技能**

</div>

---

## 📖 什么是 Skill？

Skill（技能）是 OpenClaw 的插件扩展单元。每个 Skill 包含一份 `SKILL.md` 说明文件，描述其功能、触发词和使用场景。用户通过自然语言指令即可触发相应 Skill，完成特定任务。

---

## 📂 技能分类索引

### 🛠️ 基础设施 & 运维

| Skill | 名称 | 说明 |
|-------|------|------|
| `healthcheck` | 主机安全检查 | 安全审计、防火墙/SSH加固、风险暴露面检查、OpenClaw 版本状态 |
| `node-connect` | 节点连接诊断 | 诊断 Android/iOS/macOS 客户端配对失败、Tailscale/VPS 连接问题 |
| `session-logs` | 会话日志分析 | 用 jq 搜索和分析历史会话记录 |

### 📊 数据 & 分析

| Skill | 名称 | 说明 |
|-------|------|------|
| `a-share-analyzer` | A股基本面分析 | 根据股票代码获取新闻、财报、板块动态，输出综合分析报告 |
| `a-share-technical` | A股技术分析 | 获取K线/均线/MACD/KDJ/RSI/布林带，输出趋势判断和买卖建议 |
| `a-share-comprehensive` | A股综合分析 | 整合基本面+技术面，输出全面分析报告 |
| `a-share-daily` | A股每日早晚报 | 开盘前重要信息和收盘行情数据汇总 |
| `github-trending` | GitHub 热点 | 获取上周 Trending 仓库、热门语言、开发者和技术趋势 |

### 🌐 通信 & 社交

| Skill | 名称 | 说明 |
|-------|------|------|
| `qqbot-channel` | QQ频道管理 | 查询频道/子频道/成员，发布帖子/公告/日程 |
| `qqbot-media` | QQBot 富媒体 | 收发图片/语音/视频/文件 |
| `qqbot-remind` | QQBot 定时提醒 | 创建/查询/取消一次性和周期性提醒 |
| `discord` | Discord 操作 | 通过 message tool 控制 Discord 频道消息 |
| `slack` | Slack 控制 | 消息反应、固定/取消固定、频道/DM管理 |
| `imsg` | iMessage/SMS | 列出聊天记录、发送 iMessage |
| `bluebubbles` | BlueBubbles iMessage | 通过 BlueBubbles 发送和管理 iMessage |
| `wacli` | WhatsApp | 发送消息、搜索/同步 WhatsApp 历史 |

### 📝 笔记 & 知识管理

| Skill | 名称 | 说明 |
|-------|------|------|
| `notion` | Notion API | 创建/管理页面、数据库和区块 |
| `obsidian` | Obsidian 笔记 | 操作 Obsidian 库（纯 Markdown） |
| `bear-notes` | Bear 笔记 | 通过 grizzly CLI 创建/搜索/管理 Bear 笔记 |
| `apple-notes` | Apple Notes | 通过 `memo` CLI 管理 Apple Notes |
| `wiki-maintainer` | Wiki 维护 | 维护 OpenClaw memory wiki 库 |
| `obsidian-vault-maintainer` | Obsidian 库维护 | 维护 Obsidian wikilink 和 frontmatter |

### 🎵 音乐 & 媒体

| Skill | 名称 | 说明 |
|-------|------|------|
| `spotify-player` | Spotify 播放 | 终端 Spotify 播放/搜索（spogo/spotify_player） |
| `songsee` | 音频可视化 | 生成频谱图和特征面板 |
| `sonoscli` | Sonos 控制 | 发现/状态/播放/音量/分组 |

### 🗣️ 语音 & 音频

| Skill | 名称 | 说明 |
|-------|------|------|
| `openai-whisper` | 本地语音转文字 | 用 Whisper CLI（无需 API Key） |
| `openai-whisper-api` | Whisper API | 通过 OpenAI API 转录音频 |
| `sherpa-onnx-tts` | 本地 TTS | sherpa-onnx 离线文字转语音 |
| `sag` | ElevenLabs TTS | mac 风格 say UX 的 TTS |
| `voice-call` | 语音通话 | 启动 OpenClaw 语音通话 |

### 🌤️ 生活 & 智能家居

| Skill | 名称 | 说明 |
|-------|------|------|
| `weather` | 天气查询 | 获取当前天气和预报（wttr.in / Open-Meteo） |
| `openhue` | Philips Hue 控制 | 控制灯光和场景 |
| `blucli` | BluOS CLI | 发现、播放、分组、音量控制 |
| `eightctl` | Eight Sleep 控制 | 温度、闹钟、日程管理 |

### 🧑‍💻 开发 & 编码

| Skill | 名称 | 说明 |
|-------|------|------|
| `coding-agent` | 编码代理 | 委托 Codex/Claude Code/Pi 处理编码任务 |
| `github` | GitHub 操作 | 通过 `gh` CLI 管理 Issues/PR/CI |
| `gh-issues` | GitHub Issues 自动化 | 自动抓取 issues、修复并提交 PR |
| `summarize` | 内容摘要 | 总结/提取 URL/播客/本地文件的文字 |
| `canvas` | Canvas 展示 | 在 Mac/iOS/Android 设备上显示 HTML 内容 |
| `acp-router` | 请求路由 | 将自然语言请求路由到正确的 Agent 运行时 |

### 🔐 效率 & 工具

| Skill | 名称 | 说明 |
|-------|------|------|
| `1password` | 1Password CLI | 安装/登录/读取/注入密钥 |
| `clawhub` | ClawHub CLI | 搜索/安装/更新/发布 skill |
| `skill-creator` | Skill 创作 | 创建/编辑/审核 AgentSkill |
| `taskflow` | 任务流 | 跨多个子任务的状态管理和工作流编排 |
| `taskflow-inbox-triage` | 收件箱分类 | 消息意图分类和路由示例 |
| `xurl` | X (Twitter) API | 发推/回复/搜索/关注/DM/媒体上传 |
| `gog` | Google Workspace | Gmail/Calendar/Drive/Contacts/Sheets/Docs |
| `goplaces` | Google Places | 地点搜索和详情查询 |
| `trello` | Trello 管理 | 管理看板、列表和卡片 |
| `tmux` | tmux 控制 | 远程控制 tmux 会话 |
| `mcporter` | MCP 服务器 | 列出/配置/调用 MCP 服务器和工具 |
| `tavily` | Tavily 搜索 | 网络搜索、内容提取和研究工具 |
| `nano-pdf` | PDF 编辑 | 用自然语言指令编辑 PDF |
| `video-frames` | 视频帧提取 | 用 ffmpeg 提取视频帧或片段 |
| `camsnap` | 摄像头抓取 | 从 RTSP/ONVIF 摄像头捕获帧或片段 |
| `peekaboo` | macOS UI 自动化 | 捕获和自动化 macOS 界面 |
| `gifgrep` | GIF 搜索 | 搜索 GIF、提供商下载、提取静帧 |
| `blogwatcher` | 博客/RSS 监控 | 监控博客和 RSS/Atom 订阅更新 |
| `model-usage` | 模型用量统计 | Codex/Claude 各模型使用量和费用统计 |
| `oracle` | Oracle CLI | prompt + 文件打包、引擎、会话模式 |
| `ordercli` | 外卖订单查询 | Foodora 历史订单和状态查询 |
| `things-mac` | Things 3 管理 | 添加/更新项目+待办事项 |
| `apple-reminders` | Apple 提醒 | 管理 Apple Reminders |

---

## 🚀 快速开始

### 安装 Skill

```bash
# 使用 ClawHub 安装
clawhub install <skill-name>

# 或手动复制 SKILL.md 到 ~/.openclaw/skills/<skill-name>/
```

### 使用 Skill

直接用自然语言描述需求，OpenClaw 会根据触发词自动调用对应 Skill：

```
"帮我分析一下贵州茅台的股票"
"今天股市早报"
"帮我查一下北京的天气"
"监控 blogwatcher 的更新"
```

---

## 🤝 贡献指南

欢迎贡献新的 Skill！请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解如何提交 Skill。

---

## 📄 许可证

本仓库采用 MIT 许可证。
