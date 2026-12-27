[ ](https://github.com/user-attachments/assets/de5c5705-5ec2-48ab-b1e8-5ccf006c7cf6)  

[Deutsch](https://zdoc.app/de/lusor-ai/lusor) | 
[English](https://zdoc.app/en/lusor-ai/lusor) | 
[Español](https://zdoc.app/es/lusor-ai/lusor) | 
[Français](https://zdoc.app/fr/lusor-ai/lusor) | 
[日本語](https://zdoc.app/ja/lusor-ai/lusor) | 
[한국어](README.ko.md) | 
[Português](https://zdoc.app/pt/lusor-ai/lusor) | 
[Русский](https://zdoc.app/ru/lusor-ai/lusor) | 
[中文](https://zdoc.app/zh/lusor-ai/lusor)

**Drive real iPhone and Android apps from Claude, ChatGPT, Cursor, Codex, Grok, Hermes, or Pi, or from code with `@lusor/sdk` and `npx lusor-ai`.** Simulators test the apps you build. Lusor runs the real apps people actually live in. iOS Simulators run apps you compile yourself without App Store installs or signed-in consumer state; Lusor scrapes, crawls, and interacts with real iOS and Android apps on your own phone or on a Lusor Phone in the cloud. Run deterministic `phone.*` scripts when a flow is known, fall back to an AI agent when screens change, or connect Playwright to Chrome on Android over CDP.

| Start with | Command or URL |
| --- | --- |
| Local CLI | `npx lusor-ai` |
| Remote MCP | `https://mcp.lusor.ai/mcp` |
| Kits and App Skills | `npx skills add lusor-ai/lusor` |

- **Local Android CLI.** Run `npx lusor-ai` over Wi-Fi (`adb connect` or Wireless Debugging), USB `adb`, or an Android Emulator with no Mac and no Lusor account.
- **Local iPhone CLI.** Running `npx lusor-ai` locally on iPhone requires a Mac with Xcode to run the Lusor WebDriverAgent runner over an isolated tunnel (`--wda-url`), USB `iproxy`, or an iOS Simulator.
- **Personal iPhone pairing on iOS 27.** The TestFlight beta app pairs an iPhone over Wi-Fi without a computer and requires a Lusor account. On iOS 17 to 26, pair through Lusor for Mac.
- **Lusor Cloud Phones.** Hosted Cloud Android phones ($40/month per phone) need no local hardware and require a Lusor account and plan.
- **Opt-in local recordings.** Local CLI runs record video only when you pass `--record` and save `recording.mp4` and `steps.json` on your machine.
- **AndroidWorld benchmark.** The 9 November 2026 production Lusor build scored 116/116 on AndroidWorld on Mobilerun's grader and 114/116 on Google's original grader, with a 48.2 s median per task and $2.95 total model cost. See [AndroidWorld results](https://lusor.ai/benchmarks/androidworld). The open-source CLI and local runner in this repository have not been benchmarked.

[Docs](https://docs.lusor.ai) · [llms.txt](https://docs.lusor.ai/llms.txt) · [How Lusor compares](#how-lusor-compares)

Star this repository to follow new releases.

## Set up with your AI agent (1 prompt)

Paste this prompt into Claude Code, Codex, Cursor, ChatGPT, Grok, Hermes, OpenCode, or Pi:

```text
Set up Lusor for my iPhone or Android. Read https://lusor.ai/agent-onboarding/SKILL.md, help me connect my phone locally or through Lusor MCP, then verify the connection by reading one scre
