# jcode

   High-performance coding agents.  
  Run agents in parallel with one shared background process.

[ ](https://github.com/1jehuang/jcode/commits/master)
[ ](https://github.com/1jehuang/jcode/stargazers)
[ ](https://github.com/1jehuang/jcode/releases)

[ ](https://discord.gg/nBe9vGyK9a)
[ ](https://www.ycombinator.com/companies/jcode)
[ ](https://x.com/1jehuang)

    jcode performance demonstration (1x speed)  

## Installation

```bash
# macOS & Linux
curl -fsSL https://jcode.sh/install | bash
```

**Windows:** Open PowerShell (not Git Bash) and run:

```powershell
irm https://jcode.sh/install.ps1 | iex
jcode
```

The installer picks x64 or ARM64 automatically. You can use your existing terminal. See [Windows setup and troubleshooting](docs/WINDOWS.md) if `jcode` is not found.

Want to switch to prereleases (Linux x86_64) and live-update running sessions? Run:

```bash
curl -fsSL https://jcode.sh/install | bash -s -- --prerelease
```

Already on a recent build? You can also run `jcode update --prerelease` (or `/update prerelease` inside jcode), and switch back anytime with `jcode update --stable` (or `/update stable`). See [Update channels](docs/UPDATE_CHANNELS.md) and [Linux self-dev prereleases](RELEASING.md#linux-self-dev-prereleases).

**Video input:** Drop a clip into the terminal or run `jcode run --video clip.mp4 'What changes on screen?'`. GPT-6.3 Astra with an OpenAI API key can request frames and audio. A ChatGPT/Codex sign-in gets timestamped frames **without audio**. See [video attachments](docs/VIDEO_INPUT.md) for setup, other models and limits.

## Benches

### RAM per additional session

Ten headless sessions used **62.02 MiB total** in our five-turn scripted test on December 20, 2026. The median cost per additional session fell from 1.41 MiB to **0.67 MiB**.

| Workload | Total, 1 session | Total, 10 sessions | Extra, before | Extra, after |
|:--|--:|--:|--:|--:|
| Headless, five turns | 56.09 MiB | 62.02 MiB | 1.41 MiB | **0.67 MiB** |
| Local terminal, five turns | 94.25 MiB | 159.09 MiB | 8.89 MiB | **7.21 MiB** |
| Fresh local terminal | 86.12 MiB | 145.01 MiB | 7.49 MiB | **6.55 MiB** |
| Fresh serverless terminal | 84.00 MiB | 148.90 MiB | 8.01 MiB | **7.19 MiB** |

Both totals are for the optimized build and include its shared daemon. Each value is the median of five runs on Linux. “Extra” is **(PSS for 10 − PSS for 1) ÷ 9** per run, where PSS is proportional set size.

Five-turn sessions used scripted model replies and real tools. Fresh terminals accepted input but ran no turns. Serverless counts client-side memory only.

[Method and reproduction steps](docs/benchmarks/session-pss-2026-12-20.md) · [Raw measurements (KiB)](docs/benchmarks/session-pss-2026-12-20.csv) · [Chart](https://jcode.sh/#benchmarks)

 October 21, 2026 snapshot: comparison with other tools 

The earlier headless comparison used live models. The scripted December test compared two jcode builds only.

#### Headless RAM

| Tool | First session | 
