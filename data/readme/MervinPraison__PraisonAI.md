# PraisonAI

**AI agents that run on your own computers, even fully offline.**

[2M+ downloads](https://pepy.tech/projects/praisonai) · [9.3K stars](https://github.com/MervinPraison/PraisonAI) · [600+ releases in the last year](https://github.com/MervinPraison/PraisonAI/releases) · [80+ contributors](https://github.com/MervinPraison/PraisonAI/graphs/contributors) · MIT

 Private AI   (early access)  
Private AI that earns trust one task at a time. Each task moves to your own AI only after it passes a test. If quality slips, it moves back automatically, and every step is recorded for regulators. For banks, insurers and hospitals. 

 How the handover works  ·  What's new 

  Agents   
 Python agent framework: teams, workflows, memory, tools.  
 pip install praisonaiagents  
 Your first agent 

  Bot   
 Your agent on Telegram, Discord, Slack and WhatsApp, 24/7.  
 pip install "praisonai-bot[gateway,bot]"  
 praisonai-bot onboard 

  Code   
 An agent in your terminal that reads and edits your code.  
 pip install praisonai-code  
 praisonai-code code 

  MCP   
 Your agents and tools inside Cursor, Claude Desktop and other MCP clients.  
 pip install praisonai-mcp  
 praisonai-mcp connect cursor 

  Train   
 Fine-tune an open model on your own GPUs, and train agents on past runs.  
 pip install "praisonai-train[llm]"  
 praisonai-train --help 

 All of it  
 CLI, bots, dashboard and integrations in one install.  
 pip install "praisonai[dashboard]"  
 praisonai setup 

   A real run with  pip install praisonai : a local Llama 3.2 model through Ollama, with no API key set. 

## How it fits together

## Quick start

Set a key for any supported provider (OpenAI shown here), or skip the key and use a local model as in the next section.

```bash
pip install praisonai
export OPENAI_API_KEY="your-api-key"
```

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.")
print(agent.start("In two sentences, why do some companies keep their data on their own computers?"))
```

Only want the lightweight core? `pip install praisonaiagents` and write `from praisonaiagents import Agent`; the rest of the code is the same.

## Run fully offline

Run the same agent on a model on your own computer with [Ollama](https://ollama.com). You need no API key, and your prompts and answers stay on the machine.

Install the package and pull the model while you still have internet; after that, the agent runs with no network at all. `pip install praisonai` includes local-model support; with only the core library, use `pip install "praisonaiagents[llm]"`.

```bash
# Start Ollama first (the app, or "ollama serve" in another terminal)
ollama pull llama3.2
export DO_NOT_TRACK=true   # keeps telemetry off (PraisonAI sends none unless you turn it on)
```

```python
from praisonai import Agent

agent = Agent(instructions="You are a helpful assistant.", model="ollama/llama3.2")
print(agent.start("Why is the sky blue?"))
```

If Ollama runs on anot
