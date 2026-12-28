# Agent WeChat

English | [简体中文](README.zh-CN.md)

**Open source WeChat client alternative for desktop, AI agents, and automation.**

开源微信客户端：支持桌面端、命令行（CLI）、HTTP API 与 OpenClaw AI 智能体，无需运行官方微信。

Use WeChat as a native desktop app, from the terminal or HTTP API, or through an AI agent — without running the official WeChat app. Based on the official WeChat for Linux implementation, Agent WeChat aims to bring full WeChat client features to desktop, CLI, API, and your AI agent.

[Get started](#get-started) · [Why Agent WeChat](#why-agent-wechat) · [Features](#whats-supported) · [OpenClaw](#openclaw) · [Documentation](https://thisnick.github.io/agent-wechat/) · [Downloads](https://github.com/thisnick/agent-wechat/releases)

## See it in action

https://github.com/user-attachments/assets/62a60a63-18c3-40c0-a450-31c80e4d6070

Official WeChat client chatting with Agent WeChat.

## Why Agent WeChat

- **No official app or RPA.** Talks to WeChat directly in Rust — no GUI clicking, accessibility scraping, VNC containers, or Windows DLL/memory hooks that break on client updates.
- **Complete API and CLI access to your WeChat account.** Covers everyday WeChat features end to end: DMs, groups, original photos & video, voice notes, Channels, stickers, voice & video calls, Moments, Favorites, transfers, and contact privacy.
- **Feature parity for automation.** Desktop app, `wx` CLI, HTTP/WebSocket API, and the OpenClaw plugin all share one backend — adding finer control for scripts and agents (JSON CLI, event streams, scoped API tokens, headless media calls, offline profile reads).
- **Compatible with official Linux profiles.** Reads and writes supported WeChat for Linux profiles in place (while the official app is closed), or runs standalone.
- **Embeddable in Rust, WebAssembly, and Node.js.** Need full low-level control? Use the pure-Rust, `wasm32`-compatible `wechat-protocol` crate directly in Node.js/WebAssembly or your own native app without running a daemon.

## Get started

### Desktop app

1. Download an installer from [GitHub Releases](https://github.com/thisnick/agent-wechat/releases) (bundles the UI, `wx` CLI, and FFmpeg).
2. Choose **Use this device** for a local hub, or **Connect to another hub**.
3. Add a WeChat profile and approve sign-in on your phone.

See the [desktop guide](https://thisnick.github.io/agent-wechat/start/desktop/) and [platform status](RELEASING.md#platform-release-candidate-acceptance).

### CLI and HTTP API

```bash
npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli
wx serve
```

In a second terminal, sign in (or pass `--official` to attach a backed-up, closed WeChat for Linux profile):

```bash
wx auth login
wx chats list
wx messages send CHAT_ID --text "Hello from wx"
wx moments list --limit 10
wx favorites list --limit 10
wx events --watch
```

See [install options](https://thisnick.github.io/agent-wechat/start/install/) (pnpm, binaries, Docker), [CLI usage](https://thisnick.github.io/agent-wechat/use/read/)
