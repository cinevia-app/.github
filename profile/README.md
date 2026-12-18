<div align="center">

<a href="https://cinevia-app.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/wortmarke-dunkel.svg">
    <img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/wortmarke-hell.svg" height="88" alt="Cinevia">
  </picture>
</a>

### Your films belong to you.

Cinevia brings the films, Blu-rays and DVDs you own to Apple&nbsp;TV, iPhone, iPad and Mac, in full quality,
from a small server at home on a **Raspberry&nbsp;Pi or any Linux machine**.<br>
No account, no subscription, no tracking. Open source under Apache-2.0. Speaks MCP.

**Apps for Apple&nbsp;TV (tvOS&nbsp;18) · iPhone (iOS&nbsp;18) · iPad (iPadOS&nbsp;18) · Mac (macOS&nbsp;15)**

[Website](https://cinevia-app.github.io) · [Support](https://juergenkoller.software/en/cinevia/support/) ·
[Discussions](https://github.com/cinevia-app/cinevia/discussions) · [Deutsch](#deutsch)

<!-- APP-STORE-BADGE: ab 24.12.2026 einkommentieren (offizielles Apple-Badge, Link auf die App)
<a href="https://apps.apple.com/app/id6846833034"><img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/app-store-badge-en.svg" height="54" alt="Download on the App Store"></a>
APP-STORE-BADGE -->

<img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/geraete.jpg" width="820" alt="Cinevia on Apple TV, Mac, iPad and iPhone (demo mode, invented titles)">

</div>

### Three ways to start

| Way | How |
|---|---|
| **1 · Get the app** | Cinevia in the App Store: 4.99 €, one purchase for Apple TV, iPhone, iPad and Mac, no subscription. *Coming soon.* <!-- APP-STORE-LINK: https://apps.apple.com/app/id6846833034, ab 24.12.2026 eintragen --> Or [build it yourself](https://github.com/cinevia-app/cinevia-apple#build-it-yourself) with Xcode. |
| **2 · Install the server** | One script on Raspberry Pi OS, Debian or Ubuntu (arm64/amd64), or Docker: [quick start](https://github.com/cinevia-app/cinevia#quick-start). Step by step for people: [set up the server](https://juergenkoller.software/en/cinevia/support/#server), [pair a device](https://juergenkoller.software/en/cinevia/support/#koppeln). |
| **3 · Let your assistant do it** | `claude mcp add cinevia-setup -- npx -y github:cinevia-app/cinevia-setup`, then *"Install Cinevia on my Raspberry Pi."* [cinevia-setup](https://github.com/cinevia-app/cinevia-setup) checks, installs (dry run first) and pairs; the server itself speaks MCP ([how](https://github.com/cinevia-app/cinevia/blob/main/docs/mcp-getting-started.md)). Without an assistant everything works just the same. |

### Repositories

| | Repository | What | Made with |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/logo-64.png" width="28" alt=""> | [**cinevia-apple**](https://github.com/cinevia-app/cinevia-apple) | the apps for Apple TV (tvOS 18), iPhone (iOS 18), iPad (iPadOS 18) and Mac (macOS 15) | Swift · SwiftUI |
| <img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/logo-64.png" width="28" alt=""> | [**cinevia**](https://github.com/cinevia-app/cinevia) | the server for Raspberry Pi and Linux, the open protocol, MCP | Swift · Linux · Docker |
| <img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/logo-64.png" width="28" alt=""> | [**cinevia-setup**](https://github.com/cinevia-app/cinevia-setup) | local MCP server: your assistant explains, installs and pairs Cinevia | TypeScript · MCP |
| <img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/logo-64.png" width="28" alt=""> | [**cinevia-sichern**](https://github.com/cinevia-app/cinevia-sichern) | from the shelf to the archive: drives, backups, checks | guide |
| <img src="https://raw.githubusercontent.com/cinevia-app/.github/main/assets/logo-64.png" width="28" alt=""> | [**cinevia-app.github.io**](https://github.com/cinevia-app/cinevia-app.github.io) | the website [cinevia-app.github.io](https://cinevia-app.github.io) | HTML · CSS |

### Get involved

Bug reports, ideas and pull requests are welcome, from people and from people with assistants:
[contributing](https://github.com/cinevia-app/.github/blob/main/CONTRIBUTING.md) ·
[security](https://github.com/cinevia-app/.github/blob/main/SECURITY.md) ·
[code of conduct](https://github.com/cinevia-app/.github/blob/main/CODE_OF_CONDUCT.md).

---

### Deutsch

**Deine Filme gehören dir.** Cinevia spielt deine eigenen Filme, Blu-rays und DVDs in voller Qualität auf
**Apple TV (tvOS 18), iPhone (iOS 18), iPad (iPadOS 18) und Mac (macOS 15)**, von einem kleinen Server zu Hause
(Raspberry Pi oder Linux). Quelloffen, ohne Konto und Abo. Apps: [cinevia-apple](https://github.com/cinevia-app/cinevia-apple). Drei Wege: App aus dem App Store (folgt in Kürze) oder selbst bauen ·
[Server installieren](https://github.com/cinevia-app/cinevia/blob/main/docs/installation.md) ·
von deinem KI-Assistenten einrichten lassen ([cinevia-setup](https://github.com/cinevia-app/cinevia-setup)).
Hilfe: [Support-Seite](https://juergenkoller.software/cinevia/support/) · [Website](https://cinevia-app.github.io).

<sub>Made by [Jürgen Koller Software GmbH](https://juergenkoller.software). Screenshots from the app's demo mode, all titles invented.</sub>
