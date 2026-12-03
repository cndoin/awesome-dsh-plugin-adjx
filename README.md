# Awesome DeepSeek Harness (DSH) Plugin [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![awesome · DSH plugin](https://awesome-dsh-plugin.com/badge.svg) ![plugin count](https://img.shields.io/endpoint?url=https%3A%2F%2Fawesome-dsh-plugin.com%2Fcount.json)

[![Awesome DSH Plugin](https://awesome-dsh-plugin.com/banner-en.png)](https://awesome-dsh-plugin.com)

English | [中文](README.zh.md)

> A curated list of plugins for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`).

DeepSeek Harness is DeepSeek's open-source agent harness — a runnable coding agent (Web and headless), built on a framework where everything is a plugin: models, tools, sandboxes, session storage, UI, even the agent loop itself. Plugins can extend the official coding agent, swap out its core parts, or assemble something entirely different.

This list collects community plugins that are installable via `dsh plugin add` (each declares a `dsh.bundle` manifest). [PRs welcome](#contributing).

> 📡 **This list is also a plugin market index.** On dsh 0.2.1+, open **Plugins → Discover → Index sources** and add `https://cdn.jsdelivr.net/npm/dsh-plugin-catalog/index.json`. That is this list as a format-1 index, served from npm so it loads quickly everywhere: dsh gives a source 15 seconds, and the GitHub Pages copies of the same document — `https://awesome-dsh-plugin.com/index.json` and its mirror `https://dshmarket.com/index.json` — can exceed that from some networks. The Discover tab and the `plugin_market` agent tool then search the same entries. The index covers plugins published on npm with a known version; GitHub-only entries still install with the command beside them.

> 🛒 **Recommended: [dsh-market](https://github.com/dsh-market/dsh-market#readme)** (optional) — the plugin market inside DeepSeek Harness, with every plugin on this list. Simple, friendly UI: one-click plugin install and upgrade, one-click theme switching:

```sh
dsh plugin --profile web add dshmarket
```

<a href="https://raw.githubusercontent.com/dsh-market/dsh-market/main/assets/demo-en.png"><img src="https://raw.githubusercontent.com/dsh-market/dsh-market/main/assets/demo-en.png" width="320" alt="dsh-market plugin browser inside DeepSeek Harness Settings: searchable plugin cards with one-click Install, category filters and a Themes tab"></a>

<sub><i>The plugin market inside Settings — click to enlarge.</i></sub>

> 💡 Prefer chat? [dsh-find-plugin](https://github.com/awesome-dsh-plugin/dsh-find-plugin#readme) lets your agent find plugins for you (`dsh plugin --profile web add dsh-find-plugin`).


> ℹ️ **On desktop clients.** This list is client-agnostic. A plugin is listed because it follows the official protocol — it declares a `dsh.bundle` manifest and installs with `dsh plugin add` — not because it adapts to any particular client.
>
> Clients worth a look: [dsh-desktop](https://github.com/dataelement/dsh-desktop), [deepseek-harness-desktop](https://github.com/hairyf/deepseek-harness-desktop), and [deepseek-harness-desktop](https://github.com/anywhere-labs/deepseek-harness-desktop) by anywhere-labs — all ship dsh-market built in, so everything on this list is one click away. Any other good third-party client works too.

> [!WARNING]
> Installing a plugin runs third-party code on your machine with your own permissions — it can read your files, use your credentials, and reach the network. Tool approvals don't sandbox plugin code. Being on this list is not a security review: check the source before you install, and try unfamiliar plugins somewhere that doesn't hold your keys. See the full disclaimer at the bottom of this page.

<details>
<summary><b>What it takes to be listed here</b></summary>

An entry is added when the plugin installs with `dsh plugin add`, does what its one-line description says, sits in the right category, and is maintained. Every submission is checked against its own source before merging — if a description claims "46 tools", someone counts them.

That is the whole bar. **This list doesn't rank plugins or judge their quality, and we don't want to.** Plenty of good software will never appear here, and a slot here proves nothing beyond meeting those rules. They exist so that whatever you pick installs and behaves the way the line said it would.

A listing isn't permanent either: entries whose repos go away, stop being maintained, or turn out to be broken get removed. Full criteria and the review checklist: [how submissions are reviewed](contributing.md#how-submissions-are-reviewed--收录如何评审).

</details>

## Contents

<!-- BEGIN TOC -->
- [Plugins](#plugins)
  - [AGI Architecture Exploration](docs/catalog/agi-architecture-exploration.md)
  - [UI Enhancements](docs/catalog/ui-enhancements.md)
  - [Usage & Billing](docs/catalog/usage-and-billing.md)
  - [Themes & Appearance](docs/catalog/themes-and-appearance.md)
  - [Models & Providers](docs/catalog/models-and-providers.md)
  - [Identity & Communication](docs/catalog/identity-and-communication.md)
  - [Sessions & Messages](docs/catalog/sessions-and-messages.md)
  - [Memory](docs/catalog/memory.md)
  - [Tools & Capabilities](docs/catalog/tools-and-capabilities.md)
  - [WSL & Windows Interop](docs/catalog/wsl-and-windows-interop.md)
  - [Browser & Web](docs/catalog/browser-and-web.md)
  - [Vision & Multimodal](docs/catalog/vision-and-multimodal.md)
  - [Voice & Audio](docs/catalog/voice-and-audio.md)
  - [Docs & Rendering](docs/catalog/docs-and-rendering.md)
  - [Skills](docs/catalog/skills.md)
  - [Workflow & Automation](docs/catalog/workflow-and-automation.md)
  - [Git & Code Review](docs/catalog/git-and-code-review.md)
  - [Notifications & Integrations](docs/catalog/notifications-and-integrations.md)
  - [Development & Runtime](docs/catalog/development-and-runtime.md)
  - [Security & Permissions](docs/catalog/security-and-permissions.md)
  - [Remote & Mobile](docs/catalog/remote-and-mobile.md)
  - [Plugin Markets & Managers](docs/catalog/plugin-markets-and-managers.md)
  - [Just for Fun](docs/catalog/just-for-fun.md)
- [Contributing](#contributing)
- [Badge](#badge)
- [Disclaimer](#disclaimer)
<!-- END TOC -->

## Plugins

**14,283 plugins in 23 categories.**

Each category has its own page. This file used to contain all of them, which made it a 5.2 MB
document that GitHub could not render — the list was fine, the container was not.

| Category | Entries |
|---|---:|
| [AGI Architecture Exploration](docs/catalog/agi-architecture-exploration.md) | 113 |
| [UI Enhancements](docs/catalog/ui-enhancements.md) | 2835 |
| [Usage & Billing](docs/catalog/usage-and-billing.md) | 750 |
| [Themes & Appearance](docs/catalog/themes-and-appearance.md) | 502 |
| [Models & Providers](docs/catalog/models-and-providers.md) | 719 |
| [Identity & Communication](docs/catalog/identity-and-communication.md) | 170 |
| [Sessions & Messages](docs/catalog/sessions-and-messages.md) | 1130 |
| [Memory](docs/catalog/memory.md) | 594 |
| [Tools & Capabilities](docs/catalog/tools-and-capabilities.md) | 2105 |
| [WSL & Windows Interop](docs/catalog/wsl-and-windows-interop.md) | 90 |
| [Browser & Web](docs/catalog/browser-and-web.md) | 278 |
| [Vision & Multimodal](docs/catalog/vision-and-multimodal.md) | 246 |
| [Voice & Audio](docs/catalog/voice-and-audio.md) | 204 |
| [Docs & Rendering](docs/catalog/docs-and-rendering.md) | 298 |
| [Skills](docs/catalog/skills.md) | 516 |
| [Workflow & Automation](docs/catalog/workflow-and-automation.md) | 886 |
| [Git & Code Review](docs/catalog/git-and-code-review.md) | 224 |
| [Notifications & Integrations](docs/catalog/notifications-and-integrations.md) | 467 |
| [Development & Runtime](docs/catalog/development-and-runtime.md) | 770 |
| [Security & Permissions](docs/catalog/security-and-permissions.md) | 357 |
| [Remote & Mobile](docs/catalog/remote-and-mobile.md) | 401 |
| [Plugin Markets & Managers](docs/catalog/plugin-markets-and-managers.md) | 163 |
| [Just for Fun](docs/catalog/just-for-fun.md) | 465 |

## Contributing

PRs welcome. **This page is generated — don't edit it by hand.** Add one file at `data/plugins/<owner>__<repo>.yml` instead:

```yaml
url: https://github.com/owner/repo
name: owner/repo
category: ui
description:
  en: One-line description ending with a period.
  zh: 一句话描述，以句号结尾。
```

One file per plugin means two submissions never touch the same file, so PRs stop conflicting with each other. You don't need to run anything: both READMEs are regenerated on `main` after your PR merges. Regenerating locally to preview is fine, and committing the result is still accepted, but it isn't required.

Your repo must:

- declare a **`dsh.bundle`** manifest in `package.json` — `dsh.client` alone is not installable, and this is checked automatically on every PR
- be at least **1 day old** — brand-new repos can resubmit once they clear this. (There is no commit-count bar: history length measures development habit, not quality.)
- carry the [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic

Themes & skins: entries under **Themes & Appearance** power the Themes tab in `dsh-market` — one-click install/switch for users.

Full rules, examples, and the screenshots format: [contributing.md](contributing.md).

## Badge

Listed here? Show it off:

![Awesome DSH Plugin](https://awesome-dsh-plugin.com/badge.svg)

```markdown
[![Awesome DSH Plugin](https://awesome-dsh-plugin.com/badge.svg)](https://awesome-dsh-plugin.com)
```

## Disclaimer

This is a community-maintained index. Plugins are developed and maintained by their respective authors; listing here is not an endorsement, and no guarantees are made about any plugin's safety, quality, or maintenance. Installing a plugin runs third-party code on your machine — review the source and install at your own risk. This project is not affiliated with DeepSeek.

Issues here are for the list and its website only. Problems inside the plugin market UI go to [dsh-market](https://github.com/dsh-market/dsh-market/issues); problems with `dsh` itself go to [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/issues); a bug in a plugin goes to that plugin's own repository.

