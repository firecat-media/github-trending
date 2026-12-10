MiniMax Code 
 Open-source agentic coding harness and local runtime — terminal TUI, headless CLI, TypeScript &amp; Python SDKs, ACP server, and the Bunny multi-workline coordinator. 

    Download MCode   ·
    Install CLI   ·
   Technical Report  ·
   Capabilities  ·
   SDKs &amp; ACP  ·
   Bunny (Preview)  ·
   Documentation  ·
   Contributing 

  English  ·  简体中文  

**MiniMax Code (`mcode`, v0.8.5)** pairs an interactive terminal coding agent with an in-process agentic runtime. Use it with a MiniMax account / Token Plan or bring your own API key across OpenAI, Anthropic, and Google Gemini protocols—from an interactive terminal, CI pipelines, Node.js and Python applications, or Agent Client Protocol (ACP) editors.

| Pillar | What ships in this repository |
| --- | --- |
| **Bunny Coordinator (Preview)** | Long-lived "AI Chief" main conversation backed by a SQLite working-state ledger, segment compaction, parallel **Spaces** (`/space`), delegated **Assignments**, and a deliverable browser (`/library`). |
| **PTC & Context Engineering** | Default-on QuickJS WebAssembly tool orchestration (`run_code`), session `store` / `load`, reusable scripts, and cache-friendly auto-compaction that preserves working commands and dead ends. |
| **Multi-Surface Runtime** | Interactive terminal TUI (`mcode`), headless CI runner (`mcode exec` & `exec review`), official [TypeScript](packages/code-sdk/README.md) & [Python](packages/code-sdk-python/README.md) SDKs, and [ACP](packages/code-acp/README.md) editor server. |
| **Open Models, MCP & Sandbox** | MiniMax Token Plan or 4-protocol BYOK (OpenAI, Anthropic, Gemini), multimodal media budgeting, remote MCP OAuth + `tool_search`, Plugin V1 + Hooks, headless Chrome `run_script`, and OS sandboxing. |

  Read the Technical Report on arXiv →  ·  Explore the runtime architecture →  ·  What's new in 0.8.5 →  ·  Watch recorded demos →  

## Technical Report

**MiniMax Code: Harness Engineering for Agent Efficiency** — [arXiv:2612.13801](https://arxiv.org/abs/2612.13801) · [arXiv PDF](https://arxiv.org/pdf/2612.13801) · [GitHub PDF](docs/MiniMax_Code_Technical_Report.pdf) · [简体中文 PDF](docs/MiniMax_Code_Technical_Report_ZH.pdf)

Agent harnesses are often dismissed as thin wrappers around a model, yet running the same M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while top-tier scores converge, per-task token cost varies nearly threefold. Because an agent that saves compute by exhausting its user merely shifts the bill into a human attention tax, we formulate whole-system efficiency—accepted work per unit of scarce resource under a non-inferiority quality gate—across three human-centered layers: *Token Efficiency* (eliminating quadratic context re-reading), *Attention Efficiency* (freeing developers from multi-window supervision via asymmetric model coordination), and *Leverage Efficiency* (packaging proven workflows into reusable skills, plugins, and Mini Apps that compound across tasks). Eng
