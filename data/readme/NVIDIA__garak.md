# garak, LLM vulnerability scanner

*Generative AI Red-teaming & Assessment Kit*

`garak` checks if an LLM-backed application can be made to fail in a way we don't want. It has more than 190 probes and growing, covering hallucination, data leakage, prompt injection, misinformation, toxicity generation, jailbreaks, and many other weaknesses. If you know `nmap` or `msf` / Metasploit Framework, garak does somewhat similar things.

`garak` works with anything from a bare model to a full application with guardrails and tools around it. It combines static, dynamic, and adaptive probes.

`garak`'s a free tool. We love developing it and are always interested in adding functionality to support applications. 

[ ](https://opensource.org/licenses/Apache-2.0)
[ ](https://github.com/NVIDIA/garak/actions/workflows/test_linux.yml)
[ ](https://github.com/NVIDIA/garak/actions/workflows/test_windows.yml)
[ ](https://github.com/NVIDIA/garak/actions/workflows/test_macos.yml)
[ ](https://reference.garak.ai/)
[ ](https://arxiv.org/abs/2406.11036)
[ ](https://discord.gg/uVch4puUCs)
[ ](https://github.com/psf/black)
[ ](https://pypi.org/project/garak)
[ ](https://badge.fury.io/py/garak)
[ ](https://pepy.tech/project/garak)
[ ](https://pepy.tech/project/garak)

## Get started
### > User guide: [reference.garak.ai](https://reference.garak.ai/)
### > Discord: [discord.gg/uVch4puUCs](https://discord.gg/uVch4puUCs)
### > Project links & home: [garak.ai](https://garak.ai/)
### > Twitter: [@garak_llm](https://twitter.com/garak_llm)
### > DEF CON talk: [slides](https://reference.garak.ai/en/latest/_static/garak_aiv_slides.pdf)

## How garak works

`garak` is built from a few kinds of plugins:
* [generators](https://reference.garak.ai/en/latest/index_generators.html) connect `garak` to the system you're testing
* [probes](https://reference.garak.ai/en/latest/index_probes.html) send prompts designed to make it fail
* [detectors](https://reference.garak.ai/en/latest/index_detectors.html) check each response for the failure a probe is looking for
* [buffs](https://reference.garak.ai/en/latest/index_buffs.html) change prompts before they're sent, for example by encoding, paraphrasing or translating them
* [harnesses](https://reference.garak.ai/en/latest/index_harnesses.html) run probes and detectors together, and [evaluators](https://reference.garak.ai/en/latest/index_evaluators.html) score the results

## LLM support

currently supports:
* **local models:** Hugging Face, Ollama, gguf via llama.cpp
* **model APIs:** OpenAI and OpenAI-compatible APIs, Anthropic, Azure OpenAI, AWS Bedrock, Cohere, Groq, Mistral, NVIDIA NIM, IBM watsonx, Replicate
* **frameworks:** LiteLLM, LangChain, NeMo Guardrails, Rasa, `llm`
* **agents and apps:** REST and WebSocket endpoints, LangChain Serve, Python functions

## Install:

`garak` is a command-line tool. It runs on Linux, macOS and Windows.

### Standard install with `pip`

Just grab it from PyPI and you should be good to go:

```
python -m pip i
