# TM-59

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/hero-dark.svg?v=9e97e12a90">
  <img src="profile-assets/brand/hero-light.svg?v=fb5b4d59d0" alt="TM-59: software, infrastructure and AI. Four signal lanes: local retrieval, infrastructure, physics in C and games" width="1200">
</picture>

<p>
<a href="https://math.cloud-tm.com/"><img src="profile-assets/brand/badge-math.svg?v=5cf20d8880" alt="Math Practice" height="32" width="184"></a>
<a href="https://soraniwa.cloud-tm.com/"><img src="profile-assets/brand/badge-soraniwa.svg?v=a0594388d2" alt="Soraniwa" height="32" width="144"></a>
<a href="#physics-simulators-in-c--c言語の物理シミュレータ"><img src="profile-assets/brand/badge-physics.svg?v=85a02ac47a" alt="Physics in C" height="32" width="160"></a>
<a href="skills"><img src="profile-assets/brand/badge-skills.svg?v=88559142b9" alt="Skills" height="32" width="112"></a>
</p>

<table><tr>
<td width="33%" align="center" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/scene-index-dark.svg?v=20d82d7a64">
  <img src="profile-assets/brand/scene-index-light.svg?v=004ce3fbb4" alt="Isometric towers of a local index; one lit tower sends a beam to a document card" width="260">
</picture>
</td>
<td width="33%" align="center" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/scene-orbit-dark.svg?v=f3c56ae3dd">
  <img src="profile-assets/brand/scene-orbit-light.svg?v=5f7ab9715d" alt="A shaded planet over a perspective grid with a moon passing behind and in front" width="260">
</picture>
</td>
<td width="33%" align="center" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/brand/scene-island-dark.svg?v=2f92649b3b">
  <img src="profile-assets/brand/scene-island-light.svg?v=0d6c4977e1" alt="An isometric voxel island with water, a tree, a flag and a hopping character" width="260">
</picture>
</td>
</tr></table>

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Engineering / 開発領域

Six areas of work and the tools each runs on. / 6 つの領域と、それを動かす道具。

<table>
<tr>
<td width="33%" valign="top"><strong>Cloud infrastructure</strong><br><sub>インフラ開発</sub><br>Terraform · Azure · Cloudflare</td>
<td width="33%" valign="top"><strong>Reliability & operations</strong><br><sub>運用保守</sub><br>Linux · Python · GitHub Actions</td>
<td width="33%" valign="top"><strong>Generative AI engineering</strong><br><sub>生成AI活用・開発</sub><br>Claude Code · Codex · Ollama · RAG</td>
</tr>
<tr>
<td width="33%" valign="top"><strong>Machine learning & MLOps</strong><br><sub>機械学習・モデル運用</sub><br>PyTorch · scikit-learn · MLflow · Databricks</td>
<td width="33%" valign="top"><strong>Application & API engineering</strong><br><sub>アプリケーション・API開発</sub><br>TypeScript · React · Python · SQL</td>
<td width="33%" valign="top"><strong>Systems & performance</strong><br><sub>システム開発・性能改善</sub><br>C++ · C# · WebAssembly · Unity</td>
</tr>
</table>

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Languages & activity / 言語と活動

Updated daily from owned repositories. / 所有リポジトリから毎日更新。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/languages-dark.svg?v=4a9b73ae7a">
  <img src="profile-assets/languages-light.svg?v=652c30d92a" alt="Languages by code size" width="495">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-assets/contrib-3d-dark.svg?v=c6ba1c8665">
  <img src="profile-assets/contrib-3d-light.svg?v=899dc30db1" alt="3D contribution graph" width="840">
</picture>

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Local document retrieval / ローカル文書検索

Start with scoped evidence, then check the current source. / 範囲を絞って根拠を探し、現在の原文と照合。

- **Evaluation:** sqlite-vec / pgvector and bge-m3 / Qwen3 Embedding, compared with the same documents and questions. / 同じ文書・問いでDBとモデルを比較。
- **Operation:** hash-based incremental updates, a daily timer and source freshness checks. / 差分更新・日次実行・原文の更新確認。
- **Privacy:** documents, embeddings and indexes stay on the PC. / 文書・埋め込み・索引はPC内で保持。

<details>
<summary>How a question is answered / 問いに答えるまで</summary>

