# OH-MY-AWESOME-FISH

> GitHub オープンソースリポジトリの命名ガイド —— `oh-my-`、`awesome-`、`Open*`、`*-gpt`、`llama-*` といったプレフィックス／サフィックスの由来、使いどころ、そしてその規約を定義づけた高 star リポジトリの紹介。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey?style=flat)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Made with Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f?style=flat&logo=markdown)](https://commonmark.org)
![i18n](https://img.shields.io/badge/i18n-EN_·_KR_·_中文_·_日本語-blue?style=flat)
[![GitHub stars](https://img.shields.io/github/stars/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/network/members)
[![GitHub last commit](https://img.shields.io/github/last-commit/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/commits)

[English](./README.md) · [한국어](./README.ko.md) · [中文](./README.zh-CN.md) · **[日本語](./README.ja.md)**

新しいリポジトリ名を考えていますか?下の [Quick Pick](#quick-pick) で 5 秒以内に答えが見つかります。

> **Notable repos** は規約ごとに **最大 5 件** —— リポジトリ名が実際にそのパターンに従っている事例のみ。star 数は shields.io のライブバッジで自動更新。

---

## Quick Pick

| 作っているもの | 規約 | 代表例 |
|---|---|---|
| ツール X のフレンドリーなプラグインマネージャー | `oh-my-X` | [`oh-my-zsh`](https://github.com/ohmyzsh/ohmyzsh) ![](https://img.shields.io/github/stars/ohmyzsh/ohmyzsh?style=social) |
| トピック X のキュレーションリンク集 | `awesome-X` | [`vinta/awesome-python`](https://github.com/vinta/awesome-python) ![](https://img.shields.io/github/stars/vinta/awesome-python?style=social) |
| クローズド製品の OSS 代替 | `OpenX` | [`Open WebUI`](https://github.com/open-webui/open-webui) ![](https://img.shields.io/github/stars/open-webui/open-webui?style=social) |
| オープン標準・仕様 | `OpenX` | [`OpenAPI`](https://github.com/OAI/OpenAPI-Specification) |
| 低レイヤのシステムライブラリ | `libX` | [`libuv`](https://github.com/libuv/libuv) ![](https://img.shields.io/github/stars/libuv/libuv?style=social) |
| 古いツールのモダン版リブート | `neo-X` | [`neovim`](https://github.com/neovim/neovim) ![](https://img.shields.io/github/stars/neovim/neovim?style=social) |
| `npm create` 用のスキャフォルダ | `create-X` | [`create-react-app`](https://github.com/facebook/create-react-app) ![](https://img.shields.io/github/stars/facebook/create-react-app?style=social) |
| より軽量な代替ライブラリ | `nano-X` / `tiny-X` | [`nanoid`](https://github.com/ai/nanoid) ![](https://img.shields.io/github/stars/ai/nanoid?style=social) |
| Llama モデル上の LLM ツール | `*llama*` | [`ollama`](https://github.com/ollama/ollama) ![](https://img.shields.io/github/stars/ollama/ollama?style=social) |
| マルチモジュール SDK | `X-kit` | [`SvelteKit`](https://github.com/sveltejs/kit) ![](https://img.shields.io/github/stars/sveltejs/kit?style=social) |
| ターミナルツール | `X-cli` | [`aws-cli`](https://github.com/aws/aws-cli) ![](https://img.shields.io/github/stars/aws/aws-cli?style=social) |
| 自動化ボット | `X-bot` | [`hubot`](https://github.com/hubotio/hubot) ![](https://img.shields.io/github/stars/hubotio/hubot?style=social) |
| インフラ / プラットフォームのスタック | `X-stack` | [`OpenStack`](https://github.com/openstack/openstack) ![](https://img.shields.io/github/stars/openstack/openstack?style=social) |
| 軽量 / 組み込み向けバリアント | `X-lite` | [`SQLite`](https://github.com/sqlite/sqlite) ![](https://img.shields.io/github/stars/sqlite/sqlite?style=social) |
| LLM エージェント / アプリ | `X-gpt` | [`AutoGPT`](https://github.com/Significant-Gravitas/AutoGPT) ![](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=social) |
| 中国 OSS の小さな fish 命名クラスタ 🐟 | `*-fish` | [`MiroFish`](https://github.com/666ghj/MiroFish) ![](https://img.shields.io/github/stars/666ghj/MiroFish?style=social) |

---

## Prefix

### `oh-my-*`

フレンドリーなプラグイン／テーママネージャー。

- **When**: 敷居の高いツール(シェル、エディタ、AI エージェントランタイム)向けに、親しみやすいコミュニティフレームワークを作り、入門のハードルを下げたいとき。
- **Origin**: [`ohmyzsh/ohmyzsh`](https://github.com/ohmyzsh/ohmyzsh) (2009-08, Robby Russell)。[Open Source Stories のインタビュー](https://www.opensourcestories.org/stories/2023/robby-russell-ohmyzsh/) で、彼は 1 か月前に始めた別のサイドプロジェクト *Oh My Science* から名前を流用したと明かしている。
- **2025–2026 リバイバル**: AI エージェントの波で新世代が登場 —— `oh-my-openagent`、`oh-my-codex`、`oh-my-claudecode`。同じ「親しみやすいフレームワーク」のパターンを LLM エージェントランタイムに適用している。

**Notable repos:**
- [`ohmyzsh/ohmyzsh`](https://github.com/ohmyzsh/ohmyzsh) ![](https://img.shields.io/github/stars/ohmyzsh/ohmyzsh?style=social)
- [`code-yeongyu/oh-my-openagent`](https://github.com/code-yeongyu/oh-my-openagent) ![](https://img.shields.io/github/stars/code-yeongyu/oh-my-openagent?style=social)
- [`Yeachan-Heo/oh-my-claudecode`](https://github.com/Yeachan-Heo/oh-my-claudecode) ![](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-claudecode?style=social)
- [`Yeachan-Heo/oh-my-codex`](https://github.com/Yeachan-Heo/oh-my-codex) ![](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-codex?style=social)
- [`JanDeDobbeleer/oh-my-posh`](https://github.com/JanDeDobbeleer/oh-my-posh) ![](https://img.shields.io/github/stars/JanDeDobbeleer/oh-my-posh?style=social)

---

### `awesome-*`

キュレーションされたリンク集。

- **When**: 単一トピックのリンク集 README を作り、[Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md) を遵守するとき。
- **Origin**: [`sindresorhus/awesome`](https://github.com/sindresorhus/awesome) (2014, Sindre Sorhus) —— 親インデックス。GitHub で最も star を集める非コードリポジトリのひとつ。
- **使うべきでない**: マニフェストに従う気がないなら、このプレフィックスは避ける。

**Notable repos:**
- [`vinta/awesome-python`](https://github.com/vinta/awesome-python) ![](https://img.shields.io/github/stars/vinta/awesome-python?style=social)
- [`awesome-selfhosted/awesome-selfhosted`](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://img.shields.io/github/stars/awesome-selfhosted/awesome-selfhosted?style=social)
- [`avelino/awesome-go`](https://github.com/avelino/awesome-go) ![](https://img.shields.io/github/stars/avelino/awesome-go?style=social)
- [`jaywcjlove/awesome-mac`](https://github.com/jaywcjlove/awesome-mac) ![](https://img.shields.io/github/stars/jaywcjlove/awesome-mac?style=social)
- [`rust-unofficial/awesome-rust`](https://github.com/rust-unofficial/awesome-rust) ![](https://img.shields.io/github/stars/rust-unofficial/awesome-rust?style=social)

> [`public-apis/public-apis`](https://github.com/public-apis/public-apis) や [`EbookFoundation/free-programming-books`](https://github.com/EbookFoundation/free-programming-books) のような巨大キュレーションリストは awesome の精神に沿っているが、リポジトリ名にプレフィックスが付いていない —— 「精神的な awesome リスト」であって、命名規約の事例ではない。

---

### `Open*`

同じプレフィックスでも意味は二つ。

#### (a) オープン標準
- **When**: コミュニティで作るプロトコルや API 仕様を公開するとき。
- **Origin**: [`OpenAPI`](https://github.com/OAI/OpenAPI-Specification) (2015, Linux Foundation)。Swagger 仕様(Tony Tam / Wordnik, 2011)が SmartBear 買収を経て LF へ寄贈され発足。

#### (b) オープンな代替
- **When**: クローズド／再ライセンスされた製品を fork し「こちらこそオープン」を示したいとき。2020 年代の事例の多くは、ソース利用可能ライセンス(SSPL、BUSL、ELv2、RSAL)への切り替えへのコミュニティ側の応答。
- **系譜**: パターン自体は近年のライセンス転換騒動よりずっと古い —— OpenSSH(1999)、OpenJDK(2007)、OpenSearch(2021、Elasticsearch fork)などが先行している。
- **2020 年代の代表事例**: [`OpenTofu`](https://github.com/opentofu/opentofu) —— HashiCorp が 2023-08-10 に Terraform を BUSL に変更したのを受け、2023-08-25 に fork を発表。同年 9 月に Linux Foundation 配下へ。

**Notable repos:**
- [`open-webui/open-webui`](https://github.com/open-webui/open-webui) ![](https://img.shields.io/github/stars/open-webui/open-webui?style=social)
- [`All-Hands-AI/OpenHands`](https://github.com/All-Hands-AI/OpenHands) ![](https://img.shields.io/github/stars/All-Hands-AI/OpenHands?style=social)
- [`opentofu/opentofu`](https://github.com/opentofu/opentofu) ![](https://img.shields.io/github/stars/opentofu/opentofu?style=social)
- [`OAI/OpenAPI-Specification`](https://github.com/OAI/OpenAPI-Specification) ![](https://img.shields.io/github/stars/OAI/OpenAPI-Specification?style=social)

---

### `lib*`

低レイヤのシステムライブラリ。

- **When**: 単独実行のバイナリではなく、他のプログラムからリンクして使う構成要素を C/C++/Rust で作るとき。
- **Origin**: Unix の伝統(`libc`、`libm`)。
- **Note**: `lib*` は低レイヤ、`*-kit` はその上の SDK レイヤ。

**Notable repos:**
- [`libuv/libuv`](https://github.com/libuv/libuv) ![](https://img.shields.io/github/stars/libuv/libuv?style=social)
- [`jedisct1/libsodium`](https://github.com/jedisct1/libsodium) ![](https://img.shields.io/github/stars/jedisct1/libsodium?style=social)
- [`libgit2/libgit2`](https://github.com/libgit2/libgit2) ![](https://img.shields.io/github/stars/libgit2/libgit2?style=social)

---

### `neo-*`

古いツールのモダン版リブート。

- **When**: オリジナルの X はまだ動くけれど古く、互換性をある程度保ったモダンな fork を作るとき。
- **使うべきでない**: 何も置き換えないなら避ける —— `neo-` は「先代」がある含意。

**Notable repos:**
- [`neovim/neovim`](https://github.com/neovim/neovim) ![](https://img.shields.io/github/stars/neovim/neovim?style=social)
- [`NeogitOrg/neogit`](https://github.com/NeogitOrg/neogit) ![](https://img.shields.io/github/stars/NeogitOrg/neogit?style=social)
- [`neomutt/neomutt`](https://github.com/neomutt/neomutt) ![](https://img.shields.io/github/stars/neomutt/neomutt?style=social)

---

### `create-*`

プロジェクトスキャフォルダ。

- **When**: ユーザーに `npm create X` で新規プロジェクトを立ち上げてほしいとき。npm/pnpm/yarn が自動的に `create-X` に解決する —— 美的というより**機能的**な規約。
- **Origin**: [`create-react-app`](https://github.com/facebook/create-react-app) (2016-07-22, Facebook;2025-02-14 正式に deprecated)。

**Notable repos:**
- [`facebook/create-react-app`](https://github.com/facebook/create-react-app) ![](https://img.shields.io/github/stars/facebook/create-react-app?style=social) (deprecated)
- [`t3-oss/create-t3-app`](https://github.com/t3-oss/create-t3-app) ![](https://img.shields.io/github/stars/t3-oss/create-t3-app?style=social)
- [`tauri-apps/create-tauri-app`](https://github.com/tauri-apps/create-tauri-app) ![](https://img.shields.io/github/stars/tauri-apps/create-tauri-app?style=social)

> 多くの現代的な `create-X` スキャフォルダは親フレームワークの monorepo の中にある —— `create-next-app` は [`vercel/next.js`](https://github.com/vercel/next.js)、`create-vite` は [`vitejs/vite`](https://github.com/vitejs/vite)、`create-expo-app` は [`expo/expo`](https://github.com/expo/expo) に。規約は機能的に有効でも、リポジトリ名の表面にはあまり現れない。

---

### `nano-` / `micro-` / `tiny-` / `mini-*`

サイズの強調。

- **When**: 明らかな代替よりも実際に小さく、それが核となるセールスポイントのとき。
- **緩い大きさの感覚**(厳密な標準ではない): `nano / tiny / mini / micro` はどれも「小ささ」を強調する語だが、`nano`・`micro` は SI 接頭辞、`tiny`・`mini` は普通の形容詞であり、厳密な階層として読まないこと。
- **Origin**: [`ai/nanoid`](https://github.com/ai/nanoid) —— 118 バイト(minified + brotli。uuid は 423 バイト)。

**Notable repos:**
- [`ai/nanoid`](https://github.com/ai/nanoid) ![](https://img.shields.io/github/stars/ai/nanoid?style=social)
- [`karpathy/nanoGPT`](https://github.com/karpathy/nanoGPT) ![](https://img.shields.io/github/stars/karpathy/nanoGPT?style=social) —— 約 300 行のミニマル GPT 実装
- [`nanostores/nanostores`](https://github.com/nanostores/nanostores) ![](https://img.shields.io/github/stars/nanostores/nanostores?style=social)
- [`developit/microbundle`](https://github.com/developit/microbundle) ![](https://img.shields.io/github/stars/developit/microbundle?style=social)
- [`micromatch/micromatch`](https://github.com/micromatch/micromatch) ![](https://img.shields.io/github/stars/micromatch/micromatch?style=social)

---

### `llama-*` / `*-llama` / `*llama*`

Meta Llama モデル周辺の LLM ツール。Meta が 2023-02 に LLaMA を公開して以降に急増。

- **When**: Llama 系モデルの上にランタイム、インフラ、ファインチューニング、アプリを構築するとき。
- **Note**: クラスタは Meta、ggml-org、サードパーティスタートアップ、個人開発者など無関係な組織を横断 —— 単一ブランドではなく、真の収束的な規約。

**Notable repos:**
- [`ollama/ollama`](https://github.com/ollama/ollama) ![](https://img.shields.io/github/stars/ollama/ollama?style=social)
- [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) ![](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social)
- [`run-llama/llama_index`](https://github.com/run-llama/llama_index) ![](https://img.shields.io/github/stars/run-llama/llama_index?style=social)
- [`hiyouga/LLaMA-Factory`](https://github.com/hiyouga/LLaMA-Factory) ![](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=social)
- [`Mozilla-Ocho/llamafile`](https://github.com/Mozilla-Ocho/llamafile) ![](https://img.shields.io/github/stars/Mozilla-Ocho/llamafile?style=social)

---

### その他知っておきたいプレフィックス

| Prefix | 意味 | 代表例 |
|---|---|---|
| `hyper-*` | 速い、または強力な | [`vercel/hyper`](https://github.com/vercel/hyper) ![](https://img.shields.io/github/stars/vercel/hyper?style=social) |
| `meta-*` | 他のものに関するツール;集約 | [`metabase/metabase`](https://github.com/metabase/metabase) ![](https://img.shields.io/github/stars/metabase/metabase?style=social) |
| `proto-*` | プロトコル(または Proton) | [`protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf) ![](https://img.shields.io/github/stars/protocolbuffers/protobuf?style=social) |

---

## Suffix

### `*-cli`

ターミナルツール。

- **When**: 同じブランドに別途 SDK/GUI/サービスがあり、これはシェルで実行するバイナリだと示したいとき。CLI のみのブランドなら短い名前(`gh`、`bat`、`fd`)の方がきれい。
- **Origin**: GitHub 以前から存在(Heroku CLI 2009、Azure CLI 2011)。最も引用される一般化事例は [`aws/aws-cli`](https://github.com/aws/aws-cli) (2013)。

**Notable repos:**
- [`aws/aws-cli`](https://github.com/aws/aws-cli) ![](https://img.shields.io/github/stars/aws/aws-cli?style=social)

> 実際のところ `*-cli` という名前で著名な単独リポジトリは意外と少ない。現代の CLI は短いブランド名([`cli/cli`](https://github.com/cli/cli) として `gh`、`vercel/vercel`、`bat`、`fd`)を採るか、親 monorepo のパッケージとして配布されることが多い —— 規約は広く存在するが、リポジトリ名にはあまり残らない。

---

### `*-kit`

マルチモジュール SDK。

- **When**: 単一ライブラリではなく、構成要素のまとまりとして配布するとき。「電池込み」のシグナル。
- **Origin**: NeXTSTEP **AppKit** (1988) —— フレームワーク = "kit" という言い回しの源流。iOS の UIKit(2008)に継承。
- **GitHub OSS 一般化**: [`reduxjs/redux-toolkit`](https://github.com/reduxjs/redux-toolkit) (2019, 旧 "Redux Starter Kit")、[`sveltejs/kit`](https://github.com/sveltejs/kit) (2020-10 公開、2022-12 で 1.0)。

**Notable repos:**
- [`sveltejs/kit`](https://github.com/sveltejs/kit) ![](https://img.shields.io/github/stars/sveltejs/kit?style=social)
- [`reduxjs/redux-toolkit`](https://github.com/reduxjs/redux-toolkit) ![](https://img.shields.io/github/stars/reduxjs/redux-toolkit?style=social)
- [`reown-com/appkit`](https://github.com/reown-com/appkit) ![](https://img.shields.io/github/stars/reown-com/appkit?style=social)

---

### `*-bot`

自動化エージェント。

- **When**: ライブラリではなく、プロジェクト自体が能動的に動く(チャット、GitHub PR、CI など)とき。
- **Origin (GitHub)**: [`hubotio/hubot`](https://github.com/hubotio/hubot) —— GitHub 社内のチャットボットが 2011 年に OSS 化。`*-bot` というサフィックス自体は 1990 年代の IRC ボット命名の系譜を継いだもの。

**Notable repos:**
- [`hubotio/hubot`](https://github.com/hubotio/hubot) ![](https://img.shields.io/github/stars/hubotio/hubot?style=social)
- [`probot/probot`](https://github.com/probot/probot) ![](https://img.shields.io/github/stars/probot/probot?style=social)

> `*-cli` と同様、厳密な `*-bot` サフィックスは **org 名**(`probot`、`dependabot`、`renovatebot`、`hubotio`)に多く現れ、リポジトリ名にはあまり付かない —— ボットが自身のブランドになると、サフィックスを外すのが普通。[`renovatebot/renovate`](https://github.com/renovatebot/renovate) が典型例:org は規約に従うが、リポジトリは従わない。

---

### `*-stack`

「複数レイヤを束ねる」二つの意味。

- **(a) インフラ / プラットフォームスタック**: 連携して動くサービス群のセット。[`openstack/openstack`](https://github.com/openstack/openstack) が代表例 —— データセンターのコンピュート・ストレージ・ネットワーキングを制御する cloud OS であり、Web アプリのスキャフォルドではない。
- **(b) Web/アプリスタックのブランドラベル**: 特定の組み合わせ(フロント + バック + DB + ORM など)を指すマーケティング用語。T3 Stack、MEAN stack、LAMP stack など —— 多くはリポジトリ名ではなくブランド名に現れる。

**Notable repos:**
- [`openstack/openstack`](https://github.com/openstack/openstack) ![](https://img.shields.io/github/stars/openstack/openstack?style=social)

> ブランドラベル系はリポジトリ名にはあまり残らない。T3 Stack の実体は [`t3-oss/create-t3-app`](https://github.com/t3-oss/create-t3-app)、MEAN は [`linnovate/mean`](https://github.com/linnovate/mean) —— サフィックスはマーケティングに残るが、URL には残らない。

---

### `*-gpt` / `*GPT`

LLM 駆動のアプリとエージェント。ChatGPT 公開(2022-11)後、2023-03–04 に急増。

- **When**: ChatGPT 級モデルをテーマに据えた LLM アプリ、エージェント、ラッパーを公開するとき。
- **Note**: クラスタは無関係な作者(Significant-Gravitas、Anton Osika、Nomic AI、Zylon など)を横断 —— 真の収束的な規約。

**Notable repos:**
- [`Significant-Gravitas/AutoGPT`](https://github.com/Significant-Gravitas/AutoGPT) ![](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=social)
- [`nomic-ai/gpt4all`](https://github.com/nomic-ai/gpt4all) ![](https://img.shields.io/github/stars/nomic-ai/gpt4all?style=social)
- [`AntonOsika/gpt-engineer`](https://github.com/AntonOsika/gpt-engineer) ![](https://img.shields.io/github/stars/AntonOsika/gpt-engineer?style=social)
- [`zylon-ai/private-gpt`](https://github.com/zylon-ai/private-gpt) ![](https://img.shields.io/github/stars/zylon-ai/private-gpt?style=social)

---

### その他知っておきたいサフィックス

| Suffix | 意味 | 代表例 |
|---|---|---|
| `*-hub` | 中央レジストリ / マルチユーザープラットフォーム | [`jupyterhub/jupyterhub`](https://github.com/jupyterhub/jupyterhub) ![](https://img.shields.io/github/stars/jupyterhub/jupyterhub?style=social) |
| `*-lite` | 軽量 / 組み込み向けバリアント | [`sqlite/sqlite`](https://github.com/sqlite/sqlite) ![](https://img.shields.io/github/stars/sqlite/sqlite?style=social) —— 「lite = 軽量・組み込み可能」という命名感の歴史的な事例で、削減版 fork ではない |
| `*-x` / `*X` | 拡張 / シリーズ / 実験的 | [`statelyai/xstate`](https://github.com/statelyai/xstate) ![](https://img.shields.io/github/stars/statelyai/xstate?style=social)、[`nrwl/nx`](https://github.com/nrwl/nx) ![](https://img.shields.io/github/stars/nrwl/nx?style=social) |
| `*-rs` / `*-py` / `*-go` / `*-js` | 言語移植 / バインディング | 2024+ のトレンド:サフィックスを外し、新しい名前を付ける(`ripgrep`、`bat`、`fd`) |

---

## ツール固有のパターン

これらは一般的な命名規約というより、**特定のツールが強制する、もしくはそのエコシステムで定着したルール**。自動検出のため必須なものもあれば、互換性シグナルにすぎないものもある。そのツールを使うときだけ従う。

| パターン | ツール | 理由 |
|---|---|---|
| `eslint-plugin-X`, `babel-plugin-X` | ESLint / Babel | 自動検出 —— 必須 |
| `vite-plugin-X`, `rollup-plugin-X` | Vite / Rollup | 慣例 |
| `@scope/X` | npm | スコープ付きパッケージ |
| `react-X`, `next-X`, `vue-X` | フレームワーク | 互換性シグナル |
| `use-X` | React | Hook |
| `*-action` | GitHub Actions | Action パッケージ |
| `homebrew-*` | Homebrew | Tap リポジトリ |
| `*-vim`, `*.nvim`, `nvim-*` | Vim / Neovim | プラグイン |

---

## おまけ:`*-fish` —— 中国 OSS の小さくも実在する命名クラスタ

`*-fish` はグローバルな命名規約ではないが、中国 OSS においては識別可能なミニクラスタ。主に **多作な独立開発者(666ghj / 郭航江)** と **[Xianyu(闲鱼、"Idle Fish")](https://www.alibabagroup.com/en-US/about-alibaba-businesses-1747081802473799680)** エコシステム(アリババの C2C 中古マーケット、英語ブランドは "Goofish")が牽引している。

**文化的背景**: 中国語では **鱼**(*yú*、「魚」)と **余**(*yú*、「余り・豊かさ」)が同音異義語。新年の挨拶 **年年有余**(*nián nián yǒu yú*)の語源であり、食卓に丸ごとの魚が並ぶ理由でもある。ただし Xianyu の名前自体は「不要品(idle goods)」のマーケットプレイス由来であり、「余」の同音とは直接関係しない —— つまりこのクラスタは民俗より、ブランドのスピルオーバー的な性格が強い。

**Notable repos:**
- [`666ghj/MiroFish`](https://github.com/666ghj/MiroFish) ![](https://img.shields.io/github/stars/666ghj/MiroFish?style=social) —— マルチエージェントのスウォーム知能予測エンジン(2025-12、BettaFish 後継)
- [`666ghj/BettaFish`](https://github.com/666ghj/BettaFish) ![](https://img.shields.io/github/stars/666ghj/BettaFish?style=social) —— 「微舆」、中国・国際 SNS 横断のマルチエージェント世論分析(2024)
- [`fishaudio/fish-speech`](https://github.com/fishaudio/fish-speech) ![](https://img.shields.io/github/stars/fishaudio/fish-speech?style=social) —— OSS の TTS / 音声クローニング。[Hanabi AI](https://hanabi.ai/) / Fish Audio の音声合成エコシステムの一部
- [`Usagi-org/ai-goofish-monitor`](https://github.com/Usagi-org/ai-goofish-monitor) ![](https://img.shields.io/github/stars/Usagi-org/ai-goofish-monitor?style=social) —— Playwright + LLM で自然言語クエリを使い Xianyu の出品をモニター(2025)
- [`alibaba/fish-redux`](https://github.com/alibaba/fish-redux) ![](https://img.shields.io/github/stars/alibaba/fish-redux?style=social) —— アリババ Xianyu チームによる Flutter Redux フレームワーク(2019;**`master` は 2021 年以降コミットなし**)
