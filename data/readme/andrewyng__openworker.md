OpenWorker 

  A Desktop App for everyday work. A Harness SDK to power your AI ideas.  

   openworker.com   ·  Desktop App  ·  Harness SDK  ·  Issues  

Use the **OpenWorker Desktop App** to research, write, review code, and carry out tasks across the tools you already use. Or build your own agentic desktop and web apps with the **OpenWorker Harness SDK**.

Bring your choice of cloud or local models. Set permissions for your agents and decide which actions need your approval.

> This README mainly covers the **OpenWorker Desktop App**. For SDK setup, examples and architecture, see the [**OpenWorker Harness SDK README**](harness/README.md).

## Use the OpenWorker Desktop App

An AI coworker for your everyday work. Go from a request to a prepared brief, an organized folder, or a reviewed pull request.

It runs on your machine. Bring your own model key or run locally with Ollama, and choose which integrations it can access. Commands can run inside an [NVIDIA OpenShell](docs/openshell.md) sandbox. See [Governed by design](#governed-by-design) for its approval and safety controls.

[ ](https://openworker.com)

[⬇ macOS (Apple Silicon)](https://download.openworker.com/mac)
 macOS 12+ · signed & notarized · auto-updates 

[⬇ Windows 10/11 (x64)](https://download.openworker.com/windows)
 builds are not yet code-signed, so SmartScreen will warn; signing is in progress 

Open the app, add a model key (or point it at Ollama), and ask for something real.

The OpenWorker Desktop App is in open beta and supports automatic updates. [Issues](https://github.com/andrewyng/openworker/issues) welcome as we polish rough edges.

## Build agentic apps using OpenWorker Harness SDK

Bring agentic capabilities to your own desktop app, web app or local utility. Build the product experience while OpenWorker handles the agent loop, tool calls, approvals, streaming and durable sessions.

Use the TypeScript SDK from npm, or embed the Rust engine in your application. Start with one agent. Add sub-agents, teams, OpenShell sandboxing and observability as your application grows.

```sh
npm install @openworkerai/harness-sdk
```

[**Explore the Harness SDK →**](harness/README.md) ·
[Desktop guide](docs/harness/guides/desktop.md) ·
[Web guide](docs/harness/guides/server.md) ·
[Build with your coding agent](skills/README.md)

The rest of this README focuses on the OpenWorker Desktop App. For SDK documentation, continue with the [Harness SDK README](harness/README.md).

## What you can do with the Desktop App

| Your work | How OpenWorker helps |
|---|---|
| **Research and create** | Turn notes, files and research into briefs, documents, spreadsheets and reports. |
| **Review security risks** | Scan code and dependencies, review cloud configuration, and investigate incidents. Proposed code fixes are re-scanned and reviewed before approval. |
| **Work across your tools** | Bring together GitHub, Slack, email, calendars and other connected apps. Add tools through MCP. |
| **Delegate fro
