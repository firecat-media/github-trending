English |  简体中文  |  日本語  |  Русский  

    A real session: the file panel, a shell following a deploy log, and the assistant reading the same terminal.  

Motty is a desktop SSH client. The terminal, the SFTP panel, port forwards,
remote desktops and an AI assistant share one window, so a session does not
need a second app for files or a browser tab for a screen. A browser build also
runs from a Docker image, for a NAS, a headless server or any machine where you
would rather not install a desktop app.

The full documentation lives at  ; this file covers
the project, the packages and how to build it.

## Sponsors

      Infistar puts Claude, GPT, Gemini, Grok, DeepSeek and 200+ other models behind one key: official
      channels and 100% official models, down to 0.1% of list price, with a thousand routes switched
      automatically and the recommendation of 100+ top open-source projects. Motty users get ¥5 of credit
      by registering through this link; in Motty, choose “无限星河AI（Infistar）” under
      Settings → AI assistant → Add provider.
       Visit Infistar 

## Screenshots

## Why Motty?

        Hosts stay organised.  Groups, tags, colours and icons, importable from
      OpenSSH config, PuTTY, MobaXterm and twelve more. Passwords go to an
      AES-256-GCM vault; the key lives in the system secret store. 

        A session you can watch.  Split the pane, then read the host's
      CPU, memory, disk and network beside the shell that is using them. 

        Screens too, when you need them.  VNC and RDP connect, and both can
      ride an SSH host when the server only listens on its own loopback. 

        Tunnels you can see.  Local, remote, SOCKS5, HTTP CONNECT and
      remote SOCKS5 rules bind to loopback by default (a listen address is a per-device choice),
      are saved, and start when you say so. A tunnel
      stops with the SSH tab that owns it. 

**Keyboard first.** Tabs, splits, SFTP, forwarding and the assistant are
commands in the palette; the mouse is optional. **Mosh when the network
moves:** an SSH host can carry its terminal over Mosh, keeping the session
through Wi-Fi, hotspot and VPN changes and drawing slow-link typing before the
echo; [docs/mosh.md](docs/mosh.md) lists what such a session does not carry.
**Honest about limits:**
[docs/remote-desktop.md](docs/remote-desktop.md) lists what the VNC and RDP
implementations do not do, and the release notes say which platforms were
tested on real hardware. **No analytics.** By default, the desktop app checks
`dl.motty.page` for updates. You can turn off **Check automatically** under
**Settings > About**.

## Install

Download the package for your platform from the
[releases page](https://github.com/t8y2/motty/releases):

| Platform | Packages |
| --- | --- |
| macOS (arm64, amd64) | `.dmg`, `.zip` |
| Windows (amd64, arm64) | `.exe` installer, portable `.zip` (data kept in `motty-data` beside `motty.exe`) |
| Linux (amd64, arm64) | `.deb`, `.rpm`, `.tar.gz`, `.AppImage` 
