English  ·  简体中文  ·  Docs  ·  Releases 

## Quick Start

- **Windows one-click installer (x64)**: download `dsh-tui-setup-win-x64.exe` from [Releases](https://github.com/ccch1mneyyy/dsh-TUI/releases) — per-user, no admin, fully offline, with Node and DSH bundled.
- **CLI install** (Node `^24.22.3 || >=26.13.1` for current DSH, pnpm ≥10):

```sh
npm install -g @deepseek-ai/dsh @deepseek-harness-tui/dsh-tui
dsh-tui   # or short alias: dst
```

Sign in via `/auth` or `/provider` (or set `DEEPSEEK_API_KEY`), and run `/update` anytime for a one-shot aligned upgrade. Full setup and troubleshooting: [Getting started](docs/getting-started.en.md).

> **Windows security note**: the default Windows profile runs with `danger-full-access` and `never` approval. Tighten it before launching near sensitive credentials or untrusted repos — see [Permissions and security boundary](docs/architecture.en.md#permissions-and-security-boundary).

 Split Workspace, Side-by-Side Diffs &amp; Agent Teams 

 Streaming thinking, split diff cards, a resizable  Ctrl+B  side panel (9 built-in panels, plus a task timeline with the DSH timeline plugin), clickable timeline rail, segmented context bar, and live TPS gauge — rendered natively in your terminal. 

 One Terminal UI, Multiple Coding Kernels 

 Switch seamlessly between  DSH ,  Claude , and  Codex  via  /kernel  with native brand themes &amp; companions; import existing histories read-only with  dsh-tui migrate . 

ACP agents also use the shared UI: `acp-agy`, `acp-opencode`, `acp-gemini`, `acp-qwen`, and `acp-pi`. Install the corresponding CLI first, then choose it with `/kernel` or `dsh-tui --backend  `. Available features depend on the agent's advertised capabilities; Pi uses the community `pi-acp` bridge. See [ACP architecture and limits](docs/agent-backend-design.en.md).

For agy, an open session's `/login` offers advertised methods and saves Gemini keys through the host credential store. Headless hosts can authenticate before opening a conversation with `openAgyAuthentication`. First-start TUI login and delivery of Google sign-in links to remote devices still have the limits described in [Antigravity login](docs/agent-backend-design.en.md#antigravity-login-and-the-host-entry).

 Two Theme Families: Mist Blue &amp; Sakura Pink 

  /theme  opens a picker with a live preview. Each family ships a light, a dark, and a 16-color ANSI theme;  auto  follows your terminal background, and JSON files under  ~/.dsh-tui/themes/  add your own. 

   Guides:  Claude backend  ·  Codex backend  ·  Session migration  ·  Agent Teams  ·  Themes  

## Quick Reference

| Entry | Purpose |
| --- | --- |
| `dsh-tui` / `dst` · `dst -p "task"` | Launch TUI · headless automation CLI ([Automation CLI](docs/cli.en.md)) |
| `dsh-tui update` · `doctor` · `safe` | One-shot aligned upgrade · pre-flight checks · diagnostics & rescue |
| `dsh-tui migrate [agent]` | Read-only import from Claude Code, Codex, OMP, zcode, or Grok Build |
| `/model` `/kernel` 
