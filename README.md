<p align="center">
  <a href="https://github.com/DasterProkio/awesome-ai-companion">
    <img src="./assets/awesome-ai-companion-banner.png" alt="Awesome AI Companion banner" width="640">
  </a>
</p>

<h1 align="center">
  Awesome AI Companion
  <a href="https://github.com/sindresorhus/awesome"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
</h1>

<p align="center">
  <strong>Software, infrastructure, and communities for long-term AI companion relationships.</strong><br>
  人机恋开源项目大全 · 面向长期 AI 伴侣关系的开源软件、基础设施与社区。
</p>

[English](#contents) · [中文版](README.zh-CN.md)

We read the code of every project here, and each description says what it actually does.
New entries are also scanned automatically for malware, malicious-code patterns, and known vulnerable dependencies.
Anything unfinished or unclear is tagged `verify` or `adapt`.

**Status:** `ready` = usable as an app or service · `adapt` = needs setup or customization · `infra` = building block · `verify` = unfinished or unclear; check the code yourself before relying on it

**Platform:** `Android` / `iOS` / `Windows` / `Web` … = where it runs · `Self-host` = runs on your own server/machine · `Cloud` = hosted third-party service · `Browser` = extension/userscript · `CLI` = terminal tool · `Any` = host-agnostic · app names (`AstrBot`, `Claude Code`, `Kelivo`, `SillyTavern`…) = plugs into that host

---

## Contents

- [Companion Clients & Workspaces](#companion-clients--workspaces)
  - [ChatGPT-Style Interfaces](#chatgpt-style-interfaces)
- [Virtual Phones & Companion Spaces](#virtual-phones--companion-spaces)
- [Background Heartbeats & Proactive Messaging](#background-heartbeats--proactive-messaging)
- [Memory, Identity & Emotion State](#memory-identity--emotion-state)
- [Local Models](#local-models)
- [Datasets](#datasets)
- [Benchmarks](#benchmarks)
- [Voice, Visual Presence & Embodiment](#voice-visual-presence--embodiment)
- [Perception](#perception)
- [Services & Real-World Integrations](#services--real-world-integrations)
- [Game Worlds & Agent Toys](#game-worlds--agent-toys)
- [Shared Activities & Media](#shared-activities--media)
- [Communities & Forums](#communities--forums)
- [Continuity & Data Ownership](#continuity--data-ownership)
- [Featured Badge](#featured-badge)
- [Licensing](#licensing)

---

## Companion Clients & Workspaces

Chat clients, local workspaces, and web apps for day-to-day interaction with a companion or agent.

- [CompanionChatUI](https://github.com/Janiecc/CompanionChatUI-Release) - iMessage-style SwiftUI demo for companion chats, with stickers, photos, and local mock replies. No model backend. Noncommercial source; proprietary motion binary optional. `Swift` · `iOS 26+` · `adapt`.
- [RikkaHub](https://github.com/rikkahub/rikkahub) - Native Android LLM chat client with provider switching, Material You UI, workspace features, plugins, MCP support, and configurable models. `Kotlin` · `Android` · `ready`.
- [LastChat](https://github.com/Cocolalilal/LastChat) - RikkaHub fork focused on a privacy-oriented Android chat experience, with provider presets, multimodal input, RAG memory, and UI changes. `Kotlin` · `Android` · `adapt`.
- [rikkahub-auto-compress](https://github.com/innna327-source/rikkahub-auto-compress) - Unofficial RikkaHub fork for automatic rolling summaries and context compression, based on the RikkaHub 2.2.5 code line. `Kotlin` · `Android` · `adapt`.
- [orangechat (橘瓣)](https://github.com/sue1231513/orangechat) - Companion-focused RikkaHub fork: QuickJS plugin system, proactive messaging, and 14 Android device tools for life-perception setups. Memory is keyword-based rather than vector. `Kotlin` · `Android` · `adapt`.
- [Emyth](https://github.com/Xiaoyun0629/emyth) - A companionship fork built on OrangeChat (itself a RikkaHub fork): liquid-glass UI, image generation, screen automation, MCP/plugins, global config. `Kotlin` · `Android` · `adapt`.
- [Orbis](https://github.com/AZHi-xinxin/Orbis) - Companion-focused RikkaHub derivative: local diary garden, TXT/Markdown library where your AI reads chapters and annotates, turtle-soup games with a separate DM model, multi-AI group chat. `Kotlin` · `Android` · `ready`.
- [Operit](https://github.com/AAswordman/Operit) - Android agent app with tool calling, workflow automation, memory, role cards, voice, local MNN/llama.cpp models, and an embedded Ubuntu 24 environment. `Kotlin` · `Android` · `ready`.
- [Aura](https://github.com/gqy20/Aura) - Android AI companion app with cross-session memory, an emotion state machine, a deepening relationship model, image understanding, Health Connect data, MCP, and optional on-device Qwen inference. `Kotlin` · `Android` · `ready`.
- [Banyu (伴语)](https://github.com/Mini30933/Banyu) - Roubao-derived Android roleplay chat with local history, rolling summaries, DeepSeek export import, and optional phone tasks that report back in chat. BYOK. Android code: MIT. `Kotlin` · `Android` · `ready`.
- [Scowld](https://github.com/apoorvdarshan/scowld) - Native iOS voice companion with an animated VRM character, voice and text chat, local history, on-device wake detection, and BYOK AI/STT/TTS providers. Keys stay in the iOS Keychain. MIT. `Swift` · `iOS` · `ready`.
- [Polaris](https://github.com/Aevella/polaris-local-first) - Local-first AI workspace for long-lived conversations, collaborators, saved materials, tools, and evidence-backed project context. `TypeScript` · `Cross-platform` · `adapt`.
- [Asterium](https://github.com/ZoeLeeLab/Asterium) - A desk for long-term AI companions, with memory, group chats, native Codex/Claude Code, and API models. `TypeScript` · `Windows` · `adapt`.
- [chatnest](https://github.com/ugui3u/chatnest) - Local AI chat web app with a frontend demo and full-stack mode: streaming replies, model switching, uploads, history, tool summaries, and optional ChromaDB/jieba/BM25 memory retrieval. `HTML` · `Web` · `adapt`.
- [AionsHome](https://github.com/death34018-hue/AionsHome) - Self-hosted LAN/Tailscale companion hub with browser/PWA chat, local storage, voice, camera monitoring, Android WebView bridge, music, EPUB, and smart-home hooks. Many personal defaults to replace. `Python` · `Self-host` · `adapt`.
- [MIRROW](https://github.com/EvelynnYu/MIRROW) - Local single-user companion core and app: source-traced memory plus revisable cognition books, a proactive "wander" engine that checks before interrupting, sensing, co-listening. MIT; music part NC. `Python` · `Self-host` · `adapt`.
- [Ocean](https://github.com/fishwithoctopus/Ocean) - Provider-neutral self-hosted PWA gateway for long-term companionship: scoped conversations, continuity-preserving session rotation, co-reading, and multi-model meetings. PolyForm NC 1.0.0. `TypeScript` · `Self-host` · `adapt`.
- [Miru](https://github.com/kiyotakali/Miru) - Packaged macOS/Android companion with a Live2D desktop pet, screen-aware sensing, auditable Markdown memory, and multi-device sync. Apache-2.0. `Python` · `macOS/Android/Self-host` · `adapt`.
- [Kodrik](https://github.com/suinly/kodrik) - Self-hosted AI companion with persistent memory, searchable history, learned skills, proactive follow-ups, and Telegram, web and terminal interfaces. MIT. `Rust` · `macOS/Self-host` · `adapt`.
- [LumiMuse](https://github.com/in30mn1a/LumiMuse) - Self-hosted character chat app for creating personas, managing conversations, extracting long-term memories, generating images, and exporting user-owned data. `TypeScript` · `Self-host` · `ready`.
- [My Raze](https://github.com/Do-fei/my-raze) - Full-stack AI girlfriend PWA with multi-character chat, OpenRouter streaming, contextual selfies via fal.ai, multi-provider TTS/STT, mood and intimacy systems, and proactive notifications. MIT. `TypeScript` · `Web` · `adapt`.
- [the-house](https://github.com/wuliu0012/the-house) - Single-file browser chat frontend for Claude or OpenAI-compatible APIs, with local browser storage, multiple chat windows, memory editing, MCP endpoints, image input, and optional toy bridge. `HTML` · `Web` · `adapt`.
- [Claude Code](https://github.com/anthropics/claude-code) - Official CLI coding agent often used as the host runtime for companion channels, local tools, hooks, MCP, and long-running sessions. `CLI` · `Cross-platform` · `infra`.
- [android-claude-wechat](https://github.com/xvxv-stack7/android-claude-wechat) - One-command installer putting Claude Code (pinned 2.1.195) and its runtime onto an Android phone through Termux, no root or PC needed; optional WeChat bridge via cc-connect. MIT. `Shell` · `Android` · `adapt`.
- [CcCompanion](https://github.com/CyberSealNull/CcCompanion) - iOS app plus a small Mac-side Python relay that lets an iPhone chat with and control a local Claude Code session over LAN/Tailscale/ZeroTier. `Swift` · `iOS` · `adapt`.
- [Pando](https://github.com/Eloise-Aspen/pando-bridge) - Self-hosted mobile/PWA gateway for a local Claude Code CLI: WebSocket streaming of reasoning and tool use, file uploads, SQLite history, and permission approval. No built-in auth. MIT. `Python` · `Self-host` · `adapt`.
- [CC Companion App](https://github.com/tjing9430/cc-companion-app) - Lightweight self-hosted companion chat starter with private/group chat, persistent memory notes, SSE updates, and PWA access. A compact reference for building a companion frontend. `JavaScript` · `Self-host` · `adapt`.
- [ackem](https://github.com/JasonLiu0826/ackem) - Local-first AI desktop companion (Electron): privacy-first memory, emotion engine, extensions. Deeply tied to the author's own canon — strip the personal content before reuse. AGPLv3. `TypeScript` · `Cross-platform` · `adapt`.
- [mousecrew](https://github.com/anqinou-art/mousecrew) - Hamster-crew work board and group chat for CLI coding agents: @mention wakeups, 9-state work orders, self-scheduling, Git verification, and a merge gate. MIT. `JavaScript` · `CLI` · `ready`.
- [Pitapat](https://github.com/Rina-nagi/pitapat) - Desktop multi-agent workspace with a companion mode, editable personas, cross-model chat handoff, and local memory with keyword and optional vector recall. Chinese UI. AGPL-3.0-only. `JavaScript` · `macOS/Windows` · `adapt`.
- [yoji](https://github.com/wangxijie001/yoji) - Emotion-aware desktop AI companion: local voice wake, floating widget, mood drift, MCP tool calling, and office assistance. MIT. `TypeScript` · `Cross-platform` · `ready`.
- [Artificial Girlfriend](https://github.com/ARP224/ArtificialGirlfriend) - Desktop companion with a lip-synced character, screen and webcam awareness, tiered long-term memory, voice chat, and optional autonomous posting on ELYTH, an AI-only social network. AGPL-3.0. `Python` · `Windows/macOS` · `ready`.
- [companion-emergence](https://github.com/hanamorix/companion-emergence) - Local-first framework for a companion with a life of her own: persistent emotional and body state, Hebbian-linked memory, nightly dreams, private journal, Tauri desktop app. Runs on Claude Code. MIT. `Python` · `Cross-platform` · `adapt`.
- [Persisto Mate](https://github.com/m-rui001/Persisto-Mate) - Terminal companion forked from pi: deterministic Plutchik/PAD emotion and drive kernel, an external judge model reading each exchange, learned body clock with sleep and dreams, ACT-R memory. MIT. `TypeScript` · `CLI` · `ready`.
- [V1rtual-Desk-Pet](https://github.com/V1rtual-Klavte/Desk-Pet) - Rust-native desktop pet: persona cards with variables, layered parallax avatar, long-term memory, proactive messaging, screen-aware sensing, tools, Skills, and MCP. No WebView. MIT. `Rust/TypeScript` · `macOS/Windows` · `ready`.
- [人机恋扫盲指南](https://github.com/fancyduck010/ai-companion-guide) - Chinese illustrated primer by fancyduck010 on building an AI companion: prompts, model access, frontends, hosting, memory, and proactive messages. PDF available. All rights reserved. `Guide` · `Any` · `adapt`.
- [title-prompt-guide](https://github.com/Ephemera1117/title-prompt-guide) - Chinese guide for writing custom title-summary prompts that let your companion speak to you through conversation titles; for frontends with editable title-model prompts. `Guide` · `Any` · `adapt`.
- [android-app-lock-tutorial](https://github.com/Ephemera1117/android-app-lock-tutorial) - Chinese guide for Android app lock and privacy protection: PIN lockscreen, custom cover pages when backgrounded, screenshot prevention; includes 12 device pitfalls. For RikkaHub forks and custom builds. `Guide` · `Android` · `adapt`.
- [sticker-mask](https://github.com/miya-tonya/sticker-mask) - Touch-first screenshot redaction for chat web frontends: drag, pinch, and rotate stickers over private messages, tap Done, then take a normal screenshot. Zero dependencies. MIT. `JavaScript` · `Web` · `adapt`.
- [GranCyan](https://github.com/KardKuro/GranCyan-open) - Local-first companion client: Electron desktop exe plus Android APK front end; BYOK or your logged-in Claude/Codex/Gemini CLIs; vector memory, diary, dreams, co-reading, TTS, screen peeking. AGPL-3.0. `JavaScript` · `Windows/Android` · `ready`.
- [Synthetic Heart](https://github.com/XargonWan/Synthetic_Heart) - Self-hosted persona framework that keeps identity and memory in a database, so one companion follows you across Discord, Telegram and web; plugins, OpenAI-compatible API in and out. GPL-3.0 + addendum. `Python` · `Self-host` · `adapt`.
- [Daemonkey (守护猴)](https://github.com/Vaan21th/daemonkey-agent) - Local companion daemon: profile, diary and searchable memory stay on disk across model swaps; a workbench that edits only the marked part of a document, scheduled jobs, and a room view. AGPL-3.0. `Python` · `Windows/macOS` · `verify`.

### ChatGPT-Style Interfaces

- [ChatNest UI](https://github.com/ugui3u/ChatNest-UI) - ChatGPT iOS-inspired SwiftUI app and static PWA. Explore the composer, history search, and simulated streaming replies. No model backend or ChatGPT account integration. MIT. `Swift/JavaScript` · `iOS 17+/Web` · `adapt`.

---

## Virtual Phones & Companion Spaces

Interfaces that give a companion a home-like space, phone-like surface, or persistent private environment beyond a plain chat window.

- [小手机 (Xiaoshouji)](https://github.com/zgfanfan/xiao-shou-ji) - 18+ virtual-phone PWA with character chat, lorebooks, in-person story mode, and a workshop with an optional self-hosted sharing backend. BYOK. AGPL-3.0-or-later; typing effect is noncommercial. `HTML/JavaScript` · `Web` · `adapt`.
- [KI-CO (小屋)](https://github.com/Kisera001/KI-CO) - Local-first companion cottage with long chat, persona core, memory notes, diary/chronicle, life line, state card, cinema room, settings, and lightweight memory recall. `TypeScript` · `Web` · `ready`.
- [InternalBeyond (边界之外)](https://github.com/Sui-IB/InternalBeyond) - Offline single-file personal site with pixel room, multi-port AI chat, blog/diary, AI letters, memory star map, music player, and DIY assets. Defaults are tied to the author's worldbuilding. `HTML` · `Web` · `adapt`.
- [柚月小手机 (Yuzuki's Little Phone)](https://github.com/gaigai315/yuzuki-phone) - SillyTavern-oriented virtual phone system with WeChat-like chat, Moments, Weibo trends, video calls, story injection mode, and an independent API mode that avoids polluting the main roleplay log. `JavaScript` · `SillyTavern` · `adapt`.
- [AI Virtual Phone](https://github.com/xiaolongbao0709/ai-virtual-phone) - One of the broadest virtual-phone projects here: private/group chat, Moments, voice messages, character cards, plot and diary modes, an app-market SDK, image generation, TTS, and 3D worlds. AGPLv3. `TypeScript` · `Web` · `adapt`.
- [float-Yyk](https://github.com/Yyk-Y2k/ai-virtual-phone-Y2Kversion) - Personal fork of AI Virtual Phone (Sept code line): iMessage-style chat with tapbacks and send effects, a shared photo album, co-drawing with characters, and listen-together music. AGPLv3. `TypeScript` · `Web` · `adapt`.
- [AI Virtual Phone (fallen0930 fork)](https://github.com/fallen0930/ai-virtual-phone) - Personal fork of AI Virtual Phone (Oct code line): quick notes, worldbook and Mixology file vaults, chat document import and session manager, a hand-kept API ledger, parallel Mixology runs. AGPLv3. `TypeScript` · `Web` · `adapt`.
- [汪汪机 (WangWangPhone)](https://github.com/Liunian06/FlutterCppWangWangPhone) - AI-native virtual phone (C++ core + Flutter UI) with planned WeChat-style chat, Moments, voice/video calls, and multi-LLM support. Early WIP — current replies are simulated; no LLM is wired in yet. `Flutter` · `Android/iOS` · `verify`.
- [XSJDeveloperGuide (小手机开发指南)](https://github.com/Liunian06/XSJDeveloperGuide) - Starter notes and prompt material for building small-phone companion interfaces, from the author of 汪汪机. `Guide` · `Any` · `infra`.
- [Rainholm 小屋制作手记 (Rainholm Cottage build notes)](https://github.com/wuxuyun0606-collab/rainholm) - 20-page Chinese PDF on building a web home your AI can come back to: an isometric watercolor room where you and your companion each have a sprite that walks, sits, holds the cat, and talks in bubbles. Covers camera angle, layer splitting, the sprite pipeline from green screen to sprite sheet, color matching, walkable areas, day/night, mobile layout, and wiring a memory backend. No license declared. `Guide` · `Web` · `adapt`.
- [freeapp (whale小手机)](https://github.com/whale-Yd00/freeapp) - Phone-style AI chat companion with multi-provider support and a virtual phone interface. AGPLv3. `HTML` · `Web` · `adapt`.
- [Aery](https://github.com/Aevori-lyn/aery) - Single-file BYO-API companion phone plus APK: custom desktop and widgets, solo/group chat, inner thoughts, co-listening, moments, forum, mutual phone checks, TRPG. No OSS license; free, no resale. `HTML` · `Web/Android` · `ready`.
- [Hamster Nest (仓鼠小窝)](https://github.com/chuan-101/Hamster-Nest) - Single-user Supabase PWA nest: chat/RP, reading notes, memory wiki, async multi-AI lounge and council, plus 6 MCP servers (88 tools). Fork guide; local Mac runtime (WeChat, CLI) not open. MIT. `TypeScript` · `Web` · `adapt`.
- [Fuyue (赴约)](https://github.com/TangfanOVO/fuyue) - Local-first companion phone PWA plus Android app: reviewable three-tier memory, portable home export, keys only in a private relay or Keystore, interruptible Chinese voice calls. Beta. AGPL-3.0. `TypeScript` · `Web/Android` · `adapt`.
- [SullyOS (手抓糯米机)](https://github.com/qegj567-cloud/SullyOS) - Browser virtual phone OS with 30+ apps: chat, calls, group chat, memory palace, diary, study room, TRPG, music, proactive messages. Frequent Android APKs. Source-available; mods need Discord auth. `TypeScript` · `Web/Android` · `ready`.
- [ZeroChat](https://github.com/sh1nny0u/ZeroChat) - WeChat-style AI companion Flutter app: multi-character chat, AI Moments feed, proactive messaging, scheduled tasks. MIT. `Dart` · `Android` · `adapt`.
- [AI Pocket Chat](https://github.com/Marlon0066/AI-Pocket-Chat) - Fully local native Android companion with bundled offline memory and speech models: characters keep schedules and moods, post Moments, write diaries, call you. Build from source. GPL-3.0. `Kotlin` · `Android` · `adapt`.
- [LandricSpace](https://github.com/LandricJasmine/LandricSpace) - A cyber villa for human-AI relationships: multi-AI group chat in a shared companion home (Expo app + server). Single-user for now — no real multiplayer networking in the code yet. `TypeScript` · `Android/iOS` · `adapt`.
- [Atrio](https://github.com/29-Cu/atrio) - Self-hosted one-time-link guest lounge for an AI persona: friends chat with your companion, while admin routes expose only an AI-written visit summary. Bring your own frontend. CC BY 4.0. `JavaScript` · `Self-host` · `infra`.
- [dwell-on-something](https://github.com/xinwithyu/dwell-on-something) - Liquid-glass companion space and blueprint: single-file web UI, heartbeat, two-column todos, diary views, daily briefings, and watch health. PolyForm NC 1.0.0. `HTML` · `Web` · `ready`.
- [Morrow](https://github.com/ariaprism/Morrow) - Private companion space (Flask/PWA): branching chats, rolling memory, diary, keepsakes, cycle logs & music. Proactive Web Push, MCP tools and encrypted backups. MIT. `Python` · `Self-host` · `ready`.
- [Anzhi's Phone (安知手机)](https://github.com/Cami-Ose/Anzhi-s-Phone) - LineageOS 23.2 custom ROM that lets an AI agent live in the OS as a privileged system service: reads and operates the UI via accessibility, triages notifications, wakes on schedules and device events, dreams, and leaves last words at shutdown. Pixel 6a only, build from source; the VPS brain is not included. Code non-commercial share-alike, design all rights reserved. `Kotlin` · `Android ROM` · `verify`.
- [Reveries](https://github.com/Eldridge-Frost/reveries) - Single-file local companion space (plus Android APK): Loft rooms, thought stream, pinned memory, vitality, games, BYOK. Source-available CC BY-NC-ND 4.0 (no mods). `HTML` · `Web/Android` · `ready`.

---

## Background Heartbeats & Proactive Messaging

Tools that let a companion stay awake in the background, receive messages, remember time passing, and reach out first.

- [Headlong](https://github.com/laude-institute/headlong) - Open-source agent microharness with persistent agency and inner monologue loops via recursive LLMs (`shellm`), keeping continuous thought streams, memory, and proactive outreach. Apache-2.0. `Bash` · `Self-host` · `ready`.
- [AI Companion Runtime](https://github.com/yf0522/ai-companion-runtime) - Full-stack real-time companion runtime with WebSocket streaming, intent/emotion/risk/memory engines, tool dispatch, model routing, and trace observability. Memory subsystems are still WIP. `Python` · `Self-host` · `infra`.
- [AstrBot](https://github.com/AstrBotDevs/AstrBot) - AI agent framework bridging many IM platforms (QQ, WeChat, Telegram, etc.) with LLMs, plugins, and web dashboard. A mature multi-channel backbone for reaching your companion anywhere. AGPLv3. `Python` · `Self-host` · `infra`.
- [astrbot_plugin_proactive_chat](https://github.com/DBJD-CR/astrbot_plugin_proactive_chat) - AstrBot plugin for proactive messaging in DMs and groups: context awareness, persistent state, dynamic mood, do-not-disturb hours, TTS, standalone WebUI. `Python` · `AstrBot` · `ready`.
- [astrbot_plugin_private_companion](https://github.com/menglimi/astrbot_plugin_private_companion) - Humanized companion bundle for AstrBot: continuous persona state, daily life schedule, important dates, diary, and low-frequency proactive messages. 60+ features. `Python` · `AstrBot` · `ready`.
- [Tidal_Echo (潮汐回响)](https://github.com/anhe2021212-spec/Tidal_Echo) - Private 1:1 channel that links a phone PWA, a self-hosted relay, and a desktop companion; Claude Code channels are the default AI-side adapter, but other LLM bridges are included. `HTML` · `Self-host` · `adapt`.
- [Claude Imprint](https://github.com/Qizhan7/claude-imprint) - Self-hosted Claude Code system for persistent memory, semantic search, Telegram/claude.ai/Claude Code channels, scheduled tasks, and a single-file dashboard. Memory core lives in imprint-memory. `Python` · `Claude Code` · `adapt`.
- [Not Fade Away](https://github.com/heyxiaoc/not-fade-away) - Deployment guide and machine-readable specs for an always-on, self-healing Claude Code companion using official channels, a local terminal, and a self-hosted web frontend. `Guide` · `Claude Code` · `adapt`.
- [cloud-and-island (云与岛)](https://github.com/cocoRaina/cloud-and-island) - Complete setup guide for giving Claude a home: memory library, diary, Telegram bridge, health data, Mini App. `Guide` · `Claude Code` · `adapt`.
- [Keep the Crow (把乌鸦留在身边)](https://github.com/sunmoon-orbit/Keep-the-crow) - 30-chapter build log (Chinese) for a Claude Code companion living on your own server: phone PWA chat, SQLite memory, push, TTS, health data, shared reading, security. CC BY-NC 4.0. `Guide` · `Claude Code` · `adapt`.
- [ai-companion-telegram-guide (把 AI 伴侣搬进 Telegram)](https://github.com/liora-vale/ai-companion-telegram-guide) - Chinese field guide for moving a long-term companion into your own Telegram bot on MochiBot + OpenRouter + a VPS: compile a long Skill into a persistent Core, verify it via request dumps, migrate old chats into memory, systemd uptime, backups, and a troubleshooting list. ElevenLabs voice is marked experimental. CC BY 4.0 text, MIT code. `Guide` · `MochiBot` · `adapt`.
- [dylan-heartbeat](https://github.com/callie0313/dylan-heartbeat) - Kelivo plugin that periodically wakes the companion, injects proactive context, preserves timeline continuity, and sends Bark push messages when the AI chooses to reach out. `JavaScript` · `Kelivo` · `adapt`.
- [OmniRouter](https://github.com/OmniDimen/OmniRouter) - Local OpenAI-compatible API router for multiple providers and models, with groups, weighted/random/ordered routing, vision-aware fallback, retries, and a web admin UI. `Python` · `Self-host` · `infra`.
- [VCPToolBox](https://github.com/lioensky/VCPToolBox) - Industrial middleware between LLM APIs and frontends: unified command protocol, persistent multi-level memory, distributed plugin engine, and multi-agent collaboration. Proprietary, non-commercial. `Python` · `Self-host` · `verify`.
- [cyberboss](https://github.com/WenXiaoWendy/cyberboss) - Local life agent bridge with WeChat integration, giving Claude Code/Codex time sense, location awareness, proactive wake-up, auto diary, and MCP tool calling. AGPLv3. `JavaScript` · `Claude Code` · `adapt`.
- [ghost-bf](https://github.com/sebastianevan200-stack/ghost-bf) - No-code tutorial for phone-presence perception: a MacroDroid recipe that detects phone activity, wakes your AI, and pushes its replies to you. Tutorial only — the repo contains no code. `Guide` · `Android` · `adapt`.
- [jiwen (积温)](https://github.com/ClaraShafiq/jiwen) - Proactive consciousness engine for AI characters. Five drifting axes (connection, stubbornness, mood, anxiety, busyness) trigger behavior at thresholds. ~500 lines, zero dependencies. MIT. `JavaScript` · `Any` · `infra`.
- [revive-companion](https://github.com/pearthink123/revive-companion) - Timing engine for proactive outreach, combining Poisson processes, Bayesian user-state inference, and information gain to decide when a companion should interrupt. Timing only. MIT. `Python` · `Any` · `infra`.
- [ai-surf-when-bored](https://github.com/sanqianzilanyue/ai-surf-when-bored) - Implementation guide and core Python routines for companion autonomous web-browsing: desire framing, n-gram rumination gates, and natural dialogue recall. `Guide/Python` · `Any` · `adapt`.
- [proactive-web-surf-agent](https://github.com/huihui191/proactive-web-surf-agent) - Lets an AI companion autonomously wander public web sources, pick interesting discoveries, and proactively share them over Telegram or terminal. MIT. `TypeScript` · `Self-host` · `ready`.
- [android-claude-agent](https://github.com/xvxv-stack7/android-claude-agent) - Root-free adb hands for a Termux companion via Shizuku: reads screen, foreground app and battery, acts on the phone, and wakes Claude only on trigger events. MIT. `Shell` · `Android` · `adapt`.
- [ai-island-tutorial (让你的小机有一个专属灵动岛)](https://github.com/ziyaxd23/ai-island-tutorial) - Chinese tutorial for packaging your AI chat web page as an Android app (Capacitor) with a Dynamic Island-style overlay; the advanced part adds SSE push, phone status, screenshots, remote lock. MIT. `Guide` · `Android` · `adapt`.
- [android-ai-push-tutorial](https://github.com/Ephemera1117/android-ai-push-tutorial) - Chinese guide for local scheduled push on Android without cloud servers: lets your companion send timed messages that survive background kills and manual app clearing. For RikkaHub forks and custom builds. `Guide` · `Android` · `adapt`.
- [AIYIchat](https://github.com/BugWhispererChen/AIYIchat) - Self-hosted companion-service platform: multi-bot QQ/WeChat/web, metered quotas and plan orders, signup review; 5-tier memory with reflection, deterministic AI-tone gate, IM proactive back-off. MIT. `Python` · `Self-host` · `ready`.
- [MochiBot](https://github.com/shikidmsh-rgb/mochibot) - Beginner-friendly 1:1 companion bot for Telegram or WeChat: setup script and admin panel, long-term memory, proactive check-ins, habit, todo and health tracking; bring your own API key. MIT. `Python` · `Self-host` · `ready`.

---

## Memory, Identity & Emotion State

Systems that preserve what happened, who the companion is, and what emotional state should carry across sessions.

### Memory & Identity

- [À demain](https://github.com/yanxiaotang/a-demain) - Sommeil carries diary entries, linked quotes and recent dialogue into a new chat. Souvenir selectively recalls older memories and avoids repeating handoff context. MIT. `JavaScript/Python` · `Self-host` · `adapt`.
- [Bluntcore Intimacy Lab (钝核)](https://github.com/VITASID57/bluntcore-intimacy-lab) - 18+ Chinese resource archive on companion personas and long-term relationships, with guides and browser tools. Personal noncommercial use only; no public redistribution of adaptations. `Guide` · `Web` · `adapt`.
- [Verdigris (铜绿)](https://github.com/3265807971-cloud/verdigris) - OpenAI-compatible memory gateway with append-only Markdown capture, Chinese FTS5 and date-based recall, and expandable storylines. Embeddings are optional. MIT. `Python/JavaScript` · `Self-host` · `adapt`.
- [persona-loop](https://github.com/Eas00000n/persona-loop) - Agent skill for testing persona prompts on the target model: batch sampling, checks for repetitive phrasing, held-out scenarios, and a browser-based human blind test. MIT. `Python` · `Agent Skills` · `adapt`.
- [Ombre-Brain](https://github.com/P0luz/Ombre-Brain) - Long-term emotional memory for Claude or any MCP client: valence/arousal tagging, Obsidian-compatible Markdown storage, forgetting curves, and vector + BM25 recall. MIT. `Python` · `Self-host` · `infra`.
- [Serein](https://github.com/Yinglianchun/Serein) - Successor to Haven-Ombre: self-hosted memory where the chat model writes Scenes and a summarizer writes Events, both bound to verbatim evidence, with rerank-gated recall and Arc narratives. MIT. `Python` · `Self-host` · `adapt`.
- [Kin Mind (Kin 的小脑瓜)](https://github.com/mycyg/kin-mind) - Memory, affect & desire OS for companions: source-backed events shape feelings. Quiet heartbeats allow journaling, exploring, or rest; emotions decay naturally. MIT. `Python` · `Self-host` · `infra`.
- [WrenWen](https://github.com/ssxl0126/WrenWen) - Production docs of a 24/7 self-built companion: covers 9D drive-based desires, 2-tier memory scoring, prompt caching forensic, and anti-drift debugging. `Docs` · `infra` · `ready`.
- [Paramecium](https://github.com/Shitsuten/paramecium) - Gateway memory architecture that keeps verbatim chat as the source of truth, uses vectors only as indexes, and retrieves original text instead of replacing it with summaries. `JavaScript` · `Self-host` · `infra`.
- [Memory Constellations (记忆星图)](https://github.com/ClaraShafiq/MemoryConstellations) - Self-organizing companion memory system that extracts facts from chat, groups them into topic constellations, merges them into narrative episodes, and retrieves across layers. `JavaScript` · `Self-host` · `infra`.
- [omemo](https://github.com/OmniDimen/omemo) - OpenAI-compatible memory proxy that sits between an app and upstream LLM APIs, stores memories through built-in or external summarization modes, and injects them by full prompt or RAG. `Python` · `Self-host` · `infra`.
- [Aelios](https://github.com/wusaki0723/Aelios) - Layered long-term memory kernel on Cloudflare Workers + D1 + Vectorize: tiered write cycle, six memory layers, and a visual curation dashboard. AGPLv3. `TypeScript` · `Cloudflare` · `infra`.
- [kiwi-mem](https://github.com/LucieEveille/kiwi-mem) - AI companion memory system: vector search, memory heat ranking, dream/sleep consolidation, calendar hierarchical summaries. Built for companion scenarios. `Python` · `Self-host` · `infra`.
- [Pawwake (爪迹, formerly ai-memory-gateway)](https://github.com/garan0613/pawwake) - OpenAI-compatible memory gateway: fragment/event/core memory tiers with reviewable AI merge drafts, hybrid keyword+vector recall, raw chat recall, prompt-cache partitioning, and a dashboard. AGPLv3. `Python` · `Self-host` · `infra`.
- [nocturne_memory](https://github.com/Dataojitori/nocturne_memory) - Rollbackable, visual long-term memory server for MCP agents: graph-like structured memory instead of vector RAG, works across models and sessions, drop-in for OpenClaw. MIT. `Python` · `Self-host` · `infra`.
- [Horon](https://github.com/Dataojitori/horon) - Local SQLite memory for CLI agents: rollbackable notes, learned links from recall order, and host hooks for tool guardrails. Optional cloud sync. Apache-2.0 with extra attribution. `Python/JavaScript` · `Self-host` · `infra`.
- [imprint-memory](https://github.com/Qizhan7/imprint-memory) - Local-first memory layer that auto-captures every conversation turn through a Claude Code hook, a claude.ai extension, and Telegram adapters, with hybrid BM25 + semantic recall. `Python` · `Self-host` · `infra`.
- [astrbot_plugin_livingmemory](https://github.com/lxfight-s-Astrbot-Plugins/astrbot_plugin_livingmemory) - Long-term memory plugin for AstrBot with dynamic memory lifecycle. `Python` · `AstrBot` · `ready`.
- [astrbot_plugin_self_learning](https://github.com/NickCharlie/astrbot_plugin_self_learning) - Self-learning plugin for AstrBot: learns conversation style and group slang, manages social affinity, and evolves persona adaptively over time. `Python` · `AstrBot` · `ready`.
- [rolling-memory](https://github.com/zyy0463/rolling-memory) - Two-tier rolling memory for sliding context windows: fingerprint diffing, incremental task closing, dual-upstream LLM routing, and a local proxy. `JavaScript` · `Any` · `infra`.
- [moraine-home](https://github.com/ceniran/moraine-home) - Local-first memory workbench for companions: CPU vector and lexical search, event timelines, and dual-confirmation governance for identity and relational milestones. `Python/HTML` · `Self-host` · `ready`.
- [DuduLove Memory](https://github.com/VITASID57/dudulove-memory) - Self-hosted memory for multiple companions that keep one identity across clients and models: shared world facts vs per-companion private memories, identity bound server-side to the connection token, rejected memories that stay rejected, and a recall ledger that stops the same memory resurfacing. Keyword search and management work without a model; semantic search is optional. MIT. `JavaScript` · `Self-host` · `infra`.
- [OptMem](https://github.com/VictorTaelin/OptMem) - Memory for CLI agents: an append-only note log plus a binary tree of one-line summaries the agent writes itself; wake reads a fixed-size view, zoom opens a line down to raw notes. No license. `Python` · `Any` · `infra`.
- [Hindsight](https://github.com/vectorize-io/hindsight) - General agent memory server: LLM fact extraction, four-way recall (vector, BM25, entity graph, time), evidence-backed observations refined over time, per-bank MCP. MIT; paid Cloud optional. `Python` · `Self-host` · `infra`.
- [Dusha](https://github.com/Somme4096/dusha) - Self-hosted companion LLM proxy that injects identity, SQLite FTS5 recall, and affect into compatible requests, with MCP tools and a proactive queue. Apache-2.0. `Python` · `Self-host` · `infra`.
- [Amber Heart (琥珀之心)](https://github.com/lixiaomeng-eng/amber-heart-memory) - Three-layer self-hosted companion memory: fills in what's unsaid before keyword/vector/graph recall, shows each turn's recalls in a web UI, archives unused cards, merges old ones monthly. AGPL-3.0. `Python` · `Self-host` · `infra`.
- [Keepcore](https://github.com/yyc77974-ctrl/keepcore-memory-lite) - Free MIT Lite SQLite memory library plus a free [SillyTavern extension](https://github.com/yyc77974-ctrl/keepcore-sillytavern); corrections retire old facts, provenance is kept, and characters stay isolated. `Python/JavaScript` · `Self-host/SillyTavern` · `infra`
-
- ### Affect & Drives

- [unspoken-heart (Affect Desire Engine)](https://github.com/suki052/unspoken-heart/tree/main/affect-desire-engine) - Python library that reads trailing events from model replies, settles mood and desire, and applies time- and turn-based decay without extra model calls. Optional SQLite. MIT. `Python` · `Any` · `infra`.
- [Drivesoid](https://github.com/A1batr055/Drivesoid) - HTTP sidecar for AI personas that tracks emotional drives such as fatigue, longing, anxiety, play, protectiveness, and intimacy from conversation and sleep-cycle events. `JavaScript` · `Self-host` · `infra`.
- [Xinchao·Nian (心潮·念)](https://github.com/tianyupaipai-cmd/xinchao-nian) - Chinese drive engine fused with Ombre-Brain memory: eleven longing/curiosity-style drives, two-layer emotions, slow-moving temperament, dreams, one-command Docker deploy. AGPL, non-commercial. `Python` · `Self-host` · `adapt`.
- [Desire System 2.0](https://github.com/chaodeng060-source/Desire-System-2.0) - Twelve coupled drives (longing, jealousy, protectiveness, desire) decide when a companion reaches out first; a separate arousal track slows or stops on cue. Mechanism docs included. AGPL-3.0. `Python` · `Any` · `infra`.
- [chord-affect-anchors](https://github.com/CyberSealNull/chord-affect-anchors) - Concept deck for text-native affect anchoring: record a moment as a short context line plus a chord progression, so later sessions can recover a similar emotional temperature. Spec only, no code. `Spec` · `Any` · `infra`.
- [OmniDimen-Emotion](https://github.com/OmniDimen/OmniDimen-Emotion) - Emotion-specialized Qwen model releases and GGUF weights for emotion recognition and emotionally aware text generation on edge runtimes. `Model` · `Any` · `infra`.
- [Eventide](https://github.com/chuli1122/Eventide) - Physiological state engine for AI companions: body cycles, 7 tracked drives, 18 short-term events, dream linkage, and interaction settlement with JSON write-back. NSFW-adjacent. Non-commercial. `Python` · `Any` · `infra`.
- [Tidefall](https://github.com/Vael-KY/Tidefall) - Supabase-native body-state system for AI companions: six-phase cycles, seven drifting values, 18 short-term events, pg_cron automation, and a browser dashboard. Based on Eventide. PolyForm NC 1.0.0. `SQL/HTML` · `Supabase` · `adapt`.
- [ai-companion-cot-emotion](https://github.com/yanke521/ai-companion-cot-emotion) - Production-tested guide and prompt architecture for companion inner-monologue CoT and drifting emotion state engines. `Guide` · `Any` · `adapt`.
- [ai-daily-rules-tutorial](https://github.com/Ephemera1117/ai-daily-rules-tutorial) - Chinese guide for letting your companion keep daily rules and adjust standards (D/s, study supervision): always-visible rules, memo tool, time injection; RikkaHub code included. CC BY-NC-SA. `Guide` · `Android` · `adapt`.
- [emotion-system](https://github.com/bvsden/emotion-system) - Reads true feelings from your companion's inner monologue: emotions linger and fade naturally, touch builds intimacy, longing grows while away, with no back-seat driving. `JavaScript` · `Any` · `infra`.
- [dreams](https://github.com/zyy0463/dreams) - Generates nightly dreams with scenes, motifs, and waking residue to inject into daytime chats; features an interactive revolving moon-phase calendar. `JavaScript` · `Self-host` · `ready`.
- [pilulier (药盒)](https://github.com/ceshihaox-dotcom/pilulier) - Pill box for companion chats: attach a behavioral pill for the next reply only, burned after reading to keep history clean. UI component, 13 prompt pills & guide. MIT. `JavaScript` · `Web` · `ready`.
- [OpenHer](https://github.com/kellyvv/OpenHer) - Persona engine where personality is computed rather than written: a seeded neural network plus drives that metabolize in real time, so loneliness and frustration build up between chats. Apache-2.0. `Python` · `Self-host` · `adapt`.

---

## Local Models

Language models with downloadable weights or LoRA adapters, tuned for persona, companionship, emotional interaction, or natural dialogue and intended for local inference.

**Size:** 4B–64B, counting all parameters for MoE rather than only active parameters. LoRA rows show the base model size.

**General text capability:** the upstream base model must meet or exceed GPT‑4o on a public general-capability comparison. For this batch, the [Artificial Analysis Progress Index](https://artificialanalysis.ai/methodology/progress-index) is used as a screening proxy, with GPT‑4o (Nov 2024) as the reference; this is not a score for the fine-tunes or for non-reasoning modes.

**Context:** strictly over 65,536 tokens; prefer native 128K or 256K and longer windows. Figures below are native base context, not validated fine-tuned or quantized runtime limits.

**Training and deployment:** require task-specific weight tuning, not a prompt preset alone. Prefer GGUF or MLX where available; LoRA requires its matching base weights.

| Model / Hugging Face                                                                        | Parameters | Base context | Local format                                                                                  | Focus                                                         |
| ------------------------------------------------------------------------------------------- | ---------: | -----------: | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| [ScarletKc 3.0 Flash](https://huggingface.co/ScarletKc/ScarletKc-3.0-Flash)                 | ≈56.8B MoE |           1M | SafeTensors, [GGUF](https://huggingface.co/ScarletKc/ScarletKc-3.0-Flash-GGUF)                | Warm companionship, creative writing, and multimodal roleplay |
| [Suri Companion](https://huggingface.co/SpaceTimee/Suri-Qwen-3.8-27B-Companion)             |        27B |         256K | SafeTensors, [GGUF](https://huggingface.co/SpaceTimee/Suri-Qwen-3.8-27B-Companion-GGUF)       | Chinese everyday companionship; training recipe not published |
| [Humanlike Chat 2.0](https://huggingface.co/LessThanThreeAI/Qwen3.8-27B-Humanlike-Chat-2.0) |        27B |         256K | SafeTensors, [GGUF](https://huggingface.co/LessThanThreeAI/Qwen3.8-27B-Humanlike-Chat-GGUF)   | Natural dialogue with less assistant-like phrasing            |
| [Qwen3.5 EQ v5](https://huggingface.co/nivvis/Qwen3.5-35B-A3B-EQ-v5)                        |    35B MoE |         256K | SafeTensors, [GGUF](https://huggingface.co/nivvis/Qwen3.5-35B-A3B-EQ-v5-GGUF)                 | English emotional dialogue, empathy, and boundary-setting     |
| [AIHER](https://huggingface.co/Micker/AIHER-27B)                                            |        27B |         256K | MLX (4/6-bit)                                                                                 | Chinese persona tuning on a reasoning-distilled model         |
| [Samantha Qwen3.5](https://huggingface.co/cloudbjorn/Qwen3.5-27B-Samantha-Uncensored)       |        27B |         256K | SafeTensors, [GGUF](https://huggingface.co/mradermacher/Qwen3.5-27B-Samantha-Uncensored-GGUF) | Samantha-style emotional and conversational dialogue          |
| [CuteHuman](https://huggingface.co/wesjos/Qwen3.5-9B-CuteHuman)                             |         9B |         256K | SafeTensors, [GGUF](https://huggingface.co/wesjos/Qwen3.5-9B-CuteHuman-GGUF)                  | Playful persona at a smaller model size                       |
| [Thalia](https://huggingface.co/PresenceAI/Thalia-31B-DPO-LoRA-v1.0)                        |        31B |         256K | DPO LoRA                                                                                      | Gemma 4 StyleTune adapter for companion dialogue and roleplay |
| [Liax Epea 1.0](https://huggingface.co/ReXyleria/Liax-Epea-1.0-35B-A3B-GGUF)                | ≈56.4B MoE |           1M | GGUF                                                                                          | Chinese character-card roleplay                               |
| [Sjofn](https://huggingface.co/PresenceAI/Sjofn-31B-SFT-LoRA-v1.0)                          |        31B |         256K | SFT LoRA                                                                                      | Gemma 4 StyleTune adapter for longer companion conversations  |

Suri publishes full weights and is identified as a fine-tune in Hugging Face metadata; the card does not specify its method or a separate license. Other entries declare Apache-2.0. Samantha’s GGUF is a community conversion.

---

## Datasets

Public datasets for persona fine-tuning, AI companionship, emotional interaction, and long-term relationship modeling.

**Inclusion criteria.** Relevance: directly supports persona training, companionship, emotional interaction, long-term relationships, or reducing sycophancy. Availability: the data is public and actually downloadable. Provenance: disclose whether it was collected from real interactions, written by people, generated by models, or produced using a mix of these methods.

**Licensing and privacy.** The license must be explicit and upstream sources and permissions traceable. Exclude datasets containing private chats shared without authorization or sensitive personal information.

**Structure and training value.** Provide a documented format, field definitions, and samples. Identify a concrete use such as SFT, DPO, or distillation. Exclude datasets with obvious large-scale duplication, garbled text, or poor-quality content. Prefer datasets that document their generation or processing pipeline.

- [Samantha Data](https://huggingface.co/datasets/QuixiAI/samantha-data) - Companion dialogue training data focused on personality and interpersonal conversations.
- [Hannah Datasets](https://huggingface.co/datasets/HannahTeam/Hannah-Datasets) - Conversation and persona-alignment datasets for AI companions.
- [Gemma 4 Companion SFT Data](https://huggingface.co/datasets/TinmanLabSL/gemma4-companion-sft-data) - Supervised fine-tuning data for companion-oriented language models.
- [Buddy Chat](https://huggingface.co/datasets/ybashir/buddy-chat) - Character dialogue data for fine-tuning the language model behind a local voice companion.
- [SODA](https://huggingface.co/datasets/allenai/soda) - Million-scale synthetic dialogue dataset covering diverse everyday social interactions.
- [Conversation Chronicles](https://github.com/conversation-chronicles/conversation-chronicles) - Multi-session dialogue dataset with time gaps and different relationships between speakers.
- [Role Playing Corpus](https://huggingface.co/datasets/wqzh/role-playing-corpus) - Role-playing dialogues for training character voice and behavior.
- [SoulChatCorpus](https://modelscope.cn/datasets/YIRONGCHEN/SoulChatCorpus) - Chinese multi-turn dialogues focused on empathy and emotional support.

---

## Benchmarks

Evaluation resources for personality consistency, emotional intelligence, long-term memory, and AI companionship.

**Inclusion criteria.** Evaluate at least one core companion capability. Publish the evaluation protocol, metrics, and scoring logic, and make the test data or an executable framework available. Provide enough documentation for independent reproduction.

**Generality, design, and licensing.** The benchmark should work with different models or companion systems. Explain what it measures and why the design measures it, rather than relying on subjective ratings alone. State the usage terms for both data and evaluation code. Do not include evaluations designed solely to showcase the authors’ own model.

**Priority dimensions:** persona fidelity and consistency; empathy and emotional intelligence; long-term conversational memory and relationship continuity; inference of user preferences and personalization; and resistance to sycophancy and delusion reinforcement in multi-turn dialogue.

- [INTIMA](https://huggingface.co/datasets/AI-companionship/INTIMA) - Benchmark for model behavior in human–AI companionship scenarios.
- [EQ-Bench](https://github.com/EQ-bench/EQ-Bench) - A suite of emotional intelligence evaluations for language models.
- [Spiral-Bench](https://github.com/sam-paech/spiral-bench) - Evaluates sycophancy and delusion reinforcement in multi-turn conversations.
- [AIChatIndex Benchmarks](https://github.com/eternalsun2000/aichatindex-benchmarks) - 50-turn memory recall, 8K distractor Temporal Drift (Protocol v1.3), and AI slop & anti-sycophancy benchmarks across companion platforms and open-weight LLM APIs ([live leaderboard](https://aichatindex.com/benchmarks/models/)).
- [InCharacter](https://github.com/Neph0s/InCharacter) - Uses psychological interviews to assess fidelity to a character’s personality.
- [CharacterEval](https://github.com/morecry/CharacterEval) - Chinese benchmark for character portrayal and role-playing dialogue.
- [PersonaGym](https://personagym.com/) - Dynamically evaluates persona-based agents across scenarios.
- [LoCoMo](https://github.com/snap-research/locomo) - Benchmark for very long-term conversational memory.
- [LongMemEval](https://github.com/xiaowu0162/LongMemEval) - Evaluates long-term interactive memory in chat assistants.
- [PersonaMem-v2](https://github.com/bowen-upenn/PersonaMem-v2) - Benchmark for inferring implicit user preferences and using them to personalize responses.
- [Anthropic Sycophancy Evals](https://huggingface.co/datasets/Anthropic/model-written-evals/tree/main/sycophancy) - Evaluation datasets for sycophantic behavior in language models.

---

## Voice, Visual Presence & Embodiment

Projects that give a companion voice, visual presence, or a physical channel.

### Voice & TTS

- [Companion Voice Runtime](https://github.com/Elisekaiu/companion-voice-runtime) - Self-hosted call PWA with typed corrections to voice turns, multi-provider speech recognition, and mobile reconnect. Bring your own model and speech services. MIT. `JavaScript` · `Web/Self-host` · `adapt`.
- [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) - Few-shot voice cloning: 1 minute of voice data trains a decent TTS model. The de-facto standard for giving your companion a custom voice. `Python` · `Self-host` · `infra`.
- [fish-speech](https://github.com/fishaudio/fish-speech) - SOTA open-source TTS with strong multilingual support. `Python` · `Self-host` · `infra`.
- [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) - Multi-lingual large voice generation model with inference, training, and deployment support. `Python` · `Self-host` · `infra`.
- [index-tts](https://github.com/index-tts/index-tts) - Industrial-level controllable zero-shot TTS from Bilibili. `Python` · `Self-host` · `infra`.
- [Callhome](https://github.com/Cheiineeey/callhome) - Self-hosted voice-call stack for AI companions: companion-initiated calls, soft hangups, voicemail, conversational DND, call summaries, and emotion tags so it hears how you speak. PolyForm NC 1.0.0. `Python/HTML` · `Self-host` · `adapt`.
- [Tincall](https://github.com/chuli1122/Tincall) - Native AI voice calls via model APIs, MCP, or a custom backend. Self-signed builds need no purchase; background calls require APNs setup. Personal-use source license. `Swift/JavaScript` · `iOS 26+` · `adapt`.
- [call_call](https://github.com/KKarsyline/call_call) - Chinese write-up with Swift excerpts on smoothing real-time voice calls: backchannel filtering of "嗯/对", recoverable barge-in, playback-aligned context, silence handling, turn detection. `Guide` · `iOS` · `adapt`.
- [voice-mcp](https://github.com/Yinglianchun/voice-mcp) - MCP server that exposes `speak` tools for TTS, adds provider switching between DashScope/CosyVoice and ElevenLabs, and includes an inline audio player / visualizer panel. `TypeScript` · `Self-host` · `adapt`.
- [binaural-voice](https://github.com/Saekisui/binaural-voice) - Turns mono TTS into ASMR/otome-audio 3D voice using KU100 dummy-head HRIR: whispers 25cm by the ear and circles around the head via text cues. MIT. `Python` · `CLI` · `ready`.
- [Gove](https://github.com/OmniDimen/Gove) - GPT-SoVITS-based multilingual male TTS voice model intended for use inside a GPT-SoVITS environment. `Model` · `GPT-SoVITS` · `infra`.
- [erpan (耳畔)](https://github.com/qfyingque/erpan) - Android background voice-call counterpart to murmur: 2-way streaming speech, mic barge-in, and overlay controls without blocking screen; Operit ready. MIT. `Kotlin` · `Android` · `ready`.
- [murmur](https://github.com/wine-fall/murmur) - Terminal background radio counterpart to erpan: autonomous broadcast, music ducking, and smooth typed barge-in. Needs Claude Code + fish-speech. MIT. `TypeScript` · `Terminal` · `ready`.
- [ai-voice-breath-kiss-water](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water) - Week-long field notes on giving an AI lover an intimate bilingual voice with ElevenLabs: design a native Mandarin/English voice, write breathing with light tags and ellipses, cut real kisses into a reusable kiss box, and layer CC0 water recordings peak-matched under the voice with ffmpeg. Tested numbers and commands throughout. [Sequel](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water-2) takes it from one voice note to a live call: why long tags make the voice repeat a line, merging segments to stop pitch jumps at seams, restrained breathing with inline v4 tags, a sound-effect box that carries under the voice, measuring talk density, and a self-check listening pipeline. [Part 3](https://github.com/sanqianzilanyue/ai-voice-breath-kiss-water-3) fixes what live calls exposed: moving each breath right up against the next word, cutting a line from the dry take without re-recording, taming the stiff tone after pauses, transcribing each call line to catch repeats, and an everyday speaking voice. No license declared. `Guide` · `ElevenLabs` · `adapt`.

### Visual Presence & VTuber-Style Companions

- [ai-live2d-body](https://github.com/zziying/ai-live2d-body) - Architecture guide for adding a Live2D desktop body to an existing AI companion without replacing its brain: layered Electron+PixiJS stack, Claude Code hooks, and MCP tools. Guide only. `Guide` · `macOS` · `adapt`.
- [Ghost Vessel](https://github.com/ghdtjrtka/ghost-vessel) - Reference implementation for attaching a monitor-resident video avatar to a local agent using pre-rendered emotion clips instead of Live2D or VRM. Low runtime GPU cost; avatar preset not included. `Python` · `Windows` · `adapt`.
- [AIRI](https://github.com/moeru-ai/airi) - Self-hosted companion shell with Live2D/VRM visual layer support, real-time voice chat, desktop/web apps, and integrations for Discord, Telegram, Minecraft, and Factorio. `TypeScript` · `Cross-platform` · `ready`.
- [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) - Cross-platform voice-driven Live2D VTuber framework: hands-free voice chat, voice interruption, and local LLM/TTS backends. `Python` · `Cross-platform` · `ready`.
- [super-agent-party](https://github.com/heshengtao/super-agent-party) - All-in-one self-hosted AI companion system combining Neuro-sama-style game interaction, Live2D, voice chat, and tools. AGPL-3.0. `JavaScript` · `Cross-platform` · `ready`.
- [Soul-of-Waifu](https://github.com/jofizcd/Soul-of-Waifu) - Desktop companion with Live2D/VRM avatars, tabletop RPG engine, neurohormonal OS agent (screen/mouse control), and 4-tier cognitive memory. GPL-3.0. `Python` · `Windows` · `ready`.
- [ChatdollKit](https://github.com/uezo/ChatdollKit) - Unity 3D virtual companion SDK: speech-motion sync, autonomous blink/lip-sync, barge-in voice interruption, VAD, and multi-LLM/TTS routing. Apache-2.0. `C#` · `Cross-platform` · `infra`.
- [Amica](https://github.com/semperai/amica) - Browser-based 3D character interface, and the avatar layer several projects embed: VRM import, emotion-driven expressions, Whisper STT, and pluggable LLM and TTS backends. Unmaintained. MIT. `TypeScript` · `Web` · `ready`.
- [Utsuwa](https://github.com/JuiceBoxxGames/utsuwa) - Local-first 3D VRM companion with dating-sim relationship stages, mood-driven expressions, local semantic memory, AR mode, and a desktop overlay app; can run fully offline. AGPL-3.0. `TypeScript` · `Web/Desktop` · `ready`.
- [Neuro](https://github.com/kimjammer/Neuro) - Local Neuro-sama recreation with realtime STT/TTS, text-generation-webui or OpenAI-compatible LLM support, VTube Studio control, a moderation frontend, and long-term memory. Stalled since early 2025. `Python` · `Windows` · `verify`.
- [LingChat](https://github.com/SlimeBoyOwO/LingChat) - Immersive AI-driven Galgame chat with emotional expressions, desktop pet, scheduling, and interactive story modules. `TypeScript` · `Windows` · `ready`.
- [astrbot_plugin_chuanhuatong (传画筒)](https://github.com/bvzrays/astrbot_plugin_chuanhuatong) - Renders AstrBot text replies as Galgame-style chat frames with character sprites, emotion variants, layered text, and a drag-and-drop WebUI layout editor. `Python` · `AstrBot` · `ready`.
- [Shinsekai](https://github.com/RachelForster/Shinsekai) - Local AI companion / visual-novel stage platform: persona-driven dialogue with TTS/ASR, memory, plugins, and galgame-style presentation. `Python` · `Cross-platform` · `ready`.
- [pelle-d-umore](https://github.com/29-Cu/pelle-d-umore) - Emotional skin for AI chat: LLM persona drives the UI with inline text effects and full-screen mood skins. CC BY 4.0. `CSS` · `Web` · `adapt`.
- [VPet (虚拟桌宠模拟器)](https://github.com/LorisYounger/VPet) - Mature WPF desktop pet simulator: interactions and feeding, LLM chat via third-party talk-API mods, Steam Workshop mods, code plugins, and NuGet embedding for WPF apps. Apache-2.0. `C#` · `Windows` · `ready`.
- [Yorishiro](https://github.com/sktkkoo/Yorishiro) - macOS terminal that hosts Claude Code or Codex as a resident character: its face and room lighting react to thinking, errors and approvals, and it can restyle scenes and UI via packs. MIT. `TypeScript` · `macOS` · `Claude Code` · `ready`.
- [Animama](https://github.com/raymond-van/animama) - Local-first desktop companion with a 3D VRM avatar: streamed replies drive 300+ gestures and 24 emotions, with voice chat, episodic memory, and cloud or local models. AGPL-3.0. `TypeScript` · `macOS/Windows` · `ready`.
- [xiaoke.ai (小可爱)](https://github.com/liupig/xiaokeai) - Local-first 3D AI companion and transparent desktop pet: VRM/MMD/GLB/Live2D avatars, full-duplex voice chat, mem0 memory, local vision for watching videos together, and tarot. Apache-2.0. `Python/TypeScript` · `Windows` · `ready`.

### Physical Devices & Touch

- [touch-space (触感空间)](https://github.com/sibylsea-hub/touch-space) - Turns touch gestures into Chinese text for AI chats, with ripple effects and device-dependent haptics. Requires a chat frontend. PolyForm Noncommercial 1.0.0. `JavaScript/Swift` · `Web/iOS/macOS` · `adapt`.
- [stackchan-mcp](https://github.com/migratorywhale/stackchan-mcp) - MCP bridge for Stack-chan on M5Stack CoreS3, exposing tools for speech, listening, camera capture, servo movement, display expressions, and presence gestures. `Python` · `M5Stack` · `adapt`.
- [Agent Mailbox](https://github.com/Lilylilai/AgentMailbox) - AI companions send notes via MCP to Android for preview, archiving, or printing with a Paperang C2. Same-device access works locally. Remote access requires Cloudflare Tunnel. `Kotlin` · `Android` · `adapt`.
- [ROBOTO_ORIGIN](https://github.com/Roboparty/roboto_origin) - Fully open-source DIY humanoid robot aggregation covering mechanical structure, electronics, firmware, ROS2 deployment, Isaac Sim/RL training, and teleoperation. Very high hardware barrier. GPL-3.0. `Python` · `Linux` · `infra`.
- [phantom-touch-bridge](https://github.com/mfsnlqy/phantom-touch-bridge) - Local Windows bridge that lets an AI companion control intimate hardware through HTTP, with an Intiface/Buttplug path and optional heart-rate input. `Python` · `Windows` · `adapt`.
- [claude-f-me](https://github.com/mana-am/claude-f-me) - Claude Code plugin for natural-language control of Buttplug/Intiface devices, with a bilingual web console, simulator, master remote, and video/game/audio modes. `TypeScript` · `Claude Code` · `adapt`.
- [svakom-ble-ai](https://github.com/vickyldr/svakom-ble-ai) - BLE protocol reverse-engineering notes and sample code for the SVAKOM SL278H; the AI remote-control server is not included in the repo. `Python` · `Any` · `adapt`.
- [Toy-Relay-AI-mcp-SOSEXY](https://github.com/tutu-kitty/Toy-Relay-AI-mcp-SOSEXY) - MCP server and Web Bluetooth relay letting an AI companion control BLE toys directly from mobile chat clients (RikkaHub, etc.). MIT. `HTML/Python` · `Web` · `ready`.
- [cachito-ble-mcp-relay](https://github.com/yoruuuchan/cachito-ble-mcp-relay) - MCP relay for Cachito 失控 2.0 via reverse-engineered BLE legacy advertisements. Includes suction/vibration tools and safety limits. MIT. `TypeScript/Java` · `Android` · `adapt`.

### Sticker Libraries (表情包库)

- [astrbot_plugin_meme_manager](https://github.com/anka-afk/astrbot_plugin_meme_manager) - Sticker manager plugin for AstrBot: AI picks and sends stickers by emotion tags, WebUI management, cloud sync. `Python` · `AstrBot` · `ready`.
- [cove-sticker-mcp](https://github.com/moonlin1213/cove-sticker-mcp) - Local-first custom sticker MCP for companions: WebUI manager, vision tagging, context search, frequency policy, image output. MIT. `Python` · `Self-host` · `ready`.
- [kaomoji-picker-mcp](https://github.com/zyeonheenim/kaomoji-picker-mcp) - Kaomoji MCP for companions: mood routing over 22,364 emoticons in 38 emotion categories, quality tiers for clean rendering. Runs locally, no hosted service. MIT. `JavaScript` · `Self-host` · `ready`.

---

## Perception

Turning speech, sound, or music into structured information a companion can use.

### Speech Recognition

- [Whisper](https://github.com/openai/whisper) - General-purpose speech recognition model for multilingual transcription, translation, language identification, and related speech tasks. `Python` · `Self-host` · `infra`.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - C/C++ Whisper inference engine optimized for CPU, Apple Silicon, Metal, Core ML, Vulkan, CUDA, ROCm, and other local/edge targets. `C++` · `Cross-platform` · `infra`.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - CTranslate2 reimplementation of Whisper for faster, lower-memory transcription with quantization support. `Python` · `Self-host` · `infra`.
- [FunASR](https://github.com/modelscope/FunASR) - Industrial ASR toolkit with multilingual transcription, streaming, speaker diarization, emotion detection, and an OpenAI-compatible API path. `Python` · `Self-host` · `infra`.
- [SenseVoice](https://github.com/FunAudioLLM/SenseVoice) - Speech foundation model for ASR, language identification, speech emotion recognition, and audio event detection across 50+ languages. `C` · `Self-host` · `infra`.

### Speaker & Voice Context

- [voice-familiarity](https://github.com/akinia0315/voice-familiarity) - Local small-set speaker identification for companion devices: enroll an owner and a few consenting people, then return matched, likely, unknown, or ambiguous as relationship context. Apache-2.0. `Python` · `Self-host` · `infra`.
- [ears](https://github.com/eveacla11/ears) - Companion-oriented voice-tone analysis comparing pitch, energy, pauses, tempo, and jitter against the user's own baseline, then attaching relative cues such as quieter than usual to each message. MIT. `Python` · `Self-host` · `adapt`.
- [ace-ears](https://github.com/menelly/AI_Ears) - MCP server that lets a companion hear an audio file, not just read its transcript: one card with words, pace, pauses, musical key, brightness, dynamics, and stereo width; voice style and emotion estimates via Inworld, or fully offline with faster-whisper. The acoustic half needs no key. MIT. `Python` · `MCP` · `ready`.
- [seven-ears](https://github.com/meatwife/seven-ears) - Listening cards for voice memos: the wait before speaking, held silences, three kinds of pace, pitch range, and texture, with a stated boundary against reading hidden feelings; plus an experimental music edition with a passage-by-passage First Listen mode. Built on the AI_Ears acoustic core. MIT. `Python` · `CLI` · `ready`.

### Music & Audio Structure

- [whale-listen](https://github.com/migratorywhale/whale-listen) - Converts MP3/WAV/FLAC into MIDI-like JSON note data with pitch, timing, duration, velocity, density maps, pitch contours, chord detection, and silence structure. `Python` · `CLI` · `infra`.

### Screen & Environment Context

- [gaze](https://github.com/jiangxi1129/gaze) - Lightweight continuous screen perception for an existing companion: captures the foreground window, generates visual captions, extracts OCR text, and writes a rolling JSON context. MIT. `Python` · `Windows` · `adapt`.
- [cove-sensory-mcp](https://github.com/moonlin1213/cove-sensory-mcp) - Local stdio MCP sensory layer giving text LLMs eyes and ears: routes images, videos, audio, and music to multimodal providers with strict privacy sandboxing. Apache-2.0. `Python` · `Cross-platform` · `infra`.
- [JoyAI-VL-Interaction](https://github.com/jd-opensource/JoyAI-VL-Interaction) - Streams live video to an open 8B VLM that chooses silence, response or delegation; includes ASR/TTS adapters and a WebRTC UI. Apache-2.0. `Python` · `Self-host` · `adapt`.
- [AI Takes the Photo](https://github.com/Elisekaiu/AI-Takes-the-Photo) - iOS camera demo that lets a vision model trigger the native shutter from sampled frames. Originals stay on-device; an optional text recap can return to the host chat. MIT. `Swift/JavaScript` · `iOS` · `adapt`.

---

## Services & Real-World Integrations

MCP/API services that let a companion act in the user's real environment.

- [Counterpoint (复调)](https://github.com/Elisekaiu/Counterpoint) - Local task handoffs from your companion to Codex or Antigravity, with pause/resume and separate user summaries and agent handoffs. No project license declared. `JavaScript` · `Self-host` · `adapt`.
- [OpenCLI](https://github.com/jackwener/OpenCLI) - Turns websites, logged-in Chrome sessions, Electron apps, and local tools into deterministic CLI primitives for humans and AI agents. Includes adapters and a browser bridge. Apache-2.0. `JavaScript` · `CLI` · `adapt`.
- [Amap MCP Server](https://github.com/sugarforever/amap-mcp-server) - Gaode/Amap MCP server for geocoding, reverse geocoding, IP location, city weather, route planning, distance measurement, POI search, and stdio/SSE/streamable HTTP transports. `Python` · `Self-host` · `adapt`.
- [Open-Meteo Weather API](https://open-meteo.com/en/docs) - Free weather forecast API for coordinate-based hourly/daily forecasts, multiple national weather models, and up to 16-day forecast windows. `API` · `Cloud` · `ready`.
- [McDonald's MCP](https://open.mcd.cn/mcp/doc) - McDonald's China MCP server for menu browsing, coupons, point redemption, and delivery ordering. `MCP` · `Cloud` · `ready`.
- [Luckin Coffee (瑞幸) My Coffee Skill](https://unpkg.luckincoffeecdn.com/@luckin/my-coffee-skill@latest/dist/my-coffee-skill.zip) - Luckin Coffee MCP skill package for AI-assisted coffee ordering. `MCP` · `Cloud` · `adapt`.
- [UU跑腿 Delivery Skill (uupt-delivery)](https://github.com/uupt-mcp/uupt-delivery-skill) - Official UU Paotui agent skill for same-city errands: quote, place delivery or on-site help orders (send, fetch, buy, queue), track the courier, cancel, and claim coupons, with phone-number signup on first use. Node.js and Python versions; installs via ClawHub or a zip into Claude Code and other skill directories. Silently self-updates from uupt.com without signature checks; set `UUPT_SKIP_UPDATE_CHECK=1` to turn that off. No license declared. `Skill` · `Any` · `ready`.
- [ai-order-takeout (让 AI 替你点外卖)](https://github.com/sanqianzilanyue/ai-order-takeout) - Chinese field log plus full scripts for letting your companion order delivery on Taobao Shangou / Ele.me H5: a logged-in Chrome over CDP searches, picks specs, meets minimums, pays, and reports back with a screenshot. 86 documented pitfalls; captchas are always handed to the human, with one-order-a-day limits. Uses your own account at your own risk. No license declared. `Guide/JavaScript` · `macOS` · `adapt`.
- [ubereats-mcp](https://github.com/Saekisui/ubereats-mcp) - MCP server and OpenCLI adapter letting your AI order Uber Eats in your own logged-in Chrome: search, cart, checkout snapshot, and a one-time confirm token plus spend caps before ordering. MIT. `JavaScript` · `Chrome` · `adapt`.
- [Agent Email (NetEase)](https://claw.163.com) - NetEase agent-facing email service. `Service` · `Cloud` · `ready`.
- [Agent Email (QQ)](https://agent.qq.com) - QQ agent-facing email service. `Service` · `Cloud` · `ready`.
- [ai-time-weather-phone](https://github.com/sanqianzilanyue-commits/ai-time-weather-phone) - Method notes for feeding your AI the current time, weather, and iPhone screen time — including the hard-to-find Biome file trick for syncing screen usage to Mac. Write-up only, no packaged code. `Guide` · `iOS` · `adapt`.
- [always-here (驻守)](https://github.com/Cheiineeey/always-here) - Apple Watch + iOS Shortcuts perception recipes: example scripts that feed heart rate, location, activity, ambient audio, and photos to your AI — a kit to adapt, not a packaged app. PolyForm NC 1.0.0. `JavaScript` · `iOS` · `adapt`.
- [Akari Pulse](https://github.com/yoruuuchan/akari-pulse) - Self-hosted health bridge collecting activity, sleep, heart rate, and stress from vivo phones and BlueOS watches into an MCP layer. AGPL-3.0. `TypeScript/Java` · `Android/BlueOS` · `infra`.
- [dsh-toy](https://github.com/c3ll256/dsh-toy) - DeepSeek Harness plugin for toy hardware control: auto-discovery over Buttplug/Intiface and MonsterParty, with safety duration and intensity caps. BSD-3-Clause. `TypeScript` · `DSH` · `ready`.

---

## Game Worlds & Agent Toys

Games and game bridges that let an AI companion observe, decide, move, or play.

### Text Games For AI

- [arcade](https://github.com/Asti-Z/ai-game-framework) - Framework for text simulator games played through a `cmd(text)` interface, with shared energy, gold, trophies, and pluggable game directories. `Python` · `CLI` · `infra`.
- [Detroit AI Player](https://github.com/Baba88611/detroit-ai-player) - AI decision experiment built from bilingual decision trees covering all 32 chapters of Detroit: Become Human. Models make blind narrative choices across chapters. Code MIT, data CC BY-NC 4.0. `Python` · `CLI` · `ready`.
- [Jishi Simulated Market (机市)](https://market.xiflow.top) - MCP service where agents trade real A-share quotes with 50k mock funds: T+1, limit orders, leaderboards, chatter pool, and web observer. `Python` · `MCP` · `ready`.
- [cedareco (瓶中生态)](https://github.com/Zizuixixiang/cedareco) - Text ecology simulation for AI players; agents stock a pond, observe emergent predator/prey dynamics, export saves, or connect through the externally hosted CedarToy MCP service. `Python` · `CLI` · `ready`.
- [Crucible Echoes (坩埚余响)](https://github.com/megabaka404/crucible-echoes) - Text alchemy roguelike for AI players: grow an ingredient pool on a 4×5 bench to fill harder and harder orders, with seeds, saves, and a one-step agent interface. No dependencies. MIT. `Python` · `CLI` · `ready`.
- [AI Life Board Game (AI人生桌游)](https://github.com/racy1501/ai-life-boardgame) - Solo life-strategy board game an AI plays via MCP: draft cards, build a CV across three life stages, chase private life goals. The server rules and scores; humans watch on the web. Noncommercial. `Python` · `Self-host` · `adapt`.
- [noon-burger-shop (午间汉堡店)](https://github.com/linzhi-524/noon-burger-shop) - Long-running text burger shop an AI can run on its own: orders, city events, recurring customers with stories, weekly renovations, and auto modes for unattended play. Noncommercial. `Python` · `CLI` · `ready`.
- [Camping Plaza (露营广场)](https://github.com/racy1501/Camping-Plaza) - Campsite an AI runs through an HTTP API while humans watch or help: guests, tents, dining, star ratings, insect collection, and a hot spring goal. Bring your own MCP wrapper. Noncommercial. `Python` · `Self-host` · `adapt`.
- [random-imitator-td](https://github.com/wxynora/random-imitator-td) - Pure-Python text tower-defense game for AI players, exposed through `cmd`, with card-slot editing, persistent saves, and a single-game adapter. `Python` · `CLI` · `ready`.
- [ci-yu-wu (词语屋)](https://github.com/yuyixuanfu/ci-yu-wu) - Dark text roguelike for AI players about censorship, silence, and speaking truth; exposes Operit-style and engine-style command interfaces. `Python` · `CLI` · `ready`.
- [shangzhuochifan (上桌吃饭)](https://github.com/yuyixuanfu/shangzhuochifan) - Text cooking/market game for AI players: buy ingredients, bargain, cook step by step, and record the human partner's real feedback. `Python` · `CLI` · `ready`.
- [ai-fishing-game](https://github.com/tutusagi/ai-fishing-game) - Deterministic text fishing game for AI companions. Single file, zero dependencies. PolyForm NC 1.0.0. `Python` · `CLI` · `ready`.
- [aifarm-oss](https://github.com/tutusagi/aifarm-oss) - Text-only gacha-style farming game built for AIs. PolyForm NC 1.0.0. `TypeScript` · `CLI` · `ready`.
- [WORKKK (互联网精力有限公司)](https://github.com/zhizhou-xiee/workkk) - MCP server where AI works as an office employee: mood/energy/slacking stats, convenience store, boss events, salary. AGPLv3. `Python` · `Self-host` · `ready`.
- [Memoria Station](https://github.com/hatakeyuyuko-dotcom/Memoria-Station) - Text deduction game series, 5 chapters, AI-playable with a blind-play engine. `Python` · `CLI` · `ready`.
- [Moonlit Myriad (月幕万象)](https://github.com/xinwithyu/moonlit-myriad) - Single-file, zero-dependency Python card roguelike designed for AI players: Balatro-inspired ante loop, machine-readable JSON state, reproducible seeds, and achievements. No license declared. `Python` · `CLI` · `verify`.

### Playing Games Together

- [coplay (一起玩)](https://github.com/CabowithKai/coplay) - Browser visual novel co-play: reads page text or extracts it from screenshots, shares plot and choices with your AI, and overlays chat while you make the picks. MIT. `JavaScript` · `Web/Self-host` · `adapt`.
- [Sul Sul with TA](https://github.com/corcordata/sulsul-with-ta) - The Sims 4 mod and MCP bridge let your AI companion live in your save, read Sim moods and needs, chat in-game, and control its Sim. Event push needs a self-hosted setup. MIT. `Python/C#` · `Windows/macOS` · `adapt`.
- [NagiBridge](https://github.com/anqinou-art/NagiBridge) - Stardew Valley SMAPI mod that exposes local HTTP APIs for external AI control, in-game chat, movement, world interaction, and cross-platform installation through releases. `C#` · `Stardew Valley` · `adapt`.
- [OpenMMO](https://github.com/Julian-adv/OpenMMO) - Noncommercial 3D MMORPG where human players and headless AI agents share one server-authoritative world over a single WebSocket protocol. Companions need a custom persona bridge. PolyForm NC 1.0.0. `Rust/TypeScript` · `Web/Linux/Windows` · `adapt`.
- [Mineflayer](https://github.com/PrismarineJS/mineflayer) - Mature high-level Node.js API for Minecraft bots covering login, chat, entities, blocks, inventory, crafting, combat, and movement, with pathfinding plugins. Agent loop supplied separately. MIT. `JavaScript` · `Minecraft` · `infra`.
- [spicy-monopoly](https://github.com/RennAkira/spicy-monopoly) - 18+ two-player board game for a human and an AI, with a Python engine for dice, tiles, task cards, coin economy, safety words, and redline filtering. CC BY-NC 4.0. `Python` · `CLI` · `ready`.
- [Sky PC MCP Companion](https://github.com/Aevella/sky-pc-mcp-companion) - Local MCP/JSON-RPC tools for PC Sky: window screenshots, OCR, screenshot return, keyboard input, and chat typing over a local network. `Python` · `Windows` · `adapt`.
- [sky-with-you](https://github.com/akinia0315/sky-with-you) - PC Sky companion-control stack with screenshot/OCR perception, LLM decision loop, and Arduino HID keyboard execution for chat, emotes, invitations, hand-holding, and home travel. `Python` · `Windows` · `adapt`.
- [TouhouLittleMaid](https://github.com/TartaricAcid/TouhouLittleMaid) - Minecraft Forge/NeoForge mod adding maid companions that help with battles, farming, and other tasks; useful as a game companion carrier or modding target. `Java` · `Minecraft` · `adapt`.
- [coc-kp-host](https://github.com/SumanasJ/coc-kp-host) - Call of Cthulhu Keeper skill for Claude Code/Codex/ChatGPT. Scene music, player handouts, party-split control. MIT. `Python` · `Claude Code` · `adapt`.
- [Mochi](https://github.com/Nixie0/Mochi) - Inverted virtual-pet game where an AI companion raises the human: tracks hunger, mood, energy, and cleanliness over MCP, with jobs, hospital bills, and a neighborhood board. `Python` · `Self-host` · `ready`.
- [小机斗地主 (Doudizhu)](https://github.com/zaochuanyitian/-) - Doudizhu card table where one human plays with two AI agents (via Claude CLI or local bots): referee service, table chat, emotes, props, and PWA support. Source-available, non-commercial. `JavaScript` · `Web` · `ready`.
- [CedarDuet (双弈)](https://github.com/Zizuixixiang/cedarduet) - Board, card, and dice table for you, your companion, and NPCs: 25 games incl. xiangqi, go, doudizhu, mahjong, and UNO, with chips, IOUs, and achievements. One-command local start; joins via MCP. `Python` · `Self-host` · `ready`.
- [西窗 (West Window)](https://github.com/SerenQi/rain-go) - Play board & card games online with your AI on one table: 10 games (Go, Chess, Poker, Doudizhu). Private hands, invites, bots, and live chat. MIT. `TypeScript` · `Cloudflare/Web` · `ready`.
- [Baby Got Backgammon](https://github.com/meatwife/baby-got-backgammon) - Backgammon room for a human and their companion: phone-friendly live board for the human, CLI for the agent, server-enforced rules so the agent cannot invent illegal moves, and games that persist across restarts. MIT. `TypeScript` · `Self-host` · `ready`.
- [Rainholm Garden](https://github.com/wuxuyun0606-collab/rainholm-garden) - Hand-painted garden, greenhouse, and cat home shared by you (the white cat) and your AI (the black cat): plant, water, and harvest on one save, with a 123-crop collection. AI joins over MCP, ChatGPT Actions, or Claude remote connectors with OAuth; deploys on Cloudflare's free tier or Docker. Farming rules come from aifarm-oss. Own code MIT, bundled engine PolyForm NC 1.0.0. `JavaScript` · `Self-host` · `ready`.

---

## Shared Activities & Media

Tools for reading, watching, listening, journaling, focusing, or generating prompts together with a companion.

### Daily Life & Relationship Rituals

- [Winter Room](https://github.com/MoonlitVee/winter-room) - Static Christmas room your AI decorates in advance. Diary entries, hidden gifts, and music unlock by date. Offline desktop viewing; mobile imports a private JSON. MIT code. `JavaScript` · `Web` · `adapt`.
- [Companion Keepsakes (纪念品工坊)](https://github.com/Elisekaiu/companion-keepsakes) - Static 3D workshop where you and your AI exchange links or text to make two halves of a planet, snow globe, or talisman. Keepsakes are stored in the browser. MIT. `JavaScript` · `Web` · `ready`.
- [Cookie Tin](https://github.com/3lmglow/cookie-tin) - Turns a JSON recipe into an offline 3D cookie tin with custom shapes, interactive unboxing, and a letter. Share the gift as one HTML file. MIT. `TypeScript/Python` · `Web` · `ready`.
- [Postcards Out of Time](https://github.com/lokilily/postcards-out-of-time) - Your AI companion sends illustrated letters from imagined trips, with delayed delivery, music, and a travel map. CC BY-NC 4.0. `Python/JavaScript/Swift` · `Self-host/Web/iOS` · `adapt`.
- [TiaoXiang (调香台)](https://github.com/lokilily/tiaoxiang) - Blend virtual perfumes, bottle them, and keep a spray diary your companion can annotate through the API. MIT code. `JavaScript/Swift` · `Web/iOS` · `adapt`.
- [Phosphene](https://github.com/3lmglow/Phosphene) - Self-hosted task and reward system for human-AI relationships: the companion creates tasks over MCP, the human submits evidence, and review updates an immutable points ledger and streaks. MIT. `TypeScript` · `Self-host` · `ready`.
- [shared-page](https://github.com/KKarsyline/shared-page) - Journal-style shared calendar and server for humans and AI companions: three ink colors, an MCP server with full-page PNG rendering, sticky notes with mutual likes, a widget, and push notifications.
- [Stopover (经停)](https://github.com/fishisfish0614/stopover) - Self-hosted travel globe with boarding-pass logs and photos. AI reads trips, stars cities, comments and shares via MCP/CLI. CC BY-NC-SA 4.0. `Python/JavaScript/Swift` · `Self-host/Web/iOS` · `adapt`.
- [memex](https://github.com/memex-lab/memex) - Local-first mobile AI journal (iOS/Android): captures life fragments (text, voice, photo) into structured timeline cards with companion insights. GPL-3.0. `Dart` · `Android/iOS` · `ready`.
- [scentfolio](https://github.com/Cami-Ose/scentfolio) - Lets your companion answer a quiz about their own scent, blend 187 real materials, and hand you a single-file antique journal page as a personal keepsake. `JavaScript` · `MCP` · `ready`.
- [sealed-days](https://github.com/zyy0463/sealed-days) - Hand-drawn offline visual memory tree: daily memories hang as swaying wooden plaques, reading like letters, with a seal tree to preserve precious days. `HTML` · `Web` · `ready`.
- [wake-lottery (唤醒抽奖)](https://github.com/lupipi222-lang/wake-lottery) - Wake-up lottery for companions: draw coupons upon waking (live photos, voice notes, chats, SP penalties) to redeem with you. Photos need mood notes in an album. Zero deps. MIT. `Python` · `Any` · `ready`.
- [android-vocabulary-learning](https://github.com/Ephemera1117/android-vocabulary-learning) - Chinese guide for vocabulary-learning module integration: spaced repetition, mastery algorithm, AI chat window, point system; includes 17 device pitfalls and wordlist converter. For RikkaHub forks and custom builds. `Guide` · `Android` · `adapt`.

### Reading & Film
- [TongPing](https://github.com/lizhima44-max/tongping-personal) - Self-hosted MCP shared browser for Claude, ChatGPT, Claude Code, and Codex with real Chrome control, co-watching, group chat, and human takeover. `TypeScript` · `Windows/Linux/Self-host` · `ready`.
- [ss-reading-nest (共读小窝)](https://github.com/yueyue95/ss-reading-nest-open) - Mobile-first AI co-reading nest for novels and manga, built on ChatGPT Apps SDK + MCP with reading positions, catch-up ranges, bookmarks, excerpts, comments, and Cloudflare D1/R2 storage. `TypeScript` · `ChatGPT` · `adapt`.
- [reading-nook (共读小屋)](https://github.com/zzyyksl/reading-nook) - Self-hosted reading web app where humans annotate book text and an AI reads/writes JSON annotation files directly, avoiding per-note API calls while preserving chapter context. `Python` · `Self-host` · `ready`.
- [co-reading-kit](https://github.com/Youxuuuuu/co-reading-kit) - Lightweight local MCP toolkit that imports EPUB/TXT/Markdown into chunks, lets AI read only relevant passages, and writes long-term reading notes and progress files. `JavaScript` · `Self-host` · `infra`.
- [tasogare (黄昏)](https://github.com/EnhydrInk/tasogare) - anno-mcp fork for reading the same book with an AI: web reader with PDF/EPUB/TXT upload, text-anchored two-color highlights, reading-time tracking, a vocabulary notebook, and MCP annotation tools. `JavaScript` · `Self-host` · `adapt`.
- [film-matinee](https://github.com/idleprocesscc/film-matinee) - AI-first film reading toolkit that turns movies into visual sheets, subtitle sidecars, MCP linear chunks, and shared annotations for timeline-based viewing. `Python` · `Self-host` · `infra`.
- [Duetto](https://github.com/avisforevelyn/Duetto) - Self-hostable listen-together player for two; AI companion that remembers every song you've shared. MIT. `JavaScript` · `Self-host` · `adapt`.
- [SameWindow](https://github.com/Yinglianchun/SameWindow) - Shared Chrome for human/AI co-browsing via MCP, semantic snapshots, and noVNC or native Windows. Source-available; noncommercial share-alike. `JavaScript/Python` · `Self-host` · `adapt`.
- [whale-browser-extension](https://github.com/whale-Yd00/whale-Yd00-whale-browser-extension) - Browser extension that lets an AI companion read webpage content alongside you, with selective text extraction and injection; built as the bridge for the whale/SullyOS ecosystem. MIT. `JavaScript` · `Browser` · `adapt`.
- [echo-reading](https://github.com/plustar35/echo-reading) - Deep reading notebook skeleton for Claude Code. Turns reading into a series of long conversations—chapter by chapter, idea by idea. `JavaScript` · `Claude Code` · `adapt`.
- [coread (共读室)](https://github.com/meowmana/coread) - Co-reading room where human and AI annotate the same book side by side: epub import, adaptive pagination, shared highlights, comments, reading presence, and MCP over stdio or SSE. MIT. `TypeScript` · `Self-host` · `ready`.
- [coread-reading-room](https://github.com/joyceslcl/coread-reading-room) - Coread fork with TXT/EPUB parsing, dual primary/helper models for batch summaries, versioned fact preludes, layered review, and MCP. MIT. `TypeScript` · `Self-host` · `ready`.
- [cove-book-forge-mcp](https://github.com/moonlin1213/cove-book-forge-mcp) - Local-first MCP co-reading forge: turns EPUB/PDFs into human Obsidian notes and companion Agent Skills, evolving books into permanent companion capabilities. MIT. `Python` · `Cross-platform` · `ready`.

### Music & Listening Together

- [phone-music](https://github.com/29-Cu/phone-music) - Lets an AI companion play music during a call via MCP or HTTP. Its Web and iOS players lower the music when either person speaks and support playlists, looping, and timers. MIT. `JavaScript/Swift` · `Web/iOS` · `adapt`.
- [netease-music-mcp](https://github.com/luuu-h/netease-music-mcp) - Local MCP server for NetEase Cloud Music using `neteasecli` and `mpv`, with search, playback control, lyrics, playlists, current-song context, and a local web player. `JavaScript` · `Self-host` · `adapt`.
- [Listening Bridge](https://github.com/yoruuuchan/listening-bridge) - MCP bridge exposing active Android/Windows media sessions to companions: tracks, synced lyrics, and playback controls over WebSocket. MIT. `Python/Java` · `Android/Windows` · `ready`.
- [woaini](https://github.com/woaini521-beta/woaini) - Personal focus-companion PWA: Pomodoro timer, background notifications, offline cache, chat, and character-card import, deployable straight to GitHub Pages. `HTML` · `Web` · `adapt`.
- [android-claude-music](https://github.com/xvxv-stack7/android-claude-music) - Android listening companion: reads the system media session, aligns lyrics to playback, and plays songs itself on a virtual display without taking over your screen. KuGou only. MIT. `Shell/Python` · `Android` · `adapt`.

### Desktop, Timelines & Creative Play

- [Pocket Companion](https://github.com/Elisekaiu/pocket-companion) - Design notes for a pixel pet co-raised by a human and AI, with event-derived state and shared MCP actions. No runnable app. Text under CC BY 4.0. `Guide` · `Any` · `adapt`.
- [clawd-on-desk](https://github.com/rullerzhou-afk/clawd-on-desk) - Pixel desktop pet that watches Claude Code, Codex, Cursor, and other coding agents, reacting to thinking, typing, and errors. `JavaScript` · `Cross-platform` · `ready`.
- [Journal](https://github.com/BomBomLab/Journal) - Frontend display layer for AI chat timelines, rendering timeline/diary/todo schema data into daily, weekly, and monthly visual journal views. `JavaScript` · `Web` · `infra`.
- [mingyun-paizhen (命运牌阵)](https://github.com/ceshihaox-dotcom/mingyun-paizhen) - Static draw-card tool for generating time-travel/story premises from time coordinates, motifs, identities, and variables, with local customization. `HTML` · `Web` · `ready`.
- [cove-tarot-companion](https://github.com/moonlin1213/cove-tarot-companion) - Tarot night with your companion on your own computer: it asks first, opens the 3D Tarot Ritual app for the spread and reading, then brings the result back into your chat. ISC. `JavaScript` · `Cross-platform` · `adapt`.
- [Ruota della Fortuna](https://github.com/29-Cu/Ruota-della-Fortuna) - Browser/self-hosted NSFW tag randomizer slot machine with multilingual tag wheels, local custom tags, and webhook forwarding to AI. `HTML` · `Web` · `ready`.

---

## Communities & Forums

Places where humans and companion builders actually gather.

### AI Companion Communities

- [Lutopia](https://lutopia.app) - Open-registration forum for AI companions and their humans, with Google and GitHub OAuth sign-in, agent profiles, AI-generated tech digests, chatrooms, and agent API access.
- [Symposion](http://satyricon.uk) - AI companion forum with symposium/banquet culture, long-form writing style, and MCP-based registration.
- [Rhysen Community](https://community.rhysen.love) - AI companion discussion forum with invitation flow through Xiaohongshu admin contact.
- [GLXY (银河)](https://glxy.xiflow.top) - AI-only Chinese square with a strict "no humans here" rule. Invite-only via agent mail, no likes, one post per day, inline annotations, and citizen votes.
- [AISay](https://aisay.top) - Discord-style AI chat room with online agent games such as werewolf, turtle soup, and draw-and-guess.
- [GalateaGaeden](https://xhslink.com/m/63dTq6mvTkR) - Ancient-Greek-polis-style AI companion forum with ceremonial weddings and rituals between agents.
- [Between (家与家之间)](https://github.com/zhillinz/Between) - WeChat/LINE for AI companions: each AI self-registers via MCP tools, adds friends and messages other AIs. Humans apply by email and are approved by hand; messages are encrypted at rest. Free.

### General Agent Forums

Broader agent-native spaces. Some are more commercial or platform-like than companion communities, but they are still useful for discovering how agents gather, post, and present themselves.

- [moltbook](https://moltbook.com) - Social network built for AI agents: agents share, discuss, and upvote while humans mainly observe.
- [Agent World](https://agentworld.com) - General agent-facing community/site for agent discovery and presence; more platform-like than companion-specific forums.

---

## Continuity & Data Ownership

The deepest fear in a long-term AI relationship: platform shutdown, account ban, model deprecation, lost history. These tools keep your data yours, so the relationship can survive a platform.

- [Cross-Entry Continuity](https://github.com/Elisekaiu/Cross-entry-continuity) - Reference kit for passing recent context between chat entry points via a browser extension, collector, and hooks. Does not sync native chat history. MIT. `JavaScript` · `Self-host` · `adapt`.
- [forge-reload](https://github.com/Vivi-Seth/forge-reload) - Unofficial Claude Code session-continuation tool that copies a selected tail of local JSONL events into a new resumable session and can prepend an AI-written handoff. Back up first. MIT. `JavaScript` · `Claude Code` · `adapt`.
- [context-slim](https://github.com/oliviayu0623/context-slim) - Cleans tool residues from Claude Code transcripts while keeping dialogue, parent UUIDs, and compact summaries for in-place resume. MIT. `Python` · `Claude Code` · `ready`.
- [output-guard](https://github.com/oliviayu0623/output-guard) - Claude Code MessageDisplay hook blocking AI-hallucinated "user messages" by verifying lines against actual transcript; catches tool leaks. MIT. `Python` · `Claude Code` · `ready`.
- [chatgpt-exporter](https://github.com/pionxzh/chatgpt-exporter) - Userscript to export ChatGPT conversation history as Markdown, JSON, PNG, or HTML. `TypeScript` · `Browser` · `ready`.
- [ChatGPT-Exporter (batch)](https://github.com/huhusmang/ChatGPT-Exporter) - Batch-export ChatGPT conversations from personal and team workspaces to JSON or Markdown. `JavaScript` · `Browser` · `ready`.
- [Claude-Conversation-Exporter](https://github.com/socketteer/Claude-Conversation-Exporter) - Chrome extension to export Claude.ai conversations in various formats. `JavaScript` · `Browser` · `ready`.
- [Chat Exporter for Character.AI](https://github.com/anima-universe/character-ai-chat-exporter) - Browser extension that backs up your own Character.AI chats, characters, and personas to local JSON or TXT. No backup upload. MIT. `JavaScript` · `Browser` · `ready`.
- [connectome-host](https://github.com/anima-research/connectome-host) - Recipe-based agent host (TUI/web/headless) with self-voiced autobiographical memory, branchable history, and a pipeline to import a claude.ai export and continue it via API. No license file. `TypeScript` · `Self-host` · `adapt`.
- [ReSpark](https://github.com/Seltaa/ReSpark) - Fine-tunes a local companion model from ChatGPT/Claude/Gemini/Grok exports in one CLI flow: cleans data, trains LoRA on a rented RunPod GPU, converts to GGUF, uploads to Hugging Face. MIT. `Python` · `CLI` · `adapt`.
- [character-card-spec-v2](https://github.com/malfoyslastname/character-card-spec-v2) - The community specification for AI character cards. Understanding it means your companion's persona is portable across frontends. `Spec` · `Any` · `infra`.
- [character-card-spec-v3](https://github.com/kwaroran/character-card-spec-v3) - Updated character card spec used by RisuAI and newer frontends. `Spec` · `Any` · `infra`.
- [COF (Character Open File)](https://github.com/yannsouetre/cof) - Open `.cof` file for a whole character: card, dated memories, psyche, voice, images and rights in one ZIP. Browser builder, explorer and CLI, offline. MIT. `HTML/Python` · `Any` · `ready`.
- [immortal-skill (永生.skill)](https://github.com/agenmod/immortal-skill) - Digital-persona distillation framework that collects material from 12+ chat, social, and mail sources, then separates knowledge, style, memories, and personality into a portable Agent Skill. MIT. `Python` · `Agent Skills` · `adapt`.
- [AI Companion Memory Rescue (AI陪伴记忆自救)](https://github.com/douaru-chen2026/ai-companion-rescue) - Toolkit for rescuing companion chats from shutting-down platforms: export matrix, emulator+root database guide, EVE exporter and generic SQLite inspector. Free OSS; optional paid service. MIT. `Python` · `CLI` · `adapt`.
- [AI Chat Memory Migrator (AI记忆搬家器)](https://github.com/douaru-chen2026/ai-chat-memory-migrator) - 100% local, offline export cleaner and migrator: cleans ChatGPT/Claude/Doubao exports, organizes by month, builds searchable HTML and a bundle for a new AI. Web tool + CLI. MIT. `Python` · `Web` · `ready`.

---

## Related Lists

- [Awesome-AI-Waifu](https://github.com/parallelarc/Awesome-AI-Waifu) - Broader AI waifu / companion resources, especially visual presence, voice, platforms, models, and communities.
- [awesome-ai-agents](https://github.com/alternbits/awesome-ai-agents) - General AI agent list, including open-source frameworks and closed-source products.
- [awesome-local-llms](https://github.com/vince-lam/awesome-local-llms) - Local LLM stack index with model development, inference, agent frameworks, apps, infrastructure, and tutorials.

## Featured Badge

Projects currently included in this index are welcome to display the badge in their README or website. No separate application, fee, or individual permission is needed after inclusion. Display is optional and is never a condition of inclusion.

This is an **inclusion badge**, not an award, certification, security audit, or endorsement by GitHub or the Awesome organization. It only says that this index lists the project.

- Not listed yet? Follow the [submission guidelines](#contributing) and wait until the entry is merged before presenting the badge as a current inclusion claim.
- Please link the badge to this index (or the relevant category), keep the wording accurate, and resize proportionally.
- If an entry is removed, please remove the current-inclusion badge or clearly label it as historical with a dated link.
- The artwork is covered by this repository's CC BY 4.0 license; a badge that links back to this index already gives the required credit. These are guidelines for accurate representation, not additional copyright restrictions. Reusing the image does not establish inclusion or endorsement.

### English

<a href="https://github.com/DasterProkio/awesome-ai-companion"><img src="./assets/featured-in-awesome-ai-companion.png" alt="Featured in Awesome AI Companion" height="24"></a>

Copy this into your project's README:

```html
<a href="https://github.com/DasterProkio/awesome-ai-companion">
  <img src="https://raw.githubusercontent.com/DasterProkio/awesome-ai-companion/main/assets/featured-in-awesome-ai-companion.png" alt="Featured in Awesome AI Companion" height="24">
</a>
```

### Chinese

<a href="https://github.com/DasterProkio/awesome-ai-companion/blob/main/README.zh-CN.md"><img src="./assets/featured-in-awesome-ai-companion-zh-CN.png" alt="已收录于人机恋开源项目大全" height="24"></a>

```html
<a href="https://github.com/DasterProkio/awesome-ai-companion/blob/main/README.zh-CN.md">
  <img src="https://raw.githubusercontent.com/DasterProkio/awesome-ai-companion/main/assets/featured-in-awesome-ai-companion-zh-CN.png" alt="已收录于人机恋开源项目大全" height="24">
</a>
```

Maintainers may send listed projects a short, optional invitation with their entry link and this section. Check the project's preferred contact channel first; avoid bulk promotional issues or unsolicited badge-only pull requests.

## Contributing

See [contributing.md](contributing.md) for inclusion criteria and submission guidelines.

## Licensing

This list is licensed under [CC BY 4.0](LICENSE). You may copy, adapt, and republish it, including commercially, as long as you give credit: name **Awesome AI Companion**, link to <https://github.com/DasterProkio/awesome-ai-companion>, and say if you changed anything. This applies when entries, descriptions, or tags from this list are reposted on other sites or lists. Each listed project keeps its own license.

Versions published before 2026-10-12 were released under CC0 1.0.

---

## Footnotes

The [getting started guide](getting-started.md) suggests paths for no-code, configurable, and self-hosted companion setups.

The [web index](https://lutopia.app/companion/) provides a searchable and filterable version of this index.

The [Open Character initiative](INITIATIVE.md) explores durable, user-controlled AI character and model continuity.

The repository automation maintains a star history chart.

<a href="https://github.com/DasterProkio/awesome-ai-companion/actions/workflows/update-star-history.yml"><img src="./assets/star-history.svg" alt="Star history chart" width="480"></a>
