# Pi Web

[中文文档](./docs/README.zh-CN.md) | [日本語](./docs/README.ja.md) | [Русский](./docs/README.ru.md)

Local browser UI for the [pi coding agent](https://github.com/earendil-works/pi). Pi Web uses the same local configuration and session files as pi, so you can browse and resume conversations, run agent turns, configure models and resources, and inspect project files from a browser.

## Features

- **Session workspace**: browse, resume, rename, export, and delete conversations grouped by project, with running state, context usage, cost, and compaction details.
- **Two ways to branch**: **New session** creates an independent session file from an earlier message; **Edit from here** creates a branch inside the current session.
- **Reference another session**: type `#` in the composer, choose a conversation, and include its bounded transcript as historical context in your message.
- **Project file tools**: browse and upload files, inspect Git diffs, and preview source, Markdown, images, audio, PDFs, and DOCX files with automatic refresh.
- **Git worktrees**: switch checkouts from the sidebar while keeping sessions from the same repository grouped together.
- **Web-based configuration**: manage provider login and API keys, models, model tests, plugin packages, and skills without leaving Pi Web.
- **English, Simplified Chinese, Traditional Chinese, Korean, Russian, and Arabic UI**: Pi Web follows the browser language initially. Change it under Settings → General → Language.

## Quick Start

### Desktop App

| | Download | Requires |
| --- | --- | --- |
| **Mac** | [Apple silicon](https://github.com/agegr/pi-web/releases/latest/download/Pi-Web-macos-arm64.zip) · [Intel](https://github.com/agegr/pi-web/releases/latest/download/Pi-Web-macos-x64.zip) | macOS 13.5 or later |
| **Windows** | [x64](https://github.com/agegr/pi-web/releases/latest/download/Pi-Web-windows-x64.zip) · [Arm64](https://github.com/agegr/pi-web/releases/latest/download/Pi-Web-windows-arm64.zip) | Windows 10 or 11 |

- **Mac**: open the zip, drag **Pi Web** into Applications and open it. The first time, click **Open Anyway** in System Settings → Privacy & Security. See [Pi Web for Mac](./docs/macos-app.md).
- **Windows**: extract the zip to a folder you keep (not Program Files) and run **Pi Web.exe**. If SmartScreen says "Windows protected your PC", click **More info**, then **Run anyway**, once. See [Pi Web for Windows](./docs/windows-app.md).

### From npm

Pi Web requires Node.js 22.19.0 or newer. Check your version with `node --version`, then run:

```bash
npx @agegr/pi-web@latest
```

If no browser opens, go to [http://127.0.0.1:30141](http://127.0.0.1:30141).

To install the `pi-web` command globally:

```bash
npm install -g @agegr/pi-web@latest
pi-web
```

Commands:

```bash
pi-web version          # print the installed version
pi-web status           # list running servers
pi-web stop [--port N]  # stop a running server
pi-web open [--port N]  # open a running server in the br
