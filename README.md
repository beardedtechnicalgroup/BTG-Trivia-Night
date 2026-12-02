# BTG Pub Trivia Night

[![Version](https://img.shields.io/badge/version-1.0.0-b27eff?style=for-the-badge)](https://beardedtechnicalgroup.ca)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows)](https://beardedtechnicalgroup.ca)
[![Runtime](https://img.shields.io/badge/runtime-Standalone%20Node.js%2022-339933?style=for-the-badge&logo=node.js)](https://nodejs.org)
[![License](https://img.shields.io/badge/licensing-BTG%20Ed25519%20Lease-7fd49b?style=for-the-badge)](https://license.beardedtechnicalgroup.ca)
[![Auto-Update](https://img.shields.io/badge/updates-BTG%20IIS%20Auto--Update-blueviolet?style=for-the-badge)](https://beardedtechnicalgroup.ca/downloads/Trivia/latest.yml)

**BTG Pub Trivia Night** (`btg-trivia`) is a self-hosted, real-time multiplayer trivia platform built for pubs, bars, DJs, breweries, and live event hosts. Packaged as a single zero-dependency Windows executable (`BTG-Trivia.exe`), it powers three synchronized browser interfaces over Server-Sent Events (SSE): a **Host Console**, a **Big-Screen Venue Display**, and a **Mobile Player Web App**—with zero app downloads required for players.

---

## Screenshot Gallery

### Host Dashboard (Lobby & Question Bank Randomizer)
![Host Dashboard](screenshots/host-dashboard.png)

### Host Question Control & Live Team Answers
![Host Question Control](screenshots/host-question-control.png)

### Big-Screen Venue Display — Live Question & Corner Join QR
![Big-Screen Display Question](screenshots/display-question.png)

### Big-Screen Venue Display — Live Standings Leaderboard
![Big-Screen Display Leaderboard](screenshots/display-leaderboard.png)

### Player Mobile Experience (430×844)
<p align="center">
  <img src="screenshots/player-mobile.png" alt="Player Mobile Screen" width="320" />
</p>

---

## Architecture: Host, Display & Player

BTG Pub Trivia Night runs as a lightweight local HTTP + Server-Sent Events (SSE) server with built-in Node.js modules only:

| Role | Route | Purpose |
| :--- | :--- | :--- |
| **Host Console** | `/host` | Password-protected control center for managing teams, randomizing tonight's deck from the 5,000+ question bank, advancing questions, reviewing/marking open-ended answers, taking breaks, importing question packs, and managing licensing & software updates. |
| **Big-Screen Display** | `/display?t=<token>` | Linked from the Host Console via **Open display window** and dragged to a TV/projector (`F11`). Displays the lobby QR code + rotating 4-character **Game Code**, live questions & multiple-choice grids, animated **Take a break** screens, live leaderboards, and the final podium. |
| **Player Mobile App** | `/` | Mobile-first web app where each table scans the QR code, enters the room-only 4-character game code, creates a team, submits answers (multiple choice, true/false, open-ended, or picture guesses), and reviews missed questions at the end of each round. |

> **Anti-Remote Security:** The 4-character Game Code is displayed **only** on the linked Big-Screen Display (never on `/host` or in the QR payload) and resets every new event, preventing remote users outside the venue from joining.

---

## Installation (Windows Installer)

1. Download and run **`BTG-Trivia-Setup.exe`** (Inno Setup 6 single-file installer).
2. During setup, set your **Host Console Password** (stored securely in `%APPDATA%\BeardedTechnicalGroup\btg-trivia\data\config.json`).
3. Launch **BTG Pub Trivia** from the Start Menu or Desktop shortcut.
4. On first launch, your browser opens `/activate` to activate your PC with your **BTG License Key**.
5. Once activated, log in at `http://localhost:3000/host` (or your configured public/LAN URL) and click **Open display window** to launch the TV screen.

### Hosting for a Pub Venue
- Set `publicUrl` in **Host → Settings** (e.g., `http://entertainme.onthewifi.com:3000` or your tunnel URL) so the QR code automatically points players to your venue address.
- Forward TCP port `3000` (or use a reverse tunnel) and allow `BTG-Trivia.exe` through Windows Defender Firewall.
- All mutable data (`config.json`, `questions.json`, `bank.json`, `packs-imported.json`, `images/`) lives in `%APPDATA%\BeardedTechnicalGroup\btg-trivia\data`.

---

## BTG Ed25519 Licensing & Automatic Updates

### Ed25519 Machine-Bound Licensing
- Protected by BTG's offline-capable **Ed25519 signed lease** system (`licensing.js`) bound to your machine's hardware ID (HWID) via `https://license.beardedtechnicalgroup.ca`.
- Product ID: **`btg-trivia`**.
- Includes background lease refresh and one-click **Deactivate This PC** in **Host → Settings** when migrating to a new laptop.

### Automatic Background Updates (BTG IIS Standard)
- Built-in zero-dependency `AutoUpdater` (`autoUpdater.js`) checks `https://beardedtechnicalgroup.ca/downloads/Trivia/latest.yml` **8 seconds after startup** (in packaged builds or when `BTG_TRIVIA_FORCE_AUTO_UPDATE=1`) and every **4 hours** thereafter.
- Downloads newer installers in the background to `%APPDATA%\BeardedTechnicalGroup\btg-trivia\updates` with live progress tracking.
- Enforces **SHA-512 (base64)** cryptographic integrity verification before staging or installing.
- Host Console (**Settings → Software Updates** and top status banner) provides live version display, **Check for Updates**, download progress bar, and one-click **Install & Restart** (via a silent Inno Setup PowerShell helper that waits for `BTG-Trivia.exe` to exit, upgrades silently, and relaunches).

---

## Building From Source

### Prerequisites
- **Node.js 22+**
- **Inno Setup 6** installed at `C:\Program Files (x86)\Inno Setup 6\ISCC.exe`

### Commands

```bash
# Install build dependencies (esbuild + @yao-pkg/pkg)
npm install

# Run the development server
npm start

# Run automated auto-updater unit & lifecycle tests
npm run test:updater

# Full production build: esbuild bundle -> pkg exe -> Inno Setup installer -> latest.yml + web.config
npm run build
```

### Build Outputs (`dist/`)
- `dist/BTG-Trivia.exe` — Standalone Windows x64 executable with embedded web assets & 5,000+ question pack
- `dist/BTG-Trivia-Setup.exe` — Single-file Inno Setup 6 Windows installer
- `dist/latest.yml` — BTG IIS / `electron-updater` compatible YAML manifest with SHA-512 checksum
- `dist/web.config` — IIS MIME type & `no-cache` configuration for `latest.yml`

To publish a release to the BTG IIS download server:
```powershell
powershell -ExecutionPolicy Bypass -File scripts\deploy-update.ps1
```

See [FEATURES.md](FEATURES.md) for the complete categorized feature reference.

---

<p align="center">
  <strong>Bearded Technical Group</strong> · <a href="https://beardedtechnicalgroup.ca">beardedtechnicalgroup.ca</a><br/>
  Built for live venues, DJs, and unforgettable trivia nights.
</p>