```mermaid
flowchart LR
  A["Owned documents / 自分の文書"] --> B["Local embeddings / 端末内で埋め込み"]
  B --> C["Local index / 端末内の索引"]
  Q["Question + scope / 問いと範囲"] --> C
  C --> D["Source file + lines / 根拠のファイルと行"]
  D --> E["Verify current source / 現在の原文を確認"]
```

</details>

## Projects in progress / 進行中のプロジェクト

Not finished yet, so not claimed above. / 未完のため、上では成果に数えない。

- Web & APIs / Web・API
- Local AI & OCR / 検索・文字認識
- Training → registry → inference / 学習から推論

<img src="profile-assets/brand/divider.svg?v=78ab0669a7" alt="" width="100%">

## Physics simulators in C / C言語の物理シミュレータ

Interactive models, tested against theory. / 操作して観察、理論と照合。

<table>
<tr>
<td width="33%" valign="top"><a href="https://github.com/TM-59/current-swimmer"><img alt="Fluid dynamics / 流体力学" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-current-swimmer.gif" width="280"></a><br><a href="https://github.com/TM-59/current-swimmer">current-swimmer</a><br><sub>Steer a swimmer through a Stable Fluids flow and watch its wake.<br>水中の生物を操作し、後流を観察。</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/lift-pilot"><img alt="Flight dynamics / 飛行力学" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-lift-pilot.gif" width="280"></a><br><a href="https://github.com/TM-59/lift-pilot">lift-pilot</a><br><sub>Fly a glider with stall; the phugoid period matches Lanchester's formula.<br>滑空機を操縦。フゴイド周期が理論式と一致。</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/gravity-well"><img alt="Gravity and orbits / 重力・軌道" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-gravity-well.gif" width="280"></a><br><a href="https://github.com/TM-59/gravity-well">gravity-well</a><br><sub>Pilot a spacecraft; the Hohmann transfer reproduces the textbook delta-v.<br>探査機を操作。ホーマン遷移が理論値どおり。</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://github.com/TM-59/relativity-rider"><img alt="Special relativity / 特殊相対論" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-relativity-rider.gif" width="280"></a><br><a href="https://github.com/TM-59/relativity-rider">relativity-rider</a><br><sub>Ride a 1 g rocket to 4.2 ly: 3.53 yr on board, 5.82 yr on Earth.<br>1 g で 4.2 光年。船内 3.53 年、地球 5.82 年。</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/quantum-wave-hopper"><img alt="Quantum mechanics / 量子力学" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-quantum-wave-hopper.gif" width="280"></a><br><a href="https://github.com/TM-59/quantum-wave-hopper">quantum-wave-hopper</a><br><sub>Tune a barrier for a wave packet; tunnelling matches theory within 0.3%.<br>障壁を操作。トンネル透過率が理論と 0.3% 以内。</sub></td>
<td width="33%" valign="top"><a href="https://github.com/TM-59/field-ripple"><img alt="Field theory / 場の理論" src="https://github.com/TM-59/TM-59/releases/download/showcase/physics-field-ripple.gif" width="280"></a><br><a href="https://github.com/TM-59/field-ripple">field-ripple</a><br><sub>Push a sine-Gordon kink; it contracts like a relativistic particle.<br>場のキンクを押す。ローレンツ収縮を確認。</sub></td>
</tr>
</table>

## Live products / 公開中のサービス

Two public services you can open now. / いま開ける 2 つのサービス。

<table><tr>
<td width="50%" valign="top"><a href="https://math.cloud-tm.com/"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-math.png" alt="Math Practice" width="420"></a><br><strong><a href="https://math.cloud-tm.com/">Math Practice</a></strong> · Guided practice / 問題演習</td>
<td width="50%" valign="top"><a href="https://soraniwa.cloud-tm.com/"><img src="https://github.com/TM-59/TM-59/releases/download/showcase/profile-sound.png" alt="Soraniwa" width="420"></a><br><strong><a href="https://soraniwa.cloud-tm.com/">Soraniwa</a></strong> · Ambient audio / 環境音ミキサー</td>
</tr></table>

<sub>Updated 2026-12-26 12:09 JST</sub>

<details>
<summary>Experience &amp; skills / 経歴とスキル</summary>

<!-- skills:start -->

## Experience / 経歴

