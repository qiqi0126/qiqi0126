# 你好，我是 qiqi0126 👋 · Hi, I'm qiqi0126

<p align="center">
  <strong>让 AI 真正动手做事：DeepSeek Harness 插件、Windows 桌面自动化、技能与独立游戏。</strong><br>
  <strong>Making AI actually do the work: DeepSeek Harness plugins, Windows desktop automation, agent skills and indie games.</strong>
</p>

<p align="center">
  <img alt="DeepSeek Harness" src="https://img.shields.io/badge/DeepSeek%20Harness-plugin%20ecosystem-2563EB.svg">
  <img alt="Windows" src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6.svg">
  <img alt="Bilingual" src="https://img.shields.io/badge/docs-bilingual%20%E4%B8%AD%2FEN-10B981.svg">
  <img alt="Open Source" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-7C3AED.svg">
  <img alt="Agent Skills" src="https://img.shields.io/badge/agent-skills-5391FE.svg">
  <img alt="Indie Games" src="https://img.shields.io/badge/indie-games-512BD4.svg">
</p>

<p align="center">
  <a href="#简体中文">简体中文</a> · <a href="#english">English</a> · <a href="https://github.com/qiqi0126?tab=repositories">全部仓库 All repositories</a>
</p>

---

## 简体中文

### 关于我

我专注做三件事：**让 AI 真正操作电脑**、**把工具链做到开箱即用**、**把想法做成能玩的独立游戏**。所有项目都提供中英双语 README、完整文档、版本发布与可复现的验证记录。

- **DeepSeek Harness 插件与工具**：云服务器、本机桌面控制、ToDesk 远控、跨 Agent 协作、兼容修复与中文化。
- **豆包本地桌面直控**：不经过虚拟桌面或云电脑，直接操控你面前这台 Windows 电脑。
- **技能与设计系统**：微信小程序全生命周期技能、朱砂鎏金红金界面工坊。
- **独立游戏**：雾港残灯（1v4 非对称对抗）与星环飞驰（3D 反重力竞速）。

### 全部项目

#### 🖥️ 桌面控制与远程

