# ChatBarSide for OpenCode

**The OpenCode sidebar for VS Code, Cursor, Windsurf, VSCodium & Antigravity — always at your side.**

Chat with OpenCode inside your editor sidebar, send selected code in one click, and keep your editor theme. ChatBarSide is BYOK (bring your own key): your sessions, models, providers and history stay in OpenCode — ChatBarSide adds no AI credits of its own.

> **Early Access:** This extension is in early access. PRO features will ship together with accounts/subscriptions (licensing via Dodo Payments is planned; pricing to be decided). Until then, the free daily limit is enforced locally and is configurable via the `chatbarside.freeDailyLimit` setting (default 50 messages/day, `0` = unlimited).

## Screenshots

| First-run install gate — ChatBarSide detects the missing OpenCode CLI and shows the install command | Native chat — WhatsApp-style bubbles, model & agent pickers |
|---|---|
| <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/gate.png" width="420" alt="ChatBarSide first-run gate: OpenCode CLI not installed, install command with copy button, open-terminal shortcut and verify action"> | <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/chat.png" width="420" alt="ChatBarSide native chat in the VS Code sidebar with conversation list, highlighted code answers and composer"> |

| Connected — now choose your working folder (step 2 of first install) |
|---|
| <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/choose-folder.png" width="420" alt="ChatBarSide connected to OpenCode, prompting to open a project folder so new conversations are filed under it"> |

| Connection panel — service URL, mode, workspace, CLI version, providers | Diagnostics logs view | Slash commands palette |
|---|---|---|
| <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/connection.png" width="300" alt="ChatBarSide connection panel showing service status, workspace and providers"> | <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/logs.png" width="300" alt="ChatBarSide built-in logs view with filter, copy, download and clear actions"> | <img src="https://raw.githubusercontent.com/EvekProducoes/chatbarside-for-opencode/main/docs/screenshots/slash-commands.png" width="300" alt="ChatBarSide slash command palette in the composer, e.g. /redo and /review"> |

## Features

- Native OpenCode chat in the sidebar: streaming answers, reasoning and tool calls, permission approval cards, attachments (images/files), Enter-to-send new conversations
- **Guided first install**: detects a missing OpenCode CLI and recommends the right install command, connects to the OpenCode background service automatically, then asks you to choose your working folder
- **One-click login**: ChatBarSide authenticates automatically on first connection — no pairing screen
- Send selected code with one click (Ctrl+Alt+S); full model catalog picker with search, favorites and provider groups; agent picker (Build/Plan/custom agents) and editable agent modes (Ask, Code, Debug, Plan, Orchestrator)
- Slash commands palette (`/`) and `@file` mentions — type `@` to attach a workspace file without leaving the keyboard; per-conversation drafts, pin/archive/rename/tags, search across all conversations, Markdown/JSON export, fork & revert message actions
- Editor theme integration (auto/dark/light) and interface in EN + PT-BR
- Restart / open server in browser, built-in diagnostics Logs view, connection panel with copyable diagnostics

PRO features (advanced context, unlimited history, diff, HTML/PDF export, unlimited templates) are **not available yet** — they are on the roadmap.

## Install

- VS Code: via the Marketplace (when published)
- Cursor / Windsurf / Antigravity / VSCodium: via Open VSX
- Manual VSIX: `code --install-extension chatbarside-for-opencode-x.x.x.vsix`

## Requirements

- A **desktop** editor (VS Code ^1.85.0, Cursor, Windsurf, Antigravity, VSCodium...). VS Code Web (github.dev / vscode.dev) is not supported — the OpenCode CLI cannot run in the browser
- OpenCode CLI v2 installed and on PATH (`opencode`); v1 installs fall back to a standalone server
- An open workspace folder to file new conversations under your project (service mode connects without one — ChatBarSide prompts you to open a folder right after connecting)

## Quick start

1. Install OpenCode (`npm install -g @opencode/cli`, the current v2 package — the legacy `opencode-ai` npm package is still v1) and sign in to your model providers once: `opencode auth login`.
2. Install ChatBarSide for OpenCode and click its icon in the Activity Bar.
3. The panel connects, authenticates and opens your OpenCode chat automatically — just send a message.

## Free vs PRO

| | Free | PRO (coming soon) |
|---|---|---|
| OpenCode in sidebar | ✓ | ✓ |
| Send selection | ✓ | ✓ |
| Editor theme | ✓ | ✓ |
| Messages/day | 50 (once accounts launch) | Unlimited |
| Local history | 7 days | Unlimited |
| Export | Markdown | HTML/PDF |
| Advanced context | — | ✓ |
| Unlimited templates | — | ✓ |
| Diff | — | ✓ |

## Privacy

ChatBarSide does not collect source code, prompts, or responses. Only future operational data (email, subscription, counters). AI usage is BYOK (bring your own key). Payments via Dodo Payments (planned, with accounts/subscriptions).

## Languages

Interface defaults to English; PT-BR can be switched. Chat language depends on OpenCode/model.

## FAQ

**How do I use OpenCode in the VS Code sidebar?** Install ChatBarSide, open the Activity Bar icon, and chat in the embedded OpenCode Web panel.

**Does ChatBarSide include AI credits?** No. ChatBarSide is BYOK — AI usage is provided by your own OpenCode/model provider.

**What does the Free plan include?** OpenCode in the sidebar, send selection, editor theme, 50 messages/day (once accounts launch), 7-day local history, Markdown export.

**Which editors are supported?** VS Code, Cursor, Windsurf, Antigravity and VSCodium — any desktop VS Code-compatible editor (install via the Marketplace/Open VSX, or manually from the VSIX).

**Does ChatBarSide collect my code or prompts?** No.

**Can I use it in Portuguese?** Yes.

## Support & links

- Issues: https://github.com/DevEMFranco/chatbarside-for-opencode/issues
- Discussions: https://github.com/DevEMFranco/chatbarside-for-opencode/discussions
- Legal docs: `docs/` in the repository

## Disclaimer

ChatBarSide is an independent project. It is not affiliated with, endorsed by, or maintained by the OpenCode team. OpenCode and the OpenCode logo are trademarks of Anomaly.

---

Para a versão em português, veja [`README.pt-BR.md`](README.pt-BR.md).