| Period / 期間 | Type / 区分 | Industry / 業種業態 | Efficiency / 効率化 | Automation / 自動化 | ML | AI use / AI利用 |
|---|---|---|:-:|:-:|:-:|:-:|
| 2014-10〜2017-10 | 企業・研究 / Company or research | 学術研究 / Academic research | × | × | × | × |
| 2019-10〜2023-06 | 企業 / Company | 受託開発(業務システム) / Contract development (business systems) | ○ | ○ | × | × |
| 2023-07〜2023-09 | 企業 / Company | 金融(市場分析) / Finance (market analysis) | × | ○ | ○ | × |
| 2023-10〜2024-06 | 企業 / Company | 教育(EdTech) / Education (EdTech) | × | × | × | ○ |
| 2024-07〜2025-02 | 企業 / Company | メディア(動画) / Media (video) | ○ | × | ○ | × |
| 2024-09〜2025-03 | 企業 / Company | AI 基盤ソフトウェア / AI infrastructure software | ○ | ○ | ○ | × |
| 2025-04〜2025-12 | 企業 / Company | 契約・決済 / Contracts and payments | ○ | ○ | × | ○ |
| 2025-11〜2025-12 | 企業 / Company | 学術研究 / Academic research | ○ | × | × | × |
| 2026-01〜2026-05 | 企業 / Company | 人事・勤怠(HR SaaS) / HR and attendance (SaaS) | ○ | ○ | × | ○ |
| 2026-06〜2026-09 | 企業 / Company | 物流 / Logistics | × | ○ | × | ○ |
| — | 個人開発 / Personal | 開発・保守の基盤(AI エージェントの運用) / Dev and maintenance platform (AI agent operations) | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 開発・保守の基盤(ローカル LLM と検索) / Dev and maintenance platform (local LLM and retrieval) | ○ | ○ | ○ | ○ |
| — | 個人開発 / Personal | ゲーム / Games | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 教育・生活の Web サービス / Web services for learning and daily life | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 機械学習の運用の検証 / ML operations validation | ○ | ○ | ○ | ○ |
| — | 個人開発 / Personal | 判断の検査(論理・因果) / Decision checking (logic and causality) | ○ | × | ○ | ○ |
| — | 個人開発 / Personal | インフラ / Infrastructure | ○ | ○ | × | ○ |
| — | 個人開発 / Personal | 教育・学習(物理シミュレータ) / Learning (physics simulators) | ○ | × | × | ○ |

## Skills / スキル

Agent Skills (`SKILL.md`) for the languages, technologies and certifications used across this account: defaults, verification steps and pitfalls from real work. Format and rules: [spec](docs/spec.md) · [architecture](docs/architecture.md).
<sub>各言語・技術要素・資格を使いこなすための SKILL.md。既定の進め方・検証・落とし穴をまとめています。</sub>

### Languages / 言語

