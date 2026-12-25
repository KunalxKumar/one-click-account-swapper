# One-Click Account Swapper

A local-first, zero-backend **Chrome Extension (Manifest V3)** that captures, encrypts, and switches between multiple website accounts with a single click or keyboard shortcut.

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6)
![Next.js](https://img.shields.io/badge/Next.js-16-000000)
![Manifest](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4)

---

## Architecture

```mermaid
flowchart LR
  UI["Next.js Popup UI (src/app/)"] -->|"Zustand state + Web Crypto"| CRYPTO["AES-GCM-256 + PBKDF2-SHA-256 (src/lib/crypto.ts)"]
  CRYPTO -->|"Encrypted payloads"| LOCAL["chrome.storage.local"]
  UI -->|"Master password (RAM only)"| RAM["chrome.storage.session"]
  UI -->|"Swap message / Alt+Shift+Right"| BG["Background Service Worker (src/background/index.ts)"]
  BG -->|"Read / clear / restore cookies"| COOKIES["chrome.cookies API"]
```

---

## Screenshots

| All Accounts Dashboard | Active Session Swap | Session Inspector |
| :---: | :---: | :---: |
| ![One-Click Account Swapper dashboard showing saved multi-platform accounts](assets/dashboard_all_accounts.png) | ![Active session swap confirmation view in the extension popup](assets/active_session_swap.png) | ![Session inspector displaying captured encrypted cookie metadata](assets/session_inspector.png) |

---

## Supported Platforms

Configured in `public/manifest.json` across **15 host patterns**:

`ChatGPT` · `Claude` · `Gemini` · `Google` · `GitHub` · `Discord` · `Slack` · `Notion` · `Figma` · `Reddit` · `X / Twitter` · `Facebook` · `Instagram` · `LinkedIn`

---

## Security Architecture

- **Zero External Servers:** All capture, encryption, storage, and cookie rotation execute locally inside the extension.
- **AES-GCM-256 Encryption:** Session snapshots are encrypted using the native **Web Crypto API** (`AES-GCM`, 256-bit) with a fresh random **16-byte salt** and **12-byte IV** per payload (`src/lib/crypto.ts`).
- **PBKDF2 Key Derivation:** Keys are derived on demand from your Master Password using **PBKDF2-SHA-256** (`100,000` iterations) as non-extractable `CryptoKey` objects.
- **RAM-Only Master Password:** Cached strictly in volatile `chrome.storage.session` RAM for the active browser session and never persisted to disk.

---

## Getting Started

### Prerequisites
- Node.js 20+ and npm

### Build & Package

```bash
npm install
npm run build
```

`npm run build` executes the custom MV3 build pipeline:
1. `scripts/generate-icons.js` — Generates `16px`, `32px`, `48px`, and `128px` icons in `public/icons/`.
2. `scripts/build-background.js` — Bundles `src/background/index.ts` into `public/background.js` with `esbuild`.
3. `next build` — Exports the static Next.js UI into `out/`.
4. `scripts/post-build.js` — Extracts inline hydration `<script>` tags for strict MV3 CSP compliance, removes `_not-found` artifacts, renames `_next/` to `next_assets/` (rewriting references across HTML/JS/CSS/JSON), and copies `manifest.json`, `icons/`, and `background.js` into `out/`.

To create a distributable archive (`dist/one-click-account-swapper.zip`):

```bash
npm run package
```

### Load in Chrome / Edge / Brave

1. Open `chrome://extensions/` (or `edge://extensions/`).
2. Enable **Developer mode** in the top-right.
3. Click **Load unpacked** and select the generated **`out/`** folder.
4. Use **`Alt+Shift+Right`** anywhere in the browser to cycle to the next pinned account for the active domain.
