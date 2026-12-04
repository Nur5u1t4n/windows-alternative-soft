# Research log

## 2026-12-05 — Initial catalog structure

- Created the repository structure and 16 category files.
- Added an initial candidate list based on the research conversation.
- This first pass is a **curation draft**, not a complete legal, security or compatibility audit.
- License and pricing claims marked "Needs verification" must be checked against current upstream sources before being treated as definitive.
- Dynamic facts (latest release, recent commits, Windows 11 support) should be checked again at the time of publication.

## 2026-12-05 — Vealo – Clean Desktop

- Identified the project from its [Steam store page](https://store.steampowered.com/app/4940750/Vealo_Clean_Desktop/) and [official help center](https://vealo.app/help/).
- Confirmed it is a Windows 10/11 desktop customization app with an icon panel/search, themes, wallpapers (including video), widgets, visual effects, cursors, profiles, multi-monitor support and RGB integrations.
- Steam lists the base app as free and Vealo Pro as a separate one-time DLC purchase ($2.99 USD at the time checked). Price and regional availability may change.
- No public source repository or open-source license is listed on the Steam page; catalog it as proprietary unless the developer publishes contrary licensing information.
- Developer help describes startup settings and log locations. Privacy claims should be checked against the linked privacy policy before making stronger statements.

## 2026-12-05 — Handy

- Verified the project through its [official GitHub repository](https://github.com/cjpais/Handy) and [project website](https://handy.computer/).
- Confirmed it is free, MIT-licensed, cross-platform (Windows, macOS and Linux), and designed for fully offline speech-to-text.
- The app uses a configurable keyboard shortcut and inserts the transcription into the active text field. Recognition supports Whisper models and Parakeet V3; model availability and hardware acceleration depend on the selected model and system.
- Note: the Handy name, logo and brand assets are not covered by the software's open-source license.

## Research policy

For licenses, prioritize the repository's LICENSE/COPYING file and official licensing documentation. For pricing, use the vendor's current pricing page. For maintenance, inspect releases and meaningful commits rather than relying only on stars or issue counts.

## 2026-12-05 — Installed-software inventory review

- Compared the user's Windows installed-app inventory with the existing catalog and added missing relevant applications: AIMP, Brave, Oracle VirtualBox, PowerShell 7, Telegram Desktop, GitHub CLI, GitHub Copilot CLI, bat, delta, eza, fd, fzf, jq, ripgrep, zoxide, Visual Studio Code, Visual Studio Community, Claude Desktop, LM Studio, Ollama, Kiro CLI, T3 Code and TRAE.
- Added dedicated browser and AI/local-model categories and mirrored the entries in Russian.
- Checked upstream sources for project purpose, supported Windows versions where stated, and license model. T3 Code's current application licensing remains marked for verification.
- Did not add system runtimes, language toolchains, fonts, drivers, bundled Windows components, games or unclear internal dependencies as standalone catalog applications (for example Node.js, Python, Rustup, JetBrainsMono Nerd Font, DeepSeek Harness and Steam games).
- Some CLI utilities are developer-oriented rather than general desktop apps; they are included because they are useful standalone Windows tools and are present in the inventory.
