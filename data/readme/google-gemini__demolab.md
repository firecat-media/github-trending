# Gemini DemoLab

A library of creative, frontend, and experimental agent skills from the Gemini team.

## About

[Skills](https://agentskills.io/) are a lightweight, open technique for giving
your coding agent reusable craft, design direction, and workflow guidance right
when a task needs them - without bloating every prompt.

This repository hosts skills built and tested by the Gemini team for designing
and building standout apps, web interfaces, and interactive demos.

## Skills in this repo

| Skill | Description |
| :--- | :--- |
| [`deep-research`](skills/deep-research) | Conduct deep, multi-agent research on complex topics by spawning parallel subagents that independently search, verify primary sources, and synthesize cited reports. |
| [`gemini-frontend-design`](skills/gemini-frontend-design) | Design and build polished websites and web apps tailored to the brief. Covers opening screen format, layout, color, typography, custom imagery, copy, and motion when creating or redesigning web interfaces. |
| [`nano-banana-parallax`](skills/nano-banana-parallax) | Build scroll-driven 4K multi-plane 2.5D parallax storytelling websites using Gemini Nano Banana 3's native transparency, a Node.js + sharp RGBA pipeline, and Playwright pixel-contrast QA. |
| [`research-visuals`](skills/research-visuals) | Companion to `deep-research` that turns verified evidence into subtractive charts, diagrams, hardware cutaways, editorial or science illustrations, and maps using HTML/SVG and Gemini Nano Banana 3, keeping tables native. |

### Performance

- **`deep-research`**: Orchestrates parallel subagents to investigate complex
  topics, verify primary sources, and synthesize cited reports. Tested across
  hundreds of blind evaluations with Gemini 4 models, judges preferred the
  output generated with this skill more than 90% of the time.
- **`gemini-frontend-design`**: Every model has its own unique design quirks;
  this skill has been drafted to get the best out of Gemini 4 models for
  frontend design. Our evaluations found that users prefer frontend designs
  generated with this skill over frontend designs with no skills 67% of the
  time, and 75% of the time against popular third-party frontend design skills.
- **`nano-banana-parallax`**: Built for Gemini Nano Banana 3, the first Nano
  Banana model with native image transparency. Tested extensively for layout
  consistency, unobstructed subjects, WCAG contrast, and automated Playwright
  QA. Focuses on photography-driven storytelling sites by default; if needed,
  ask your agent to build out extra pages like checkout flows.
- **`research-visuals`**: Companion skill to `deep-research` pairing standalone
  HTML/SVG renders with Gemini Nano Banana 3 (including native transparent
  cutouts for labeled hardware and anatomy diagrams). In a 40-topic blind
  multimodal AI-judge evaluation with Gemini 4 models, pairing `deep-research`
  with `research-visuals` beat `deep-research` alone with rendered Mermaid
  diagr
