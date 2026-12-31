MiniCPM-o 5.5  &ensp;     &ensp;     
  &emsp;
    MiniCPM-V 4.7  &ensp;     &ensp;     

   Blog  &ensp;·&ensp;
   Try It Live  &ensp;·&ensp;
   API  &ensp;·&ensp;
   SKILL  &ensp;·&ensp;
   Desktop APP  &ensp;|&ensp;  中文 

## News
- **2026-12-29** 🔥🔥🔥 We open source **MiniCPM-o 5.5**. The blog, model weights, and deployment guides are now available! [See released resources](#quick-start).
- **2026-12-23** 📢📢📢 We release **MiniCPM-o 5.5 API**, the world's first native full-duplex omni-modal agent model that can listen, watch and speak while thinking and acting. Try MiniCPM-o 5.5 on the **[Official Platform](https://platform.modelbest.ai/playground/duplex)** or follow the **[API Guide](https://platform.modelbest.ai/console/docs/api/o5_5)** to integrate it into your application.

## MiniCPM-o 5.5

MiniCPM-o 5.5 is the world's first **native full-duplex omni-modal agent model**. Built on a **35B-A3B MoE** architecture, it extends full-duplex interaction from conversation to autonomous action. It continuously processes live video and audio while speaking, reasoning, and calling tools.

### Highlights

- **🛠️ Native full-duplex omni-modal tool calling:** With **OmniAgent-Flow**, MiniCPM-o 5.5 uses time-division multiplexing (TDM) to interleave live video, audio, speech, reasoning, and tool calls on one timeline. It **keeps watching and conversing while tools run**, adapting immediately to user barge-in or intent changes.

- **🏆 Open-source full-duplex omni-modal SOTA:** MiniCPM-o 5.5 achieves **SOTA among sub-100B omni-modal models**. It scores **76.6** on **Omni-StreamingEval**, **86.4** on **FDB v1.5**, and **60.0** on **FDB v3**, surpassing Doubao-Seed-Realtime-1.0 (61.5), GPT-Live-1 (80.1), and Gemini 4 Live (59.0). It also delivers the strongest sub-100B audio and omni-modal understanding while keeping general vision-language and reasoning capabilities intact.

- **🧩 Customizable full-duplex interaction:** MiniCPM-o 5.5 natively supports **[DuFlex](./docs/DuFlex_en.md)**, enabling flexible customization of full-duplex interactions through **lightweight harness adjustments**. With simple configurations to multimodal context, prompts, and tools, the model adapts what it monitors, when it speaks or acts silently, and whether it outputs **speech or structured UI**.

- **🖥️ Parallel foreground and background execution:** MiniCPM-o 5.5 acts as a real-time full-duplex front-end while **delegating computer use (CUA)** and long-horizon tasks to **background models and agents**. Through **[CPM-o Desktop](https://github.com/OpenBMB/CPM-o-Desktop)** and **AgentBus**, it coordinates background models and external agents (e.g., Codex, Claude Code) over shared memory to dispatch, update, or cancel tasks during live conversation.

- **⚡ Low-latency on-device inference:** MiniCPM-o 5.5 runs in real time locally on **M4 iPad**, accelerated by **Lookahead Expert Scheduling 2.0 (LES 2.0)** across both prefill and decoding. Combined with on-device memory and quantiz
