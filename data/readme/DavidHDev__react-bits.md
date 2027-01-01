Animated React components for websites people remember. 
   220+ free animated components and backgrounds for React. Tune them yourself, or hand them to your agent. 

      Documentation   ·
      Installation   ·
      MCP   ·
      Tools   ·
      Pro  

## What's inside

Every component has a live demo with controls, and comes in four flavors: JavaScript or TypeScript, styled with CSS or Tailwind.

| Category                                                   | Count | What you'll find                                                  |
| ---------------------------------------------------------- | ----: | ----------------------------------------------------------------- |
| [Text Animations](https://reactbits.dev/c/text-animations) |    33 | Split text, typewriters, rotating words and scroll reveals        |
| [Animations](https://reactbits.dev/c/animations)           |    39 | Cursor effects, hover interactions, borders and image effects     |
| [Components](https://reactbits.dev/c/components)           |    48 | Cards, navigation, carousels and galleries                        |
| [Micro](https://reactbits.dev/c/micro)                     |    34 | Buttons, toggles, indicators and other small interface details    |
| [Backgrounds](https://reactbits.dev/c/backgrounds)         |    67 | Gradients, particles, grids and shader effects for whole sections |

## React Bits Pro

**The UI Library for Humans and AI Agents.** React Bits stays free. Pro adds animated React components, marketing blocks, app UI and full templates for Next.js and Astro. Its MCP server lets your coding agent find, preview and install components. The Agent Kit includes design skills, page prompts and recipes.

> "Everything about this is next level." — [@shadcn](https://x.com/shadcn/status/1962854085587275932)
>
> "Paid once, and he keeps shipping updates. Easiest value I've gotten from any tool." — [@juandadotdev](https://x.com/juandadotdev/status/2082117331103162412)

Choose annual access or pay once for lifetime updates. You can edit the source and keep using the code in your projects either way. [Try the free Portfolio template and Terminal Dark skill](https://reactbits.dev/pro).

  &nbsp;

## Installation

Add any component with the [shadcn](https://ui.shadcn.com/) CLI. The suffix picks the flavor: `JS` or `TS`, then `CSS` or `TW`.

```bash
npx shadcn@latest add @react-bits/SplitText-TS-TW
```

Or with [jsrepo](https://jsrepo.dev):

```bash
npx jsrepo@latest add https://reactbits.dev/r/SplitText-TS-TW
```

Prefer to copy by hand? Open a component's Code tab, pick your flavor and paste the files into your project. The [installation guide](https://reactbits.dev/get-started/installation) covers both.

### Use it with your agent

React Bits works with the shadcn MCP server, so Claude Code, Cursor, Codex, VS Code and Antigravity can find and add components for you. Add the registry to your `components.json`:

```json
{
  "registries": {
    "@react-bits": "https://reactbits.d
