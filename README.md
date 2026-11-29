<div align="center">

<img src="assets/banner.svg" alt="blank-workbench · blank workbench" width="100%">

<h1>blank-workbench · Blank Workbench</h1>

<p><b>One sentence, one workbench you can actually use.</b></p>

<p>Single-file HTML, light/dark themes, 20+ components, mobile responsive; zero dependencies, double-click to open.</p>

[![validate](https://github.com/lilinshuei/blank-workbench/actions/workflows/validate.yml/badge.svg)](https://github.com/lilinshuei/blank-workbench/actions/workflows/validate.yml)
[![License](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](LICENSE)
[![npm](https://img.shields.io/npm/v/blank-workbench?style=flat-square)](https://www.npmjs.com/package/blank-workbench)
[![dsh-plugin](https://img.shields.io/badge/topic-dsh--plugin-1f6feb?style=flat-square)](https://github.com/topics/dsh-plugin)
[![Runtime deps](https://img.shields.io/badge/runtime%20deps-0-lightgrey?style=flat-square)](#requirements)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## The problem

Every new project starts by rebuilding the same shell: top bar, sidebar, themes, tables, empty states. It looks like a small job, but it drains the energy you need for the actual work.

This skill hands you a reusable base: one file, zero external dependencies, light and dark themes, 20+ common components. Desktop gets a sidebar; mobile turns it into horizontal tabs. All you do is fill in the business modules.

## What you get

- **Single-file delivery** — HTML, CSS and JS all inline; double-click to open. Send it to anyone without "styles failed to load".
- **20+ common components** — cards, stats, tags, tables, accordions, buttons, empty states, toolbars; copy and use.
- **Light and dark themes** — every color is a CSS variable; switching is instant and remembered in `localStorage`.
- **Responsive shell** — top bar + sidebar on desktop; at ≤820px it becomes horizontally scrollable tabs with no horizontal overflow.
- **Parameterized scaffolding** — title, module names and accent color all come from one command; the default output is a usable overview page.

## Install

### One-line npm install (recommended)

```powershell
dsh plugin --profile web add blank-workbench
```

In the DSH desktop "Add plugin" dialog, enter only the package name `blank-workbench` — do not paste the whole command.

The package is published to the npm registry: shortest command, no GitHub access required. Use `--profile desktop` for the desktop app; restart DSH after installing.

### Install from GitHub

```powershell
dsh plugin --profile web add github:lilinshuei/blank-workbench
```

Use this to track the latest commit, or when npm is slow.

### Manual install

```bash
git clone https://github.com/lilinshuei/blank-workbench.git
mkdir -p ~/.dsh/skills
cp -r blank-workbench ~/.dsh/skills/
```

The final path is `~/.dsh/skills/blank-workbench/SKILL.md`. The repo root is the skill itself.

## Quick start

### 1. Generate a workbench

```bash
node scaffold.cjs --title "My Project Board" --nav "Overview,Tasks,Members,Reports" --accent "#10b981" --out "project-board.html"
```

The first item maps to an "overview" view with a full component demo; the rest are empty placeholders.

### 2. Open it

```bash
start "" "project-board.html"
```

Check theme switching, nav visibility, and that mobile width has no horizontal scrolling.

### 3. Fill in the business logic

```html
<!-- Copy .card / .stat / .table into the matching .view -->
```

Do not pull in a CDN; offline availability is the baseline of this workbench.

## Limits

- It is a skeleton, not a finished business system; you fill in the modules.
- It ships without a chart library; add one yourself and accept the cost of network access or local bundling.
- It provides no backend, accounts, permissions or data storage.

## Requirements

| Item | Requirement |
|---|---|
| Generator | Node.js (any recent version) |
| Viewing the output | Any modern browser |
| External dependencies | None; no network required |

## What's in the repo

```
blank-workbench/
├── template.html
├── scaffold.cjs
├── SKILL.md
├── lib/index.js          # DSH plugin adapter (zero dependencies)
├── cordis.patch.yml      # DSH mount declaration
├── tools/                # repo self-checks + adapter smoke test
└── README.md
```

- template.html — the complete shell, ready on open
- scaffold.cjs — parameterized generator
- SKILL.md — component list, extension steps, pitfalls

## Security & privacy

- **Zero telemetry** — no usage reporting, no analytics, no external calls.
- **Local execution** — everything runs on your machine; network access only happens inside commands you run yourself.
- **No file deletion** — scripts follow a "add only, never delete" rule; cleanup is explained first and leaves a rollback path.
- **No credentials** — the repo contains no accounts, tokens, cookies or absolute local paths. Report issues privately via [SECURITY.md](SECURITY.md).

## More skills in this series

| Skill | One line |
|---|---|
| **[novel-atlas](https://github.com/lilinshuei/novel-atlas)** | Turn a novel into a world you can walk into. |
| **[pc-privacy-shield](https://github.com/lilinshuei/pc-privacy-shield)** | You can see your screen. Their screenshots can't. |
| **[task-complete-chime](https://github.com/lilinshuei/task-complete-chime)** | Task finished? Stop staring at the screen. |
| **[phone-media-transfer-android-app](https://github.com/lilinshuei/phone-media-transfer-android-app)** | App can't find its folder? Push the files in from your PC. |
| **[source-to-app](https://github.com/lilinshuei/source-to-app)** | From source code to double-click ready — one command away. |

## License

MIT © 2026 lilinshuei. Original design; third-party dependencies and assets are attributed in their own directories.

---

If this saved you time, drop a **Star** so more people can find it.
