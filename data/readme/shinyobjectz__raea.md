raea 

  Render Anything Engine   (for Anyone)  

  Tell your AI what to make. Videos, motion graphics, 3D and games, written as React and TypeScript 
  (the code your AI already writes) and rendered on your own GPU.

   raea.io  ·
   Made in raea  ·
   Why raea  ·
   Docs  ·
   Releases 

---

> raea releases experimentally and often, so the newest release is always on
> [Releases](https://github.com/shinyobjectz/raea/releases). The app is unstable for now, especially on Linux and
> Windows: expect rough edges, and tell us what you hit in an [issue](https://github.com/shinyobjectz/raea/issues), or
> from your agent with `raea bug`.

## The app

The raea app is where you make video, 3D and games with your AI. You ask in a chat; your own AI (Claude, ChatGPT, Kimi
or a local model) writes the raea code and renders it; what it makes lands in the project's feed, where you watch it,
scrub it, mark it up and send it back with notes. Download it from [raea.io](https://raea.io) for the Mac, Windows or
Linux. It tells you when a new version is out; on the Mac it updates itself.

New to the app? **[Watch the tutorial](https://media.raea.io/#goose-learns-raea)** (5:50).

What the app does now:

- **The chat comes first** (0.1.5): your projects in a rail, the conversation in the middle, and `/goal` to keep an
  agent going until a condition you set holds.
- **A timeline you edit by hand** (0.1.4): trim, split and move clips, speed curves, freeze frames and keys, the way
  CapCut works, under every film, sound and scene.
- **Scenes you walk around in** (0.1.3): your agent posts a 3D scene and you walk through it, pin comments in it and
  move its parts by hand; every change is written into the scene's own code.
- **Index** (0.1.5): your folders, drives and Apple Photos made searchable by what's in them, on your Mac. On an M5 Pro,
  10,000 pictures were searchable in under a minute.
- **Review** (0.1.6): each project has a Review tab, every comment you leave reaches the agent, and export is one
  window.
- **Lighter** (0.1.6): the window gives back memory it's finished with and rests when nothing changes, 34% less CPU
  at rest.

The app and the engine are free. Pro adds cloud storage, search across your computers and publishing; Team puts up to
five people on one plan ([pricing](https://raea.io/pricing/)). Each release's notes are on the
[releases page](https://github.com/shinyobjectz/raea/releases).

## Install

```sh
curl -fsSL https://raea.io/install | sh
```

The installer puts the `raea` command under `~/.raea`, links it into `~/.local/bin`, and adds raea's agent skills to
`~/.claude/skills`, so Claude Code (or any agent that reads that folder) knows how to write, render and check raea
work. Run it again to update. The engine is free and needs no account. Tarballs and checksums are on the
[releases page](https://github.com/shinyobjectz/raea/releases).

Linux release builds also package an x86_64 AppImage of the engine command and
attach it and its SHA256
