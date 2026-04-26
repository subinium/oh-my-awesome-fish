# OH-MY-AWESOME-FISH

> GitHub 오픈소스 레포 명명 가이드 — `oh-my-`, `awesome-`, `Open*`, `*-gpt`, `llama-*` 같은 prefix/suffix 컨벤션이 어디서 왔고, 언제 쓰며, 어떤 대표 레포가 그 컨벤션을 정의했는지.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey?style=flat)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Made with Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f?style=flat&logo=markdown)](https://commonmark.org)
![i18n](https://img.shields.io/badge/i18n-EN_·_KR_·_中文_·_日本語-blue?style=flat)
[![GitHub stars](https://img.shields.io/github/stars/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/network/members)
[![GitHub last commit](https://img.shields.io/github/last-commit/subinium/oh-my-awesome-fish?style=flat&logo=github)](https://github.com/subinium/oh-my-awesome-fish/commits)

[English](./README.md) · **[한국어](./README.ko.md)** · [中文](./README.zh-CN.md) · [日本語](./README.ja.md)

새 레포 이름을 짓는 중이라면 [Quick Pick](#quick-pick)에서 5초 안에 답을 찾을 수 있습니다.

> **Notable repos**는 컨벤션당 **최대 5개** — 레포 이름이 실제로 그 패턴을 따르는 사례만. 별 수는 shields.io 라이브 뱃지로 자동 갱신.

---

## Quick Pick

| 만드는 것 | 컨벤션 | 가장 잘 알려진 사례 |
|---|---|---|
| 도구 X의 친근한 플러그인 매니저 | `oh-my-X` | [`oh-my-zsh`](https://github.com/ohmyzsh/ohmyzsh) ![](https://img.shields.io/github/stars/ohmyzsh/ohmyzsh?style=social) |
| 주제 X의 큐레이션 링크 모음 | `awesome-X` | [`vinta/awesome-python`](https://github.com/vinta/awesome-python) ![](https://img.shields.io/github/stars/vinta/awesome-python?style=social) |
| 폐쇄형 제품의 OSS 대안 | `OpenX` | [`Open WebUI`](https://github.com/open-webui/open-webui) ![](https://img.shields.io/github/stars/open-webui/open-webui?style=social) |
| 개방형 표준/스펙 | `OpenX` | [`OpenAPI`](https://github.com/OAI/OpenAPI-Specification) |
| 저수준 시스템 라이브러리 | `libX` | [`libuv`](https://github.com/libuv/libuv) ![](https://img.shields.io/github/stars/libuv/libuv?style=social) |
| 고전 도구의 모던 리부트 | `neo-X` | [`neovim`](https://github.com/neovim/neovim) ![](https://img.shields.io/github/stars/neovim/neovim?style=social) |
| `npm create`용 프로젝트 스캐폴더 | `create-X` | [`create-react-app`](https://github.com/facebook/create-react-app) ![](https://img.shields.io/github/stars/facebook/create-react-app?style=social) |
| 더 가벼운 대체 라이브러리 | `nano-X` / `tiny-X` | [`nanoid`](https://github.com/ai/nanoid) ![](https://img.shields.io/github/stars/ai/nanoid?style=social) |
| Llama 모델 위 LLM 도구 | `*llama*` | [`ollama`](https://github.com/ollama/ollama) ![](https://img.shields.io/github/stars/ollama/ollama?style=social) |
| 멀티 모듈 SDK | `X-kit` | [`SvelteKit`](https://github.com/sveltejs/kit) ![](https://img.shields.io/github/stars/sveltejs/kit?style=social) |
| 터미널 도구 | `X-cli` | [`aws-cli`](https://github.com/aws/aws-cli) ![](https://img.shields.io/github/stars/aws/aws-cli?style=social) |
| 자동화 봇 | `X-bot` | [`hubot`](https://github.com/hubotio/hubot) ![](https://img.shields.io/github/stars/hubotio/hubot?style=social) |
| 인프라/플랫폼 스택 | `X-stack` | [`OpenStack`](https://github.com/openstack/openstack) ![](https://img.shields.io/github/stars/openstack/openstack?style=social) |
| 경량/임베디드 변형 | `X-lite` | [`SQLite`](https://github.com/sqlite/sqlite) ![](https://img.shields.io/github/stars/sqlite/sqlite?style=social) |
| LLM 에이전트 / 앱 | `X-gpt` | [`AutoGPT`](https://github.com/Significant-Gravitas/AutoGPT) ![](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=social) |
| 중국 OSS의 fish 네이밍 클러스터 🐟 | `*-fish` | [`MiroFish`](https://github.com/666ghj/MiroFish) ![](https://img.shields.io/github/stars/666ghj/MiroFish?style=social) |

---

## Prefix

### `oh-my-*`

친근한 플러그인/테마 매니저.

- **When**: 진입장벽 높은 도구(셸, 에디터, AI 에이전트 런타임)에 친근한 커뮤니티 프레임워크를 만들어 입문 장벽을 낮추고 싶을 때.
- **Origin**: [`ohmyzsh/ohmyzsh`](https://github.com/ohmyzsh/ohmyzsh) (2009.08, Robby Russell). [Open Source Stories 인터뷰](https://www.opensourcestories.org/stories/2023/robby-russell-ohmyzsh/)에서 그는 한 달 전에 시작한 사이드 프로젝트 *Oh My Science*에서 이름을 가져왔다고 밝혔다.
- **2025–2026 부흥기**: AI 에이전트 시대에 새로운 세대 등장 — `oh-my-openagent`, `oh-my-codex`, `oh-my-claudecode`. LLM 에이전트 런타임에 같은 친근한-프레임워크 패턴을 적용.

**Notable repos:**
- [`ohmyzsh/ohmyzsh`](https://github.com/ohmyzsh/ohmyzsh) ![](https://img.shields.io/github/stars/ohmyzsh/ohmyzsh?style=social)
- [`code-yeongyu/oh-my-openagent`](https://github.com/code-yeongyu/oh-my-openagent) ![](https://img.shields.io/github/stars/code-yeongyu/oh-my-openagent?style=social)
- [`Yeachan-Heo/oh-my-claudecode`](https://github.com/Yeachan-Heo/oh-my-claudecode) ![](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-claudecode?style=social)
- [`Yeachan-Heo/oh-my-codex`](https://github.com/Yeachan-Heo/oh-my-codex) ![](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-codex?style=social)
- [`JanDeDobbeleer/oh-my-posh`](https://github.com/JanDeDobbeleer/oh-my-posh) ![](https://img.shields.io/github/stars/JanDeDobbeleer/oh-my-posh?style=social)

---

### `awesome-*`

큐레이션 링크 모음.

- **When**: 단일 주제의 링크 README를 만들고 [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md)를 따를 때.
- **Origin**: [`sindresorhus/awesome`](https://github.com/sindresorhus/awesome) (2014, Sindre Sorhus) — parent index. GitHub에서 가장 많은 별을 받은 비-코드 레포 중 하나.
- **피해야 할 때**: Manifesto를 따르지 않을 거면 prefix를 쓰지 말 것.

**Notable repos:**
- [`vinta/awesome-python`](https://github.com/vinta/awesome-python) ![](https://img.shields.io/github/stars/vinta/awesome-python?style=social)
- [`awesome-selfhosted/awesome-selfhosted`](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://img.shields.io/github/stars/awesome-selfhosted/awesome-selfhosted?style=social)
- [`avelino/awesome-go`](https://github.com/avelino/awesome-go) ![](https://img.shields.io/github/stars/avelino/awesome-go?style=social)
- [`jaywcjlove/awesome-mac`](https://github.com/jaywcjlove/awesome-mac) ![](https://img.shields.io/github/stars/jaywcjlove/awesome-mac?style=social)
- [`rust-unofficial/awesome-rust`](https://github.com/rust-unofficial/awesome-rust) ![](https://img.shields.io/github/stars/rust-unofficial/awesome-rust?style=social)

> [`public-apis/public-apis`](https://github.com/public-apis/public-apis), [`EbookFoundation/free-programming-books`](https://github.com/EbookFoundation/free-programming-books) 같은 거대 큐레이션 리스트는 awesome 정신은 따르지만 이름에 prefix가 안 붙어 있어 — "awesome-스러운" 리스트지 네이밍 컨벤션 사례는 아니다.

---

### `Open*`

같은 prefix, 두 가지 의미.

#### (a) 개방형 표준
- **When**: 커뮤니티가 만든 프로토콜/API 스펙을 공개할 때.
- **Origin**: [`OpenAPI`](https://github.com/OAI/OpenAPI-Specification) (2015, Linux Foundation). Swagger 스펙(Tony Tam / Wordnik, 2011)이 SmartBear 인수를 거쳐 LF에 기증되며 출범.

#### (b) 오픈소스 대안
- **When**: 폐쇄형/재라이선스된 제품을 포크해 "이게 오픈"임을 알릴 때. 2020년대 사례 다수는 source-available 라이선스(SSPL, BUSL, ELv2, RSAL) 전환에 대한 커뮤니티 대응.
- **계보**: 패턴 자체는 최근 라이선스 전환 사태보다 훨씬 오래됐다 — OpenSSH(1999), OpenJDK(2007), OpenSearch(2021, Elasticsearch fork) 등이 모두 선행.
- **2020년대 대표 사례**: [`OpenTofu`](https://github.com/opentofu/opentofu) — HashiCorp가 Terraform을 2023.08.10 BUSL로 전환하자 2023.08.25 fork 발표, 같은 해 9월 Linux Foundation 산하로 편입.

**Notable repos:**
- [`open-webui/open-webui`](https://github.com/open-webui/open-webui) ![](https://img.shields.io/github/stars/open-webui/open-webui?style=social)
- [`All-Hands-AI/OpenHands`](https://github.com/All-Hands-AI/OpenHands) ![](https://img.shields.io/github/stars/All-Hands-AI/OpenHands?style=social)
- [`opentofu/opentofu`](https://github.com/opentofu/opentofu) ![](https://img.shields.io/github/stars/opentofu/opentofu?style=social)
- [`OAI/OpenAPI-Specification`](https://github.com/OAI/OpenAPI-Specification) ![](https://img.shields.io/github/stars/OAI/OpenAPI-Specification?style=social)

---

### `lib*`

저수준 시스템 라이브러리.

- **When**: 다른 프로그램이 링크해 쓰는 빌딩 블록을 C/C++/Rust로 만들 때. 단독 실행 바이너리가 아님을 의미.
- **Origin**: Unix 전통(`libc`, `libm`).
- **Note**: `lib*`은 저수준, `*-kit`은 그 위의 SDK.

**Notable repos:**
- [`libuv/libuv`](https://github.com/libuv/libuv) ![](https://img.shields.io/github/stars/libuv/libuv?style=social)
- [`jedisct1/libsodium`](https://github.com/jedisct1/libsodium) ![](https://img.shields.io/github/stars/jedisct1/libsodium?style=social)
- [`libgit2/libgit2`](https://github.com/libgit2/libgit2) ![](https://img.shields.io/github/stars/libgit2/libgit2?style=social)

---

### `neo-*`

오래된 도구의 모던 리부트.

- **When**: 원조 X는 여전히 작동하지만 낡았고, 호환성을 일부 유지한 모던 포크를 만들 때.
- **피해야 할 때**: 대체할 원본이 없을 때 — `neo-`는 선행자가 있다는 뜻.

**Notable repos:**
- [`neovim/neovim`](https://github.com/neovim/neovim) ![](https://img.shields.io/github/stars/neovim/neovim?style=social)
- [`NeogitOrg/neogit`](https://github.com/NeogitOrg/neogit) ![](https://img.shields.io/github/stars/NeogitOrg/neogit?style=social)
- [`neomutt/neomutt`](https://github.com/neomutt/neomutt) ![](https://img.shields.io/github/stars/neomutt/neomutt?style=social)

---

### `create-*`

프로젝트 스캐폴더.

- **When**: 사용자가 `npm create X`로 새 프로젝트를 부트스트랩하게 하고 싶을 때. npm/pnpm/yarn이 `create-X`로 자동 resolve — 미적이 아니라 **기능적** 컨벤션.
- **Origin**: [`create-react-app`](https://github.com/facebook/create-react-app) (2016.07.22, Facebook; 2025.02.14 공식 deprecated).

**Notable repos:**
- [`facebook/create-react-app`](https://github.com/facebook/create-react-app) ![](https://img.shields.io/github/stars/facebook/create-react-app?style=social) (deprecated)
- [`t3-oss/create-t3-app`](https://github.com/t3-oss/create-t3-app) ![](https://img.shields.io/github/stars/t3-oss/create-t3-app?style=social)
- [`tauri-apps/create-tauri-app`](https://github.com/tauri-apps/create-tauri-app) ![](https://img.shields.io/github/stars/tauri-apps/create-tauri-app?style=social)

> 대부분의 모던 `create-X` 스캐폴더는 부모 프레임워크의 모노레포 안에 들어 있다 — `create-next-app`은 [`vercel/next.js`](https://github.com/vercel/next.js), `create-vite`는 [`vitejs/vite`](https://github.com/vitejs/vite), `create-expo-app`은 [`expo/expo`](https://github.com/expo/expo). 컨벤션은 기능적으로 작동하지만 레포 이름 표면에는 잘 드러나지 않는다.

---

### `nano-` / `micro-` / `tiny-` / `mini-*`

사이즈 강조.

- **When**: 명백한 대안보다 실제로 작고, 그게 핵심 셀링포인트일 때.
- **느슨한 크기 감각** (엄밀한 표준 아님): `nano / tiny / mini / micro` 모두 "작음"을 강조하는 표현이지만, `nano`·`micro`는 SI 접두어, `tiny`·`mini`는 일반 형용사라 엄격한 위계로 읽지 말 것.
- **Origin**: [`ai/nanoid`](https://github.com/ai/nanoid) — 118 bytes (minified + brotli, uuid 423 bytes 대비).

**Notable repos:**
- [`ai/nanoid`](https://github.com/ai/nanoid) ![](https://img.shields.io/github/stars/ai/nanoid?style=social)
- [`karpathy/nanoGPT`](https://github.com/karpathy/nanoGPT) ![](https://img.shields.io/github/stars/karpathy/nanoGPT?style=social) — ~300줄짜리 미니멀 GPT 구현
- [`nanostores/nanostores`](https://github.com/nanostores/nanostores) ![](https://img.shields.io/github/stars/nanostores/nanostores?style=social)
- [`developit/microbundle`](https://github.com/developit/microbundle) ![](https://img.shields.io/github/stars/developit/microbundle?style=social)
- [`micromatch/micromatch`](https://github.com/micromatch/micromatch) ![](https://img.shields.io/github/stars/micromatch/micromatch?style=social)

---

### `llama-*` / `*-llama` / `*llama*`

Meta Llama 모델 기반 LLM 도구. 2023.02 LLaMA 공개 이후 폭증.

- **When**: Llama 패밀리 위에 런타임/인프라/파인튜닝/앱을 만들 때.
- **Note**: Meta, ggml-org, 외부 스타트업, 인디 개발자 등 무관한 조직들 사이에서 자생적으로 정착 — 단일 브랜드가 아니라 진짜 컨벤션.

**Notable repos:**
- [`ollama/ollama`](https://github.com/ollama/ollama) ![](https://img.shields.io/github/stars/ollama/ollama?style=social)
- [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) ![](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social)
- [`run-llama/llama_index`](https://github.com/run-llama/llama_index) ![](https://img.shields.io/github/stars/run-llama/llama_index?style=social)
- [`hiyouga/LLaMA-Factory`](https://github.com/hiyouga/LLaMA-Factory) ![](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=social)
- [`Mozilla-Ocho/llamafile`](https://github.com/Mozilla-Ocho/llamafile) ![](https://img.shields.io/github/stars/Mozilla-Ocho/llamafile?style=social)

---

### 그 외 알아둘 prefix

| Prefix | 의미 | 대표 사례 |
|---|---|---|
| `hyper-*` | 빠르거나 강력한 | [`vercel/hyper`](https://github.com/vercel/hyper) ![](https://img.shields.io/github/stars/vercel/hyper?style=social) |
| `meta-*` | 다른 것들에 대한 도구; 집계 | [`metabase/metabase`](https://github.com/metabase/metabase) ![](https://img.shields.io/github/stars/metabase/metabase?style=social) |
| `proto-*` | 프로토콜 (또는 Proton) | [`protocolbuffers/protobuf`](https://github.com/protocolbuffers/protobuf) ![](https://img.shields.io/github/stars/protocolbuffers/protobuf?style=social) |

---

## Suffix

### `*-cli`

터미널 도구.

- **When**: 같은 브랜드의 SDK/GUI/서비스가 따로 있고, 셸에서 실행하는 바이너리임을 명시할 때. CLI 단독 브랜드면 짧은 이름(`gh`, `bat`, `fd`)이 더 깔끔.
- **Origin**: GitHub 이전부터 (Heroku CLI 2009, Azure CLI 2011). [`aws/aws-cli`](https://github.com/aws/aws-cli) (2013)가 가장 많이 인용되는 대중화 사례.

**Notable repos:**
- [`aws/aws-cli`](https://github.com/aws/aws-cli) ![](https://img.shields.io/github/stars/aws/aws-cli?style=social)

> 정작 `*-cli` 이름 그대로 prominent한 단독 레포는 의외로 적다. 모던 CLI는 짧은 브랜드명([`cli/cli`](https://github.com/cli/cli)이 `gh`, `vercel/vercel`, `bat`, `fd`)을 쓰거나 부모 모노레포의 패키지로 들어간다 — 컨벤션은 널리 쓰이지만 레포 이름엔 잘 안 박힌다.

---

### `*-kit`

멀티 모듈 SDK.

- **When**: 단일 라이브러리가 아니라 빌딩 블록 묶음을 배포할 때. "배터리 포함" 시그널.
- **Origin**: NeXTSTEP **AppKit** (1988) — 프레임워크-as-kit 관용구의 시작. iOS UIKit (2008)으로 계승.
- **GitHub OSS 대중화**: [`reduxjs/redux-toolkit`](https://github.com/reduxjs/redux-toolkit) (2019, 옛 "Redux Starter Kit"), [`sveltejs/kit`](https://github.com/sveltejs/kit) (2020.10 공개, 1.0 2022.12).

**Notable repos:**
- [`sveltejs/kit`](https://github.com/sveltejs/kit) ![](https://img.shields.io/github/stars/sveltejs/kit?style=social)
- [`reduxjs/redux-toolkit`](https://github.com/reduxjs/redux-toolkit) ![](https://img.shields.io/github/stars/reduxjs/redux-toolkit?style=social)
- [`reown-com/appkit`](https://github.com/reown-com/appkit) ![](https://img.shields.io/github/stars/reown-com/appkit?style=social)

---

### `*-bot`

자동화 에이전트.

- **When**: 라이브러리가 아니라 스스로 행동하는 프로젝트(채팅, GitHub PR, CI 등).
- **Origin (GitHub)**: [`hubotio/hubot`](https://github.com/hubotio/hubot) — GitHub 내부 챗봇이 2011년 오픈소스화. `*-bot` 자체는 1990년대 IRC 봇 명명 관습 계승.

**Notable repos:**
- [`hubotio/hubot`](https://github.com/hubotio/hubot) ![](https://img.shields.io/github/stars/hubotio/hubot?style=social)
- [`probot/probot`](https://github.com/probot/probot) ![](https://img.shields.io/github/stars/probot/probot?style=social)

> `*-cli`와 마찬가지로, `*-bot` suffix는 **org 이름**(`probot`, `dependabot`, `renovatebot`, `hubotio`)에서 더 자주 보이고 레포 이름에는 잘 안 붙는다 — 봇이 자기 브랜드가 되면 보통 suffix를 떼어낸다. [`renovatebot/renovate`](https://github.com/renovatebot/renovate)가 대표적: org는 컨벤션을 따르지만 레포는 안 따른다.

---

### `*-stack`

"여러 레이어를 묶었다"는 두 가지 의미.

- **(a) 인프라/플랫폼 스택**: 함께 작동하는 서비스 묶음. [`openstack/openstack`](https://github.com/openstack/openstack)이 대표적 — 데이터센터의 컴퓨트·스토리지·네트워킹을 제어하는 cloud OS이지 웹앱 스캐폴드는 아니다.
- **(b) 웹/앱 스택의 브랜딩 라벨**: 특정 조합(프론트 + 백 + DB + ORM 등)을 가리키는 마케팅 용어. T3 Stack, MEAN stack, LAMP stack 등 — 보통 레포 이름보다는 브랜드 표현.

**Notable repos:**
- [`openstack/openstack`](https://github.com/openstack/openstack) ![](https://img.shields.io/github/stars/openstack/openstack?style=social)

> 브랜딩 라벨은 정작 레포 이름에 잘 안 들어간다. T3 Stack은 [`t3-oss/create-t3-app`](https://github.com/t3-oss/create-t3-app)에, MEAN은 [`linnovate/mean`](https://github.com/linnovate/mean)에 — suffix는 마케팅에 박히지 URL에는 안 박힌다.

---

### `*-gpt` / `*GPT`

LLM 기반 앱과 에이전트. ChatGPT 출시(2022.11) 이후 2023.03–04에 폭증.

- **When**: ChatGPT급 모델을 테마로 한 LLM 애플리케이션, 에이전트, 래퍼를 배포할 때.
- **Note**: Significant-Gravitas, Anton Osika, Nomic AI, Zylon 등 무관한 저자들 사이에서 자생 — 진짜 수렴 컨벤션.

**Notable repos:**
- [`Significant-Gravitas/AutoGPT`](https://github.com/Significant-Gravitas/AutoGPT) ![](https://img.shields.io/github/stars/Significant-Gravitas/AutoGPT?style=social)
- [`nomic-ai/gpt4all`](https://github.com/nomic-ai/gpt4all) ![](https://img.shields.io/github/stars/nomic-ai/gpt4all?style=social)
- [`AntonOsika/gpt-engineer`](https://github.com/AntonOsika/gpt-engineer) ![](https://img.shields.io/github/stars/AntonOsika/gpt-engineer?style=social)
- [`zylon-ai/private-gpt`](https://github.com/zylon-ai/private-gpt) ![](https://img.shields.io/github/stars/zylon-ai/private-gpt?style=social)

---

### 그 외 알아둘 suffix

| Suffix | 의미 | 대표 사례 |
|---|---|---|
| `*-hub` | 중앙 레지스트리 / 멀티유저 플랫폼 | [`jupyterhub/jupyterhub`](https://github.com/jupyterhub/jupyterhub) ![](https://img.shields.io/github/stars/jupyterhub/jupyterhub?style=social) |
| `*-lite` | 경량/임베디드 변형 | [`sqlite/sqlite`](https://github.com/sqlite/sqlite) ![](https://img.shields.io/github/stars/sqlite/sqlite?style=social) — "lite = 가볍고 임베디드" 네이밍 감각의 역사적 예시 (축소판 fork가 아님) |
| `*-x` / `*X` | 확장 / 시리즈 / 실험적 | [`statelyai/xstate`](https://github.com/statelyai/xstate) ![](https://img.shields.io/github/stars/statelyai/xstate?style=social), [`nrwl/nx`](https://github.com/nrwl/nx) ![](https://img.shields.io/github/stars/nrwl/nx?style=social) |
| `*-rs` / `*-py` / `*-go` / `*-js` | 언어 포팅 / 바인딩 | 2024+ 트렌드: suffix 빼고 새 이름(`ripgrep`, `bat`, `fd`) |

---

## 도구 종속 패턴

일반 네이밍 컨벤션이 아니라 **특정 도구가 강제하거나 그 생태계에서 굳어진 관례**. 일부는 자동 발견 때문에 필수, 일부는 호환성 시그널에 가깝다. 해당 도구를 쓸 때만 따른다.

| 패턴 | 도구 | 이유 |
|---|---|---|
| `eslint-plugin-X`, `babel-plugin-X` | ESLint / Babel | 자동 발견 — 필수 |
| `vite-plugin-X`, `rollup-plugin-X` | Vite / Rollup | 관례 |
| `@scope/X` | npm | 스코프 패키지 |
| `react-X`, `next-X`, `vue-X` | 프레임워크 | 호환성 시그널 |
| `use-X` | React | Hook |
| `*-action` | GitHub Actions | Action 패키지 |
| `homebrew-*` | Homebrew | Tap 저장소 |
| `*-vim`, `*.nvim`, `nvim-*` | Vim / Neovim | 플러그인 |

---

## 보너스: `*-fish` — 작지만 실재하는 중국 OSS 클러스터

`*-fish`는 글로벌 컨벤션은 아니지만, 중국 OSS에서 식별 가능한 미니 클러스터. 주로 **한 명의 prolific 인디 개발자(666ghj / Guo Hangjiang)**와 **[Xianyu (闲鱼, "Idle Fish")](https://www.alibabagroup.com/en-US/about-alibaba-businesses-1747081802473799680)** 생태계(알리바바의 C2C 중고 마켓플레이스, 영문 브랜드 "Goofish")가 추동.

**문화적 배경**: 중국어에서 **鱼**(*yú*, "물고기")는 **余**(*yú*, "잉여 · 풍요")의 동음이의어로, 새해 인사 **年年有余** (*nián nián yǒu yú*)와 식탁의 통생선 풍습의 어원. 다만 Xianyu 자체의 어원은 "유휴 물품(idle goods)" 마켓플레이스에서 왔고, 풍요 동음이의와는 별개 — 즉 이 클러스터는 민속보다 브랜드 spillover 성격이 강함.

**Notable repos:**
- [`666ghj/MiroFish`](https://github.com/666ghj/MiroFish) ![](https://img.shields.io/github/stars/666ghj/MiroFish?style=social) — 멀티 에이전트 swarm-intelligence 예측 엔진 (2025.12, BettaFish 후속)
- [`666ghj/BettaFish`](https://github.com/666ghj/BettaFish) ![](https://img.shields.io/github/stars/666ghj/BettaFish?style=social) — "微舆", 중국·국제 SNS 플랫폼 멀티 에이전트 여론 분석 (2024)
- [`fishaudio/fish-speech`](https://github.com/fishaudio/fish-speech) ![](https://img.shields.io/github/stars/fishaudio/fish-speech?style=social) — 오픈소스 TTS / 보이스 클로닝. [Hanabi AI](https://hanabi.ai/) / Fish Audio 음성 합성 생태계의 일부
- [`Usagi-org/ai-goofish-monitor`](https://github.com/Usagi-org/ai-goofish-monitor) ![](https://img.shields.io/github/stars/Usagi-org/ai-goofish-monitor?style=social) — Playwright + LLM로 자연어 쿼리 기반 Xianyu 매물 모니터링 (2025)
- [`alibaba/fish-redux`](https://github.com/alibaba/fish-redux) ![](https://img.shields.io/github/stars/alibaba/fish-redux?style=social) — Alibaba Xianyu 팀의 Flutter Redux 프레임워크 (2019; **`master` 기준 2021년 이후 커밋 없음**)
