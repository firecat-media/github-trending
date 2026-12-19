Watch with sound   · 60 seconds · 1080p60 ·
   Captions  ·
   Credits 

**Cinetic v3** is a motion design skill for coding agents. Give your agent a brief for a launch, a feature demo, a product update or an explainer. Cinetic Studio helps it write the script, animate the artwork, cut to music and check the export. You get the film **and the code to change it**.

This one-minute showcase was made with Studio. The clips are examples of films you can make.

   Install Studio  ·
   Try the edit  ·
   Study the cut  ·
   Field guide 

## Install Studio

Choose one installation method. For the standalone skill, run this in your terminal.

```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

Or copy [`skills/cinetic-studio`](skills/cinetic-studio) into your agent’s skills directory. The [v3 download](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0) contains the same folder as a ZIP and a `.skill` file. Pick one. Keep the folder name and contents intact.

### Codex and Claude Code plugins

Both plugins include Studio and the [Cinetic 2 Remotion kit](docs/setup.md). For new films, ask your agent to use Cinetic Studio. Existing projects can continue using `cinetic`.

**Codex CLI** · Run these commands in your terminal.

```sh
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

**Claude Code** · Run these commands one at a time inside Claude Code.

```text
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

### Rendering locally

**Tools** · The direction guides work with your renderer. The bundled local tools use Python 3.10+ and FFmpeg with libx264 and ffprobe. For the full set, run this in the film project’s Python environment.

```sh
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```

[Setup details and first commands](docs/studio.md#start-small) · [Read the skill](skills/cinetic-studio/SKILL.md) · [Using your own renderer](skills/cinetic-studio/references/tools.md) · [What’s new](CHANGELOG.md)

## Inside the launch film

**Change one word at 00:46.** In [the Jump example](examples/jump), change `ink = "Cobalt"` to `ink = "Coral"`. Render a single frame to check the palette, then watch the word jump and scatter ink across the page.

**See how the cut works.** [Follow the edit map](examples/launch) to rehearse the copy, inspect a handoff frame by frame or listen for the moment the drawing hits the paper. For a seamless animation, try [the four-second loop](examples/loop).

## Try a brief

> Use $cinetic-studio to make a 20-second feature film for our translator. Show how the same invitation changes when you write to a friend instead of a new client. Deliver the movie with music, sound effects, credits and editable source.

A good cut can leave “Zeit?” still while “Haben Sie” becomes “Hast du”. The viewer sees formal German become familiar in one glance. The product only needs to open long enough to show how to change the tone.

> Use $cinetic-s
