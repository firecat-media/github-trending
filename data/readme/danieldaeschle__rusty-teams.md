# Rusty Teams

**A native Microsoft Teams client, written in Rust. Runs on Windows, Linux and macOS. Just sign in.**

[ ](https://www.rust-lang.org/)
[ ](https://www.gpui.rs/)
[ ](#platforms)
[ ](LICENSE)
[ ](https://discord.gg/SPQQp3DCH)

[Install](#install) · [Features](#features) · [How it works](#how-it-works) · [Roadmap](ROADMAP.md) · [Discord](https://discord.gg/SPQQp3DCH)

> [!NOTE]
> Unofficial, not affiliated with Microsoft. It uses the same web APIs as the Teams web app, which can change at any time.

## Install

Download the build for your platform from [Releases](https://github.com/danieldaeschle/rusty-teams/releases) and sign in with your work account.

- Works in company tenants: just sign in with your work account. Nothing to register, it uses the Teams web app your account may already use.
- Starts from a local cache, then syncs live over the Teams realtime socket.
- Never sees your password. The Microsoft session stays in the sign-in browser profile; Google Calendar refresh tokens go to the OS keyring.

Nightly builds of `main` are pre-releases tagged `v -nightly. `. A nightly updates to newer nightlies and then to the next release.

## Features

**Chats and channels**

- Pin order, chat folders, hidden teams, Muted and Meeting chats sections
- Channel posts as in Teams: one card per post, latest replies, inline reply, posts with a subject
- Channel tabs, Shared tab, per-channel notifications
- Read receipts, typing indicator, presence, own status and status message
- Activity feed for messages, @mentions and reactions
- Offline full-text search, `Ctrl+K` switcher

**Messages and composer**

- Send, edit, delete, react, quote-reply, forward, save, pin, @mentions
- Images, files, link previews, GIFs, stickers, Adaptive Cards
- Rich text with Markdown shortcuts, emoji picker, `:thumbsup:`-style shortcodes
- Scheduled send (`Ctrl+Shift+Enter`), drafts survive a restart
- Teams keyboard shortcuts, `Ctrl+.` lists them all

**Calls and meetings**

- 1:1 and group calls, incoming call toast, missed calls in Activity
- Join meetings from their chat: lobby, roster, speaking indicator
- Video, screen sharing, background blur, live captions
- Organizer controls: admit, mute, pin, spotlight, remove
- Mini window while you read other chats

**Calendar**

- Outlook calendar, optionally merged with Google Calendar accounts

**Agents (MCP)**

- Local MCP server, off by default (Settings > MCP)
- Agents read the chats you allow and propose replies or reactions. You send them, agents never do.
- One-click setup for Claude Code, Codex CLI, Copilot CLI, VS Code and Cursor
- Hand a message to a coding-agent CLI from the message toolbar

**App**

- Automatic updates on Windows, opt-in on Linux
- Guest orgs: switch between your home and guest tenants, with unread counts
- Single instance, tray icon

After each call, a pseudonymized call report is saved to the app data folder `call-reports` (newest 30). Settings > Devices turns it off.

## Platforms

| 
