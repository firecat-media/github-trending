**🇺🇸 English** &nbsp;/&nbsp; [🇨🇳 简体中文](docs/readme/README_zh.md) &nbsp;/&nbsp; [🇷🇺 Русский](docs/readme/README_ru.md) &nbsp;/&nbsp; [🇮🇷 فارسی](docs/readme/README_fa.md)

 Arman VPN 

  Unofficial project.  Arman VPN is an independent project. It is not made, owned, sponsored, or endorsed by Mozilla, and is not affiliated with Mozilla in any way. See the  disclaimer . 

[ ](https://github.com/armanlife/arman-vpn-client/releases)
[ ](https://github.com/armanlife/arman-vpn-client/releases/latest)
[ ](LICENSE)
[ ](https://t.me/ArmanVPNClient)

## What is Arman VPN?

**Arman VPN** is a free, open-source VPN that works with a Firefox Account. It carries your internet traffic through Mozilla's servers, on **Fastly**'s infrastructure, over secure **HTTP/1.1, HTTP/2, and HTTP/3** tunnels.

For **Android, Windows, macOS, and Linux**; completely free, with no ads.

## 🚀 Main features

✈️ Cross-platform: Android, Windows, macOS, and Linux

📺 Android TV: works with the remote control

⭐ Very easy to use, with a simple interface

🆓 Free: 50 GB a month for every Firefox Account

🌐 Mozilla's servers: choose a country with a ping test, or let the app pick the best server

⚡ Fast, stable connections over HTTP/1.1, HTTP/2, and HTTP/3

🦊 Looks like Firefox: connections to Mozilla start with Firefox's own TLS fingerprint (uTLS)

🔀 Smart routing (split tunneling): choose the sites and apps that skip the VPN

🧱 If your network blocks the connection: TLS fragmentation, upstream SOCKS5 proxy, and a [relay server](docs/relay/README.md)

💾 Backup and import: your accounts and settings in one file, for another device or a server

⚙️ Advanced connection options: IPv4, IPv6, or dual-stack, and a custom MTU

🔒 Encrypted DNS (DNS over HTTPS)

🌍 15 languages, including English, Persian, Chinese, and Russian

🌙 Light and dark themes

🛡 Open source, secure, and community-driven

🔄 Automatic updates

## 📸 Screenshots

 &nbsp;&nbsp;
 &nbsp;&nbsp;

## 📥 Download

  System  Download  

  Android                   
  Android TV       
  Windows           
  macOS       
  Linux           

**Which file should I download?**

- **Android:** if you are not sure, take **Universal**; it installs on every phone. **ARMv8** is for most of today's phones and is smaller.
- **Windows:** **Setup** is a normal installer; **Portable** needs no install and runs from any folder.
- **Linux:** the app for a desktop; **Core** (not for a desktop) for a server, managed from a web panel.
- **A server, in Docker:** the core image from the same release tag. See [Docker](#docker).

## 💻 Install and update on Linux and macOS

> Windows and Android users don't need this section: take the installer from the "Download" table above.

```bash
curl -fsSL https://raw.githubusercontent.com/armanlife/arman-vpn-client/main/install.sh | bash
```

### 🌐 Web panel

For Linux servers, Arman VPN has a **web panel** that opens in any browser and has everything the app has: managing accounts and data, choosing a server and test
