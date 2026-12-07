[ ](README.md)
[ ](README_KO.md)

 Decepticon — Autonomous Red Team Agent 

> **Project status:** Decepticon is being fully ported to Rust. A desktop app
> for Windows, Linux, and macOS is in preparation. The current OSS CLI/TUI
> remains available for local use with Docker Compose.

  "Another AI hacker? Let us guess — it runs nmap and writes a report."  

    Open-source CLI demo  

---

## Install

These commands install the current OSS release. The launcher starts the
services on your machine with Docker Compose and opens the terminal CLI.

**Prerequisites**: [Docker](https://docs.docker.com/get-docker/) and Docker Compose v2.
Supported on macOS (Apple Silicon + Intel), Linux (amd64 + arm64), and Windows (amd64 + arm64) — native via PowerShell or via WSL2 (Ubuntu / Kali).

**macOS / Linux / WSL2**
```bash
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # Interactive setup wizard (provider, API key, model profile)
decepticon           # Start the core stack and drop into the terminal CLI
```

The default start brings up the local core services (LiteLLM, PostgreSQL,
Neo4j, Skillogy, LangGraph, and sandbox) and launches the terminal CLI.
Specialist workloads (BloodHound CE, Sliver C2, REA/Ghidra) start on demand.

**Windows (PowerShell, native)**
```powershell
irm https://decepticon.red/install.ps1 | iex
decepticon onboard
decepticon
```

→ **[Quick start](docs/getting-started.md)** · **[Full setup walkthrough](docs/setup-guide.md)**

### Inside the interactive CLI

Type `/` to browse commands, select with Up/Down, then press Enter. Tab completes
the selected command; aliases also appear in help and autocomplete.

| Command | Use |
|---------|-----|
| `/help`, `/shortcuts` | Discover commands or keyboard shortcuts |
| `/model`, `/status` | Choose a configured model or inspect session connections |
| `/plan` | Enter optional Plan mode, then send your planning message |
| `/mode red`, `/mode blue` | Return to Red or select Blue investigation |
| `/new` | Start a fresh conversation in the same engagement and mode when idle |
| `/sessions`, `/resume` | Browse saved conversations or continue paused work |
| `/version` (`/about`), `/pwd` (`/cwd`) | Check the running version and workspace paths |
| `/quit`, `/exit` | Leave the chat; services and server work keep running |

Enter sends; Shift+Enter, Alt+Enter or Ctrl+J adds a line. Up/Down recalls input
history at the first/last input row; Ctrl+R searches it. Esc closes focused UI
first, then pauses active work; `/resume` continues it. Ctrl+A moves to the start
of the current line. Use `/queue` to review waiting messages before `/new`.

`/new` preserves saved conversations and terminal scrollback; it does not create
another engagement or change target authorization. `/plan` and `/new` take no
arguments.

The new shortcuts and slash conveniences above describe current `main`, including
unreleased changes. A source merge does not update installed images. See
[version history](CHAGELO