| 项目 | 简介 |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/local-desktop-control@main/com.doubao/assets/icon.png" width="40" height="40" alt="Local Desktop Control"> **[local-desktop-control](https://github.com/qiqi0126/local-desktop-control)** | 豆包本地桌面直控：直接操控 Windows 真实桌面（非虚拟桌面 / 云电脑）——截屏、OCR、UI Automation、键鼠、窗口、剪贴板与批处理。 |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-pc-control@main/assets/icon.png" width="40" height="40" alt="DSH PC Control"> **[dsh-pc-control](https://github.com/qiqi0126/dsh-pc-control)** | DeepSeek Harness 本机桌面控制：7 个 `pc_*` 工具，覆盖截屏、窗口、真实键鼠、剪贴板、UI Automation 与 19 类系统动作。 |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-todesk@main/assets/icon.png" width="40" height="40" alt="DSH ToDesk"> **[dsh-todesk](https://github.com/qiqi0126/dsh-todesk)** | 通过已打开的 ToDesk 会话操控远端电脑：13 个 `todesk_*` 工具，覆盖截图、点击拖拽、滚轮、中文输入、快捷键与剪贴板。 |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-plugin-cloud-server@main/assets/icon.png" width="40" height="40" alt="DSH Cloud Server"> **[dsh-plugin-cloud-server](https://github.com/qiqi0126/dsh-plugin-cloud-server)** | 云服务器插件：通过 SFTP 与 SSH 连接 Windows / Linux 服务器，支持上传下载、目录浏览与远程命令执行。 |

#### 🧩 DeepSeek Harness 生态工具

| 项目 | 简介 |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-cross-agent-kit@main/assets/icon.png" width="40" height="40" alt="DSH Cross-Agent Kit"> **[dsh-cross-agent-kit](https://github.com/qiqi0126/dsh-cross-agent-kit)** | 跨 Agent 协作套件：无损会话迁移、跨会话共享记忆、模型切换、Trans Agent 预设与跨会话消息。 |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-compat-fix@main/assets/icon.png" width="40" height="40" alt="DSH Compat Fix"> **[dsh-compat-fix](https://github.com/qiqi0126/dsh-compat-fix)** | DSH desktop profile 兼容性修复：快照、幂等依赖对齐、pnpm 重装、版本校验与一键完整回滚。 |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-zh-localization@main/assets/icon.png" width="40" height="40" alt="DSH Chinese Localization"> **[dsh-zh-localization](https://github.com/qiqi0126/dsh-zh-localization)** | DSH 中文化工具集：为插件详情页安全写入 `meta.detail` 指向中文文档，带自动备份、幂等回滚与本地化审计。 |

#### 🛠️ 技能与设计系统

| 项目 | 简介 |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/wechat-miniprogram-skill@main/assets/icon.png" width="40" height="40" alt="WeChat Mini Program Skill"> **[wechat-miniprogram-skill](https://github.com/qiqi0126/wechat-miniprogram-skill)** | 微信小程序全生命周期智能体技能：从注册备案到审核上线，覆盖工程、组件 API、云开发、微信支付、合规与性能。 |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/vermilion-ui@main/assets/icon.png" width="40" height="40" alt="Vermilion UI"> **[vermilion-ui](https://github.com/qiqi0126/vermilion-ui)** | 朱砂鎏金高定界面工坊：中英双语红金界面设计与实现技能，含组件、CSS、零依赖交互脚本、双语手册与可运行演示。 |

#### 🎮 独立游戏

| 项目 | 简介 |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/ember-lamp@main/assets/icon.png" width="40" height="40" alt="Ember Lamp"> **[ember-lamp](https://github.com/qiqi0126/ember-lamp)** | 雾港残灯：原创 1v4 单人非对称对抗游戏——程序化港区、五名角色、潮汐与缚魂，单文件离线可玩。 |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/orbital-rush@main/assets/icon.png" width="40" height="40" alt="Orbital Rush"> **[orbital-rush](https://github.com/qiqi0126/orbital-rush)** | 星环飞驰：原创 3D 反重力竞速——3 条赛道、3 艘飞船、4 种模式、同机双人分屏，网页版与 Windows EXE 可选。 |

### 为什么值得一看

- **完整交付**：每个仓库都有中英双语 README、独立文档、CHANGELOG、贡献与安全指南、CI 与 Release 压缩包（含 SHA256 校验和）。
- **可验证**：发布前运行测试与语法检查，CI 状态公开；未能在发布前自动执行的真机测试会在文档中明确说明。
- **中文优先**：文档、界面与错误信息以中文为先，同时提供完整英文版本。
- **持续维护**：欢迎 Issue、PR 与 Star；所有项目都在 GitHub 上持续更新。

### 支持我

如果某个项目对你有帮助，欢迎 **Star**、**Watch**、提交 Issue 或分享给需要的朋友。你的每一次 Star 都会让这些项目更容易被更多人发现。感谢支持！

---

## English

### About Me

I focus on three things: **making AI actually operate computers**, **shipping toolchains that work out of the box**, and **turning ideas into playable indie games**. Every project ships with a bilingual README, full docs, versioned releases and reproducible verification records.

- **DeepSeek Harness plugins & tools**: cloud servers, local desktop control, ToDesk remote control, cross-agent collaboration, compatibility repair and Chinese localization.
- **Doubao local desktop control**: drives the real Windows desktop in front of you — no virtual desktop, no cloud PC.
- **Skills & design systems**: a full-lifecycle WeChat Mini Program skill and a vermilion-and-gold UI craft studio.
- **Indie games**: Ember Lamp (1v4 asymmetric survival) and ORBITAL RUSH (3D anti-gravity racing).

### All Projects

#### 🖥️ Desktop Control & Remote Access

| Project | Description |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/local-desktop-control@main/com.doubao/assets/icon.png" width="40" height="40" alt="Local Desktop Control"> **[local-desktop-control](https://github.com/qiqi0126/local-desktop-control)** | Doubao local desktop control: operate the real Windows desktop directly (no virtual desktop / cloud PC) — screenshots, OCR, UI Automation, mouse & keyboard, windows, clipboard and batching. |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-pc-control@main/assets/icon.png" width="40" height="40" alt="DSH PC Control"> **[dsh-pc-control](https://github.com/qiqi0126/dsh-pc-control)** | Local desktop control for DeepSeek Harness: seven `pc_*` tools covering screenshots, windows, real mouse/keyboard, clipboard, UI Automation and 19 system action families. |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-todesk@main/assets/icon.png" width="40" height="40" alt="DSH ToDesk"> **[dsh-todesk](https://github.com/qiqi0126/dsh-todesk)** | Drive a remote computer through an open ToDesk session: 13 `todesk_*` tools for screenshots, click/drag/scroll, text input, shortcuts and clipboard sync. |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-plugin-cloud-server@main/assets/icon.png" width="40" height="40" alt="DSH Cloud Server"> **[dsh-plugin-cloud-server](https://github.com/qiqi0126/dsh-plugin-cloud-server)** | Cloud server plugin: connect to Windows / Linux servers over SFTP and SSH for uploads, downloads, directory browsing and remote command execution. |

#### 🧩 DeepSeek Harness Ecosystem

| Project | Description |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-cross-agent-kit@main/assets/icon.png" width="40" height="40" alt="DSH Cross-Agent Kit"> **[dsh-cross-agent-kit](https://github.com/qiqi0126/dsh-cross-agent-kit)** | Cross-agent collaboration kit: lossless session migration, shared cross-session memory, model switching, the Trans Agent preset and cross-session messaging. |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-compat-fix@main/assets/icon.png" width="40" height="40" alt="DSH Compat Fix"> **[dsh-compat-fix](https://github.com/qiqi0126/dsh-compat-fix)** | Compatibility repair for DSH desktop profiles: snapshot, idempotent dependency alignment, pnpm reinstall, verification and full rollback. |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/dsh-zh-localization@main/assets/icon.png" width="40" height="40" alt="DSH Chinese Localization"> **[dsh-zh-localization](https://github.com/qiqi0126/dsh-zh-localization)** | Chinese localization toolkit for DSH: safely writes `meta.detail` so plugin detail pages show bundled Chinese docs, with backups, rollback and audits. |

#### 🛠️ Skills & Design Systems

| Project | Description |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/wechat-miniprogram-skill@main/assets/icon.png" width="40" height="40" alt="WeChat Mini Program Skill"> **[wechat-miniprogram-skill](https://github.com/qiqi0126/wechat-miniprogram-skill)** | Full-lifecycle agent skill for WeChat Mini Programs: from registration and filing to launch, covering engineering, components and APIs, Cloud Development, WeChat Pay, compliance and performance. |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/vermilion-ui@main/assets/icon.png" width="40" height="40" alt="Vermilion UI"> **[vermilion-ui](https://github.com/qiqi0126/vermilion-ui)** | Vermilion UI: a bilingual red-and-gold design-engineering skill with components, CSS, zero-dependency helpers, bilingual playbooks and runnable demos. |

#### 🎮 Indie Games

| Project | Description |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/ember-lamp@main/assets/icon.png" width="40" height="40" alt="Ember Lamp"> **[ember-lamp](https://github.com/qiqi0126/ember-lamp)** | Ember Lamp: an original 1v4 single-player asymmetric game — a procedural harbor, five roles, tide and soul-binding, playable offline from one HTML file. |
| <img src="https://cdn.jsdelivr.net/gh/qiqi0126/orbital-rush@main/assets/icon.png" width="40" height="40" alt="Orbital Rush"> **[orbital-rush](https://github.com/qiqi0126/orbital-rush)** | ORBITAL RUSH: an original 3D anti-gravity racer — 3 tracks, 3 ships, 4 modes and local split-screen 2P, available as a web build and a Windows EXE. |

### Why It's Worth a Look

- **Complete delivery**: every repository ships a bilingual README, standalone docs, CHANGELOG, contributing and security guides, CI and release archives with SHA256 checksums.
- **Verifiable**: tests and syntax checks run before release and CI status is public; live-hardware checks that could not run automatically are called out explicitly in the docs.
- **Chinese-first, bilingual**: docs, UI and error messages are written for Chinese users first, with complete English versions alongside.
- **Actively maintained**: Issues, PRs and Stars are welcome; all projects keep evolving on GitHub.

### Support

If a project helps you, please **Star** it, **Watch** it, open an Issue or share it with someone who needs it. Every Star makes these projects easier for more people to discover. Thank you!