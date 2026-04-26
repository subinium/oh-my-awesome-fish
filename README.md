# OH-MY-AWESOME-FISH

> A field guide to GitHub naming conventions — the prefixes and suffixes that tell people what your repo is at first glance. Where they came from, when to use them, and the high-star repos that defined them.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey?style=flat)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Made with Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f?style=flat&logo=markdown)](https://commonmark.org)
![i18n](https://img.shields.io/badge/i18n-EN_·_KR_·_中文_·_日本語-blue?style=flat)
[![GitHub stars](https://img.shields.io/github/stars/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/network/members)
[![GitHub last commit](https://img.shields.io/github/last-commit/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/commits)

**[English](./README.md)** · [한국어](./README.ko.md) · [中文](./README.zh-CN.md) · [日本語](./README.ja.md)

Picking a name for your next repo? Jump to [Quick Pick](#quick-pick) for the 5-second answer.

> **Notable repos** lists up to **5 examples per convention** whose repo names actually follow the pattern. Star counts are live shields.io badges.

---

## Quick Pick

| You're shipping… | Use | Best-known example |
|---|---|---|
| A friendly plugin manager for tool X | `oh-my-X` | [`oh-my-zsh`](https://github.com/ohmyzsh/ohmyzsh) ![](https://img.shields.io/github/stars/ohmyzsh/ohmyzsh?style=social) |
| A curated link list on topic X | `awesome-X` | [`vinta/awesome-python`](https://github.com/vinta/awesome-python) ![](https://img.shields.io/github/stars/vinta/awesome-python?style=social) |
| OSS alternative to a closed product | `OpenX` | [`Open WebUI`](https://github.com/open-webui/open-webui) ![](https://img.shields.io/github/stars/open-webui/open-webui?style=social) |
| An open standard or spec | `OpenX` | [`OpenAPI`](https://github.com/OAI/OpenAPI-Specification) |
| A low-level system library | `libX` | [`libuv`](https://github.com/libuv/libuv) ![](https://img.shields.io/github/stars/libuv/libuv?style=social) |
| A modern reboot of an old tool | `neo-X` | [`neovim`](https://github.com/neovim/neovim) ![](https://img.shields.io/github/stars/neovim/neovim?style=social) |
| A `npm create` scaffolder | `create-X` | [`create-react-app`](https://github.com/facebook/create-react-app) ![](https://img.shields.io/github/stars/facebook/create-react-app?style=social) |
| A small alternative library | `nano-X` / `tiny-X` | [`nanoid`](https://github.com/ai/nanoid) ![](https://img.shields.io/github/stars/ai/nanoid?style=social) |
| LLM tooling on Llama models | `*llama*` | [`ollama`](https://github.com/ollama/ollama) ![](https://img.shields.io/github/stars/ollama/ollama?style=social) |
| A multi-module SDK | `X-kit` | [`SvelteKit`](https://github.com/sveltejs/kit) ![](https://img.shields.io/github/stars/sveltejs/kit?style=social) |
| A terminal tool | `X-cli` | [`aws-cli`](https://github.com/aws/aws-cli) ![](https://img.shields.io/github/stars/aws/aws-cli?style=social) |
| An automation agent | `X-bot` | [`hubot`](https://github.com/hubotio/hubot) ![](https://img.shields.io/github/stars/hubotio/hubot?style=social) |
| An infrastructure or platform stack | `X-stack` | [`OpenStack`](https://github.com/openstack/openstack) ![](https://img.shields.io/github/stars/openstack/openstack?style=social) |
| A lightweight / embedded variant | `X-lite` | [`SQLite`](https://github.com/sqlite/sqlite) ![](https://img.shields.io/github/stars/sqlite/sqlite?style=social) |
| LLM agent or app | `X-gpt` | [`AutoGPT`](https://github.com/Significant-Gravitas/AutoGPT) ![](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=social) |
| A small Chinese-OSS naming cluster 🐟 | `*-fish` | [`MiroFish`](https://github.com/666ghj/MiroFish) ![](https://img.shields.io/github/stars/666ghj/MiroFish?style=social) |

---

## Prefix

### `oh-my-*`

The friendly plugin/theme manager.

- **When**: building a community framework for an intimidating tool (a shell, an editor, an AI agent runtime) and you want to lower the entry barrier.
- **Origin**: [`ohmyzsh/ohmyzsh`](https://github.com/ohmyzsh/ohmyzsh) (Aug 2009, Robby Russell). In an [Open Source Stories interview](https://www.opensourcestories.org/stories/2023/robby-russell-ohmyzsh/), Russell admitted he reused the name from his earlier side project *Oh My Science*: *"the 'oh my <thing>' was actually related to another project that I had worked on with another coworker about a month before, something completely different that was called, Oh My Science."*
- **2025–2026 revival**: the AI-agent wave brought a new generation — `oh-my-openagent`, `oh-my-codex`, `oh-my-claudecode` — applying the same friendly-framework pattern to LLM agent runtimes.

**Notable repos:**
- [`ohmyzsh/ohmyzsh`](https://github.com/ohmyzsh/ohmyzsh) ![](https://img.shields.io/github/stars/ohmyzsh/ohmyzsh?style=social)
- [`code-yeongyu/oh-my-openagent`](https://github.com/code-yeongyu/oh-my-openagent) ![](https://img.shields.io/github/stars/code-yeongyu/oh-my-openagent?style=social)
- [`Yeachan-Heo/oh-my-claudecode`](https://github.com/Yeachan-Heo/oh-my-claudecode) ![](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-claudecode?style=social)
- [`Yeachan-Heo/oh-my-codex`](https://github.com/Yeachan-Heo/oh-my-codex) ![](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-codex?style=social)
- [`JanDeDobbeleer/oh-my-posh`](https://github.com/JanDeDobbeleer/oh-my-posh) ![](https://img.shields.io/github/stars/JanDeDobbeleer/oh-my-posh?style=social)

---

### `awesome-*`

The curated link list.

- **When**: maintaining a `README.md` of links on a single topic, following the [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md).
- **Origin**: [`sindresorhus/awesome`](https://github.com/sindresorhus/awesome) (2014, Sindre Sorhus) — the parent index. One of the most-starred non-code repos on GitHub.
- **Don't use** if you won't follow the manifesto.

**Notable repos:**
- [`vinta/awesome-python`](https://github.com/vinta/awesome-python) ![](https://img.shields.io/github/stars/vinta/awesome-python?style=social)
- [`awesome-selfhosted/awesome-selfhosted`](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://img.shields.io/github/stars/awesome-selfhosted/awesome-selfhosted?style=social)
- [`avelino/awesome-go`](https://github.com/avelino/awesome-go) ![](https://img.shields.io/github/stars/avelino/awesome-go?style=social)
- [`jaywcjlove/awesome-mac`](https://github.com/jaywcjlove/awesome-mac) ![](https://img.shields.io/github/stars/jaywcjlove/awesome-mac?style=social)
- [`rust-unofficial/awesome-rust`](https://github.com/rust-unofficial/awesome-rust) ![](https://img.shields.io/github/stars/rust-unofficial/awesome-rust?style=social)

> Massively popular curated lists like [`public-apis/public-apis`](https://github.com/public-apis/public-apis) and [`EbookFoundation/free-programming-books`](https://github.com/EbookFoundation/free-programming-books) follow the awesome philosophy but don't carry the prefix in their names — so they're spiritual `awesome-*` lists, not naming-convention examples.

---

### `Open*`

Same prefix, two distinct meanings.

#### (a) Open standards
- **When**: publishing a community-built protocol or API spec.
- **Origin**: [`OpenAPI`](https://github.com/OAI/OpenAPI-Specification) (2015, Linux Foundation). The Swagger spec (Tony Tam / Wordnik, 2011) was donated by SmartBear after acquisition.

#### (b) OSS alternatives
- **When**: forking a closed-source / relicensed product to signal "this one's open." Most 2020s examples are community responses to source-available license changes (SSPL, BUSL, ELv2, RSAL).
- **Lineage**: the pattern itself is older than the recent license-revolt wave — OpenSSH (1999), OpenJDK (2007), and OpenSearch (Elasticsearch fork, 2021) all predate it.
- **Notable 2020s example**: [`OpenTofu`](https://github.com/opentofu/opentofu) — fork announced Aug 25, 2023 after HashiCorp's Aug 10, 2023 BUSL relicense of Terraform. Joined the Linux Foundation in September.

**Notable repos:**
- [`open-webui/open-webui`](https://github.com/open-webui/open-webui) ![](https://img.shields.io/github/stars/open-webui/open-webui?style=social)
- [`All-Hands-AI/OpenHands`](https://github.com/All-Hands-AI/OpenHands) ![](https://img.shields.io/github/stars/All-Hands-AI/OpenHands?style=social)
- [`opentofu/opentofu`](https://github.com/opentofu/opentofu) ![](https://img.shields.io/github/stars/opentofu/opentofu?style=social)
- [`OAI/OpenAPI-Specification`](https://github.com/OAI/OpenAPI-Specification) ![](https://img.shields.io/github/stars/OAI/OpenAPI-Specification?style=social)

---

### `lib*`

The system-level library.

- **When**: shipping a low-level, linkable building block in C/C++/Rust. Implies it doesn't run on its own.
- **Origin**: Unix tradition (`libc`, `libm`).
- **Compare with `*-kit`**: `lib*` is the low-level primitive, `*-kit` is the high-level SDK above.

**Notable repos:**
- [`libuv/libuv`](https://github.com/libuv/libuv) ![](https://img.shields.io/github/stars/libuv/libuv?style=social)
- [`jedisct1/libsodium`](https://github.com/jedisct1/libsodium) ![](https://img.shields.io/github/stars/jedisct1/libsodium?style=social)
- [`libgit2/libgit2`](https://github.com/libgit2/libgit2) ![](https://img.shields.io/github/stars/libgit2/libgit2?style=social)

---

### `neo-*`

The modern reboot.

- **When**: the original X is fine but ancient, and you're shipping a modernized fork. Usually retains some compatibility.
- **Don't use** if your project doesn't replace anything — `neo-` implies a predecessor.

**Notable repos:**
- [`neovim/neovim`](https://github.com/neovim/neovim) ![](https://img.shields.io/github/stars/neovim/neovim?style=social)
- [`NeogitOrg/neogit`](https://github.com/NeogitOrg/neogit) ![](https://img.shields.io/github/stars/NeogitOrg/neogit?style=social)
- [`neomutt/neomutt`](https://github.com/neomutt/neomutt) ![](https://img.shields.io/github/stars/neomutt/neomutt?style=social)

---

### `create-*`

The project scaffolder.

- **When**: you want users to bootstrap a new project with `npm create X` / `pnpm create X` / `yarn create X`. The prefix is **functional, not aesthetic** — package managers auto-resolve `create vite` to `create-vite`.
- **Origin**: [`create-react-app`](https://github.com/facebook/create-react-app) (Jul 22, 2016, Facebook; officially deprecated Feb 14, 2025).

**Notable repos:**
- [`facebook/create-react-app`](https://github.com/facebook/create-react-app) ![](https://img.shields.io/github/stars/facebook/create-react-app?style=social) (deprecated)
- [`t3-oss/create-t3-app`](https://github.com/t3-oss/create-t3-app) ![](https://img.shields.io/github/stars/t3-oss/create-t3-app?style=social)
- [`tauri-apps/create-tauri-app`](https://github.com/tauri-apps/create-tauri-app) ![](https://img.shields.io/github/stars/tauri-apps/create-tauri-app?style=social)

> Most modern `create-X` scaffolders ship inside their parent framework's monorepo — `create-next-app` lives in [`vercel/next.js`](https://github.com/vercel/next.js), `create-vite` in [`vitejs/vite`](https://github.com/vitejs/vite), `create-expo-app` in [`expo/expo`](https://github.com/expo/expo). The convention is functional more than visible at the repo level.

---

### `nano-` / `micro-` / `tiny-` / `mini-*`

The size flex.

- **When**: your library is meaningfully smaller than the obvious alternative, and that's the headline feature.
- **Loose size feel** (not a real standard): `nano / tiny / mini / micro` all signal "small" — `nano` and `micro` are SI prefixes, `tiny` and `mini` are plain adjectives, so don't read this as a strict hierarchy.
- **Origin**: [`ai/nanoid`](https://github.com/ai/nanoid) — 118 bytes (minified + brotli) vs uuid's 423 bytes.

**Notable repos:**
- [`ai/nanoid`](https://github.com/ai/nanoid) ![](https://img.shields.io/github/stars/ai/nanoid?style=social)
- [`karpathy/nanoGPT`](https://github.com/karpathy/nanoGPT) ![](https://img.shields.io/github/stars/karpathy/nanoGPT?style=social) — minimal GPT in ~300 lines
- [`nanostores/nanostores`](https://github.com/nanostores/nanostores) ![](https://img.shields.io/github/stars/nanostores/nanostores?style=social)
- [`developit/microbundle`](https://github.com/developit/microbundle) ![](https://img.shields.io/github/stars/developit/microbundle?style=social)
- [`micromatch/micromatch`](https://github.com/micromatch/micromatch) ![](https://img.shields.io/github/stars/micromatch/micromatch?style=social)

---

### `llama-*` / `*-llama` / `*llama*`

LLM tooling around Meta's Llama models. Born after Meta's Feb 2023 LLaMA release.

- **When**: building runtime, infrastructure, fine-tuning, or apps on top of the Llama family.
- **Note**: cluster grew across unrelated orgs (Meta, ggml-org, third-party startups, indie devs) — a true convergent convention rather than a single-org brand.

**Notable repos:**
- [`ollama/ollama`](https://github.com/ollama/ollama) ![](https://img.shields.io/github/stars/ollama/ollama?style=social)
- [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) ![](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social)
- [`run-llama/llama_index`](https://github.com/run-llama/llama_index) ![](https://img.shields.io/github/stars/run-llama/llama_index?style=social)
- [`hiyouga/LLaMA-Factory`](https://github.com/hiyouga/LLaMA-Factory) ![](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=social)
- [`Mozilla-Ocho/llamafile`](https://github.com/Mozilla-Ocho/llamafile) ![](https://img.shields.io/github/stars/Mozilla-Ocho/llamafile?style=social)

---

### Other prefixes worth knowing

| Prefix | Means | Notable example |
|---|---|---|
| `hyper-*` | Fast / dramatic | [`vercel/hyper`](https://github.com/vercel/hyper) ![](https://img.shields.io/github/stars/vercel/hyper?style=social) |
| `meta-*` | Aggregator / about-other-things | [`metabase/metabase`](https://github.com/metabase/metabase) ![](https://img.shields.io/github/stars/metabase/metabase?style=social) |
| `proto-*` | Protocols (or Proton) | [`protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf) ![](https://img.shields.io/github/stars/protocolbuffers/protobuf?style=social) |

---

## Suffix

### `*-cli`

The terminal tool.

- **When**: your project is a binary you run in a shell, and there's a separate SDK / GUI / service with the same brand. Skip if the brand is CLI-only — pick a short standalone name (`gh`, `bat`, `fd`).
- **Origin**: predates GitHub (Heroku CLI 2009, Azure CLI 2011). [`aws/aws-cli`](https://github.com/aws/aws-cli) (2013) is the most widely cited popularizer.

**Notable repos:**
- [`aws/aws-cli`](https://github.com/aws/aws-cli) ![](https://img.shields.io/github/stars/aws/aws-cli?style=social)

> Standalone `*-cli` repo names are surprisingly thin. Modern CLI tools tend to ship under short brand names ([`cli/cli`](https://github.com/cli/cli) for `gh`, `vercel/vercel`, `bat`, `fd`) or as packages inside their parent monorepo. The convention is widespread but rarely ends up in repo names.

---

### `*-kit`

The multi-module SDK.

- **When**: shipping a bundle of building blocks rather than a single library. Implies "batteries included."
- **Origin**: NeXTSTEP **AppKit** (1988) — the framework-as-"kit" idiom. Carried into iOS as UIKit (2008).
- **GitHub OSS popularizers**: [`reduxjs/redux-toolkit`](https://github.com/reduxjs/redux-toolkit) (2019, formerly "Redux Starter Kit") and [`sveltejs/kit`](https://github.com/sveltejs/kit) (announced Oct 2020, 1.0 in Dec 2022).

**Notable repos:**
- [`sveltejs/kit`](https://github.com/sveltejs/kit) ![](https://img.shields.io/github/stars/sveltejs/kit?style=social)
- [`reduxjs/redux-toolkit`](https://github.com/reduxjs/redux-toolkit) ![](https://img.shields.io/github/stars/reduxjs/redux-toolkit?style=social)
- [`reown-com/appkit`](https://github.com/reown-com/appkit) ![](https://img.shields.io/github/stars/reown-com/appkit?style=social)

---

### `*-bot`

The automation agent.

- **When**: your project acts on its own — on Slack, Discord, GitHub PRs, CI. Signals "this isn't a library, it does things."
- **Origin (on GitHub)**: [`hubotio/hubot`](https://github.com/hubotio/hubot) — GitHub's internal chatops bot, open-sourced 2011. The `*-bot` suffix itself inherits from 1990s IRC bot naming.

**Notable repos:**
- [`hubotio/hubot`](https://github.com/hubotio/hubot) ![](https://img.shields.io/github/stars/hubotio/hubot?style=social)
- [`probot/probot`](https://github.com/probot/probot) ![](https://img.shields.io/github/stars/probot/probot?style=social)

> Like `*-cli`, the strict `*-bot` suffix is more common in **org names** (`probot`, `dependabot`, `renovatebot`, `hubotio`) than in repo names — once a bot becomes its own brand it usually drops the suffix. [`renovatebot/renovate`](https://github.com/renovatebot/renovate) is the most-used example: org follows the convention, repo doesn't.

---

### `*-stack`

Two related senses, both pointing at "a bundle of layers."

- **(a) Infrastructure / platform stack**: a coordinated set of services packaged together. [`openstack/openstack`](https://github.com/openstack/openstack) is the canonical example — a cloud operating system controlling compute, storage, and networking across a datacenter, not a web-app scaffold.
- **(b) Branding label for a web/app stack**: a specific combination of frontend + backend + DB + ORM, more often a marketing term than a repo name. T3 Stack, MEAN stack, LAMP stack.

**Notable repos:**
- [`openstack/openstack`](https://github.com/openstack/openstack) ![](https://img.shields.io/github/stars/openstack/openstack?style=social)

> The branding-label sense rarely lands in repo names. T3 Stack actually lives at [`t3-oss/create-t3-app`](https://github.com/t3-oss/create-t3-app), MEAN at [`linnovate/mean`](https://github.com/linnovate/mean) — the suffix shows up in the marketing, not the URL.

---

### `*-gpt` / `*GPT`

LLM-powered apps and agents. Born after ChatGPT's Nov 2022 launch; exploded March-April 2023.

- **When**: shipping an LLM application, agent, or wrapper themed around ChatGPT-class models.
- **Note**: cluster grew across unrelated authors (Significant-Gravitas, Anton Osika, Nomic AI, Zylon, etc.) — a genuine convergent convention.

**Notable repos:**
- [`Significant-Gravitas/AutoGPT`](https://github.com/Significant-Gravitas/AutoGPT) ![](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=social)
- [`nomic-ai/gpt4all`](https://github.com/nomic-ai/gpt4all) ![](https://img.shields.io/github/stars/nomic-ai/gpt4all?style=social)
- [`AntonOsika/gpt-engineer`](https://github.com/AntonOsika/gpt-engineer) ![](https://img.shields.io/github/stars/AntonOsika/gpt-engineer?style=social)
- [`zylon-ai/private-gpt`](https://github.com/zylon-ai/private-gpt) ![](https://img.shields.io/github/stars/zylon-ai/private-gpt?style=social)

---

### Other suffixes worth knowing

| Suffix | Means | Notable example |
|---|---|---|
| `*-hub` | Central registry / multi-user platform | [`jupyterhub/jupyterhub`](https://github.com/jupyterhub/jupyterhub) ![](https://img.shields.io/github/stars/jupyterhub/jupyterhub?style=social) |
| `*-lite` | Lightweight / embedded variant | [`sqlite/sqlite`](https://github.com/sqlite/sqlite) ![](https://img.shields.io/github/stars/sqlite/sqlite?style=social) — historical example of the "lite = lightweight, embeddable" naming sense, not a stripped-down fork |
| `*-x` / `*X` | Extension / series / experimental | [`statelyai/xstate`](https://github.com/statelyai/xstate) ![](https://img.shields.io/github/stars/statelyai/xstate?style=social), [`nrwl/nx`](https://github.com/nrwl/nx) ![](https://img.shields.io/github/stars/nrwl/nx?style=social) |
| `*-rs` / `*-py` / `*-go` / `*-js` | Language port or binding | Trend in 2024+: skip the suffix and pick a fresh name (`ripgrep`, `bat`, `fd`) |

---

## Tool-specific patterns

These aren't general naming conventions — they're **rules or strong conventions a specific tool enforces** in its own ecosystem. Some are required for auto-discovery; others are just compatibility signals. Follow only when shipping for that tool.

| Pattern | Tool | Why |
|---|---|---|
| `eslint-plugin-X`, `babel-plugin-X` | ESLint / Babel | Auto-discovery — required |
| `vite-plugin-X`, `rollup-plugin-X` | Vite / Rollup | Convention |
| `@scope/X` | npm | Scoped package |
| `react-X`, `next-X`, `vue-X` | Frameworks | Compatibility signal |
| `use-X` | React | Hook |
| `*-action` | GitHub Actions | Action package |
| `homebrew-*` | Homebrew | Tap repo |
| `*-vim`, `*.nvim`, `nvim-*` | Vim / Neovim | Plugin |

---

## Bonus: `*-fish` — a small but real Chinese-OSS cluster

`*-fish` isn't a global naming convention, but it's a recognizable mini-cluster in Chinese OSS — driven mostly by **one prolific indie dev (666ghj / Guo Hangjiang)** and by the **[Xianyu (闲鱼, "Idle Fish")](https://www.alibabagroup.com/en-US/about-alibaba-businesses-1747081802473799680)** ecosystem (Alibaba's C2C second-hand marketplace, whose English brand is "Goofish").

**Cultural backdrop**: in Mandarin, **鱼** (*yú*, "fish") is a homophone of **余** (*yú*, "surplus / abundance"), powering the New Year blessing **年年有余** (*nián nián yǒu yú*) and the tradition of serving a whole fish at year-end. Note: Xianyu's own etymology comes from "idle goods," not the abundance homophone — so the cluster is more about brand spillover than folklore.

**Notable repos:**
- [`666ghj/MiroFish`](https://github.com/666ghj/MiroFish) ![](https://img.shields.io/github/stars/666ghj/MiroFish?style=social) — multi-agent swarm-intelligence prediction engine (Dec 2025; succeeded BettaFish)
- [`666ghj/BettaFish`](https://github.com/666ghj/BettaFish) ![](https://img.shields.io/github/stars/666ghj/BettaFish?style=social) — "微舆", multi-agent public-opinion analysis across Chinese & international social platforms (2024)
- [`fishaudio/fish-speech`](https://github.com/fishaudio/fish-speech) ![](https://img.shields.io/github/stars/fishaudio/fish-speech?style=social) — open-source TTS / voice cloning, part of the [Hanabi AI](https://hanabi.ai/) / Fish Audio voice-synthesis ecosystem
- [`Usagi-org/ai-goofish-monitor`](https://github.com/Usagi-org/ai-goofish-monitor) ![](https://img.shields.io/github/stars/Usagi-org/ai-goofish-monitor?style=social) — Playwright + LLM monitor for Xianyu listings via natural-language queries (2025)
- [`alibaba/fish-redux`](https://github.com/alibaba/fish-redux) ![](https://img.shields.io/github/stars/alibaba/fish-redux?style=social) — Flutter Redux framework from Alibaba's Xianyu team (2019; **`master` has had no commits since 2021**)
