# Welcome to the Bindarr Wiki

**Bindarr** is an open-source, self-hosted collection manager designed specifically for **Pokémon** and **Magic: The Gathering (MTG)** trading card games. It bridges the gap between your physical card collection and digital tracking.

---

## 🚀 Quick Navigation

| Getting Started | Deployment & Setup | Core Features |
| :--- | :--- | :--- |
| 📖 [Getting Started](Getting-Started) | 🐳 [Docker Installation](Installation-Docker) | 📷 [Card Scanning & Computer Vision](Card-Scanning-and-Computer-Vision) |
| 🔍 [Troubleshooting & FAQ](Troubleshooting-and-FAQ) | 💻 [Bare Metal & Binaries](Installation-Bare-Metal) | 📁 [Physical Storage & Binders](Physical-Storage-and-Binders) |
| 🌐 [Live Demo](https://thenotoriousjeremy.github.io/bindarr/) | 🔒 [Reverse Proxy & HTTPS](Reverse-Proxy-and-HTTPS) | 🃏 [Deck Builder & Checkout](Deck-Builder-and-Checkout) |

| Advanced & Management | Integration & Ecosystem | Project Information |
| :--- | :--- | :--- |
| 💰 [Pricing & Graded Slabs](Pricing-and-Graded-Slabs) | 🔌 [REST API Reference](API-Reference) | 🌍 [Localization & Languages](Localization-and-Languages) |
| 👥 [User Management & Security](User-Management-and-Security) | 📱 [Mobile Apps (iOS / Android)](Mobile-Apps) | 🛠️ [Development & Architecture](https://github.com/thenotoriousJeremy/bindarr/blob/main/PROJECT.md) |
| 💾 [Backup & Restore](Backup-and-Restore) | 🐙 [GitHub Repository](https://github.com/thenotoriousJeremy/bindarr) | 📦 [Releases](https://github.com/thenotoriousJeremy/bindarr/releases) |

---

## ✨ Key Features

- **⚡ Instant Visual Card Identification**: Point your phone camera at a physical card to identify it without manual typing or OCR. Powered by in-browser ONNX corner detection (*Cornelius*) and server-side visual embedding (*Milo*).
- **📖 Physical Storage & Binder Management**: Track physical location down to binder pages, 9-pocket grids (slots 1–9), or multi-row card boxes. Features page-flip binder visuals and drag-and-drop filing.
- **🃏 Deck Checkout & Return Workflow**: Reserve a deck's physical cards from your collection. Generates an interactive checklist showing exactly which binder page and slot to pull each card from, and routes them back into place upon return.
- **📈 Comprehensive Valuation & History**: Track collection net worth over time with 7-day and 30-day trends, set completion meters, and rarity/type distribution breakdowns.
- **💎 Graded Slab Tracking**: Record grader (PSA, BGS, CGC), grade, cert number, and custom slab valuations. Integrated PSA cert verification and historical eBay slab sales lookup via PokemonPriceTracker.
- **🌐 11 Card Languages & Printings**: Fully search, scan, and record cards in English, Japanese, French, German, Spanish, Italian, Portuguese, Korean, Russian, Simplified Chinese, and Traditional Chinese.
- **🔒 Multi-User & Self-Hosted**: SQLite-backed local single database with password auth, role management, read-only external API tokens, and optional public read-only collection share links.
- **📱 Responsive Web & Native Apps**: Built with React + Vite, packaged for native mobile via Capacitor (Android `.apk` and iOS TestFlight).

---

## 🛠️ How to Use This Wiki

- If you are installing Bindarr for the first time, follow the **[Getting Started](Getting-Started)** guide.
- For production Docker deployments with reverse proxies, see **[Docker Installation](Installation-Docker)** and **[Reverse Proxy & HTTPS](Reverse-Proxy-and-HTTPS)**.
- If you run into issues with camera permissions or scanning, consult **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)**.
