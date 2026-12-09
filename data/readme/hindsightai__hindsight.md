[Documentation](https://hindsight.ai/oss) • [Integrations](https://hindsight.ai/oss/integrations) • [Cookbook](https://hindsight.ai/oss/cookbook) • [Benchmarks](https://benchmarks.hindsight.ai/) • [Paper](https://arxiv.org/abs/2512.12818) • [Hindsight Cloud](https://ui.hindsight.ai)

[ ](https://github.com/hindsightai/hindsight/actions/workflows/release.yml)
[ ](https://pypi.org/project/hindsight-api/)
[ ](https://pypi.org/project/hindsight-client/)
[ ](https://www.npmjs.com/package/@vectorize-io/hindsight-client)
[ ](https://hindsight.ai/slack)
[ ](https://opensource.org/licenses/MIT)

---

## What is Hindsight?

Hindsight™ is an agent memory system built to create smarter agents that learn over time. Most agent memory systems focus on recalling conversation history. Hindsight is focused on making agents that learn, not just remember.

It eliminates the shortcomings of alternative techniques such as RAG and knowledge graph and delivers state-of-the-art performance on long term memory tasks.

> 🆕 **[Vectorize is now Hindsight AI](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai)**: the company behind Hindsight now goes by its name, at [hindsight.ai](https://hindsight.ai). The project stays MIT licensed, now at [github.com/hindsightai](https://github.com/hindsightai). [Read the announcement →](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai)

**Contents**

- [Memory Performance & Accuracy](#memory-performance--accuracy)
- [Quick Start](#quick-start) — [server](#1-start-a-server) · [clients](#2-connect-a-client) · [platforms](#supported-platforms) · [embedded](#python-embedded-no-server-required)
- [Adding Hindsight to Your Agent](#adding-hindsight-to-your-agent) — [LLM Wrapper](#llm-wrapper-2-lines-of-code) · [integrations](#integrations) · [coding agents](#coding-agents) · [MCP](#mcp-server)
- [Core Concepts](#core-concepts) — [memory types](#memory-types) · [retain / recall / reflect](#the-three-operations) · [observations](#observations) · [mental models & pages](#mental-models--pages) · [decision models](#decision-models) · [banks](#memory-banks)
- [Use Cases](#use-cases)
- [Running in Production](#running-in-production)
- [Resources](#resources)

---

## Memory Performance & Accuracy

Hindsight is the most accurate agent memory system ever tested according to benchmark performance. It has achieved state-of-the-art performance on the LongMemEval benchmark, widely used to assess memory system performance across a variety of conversational AI scenarios. The current reported performance of Hindsight and other agent memory solutions as of January 2026 is shown here:

> Live, continuously updated results — including per-model accuracy, latency and cost — are published at [benchmarks.hindsight.ai](https://benchmarks.hindsight.ai/).

The benchmark performance data for Hindsight has been independently reproduced by research collaborators at the Virginia Tech [Sanghani Center for Artificial Intelligence and Data Analytics](https://sangha
