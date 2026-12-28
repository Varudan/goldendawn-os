# GoldenDawn OS

**A local-first workspace for learning, prompt writing and reflection.**

GoldenDawn OS brings three everyday workflows into one German-language
dashboard. Keep the prompts that worked, turn study notes into practice
questions and revisit journal entries by date or tag.

**Latest release · [v0.2.2 — LichtwaldLog Local MVP](https://github.com/Varudan/goldendawn-os/releases/tag/v0.2.2)**

The dashboard runs in your browser without an account, API key or cloud service.
It does not synchronize your content or call an AI model.

For work in progress, see the [current roadmap][roadmap].

## What you can use today

| Module | What you can do |
| --- | --- |
| **Command Center** | See the module overview and open the available modules. |
| **PromptVault** | Create, search, categorize and favorite prompts. Review earlier versions and restore one as a new version. |
| **LearningHub** | Organize modules, chapters and lessons. Track progress, write notes and summaries, edit questions and review practice attempts. |
| **LichtwaldLog** | Write journal entries, highlight a favorite moment and combine text search with exact date and tag filters. |

In v0.2.2, Agent Hub, Automation Hub and Weekly Review appear as planned modules.
The dashboard has no live connections to n8n, Airtable or model providers.

## Getting started

Use Git, npm and Node.js 22.12 or later. The repository also supports the
Node.js 20.x line from 20.19.0. The commands below start the published release
in a new checkout.

```bash
git clone --branch v0.2.2 https://github.com/Varudan/goldendawn-os.git
cd goldendawn-os
npm ci
npm run dev -- --host 127.0.0.1
```

**What to expect in v0.2.2.** The dashboard in this release still says
“Release Candidate” and describes v0.3.0 as planned. The README in the tag
lists v0.2.1 as the latest release. These labels predate publication.
You are running v0.2.2. See the [roadmap on the main branch][roadmap]
for current status.

Open the local URL printed by Vite. Keep the terminal open while using the app
and press Ctrl+C to stop the server. No separate gateway is needed.

## Try it with sample data

Use a fresh browser profile for a walkthrough. Each module handles its examples
differently.

1. **PromptVault** starts with three sample prompts when its storage key is
   absent. Edit *Lernstoff verständlich erklären*, save it and open its version
   history. Restoring the original text adds a third version.
2. **LearningHub** initializes a sample module once in an empty profile.
   Open *[Demo] KI-Grundlagen – vom Datensatz zum Transformer*, then choose
   *Modultest starten* under *Lokaler Mock-Test*. The app scores the answers
   locally using the question bank. Existing learning content is preserved.
3. **LichtwaldLog Demo** opens five fictional entries in memory. Search for
   *Mondglas* and edit the entry. Unsaved changes block navigation, so select
   **Demo-Änderungen übernehmen** before switching modules. Return to see your
   change. Reload the page to reset the demo. This demo never reads or writes
   your private journal.

## Security and privacy

Personal content is stored **unencrypted** in `localStorage` for the current
browser profile and origin. Changing the host or port opens a different storage
area. Return to the same URL and profile to see earlier entries.

Clearing site data can erase your work. There is no automatic cloud backup or
cross-device sync. Keep credentials out of the app and use synthetic data for
public demonstrations.

## How it works

The app uses Vite, vanilla JavaScript modules, HTML and CSS.
[The application entry point](src/main.js) connects views and controllers to
domain services. Each service uses a dedicated storage module. A shared
[storage adapter](src/storage/storageAdapter.js) handles browser storage.
The journal demo has a separate in-memory store.

| Engineering guide | What it covers |
| --- | --- |
| [Architecture](docs/architecture.md) and [decisions](docs/decisions/README.md) | Component boundaries, implementation choices and alternatives |
| [Data contracts](docs/data-contracts.md) | Record formats, validation and request handling |
| [Security](docs/security.md) | Data separation, trust boundaries and operational limits |
| [Roadmap][roadmap] and [Git workflow](docs/git-workflows.md) | Acceptance criteria, change review and evidence |

## Verify the v0.2.2 release

After stopping the development server, run both commands from the root of
the **v0.2.2** checkout created above.

```bash
npm test -- --test-concurrency=1
npm run build
```

The tests run serially. The production build writes the app to `dist/`.

## Project history

GoldenDawn began as the **Jan & Arisa Lichtwaldzentrale**. The first release
established the project structure and documented its design decisions.

| Release | Milestone |
| --- | --- |
| [v0.1.0](https://github.com/Varudan/goldendawn-os/releases/tag/v0.1.0) | Project foundation |
| [v0.2.0](https://github.com/Varudan/goldendawn-os/releases/tag/v0.2.0) | Command Center and PromptVault |
| [v0.2.1](https://github.com/Varudan/goldendawn-os/releases/tag/v0.2.1) | LearningHub |
| [v0.2.2](https://github.com/Varudan/goldendawn-os/releases/tag/v0.2.2) | LichtwaldLog and its separate demo |

## Author and collaboration

**Jan Slominski** designed and developed GoldenDawn OS in collaboration with
Arisa and OpenAI Codex. The repository documents the engineering decisions and
their verification for portfolio review.

## License

Copyright (c) 2026 Jan Slominski. All rights reserved.

This repository is publicly available for portfolio and evaluation purposes.
No open-source license is granted. Except for the rights provided through
GitHub's Terms of Service, permission is required to use, modify, distribute,
or further develop the source code.

For licensing or collaboration inquiries, please contact the author.

[roadmap]: https://github.com/Varudan/goldendawn-os/blob/main/docs/roadmap.md