[Bash](skills/languages/bash/SKILL.md) · [C](skills/languages/c/SKILL.md) · [C++](skills/languages/cpp/SKILL.md) · [C# on .NET](skills/languages/csharp/SKILL.md) · [Dart and Flutter](skills/languages/dart/SKILL.md) · [Elixir, Phoenix and OTP](skills/languages/elixir/SKILL.md) · [Go](skills/languages/go/SKILL.md) · [Java](skills/languages/java/SKILL.md) · [JavaScript](skills/languages/javascript/SKILL.md) · [Julia](skills/languages/julia/SKILL.md) · [Kotlin (JVM)](skills/languages/kotlin/SKILL.md) · [PHP with Laravel](skills/languages/php/SKILL.md) · [Python](skills/languages/python/SKILL.md) · [R](skills/languages/r/SKILL.md) · [Ruby on Rails](skills/languages/ruby/SKILL.md) · [Rust](skills/languages/rust/SKILL.md) · [Swift (packages and command-line tools)](skills/languages/swift/SKILL.md) · [TypeScript](skills/languages/typescript/SKILL.md) · [Visual Basic .NET](skills/languages/vbnet/SKILL.md) · [x86-64 assembly (Linux, no libc)](skills/languages/x86-64-assembly/SKILL.md)

### Technologies / 技術

[Working with AI coding agents](skills/tech/ai-coding-agents/SKILL.md) · [Azure Static Web Apps](skills/tech/azure-static-web-apps/SKILL.md) · [Canvas 2D games](skills/tech/canvas-2d/SKILL.md) · [Chrome extensions (Manifest V3)](skills/tech/chrome-extension-mv3/SKILL.md) · [Cloudflare Pages (+ Functions, D1)](skills/tech/cloudflare-pages/SKILL.md) · [Databricks](skills/tech/databricks/SKILL.md) · [Dependabot at scale](skills/tech/dependabot/SKILL.md) · [Docker](skills/tech/docker/SKILL.md) · [GitHub Actions on a budget](skills/tech/github-actions/SKILL.md) · [Google Apps Script with clasp](skills/tech/google-apps-script/SKILL.md) · [Japanese open map data (GSI tiles, PLATEAU)](skills/tech/gsi-map-tiles/SKILL.md) · [Kubernetes](skills/tech/kubernetes/SKILL.md) · [Local RAG (embeddings + SQLite + local LLM)](skills/tech/local-rag/SKILL.md) · [MLflow](skills/tech/mlflow/SKILL.md) · [Numerical simulation](skills/tech/numerical-simulation/SKILL.md) · [OCR pipelines](skills/tech/ocr/SKILL.md) · [Ollama (local LLMs)](skills/tech/ollama/SKILL.md) · [Playwright](skills/tech/playwright/SKILL.md) · [PostgreSQL](skills/tech/postgresql/SKILL.md) · [PyTorch (CPU-first)](skills/tech/pytorch/SKILL.md) · [Raylib-cs (C# desktop games)](skills/tech/raylib-cs/SKILL.md) · [raylib + Emscripten](skills/tech/raylib-emscripten/SKILL.md) · [React + Vite](skills/tech/react-vite/SKILL.md) · [Service worker and offline use](skills/tech/service-worker-offline/SKILL.md) · [Streamlit dashboards](skills/tech/streamlit/SKILL.md) · [Terraform](skills/tech/terraform/SKILL.md) · [Three.js](skills/tech/threejs/SKILL.md) · [Unity](skills/tech/unity/SKILL.md) · [Vitest](skills/tech/vitest/SKILL.md) · [Web Audio (synthesised sound and music)](skills/tech/web-audio/SKILL.md) · [WebAuthn passkeys](skills/tech/webauthn-passkeys/SKILL.md)

### Certifications / 資格

[AWS Certified Cloud Practitioner (CLF-C02)](skills/certs/aws-cloud-practitioner/SKILL.md) · [AWS Certified Solutions Architect – Associate (SAA-C03)](skills/certs/aws-solutions-architect-associate/SKILL.md) · [Databricks Certified Machine Learning Associate](skills/certs/databricks-ml-associate/SKILL.md) · [ISACA Advanced in AI Security Management (AAISM)](skills/certs/isaca-aaism/SKILL.md) · [ITIL Foundation (Version 5)](skills/certs/itil-foundation/SKILL.md) · [行政書士試験](skills/certs/jp-administrative-scrivener/SKILL.md) · [電験三種(第三種電気主任技術者試験)](skills/certs/jp-electrical-engineer-3/SKILL.md) · [社会保険労務士試験(社労士)](skills/certs/jp-labor-social-security-attorney/SKILL.md) · [弁理士試験](skills/certs/jp-patent-attorney/SKILL.md) · [技術士 第一次試験(情報工学部門を中心に)](skills/certs/jp-pe-first/SKILL.md) · [技術士 第二次試験(情報工学部門)](skills/certs/jp-pe-second-info/SKILL.md) · [宅地建物取引士試験(宅建)](skills/certs/jp-real-estate-broker/SKILL.md) · [情報処理安全確保支援士試験(SC)](skills/certs/jp-registered-security-specialist/SKILL.md) · [中小企業診断士試験](skills/certs/jp-sme-consultant/SKILL.md) · [統計検定 2 級](skills/certs/jp-stats-grade-2/SKILL.md) · [統計検定 3 級](skills/certs/jp-stats-grade-3/SKILL.md) · [統計検定 準 1 級](skills/certs/jp-stats-grade-pre1/SKILL.md) · [NVIDIA-Certified Associate: AI Infrastructure and Operations (NCA-AIIO)](skills/certs/nvidia-nca-aiio/SKILL.md) · [NVIDIA-Certified Associate: Generative AI LLMs (NCA-GENL)](skills/certs/nvidia-nca-genl/SKILL.md) · [HashiCorp Certified: Terraform Associate (004)](skills/certs/terraform-associate/SKILL.md)

<!-- skills:end -->

</details>
