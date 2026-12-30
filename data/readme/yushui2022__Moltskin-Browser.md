### Open-Source Anti-Detect Fingerprint Browser for Multi-Account & AI Agents

   English  ·  简体中文  ·  Français 

    Website   ·
   Tutorials  ·
   Features  ·
   Downloads  ·
   AI &amp; MCP  ·
   Docs  ·
   Discord  ·
   Community 

---

**Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`. Each window runs in an isolated profile directory with its own coherent hardware/OS fingerprint, cookies, and proxy — designed both for **visual multi-account operations** and as a **profile-isolated browser for Antigravity, Claude Code, Codex, Cursor, and Playwright**.

> **🤖 Using with Antigravity (`agy`), Claude Code, or Codex (Zero-GUI)?** Paste this prompt to your AI agent: *"Clone `https://github.com/yushui2022/Moltskin-Browser`, read [`docs/AI_QUICKSTART.md`](docs/AI_QUICKSTART.md) to install the prebuilt kernel & background daemon, and set up isolated browser profiles for my tasks."* — **AI Jump Links**: [AI Zero-GUI Quickstart & Posting Playbook](docs/AI_QUICKSTART.md) · [`SKILL.md`](skills/moltskin-browser/SKILL.md) · [`llms.txt`](llms.txt)

## Features

- **C++ Kernel Fingerprint Isolation**: Built on Chromium `159.0.8154.113` with 10 orthogonal C++ patches (`41/41` native capability probes) — per-window OS/GPU/screen/font/Canvas/WebAudio profiles, coherent random hardware sampling without replacement, and WebRTC leak protection (while keeping the optional Personal Browser 100% native).
- **Smart Proxy Pool, Pre-Proxy Chaining & Geo-Alignment**: Paste `SOCKS5` / `HTTP(S)` links, vendor `curl` commands, Clash/Mihomo `listeners:` YAML, or port ranges (`127.0.0.1:42001-42020`) directly; supports custom pre-proxy chaining (e.g. local Clash → residential IP without TUN/system proxy), dynamic IP rotation URLs, exit-IP duplicate warnings, and automatic timezone/language alignment.
- **Zero-Extension Native Chrome Translate**: Built-in address-bar and right-click full-page translation (**Replace** or **Bilingual** view) with local SQLite caching, routed strictly through each window's bound proxy without altering `navigator.language` or `Accept-Language`.
- **Batch Operations & 1-Click Migration**: Batch proxy/tag/startup/cache tools, extension auto-mount, local encrypted credential Vault with 2FA TOTP autofill, multi-window Synchronizer, Excel/CSV/AdsPower/BitBrowser import, and AdsPower / BitBrowser Local API compatibility bridges.
- **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-approval gates for sensitive actions, plus `moltskin-browser` CLI, `moltskin-mcp`, and 3-line Playwright / `browser-use` / Stagehand CDP integration.
- **100% Local-First & Permanently Free**: FastAPI local daemon on `127.0.0.1` (`23 Modular APIRouters`) backed by SQLite WAL and OS Keychain / Windows DPAPI secret encryption — no cloud account, no telemetry, and no paid tiers or in-app purchases.

---

## Downloads (`v1.0.21`)

| Platform | Package | Direct
