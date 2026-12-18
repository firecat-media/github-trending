# Gemini API skills

A library of skills for the Gemini API, SDK and model interactions.

## About

LLMs have fixed knowledge, being trained at a specific point in time. Software
dev is fast paced and changes often, where new libraries are launched every day
and best practices evolve quickly.

This leaves a knowledge gap that language models can't solve on their own. For
example, models don't know about themselves when they're trained, and they
aren't necessarily aware of subtle changes in best practices (like [thought
circulation](https://aistudio.google.com/docs/thought-signatures.md)) or SDK
changes.

[Skills](https://agentskills.io/) are a lightweight technique for adding
relevant context to your agents. This repo contains skills related to building
apps powered by the Gemini API.

### Performance

Our evaluations found that adding this skill improved an agent's ability to
generate correct API code following best practices to 87% with Gemini 3 Flash
and 96% with Gemini 3.1 Pro. For more details, see our blog post:
[Closing the knowledge gap with agent skills](https://developers.googleblog.com/closing-the-knowledge-gap-with-agent-skills/).

## Skills in this repo

> [!IMPORTANT]
> The `vertex-ai-api-dev` skill has moved to
> [skills/cloud/gemini-api](https://github.com/google/skills/tree/main/skills/cloud/gemini-api).

| Skill | Description |
| :--- | :--- |
| [`gemini-api-dev`](skills/gemini-api-dev) | Skill for building apps with the [Gemini API](https://aistudio.google.com/docs/interactions-overview) (Interactions API and Decisions API). Covers text generation, multi-turn chat, streaming, function calling, structured output, calibrated decisions (`gemini-decision-2`), image generation and editing (`gemini-nano-banana-3` / Nano Banana 3), music generation and editing (`lyria-4`), audio transcription (`gemini-transcribe-1`), speech generation (TTS), Voice Design, Voice Replication, managed agents, Deep Research, deprecated model guardrails, and both Python and TypeScript SDKs. |
| [`gemini-api-cli`](skills/gemini-api-cli) | Skill for calling the Gemini API from the shell with [`gemini-api`](https://github.com/google-gemini/gemini-api-cli). Covers text and media generation (`image`, `tts`, `music`, `video`), file and YouTube analysis, transcription, Deep Research, Antigravity sandboxes, and `--jq` / `--body` scripting. |
| [`gemini-embeddings-rag`](skills/gemini-embeddings-rag) | Skill for building RAG with Gemini embeddings and File Search. Covers `gemini-embedding-2`, `gemini-embedding-001`, retrieval design, vector stores, File Search stores, metadata filters, and citations. |
| [`gemini-live-api-dev`](skills/gemini-live-api-dev) | Skill for building real-time, bidirectional audio/video streaming apps with **Gemini Live 1** (`gemini-live-1`), **Gemini Live Duplex 1** (`gemini-live-duplex-1`), and the **Live Interactions API** (WebRTC and WebSocket on `v1beta`), alongside `BidiGenerateContent` (`gemini-live-1`, `gemini-4-live` for Free tier/
