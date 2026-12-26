# LinkedIn Marketing Skills for Claude Code and Codex

**Claude skills for LinkedIn.** 12 Claude Code and Codex skills that write LinkedIn posts, comments, and replies in your voice. They draft content, strip AI tells, and wait for your approval before anything gets published. No coding required.

> **On another platform too?** The same team ships matching marketing skill bundles for [X (Twitter)](https://github.com/sergebulaev/x-skills) · [Instagram](https://github.com/sergebulaev/instagram-skills) · [YouTube](https://github.com/sergebulaev/youtube-skills) · [TikTok](https://github.com/sergebulaev/tiktok-skills) · [Threads](https://github.com/sergebulaev/threads-skills) · [Facebook](https://github.com/sergebulaev/facebook-skills). Same voice engine, same approve-before-publish flow.

## Install

Pick whichever way you use Claude Code or Codex:

### Codex CLI

```bash
codex plugin marketplace add sergebulaev/linkedin-skills
codex plugin add linkedin-skills@linkedin-skills
```

To test a local clone before publishing changes:

```bash
git clone https://github.com/sergebulaev/linkedin-skills.git
cd linkedin-skills
codex plugin marketplace add .
codex plugin add linkedin-skills@linkedin-skills
```

### claude.ai (web)

1. Open [claude.ai](https://claude.ai) and click **Customize** in the sidebar
2. Open the **Plugins** tab
3. Click **Add**
4. Choose **Add marketplace** → **Add from a repository**
5. Paste `sergebulaev/linkedin-skills` there and sync
6. Find the plugin under **Discover**, then click **Add**
7. Done. The skills activate automatically when you ask about LinkedIn.

> Note: Skills/Plugins require a paid Claude plan (Pro, Max, Team, or Enterprise) with code execution enabled.

### Claude Desktop (Mac / Windows)

1. Open Claude Desktop
2. Click **Customize** in the left sidebar, then open the **Plugins** tab
3. Click the **Add** dropdown at the top right and choose **Add marketplace**
4. Select **Add from a repository**, paste `sergebulaev/linkedin-skills`, and sync
5. Switch to the **Discover** tab and find the plugin in the list
6. Click the **+** on the plugin card to install it
7. Switch back to **Yours** to confirm it is listed and enabled
8. Done. Start a new conversation and ask Claude to write a LinkedIn post.

> The tab switch in steps 5 and 7 is the part that trips people: syncing a marketplace puts the plugin in the catalog (**Discover**), not in your installed list (**Yours**). The **+** in step 6 sits on the plugin card itself, not beside a section heading.

### OpenClaw

1. Open your OpenClaw working directory
2. Clone the skills into it:
   ```bash
   git clone https://github.com/sergebulaev/linkedin-skills.git
   ```
3. In OpenClaw settings, add this to your system prompt:
   ```
   You have LinkedIn marketing skills in ./linkedin-skills/.
   For any LinkedIn task, read the relevant skills/*/SKILL.md first.
   Use lib/url_parser.py for URL parsing,
       lib/apify_client.py for reading posts / comments / engagers,
       l
