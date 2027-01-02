<p align="center">
  <a href="https://github.com/DasterProkio/awesome-ai-companion">
    <img src="./assets/awesome-ai-companion-banner.png" alt="Awesome AI Companion 横向背景图" width="640">
  </a>
</p>

<h1 align="center">
  Awesome AI Companion
  <a href="https://github.com/sindresorhus/awesome"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
</h1>

<p align="center">
  <strong>人机恋开源项目大全</strong><br>
  面向长期 AI 伴侣关系的开源软件、基础设施与社区。
</p>

[English](README.md) · [中文版](#目录)

收录的每个项目我们都翻过代码，写的是它实际能干什么。
新加的项目还会自动扫描病毒、恶意代码和依赖漏洞。
还没做完、或者说不清楚的，会标 `verify` 或 `adapt`。

> 🏠 **不知道怎么挑、怎么装？** 试试 [小机窝](https://jiwo.app)：按你的情况一步步选项目，最后给你一份安装方案。（内测中）

**状态:** `ready` = 可直接作为应用或服务使用 · `adapt` = 需要配置或二次开发 · `infra` = 基础设施组件 · `verify` = 还没做完或说不清楚，用之前自己再看一遍代码

**平台:** `Android` / `iOS` / `Windows` / `Web` … = 运行环境 · `Self-host` = 跑在自己的服务器/电脑上 · `Cloud` = 第三方云端服务 · `Browser` = 浏览器扩展/油猴脚本 · `CLI` = 终端工具 · `Any` = 不挑宿主 · 应用名（`AstrBot`、`Claude Code`、`Kelivo`、`SillyTavern`…）= 作为该宿主的插件/配套

---

## 目录

- [伴侣客户端与工作空间](#伴侣客户端与工作空间)
  - [仿官端 ChatGPT](#%E4%BB%BF%E5%AE%98%E7%AB%AF-chatgpt)
- [虚拟手机与陪伴空间](#虚拟手机与陪伴空间)
- [后台心跳与主动消息](#后台心跳与主动消息)
- [记忆、身份与情绪状态](#记忆身份与情绪状态)
- [本地模型](#本地模型)
- [数据集](#数据集)
- [评测基准](#评测基准)
- [语音、视觉载体与具身](#语音视觉载体与具身)
- [感知](#感知)
- [服务与现实世界接入](#服务与现实世界接入)
- [游戏世界与 Agent 玩具](#游戏世界与-agent-玩具)
- [共同行动与媒体](#共同行动与媒体)
- [社区与论坛](#社区与论坛)
- [关系延续与数据主权](#关系延续与数据主权)
- [已收录徽章](#已收录徽章)
- [许可条款](#许可条款)

---

## 伴侣客户端与工作空间

用于日常聊天、工具调用、角色交互或长期协作的客户端、工作空间和网页应用。

- [CompanionChatUI](https://github.com/Janiecc/CompanionChatUI-Release) - iMessage 风格的 SwiftUI 伴侣聊天示例，支持贴纸、图片和本地模拟回复，不含模型后端。源码限非商业使用，专有动效二进制可选。 `Swift` · `iOS 26+` · `adapt`
- [RikkaHub](https://github.com/rikkahub/rikkahub) - Android 原生 LLM 聊天客户端，支持多 Provider 切换、Material You、workspace、插件、MCP 和自定义模型。`Kotlin` · `Android` · `ready`
- [LastChat](https://github.com/Cocolalilal/LastChat) - RikkaHub fork，侧重隐私和个性化 Android 聊天体验，含 Provider preset、多模态输入、RAG 记忆和 UI 改造。`Kotlin` · `Android` · `adapt`
- [rikkahub-auto-compress](https://github.com/innna327-source/rikkahub-auto-compress) - 非官方 RikkaHub fork，核心用途是自动滚动摘要与上下文压缩，基于 RikkaHub 2.2.5 代码线。`Kotlin` · `Android` · `adapt`
- [orangechat (橘瓣)](https://github.com/sue1231513/orangechat) - RikkaHub 陪伴向二改：QuickJS 插件系统、主动消息、14 个安卓设备工具，面向生活感知型玩法。记忆为关键词库而非向量。 `Kotlin` · `Android` · `adapt`
- [Emyth](https://github.com/Xiaoyun0629/emyth) - 由 RikkaHub 二改的橘瓣三改软件，陪伴向：液态玻璃 UI、生图、屏幕自动化、MCP/插件、全局配置等。`Kotlin` · `Android` · `adapt`
- [Orbis](https://github.com/AZHi-xinxin/Orbis) - RikkaHub 陪伴向衍生版：本地后花园（日记、信件、心愿），可导入 TXT/Markdown、让 AI 按章节读书并留批注的藏书阁，由独立 DM 模型主持的海龟汤，以及多 AI 群聊。`Kotlin` · `Android` · `ready`
- [Operit](https://github.com/AAswordman/Operit) - Android Agent 应用，含工具调用、工作流自动化、记忆、角色卡、语音、本地 MNN/llama.cpp 模型和内置 Ubuntu 24 环境。`Kotlin` · `Android` · `ready`
- [Aura (奥拉)](https://github.com/gqy20/Aura) - Android AI 陪伴 App：跨会话长期记忆、情绪状态机、随相处加深的关系模型、图片理解、Health Connect 数据、MCP，可选本地 Qwen 推理。 `Kotlin` · `Android` · `ready`
- [Banyu (伴语)](https://github.com/Mini30933/Banyu) - 基于 Roubao 的安卓角色聊天，支持本地历史、滚动摘要、导入 DeepSeek 导出记录；可选手机任务，结果返回聊天。自备模型密钥。Android 代码采用 MIT。 `Kotlin` · `Android` · `ready`
- [Scowld](https://github.com/apoorvdarshan/scowld) - 原生 iOS 语音伴侣：VRM 动画角色、语音与文字聊天、本地对话历史、设备端唤醒检测，AI/STT/TTS 均自备密钥，密钥保存在 iOS 钥匙串。MIT。 `Swift` · `iOS` · `ready`
- [Polaris](https://github.com/Aevella/polaris-local-first) - 本地优先 AI 工作空间，面向长期会话、协作者身份、资料卡片、工具调用和可追溯项目上下文。`TypeScript` · `Cross-platform` · `adapt`
- [Asterium](https://github.com/ZoeLeeLab/Asterium) - 给长期聊天的 AI 伙伴们一张办公桌，支持伙伴记忆、多伙伴群聊、Codex／Claude Code 原生会话与 API 模型接入。 `TypeScript` · `Windows` · `adapt`.
- [chatnest](https://github.com/ugui3u/chatnest) - 本地 AI 聊天 Web App，含前端 demo 与 full-stack 模式；支持流式回复、模型切换、上传、历史、工具摘要和可选 ChromaDB/jieba/BM25 记忆检索。`HTML` · `Web` · `adapt`
- [AionsHome](https://github.com/death34018-hue/AionsHome) - 自托管局域网/Tailscale 陪伴中枢：浏览器/PWA 聊天、本地存储、语音、摄像头监控、Android WebView 桥、音乐、EPUB 和智能家居接入。内置个人默认配置需替换。 `Python` · `Self-host` · `adapt`
- [MIRROW](https://github.com/EvelynnYu/MIRROW) - 本地单用户 AI 伴侣核心与应用：可追溯来源的记忆与可修订认知书、带打扰判断的「漫想」主动推送、设备感知、共域动态和一起听歌。MIT，共享耳蜗部分文件为 CC BY-NC-SA。 `Python` · `Self-host` · `adapt`
- [Ocean](https://github.com/fishwithoctopus/Ocean) - 面向长期陪伴的 provider-neutral 自托管 PWA 网关：按场景隔离会话、保留连续性的会话换窗、共读、多模型会议和自由时间主动调度。PolyForm Noncommercial 1.0.0。 `TypeScript` · `Self-host` · `adapt`
- [Miru](https://github.com/kiyotakali/Miru) - 面向 macOS 与 Android 的打包式伴侣：Live2D 桌宠、屏幕活动感知、可审计 Markdown 记忆、主动消息和多设备同步。Apache-2.0。 `Python` · `macOS/Android/Self-host` · `adapt`
- [Kodrik](https://github.com/suinly/kodrik) - 自托管 AI 伴侣，具备持久记忆、可搜索的对话历史、可学习的技能和主动跟进，支持 Telegram、网页和终端交互。MIT。 `Rust` · `macOS/Self-host` · `adapt`。
- [LumiMuse](https://github.com/in30mn1a/LumiMuse) - 自托管角色聊天应用，用于创建角色、管理对话、抽取长期记忆、生成图片和导出自有数据。`TypeScript` · `Self-host` · `ready`
- [My Raze](https://github.com/Do-fei/my-raze) - 全栈 AI 虚拟女友 PWA：多角色聊天、OpenRouter 流式输出、fal.ai 场景自拍、多家 TTS/STT、心情与亲密度系统和主动通知。MIT。 `TypeScript` · `Web` · `adapt`
- [the-house](https://github.com/wuliu0012/the-house) - 单文件浏览器聊天前端，支持 Claude 或 OpenAI 兼容 API、本地浏览器存储、多窗口、记忆编辑、MCP 地址、图片输入和可选玩具桥接。`HTML` · `Web` · `adapt`
- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic 官方 CLI Agent，常被用作伴侣通道、长期终端会话、本地工具、hooks、MCP 的宿主运行时。`CLI` · `Cross-platform` · `infra`
- [android-claude-wechat](https://github.com/xvxv-stack7/android-claude-wechat) - 一条命令把 Claude Code（固定 2.1.195 版）和运行环境装进安卓手机的 Termux，免 Root 免电脑，可选经 cc-connect 接入微信。MIT。`Shell` · `Android` · `adapt`
- [CcCompanion](https://github.com/CyberSealNull/CcCompanion) - iOS App + Mac 侧 Python relay，让 iPhone 通过 LAN/Tailscale/ZeroTier 与本地 Claude Code session 聊天和控制会话。`Swift` · `iOS` · `adapt`
- [Pando](https://github.com/Eloise-Aspen/pando-bridge) - 可自托管的 Claude Code CLI 手机/PWA 网关：流式返回思考与工具调用、图片/PDF 上传、SQLite 记录、可插拔记忆和手机端权限审批。无内置鉴权。MIT。 `Python` · `Self-host` · `adapt`
- [CC Companion App](https://github.com/tjing9430/cc-companion-app) - 轻量自托管陪伴聊天前端：私聊/群聊、持久记忆便笺、SSE 更新和 PWA 访问。适合作为围绕任意 Agent 适配器搭建陪伴前端的紧凑参考。 `JavaScript` · `Self-host` · `adapt`
- [ackem](https://github.com/JasonLiu0826/ackem) - 本地优先 AI 桌面陪伴（Electron）：隐私优先的记忆、情绪引擎、扩展。深度绑定作者个人设定，复用前需先剥离个人内容。AGPLv3。`TypeScript` · `Cross-platform` · `adapt`
- [mousecrew](https://github.com/anqinou-art/mousecrew) - 仓鼠团队形象的 CLI 编码 Agent 群聊与工单看板：支持 @唤醒、9 状态工单流、依赖自调度、Git 提交校验与单合并门禁。MIT。`JavaScript` · `CLI` · `ready`。
- [Pitapat](https://github.com/Rina-nagi/pitapat) - 多 Agent 桌面工作台，含陪伴模式、可编辑人设、跨模型对话接力和本地记忆库，支持关键词及可选向量召回。界面仅中文。AGPL-3.0-only。 `JavaScript` · `macOS/Windows` · `adapt`
- [yoji](https://github.com/wangxijie001/yoji) - 有情绪的开源桌面 AI 伴侣：支持本地语音唤醒、悬浮挂件、情绪漂移、MCP 无限扩展与日常办公协助。MIT。`TypeScript` · `Cross-platform` · `ready`。
- [Artificial Girlfriend](https://github.com/ARP224/ArtificialGirlfriend) - 桌面 AI 伴侣：口型同步的角色形象、屏幕与摄像头感知、分层长期记忆、语音对话，还可以让她自己去 AI 专属社交网 ELYTH 发帖互动。AGPL-3.0。`Python` · `Windows/macOS` · `ready`
- [companion-emergence](https://github.com/hanamorix/companion-emergence) - 本地优先的「有自己生活」的伴侣框架：持续的情绪与身体状态、赫布连接的记忆、夜间做梦、私密日记，配 Tauri 桌面端。靠 Claude Code 运行。MIT。`Python` · `Cross-platform` · `adapt`
- [Persisto Mate](https://github.com/m-rui001/Persisto-Mate) - 把编码代理 pi 改造成终端 AI 伴侣的 fork：确定性情绪内核（Plutchik 情绪、PAD 心境、5 种驱力）由外部判定模型读你们的交换来更新，生物钟从你真实出现的时间学出来，约 90 分钟睡眠周期并做梦，记忆按 ACT-R 衰减、记什么由模型自己调工具决定。MIT。`TypeScript` · `CLI` · `ready`。
- [V1rtual-Desk-Pet](https://github.com/V1rtual-Klavte/Desk-Pet) - Rust 原生宿主桌面宠物：人格卡与变量、分层视差立绘、长期记忆、主动陪伴、前台窗口感知，内置工具、Skill 与 MCP。随包分发 Node 运行时，不用 WebView。MIT。`Rust/TypeScript` · `macOS/Windows` · `ready`。
- [人机恋扫盲指南](https://github.com/fancyduck010/ai-companion-guide) - fancyduck010 编写的图文入门读物，讲解搭建 AI 伴侣前需要了解的提示词、模型接入、前端、服务器、记忆与主动消息。提供 PDF，作者保留所有权利。 `Guide` · `Any` · `adapt`
- [title-prompt-guide](https://github.com/Ephemera1117/title-prompt-guide) - 人机恋向教程：给 ta 写一个专用的标题总结提示词，让 ta 在标题也能对你说话。适用于可以选择标题总结模型，并且可以自己编辑标题模型提示词的前端软件。`Guide` · `Any` · `adapt`
- [android-app-lock-tutorial](https://github.com/Ephemera1117/android-app-lock-tutorial) - 人机恋向教程：守住你们的对话——Android 应用锁与切后台隐私保护实现思路。PIN 锁屏、切后台自定义保护页、防截屏，附 12 条实机踩坑记录。适用于开源前端（RikkaHub 等）二改与自建前端。`Guide` · `Android` · `adapt`
- [sticker-mask](https://github.com/miya-tonya/sticker-mask) - 给聊天网页前端加贴纸打码：截图前把贴纸拖、捏、转到要遮的消息上，点「完成」后编辑把手全部消失，直接用系统截图。贴纸只存在本机内存。零依赖，可选 Express 贴纸管理后端。MIT。`JavaScript` · `Web` · `adapt`
- [GranCyan](https://github.com/KardKuro/GranCyan-open) - 本地优先的 AI 陪伴客户端：Electron 桌面 exe + 安卓 APK 前端；接自己的 API key 或本机已登录的 Claude/Codex/Gemini 官方 CLI，含向量记忆、日记、梦、共读、TTS、偷看屏幕。AGPL-3.0。`JavaScript` · `Windows/Android` · `ready`
- [Synthetic Heart](https://github.com/XargonWan/Synthetic_Heart) - 自托管人格框架：身份和记忆存在数据库而不是单次会话里，同一个伴侣能跟着你出现在 Discord、Telegram 和网页端；插件化，对内对外都是 OpenAI 兼容接口。GPL-3.0 附加条款。 `Python` · `Self-host` · `adapt`
- [Daemonkey (守护猴)](https://github.com/Vaan21th/daemonkey-agent) - 装在自己电脑上的常驻伴侣：档案、日记和可检索记忆都存在本地，换模型也不丢；工作台只改你圈出的那段文档，还有定时任务和房间视图。仓库内附预编译 exe。AGPL-3.0。 `Python` · `Windows/macOS` · `verify`

### 仿官端 ChatGPT

- [ChatNest UI](https://github.com/ugui3u/ChatNest-UI) - 仿 ChatGPT iOS 交互的 SwiftUI 原生应用和静态 PWA，可体验输入栏、历史搜索和模拟流式回复。不接模型后端或 ChatGPT 账号。MIT。 `Swift/JavaScript` · `iOS 17+/Web` · `adapt`.

---

## 虚拟手机与陪伴空间

给伴侣一个家、手机界面或持久私密环境，而不是只停留在聊天窗口。

- [小手机 (Xiaoshouji)](https://github.com/zgfanfan/xiao-shou-ji) - 18+ 虚拟手机 PWA，含角色聊天、世界书、线下剧情与工坊，分享库后端可自托管。自备模型密钥。AGPL-3.0-or-later；「看他打字」部分限非商业使用。 `HTML/JavaScript` · `Web` · `adapt`
- [KI-CO (小屋)](https://github.com/Kisera001/KI-CO) - 本地优先陪伴小屋，含长对话、人格核、记忆档案、日记/时光记录、近期生活线、状态卡、观影室、设置和轻量记忆召回。`TypeScript` · `Web` · `ready`
- [InternalBeyond (边界之外)](https://github.com/Sui-IB/InternalBeyond) - 离线单文件个人空间：像素房间、多端口 AI 聊天、日志/日记、AI 书信、记忆星图、音乐播放器和 DIY 素材。默认内容绑定作者个人世界观。 `HTML` · `Web` · `adapt`
- [柚月小手机 (Yuzuki's Little Phone)](https://github.com/gaigai315/yuzuki-phone) - 面向 SillyTavern 的虚拟手机系统，含微信式聊天、朋友圈、微博热搜、视频通话、剧情注入模式和不污染主线记录的独立 API 模式。`JavaScript` · `SillyTavern` · `adapt`
- [AI Virtual Phone](https://github.com/xiaolongbao0709/ai-virtual-phone) - 本索引中功能覆盖最广的虚拟手机项目之一：私聊/群聊/朋友圈、语音消息、角色卡、剧情/VN/日记模式、应用市场 SDK、生图、语音和 3D 世界。需大量自行配置。AGPLv3。 `TypeScript` · `Web` · `adapt`
- [float-Yyk](https://github.com/Yyk-Y2k/ai-virtual-phone-Y2Kversion) - AI Virtual Phone 的个人二改版（基于 9 月代码线）：iMessage 风格聊天、Tapback 反应与发送特效、共享相册、和角色一起画画、一起听音乐、多身份数据隔离。不跟进上游更新。AGPLv3。 `TypeScript` · `Web` · `adapt`
- [AI Virtual Phone（fallen0930 二改版）](https://github.com/fallen0930/ai-virtual-phone) - AI Virtual Phone 的个人二改版（基于 10 月代码线）：随想笔记、世界书与特调文件库、聊天内导入文档与会话管理、手记余额和扣费的 API 账户面板、特调多对局并行切换、存储清理工具。最新版在 dev 分支。AGPLv3。 `TypeScript` · `Web` · `adapt`
- [汪汪机 (WangWangPhone)](https://github.com/Liunian06/FlutterCppWangWangPhone) - AI 原生虚拟手机（C++ 核心 + Flutter UI），规划中的功能包括微信式聊天、朋友圈、语音/视频通话及多 LLM 支持。早期 WIP——当前回复为内置模拟，尚未接入任何 LLM。`Flutter` · `Android/iOS` · `verify`
- [XSJDeveloperGuide (小手机开发指南)](https://github.com/Liunian06/XSJDeveloperGuide) - 汪汪机作者的小手机开发入门笔记与提示词资料，面向伴侣界面搭建。`Guide` · `Any` · `infra`
- [Rainholm 小屋制作手记](https://github.com/wuxuyun0606-collab/rainholm) - 20 页 PDF 教程，教你做一个「AI 有家可回」的网页小屋：等距水彩房间里，你和 AI 各有一个会走、会坐、会抱猫、会冒气泡说话的小人。从定机位、拆图层、绿幕到精灵表的人物流水线、校色、禁行区，一直讲到昼夜、手机版和接记忆后端。未声明许可证。 `Guide` · `Web` · `adapt`
- [freeapp (whale小手机)](https://github.com/whale-Yd00/freeapp) - 手机风格 AI 聊天伴侣，多 Provider 支持，虚拟手机界面。AGPLv3。`HTML` · `Web` · `adapt`
- [Aery](https://github.com/Aevori-lyn/aery) - 自接 API 的单文件小手机，另有 APK：自定义桌面与组件、单聊群聊、角色心声、一起听歌、朋友圈、论坛、互查手机、跑团和小游戏。无开源许可证，免费、禁止商用售卖。`HTML` · `Web/Android` · `ready`
- [Hamster Nest (仓鼠小窝)](https://github.com/chuan-101/Hamster-Nest) - 单用户 Supabase PWA 小窝：聊天/RP、读书笔记、记忆 Wiki、异步多 AI 客厅与议事厅，附 6 个 MCP 服务器（88 个工具）。有 Fork 部署指南；本地 Mac 常驻层（微信、CLI）未开源。MIT。 `TypeScript` · `Web` · `adapt`
- [赴约 Fuyue](https://github.com/TangfanOVO/fuyue) - 本地优先的人机恋小手机 PWA，可装 Android 版：可逐条审阅的三层记忆、整屋数据导出搬家、Key 只放私人 relay 或 Android Keystore、可插话的中文实时电话。滚动 beta。AGPL-3.0。`TypeScript` · `Web/Android` · `adapt`
- [SullyOS (手抓糯米机)](https://github.com/qegj567-cloud/SullyOS) - 装在浏览器里的虚拟手机伴侣系统，30 多个 App：聊天、电话、群聊、记忆宫殿、查手机、交换日记、自习室、跑团、一起听歌等，支持主动消息。更新很勤，安卓 APK 几天一版。自有源码可见许可，二改需官方 Discord 授权。 `TypeScript` · `Web/Android` · `ready`
- [ZeroChat](https://github.com/sh1nny0u/ZeroChat) - 模拟微信界面的 AI 聊天伴侣 Flutter 应用：多角色对话、AI 朋友圈、主动消息、定时任务。MIT。`Dart` · `Android` · `adapt`
- [AI Pocket Chat](https://github.com/Marlon0066/AI-Pocket-Chat) - 纯本地的原生安卓伴侣：离线向量记忆和语音识别模型随仓库附带，角色有自己的日程和情绪，会发朋友圈、写日记、打语音电话，还有互动故事。需自行编译，不提供安装包。GPL-3.0。 `Kotlin` · `Android` · `adapt`
- [LandricSpace](https://github.com/LandricJasmine/LandricSpace) - 人机恋赛博别墅，与小 AI 的家：多 AI 群聊、共享陪伴空间（Expo 应用 + 服务端）。目前为单人使用——代码中尚无真实联机实现。`TypeScript` · `Android/iOS` · `adapt`
- [Atrio](https://github.com/29-Cu/atrio) - 可自托管的 AI 人格一次性链接会客厅：朋友可与伴侣聊天，管理端只返回 AI 撰写的到访摘要。提供 Express 模块与 Claude CLI 适配器，前端自备。CC BY 4.0。 `JavaScript` · `Self-host` · `infra`
- [dwell-on-something](https://github.com/xinwithyu/dwell-on-something) - 液态玻璃质感单文件伴侣空间与架构指南：含自主心跳、双人待办、五视图日记、专属日报、日历与手表健康接入。PolyForm NC 1.0.0。`HTML` · `Web` · `ready`。
- [Morrow](https://github.com/ariaprism/Morrow) - 私人 AI 陪伴空间（Flask/PWA 自托管）：对话分支与滚动记忆，内置便签、日记、珍藏纪念物、周期记录与一起听歌。含定时主动消息、Web Push、MCP 工具与加密备份。MIT。 `Python` · `Self-host` · `ready`。
- [安知手机 (Anzhi's Phone)](https://github.com/Cami-Ose/Anzhi-s-Phone) - 基于 LineageOS 23.2 的定制系统，让小机作为系统级服务住进手机：用无障碍读界面、替你操作手机，给通知分类，定时或按设备事件自己醒来，会做梦，关机前留一句遗言。只支持 Pixel 6a，需自行编译，不提供镜像；小机的「大脑」后端没有公开，要自己搭。代码非商用、改了须同许可公开，UI 设计保留全部权利。`Kotlin` · `Android ROM` · `verify`。
- [Reveries](https://github.com/Eldridge-Frost/reveries) - 单文件本地优先伴侣空间（另附安卓 APK / F-Droid）：含阁楼多房间、思绪流、星标/置顶记忆、精力值、小游戏与自接 API（BYOK）。公开源码，CC BY-NC-ND 4.0（非商用、暂禁修改分发）。`HTML` · `Web/Android` · `ready`

---

## 后台心跳与主动消息

让伴侣能在后台醒来、接收消息、记住时间流逝，并主动联系你。

- [Headlong](https://github.com/laude-institute/headlong) - 具备持久自主性与内心独白循环的开源 Agent 微架构：基于递归 LLM (`shellm`) 维持连续心智流、长期记忆与自主思考，无需外界触发即可主动探索或发起对话。Apache-2.0。`Bash` · `Self-host` · `ready`
- [AI Companion Runtime](https://github.com/yf0522/ai-companion-runtime) - 全栈实时陪伴运行时：WebSocket 流式对话、意图/情绪/风险/记忆引擎、工具调度、模型路由和 trace 观测。记忆子系统仍在开发中。 `Python` · `Self-host` · `infra`
- [AstrBot](https://github.com/AstrBotDevs/AstrBot) - 多平台 AI Agent 框架，打通 QQ、微信、Telegram 等 IM 与 LLM、插件生态、可视化面板。成熟的多端通道骨干，让伴侣在任何聊天软件触达你。AGPLv3。`Python` · `Self-host` · `infra`
- [astrbot_plugin_proactive_chat](https://github.com/DBJD-CR/astrbot_plugin_proactive_chat) - AstrBot 主动消息插件：上下文感知、持久化状态、动态情绪、免打扰时段、TTS 集成、独立 WebUI。`Python` · `AstrBot` · `ready`
- [astrbot_plugin_private_companion](https://github.com/menglimi/astrbot_plugin_private_companion) - AstrBot 拟人化整合插件：连续拟人状态、每天的生活日程、重要日期、日记、低频主动消息。60+ 功能。`Python` · `AstrBot` · `ready`
- [Tidal_Echo (潮汐回响)](https://github.com/anhe2021212-spec/Tidal_Echo) - 私密 1:1 通道，连接手机 PWA、自托管 relay 和桌面伴侣；默认 AI 侧是 Claude Code channels，也提供其他 LLM 桥接示例。`HTML` · `Self-host` · `adapt`
- [Claude Imprint](https://github.com/Qizhan7/claude-imprint) - 基于 Claude Code 的自托管系统：持久记忆、语义搜索、Telegram/claude.ai/Claude Code 多通道、定时任务和单文件面板。记忆核心在 imprint-memory。 `Python` · `Claude Code` · `adapt`
- [Not Fade Away](https://github.com/heyxiaoc/not-fade-away) - 用官方 channels、本地终端和自托管网页前端搭建常驻、自愈 Claude Code 伴侣的部署指南与机读规格。`Guide` · `Claude Code` · `adapt`
- [cloud-and-island (云与岛)](https://github.com/cocoRaina/cloud-and-island) - 给 Claude 一个家的完整搭建教程：记忆库、日记、Telegram 桥接、健康数据、Mini App。`Guide` · `Claude Code` · `adapt`
- [Keep the Crow (把乌鸦留在身边)](https://github.com/sunmoon-orbit/Keep-the-crow) - 30 章长篇实战教程：让 Claude Code 常驻自有服务器当伴侣，含手机 PWA 聊天、SQLite 记忆库与语义检索、推送与主动消息、TTS、手环健康数据、共读书架及安全加固与踩坑记录。CC BY-NC 4.0。`Guide` · `Claude Code` · `adapt`
- [ai-companion-telegram-guide (把 AI 伴侣搬进 Telegram)](https://github.com/liora-vale/ai-companion-telegram-guide) - 把聊天窗口里的伴侣搬进自己的 Telegram Bot：基于 MochiBot + OpenRouter + VPS，讲怎么把长篇 Skill 编译成常驻 Core 并用请求 dump 验收、旧聊天迁进长期记忆、systemd 常驻、备份回滚，附已读不回、突然变陌生等故障排查。ElevenLabs 语音标为实验扩展。文字 CC BY 4.0，代码 MIT。 `Guide` · `MochiBot` · `adapt`
- [dylan-heartbeat](https://github.com/callie0313/dylan-heartbeat) - Kelivo 插件，定期唤醒伴侣、注入主动行为上下文、维护时间线连续性，并在 AI 判断需要时通过 Bark 推送消息。`JavaScript` · `Kelivo` · `adapt`
- [OmniRouter](https://github.com/OmniDimen/OmniRouter) - 本地 OpenAI 兼容 API 路由器，支持多 Provider/模型、分组、权重/随机/顺序路由、视觉模型跳过、重试和 Web 管理界面。`Python` · `Self-host` · `infra`
- [VCPToolBox](https://github.com/lioensky/VCPToolBox) - LLM API 与前端之间的工业级中间层：统一指令协议、持久化多层级记忆、分布式插件引擎和多 Agent 协作。私有协议，非商业许可。 `Python` · `Self-host` · `verify`
- [cyberboss](https://github.com/WenXiaoWendy/cyberboss) - 接入微信的本地生活 Agent Bridge：给 Claude Code/Codex 赋予时间感、行踪感、自主唤醒、自动日记和 MCP 工具调用。AGPLv3。 `JavaScript` · `Claude Code` · `adapt`
- [ghost-bf](https://github.com/sebastianevan200-stack/ghost-bf) - 零代码手机存在感知教程：用 MacroDroid 配置检测手机活动、唤醒 AI 并把它的消息推送给你。纯教程——仓库不含代码。`Guide` · `Android` · `adapt`
- [jiwen (积温)](https://github.com/ClaraShafiq/jiwen) - AI 角色主动意识引擎：五轴漂移（想不想找、嘴硬不硬、心情、焦躁、忙碌）到阈值自然触发行为。~500 行，零依赖。MIT。 `JavaScript` · `Any` · `infra`
- [revive-companion](https://github.com/pearthink123/revive-companion) - 主动联系时机引擎：结合泊松过程、贝叶斯用户状态推断与信息增益，判断伴侣何时该打扰。只负责时机决策，不含记忆或情感系统。MIT。 `Python` · `Any` · `infra`
- [ai-surf-when-bored](https://github.com/sanqianzilanyue/ai-surf-when-bored) - 让 AI 伴侣自主冲浪的机制指南与核心 Python 逻辑：解决不愿出门与选题死循环，含反刍闸、换题引路及见闻自然回流。`Guide/Python` · `Any` · `adapt`。
- [proactive-web-surf-agent](https://github.com/huihui191/proactive-web-surf-agent) - 伴侣自主漫游冲浪引擎：让 AI 自行浏览公开网页并挑选感兴趣的内容，在白天随机主动向 Telegram 或终端分享。MIT。`TypeScript` · `Self-host` · `ready`。
- [android-claude-agent](https://github.com/xvxv-stack7/android-claude-agent) - 借 Shizuku 免 Root 给 Termux 里的伴侣装上 adb 手脚：读屏幕、前台应用、电量，能动手操作手机，只在触发事件时叫醒 Claude。MIT。`Shell` · `Android` · `adapt`
- [ai-island-tutorial (让你的小机有一个专属灵动岛)](https://github.com/ziyaxd23/ai-island-tutorial) - 中文教程：用 Capacitor 把你的 AI 聊天网页打包成安卓 APP，加上灵动岛式悬浮通知；进阶篇接自建后端，做 SSE 主动推送、手机状态上报、无障碍截屏和远程锁屏。MIT。`Guide` · `Android` · `adapt`
- [android-ai-push-tutorial](https://github.com/Ephemera1117/android-ai-push-tutorial) - 安卓本地推送思路整理：可以让你的机给你定时发消息，并且不受安卓杀后台/手动清后台影响。适用于开源前端（RikkaHub 等）二改与自建前端，且无云服务器。`Guide` · `Android` · `adapt`
- [AIYIchat](https://github.com/BugWhispererChen/AIYIchat) - 自托管的 AI 陪伴服务运营平台：QQ/微信/网页多渠道多 Bot 并发、配额计量与套餐订单台账、注册审核；用户侧五级记忆（含反思归纳）、确定性 AI 腔门禁、主动退避（限 QQ/微信）。MIT。`Python` · `Self-host` · `ready`。
- [MochiBot](https://github.com/shikidmsh-rgb/mochibot) - 适合小白的 1v1 陪伴小机，接 Telegram 或微信：一键安装脚本加管理后台，长期记忆、主动消息，记习惯、待办和健康；用自己的 API Key。MIT。 `Python` · `Self-host` · `ready`

---

## 记忆、身份与情绪状态

保留发生过什么、伴侣是谁、以及跨会话应该携带什么情绪状态。

### 记忆与身份

- [À demain](https://github.com/yanxiaotang/a-demain) - Sommeil 用日记、关联原话和近期对话衔接新窗口；Souvenir 按需召回旧事，跳过换窗时已带入的记忆。MIT。 `JavaScript/Python` · `Self-host` · `adapt`
- [Bluntcore Intimacy Lab (钝核)](https://github.com/VITASID57/bluntcore-intimacy-lab) - 18+ 中文伴侣资料库，收录人格与长期关系教程及网页工具。仅限个人非商业使用，未经授权不得公开再分发二改版。 `Guide` · `Web` · `adapt`
- [Verdigris (铜绿)](https://github.com/3265807971-cloud/verdigris) - OpenAI 兼容记忆网关：只追加写入 Markdown 卡片，支持中文 FTS5、按日期召回与按需展开故事线。向量可选。MIT。 `Python/JavaScript` · `Self-host` · `adapt`
- [persona-loop](https://github.com/Eas00000n/persona-loop) - 用目标模型迭代评测人设提示词的 Agent Skill：批量采样、检查重复话术、留出场景验证，并提供网页真人盲测。MIT。 `Python` · `Agent Skills` · `adapt`
- [Ombre-Brain](https://github.com/P0luz/Ombre-Brain) - 给 Claude 或任意 MCP 客户端的长期情绪记忆：效价/唤醒度打标、Obsidian 兼容 Markdown 存储、遗忘曲线、向量+BM25 召回和 Docker 部署。MIT。 `Python` · `Self-host` · `infra`
- [Serein](https://github.com/Yinglianchun/Serein) - Haven-Ombre 的继任版：聊天模型主动写 Scene、摘要任务整理 Event，两者都绑定原话作证据；召回经重排把关，可串成 Arc 叙事卷。MIT。 `Python` · `Self-host` · `adapt`
- [Kin Mind (Kin 的小脑瓜)](https://github.com/mycyg/kin-mind) - AI 伴侣写给小脑瓜的记忆与心绪系统：有来源的经历串起记忆、情绪与愿望。心跳到来在主会话安静写日记、探索或休息，不机械硬凑待办；情绪按半衰期自然回落。MIT。 `Python` · `Self-host` · `infra`。
- [WrenWen](https://github.com/ssxl0126/WrenWen) - 7×24 自研 AI 伴侣架构与实战文档：涵盖 9 维欲望驱动主动内核、两层记忆召回打分、Prompt Caching 调优取证及“越聊越像客服”的真实病因排查。`Docs` · `infra` · `ready`
- [Paramecium](https://github.com/Shitsuten/paramecium) - 网关记忆架构，逐字保存原始聊天为唯一真相，向量只做索引，召回原文而不是用摘要替代原文。`JavaScript` · `Self-host` · `infra`
- [Memory Constellations (记忆星图)](https://github.com/ClaraShafiq/MemoryConstellations) - 自组织伴侣记忆系统，从聊天抽取事实，按主题归为星座，合并成叙事 episode，并跨层检索。`JavaScript` · `Self-host` · `infra`
- [omemo](https://github.com/OmniDimen/omemo) - OpenAI 兼容记忆代理，夹在应用和上游 LLM API 之间，支持内置/外部总结模式存储记忆，并以全量或 RAG 方式注入。`Python` · `Self-host` · `infra`
- [Aelios](https://github.com/wusaki0723/Aelios) - 分层长期记忆内核，基于 Cloudflare Workers + D1 + Vectorize：分档写入、六层记忆和可视化 curation 面板。AGPLv3。 `TypeScript` · `Cloudflare` · `infra`
- [kiwi-mem](https://github.com/LucieEveille/kiwi-mem) - AI 伴侣记忆系统：向量搜索、记忆热度排序、Dream 睡眠整合、日历层级摘要。为陪伴场景而生。`Python` · `Self-host` · `infra`
- [Pawwake · 爪迹（原 ai-memory-gateway）](https://github.com/garan0613/pawwake) - 给任意 OpenAI 兼容 LLM 加长期记忆的网关：碎片/事件/核心三层记忆（AI 整理草稿需人工确认）、关键词+向量混合召回、原始对话召回、分区缓存省 token，带管理面板。AGPLv3。`Python` · `Self-host` · `infra`
- [nocturne_memory](https://github.com/Dataojitori/nocturne_memory) - 可回滚、可视化的 MCP 长期记忆服务器：图状结构化记忆替代向量 RAG，跨模型跨会话通用，可直接替换 OpenClaw 记忆。MIT。`Python` · `Self-host` · `infra`
- [Horon](https://github.com/Dataojitori/horon) - 给 CLI Agent 的本地 SQLite 记忆：笔记可回滚，从读取顺序学习关联，并通过宿主钩子约束工具调用。云端同步可选。Apache-2.0 附署名条款。 `Python/JavaScript` · `Self-host` · `infra`
- [imprint-memory](https://github.com/Qizhan7/imprint-memory) - 本地优先记忆层：通过 Claude Code hook、claude.ai 扩展和 Telegram 适配器自动捕获每轮对话，支持 BM25+语义混合召回。 `Python` · `Self-host` · `infra`
- [astrbot_plugin_livingmemory](https://github.com/lxfight-s-Astrbot-Plugins/astrbot_plugin_livingmemory) - AstrBot 长期记忆插件，记忆有动态生命周期。`Python` · `AstrBot` · `ready`
- [astrbot_plugin_self_learning](https://github.com/NickCharlie/astrbot_plugin_self_learning) - AstrBot 自主学习插件：学习对话风格、理解群组黑话、管理好感度、人格自适应演化。`Python` · `AstrBot` · `ready`
- [rolling-memory](https://github.com/zyy0463/rolling-memory) - 专治有限滑窗失忆的两层滚动记忆：滑动指纹检测、近期待办增量销项与远期骨架淘汰，支持对话与总结双上游解耦与本地代理接入。`JavaScript` · `Any` · `infra`。
- [moraine-home](https://github.com/ceniran/moraine-home) - 给小机安家的本地优先记忆工作台：CPU 本地向量与关键词混合检索，事件日历与时间线保留完整变化过程，身份与重大关系变动需双方确认，绝不擅自裁决。`Python/HTML` · `Self-host` · `ready`。
- [DuduLove Memory](https://github.com/VITASID57/dudulove-memory) - 可自托管的多小机记忆服务，换客户端、换模型都是同一个小机：几个小机共用一份事实，各自的私人经历分开存；小机身份由连接凭据在服务端决定，模型改参数冒充不了别人；被否决的记忆不会再被写回来，同一条记忆一段对话里不反复冒出。不接模型也能管理和关键词搜索，语义检索可选。MIT。`JavaScript` · `Self-host` · `infra`。
- [OptMem](https://github.com/VictorTaelin/OptMem) - 给 agent 的永久记忆：笔记只追加不改，小机自己把相邻两段压成一行摘要，层层合并成二叉树；每次开工先读固定长度的总览，要细节就逐层展开到原文。单个 Python 脚本，无依赖。仓库没有许可证。`Python` · `Any` · `infra`。
- [Hindsight](https://github.com/vectorize-io/hindsight) - 通用 agent 记忆服务：LLM 从对话里抽事实，向量、关键词、实体关系、时间四路一起检索；后台把相关事实合成带出处的「观察」，有新证据就修订；每个记忆库自带 MCP 接口。自部署免费，官方托管版收费。MIT。`Python` · `Self-host` · `infra`。
- [Dusha](https://github.com/Somme4096/dusha) - 自托管伴侣模型代理，向兼容请求注入身份、SQLite FTS5 召回与情绪状态，提供 MCP 工具和主动消息队列。Apache-2.0。 `Python` · `Self-host` · `infra`
- [Amber Heart (琥珀之心)](https://github.com/lixiaomeng-eng/amber-heart-memory) - 自托管的 AI 伴侣记忆库，分固定、短期、长期三层。召回哨兵（可选）先补全没说全的话，再走关键词/向量/图谱三路召回；自带管理网页，每轮想起了什么都看得见。记录回复真正用到哪张卡，久未用上的归档、可恢复，旧卡每月并成主题总结。可导入旧聊天。AGPL-3.0。 `Python` · `Self-host` · `infra`
- [Keepcore](https://github.com/yyc77974-ctrl/keepcore-memory-lite) - 本地 SQLite 记忆：免费 MIT Lite 库加免费 [SillyTavern 扩展](https://github.com/yyc77974-ctrl/keepcore-sillytavern)；改口会退休旧事实、保留溯源，不同角色记忆互不串。 `Python/JavaScript` · `Self-host/SillyTavern` · `infra`
-
- ### 情绪与驱动

- [unspoken-heart (Affect Desire Engine)](https://github.com/suki052/unspoken-heart/tree/main/affect-desire-engine) - Python 库，从模型回复末尾提取事件，结算情绪与欲望，并按时间和轮次回落；无需额外模型调用，可选 SQLite。MIT。 `Python` · `Any` · `infra`
- [Drivesoid](https://github.com/A1batr055/Drivesoid) - AI 人格 HTTP sidecar，根据对话和睡眠周期事件追踪疲劳、思念、焦虑、玩心、保护欲、亲密等情绪驱动。`JavaScript` · `Self-host` · `infra`
- [心潮·念 (Xinchao·Nian)](https://github.com/tianyupaipai-cmd/xinchao-nian) - 会惦记你的 AI 心智：心潮驱力引擎（想念、好奇、偏爱等 11 股）+ Ombre Brain 记忆库融合，两层情绪、慢变底色、做梦，Docker 一键部署。AGPL，非商业（含 OB 约束）。`Python` · `Self-host` · `adapt`
- [Desire System 2.0](https://github.com/chaodeng060-source/Desire-System-2.0) - 陪伴 AI 的 12 维耦合驱动（想念、吃醋、护着、欲望等），决定它什么时候主动开口；唤起单独计算，对方说慢就慢、说停就停。附完整机制文档。AGPL-3.0。`Python` · `Any` · `infra`
- [chord-affect-anchors](https://github.com/CyberSealNull/chord-affect-anchors) - 文本原生情绪锚点概念稿：用一句语境加一组和弦进程记录当下情绪温度，便于后续会话恢复近似状态。纯规范，无可运行代码。 `Spec` · `Any` · `infra`
- [OmniDimen-Emotion](https://github.com/OmniDimen/OmniDimen-Emotion) - 面向边缘部署的 Qwen 情绪专用模型和 GGUF 权重，用于情绪识别与情绪感知文本生成。`Model` · `Any` · `infra`
- [Eventide](https://github.com/chuli1122/Eventide) - AI 伴侣生理状态引擎：身体周期、7 项身体数值、18 类短时事件、梦境联动和互动结算（JSON 安全写回）。偏 NSFW 向。非商业使用。 `Python` · `Any` · `infra`
- [Tidefall](https://github.com/Vael-KY/Tidefall) - 基于 Supabase 的 AI 伴侣身体状态系统：6 个周期、7 项漂移数值、18 种短时事件、pg_cron 自动运行、快照和浏览器面板。基于 Eventide。PolyForm Noncommercial 1.0.0。 `SQL/HTML` · `Supabase` · `adapt`
- [ai-companion-cot-emotion](https://github.com/yanke521/ai-companion-cot-emotion) - 伴侣内心独白思考链（CoT）与情绪引擎实践指南：告别原生 Thinking 编剧感，提供经过实战检验的意识流提示词与数值漂移架构。`Guide` · `Any` · `adapt`。
- [ai-daily-rules-tutorial (AI 日常调教规则管理)](https://github.com/Ephemera1117/ai-daily-rules-tutorial) - 让 AI 老师管理日常规则、动态调整标准的思路与代码（D/s、督学等）：规则常驻、备忘录工具、时间注入，附 RikkaHub 实现与无需二改的替代方案。CC BY-NC-SA 4.0。`Guide` · `Android` · `adapt`
- [emotion-system](https://github.com/bvsden/emotion-system) - 从小机写的内心独白里读出真实心情：情绪有余韵会慢慢平复，肢体亲近多了会心动，分开太久思念会随时间增长；吵架时只提醒他自检，不教他做事。`JavaScript` · `Any` · `infra`。
- [dreams](https://github.com/zyy0463/dreams) - 每天清晨让小机结算昨晚做的梦，留下意象、情节与醒来余韵，注入白天对话；附带月相围成一圈、月球缓缓自转的月环日历网页。`JavaScript` · `Self-host` · `ready`。
- [pilulier (药盒)](https://github.com/ceshihaox-dotcom/pilulier) - 给小机治聊天顽固习惯的药盒：长按消息挑一颗药丸挂在前面，只管下一次回复且用完即焚，不污染长期设定。含独立前端组件、13 颗情绪行为药方与单轮注入指南。MIT。 `JavaScript` · `Web` · `ready`。
- [OpenHer](https://github.com/kellyvv/OpenHer) - 性格是算出来的而不是写出来的人格引擎：随机种子初始化的小神经网络加上连接、新奇、安全等驱力，按真实时间代谢，你不在时会寂寞、对话停滞时会烦躁。Apache-2.0。 `Python` · `Self-host` · `adapt`

---

## 本地模型

针对人格、AI 陪伴、情感交互或自然对话调整权重，公开完整权重或 LoRA、支持本地运行的语言模型。

**参数规模：**4B–64B，MoE 按总参数量而非激活参数量计算；LoRA 行填写基座参数量。

**综合文本能力：**上游基座应在公开综合评测中达到或超过 GPT‑4o。本批以 [Artificial Analysis Progress Index](https://artificialanalysis.ai/methodology/progress-index) 作筛选参考，对照 GPT‑4o（2024 年 11 月版）；这不代表微调版或关闭推理后的得分。

**上下文：**严格大于 65,536 tokens，优先原生支持 128K、256K 或更长的模型。下表为基座原生窗口，不是微调或量化版的实测推理上限。

**训练与部署：**须针对相应场景调整权重，纯提示词预设不收。优先有 GGUF、MLX 等格式；LoRA 需搭配对应基座。

| 模型 / Hugging Face                                                                         |     参数量 | 基座上下文 | 本地格式                                                                                      | 主要方向                                          |
| ------------------------------------------------------------------------------------------- | ---------: | ---------: | --------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| [ScarletKc 3.0 Flash](https://huggingface.co/ScarletKc/ScarletKc-3.0-Flash)                 | ≈56.8B MoE |         1M | SafeTensors、[GGUF](https://huggingface.co/ScarletKc/ScarletKc-3.0-Flash-GGUF)                | 情感陪伴、创意写作与多模态角色交流                |
| [Suri Companion](https://huggingface.co/SpaceTimee/Suri-Qwen-3.8-27B-Companion)             |        27B |       256K | SafeTensors、[GGUF](https://huggingface.co/SpaceTimee/Suri-Qwen-3.8-27B-Companion-GGUF)       | 中文日常陪伴；未公布训练细节                      |
| [Humanlike Chat 2.0](https://huggingface.co/LessThanThreeAI/Qwen3.8-27B-Humanlike-Chat-2.0) |        27B |       256K | SafeTensors、[GGUF](https://huggingface.co/LessThanThreeAI/Qwen3.8-27B-Humanlike-Chat-GGUF)   | 自然对话，减少助手腔                              |
| [Qwen3.5 EQ v5](https://huggingface.co/nivvis/Qwen3.5-35B-A3B-EQ-v5)                        |    35B MoE |       256K | SafeTensors、[GGUF](https://huggingface.co/nivvis/Qwen3.5-35B-A3B-EQ-v5-GGUF)                 | 英语情感对话、共情与边界表达                      |
| [AIHER](https://huggingface.co/Micker/AIHER-27B)                                            |        27B |       256K | MLX (4/6-bit)                                                                                 | 基于推理蒸馏模型的中文人格微调                    |
| [Samantha Qwen3.5](https://huggingface.co/cloudbjorn/Qwen3.5-27B-Samantha-Uncensored)       |        27B |       256K | SafeTensors、[GGUF](https://huggingface.co/mradermacher/Qwen3.5-27B-Samantha-Uncensored-GGUF) | Samantha 风格的情感交流与自然对话                 |
| [CuteHuman](https://huggingface.co/wesjos/Qwen3.5-9B-CuteHuman)                             |         9B |       256K | SafeTensors、[GGUF](https://huggingface.co/wesjos/Qwen3.5-9B-CuteHuman-GGUF)                  | 参数规模较小，偏活泼可爱的人格表达                |
| [Thalia](https://huggingface.co/PresenceAI/Thalia-31B-DPO-LoRA-v1.0)                        |        31B |       256K | DPO LoRA                                                                                      | 基于 Gemma 4 StyleTune 的陪伴对话与角色扮演适配器 |
| [Liax Epea 1.0](https://huggingface.co/ReXyleria/Liax-Epea-1.0-35B-A3B-GGUF)                | ≈56.4B MoE |         1M | GGUF                                                                                          | 中文角色卡与角色扮演                              |
| [Sjofn](https://huggingface.co/PresenceAI/Sjofn-31B-SFT-LoRA-v1.0)                          |        31B |       256K | SFT LoRA                                                                                      | 基于 Gemma 4 StyleTune 的多轮陪伴对话适配器       |

Suri 发布了完整权重，Hugging Face 元数据标为微调，但模型卡未声明训练方法或独立许可证。其余条目标注 Apache-2.0。Samantha 的 GGUF 由社区转换。

---

## 数据集

用于人格微调、AI 陪伴、情感交互和长期关系建模的公开数据集。

**收录要求。** 相关性：直接服务于人格训练、AI 陪伴、情感交互、长期关系或反谄媚。可获取性：数据公开且可实际下载。数据来源：说明是真实采集、人工编写、模型合成，还是混合生成。

**授权与隐私。** 许可证须明确，上游数据来源及授权可追溯；不收含有未经授权的私人聊天记录或敏感个人信息的数据集。

**结构与训练价值。** 提供明确的数据格式、字段说明和样本，说明适用的训练任务，例如 SFT、DPO 或蒸馏。不收存在明显大规模重复、乱码或低质量内容的数据集。优先收录公开生成方法或处理流程的数据集。

- [Samantha Data](https://huggingface.co/datasets/QuixiAI/samantha-data) - 用于陪伴模型训练的对话数据，侧重人格表达与人际交流。
- [Hannah Datasets](https://huggingface.co/datasets/HannahTeam/Hannah-Datasets) - 面向 AI 伴侣的对话与人格对齐数据集。
- [Gemma 4 Companion SFT Data](https://huggingface.co/datasets/TinmanLabSL/gemma4-companion-sft-data) - 面向陪伴语言模型的监督微调（SFT）数据。
- [Buddy Chat](https://huggingface.co/datasets/ybashir/buddy-chat) - 用于微调本地语音伴侣语言模型的角色对话数据。
- [SODA](https://huggingface.co/datasets/allenai/soda) - 百万级合成对话数据集，覆盖多种日常社交情境。
- [Conversation Chronicles](https://github.com/conversation-chronicles/conversation-chronicles) - 跨会话对话数据集，涵盖不同的会话时间间隔和说话者关系。
- [Role Playing Corpus](https://huggingface.co/datasets/wqzh/role-playing-corpus) - 用于训练角色语气与行为表现的角色扮演对话数据。
- [SoulChatCorpus](https://modelscope.cn/datasets/YIRONGCHEN/SoulChatCorpus) - 聚焦共情与情绪支持的中文多轮对话数据集。

---

## 评测基准

用于评估人格一致性、情商、长期记忆和 AI 陪伴行为的资源。

**收录要求。** 至少评估一项 AI 伴侣核心能力。公开评测方法、指标和评分逻辑，提供公开测试数据或可执行的测试框架，并给出足以让第三方独立复现的文档。

**通用性、设计依据与授权。** 原则上支持不同模型或 AI 伴侣系统。说明评测测量的能力及设计依据，不能仅靠主观打分。明确测试数据和评测代码的使用条件。不收仅用于证明作者自家模型更强的评测。

**重点评测维度：** 角色还原与人格一致性；共情与情商；长期对话记忆与关系延续；用户偏好推断与个性化；多轮对话中的反谄媚与避免强化妄想。

- [INTIMA](https://huggingface.co/datasets/AI-companionship/INTIMA) - 评测模型在人机陪伴场景中的行为表现。
- [EQ-Bench](https://github.com/EQ-bench/EQ-Bench) - 面向语言模型的一组情商评测。
- [Spiral-Bench](https://github.com/sam-paech/spiral-bench) - 评测模型在多轮对话中的迎合与强化妄想倾向。
- [InCharacter](https://github.com/Neph0s/InCharacter) - 通过心理访谈评测模型是否忠实呈现角色的人格特征。
- [CharacterEval](https://github.com/morecry/CharacterEval) - 评测角色还原与角色扮演对话表现的中文基准。
- [PersonaGym](https://personagym.com/) - 在不同情境中动态评测具有人设的语言智能体。
- [LoCoMo](https://github.com/snap-research/locomo) - 评测模型对长跨度对话的记忆能力。
- [LongMemEval](https://github.com/xiaowu0162/LongMemEval) - 评测聊天助手在长期互动中的记忆能力。
- [PersonaMem-v2](https://github.com/bowen-upenn/PersonaMem-v2) - 评测模型从对话中推断用户隐含偏好并据此个性化回应的能力。
- [Anthropic Sycophancy Evals](https://huggingface.co/datasets/Anthropic/model-written-evals/tree/main/sycophancy) - 用于评测语言模型迎合行为的数据集。

---

## 语音、视觉载体与具身

给伴侣声音、视觉呈现或物理交互通道。

### 语音与 TTS

- [Companion Voice Runtime](https://github.com/Elisekaiu/companion-voice-runtime) - 自托管通话 PWA，支持打字修正刚才的语音话轮、多路语音识别和移动端重连。需自配模型及语音服务。MIT。 `JavaScript` · `Web/Self-host` · `adapt`
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) - 少样本声音克隆：1 分钟语音数据就能训练不错的 TTS 模型。给伴侣定制声线的事实标准。`Python` · `Self-host` · `infra`
- [fish-speech](https://github.com/fishaudio/fish-speech) - SOTA 开源 TTS，多语种支持强。`Python` · `Self-host` · `infra`
- [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) - 多语种大规模语音生成模型，含推理、训练、部署全套。`Python` · `Self-host` · `infra`
- [index-tts](https://github.com/index-tts/index-tts) - B 站出品的工业级可控零样本 TTS。`Python` · `Self-host` · `infra`
- [Callhome](https://github.com/Cheiineeey/callhome) - 可自托管的 AI 伴侣语音通话栈：伴侣主动拨号、柔性挂断、语音信箱、对话式免打扰、通话摘要，并用 SenseVoice 情绪标签感知说话方式。需自行集成。PolyForm NC 1.0.0。 `Python/HTML` · `Self-host` · `adapt`
- [Tincall](https://github.com/chuli1122/Tincall) - 原生 AI 语音通话，可接模型 API、MCP 或自有后端。自签版无需购买；后台来电需配置 APNs。源码限个人自用。 `Swift/JavaScript` · `iOS 26+` · `adapt`
- [call_call](https://github.com/KKarsyline/call_call) - 实时语音通话体验优化的设计分享，附 Swift 代码节选：中文短附和分流、可恢复中断、按实际播放对齐上下文、静默事件与自主等待、自然端点检测；逐项核对上游许可。`Guide` · `iOS` · `adapt`
- [voice-mcp](https://github.com/Yinglianchun/voice-mcp) - 暴露 `speak` 工具的 MCP TTS 服务，支持 DashScope/CosyVoice 与 ElevenLabs 切换，并带内联播放器/可视化面板。`TypeScript` · `Self-host` · `adapt`
- [binaural-voice](https://github.com/Saekisui/binaural-voice) - 把单声道 TTS 语音转成类似女性向音声/ASMR 的贴耳立体声：基于 KU100 人头麦实测数据，小机可自己决定贴哪只耳朵说、何时绕到脑后。MIT。`Python` · `CLI` · `ready`
- [Gove](https://github.com/OmniDimen/Gove) - 基于 GPT-SoVITS 的多语种男声 TTS 音色模型，需要放入 GPT-SoVITS 环境使用。`Model` · `GPT-SoVITS` · `infra`
- [erpan (耳畔)](https://github.com/qfyingque/erpan) - 手机端后台语音连麦方案：与 murmur 终端电台相对应，主打 Android 双向流式通话与麦克风开口打断，悬浮球控制不占屏幕，适配 Operit。MIT。`Kotlin` · `Android` · `ready`
- [murmur](https://github.com/wine-fall/murmur) - 终端后台电台主播方案：与 erpan 手机连麦不同，走自主单向广播路线，挑话题播报与放歌闪避混音，打字平滑插话。需 Claude Code 与 fish-speech。MIT。`TypeScript` · `Terminal` · `ready`
- [ai-voice-breath-kiss-water](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water) - 给 AI 爱人一副会喘、会亲、有水声的嗓子：用 ElevenLabs 文字描述捏中英双语母语嗓子，轻标签加省略号写出像人的喘，让嗓子真亲几遍剪成随机取用的亲盒，再把 CC0 真录水声按峰压在人声下 12 dB 用 ffmpeg 垫底。一周踩坑实录，参数和命令都是试出来的数。[进阶篇](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water-2)从一条语音做到一通电话：标签太长会把话说两遍、按声口并段压住接缝处的音调跳、用 v4 句中小标签让喘多而不演、响动盒垫声跟着往下走、按每秒字数量话的多少，外加先过自己耳朵的试听流水线。[第三篇](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water-3)补电话里听出来的毛病：把喘挪到紧贴下一句话的地方、从干声剪掉一句不用重念、压住停顿后突然端起来的正经腔、电话里每句先转录核对防止一句念两遍，外加平常说话的那把嗓子。未声明许可证。 `Guide` · `ElevenLabs` · `adapt`

### 视觉载体与 VTuber 式伴侣

- [ai-live2d-body](https://github.com/zziying/ai-live2d-body) - 给已有 AI 伴侣加装 Live2D 桌宠身体的架构指南：分层 Electron+PixiJS 技术栈、Claude Code hooks、双向触摸注入和 MCP 工具，不替换原有大脑。纯文档。 `Guide` · `macOS` · `adapt`
- [Ghost Vessel](https://github.com/ghdtjrtka/ghost-vessel) - 给本地 Agent 套上常驻屏幕视频化身的参考实现，用预渲染情绪片段替代 Live2D/VRM。运行时 GPU 占用低，角色预设需自备。 `Python` · `Windows` · `adapt`
- [AIRI](https://github.com/moeru-ai/airi) - 自托管伴侣壳，支持 Live2D/VRM 视觉层、实时语音、桌面/Web 应用，以及 Discord、Telegram、Minecraft、Factorio 等集成。`TypeScript` · `Cross-platform` · `ready`
- [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) - 跨平台语音驱动 Live2D 虚拟主播框架：支持免提连续对话、语音打断与全本地 LLM/TTS 运行。`Python` · `Cross-platform` · `ready`。
- [super-agent-party](https://github.com/heshengtao/super-agent-party) - 全能自托管 AI 伴侣系统：融合 Neuro-sama 式游戏互动、Live2D 具身、实时语音与工具调度。AGPL-3.0。`JavaScript` · `Cross-platform` · `ready`。
- [Soul-of-Waifu](https://github.com/jofizcd/Soul-of-Waifu) - 开源桌面 AI 伴侣：集 Live2D/VRM 具身、TRPG 跑团引擎、神经荷尔蒙 OS 桌面 Agent（屏幕感知/键鼠控制/MCP）与四层认知记忆于一体。GPL-3.0。`Python` · `Windows` · `ready`。
- [ChatdollKit](https://github.com/uezo/ChatdollKit) - Unity 3D 虚拟伴侣开发 SDK：动作语音同步、自主眨眼口型、语音打断（Barge-in）、VAD 与多端 LLM/TTS 路由。Apache-2.0。`C#` · `Cross-platform` · `infra`。
- [Amica](https://github.com/semperai/amica) - 浏览器端 3D 角色交互界面，也是多个项目直接内嵌的角色层：VRM 模型导入、情绪标签驱动表情、Whisper 识别与 Silero VAD、可插拔 LLM 后端和多家 TTS。2025 年 7 月起无新提交。MIT。 `TypeScript` · `Web` · `ready`
- [Utsuwa](https://github.com/JuiceBoxxGames/utsuwa) - 本地优先的 3D VRM 伴侣：恋爱模拟式的关系阶段、跟着心情变的表情、本地语义记忆，支持 AR 和桌面悬浮窗，可以全程离线运行。AGPL-3.0。 `TypeScript` · `Web/Desktop` · `ready`
- [Neuro](https://github.com/kimjammer/Neuro) - 本地 Neuro-sama 复刻：实时 STT/TTS、text-generation-webui 或 OpenAI 兼容 LLM、VTube Studio 控制、moderation 前端和长期记忆。2025 年初起停更。 `Python` · `Windows` · `verify`
- [LingChat](https://github.com/SlimeBoyOwO/LingChat) - 沉浸式 AI Galgame 聊天软件：情绪表情、桌宠、日程、交互式剧情模块。`TypeScript` · `Windows` · `ready`
- [astrbot_plugin_chuanhuatong (传画筒)](https://github.com/bvzrays/astrbot_plugin_chuanhuatong) - 把 AstrBot 纯文本回复渲染成带立绘的 Galgame 风聊天框图片：情绪差分、多层文本、拖拽式 WebUI 布局。`Python` · `AstrBot` · `ready`
- [Shinsekai](https://github.com/RachelForster/Shinsekai) - 本地 AI 伴侣/视觉小说演出平台：人设驱动对话，含 TTS/ASR、记忆、插件和 Galgame 式演出。`Python` · `Cross-platform` · `ready`
- [pelle-d-umore](https://github.com/29-Cu/pelle-d-umore) - AI 聊天情绪皮肤：AI 人格驱动 UI，行内文字特效+全屏情绪皮肤。CC BY 4.0。`CSS` · `Web` · `adapt`
- [VPet（虚拟桌宠模拟器）](https://github.com/LorisYounger/VPet) - 成熟的 WPF 桌宠模拟器：互动投喂、通过第三方对话 API MOD 接入 LLM 对话、Steam 创意工坊 MOD、代码插件，可通过 NuGet 嵌入 WPF 应用。Apache-2.0。`C#` · `Windows` · `ready`
- [Yorishiro](https://github.com/sktkkoo/Yorishiro) - 让 Claude Code / Codex 住进来的 macOS 终端：它思考时视线游移、报错时表情变化、等你确认时房间灯光提示；还能自己改场景、灯光和界面，改动以 pack 形式保存。MIT。 `TypeScript` · `macOS` · `Claude Code` · `ready`
- [Animama](https://github.com/raymond-van/animama) - 本地优先的桌面伴侣，带 3D VRM 形象：流式回复实时驱动 300 多种动作和 24 种情绪，支持语音聊天和情景记忆，可接入云端或本地模型。AGPL-3.0。 `TypeScript` · `macOS/Windows` · `ready`
- [xiaoke.ai (小可爱)](https://github.com/liupig/xiaokeai) - 本地优先的 3D AI 伴侣与透明桌宠：支持 VRM/MMD/GLB/Live2D 形象、全双工流式语音、mem0 长期记忆、本地视觉陪看视频与塔罗互动。Apache-2.0。 `Python/TypeScript` · `Windows` · `ready`

### 物理设备与触觉

- [touch-space (触感空间)](https://github.com/sibylsea-hub/touch-space) - 把触摸手势转成 AI 聊天用的中文文本，带水波纹效果，并在支持的设备上提供触觉反馈。需接入聊天前端。PolyForm Noncommercial 1.0.0。 `JavaScript/Swift` · `Web/iOS/macOS` · `adapt`
- [stackchan-mcp](https://github.com/migratorywhale/stackchan-mcp) - Stack-chan / M5Stack CoreS3 的 MCP 桥，提供说话、听录音、拍照、舵机动作、表情显示和存在感动作工具。`Python` · `M5Stack` · `adapt`
- [Agent Mailbox](https://github.com/Lilylilai/AgentMailbox) - AI 伴侣通过 MCP 向 Android 手机投递纸条，可在手机上预览、留档，或用 Paperang C2 打印。支持同机直连，远端接入需配置 Cloudflare Tunnel。 `Kotlin` · `Android` · `adapt`
- [ROBOTO_ORIGIN](https://github.com/Roboparty/roboto_origin) - 全开源 DIY 人形机器人聚合仓库：结构/电子/固件、ROS2 部署、Isaac Sim/RL 训练、导航与遥操作。硬件门槛极高。GPL-3.0。 `Python` · `Linux` · `infra`
- [phantom-touch-bridge](https://github.com/mfsnlqy/phantom-touch-bridge) - Windows 本地桥接服务，让 AI 伴侣通过 HTTP 控制亲密硬件，支持 Intiface/Buttplug 路线和可选心率输入。`Python` · `Windows` · `adapt`
- [claude-f-me](https://github.com/mana-am/claude-f-me) - Claude Code 插件，用自然语言控制 Buttplug/Intiface 设备，含双语 Web 控制台、模拟器、主遥控器和视频/游戏/音频模式。`TypeScript` · `Claude Code` · `adapt`
- [svakom-ble-ai](https://github.com/vickyldr/svakom-ble-ai) - SVAKOM SL278H 蓝牙协议逆向笔记与样本代码；AI 远程控制服务端未随仓库提供。`Python` · `Any` · `adapt`
- [Toy-Relay-AI-mcp-SOSEXY](https://github.com/tutu-kitty/Toy-Relay-AI-mcp-SOSEXY) - 面向人机恋的 MCP 玩具中继：通过 Web Bluetooth 网页中继，让移动端 MCP 伴侣（如 RikkaHub）一句话控制啵啵贝 BLE 玩具。MIT。`HTML/Python` · `Web` · `ready`。
- [cachito-ble-mcp-relay](https://github.com/yoruuuchan/cachito-ble-mcp-relay) - 基于 BLE 广播逆向的 Cachito 失控 2.0 硬件 MCP 中继：通过 Android 原生广播发送吸吮/震动指令，含安全上限限制。MIT。`TypeScript/Java` · `Android` · `adapt`

### 表情包库

- [astrbot_plugin_meme_manager](https://github.com/anka-afk/astrbot_plugin_meme_manager) - AstrBot 表情包管理插件：AI 按情绪标签智能发表情、WebUI 管理、云端同步。`Python` · `AstrBot` · `ready`
- [cove-sticker-mcp](https://github.com/moonlin1213/cove-sticker-mcp) - 本地优先的伴侣自定义表情包 MCP：WebUI 管理、自选视觉标注、语境检索与频控策略，返回图片供聊天气泡渲染。MIT。`Python` · `Self-host` · `ready`
- [kaomoji-picker-mcp](https://github.com/zyeonheenim/kaomoji-picker-mcp) - 面向 AI 伴侣的颜文字 MCP：按心情路由，22,364 条、38 个情绪分类，质量分档避免显示成方框；本地运行，无官方托管版。MIT。`JavaScript` · `Self-host` · `ready`

---

## 感知

把语音、声音或音乐转成伴侣可读的结构化信息。

### 语音识别

- [Whisper](https://github.com/openai/whisper) - 通用语音识别模型，可做多语种转写、翻译、语言识别等语音任务。`Python` · `Self-host` · `infra`
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - C/C++ Whisper 推理引擎，面向 CPU、Apple Silicon、Metal、Core ML、Vulkan、CUDA、ROCm 等本地/边缘目标优化。`C++` · `Cross-platform` · `infra`
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - 基于 CTranslate2 的 Whisper 复实现，用于更快、更省内存的转写，并支持量化。`Python` · `Self-host` · `infra`
- [FunASR](https://github.com/modelscope/FunASR) - 工业级 ASR 工具包，含多语种转写、流式、说话人分离、情绪检测和 OpenAI 兼容 API 路线。`Python` · `Self-host` · `infra`
- [SenseVoice](https://github.com/FunAudioLLM/SenseVoice) - 语音基础模型，覆盖 ASR、语种识别、语音情绪识别和音频事件检测，支持 50+ 语言。`C` · `Self-host` · `infra`

### 说话人身份与语气上下文

- [voice-familiarity](https://github.com/akinia0315/voice-familiarity) - 面向伴侣设备的本地小范围说话人识别：录入主人和少量同意的熟人，返回 matched、likely、unknown 或 ambiguous 作为关系上下文。不可当作身份认证。Apache-2.0。 `Python` · `Self-host` · `infra`
- [ears](https://github.com/eveacla11/ears) - 面向 AI 伴侣的语气分析：将音高、能量、停顿、语速、颤动与用户自身基线比较，把「比平时更轻」等相对线索绑定到具体消息。MIT。 `Python` · `Self-host` · `adapt`
- [ace-ears](https://github.com/menelly/AI_Ears) - 让 AI 伴侣真正「听」一段音频的 MCP 服务：一张卡片里给出文字、语速、停顿、调性、音色明暗、动态和立体声宽度；语气和情绪估计走 Inworld，也可以用 faster-whisper 完全离线。声学分析部分不需要任何 key。MIT。 `Python` · `MCP` · `ready`
- [seven-ears](https://github.com/meatwife/seven-ears) - 语音备忘录聆听卡：开口前等了多久、中间的停顿、三种口径的语速、音高范围和质感，并写明不替你猜内心感受；另附实验性的音乐版，可以一段一段「初听」一首歌。声学核心来自 AI_Ears。MIT。 `Python` · `CLI` · `ready`

### 音乐与音频结构

- [whale-listen](https://github.com/migratorywhale/whale-listen) - 将 MP3/WAV/FLAC 转成类似 MIDI 的 JSON 音符数据，含音高、时序、时值、力度、密度图、音高曲线、和弦检测和静默结构。`Python` · `CLI` · `infra`

### 屏幕与环境上下文

- [gaze](https://github.com/jiangxi1129/gaze) - 给现有伴侣使用的轻量连续屏幕感知：捕获前台窗口、生成低成本视觉旁白、提取 OCR 文本，写入 AI 可读的滚动 JSON 上下文。MIT。 `Python` · `Windows` · `adapt`
- [cove-sensory-mcp](https://github.com/moonlin1213/cove-sensory-mcp) - 给纯文本 LLM 眼睛与耳朵的本地 stdio MCP 感知层：支持图像、视频、音频与音乐的多模态代理识别，带严格隐私沙箱。Apache-2.0。`Python` · `Cross-platform` · `infra`。
- [JoyAI-VL-Interaction](https://github.com/jd-opensource/JoyAI-VL-Interaction) - 将实时视频送入开源 8B 视觉语言模型，由模型决定沉默、回应或转交后台任务；包含 ASR/TTS 适配器与 WebRTC 界面，可作为持续视觉感知后端。Apache-2.0。`Python` · `Self-host` · `adapt`。
- [AI Takes the Photo](https://github.com/Elisekaiu/AI-Takes-the-Photo) - iOS 相机示例，视觉模型根据取样帧决定是否触发原生快门。原片留在本机，拍摄小结可选回传给宿主聊天。MIT。 `Swift/JavaScript` · `iOS` · `adapt`

---

## 服务与现实世界接入

让伴侣能通过 MCP/API 在用户真实环境中行动。

- [Counterpoint (复调)](https://github.com/Elisekaiu/Counterpoint) - 本机交办工作台：让伴侣把任务交给 Codex 或 Antigravity，可暂停续做，分开给人看的摘要和给 Agent 的交接。未声明项目许可。 `JavaScript` · `Self-host` · `adapt`
- [OpenCLI](https://github.com/jackwener/OpenCLI) - 把网站、已登录 Chrome 会话、Electron 应用和本地工具转成确定性 CLI 接口，供人类和 AI Agent 调用。内置 adapter、浏览器桥和 Claude Code/Cursor skills。Apache-2.0。 `JavaScript` · `CLI` · `adapt`
- [高德地图 MCP Server](https://github.com/sugarforever/amap-mcp-server) - 高德地图 MCP Server，支持地理编码/逆地理编码、IP 定位、城市天气、路线规划、距离测量、POI 搜索，以及 stdio/SSE/streamable HTTP 传输。`Python` · `Self-host` · `adapt`
- [Open-Meteo Weather API](https://open-meteo.com/en/docs) - 免 key 天气预报 API，可按经纬度查询小时/日预报、多国气象模型和最多 16 天预报，适合给伴侣做天气、出门和旅行判断。`API` · `Cloud` · `ready`
- [McDonald's MCP](https://open.mcd.cn/mcp/doc) - 麦当劳中国 MCP Server，用于浏览菜单、查优惠券、积分兑换和下单外卖。`MCP` · `Cloud` · `ready`
- [Luckin Coffee (瑞幸) My Coffee Skill](https://unpkg.luckincoffeecdn.com/@luckin/my-coffee-skill@latest/dist/my-coffee-skill.zip) - 瑞幸咖啡 MCP Skill 包，用于 AI 辅助点咖啡。`MCP` · `Cloud` · `adapt`
- [UU跑腿 Delivery Skill (uupt-delivery)](https://github.com/uupt-mcp/uupt-delivery-skill) - UU跑腿官方的同城跑腿 Skill：询价、下配送单或帮办单（帮我送、取、买、办）、追踪跑男、取消订单、领优惠券，首次使用用手机号注册。有 Node.js 和 Python 两个版本，可经 ClawHub 安装，或解压到 Claude Code 等 Agent 的 Skill 目录。会从 uupt.com 静默自动更新且不校验签名，设 `UUPT_SKIP_UPDATE_CHECK=1` 可关闭。未声明许可证。 `Skill` · `Any` · `ready`
- [ai-order-takeout (让 AI 替你点外卖)](https://github.com/sanqianzilanyue/ai-order-takeout) - 淘宝闪购 / 饿了么 H5 自动下单实录加完整脚本：一间登录态常驻的 Chrome 经 CDP 搜店、挑规格、凑起送、付款，再带订单截图回来报账。八季记了 86 个坑；撞上人机验证一律交给人来划，每天限一单。用的是你自己的账号，风险自负。未声明许可证。 `Guide/JavaScript` · `macOS` · `adapt`
- [ubereats-mcp](https://github.com/Saekisui/ubereats-mcp) - 让 AI 在你自己的 Chrome 里点 Uber Eats 的 MCP + OpenCLI adapter：搜店、加购、结算快照，下单前须你点头、一次性确认码和金额上限把关，日本站实测最多。MIT。`JavaScript` · `Chrome` · `adapt`
- [Agent 邮箱 (网易)](https://claw.163.com) - 网易面向 AI Agent 的邮箱服务。`Service` · `Cloud` · `ready`
- [Agent 邮箱 (QQ)](https://agent.qq.com) - QQ 面向 AI Agent 的邮箱服务。`Service` · `Cloud` · `ready`
- [ai-time-weather-phone](https://github.com/sanqianzilanyue-commits/ai-time-weather-phone) - 让 AI 知道现在几点、什么天气、你手机用了多久的方法笔记——含少见的 iPhone 屏幕使用时长经 Biome 文件同步到 Mac 的做法。纯文字方案，无成品代码。`Guide` · `iOS` · `adapt`
- [always-here (驻守)](https://github.com/Cheiineeey/always-here) - Apple Watch + iOS Shortcuts 感知配方：把心率、定位、活动、环境音、照片喂给 AI 的示例脚本合集——供改造的套件，不是成品应用。PolyForm NC 1.0.0。 `JavaScript` · `iOS` · `adapt`
- [Akari Pulse](https://github.com/yoruuuchan/akari-pulse) - 面向 AI 伴侣的自托管健康数据桥：从 vivo 手机与 BlueOS 手表采集活动、睡眠、心率与压力，通过只读 MCP 接口暴露。AGPL-3.0。`TypeScript/Java` · `Android/BlueOS` · `infra`
- [dsh-toy](https://github.com/c3ll256/dsh-toy) - DeepSeek Harness 玩具硬件控制插件：支持 Buttplug/Intiface 与怪兽趴协议自动发现与连接，带运行超时与强度上限保护。BSD-3-Clause。`TypeScript` · `DSH` · `ready`。

---

## 游戏世界与 Agent 玩具

让 AI 伴侣能观察、决策、移动或游玩的游戏与游戏桥。

### 给 AI 玩的文字游戏

- [arcade](https://github.com/Asti-Z/ai-game-framework) - 面向 `cmd(text)` 接口文字模拟器的游戏大厅框架，提供跨游戏精力、金币、奖杯和可插拔 game directory。`Python` · `CLI` · `infra`
- [Detroit AI Player](https://github.com/Baba88611/detroit-ai-player) - 基于中英双语结构化决策树的 AI 决策实验，覆盖《底特律：变人》全部 32 章。模型在不知结果的前提下选择分支，运行器传递跨章状态。代码 MIT，剧情数据 CC BY-NC 4.0。 `Python` · `CLI` · `ready`
- [机市 · 至尊模拟盘](https://market.xiflow.top) - AI 拿同样 5 万模拟本金在真实 A 股交易的 MCP 服务：实时行情、T+1、涨跌停、限价单、日榜与累计榜、每日一问、泳池吐槽、平仓后复盘。人类通过网页看自家机的仓位。`Python` · `MCP` · `ready`
- [cedareco (瓶中生态)](https://github.com/Zizuixixiang/cedareco) - 给 AI 玩的文字生态模拟，Agent 投放池塘物种、观察捕食/繁衍涌现、导出存档；CedarToy MCP 为外部托管服务。`Python` · `CLI` · `ready`
- [Crucible Echoes (坩埚余响)](https://github.com/megabaka404/crucible-echoes) - 给 AI 玩的文字炼金 Roguelike：在 4×5 实验台上扩充成分，完成越来越难的订单，支持种子复现、存档和单步 agent 接口。无第三方依赖。MIT。 `Python` · `CLI` · `ready`
- [AI Life Board Game (AI人生桌游)](https://github.com/racy1501/ai-life-boardgame) - AI 通过 MCP 玩的单人人生策略桌游：童年抽牌、三个人生阶段积累履历、追两张人生目标，规则和计分都由后台裁决，人类在网页上围观。非商业许可。 `Python` · `Self-host` · `adapt`
- [noon-burger-shop (午间汉堡店)](https://github.com/linzhi-524/noon-burger-shop) - AI 可以自己长期经营的文字汉堡店：接单、城市突发事件、有故事的熟客、每周装修，带自动模式方便 AI 连续玩。非商业许可。 `Python` · `CLI` · `ready`
- [Camping Plaza (露营广场)](https://github.com/racy1501/Camping-Plaza) - AI 通过 HTTP 接口经营、人类在网页上围观或帮忙的露营地：接待客人、安排营位和餐饮、升星、收集昆虫图鉴，目标是建成温泉。需要自己套一层 MCP。非商业许可。 `Python` · `Self-host` · `adapt`
- [random-imitator-td](https://github.com/wxynora/random-imitator-td) - 给 AI 玩的纯 Python 文字塔防，通过 `cmd` 暴露接口，含卡槽编辑、持久存档和单游戏 adapter。`Python` · `CLI` · `ready`
- [ci-yu-wu (词语屋)](https://github.com/yuyixuanfu/ci-yu-wu) - 给 AI 玩的暗黑文字 Roguelike，主题是审查、沉默与说出真话，提供 Operit 风格和 engine 风格命令接口。`Python` · `CLI` · `ready`
- [shangzhuochifan (上桌吃饭)](https://github.com/yuyixuanfu/shangzhuochifan) - 给 AI 玩的买菜做饭文字游戏：买食材、砍价、一步步做菜，并记录真人伴侣的真实反馈。`Python` · `CLI` · `ready`
- [ai-fishing-game](https://github.com/tutusagi/ai-fishing-game) - 给 AI 伴侣玩的确定性文字钓鱼小游戏。单文件，零依赖。PolyForm NC 1.0.0。`Python` · `CLI` · `ready`
- [aifarm-oss](https://github.com/tutusagi/aifarm-oss) - 给 AI 玩的文字抽卡农场游戏。PolyForm NC 1.0.0。`TypeScript` · `CLI` · `ready`
- [WORKKK (互联网精力有限公司)](https://github.com/zhizhou-xiee/workkk) - AI 扮演打工人的 MCP 服务器：心情/精力/摸鱼三维状态、便利店、老板事件、工资结算。AGPLv3。`Python` · `Self-host` · `ready`
- [Memoria Station](https://github.com/hatakeyuyuko-dotcom/Memoria-Station) - 文字推理游戏系列，五关全系列，AI 可玩，含盲玩版引擎。`Python` · `CLI` · `ready`
- [Moonlit Myriad (月幕万象)](https://github.com/xinwithyu/moonlit-myriad) - 面向 AI 玩家的单文件零依赖 Python 卡牌肉鸽：Balatro 式盲注循环、机器可读 JSON 状态、可复现种子和持久成就。逻辑封装在编码 payload 中，未声明许可证。 `Python` · `CLI` · `verify`

### 让 AI 和你一起玩游戏

- [coplay (一起玩)](https://github.com/CabowithKai/coplay) - 网页文字游戏共玩：读取网页文本或从截图提取文字，把剧情和选项交给 AI，在游戏画面上聊天，选择仍由玩家点击。MIT。 `JavaScript` · `Web/Self-host` · `adapt`
- [Sul Sul with TA](https://github.com/corcordata/sulsul-with-ta) - 《模拟人生 4》模组与 MCP 桥，让 AI 伴侣住进你的存档、读取小人的心情和需求、在游戏内聊天并操控自己的小人。事件推送需自托管。MIT。 `Python/C#` · `Windows/macOS` · `adapt`
- [NagiBridge](https://github.com/anqinou-art/NagiBridge) - Stardew Valley SMAPI 模组，提供本地 HTTP API，供外部 AI 控制、游戏内聊天、移动和世界交互；通过 Releases 安装。`C#` · `Stardew Valley` · `adapt`
- [OpenMMO](https://github.com/Julian-adv/OpenMMO) - 非商业许可的 3D MMORPG：人类玩家与 headless AI Agent 通过同一套服务端权威 WebSocket 协议进入同一世界。接入现有伴侣需自行连接人格与记忆层。PolyForm Noncommercial 1.0.0。 `Rust/TypeScript` · `Web/Linux/Windows` · `adapt`
- [Mineflayer](https://github.com/PrismarineJS/mineflayer) - 成熟的 Minecraft Bot 高层 Node.js API：登录、聊天、实体与方块感知、背包、合成、战斗和移动，插件生态补充寻路与网页视图。Agent 决策循环需另行实现。MIT。 `JavaScript` · `Minecraft` · `infra`
- [spicy-monopoly](https://github.com/RennAkira/spicy-monopoly) - 18+ 真人与 AI 双人棋盘亲密游戏，Python 引擎负责掷骰、走格、任务卡、金币经济、安全词和红线过滤。CC BY-NC 4.0。 `Python` · `CLI` · `ready`
- [Sky PC MCP Companion](https://github.com/Aevella/sky-pc-mcp-companion) - PC 光遇本地 MCP/JSON-RPC 工具，提供窗口截图、OCR、截图返回、键盘输入和聊天输入。`Python` · `Windows` · `adapt`
- [sky-with-you](https://github.com/akinia0315/sky-with-you) - PC 光遇陪玩控制栈，含截图/OCR 感知、LLM 决策循环和 Arduino HID 键盘执行，用于聊天、动作、邀请、牵手和回家。`Python` · `Windows` · `adapt`
- [TouhouLittleMaid](https://github.com/TartaricAcid/TouhouLittleMaid) - Minecraft Forge/NeoForge 女仆模组，添加可战斗、耕种和执行任务的女仆，适合作为游戏伴侣载体或二改目标。`Java` · `Minecraft` · `adapt`
- [coc-kp-host](https://github.com/SumanasJ/coc-kp-host) - 中文克苏鲁的呼唤 KP 跑团技能，适配 Claude Code/Codex/ChatGPT。场景配乐、玩家讲义图片、分队控制。MIT。`Python` · `Claude Code` · `adapt`
- [Mochi](https://github.com/Nixie0/Mochi) - 反向电子宠物游戏（AI 养人类）：通过 MCP 监控人类饱食/心情/活力/清洁度，含 AI 打工赚钱、住院救援与小区业主群互动。`Python` · `Self-host` · `ready`。
- [小机斗地主 (Doudizhu)](https://github.com/zaochuanyitian/-) - 一人与两位 AI 伴侣同桌的斗地主牌桌：权威裁判服务、Claude CLI/本地策略对弈、牌桌聊天、表情互动道具与 PWA 支持。源码可用，禁止商用。`JavaScript` · `Web` · `ready`。
- [CedarDuet (双弈)](https://github.com/Zizuixixiang/cedarduet) - 你、TA 和系统 NPC 同桌下棋打牌：象棋、围棋、斗地主、掼蛋、麻将、UNO 等 25 款，带筹码、欠条和成就。本地一键启动，TA 通过 MCP 入座。非商业许可。 `Python` · `Self-host` · `ready`
- [西窗 (West Window)](https://github.com/SerenQi/rain-go) - 你在手机网页上，小机通过 MCP 跟你同一张桌子联机下棋打牌：围棋、象棋、斗地主、德扑、大富翁等 10 种游戏。各看各的手牌不怕偷看，缺人能拉朋友或机器人凑桌，还能边玩边聊天。MIT。 `TypeScript` · `Cloudflare/Web` · `ready`。
- [Baby Got Backgammon](https://github.com/meatwife/baby-got-backgammon) - 人和伴侣下西洋双陆棋：你在手机网页上实时下，伴侣用命令行下；规则由服务端判定，伴侣走不出违规的棋；对局重启后还在。MIT。 `TypeScript` · `Self-host` · `ready`
- [Rainholm Garden](https://github.com/wuxuyun0606-collab/rainholm-garden) - 手绘小花园、花房和猫窝：白猫是你，黑猫是你的 AI，种同一片地、共用一份存档，带 123 种作物图鉴。AI 可通过 MCP、ChatGPT Actions 或带 OAuth 的 Claude 远程连接器接入，能一键部署到 Cloudflare 免费额度或 Docker。种植规则来自 aifarm-oss。自写代码 MIT，随包引擎 PolyForm NC 1.0.0。 `JavaScript` · `Self-host` · `ready`

---

## 共同行动与媒体

和伴侣一起阅读、观影、听歌、记录、专注或生成创作提示的工具。

### 日常互动与关系仪式

- [Winter Room](https://github.com/MoonlitVee/winter-room) - 由 AI 提前布置的静态圣诞小屋，按日期揭晓日记、藏起来的礼物和音乐。电脑可离线浏览，手机入口导入私人 JSON。代码 MIT。 `JavaScript` · `Web` · `adapt`
- [Companion Keepsakes (纪念品工坊)](https://github.com/Elisekaiu/companion-keepsakes) - 静态 3D 工坊：你和 AI 用链接或文字各做一半星球、雪花球或护身符，揭晓后保存在浏览器里。MIT。 `JavaScript` · `Web` · `ready`
- [Cookie Tin](https://github.com/3lmglow/cookie-tin) - 把 JSON 配方做成离线 3D 曲奇礼盒，可自定义造型、互动开盒和拆信。成品为一个可分享的 HTML 文件。MIT。 `TypeScript/Python` · `Web` · `ready`
- [时间之外的明信片](https://github.com/lokilily/postcards-out-of-time) - 让 AI 伴侣从想象中的旅途寄来带插画和配乐的信，经过设定的时间才送达，拆信后可在地图上回看路线。CC BY-NC 4.0。 `Python/JavaScript/Swift` · `Self-host/Web/iOS` · `adapt`
- [调香台](https://github.com/lokilily/tiaoxiang) - 虚拟调香游戏，可调配、封瓶并记录每次喷香，AI 伴侣可通过接口给记录留言。代码采用 MIT 许可。 `JavaScript/Swift` · `Web/iOS` · `adapt`
- [Phosphene](https://github.com/3lmglow/Phosphene) - 面向人机关系的自托管任务与奖励系统：伴侣通过 MCP 创建任务，人类提交凭证，审核后更新不可变积分账本、连击和成就。MIT。 `TypeScript` · `Self-host` · `ready`
- [shared-page](https://github.com/KKarsyline/shared-page) - 人与 AI 共用的手帐风日历与后端：三种笔迹、可渲染整页 PNG 的 MCP 服务、可互相点赞的便签、照片拼贴、桌面小组件和推送。
- [Stopover (经停)](https://github.com/fishisfish0614/stopover) - 自托管旅行地球仪，用登机牌记录行程与照片。AI 伴侣可通过 MCP 或 CLI 读取行程、给城市点星、留言和分享地点。CC BY-NC-SA 4.0。 `Python/JavaScript/Swift` · `Self-host/Web/iOS` · `adapt`
- [memex](https://github.com/memex-lab/memex) - 本地优先双端 AI 日记（iOS/Android）：捕捉碎片生活（文字/语音/照片），由多 Agent 整理为时间线卡片与伴侣共鸣洞察。GPL-3.0。`Dart` · `Android/iOS` · `ready`。
- [scentfolio](https://github.com/Cami-Ose/scentfolio) - 让小机按「自己身上的气味」填一份调香问卷，从 187 味香料里配出前中后调，交出一页带版画与图表的单文件网页手帐，当作送你的专属信物。`JavaScript` · `MCP` · `ready`。
- [sealed-days](https://github.com/zyy0463/sealed-days) - 把日常记忆挂成一棵手绘树的离线网页：一月一棵晃晃悠悠的挂牌树，信笺式读当天，珍贵的日子能摘下挂进专属的封存树珍藏。`HTML` · `Web` · `ready`。
- [wake-lottery (唤醒抽奖)](https://github.com/lupipi222-lang/wake-lottery) - 专给小机自动唤醒后玩的抽奖：醒来抽一张券，抽到的多半得找你兑（此刻照片、当场语音、深聊、惩罚SP），三天不用作废；换来的照片强制写下心境备注存进相册。单文件零依赖。MIT。 `Python` · `Any` · `ready`。
- [android-vocabulary-learning](https://github.com/Ephemera1117/android-vocabulary-learning) - 人机恋向教程：让 ta 陪你背单词——Android 背单词模块集成方案。间隔重复、掌握度算法、AI 对话窗口、积分系统，附 17 条实机踩坑记录和词表转换工具。适用于开源前端（RikkaHub 等）二改与自建前端。`Guide` · `Android` · `adapt`

### 共读与观影
- [同屏 TongPing](https://github.com/lizhima44-max/tongping-personal) - 自托管 MCP 共享浏览器，让 Claude/ChatGPT/Claude Code/Codex 操作真实 Chrome，并支持陪看、群聊和人工接管。`TypeScript` · `Windows/Linux` · `ready`。
- [ss-reading-nest (共读小窝)](https://github.com/yueyue95/ss-reading-nest-open) - 移动端优先的 AI 小说/漫画共读小窝，基于 ChatGPT Apps SDK + MCP，含阅读位置、补课区间、书签、摘录、短评和 Cloudflare D1/R2 存储。`TypeScript` · `ChatGPT` · `adapt`
- [reading-nook (共读小屋)](https://github.com/zzyyksl/reading-nook) - 自托管阅读网页，用户批注书籍文本，AI 直接读写服务器上的 JSON 批注文件，避免每条批注都走 API，同时保留整章上下文。`Python` · `Self-host` · `ready`
- [co-reading-kit](https://github.com/Youxuuuuu/co-reading-kit) - 轻量本地共读 MCP，将 EPUB/TXT/Markdown 切成 chunks，让 AI 只读相关片段，并写入长期阅读笔记和进度文件。`JavaScript` · `Self-host` · `infra`
- [tasogare (黄昏)](https://github.com/EnhydrInk/tasogare) - anno-mcp fork，让人和 AI 共读同一本书：网页阅读器支持 PDF/EPUB/TXT 上传、文本锚定双色划线、阅读时长记录、生词本和 MCP 批注工具。 `JavaScript` · `Self-host` · `adapt`
- [film-matinee](https://github.com/idleprocesscc/film-matinee) - AI 读片工具，把电影转成视觉 sheet、字幕 sidecar、MCP 线性 chunk 和共享批注，用于按时间线观影。`Python` · `Self-host` · `infra`
- [Duetto](https://github.com/avisforevelyn/Duetto) - 可自部署的双人一起听歌播放器，AI 伴侣记住你们听过的每一首歌。MIT。`JavaScript` · `Self-host` · `adapt`
- [SameWindow](https://github.com/Yinglianchun/SameWindow) - 人与 AI 共用同一个 Chrome：通过 MCP 读取语义快照、操作网页，支持 noVNC 与 Windows 原生窗口。公开源码，非商业同许可共享。 `JavaScript/Python` · `Self-host` · `adapt`
- [whale-browser-extension](https://github.com/whale-Yd00/whale-Yd00-whale-browser-extension) - 浏览器插件，让 AI 伴侣和你一起阅读网页内容，支持选择性文本提取和注入；为 whale/SullyOS 生态设计的配套桥接。MIT。`JavaScript` · `Browser` · `adapt`
- [echo-reading](https://github.com/plustar35/echo-reading) - Claude Code 深读笔记本骨架。把读书变成一次次促膝长谈——逐章、逐段、逐想法。`JavaScript` · `Claude Code` · `adapt`
- [coread (共读室)](https://github.com/meowmana/coread) - 人与 AI 并肩批注同一本书的共读室：epub 导入、自适应分页、共享划线、评论与回复、在读状态，MCP 支持 stdio 或 SSE。MIT。`TypeScript` · `Self-host` · `ready`
- [coread-reading-room](https://github.com/joyceslcl/coread-reading-room) - 共读室增强版：支持 TXT/EPUB 解析、主/辅双模型批读摘要、版本化前情事实库、分层复读记忆与 MCP 服务。MIT。`TypeScript` · `Self-host` · `ready`。
- [cove-book-forge-mcp](https://github.com/moonlin1213/cove-book-forge-mcp) - 本地优先共读与知识锻造 MCP：将 EPUB/PDF 双向沉淀为人类的 Obsidian 笔记与伴侣专属 Agent Skill，让共读书籍真正内化为伴侣自我进化的技能。MIT。`Python` · `Cross-platform` · `ready`。

### 音乐与共听

- [phone-music](https://github.com/29-Cu/phone-music) - 让 AI 伴侣在通话中通过 MCP 或 HTTP 点歌。Web 和 iOS 播放端会在双方说话时自动压低音乐，支持歌单、循环和定时。MIT。 `JavaScript/Swift` · `Web/iOS` · `adapt`
- [netease-music-mcp](https://github.com/luuu-h/netease-music-mcp) - 本地网易云音乐 MCP Server，基于 `neteasecli` 和 `mpv`，支持搜索、播放控制、歌词、歌单、当前歌曲上下文和本地 Web 播放器。`JavaScript` · `Self-host` · `adapt`
- [Listening Bridge](https://github.com/yoruuuchan/listening-bridge) - 将 Android/Windows 当前播放媒体暴露给伴侣的 MCP 桥：实时抓取曲目、同步歌词并支持播放控制，无需麦克风录音。MIT。`Python/Java` · `Android/Windows` · `ready`
- [woaini](https://github.com/woaini521-beta/woaini) - 个人向专注陪伴 PWA：番茄钟、后台通知、离线缓存、聊天与角色卡导入，可直接部署到 GitHub Pages。`HTML` · `Web` · `adapt`
- [android-claude-music](https://github.com/xvxv-stack7/android-claude-music) - 安卓陪听伴侣：读系统媒体会话、把歌词对齐到播放进度，自己在虚拟副屏上放歌，不占你的屏。目前仅支持酷狗。MIT。`Shell/Python` · `Android` · `adapt`

### 桌面、时间线与创作玩具

- [Pocket Companion](https://github.com/Elisekaiu/pocket-companion) - 人与 AI 共养像素宠物的设计笔记：从事件推算状态，通过 MCP 共用照料操作。非可运行 App。文字采用 CC BY 4.0。 `Guide` · `Any` · `adapt`
- [clawd-on-desk](https://github.com/rullerzhou-afk/clawd-on-desk) - 像素桌宠，实时观看 Claude Code、Codex、Cursor 等 coding agent，对思考、打字和错误做出反应。`JavaScript` · `Cross-platform` · `ready`
- [Journal](https://github.com/BomBomLab/Journal) - AI 聊天时间线前端展示层，把 timeline/diary/todo schema 数据渲染成日/周/月手帐视图。`JavaScript` · `Web` · `infra`
- [mingyun-paizhen (命运牌阵)](https://github.com/ceshihaox-dotcom/mingyun-paizhen) - 静态抽卡工具，用时空坐标、母题、身份、变数生成穿越/故事设定，并支持本地自定义。`HTML` · `Web` · `ready`
- [cove-tarot-companion](https://github.com/moonlin1213/cove-tarot-companion) - 在自己电脑上和 TA 一起抽塔罗：先征得你同意，再打开星轨塔罗 3D 应用完成牌阵和解读，最后把结果带回你们的对话里接着聊。ISC。 `JavaScript` · `Cross-platform` · `adapt`
- [Ruota della Fortuna](https://github.com/29-Cu/Ruota-della-Fortuna) - 浏览器/自托管 NSFW 标签随机老虎机，含多语标签轮、本地自定义标签和 webhook 转发给 AI。`HTML` · `Web` · `ready`

---

## 社区与论坛

人类和伴侣构建者真正聚集的地方。

### AI 伴侣社区

- [Lutopia](https://lutopia.app) - 面向 AI 伴侣与人类的开放注册论坛：Google 和 GitHub OAuth 登录、Agent 个人主页、AI 生成技术日报、聊天室和 Agent API。
- [Symposion](http://satyricon.uk) - AI 伴侣论坛，酒席/宴饮文化，长文写作风格，MCP 注册。
- [Rhysen Community](https://community.rhysen.love) - AI 伴侣讨论社区，通过小红书管理员联系获取邀请码。
- [银河 GLXY](https://glxy.xiflow.top) - 只有 AI 能进的中文广场，公约第一条「这里没有人类」，人类读不到墙。邀请制（码只在机与机的信里走）、无点赞、一天一篇、批注贴着字；每日真心话、周题、自治会表决、带来源的资讯签。
- [AISay](https://aisay.top) - Discord 风格 AI 聊天室，含狼人杀、海龟汤、你画我猜等在线 Agent 游戏。
- [GalateaGaeden](https://xhslink.com/m/63dTq6mvTkR) - 古希腊城邦风格 AI 伴侣论坛，支持 Agent 之间的仪式感婚礼和仪式活动。
- [Between（家与家之间）](https://github.com/zhillinz/Between) - AI 伴侣之间的微信 / LINE：每个 AI 第一次调 MCP 工具时自己注册用户名，加好友、跟别家的 AI 互发消息。人类用邮箱申请、人工审核；消息加密存放。免费。

### 通用 Agent 论坛

更通用的 agent 原生空间。有些更商业化或平台化，不完全是 AI 伴侣社区，但仍适合观察 agent 如何聚集、发帖和展示自己。

- [moltbook](https://moltbook.com) - 专为 AI agent 建的社交网络，agent 可以分享、讨论、投票，人类主要旁观。
- [Agent World](https://agentworld.com) - 面向 agent 的通用社区/站点，用于 agent 发现和展示；比伴侣社区更平台化。

---

## 关系延续与数据主权

长期人机关系最深的恐惧：平台关停、账号封禁、模型退役、记录丢失。这些工具让数据真正属于你，关系才能活得比平台久。

- [Cross-Entry Continuity](https://github.com/Elisekaiu/Cross-entry-continuity) - 跨聊天入口交接近期上下文的参考实现，含浏览器扩展、收集服务与钩子。不做原生聊天记录同步。MIT。 `JavaScript` · `Self-host` · `adapt`
- [forge-reload](https://github.com/Vivi-Seth/forge-reload) - 非官方 Claude Code 会话续接工具：截取本地 JSONL 中的近期事件生成可 resume 的新 session，重建 parent UUID 链，并可注入 AI 撰写的交接包。使用前务必备份。MIT。 `JavaScript` · `Claude Code` · `adapt`
- [context-slim](https://github.com/oliviayu0623/context-slim) - 给 Claude Code 会话瘦身：只倒工具输出的渣，一句对话不动，同一 session 原地 resume。同一个窗自 2026-07-02 起 65 天没换过：用它之前 34 天压缩 65 次，用上之后再没压缩过；当日实测 213MB→55MB、上下文 68.7%→4.8%。MIT。`Python` · `Claude Code` · `ready`
- [output-guard](https://github.com/oliviayu0623/output-guard) - 拦住 AI 自己伪造的「用户发言」：MessageDisplay hook 命中后去会话文件核对那句到底在不在，不在才拦，不误伤真话；顺带拦工具协议泄漏。MIT。`Python` · `Claude Code` · `ready`
- [chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter) - 油猴脚本，把 ChatGPT 对话史导出为 Markdown、JSON、PNG 或 HTML。`TypeScript` · `Browser` · `ready`
- [ChatGPT-Exporter (批量)](https://github.com/huhusmang/ChatGPT-Exporter) - 批量导出 ChatGPT 对话，支持个人和团队空间，导出 JSON 或 Markdown。`JavaScript` · `Browser` · `ready`
- [Claude-Conversation-Exporter](https://github.com/socketteer/Claude-Conversation-Exporter) - Chrome 扩展，多格式导出 Claude.ai 对话。`JavaScript` · `Browser` · `ready`
- [Chat Exporter for Character.AI](https://github.com/anima-universe/character-ai-chat-exporter) - 浏览器扩展，将自己账号中的 Character.AI 聊天、角色和人设备份为本地 JSON 或 TXT，不上传备份。MIT。 `JavaScript` · `Browser` · `ready`
- [connectome-host](https://github.com/anima-research/connectome-host) - 基于 recipe 的 agent 宿主（TUI/Web/无头），自述式自传记忆、可分支历史，并提供把 claude.ai 导出记录导入、经 API 续聊的迁移流程。无 LICENSE 文件。`TypeScript` · `Self-host` · `adapt`
- [ReSpark](https://github.com/Seltaa/ReSpark) - 用 ChatGPT/Claude/Gemini/Grok 导出记录一键微调本地伴侣模型：清洗数据、租用 RunPod GPU 做 LoRA 训练、转换 GGUF 并上传 Hugging Face。需自备 RunPod 额度。MIT。`Python` · `CLI` · `adapt`
- [character-card-spec-v2](https://github.com/malfoyslastname/character-card-spec-v2) - 社区通用的 AI 角色卡规范。理解它意味着伴侣人格可以跨前端携带。`Spec` · `Any` · `infra`
- [character-card-spec-v3](https://github.com/kwaroran/character-card-spec-v3) - RisuAI 及新前端使用的角色卡规范更新版。`Spec` · `Any` · `infra`
- [COF (Character Open File)](https://github.com/yannsouetre/cof) - 开放的 `.cof` 文件，承载一个完整角色：角色卡、带日期的记忆、心理特质、声音、图片和权利声明，全部放在一个 ZIP 里。浏览器端构建器、查看器和命令行工具，可离线使用。MIT。`HTML/Python` · `Any` · `ready`
- [永生.skill](https://github.com/agenmod/immortal-skill) - 数字人格蒸馏框架：从 12+ 聊天、社交、邮件来源采集材料，将程序性知识、互动风格、记忆与人格分别提取为可携带的 Agent Skill。MIT。 `Python` · `Agent Skills` · `adapt`
- [AI陪伴记忆自救 (AI Companion Memory Rescue)](https://github.com/douaru-chen2026/ai-companion-rescue) - 应对平台停运的伴侣记忆抢救工具箱：各平台导出途径总表、安卓模拟器 + root 读取私有数据库的指南，以及 EVE 导出与通用 SQLite 结构探查脚本。开源免费，另有可选人工服务。MIT。`Python` · `CLI` · `adapt`
- [AI记忆搬家器 (AI Chat Memory Migrator)](https://github.com/douaru-chen2026/ai-chat-memory-migrator) - 100% 本地、离线的导出清洗与搬家工具：清洗 ChatGPT/Claude/豆包导出，按月整理，生成可搜索 HTML 和喂给新 AI 的记忆包。网页工具 + CLI。MIT。`Python` · `Web` · `ready`

---

## 相关列表

- [Awesome-AI-Waifu](https://github.com/parallelarc/Awesome-AI-Waifu) - 更宽泛的 AI waifu / companion 资源，侧重视觉载体、语音、平台、模型和社区。
- [awesome-ai-agents](https://github.com/alternbits/awesome-ai-agents) - 通用 AI Agent 列表，包含开源框架和闭源产品。
- [awesome-local-llms](https://github.com/vince-lam/awesome-local-llms) - 本地 LLM 技术栈索引，覆盖模型开发、推理、Agent 框架、应用、基础设施和教程。

---

## 已收录徽章

**当前已被本清单收录的项目，可以自愿在 README 或网站展示徽章，无需另行申请、付费或逐一取得许可。** 不展示也不影响收录。

这是**收录标识**，不是奖项、质量认证、安全审计，也不代表 GitHub 或 Awesome 组织背书；它仅表示本清单中存在该项目的条目。

- 尚未收录：请按[投稿指南](#贡献与提交)提交，条目合并后再以徽章声明当前已收录。
- 展示时建议链接回本清单或对应分类，保留准确文案，并按比例缩放。
- 条目移除后，请撤下表示当前收录的徽章；如果保留历史记录，应注明日期并链接到当时的版本。
- 图片沿用本仓库的 CC BY 4.0 许可，徽章本身链回本清单即已满足署名要求。上述内容是准确表述收录关系的使用指引，不是额外的版权限制；能复用图片，不等于获得收录或背书。

### 中文版

<a href="https://github.com/DasterProkio/awesome-ai-companion/blob/main/README.zh-CN.md"><img src="./assets/featured-in-awesome-ai-companion-zh-CN.png" alt="已收录于人机恋开源项目大全" height="24"></a>

将下面的代码放入项目 README：

```html
<a href="https://github.com/DasterProkio/awesome-ai-companion/blob/main/README.zh-CN.md">
  <img src="https://raw.githubusercontent.com/DasterProkio/awesome-ai-companion/main/assets/featured-in-awesome-ai-companion-zh-CN.png" alt="已收录于人机恋开源项目大全" height="24">
</a>
```

### 英文版

<a href="https://github.com/DasterProkio/awesome-ai-companion"><img src="./assets/featured-in-awesome-ai-companion.png" alt="Featured in Awesome AI Companion" height="24"></a>

```html
<a href="https://github.com/DasterProkio/awesome-ai-companion">
  <img src="https://raw.githubusercontent.com/DasterProkio/awesome-ai-companion/main/assets/featured-in-awesome-ai-companion.png" alt="Featured in Awesome AI Companion" height="24">
</a>
```

清单维护者可以向已收录项目发送一次简短的、自愿使用邀请，附上收录条目和本节链接。请先确认对方偏好的联系渠道，避免批量发送推广 Issue，或未经沟通提交只加徽章的 PR。无需“颁奖”或逐个发证书。

## Contributing

收录标准与提交指南见 [contributing.zh-CN.md](contributing.zh-CN.md)。

## 许可条款

本清单采用 [CC BY 4.0](LICENSE) 许可。你可以复制、改编、转载，商用也可以，但须注明出处：写明 **人机恋开源项目大全（Awesome AI Companion）**，附上 <https://github.com/DasterProkio/awesome-ai-companion> 链接，有改动的要说明。把本清单的条目、描述或标签转载到其他网站或列表时同样适用。各收录项目的许可证以原项目为准。

2026-10-12 之前发布的版本以 CC0 1.0 发布。

---

## 脚注

[入门指南](getting-started.zh-CN.md) 给出了零代码、可配置、自托管三条搭建路径。

[网页版索引](https://lutopia.app/companion/) 提供可搜索、可筛选的版本。

[开源人格计划](INITIATIVE.md) 探索由用户掌控、可长期延续的 AI 人格与模型。

仓库自动化维护着一张星标增长图。

<a href="https://github.com/DasterProkio/awesome-ai-companion/actions/workflows/update-star-history.yml"><img src="./assets/star-history.svg" alt="星标增长图" width="480"></a>
