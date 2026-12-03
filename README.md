# Dashboard for Codex

<img src="assets/icon.png" width="80" height="80" alt="Dashboard for Codex icon">

An independent macOS companion for local work in ChatGPT Desktop.

**Keep your conversations in view. Give every task a roadmap.**

Follow work across projects, catch new replies, and expand each task into a checklist you can verify step by step.

[**Download macOS test preview**](https://github.com/TeabagCollector/roadmap-dashboard/releases/tag/v0.5.0-preview.10) · [简体中文](README.zh-CN.md) · [Get started](#get-started-in-three-steps) · [Setup guide](docs/CONNECT.md) · [Data handling](docs/PRIVACY.md)

<a href="docs/preview-en.png"><img src="docs/preview-en.png" alt="Dashboard for Codex: warm paper theme with working conversations and an expanded roadmap" width="340"></a>

## See it in action

<a href="docs/demo-en.gif"><img src="docs/demo-en.gif" alt="Fictional sample: a reply arrives, a roadmap expands, reported delivery awaits review, and a user checks the result" width="360"></a>

A 14-second sample-data walkthrough of the public interface. Conversation events and an agent's delivery report are simulated; expanding a task and checking a step use the actual preview controls. No real conversation or project is shown. [Demo details](docs/DEMO.md).

## Three things to keep in view

- **Conversations:** distinguish working chats from unread replies, with stable ordering while responses stream and older unread replies folded away. Use **Sort** to drag chats into a persistent manual order; new chats append, and read chats disappear. Restore smart sorting whenever you prefer.
- **Roadmaps:** expand tasks into steps, see progress and evidence, and jump back to the linked local work chat.
- **Completion:** an agent's delivery report remains pending review until verified or checked by you. Your manual checks and reopened steps take priority.

The panel has independently scrollable sections, a draggable divider, five themes, and English / Simplified Chinese switching. Use **Sort** beside **My roadmap** to arrange tasks. **View** offers a compact overview, hiding completed steps, and a 3 / 5 / 8 / all step limit. Use **⌘F** to search task names or projects locally, and **⌘,** for view settings including text size. Search queries are not saved. Settings persist across restarts. [Design decisions and comparisons](docs/DESIGN.md). Checksums are optional; normal installation is download → drag into Applications → open and connect.

On first launch, optionally enable **⌘D** to bring Dashboard forward or hide it while active. Change it anytime from the menu-bar icon; shortcut conflicts show a clear message and a retry option. **Check for Updates…** checks inside the prebuilt app. **Update Settings…** offers daily checking and optional download/install-on-quit, both under your control. Older builds need one manual upgrade. [Update behavior and build guide](docs/UPDATES.md).

## Get started in three steps

**Apple silicon app:** [download v0.5.0-preview.10](https://github.com/TeabagCollector/roadmap-dashboard/releases/tag/v0.5.0-preview.10). The app includes Python and does not require developer tools. It is **not notarized**; macOS may block first launch. Read [installation guide](docs/INSTALL-MACOS.md).

1. **Install.** [Download the DMG](https://github.com/TeabagCollector/roadmap-dashboard/releases/tag/v0.5.0-preview.10), drag **Dashboard for Codex.app** into Applications, eject the image and open the app.
2. **Start tracking.** On first launch, the app checks the default local Codex work-data folder. When found, click **Start tracking real work**. Leave **Also enable roadmap tracking** selected to install the separate sync skill in the same action. No login or API key is needed. If nothing is found, start a local work chat in Codex or choose its data folder.
3. **Do real work.** Existing local conversation status appears after connection. Start a new supported Codex work chat with a concrete task so it can discover the installed roadmap skill. For an already-open chat, invoke `$roadmap-dashboard-sync` once. The working agent maintains the roadmap at plan and delivery checkpoints; the panel does not invent tasks from every message. An existing `ledger.json` can still be shared from setup.

For a **source installation**, use macOS 15+, Swift 6 command-line tools and Python 3.9+; extract the source archive and run `Install.command`.

The browser preview uses fictional data and cannot connect real files. The source-built application and data directory retain their existing Roadmap Dashboard Preview names; the prebuilt application is named Dashboard for Codex. See the [full setup and removal guide](docs/CONNECT.md) for dependency checks, manual unread setup, shared roadmaps and troubleshooting.

## How synchronization works

```mermaid
flowchart TD
    A[Local work records] -->|Read-only conversation status| C[Dashboard panel]
    B[Your agent + optional roadmap skill] -->|Plan, delivery and acceptance updates| D[Local roadmap ledger]
    D --> C
    C -->|Your manual checks| D
```

Conversation monitoring reads local records. Roadmap maintenance uses the agent already handling your task and the optional skill; installing the panel alone does not turn every chat into a task. Core monitoring and checklist synchronization make no background model calls.

## Compatibility and release status

Built and tested with **local Codex-backed work/coding conversations in ChatGPT Desktop on macOS**. It does not connect to your ChatGPT account or retrieve general cloud chat history. Switching the interface language does not translate conversation or task text.

This is an independent project, not an official OpenAI product. Other clients, remote hosts and additional agent runtimes have not been verified. Local record formats may change; unrecognized activity is shown as unknown.

The downloadable application supports Apple silicon (M1 or newer) and macOS 15+. It includes its Python runtime. Screenshots and walkthroughs use fictional sample data. For first-launch macOS security prompts, see the installation guide.

## Development

```sh
bash build.sh
python3 -m unittest discover -s tests -p 'test_*.py'
node --test tests/conversations.test.cjs
```

Source export: `scripts/export_source.py`. See [data handling](docs/PRIVACY.md) and [related tools](docs/LANDSCAPE.md).

## License

[MIT](LICENSE) · Copyright © 2026 TeabagCollector.
