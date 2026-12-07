Flectar Mail

     English  ·  Español  ·  Deutsch  ·
     Français  ·  Português (Brasil)  ·  Русский  ·
     हिन्दी  ·  العربية  ·  简体中文 

     Email, made fast again 
     Built from the ground up for speed. Flectar Mail delivers native performance, instant startup, and about 20 MB of private memory at idle. 

     Website  ·
     Report an issue  ·
     Contribute 

Flectar Mail is a lightweight, native home for your email, calendars, and
contacts. It is engineered to open instantly, stay responsive, and use a
fraction of the memory of a typical web-based mail client.

## ❓ Why Flectar Mail?

| Benefit | Details |
| --- | --- |
| **Fast from the first click** | A native interface and local-first data path get you to your inbox without waiting on a browser runtime. |
| **About 20 MB of private memory at idle** | About 105 MB counting its code and libraries, and a twelfth of Thunderbird's private memory with the same mailbox. See [Performance](#-performance). |
| **Everything in one place** | Move between mail, calendars, and contacts without stitching together separate apps. |
| **Offline by design** | Your mailbox and calendar are stored locally, so your synced data stays useful without a connection. |
| **Works with your accounts** | Gmail, Outlook and Microsoft 365, or standards-based IMAP, POP3, SMTP, JMAP, CalDAV, and CardDAV services. |
| **Privacy-conscious defaults** | Remote images are blocked until you allow them, so tracking pixels can't report when you read a message. |
| **Security by architecture** | Email is never opened in a WebView. A Rust-native pipeline renders its HTML and CSS without running email scripts, avoiding the embedded-browser attack surface. |
| **An experimental Rust renderer** | Rendering email without a browser engine is new territory. Complex messages may not render correctly yet while compatibility improves. |
| **Made for every screen** | Spacious and minimal desktop layouts share the same experience as the touch-friendly compact interface. |
| **Native and open source** | Built from the ground up with Rust, not a browser wrapped in a window, and released under the AGPLv3. |

## ⚡ Performance

| Idle, same mailbox | Private memory | Including code and libraries (PSS) | Renders email with |
| --- | ---: | ---: | --- |
| **Flectar Mail** | **19.6 – 19.8 MiB** | **101.6 – 101.8 MiB** | Blitz |
| Geary 46 | 126.1 – 126.2 MiB (+540%) | 309.6 – 311.4 MiB (+205%) | WebKitGTK |
| Evolution 3.56 | 191.0 – 192.2 MiB (+873%) | 395.0 – 395.9 MiB (+289%) | WebKitGTK |
| Thunderbird 159 | 244.1 – 248.1 MiB (+1,149%) | 424.4 – 427.1 MiB (+318%) | Gecko |
| Betterbird 153 | 243.9 – 247.8 MiB (+1,148%) | 411.9 – 419.7 MiB (+309%) | Gecko |
| Mailspring 1.26 | 311.4 – 314.9 MiB (+1,490%) | 551.1 – 551.7 MiB (+442%) | Chromium |
| Aerion 0.3.6 | 421.9 – 437.3 MiB (+2,081%) | 660.4 – 678.0 MiB (+558%) | WebKitGTK |

Measured on Linux with one IMAP account (860 messages), the inbox open and an
HTML newsletter displayed, 60 seco
