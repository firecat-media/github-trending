# The infrastructure for self-improving AI agents

Future AGI turns an agent's traces, evaluations and simulations into improvements to the agent, and is open source and self-hostable.

    Start on Cloud (free)   ·
    Self-host   ·
    Docs   ·
    Discord  

   SDKs: 
   Python  ·
   TypeScript  ·
   Java  ·
   Go  ·
   C#  ·
   Platform SDK  ·
   Gateway SDK 

     English  ·
     简体中文  ·
     日本語  ·
     한국어  ·
     Español  ·
     Português  ·
     Français  ·
     Deutsch 

## How it works

A better model helps every agent. But a model alone doesn't know which of last week's answers were wrong, can't test a fix before your users see it, and can't tell whether the fix broke something else. Future AGI does that work for you, in a loop around your agent.

1. **[Trace](#trace-and-monitor)** every run of your agent, step by step.  Tracing · Sessions and users · Live evals · Instant eval · Dashboards · Alerts · Error Feed · Insights 
2. **[Evaluate](#evaluate-and-label)** each run and see why it passed or failed.  Agent, LLM and code evals · Jev · Composite evals · Datasets · Experiments · Annotations · Evals in CI 
3. **[Simulate](#simulate-and-test)** realistic users against your agent in a test world built around it.  Environments · Scenarios and personas · Text and voice · Scenarios from real traffic · Debug failures 
4. **[Improve](#improve)** the agent: find a change that fixes the failures and prove it before it ships.  Epoch · Prompt optimization 
5. **[Protect](#gateway-and-guardrails)** live traffic with a gateway and guardrails. New runs are traced, and the loop starts again.  One API for every model · Routing and fallbacks · Guardrails · Caching · Keys and budgets · Logs and analytics · Shadow experiments · MCP and A2A 

Around the loop, **[Build](#build)** gives you Prompts, Agent Playground, Knowledge bases, Falcon AI, an MCP server and team workspaces. Start with any one part. They all work on the same traces, datasets and evals, so you can add the next one when you need it.

## Get started

**1. Get your keys.** [Create a free Cloud account](https://app.futureagi.com/auth/jwt/register?utm_source=github&utm_medium=readme&utm_campaign=oss_repo&utm_content=quickstart_cloud), or run it on your machine with Docker (Compose v2.24+, 2 vCPUs and 4 GB for Docker):

```bash
git clone https://github.com/future-agi/future-agi.git
cd future-agi
./bin/install          # Windows (PowerShell): .\bin\install.ps1
```

The installer writes this install's secrets to `.env`, prompts for your initial admin account, pulls the images (about 800 MB) and runs first-boot database migrations (typically 10–15 minutes, up to 20 minutes on minimum hardware). When the installer finishes, sign in at  .

In either case, open **Keys** in the sidebar, select **Add API Key**, and copy the API key and secret key before you close the dialog.

**2. Install the SDK and set your keys.**

Future AGI Cloud (default endpoint `https://api.futureagi.com`):

```bash
pip instal
