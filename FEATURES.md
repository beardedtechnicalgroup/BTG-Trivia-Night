# BTG Pub Trivia Night — Feature List

A comprehensive overview of every capability built into **BTG Pub Trivia Night** (`btg-trivia`).

---

## Live Event Hosting & Game Flow
- **Three Synchronized Interfaces**: Real-time Server-Sent Events (SSE) keep the Host Console (`/host`), Big-Screen Venue Display (`/display`), and all Player Phones (`/`) instantly in sync with zero polling overhead.
- **Room-Only 4-Character Game Code**: Automatically generated per event using non-ambiguous characters (no `0/O` or `1/I/L`), displayed exclusively on the linked Big-Screen Display so remote users outside the pub cannot join.
- **Late-Join Corner QR Code**: A compact QR code + game code remains in the bottom-right corner of the Big-Screen Display during active questions and reviews so late-arriving tables can join mid-game.
- **Round-Based Pacing**: Configurable `questionsPerRound` (default 25) prompts the host for a round review break while allowing flexible forward/backward question navigation at any time.
- **Animated "Take a Break" Mode**: One-click break screen across the big screen and all player phones ("Grab a refreshment, Get some food, Go out for some fresh air, Use the washroom") that locks answer edits while letting the host keep marking answers privately.
- **Final Review & Podium Ceremony**: Ending an event always routes through a Final Review step before revealing the Top 3 podium on every screen, followed by **New event, keep teams** or **New event, new teams**.
- **Team Management**: View live lobby roster, see real-time answer submission chips (with green highlights for automatic matches), and kick/remove teams if needed.

## Question Types & Smart Grading
- **Multiple Choice (MC)**: 2–4 choices labeled A–D with instant tap-to-answer on mobile and 100% automatic grading.
- **True or False (TF)**: Large mobile buttons with instant automatic grading.
- **Open-Ended**: Fuzzy normalization ignores capitalization, punctuation, diacritics/accents, and leading articles (`the`, `a`, `an`); supports multiple accepted alternate answers (`alt`) and flags near-spelling matches as **`close`** for host review.
- **"What Is This?" Picture & GIF Questions**: Upload photos (auto-resized to optimized JPEG) or animated GIFs (preserved intact up to ~3 MB) displayed simultaneously on the big screen and every player's phone.
- **One-Tap Marking & Overrides**: In Review mode, filter to "Needs a look" or view all answers, override any team's mark with `✓`, `✗`, or revert to `Auto`.
- **"I Don't Know" Skip Option**: Players can explicitly pass on a question while retaining the ability to change their mind until the host advances.
- **Live Player Round Reviews**: Teams see how many questions they got right, every missed question with their answer vs. the correct answer, and a collapsible list of correct answers (toggleable by the host with **Show/Hide answers to teams**).

## Question Bank, Randomizer & Pack Importer
- **5,000+ Built-In Questions**: Ships with a 100-question starter deck plus a ~4,900-question pub trivia pack spanning 16 categories (Geography, World Culture, Science & Space, Animals, History, Food & Drink, Music, Movies & TV, Sports, Literature, Art & Culture, Tech, Cars & Mechanics, Languages, Canada, Math) and 59+ picture questions.
- **Persistent Question Bank (`bank.json`)**: Every question created in the Host Console is saved permanently to the bank with usage counts and last-used timestamps.
- **Smart Deck Randomizer**: Build tonight's event by choosing exact counts per question type (MC, TF, Open-Ended, Picture), interleaving types evenly across rounds, preferring unused/less-recent questions, and preventing duplicate-fact collisions in the same night.
- **Question Pack Importer**: Import `.json`, `.btgpack`, or `.zip` packs directly from the Host Console (with automatic deduplication tracked in `packs-imported.json`).
- **In-App Question Editor**: Add, edit, search, filter by type, add to tonight's list, or delete questions directly from the browser.

## Security & Session Management
- **Host Console Authentication**: Password-protected host login with timing-safe comparison and session tokens (`x-host-token`), plus configurable password during installation or in Host Settings.
- **Linked Display Tokens**: `/display` requires an active display session token issued by **Open display window** on the Host Console.
- **Brute-Force Join Code Protection**: Automatic rate limiting pauses connections after excessive wrong game code attempts while recovering automatically.
- **Zero Answer Leakage**: Correct answers are stripped from all player and display payloads until the host explicitly reveals round reviews.

## BTG Licensing & Automatic Updates
- **Ed25519 Machine-Bound Licensing**: Offline-resilient signed lease verification (`licensing.js`) bound to machine HWID via `license.beardedtechnicalgroup.ca`, with background lease refresh and one-click **Deactivate This PC** in Settings.
- **Automatic Background Updates**: Built-in zero-dependency `AutoUpdater` (`autoUpdater.js`) polling `https://beardedtechnicalgroup.ca/downloads/Trivia/latest.yml` 8 seconds after startup and every 4 hours thereafter.
- **Cryptographic Integrity Verification**: Mandatory SHA-512 (base64) checksum validation before staging or installing any update.
- **Silent Inno Setup Upgrade & Relaunch**: Host Console displays current version, live update status, **Check for Updates**, download progress bar, and one-click **Install & Restart** via a silent PowerShell Inno Setup helper.

## Packaging & Deployment
- **Single-File Windows Executable**: Bundled with `esbuild` and compiled with `@yao-pkg/pkg` (Node 22 x64) with zero runtime dependencies.
- **Inno Setup 6 Installer (`BTG-Trivia-Setup.exe`)**: Modern wizard with first-run Host Password configuration, Start Menu shortcuts, Open Data Folder shortcut, and optional Desktop icon.
- **Automated Release Pipeline**: `npm run build` produces `BTG-Trivia.exe`, `BTG-Trivia-Setup.exe`, `latest.yml`, and IIS `web.config`, with `scripts/deploy-update.ps1` for verified IIS deployment.
