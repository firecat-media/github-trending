Run AI agents across multiple desktops from one terminal. 

   Docs  &nbsp;·&nbsp;
   Quick Start  &nbsp;·&nbsp;
   CLI Reference  &nbsp;·&nbsp;
   Examples  &nbsp;·&nbsp;
   Paper  &nbsp;·&nbsp;
   Blog  &nbsp;·&nbsp;
   Security 

**NOCA** is an experimental toolkit for researchers studying secure computer use by AI agents across desktop applications, browsers and terminals. Use it to run a task on an isolated target machine, vary the models used for planning and execution, and inspect tool approvals, recorded actions and outcomes.

NOCA provides the agent and tools to configure, run, and inspect experiments. [NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) provides the sandbox the agent runs in, with runtime controls for filesystem and network access. The target machine is separate from the agent sandbox; its controllers act through the target user's session.

https://github.com/user-attachments/assets/e2138b01-bcf1-4cb4-9120-080ea8edf0b7

   An example experiment with eight VMs, eight sandboxes and eight tasks running in parallel, scripted from one terminal. 

Start with the [quickstart](hosted_docs/docs/quickstart/index.mdx) to set up NOCA, run your first task, and inspect its answer and recorded actions. Then choose a task from the [repeatable examples](examples/demos/README.md).

## Research focus

- **Security controls:** study how sandbox policies, credential separation and tool approvals constrain agent access and actions.
- **Planning and execution:** investigate how agents turn natural-language goals into actions across graphical applications, browsers and shells.
- **Model configurations:** compare models used for planning, execution and assessment.
- **Task analysis:** inspect recorded actions, intermediate state and outcomes to study agent behavior and failure cases.

The code, setup guides and example runs support experimentation and evaluation.

## Benchmark Results

These results come from NOCA runs with the models listed below. For OSWorld, the first percentage shows the share of tasks completed in full. The percentage in parentheses includes partial credit.

| Benchmark | Model | Tasks | Metric | Result |
| --- | --- | ---: | --- | ---: |
| OSWorld 1.0 | Claude Opus 5.5 | 360 | Full success (partial credit) | **88.1% (90.8%)** |
| OSWorld 2.1 | Claude Opus 5.5 | 108 | Full success (partial credit) | **44.4% (83.0%)** |
| WebArena-Verified | Claude Opus 5.5 | 678 of 812 | Pass rate | **76.4%** |
| MyPCBench | Claude Opus 4.8 | 184 | Perfect tasks | **63.6%** |
| MyPCBench | GPT-5.6-sol | 184 | Perfect tasks | **60.3%** |
| WeaveBench | Claude Opus 4.7 | 114 | Pass rate (score ≥ 0.80) | **42.1%** |

## What is in this repository

| Component | What it does | Start here |
| --- | --- | --- |
| **CLI** (Go) | Creates and manages VMs and agent sandboxes, routes model requests, and starts and monitors tasks. | [CLI documentation](docs/cli/README.md) |
| **Agent** (Python) | Experimental planning, tool execution and result ass
